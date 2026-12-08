# Research: PayPal Sandbox Payment Service MVP

**Feature**: [spec.md](spec.md) | **Plan**: [plan.md](plan.md) | **Date**: 2026-12-07

Each decision below resolves an open point in the Technical Context. Facts about PayPal marked
**(verified)** come from developer.paypal.com. Facts marked **(to confirm in Tier 2)** must be
checked against the Sandbox in a manual run before release (Constitution VI, Tier 2).

---

## R1. Runtime model: synchronous FastAPI + synchronous SQLAlchemy

- **Decision**: Use `def` (sync) route handlers, SQLAlchemy 2 sync engine with the psycopg 3
  driver, and an `httpx.Client` for PayPal. FastAPI runs sync handlers in its thread pool.
- **Rationale**: Expected load is low (a simulated single merchant). Sync code makes the
  transaction boundaries (R4) and row locking (R5) easier to reason about and to test against
  real PostgreSQL with plain threads. The async stack adds session and event-loop complexity
  for no gain here.
- **Alternatives considered**: An async stack (AsyncSession + asyncpg + `httpx.AsyncClient`)
  gives higher concurrency per process, but makes concurrency tests harder to write and adds
  risk around session lifetime across awaits. It can be revisited if SC-006 is missed under
  load.

## R2. Module architecture: modular monolith, layered

- **Decision**: One deployable codebase (`src/payment_service`) with two entry points:
  - the API process (FastAPI);
  - the recovery worker process (a loop).

  Code is layered as Constitution II requires: `api` → `services` → `repositories` and
  `integrations`, with `domain` holding pure types and rules. Bounded modules (catalog,
  ordering, payments, webhooks, recovery, audit, operator) appear as files within each layer,
  not as separate packages. An import-linter configuration enforces the layer direction.
- **Rationale**: This meets the "prefer a modular monolith" requirement and Constitution II with
  the least machinery. The worker shares the domain, services and repositories, so recovery
  follows exactly the same rules as the API (FR-032).
- **Alternatives considered**:
  - A module-first layout (`payments/api.py`, `payments/service.py`, …). Boundaries per module
    are clearer, but the import-linter layer contracts become harder to express. Rejected for
    the MVP.
  - Separate microservices. Unjustified for one merchant and one provider.

## R3. Money and identifiers

- **Decision**:
  - Money is `decimal.Decimal` in code and `NUMERIC(12,2)` in PostgreSQL, with a `currency`
    column constrained to `'USD'`. Order totals are computed as the sum of
    `unit_price × quantity` with no rounding. All prices have 2 decimal places, as validated
    on catalog load. Amounts are serialized as strings (`"25.25"`), matching PayPal's
    `value` format.
  - Public identifiers are `ord_` or `pay_` followed by 22 base64url characters from
    `secrets.token_urlsafe(16)` (128 bits). Internal primary keys are `BIGINT` identities
    that are never exposed.
- **Rationale**: This satisfies Constitution III (no float) and FR-018 (≥128 bits). UUIDv4 only
  has 122 random bits, so it does not meet FR-018. Keeping public IDs separate from primary
  keys keeps joins cheap.
- **Alternatives considered**:
  - Integer cents. Also safe, but PayPal and the spec both use decimal strings, so `Decimal`
    avoids conversions.
  - UUIDv7. Time-ordered, which leaks creation time, and has fewer random bits.

## R4. Transaction boundaries around PayPal calls

- **Decision**: Never hold a database transaction or row lock while waiting on PayPal. Every
  operation that calls PayPal follows the same three steps:
  1. **T1 (prepare)**: lock the row(s) and validate. Record the intent: the operation identity
     (`PayPal-Request-Id`), the intermediate status, the idempotency record `in_progress`, and
     the audit entry. Commit.
  2. **Call PayPal**, outside any transaction, with bounded retries (R7) using the same
     `PayPal-Request-Id`.
  3. **T2 (apply)**: lock again, re-read the status, and apply the outcome through the state
     machine (R5), with its audit entry and idempotency completion. Commit.

  If the process dies between T1 and T2, the persisted intent is exactly what recovery needs
  (R9). A payment whose capture outcome is unknown stays `processing` (FR-030).
- **Rationale**: This keeps lock hold times short and makes every crash point recoverable. It
  satisfies Constitution V: a state change and its audit entry share one transaction.
- **Alternatives considered**:
  - Holding the transaction across the HTTP call. Long-held locks, and a crash mid-call loses
    the intent.
  - An outbox plus an asynchronous executor. More robust under heavy load, but the customer
    expects a synchronous approval link and capture result, and recovery already covers the
    crash window.

## R5. State machine and concurrency control

- **Decision**:
  - A pure domain module defines `PaymentStatus` and an explicit transition table that matches
    spec INV-005. Every status change goes through one service function, `transition()`. In
    the caller's transaction, it (a) checks the table, (b) updates the row, and (c) inserts
    exactly one `status_change` audit entry (INV-007). Nothing else writes `payments.status`.
  - Concurrency uses pessimistic row locks (`SELECT … FOR UPDATE`) at READ COMMITTED. Locks
    are always taken in a fixed order, `orders` row first and then `payments` row, to avoid
    deadlocks. The rule covers **every** transaction that changes a payment: initiate T2,
    capture T1 and T2, return and cancel checks, webhooks and recovery T2. Each one first reads
    the payment without a lock to find `order_id`, then locks the order, then the payment, and
    only then writes. "Writes" includes inserting a row with an FK to the payment
    (`webhook_events`, `audit_entries`, `review_flags`), because that insert takes a
    `FOR KEY SHARE` lock on the payment row. A single repository helper,
    `lock_order_then_payment()`, is the only way to take these locks. The recovery claim
    (`FOR UPDATE SKIP LOCKED` on payments, then a timestamp update) is the only exception. It
    never waits and touches no other row, so it cannot join a lock cycle.
  - The fixed order was proven on PostgreSQL 16 (pstack interrogate, 2026-12-08, finding V3).
    A capture T2, a webhook and a recovery T2 racing on one payment deadlocked in 12 of 12 runs
    when the webhook and recovery locked the payment first. With the order lock first there
    were 0 deadlocks in 12 runs, and every run ended with one `completed` transition and one
    audit entry.
  - Database constraints back up the application logic:
    - a partial unique index for at most one active attempt per order (FR-006);
    - a partial unique index for at most one `completed` payment per order (INV-001);
    - unique `paypal_order_id`, `paypal_capture_id` and request IDs;
    - CHECK constraints on the status and currency values, and per-status CHECKs whose terms
      are all `IS NOT NULL`-guarded (a CHECK that evaluates to NULL passes);
    - composite FKs that tie `payments.amount` to the order total (INV-002) and
      `orders.paid_payment_id` to a payment of the same order (INV-006);
    - a deferred constraint trigger that pairs "order paid" with "its payment completed"
      (INV-006).

    The full list is in data-model.md. The original constraints let nine invariant-breaking
    states through (finding V2). The revised schema rejects all nine and still accepts the
    normal flow.
- **Rationale**: Pessimistic locks give the "first to commit wins, later operations re-evaluate"
  behavior of FR-024 directly. With optimistic versioning, the loser would have to retry and
  re-read anyway. The database constraints make INV-001 and FR-006 hold even if the
  application has a bug.
- **Alternatives considered**: Optimistic `version` column with compare-and-set. It is
  lock-free, but turns every race into a retry loop. It is kept only as a secondary guard:
  each update increments `version`.

## R6. Idempotency design

- **Decision**:
  - An `idempotency_keys` table holds `key` (globally unique), `operation`
    (`initiate`|`capture`), `target_public_id`, `state` (`in_progress`|`completed`),
    `response_status`, `response_body` (JSON, without PII), `payment_id`, `created_at`, and
    `expires_at`. The client sends the `Idempotency-Key` header: 1–255 characters of
    `[A-Za-z0-9_-]`.
  - T1 inserts the record with `INSERT … ON CONFLICT (key) DO NOTHING`, then reads it back:
    - different operation or target → `422 idempotency_key_conflict` (FR-022);
    - `completed` → replay the stored status and body (FR-021);
    - `in_progress` → the rules below for the operation.
  - **Capture** keys: `in_progress` → `409 request_in_progress` with `Retry-After: 2` (FR-023),
    unless the linked payment has since reached a final status. In that case the record is
    completed lazily from the payment and the outcome is replayed. The capture T2 completes the
    record with the response it returns.
  - **Initiate** keys complete only when the attempt has a result the customer can use: the
    payment has `paypal_order_id` (so the approval link is known) or a final status. The stored
    body is rendered from the payment at that moment, so it always contains the approval link,
    and later replays are byte-for-byte identical. For an `in_progress` initiate key, under the
    order lock:
    1. the payment has `paypal_order_id` or is final → complete the key now and replay. This
       covers a reference recorded by a lost-response retry or by recovery (FR-048);
    2. otherwise, if `payments.create_lease_expires_at` is in the future, another request is
       calling PayPal → `409 request_in_progress` with `Retry-After: 2` (FR-023);
    3. otherwise take the lease (`now() + 90 s`, longer than one `create_order` with all
       retries) and re-send `create_order` with the **same** `paypal_create_request_id`
       (FR-025, FR-048). PayPal returns the existing order or creates it once. T2 stores the
       reference, clears the lease and completes the key.
  - T1 of a new attempt sets the lease too, so a retry that arrives while the first call is in
    flight gets 409. When `create_order` fails transiently (`PayPalUnavailable`), the lease is
    cleared and the customer gets a retryable `503 provider_unavailable`. That answer is **not**
    stored, so the next retry re-drives the call. A non-transient rejection moves the attempt to
    `failed` and completes the key with that outcome.
  - Initiating with a new key for an order that already has an active attempt locks the order,
    finds the attempt, and binds the new key to it as `in_progress`. It then follows the
    initiate rules above, so it returns the attempt with its approval link as soon as the link
    is known, and never stores a body without it (FR-049).
  - Records are kept for at least 24 hours, and for as long as the linked payment is not final.
    A daily cleanup in the worker deletes expired records (FR-026).
- **Rationale**: The unique key gives exactly one winner among concurrent duplicates. Replaying
  the stored response makes repeats byte-for-byte identical. The lazy completion step repairs
  capture keys left `in_progress` by a crash. For initiate, completing the key only when the
  approval link is known is what makes FR-048 hold ("returns the original approval link once
  known"). The first design completed initiate keys only at a final status. A customer whose
  create response was lost then got `409` until the attempt expired, and an FR-049 key stored
  `approval_url: null` forever (finding V1, shown by rule-model runs). The lease on the payment
  row, not on the key, keeps "exactly one caller of `create_order`" (FR-023) across the same
  key, new keys and recovery.
- **Alternatives considered**: An in-memory or Redis lock store. This adds infrastructure and
  loses state on restart. PostgreSQL is already the source of truth.

## R7. PayPal integration (Orders v2, Sandbox)

- **Decision**: An integration module `integrations/paypal/` implements a `PayPalGateway`
  Protocol (declared in `domain/ports.py`) with these operations:
  - `create_order(request_id, payment_public_id, amount)`: `POST /v2/checkout/orders` with
    `intent=CAPTURE`, one purchase unit (`custom_id` and `invoice_id` set to the payment's
    public ID, `amount`), `payment_source.paypal.experience_context` (return and cancel URLs,
    `user_action=PAY_NOW`), and the `PayPal-Request-Id` header. The approval URL is the
    `payer-action` link, falling back to the `approve` link.
  - `get_order(paypal_order_id)`: `GET /v2/checkout/orders/{id}`, used for approval checks,
    cancel checks and recovery.
  - `capture_order(paypal_order_id, request_id)`: `POST /v2/checkout/orders/{id}/capture` with
    `PayPal-Request-Id`.
  - `verify_webhook(headers, raw_body)`: see R8.
  - OAuth2 client credentials (`POST /v1/oauth2/token`). The token is cached in-process behind
    a lock and refreshed 5 minutes before `expires_in`.
  - Timeouts: connect 5 s, read 15 s, on every call (Constitution IV).
  - Retries: at most 3 attempts with exponential backoff (0.5 s, then 1 s), only on connection
    errors, timeouts, HTTP 5xx and 429, always with the same `PayPal-Request-Id`. Errors in the
    4xx range other than 429 are never retried (Constitution V).
  - The base URL is fixed to `https://api-m.sandbox.paypal.com`. A configured value that
    differs makes the service not ready (FR-039).
  - Outcome mapping for capture:
    - capture `COMPLETED` with matching amount → `completed`;
    - `PENDING` → stays `processing`;
    - `DECLINED` or `FAILED`, or 422 `INSTRUMENT_DECLINED` → `failed`;
    - 422 `ORDER_ALREADY_CAPTURED` → re-read the order and apply the existing capture;
    - 422 `ORDER_NOT_APPROVED` → `ERR-005`;
    - timeout or 5xx after the retries → stays `processing` (ambiguous).
  - Payer fields (`payer`, `payment_source` details, shipping) are dropped at the integration
    boundary. Only IDs, statuses, amounts and reasons are passed inward (FR-019).
- **Facts**:
  - An order can be captured only after it is APPROVED. After creation, PayPal keeps the order
    capturable or modifiable for **3 hours** **(verified)**.
  - The server keeps idempotency keys for **6 hours** **(verified for capture; to confirm in
    Tier 2 that this applies to `PayPal-Request-Id` on create)**.
  - PayPal allows only one capture of an `intent=CAPTURE` order. A second capture returns
    `ORDER_ALREADY_CAPTURED` **(to confirm in Tier 2)**.
- **Consequence for the approval window (spec FR-010, Assumptions)**: PayPal's 3-hour limit
  counts from order creation and also covers capture. The approval window is therefore set to
  **2 h 45 min from PayPal order creation** (configurable, maximum 2 h 50 min). This leaves
  time for a capture request near the end of the window. The spec's Assumptions require this
  shortening ("shortened if PayPal's period is shorter"). FR-010 was amended to this default
  (plan K2, resolved).
- **Alternatives considered**:
  - The PayPal Server SDK. It adds a dependency and hides the raw `PayPal-Request-Id` and
    timeout control that the constitution requires.
  - `intent=AUTHORIZE`. Out of scope per the spec.

## R8. Webhook verification

- **Decision**:
  - Verify each event by postback to `POST /v1/notifications/verify-webhook-signature`. Send
    the `PAYPAL-AUTH-ALGO`, `PAYPAL-CERT-URL`, `PAYPAL-TRANSMISSION-ID`,
    `PAYPAL-TRANSMISSION-SIG` and `PAYPAL-TRANSMISSION-TIME` headers, the configured
    `webhook_id` (not the client ID), and the event parsed from the **raw request bytes**.
  - Responses:
    - `verification_status=SUCCESS` → process the event;
    - `FAILURE` or missing headers → `400` and a security audit entry (FR-027);
    - timeout, 5xx, or transport error → `503` with no state change, so that PayPal
      redelivers (FR-047).
- **Rationale**: Postback is PayPal's documented method and needs no certificate handling. Its
  dependency on PayPal being available is handled by FR-047 (redelivery).
- **Facts** **(verified)**:
  - Middleware that re-serializes the body breaks verification, so the handler must read the
    raw bytes.
  - Events from the webhook simulator cannot be verified through the postback endpoint.
    End-to-end webhook tests therefore need real Sandbox transactions (Tier 2).
  - Event names in scope: `CHECKOUT.ORDER.APPROVED`, `PAYMENT.CAPTURE.COMPLETED`,
    `PAYMENT.CAPTURE.PENDING`, `PAYMENT.CAPTURE.DENIED`. `PAYMENT.CAPTURE.DECLINED` is handled
    the same way as DENIED, and its exact name is **to confirm in Tier 2**. Every other event
    type is flagged as unsupported (FR-050).
- **Alternatives considered**: Local signature verification (CRC32 of the body, cached PayPal
  certificate, RSA-SHA256). It works when PayPal's verify API is down, but means
  implementing certificate fetching, pinning and caching. Deferred as a possible improvement
  (risk K5).

## R9. Recovery worker

- **Decision**:
  - A separate process (`python -m payment_service.worker`) with the same image. Every 60 s it
    claims batches with `SELECT … FOR UPDATE SKIP LOCKED`, so several workers are safe. Each
    item is handled as "query PayPal (outside any transaction), then apply with T2 semantics"
    (R4).
  - Rules, with thresholds that are configurable:

    | Selection | Action |
    |---|---|
    | `awaiting_approval`, no `paypal_order_id`, older than 10 min, `create_lease_expires_at` not in the future | Take the create lease, then replay `create_order` with the **same** `PayPal-Request-Id` (within PayPal's 6 h key retention). The response is PayPal's existing order if one was created; record its reference. The customer's next retry then completes its idempotency key with the approval link (R6). A non-transient error leads to `failed` (FR-048). |
    | `awaiting_approval`, past the approval window | `get_order`. Not approved and not captured → `expired`. Captured → `requires_review` (FR-044). |
    | `approved`, inside the window | `get_order`. Any capture found → `requires_review` (FR-034, FR-044). Otherwise no change. |
    | `approved`, past the window | `get_order`. No capture (including `VOIDED` or not found) → `expired`. Capture → `requires_review`. |
    | `processing`, older than 10 min | `get_order`. Capture COMPLETED → `completed` (or `requires_review` on mismatch). DECLINED → `failed`. PENDING → no change. Order still APPROVED with no capture → re-send capture with the **same** capture request ID (still customer-requested). Order VOIDED or not found → `failed`. |
    | `processing`, older than 24 h | Raise a `manual_review` flag and operator alert once, keep `processing`, and keep checking (FR-033). |

  - A daily cleanup removes expired idempotency records.
  - Each item's T2 locks the order, then the payment, re-reads, and applies (R5).
- **Rationale**: Recovery reuses the service layer and state machine, so it cannot bypass the
  invariants. SKIP LOCKED avoids double work without a separate scheduler.
- **Spec alignment note**: FR-048 says "if PayPal has no order, recovery moves the attempt to
  failed". PayPal has no "search order by request ID" endpoint. The only way to check is to
  replay the create call with the same `PayPal-Request-Id`, and that call creates the order if
  it did not exist. The attempt then continues as "awaiting approval" instead of failing. No
  money moves, the approval window still applies, and the order is never blocked. FR-048 was
  amended to describe this behavior (plan K1, resolved).
- **Alternatives considered**:
  - Marking the attempt failed without asking PayPal. This leaves a PayPal order that nobody
    can approve, which is harmless, but it contradicts FR-048's "check with PayPal".
  - Scheduling with cron or Celery. Adds infrastructure for no gain.

## R10. Audit trail and operator alerts

- **Decision**:
  - An `audit_entries` table that only allows inserts. A PostgreSQL row trigger raises an error
    on `UPDATE` and `DELETE`, and a statement trigger raises on `TRUNCATE` (FR-037). Row
    triggers do not fire on `TRUNCATE`, and the app role owns the table, so without the second
    trigger the whole trail could be erased (finding V5). Each entry has `kind` `status_change` or `event`. A CHECK
    constraint requires `from_status` and `to_status` when the kind is `status_change`
    (INV-007).
  - A `review_flags` table backs the operator review list (FR-038) and "operator alert" (spec
    terms). Each flag is written together with a `CRITICAL` structured log event.
- **Rationale**: Enforcement in the database survives application bugs, and the constitution
  counts "0 UPDATE/DELETE paths" as a compliance criterion.
- **Alternatives considered**: Revoking UPDATE and DELETE privileges from the app role. This
  also works, but needs role management in Compose and in tests. The trigger is simpler and
  testable.

## R11. Webhook event storage without PII

- **Decision**:
  - `webhook_events` stores only `paypal_event_id` (unique), `event_type`, `resource_type`,
    `resource_id`, `related_paypal_order_id`, `custom_id`, `amount`, `currency`,
    `resource_status`, the processing result, and timestamps. The raw payload is **not**
    stored (FR-019).
  - The row is inserted **only after successful verification**, in the same transaction as the
    state change it causes. Event IDs from forged notifications therefore never enter the
    deduplication table. Otherwise an attacker could block a real event in advance by sending
    a fake one with the same ID.
  - Notifications that fail verification are recorded only as security audit events.
- **Rationale**: This gives at-most-once effect per event (FR-028), avoids storing PII, and
  resists deduplication poisoning.

## R12. Rate limiting

- **Decision**: A fixed-window limiter in process memory, keyed by `request.client.host`, as
  FastAPI middleware or dependency. It implements the FR-051 defaults: 30/min for mutations,
  120/min for status queries, and a 15-minute lockout after 10 invalid operator keys per
  minute. The webhook route is excluded. Forwarded headers are not trusted (no proxy in the
  MVP).
- **Rationale**: The MVP runs a single API replica. In-memory limiting needs no extra
  infrastructure.
- **Alternatives considered**: A PostgreSQL- or Redis-backed limiter, which is needed for
  multiple replicas. Deferred (risk K6).

## R13. Configuration, logging, observability

- **Decision**:
  - `pydantic-settings` in a single `config.py`, the only place that reads the environment
    (Constitution II).
  - Settings include:
    - PayPal: `PAYPAL_CLIENT_ID`, `PAYPAL_CLIENT_SECRET` (as `SecretStr`), `PAYPAL_WEBHOOK_ID`,
      `PAYPAL_BASE_URL` (default Sandbox);
    - operator keys: `OPERATOR_KEY_CURRENT` and `OPERATOR_KEY_PREVIOUS` (`SecretStr`, at
      least 32 characters each);
    - redirect URLs: `PUBLIC_BASE_URL` (used to build the return and cancel URLs) and an
      optional `STOREFRONT_RESULT_URL`;
    - thresholds.
  - Logging uses `structlog` JSON output. A `contextvars` correlation ID is set by middleware
    (FR-042) and returned in the `X-Correlation-ID` response header. A valid client
    `X-Client-Reference` is logged as `client_reference`. A redaction processor drops any key
    matching secret, token, authorization, key, email or payer patterns.
  - Health endpoints: `/health/live` and `/health/ready`. Readiness checks the database,
    whether the Sandbox URL is in use, the presence of credentials and webhook ID, and the
    validity of the operator key.
- **Rationale**: Meets Constitution IV and VII and FR-041 to FR-043.

## R14. Testing strategy

- **Decision**:
  - **Tier 1** (every CI run):
    - unit tests of the domain and services with in-memory fakes implementing the ports
      (`FakePayPalGateway`, fake clock, fake ID generator);
    - integration tests against PostgreSQL 16 in Docker Compose (repositories, transactions,
      constraints, the audit trigger, concurrency with threads);
    - integration-module tests of the PayPal client with `respx` and recorded PayPal JSON
      fixtures (timeouts, retries, error mapping, token refresh);
    - API contract tests that validate responses against `contracts/openapi.yaml`;
    - network egress blocked with `pytest-socket`, allowing only the database host.
  - **Tier 2** (manual and authorized): the `@pytest.mark.sandbox_e2e` marker, excluded by
    default (`addopts = -m "not sandbox_e2e"`). It runs only when `RUN_SANDBOX_E2E=1` is set,
    the Sandbox credentials are present, and the base URL is the Sandbox URL. A Tier 1 test
    proves this guard. Negative cases use Sandbox negative testing, e.g. a mock-response
    header for `INSTRUMENT_DECLINED`, **(to confirm in Tier 2)**. Runs are logged in
    `specs/001-paypal-payment-mvp/sandbox-runs.md`.
  - CI quality gates: `ruff`, `mypy --strict` (on `src/`), `import-linter`, and `pytest-cov`
    (≥ 90% for services and the PayPal integration, ≥ 80% overall). Migration checks run
    `alembic upgrade head`, then `downgrade base`, then `upgrade head`, then `alembic check`.
    `gitleaks` scans for secrets.
- **Rationale**: Directly implements Constitution VI and the compliance criteria of the other
  principles.

## R15. Customer redirect endpoints

- **Decision**: PayPal redirects the buyer to
  `GET /v1/checkout/return?token={paypal_order_id}` and
  `GET /v1/checkout/cancel?token={paypal_order_id}`.
  - **Return**: runs the approval check (FR-009). It never captures.
  - **Cancel**: runs the cancel check (FR-046).

  Both respond with `303` to `STOREFRONT_RESULT_URL?payment_id=…` if that setting is
  configured, and otherwise with JSON of the payment status. The storefront then calls capture
  explicitly (FR-011, FR-034: no automatic capture).
- **Rationale**: The MVP has no UI. The redirect keeps a future storefront simple, and the JSON
  fallback lets the Sandbox runs work without a storefront.
