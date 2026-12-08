# Implementation Plan: PayPal Sandbox Payment Service MVP

**Branch**: `001-paypal-payment-mvp` | **Date**: 2026-12-07 | **Spec**: [spec.md](spec.md)

**Input**: Feature specification from `specs/001-paypal-payment-mvp/spec.md`
(FR-001–FR-051, INV-001–INV-009, ERR-001–ERR-019, SC-001–SC-010)

## Summary

The service is a single-merchant payment service. Customers create immutable USD orders from a
server-priced catalog, pay through PayPal Checkout (Orders v2, `intent=CAPTURE`, **Sandbox
only**), explicitly request capture, and query status. The service guarantees that no payment
is completed without trusted PayPal evidence, and that no order is ever charged twice.

The technical approach is a **modular monolith**: one Python 3.12 codebase with two processes.

- The **FastAPI API** handles orders, payments, redirects, webhooks, operator and health
  endpoints.
- The **recovery worker** resolves ambiguous outcomes and expiries.

Both share a pure domain layer (state machine, money, ports), a service layer, SQLAlchemy 2
repositories on PostgreSQL 16, and a PayPal integration module.

Correctness rests on six mechanisms:

1. An explicit **state machine**. It is the only writer of payment status, and it always writes
   a status change together with its audit entry.
2. The **T1 → PayPal → T2** transaction pattern. No DB transaction is ever held across a
   PayPal call (R4).
3. **Database-backed idempotency** with stored-response replay (R6).
4. **Row locks** plus partial unique indexes that enforce one active attempt and one completed
   payment per order (R5).
5. **Postback webhook verification**, deduplication only after verification, and
   503-for-redelivery (R8, R11).
6. A **SKIP LOCKED recovery worker** that asks PayPal for the truth and never captures on the
   customer's behalf (R9).

Design details live in [research.md](research.md), [data-model.md](data-model.md),
[contracts/](contracts/) and [quickstart.md](quickstart.md).

## Technical Context

**Language/Version**: Python 3.12+

**Primary Dependencies**:

- Web and validation: FastAPI, Uvicorn, Pydantic v2, pydantic-settings
- Database: SQLAlchemy 2 (sync), psycopg 3, Alembic
- PayPal and logging: httpx (sync client to PayPal), structlog

**Storage**: PostgreSQL 16, with migrations managed only by Alembic

**Testing**:

- Test tooling: pytest, pytest-cov, pytest-socket, respx (httpx mocking), openapi-core (contract
  validation)
- Quality gates: ruff, mypy `--strict`, import-linter, gitleaks (CI)

**Target Platform**: Linux containers via Docker Compose (local dev and test). No production
deployment.

**Project Type**: Web service (backend API plus a background worker from the same codebase)

**Performance Goals**:

- Status reflects a PayPal-confirmed outcome within 5 s for 95% of payments (SC-006).
- Recovery resolves ambiguous payments within 15 min of PayPal becoming reachable (SC-005).
- Load is low, with one simulated merchant. Target: 20 req/s sustained on one API replica.

**Constraints**:

- PayPal calls use a 5 s connect and 15 s read timeout, with at most 3 attempts.
- No DB transaction or lock spans a PayPal call.
- Only the Sandbox base URL is allowed.
- The approval window is **2 h 45 min** from PayPal order creation, because PayPal keeps an
  order capturable for 3 h after creation (R7, risk K2).

**Scale/Scope**:

- Single merchant, a catalog under 100 products, under 10k orders over the project's life.
- One API replica and one worker. The design allows several workers.

All Technical Context unknowns are resolved in [research.md](research.md) R1–R15. None remain
marked NEEDS CLARIFICATION.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-checked after Phase 1 design (below).*

| Principle | How the design complies | Status |
|---|---|---|
| **I. Spec-Driven & Traceability** | Spec approved, with 2 checklists at 100%. Every design element cites FR/ERR/INV IDs. tasks.md will reference FR IDs. Two spec-alignment items (K1, K2) were raised explicitly and then resolved by user-approved amendments to FR-048 and FR-010 | ✅ |
| **II. Modular Architecture** | Layers `api → services → repositories / integrations`, with pure `domain`. Ports are `typing.Protocol` in `domain/ports.py`. Composition happens only in `api/deps.py` and `worker/main.py`. import-linter contracts are listed under Project Structure. Settings are read only in `config.py` | ✅ |
| **III. Financial Correctness** | `Decimal` and `NUMERIC(12,2)`, USD CHECK. Explicit transition table. Idempotency defined by outcome (stored-response replay, `PayPal-Request-Id` reused on retries). Same-key concurrency is resolved by the unique key plus `request_in_progress`. Conflicting-key concurrency is resolved by `FOR UPDATE` and partial unique indexes. Invariants are enforced by DB CHECKs (data-model.md) | ✅ |
| **IV. Secure Sandbox Integration** | Base URL fixed to Sandbox, otherwise not ready. Secrets held as `SecretStr` and redacted in logs. Postback verification against the configured `webhook_id` before any state change. HTTPS with explicit timeouts. Cached OAuth token refreshed early | ✅ |
| **V. DB Consistency & Recovery** | Status change, audit entry and order side effects share one transaction. Alembic with a working `downgrade`. Unique constraints on keys, PayPal IDs and event IDs. Bounded retries only on idempotent calls. Webhook failures return 503 for redelivery. Reconciliation worker | ✅ |
| **VI. Test-First** | Tier 1: unit tests with fakes, integration tests on PostgreSQL via Compose, `respx` for the PayPal client, OpenAPI contract tests, `pytest-socket` egress block. Tier 2: `sandbox_e2e` marker plus env guard, excluded by default, runs logged. Coverage gates ≥ 90% / 80%. tasks.md must order test tasks before implementation tasks | ✅ |
| **VII. Observability & Audit** | structlog JSON with a service-generated correlation ID. Redaction of secrets, tokens, keys and PII. Append-only `audit_entries` (trigger) covering every transition. Liveness and readiness endpoints. Type hints with mypy strict | ✅ |

**Gate result (pre-research)**: PASS. No violations, so Complexity Tracking stays empty.

## Project Structure

### Documentation (this feature)

```text
specs/001-paypal-payment-mvp/
├── spec.md
├── plan.md                    # This file
├── research.md                # Phase 0: decisions R1–R15
├── data-model.md              # Phase 1: tables, constraints, state machine
├── quickstart.md              # Phase 1: run and validation guide (Tier 1 / Tier 2)
├── contracts/
│   ├── openapi.yaml           # Public, operator, webhook and health API (validated OpenAPI 3.1)
│   └── paypal-integration.md  # Outbound PayPal port and event/response → transition mapping
├── checklists/
│   ├── requirements.md
│   └── payment-requirements.md
├── sandbox-runs.md            # Created at the first Tier 2 run
└── tasks.md                   # Phase 2 (/speckit-tasks), not created here
```

### Source Code (repository root)

```text
pyproject.toml                 # deps, ruff, mypy, pytest (addopts: -m "not sandbox_e2e"), coverage gates
.importlinter                  # layer contracts (below)
alembic.ini
compose.yaml                   # db, db-test, api, worker, test
Dockerfile
.env.example                   # no secrets
.github/workflows/ci.yml       # lint, types, import-linter, gitleaks, migrations check, Tier 1 tests
scripts/check_migrations.sh

migrations/
└── versions/                  # 0001_initial (tables, partial indexes, CHECKs, audit trigger), 0002_seed_catalog

src/payment_service/
├── config.py                  # Settings: the only reader of the environment
├── main.py                    # FastAPI app factory: middleware, routers, exception mapping
├── seed.py                    # Demo catalog
├── domain/                    # Pure: no FastAPI, SQLAlchemy or httpx imports
│   ├── money.py               # Money(Decimal, "USD"), order total computation
│   ├── ids.py                 # Public ID generation and validation (128-bit)
│   ├── states.py              # PaymentStatus, transition table, customer-facing mapping
│   ├── errors.py              # Domain errors ↔ ERR-### codes
│   └── ports.py               # Protocols: PayPalGateway, Clock, IdGenerator, repositories, AuditSink
├── services/                  # Use cases. Collaborators are injected, typed by ports
│   ├── catalog.py
│   ├── ordering.py            # create order (FR-001–004, 008)
│   ├── transitions.py         # transition(): the only status writer; adds the audit entry (INV-005/007)
│   ├── idempotency.py         # begin / replay / complete (FR-020–023, 026, 049)
│   ├── payments.py            # initiate, approval check, cancel check, capture (T1/PayPal/T2)
│   ├── webhooks.py            # verify → dedupe → map → apply (FR-027–029, 047, 050)
│   ├── recovery.py            # rules from research R9 (FR-030–034, 048)
│   ├── review.py              # review flags + operator alert (FR-033, 044, 050)
│   └── operator.py            # history and review list (FR-038)
├── repositories/              # SQLAlchemy only; the only layer that issues SQL
│   ├── models.py              # ORM mapping of data-model.md
│   ├── session.py             # engine, session factory, unit of work
│   └── *_repo.py              # orders, payments, idempotency, webhook_events, audit, review_flags
├── integrations/
│   └── paypal/                # The only importer of httpx
│       ├── client.py          # PayPalGateway implementation, retries, timeouts
│       ├── auth.py            # OAuth token cache
│       └── mapping.py         # PayPal JSON → typed results; drops payer data
├── api/                       # The only importer of fastapi (besides main.py)
│   ├── deps.py                # Composition root: wires real adapters into services
│   ├── middleware.py          # correlation ID, rate limiting (FR-042, FR-051)
│   ├── errors.py              # domain error → HTTP mapping per openapi.yaml
│   ├── schemas.py             # request/response models; amount-field rejection (FR-003)
│   └── routes/                # catalog, orders, payments, checkout, webhooks, operator, health
├── observability/
│   └── logging.py             # structlog setup, redaction processor
└── worker/
    └── main.py                # recovery loop + idempotency cleanup; composition root for the worker

tests/
├── conftest.py                # Tier 2 guard, socket blocking, DB fixtures
├── fakes/                     # FakePayPalGateway, FakeClock, FakeIds (implement domain ports)
├── fixtures/paypal/           # recorded PayPal JSON, payer data stripped
├── unit/                      # domain + services with fakes (no DB, no network)
├── integration/               # repositories, transactions, constraints, trigger, concurrency, worker (PostgreSQL)
├── contract/                  # API responses vs contracts/openapi.yaml; PayPal client vs respx fixtures
└── e2e_sandbox/               # @pytest.mark.sandbox_e2e (Tier 2 only)
```

**Structure Decision**: Single project, organized by layer, with module files inside each layer
(R2).

The import-linter contracts in `.importlinter`:

1. `domain` imports nothing from the other layers, nor `fastapi`, `sqlalchemy` or `httpx`.
2. `services` may import only `domain` (and `observability`).
3. `repositories` and `integrations` may import `domain` only.
4. Only `api`, `main` and `worker` may import `repositories` and `integrations`. These are the
   composition roots.
5. `fastapi` only in `api` and `main`. `sqlalchemy` only in `repositories`. `httpx` only in
   `integrations.paypal`.
6. `os.environ` and `os.getenv` only in `config.py`, checked by a ruff banned-API rule.

## Design

### 1. Payment state management

- The transition table, triggers and sources are in
  [data-model.md § Payment state machine](data-model.md#payment-state-machine-inv-005).
- `services/transitions.transition(payment, to, source, evidence, ctx)` is the only function
  that changes `payments.status`. In the caller's transaction it:
  1. validates the transition against the table;
  2. applies the order side effects (`paid`, `review_hold`);
  3. inserts exactly one `status_change` audit entry.
- Constraints back this up at the database level:
  - CHECK constraints: a completed payment must carry a capture ID and the exact amount, and a
    payment can be processing only after a capture request;
  - partial unique indexes: one active attempt and one completed payment per order.
- `requires_review` is internal. The API maps it to `processing` at serialization (FR-017).

### 2. Transaction boundaries (R4)

| Use case | T1 (commit before PayPal) | PayPal call | T2 |
|---|---|---|---|
| Initiate | Lock order. Check idempotency, paid, review_hold, active attempt (FR-049). Insert payment `awaiting_approval` with `paypal_create_request_id`, plus audit | `create_order` | Lock payment. Store `paypal_order_id`, `approval_url`, `approval_expires_at`. Complete the idempotency record (201) |
| Capture | Lock order then payment. If `awaiting_approval`, first run the approval check (its own short T: `get_order` then → approved). Then → `processing`, set `capture_requested_at` and `paypal_capture_request_id`, plus audit | `capture_order` | Lock and re-read. Apply the mapping in [paypal-integration.md](contracts/paypal-integration.md). Complete the idempotency record (200/202) |
| Return / cancel redirect | none | `get_order` | Lock payment. → approved / cancelled / unchanged |
| Webhook | none | `verify_webhook` | **One transaction**: insert `webhook_events` (unique), lock payment, apply transition, insert review flag. Commit, then 200 |
| Recovery item | Claim with `FOR UPDATE SKIP LOCKED` and stamp `last_recovery_check_at` (short T) | `get_order` / replay create / re-send capture | Lock and re-read, then apply |

On a crash between T1 and T2, the persisted intent (request IDs, `processing`) lets the worker
finish the job. Customer retries hit the idempotency record. That record is either replayed, or
completed lazily once the payment is final.

### 3. Idempotency

The full design is in research R6. In short:

- Keys are scoped by (operation, target).
- The stored HTTP status and body are replayed.
- Concurrent duplicates get `409 request_in_progress` with `Retry-After: 2`.
- A new key on an active attempt is mapped to that attempt.
- `PayPal-Request-Id` values are persisted **before** the first PayPal call and reused for
  every retry and for recovery. PayPal's single capture per order is a second line of defense.

### 4. Webhook verification

The full design is in research R8 and R11, and the mapping is in
[paypal-integration.md](contracts/paypal-integration.md).

- The handler reads the raw body bytes and verifies them by postback.
- A forged event returns 400 and leaves only a security audit entry. No `webhook_events` row is
  written, which prevents deduplication poisoning.
- Verification unavailable or a processing error returns 503 with a rollback, and PayPal
  redelivers.
- The handler is never rate limited.

### 5. Failure recovery

The rule table is in research R9. The worker runs every 60 s:

- It claims batches with SKIP LOCKED and calls PayPal outside transactions.
- It applies outcomes through `transition()`.
- After 24 h it flags payments for manual review once, and keeps checking them.
- It never initiates a capture the customer did not request. Re-sending a capture after a lost
  response reuses the customer's original capture request ID.

### 6. PayPal integration

The contract, retry and timeout policy, request shape, and response mapping are in
[paypal-integration.md](contracts/paypal-integration.md) and research R7.

### 7. Testing

The strategy is in research R14, and the runnable checks are in [quickstart.md](quickstart.md).
Coverage by risk:

- **Concurrency**: threaded tests on real PostgreSQL for same-key and conflicting-key races,
  capture racing a webhook, and multiple workers using SKIP LOCKED.
- **Crash windows**: fault injection between T1 and T2 through the fake gateway's "response
  lost" mode, followed by a worker run.
- **Security**: forged webhooks, ID enumeration (identical 404s), operator lockout, and a
  redaction scan over captured logs and responses.
- **Migrations**: upgrade → downgrade → upgrade, plus an autogenerate diff, on PostgreSQL in
  CI.

## Architectural Tradeoffs

| Decision | Benefit | Cost / accepted risk |
|---|---|---|
| Modular monolith, layer-first (R2) | One deployable. Import rules are easy to enforce. The worker reuses the services | Module boundaries inside a layer depend on convention, not tooling |
| Sync stack (R1) | Simple transactions and locks; easy threaded concurrency tests | Lower per-process concurrency. Revisit if SC-006 is missed |
| Pessimistic locks (R5) | Gives "first commit wins, others re-evaluate" (FR-024) directly | Lock contention on hot orders, which is negligible at MVP scale |
| T1/PayPal/T2 instead of an outbox (R4) | Synchronous approval link and capture result for the customer; short locks | Crash windows depend on the recovery worker, with a 10-min threshold before resolution |
| Postback webhook verification (R8) | No certificate handling | Depends on PayPal's verify API. Mitigated by 503 and redelivery, and by recovery polling |
| Not storing the raw webhook payload (R11) | No payer PII at rest (FR-019) | Less forensic detail; only selected fields are kept |
| In-memory rate limiter (R12) | No extra infrastructure | Correct only with a single API replica |
| DB trigger for append-only audit (R10) | Enforced even against application bugs; testable | Alembic must manage the trigger explicitly (raw SQL in the migration) |

## Unresolved Risks & Spec Alignment Items

| ID | Risk / item | Impact | Mitigation / action needed |
|---|---|---|---|
| K1 | **Resolved 2026-12-07.** FR-048 recovery replays `create_order` with the same `PayPal-Request-Id`, which returns the existing order or creates it once | Low. No money moves, and the window still applies | FR-048 amended by the user (option a). Implemented by T080 and T084 |
| K2 | **Resolved 2026-12-07.** The approval window is 2 h 45 min (maximum 2 h 50 min) because PayPal keeps an order capturable for only 3 h | Low | FR-010 amended by the user (option a). Implemented by T021 and T041 |
| K3 | PayPal keeps idempotency keys for 6 h (verified for capture; unconfirmed for create). After 6 h, a replay could create a duplicate PayPal order | Low. All replays happen within minutes, the max window is under 3 h, and the unique `paypal_order_id` plus one active attempt prevent double charging | Confirm in Tier 2 (quickstart § 5) |
| K4 | Webhooks cannot be tested end to end locally without a public tunnel. Simulator events cannot be verified | Medium for Tier 2 effort | Tier 1 covers all mapping with fakes. Tier 2 needs a tunnel and real Sandbox transactions |
| K5 | If PayPal's verify API is down for a long time, webhooks pile up as 503s | Low | Recovery polling still resolves payments. Local certificate verification is a possible improvement later |
| K6 | The in-memory rate limiter and token cache assume one API replica | Low (MVP) | Document it. Move to a DB- or Redis-backed limiter before scaling out |
| K7 | Exact PayPal issue and event names (`INSTRUMENT_DECLINED`, `ORDER_ALREADY_CAPTURED`, `PAYMENT.CAPTURE.DECLINED`) and Sandbox negative-testing mechanics are not yet verified | Medium. Unknown codes would map to "ambiguous → processing" (safe) and be resolved by recovery | Confirm in Tier 2. Unknown 4xx issue codes fall back to `processing` plus recovery, never to `completed` |
| K8 | The circular FK `orders.paid_payment_id ↔ payments.order_id` | Low | Create it with `use_alter` (deferred FK) in the migration |
| K9 | Clock skew between the service and PayPal around the approval window | Low | Use database time. The window is anchored to PayPal's `create_time` when present, and has a 15-min margin to PayPal's limit |

## Constitution Check: Post-Design Re-evaluation

Re-checked against the Phase 1 artifacts:

- **I**: Every table, endpoint and mapping row cites FR/ERR IDs. K1 and K2 were surfaced, then
  resolved by user-approved spec amendments. ✅
- **II**: The ports in `domain/ports.py` and the composition roots in `api/deps.py` and
  `worker/main.py` match the import contracts. ✅
- **III**: data-model.md CHECKs and partial indexes encode INV-001 to INV-004 and INV-006.
  [paypal-integration.md](contracts/paypal-integration.md) maps every PayPal outcome to a
  valid transition or to `requires_review`. No path leads to `completed` without a matching
  capture the service requested. ✅
- **IV**: openapi.yaml exposes no secret fields. Operator auth uses a header key that is never
  logged. Webhooks are verified before any database write. ✅
- **V**: Each webhook is handled in a single transaction. 503 on failure. Migrations include
  the trigger and a downgrade. ✅
- **VI**: quickstart.md separates Tier 1 and Tier 2. The guard and the default marker
  exclusion are specified. ✅
- **VII**: Audit entries carry a correlation ID and a source. Logging is redacted. Health
  endpoints are specified. ✅

**Gate result (post-design)**: PASS. K1 and K2 are resolved (FR-048 and FR-010 amended by
the user).

## Complexity Tracking

No constitution violations. Two items look like added complexity but follow directly from
requirements:

- The separate worker process is required by FR-031 and Constitution V.
- The DB trigger is required by Constitution VII's "0 UPDATE/DELETE paths" criterion.
