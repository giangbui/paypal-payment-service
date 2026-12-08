---

description: "Task list for 001-paypal-payment-mvp"
---

# Tasks: PayPal Sandbox Payment Service MVP

**Input**: Design documents from `specs/001-paypal-payment-mvp/`

**Prerequisites**: [plan.md](plan.md), [spec.md](spec.md), [research.md](research.md),
[data-model.md](data-model.md), [contracts/openapi.yaml](contracts/openapi.yaml),
[contracts/paypal-integration.md](contracts/paypal-integration.md), [quickstart.md](quickstart.md)

**Tests**: REQUIRED. Constitution VI makes test-first development non-negotiable for payment logic.
Within every phase, test tasks come before the implementation tasks they cover, and each test
MUST be run and seen to fail before the implementation is written. All tests here are Tier 1
(isolated) unless marked `sandbox_e2e`.

**Organization**: Tasks are grouped by user story (spec.md US1–US7) so that each story can be
implemented and tested on its own once the Foundational phase is complete.

**Spec-alignment items (plan.md K1, K2)**: resolved 2026-12-07. FR-048 (recovery replays the
create request) and FR-010 (approval window 2 h 45 min) were amended in spec.md, and the tasks
below implement the amended text.

**Design review (plan.md § Design Review, pstack interrogate)**: findings V1–V5 resolved
2026-12-08 in plan.md, data-model.md, research.md and contracts/paypal-integration.md. The
tasks below were updated to match: T017, T021, T028, T029, T041, T043, T048, T051, T052, T063,
T068, T069, T074, T078, T080, T081, T083, T084, T087.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an incomplete task)
- **[Story]**: The user story the task belongs to (US1–US7)
- Paths are relative to the repository root (single project, as in plan.md)

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project skeleton, tooling and quality gates (Constitution II, VI)

- [ ] T001 Create the package and test skeleton from plan.md § Project Structure, with `__init__.py` files: `src/payment_service/{domain,services,repositories,integrations/paypal,api/routes,observability,worker}/`, `tests/{unit,integration,contract,e2e_sandbox,fakes,fixtures/paypal}/`, `migrations/versions/`, `scripts/`
- [ ] T002 Create `pyproject.toml` with:
  - runtime deps: fastapi, uvicorn, pydantic, pydantic-settings, sqlalchemy>=2, psycopg[binary]>=3, alembic, httpx, structlog;
  - dev deps: pytest, pytest-cov, pytest-socket, respx, openapi-core, ruff, mypy, import-linter;
  - pytest config: `addopts = "-m 'not sandbox_e2e'"`, marker `sandbox_e2e`, coverage `fail_under = 80`;
  - mypy `strict = true` for `src/`;
  - a ruff banned-API rule for `os.environ` and `os.getenv` outside `src/payment_service/config.py` (Constitution II).
- [ ] T003 [P] Create `Dockerfile` (python:3.12-slim, installs the package, non-root user, default command `uvicorn payment_service.main:create_app --factory`)
- [ ] T004 [P] Create `compose.yaml` with these services:
  - `db` and `db-test` (postgres:16, separate volumes);
  - `api` (port 8000);
  - `worker` (`python -m payment_service.worker`);
  - `test` (runs ruff, mypy, lint-imports and pytest against `db-test`, on a network that only reaches `db-test`).
- [ ] T005 [P] Create `.env.example` with every setting from research.md R13. Use placeholder values only, with no secrets. Add `.env` to `.gitignore`.
- [ ] T006 [P] Create `.importlinter` containing the six layer contracts from plan.md § Project Structure.
- [ ] T007 [P] Create `alembic.ini` and `migrations/env.py`. Take the database URL from `payment_service.config` and the target metadata from `payment_service.repositories.models`.
- [ ] T008 [P] Create `scripts/check_migrations.sh` (`alembic upgrade head`, then `downgrade base`, then `upgrade head`, then `alembic check`) and `scripts/check_coverage.sh`. The coverage script enforces ≥ 90% line coverage for `services/` and `integrations/paypal/` and ≥ 80% overall, and reports branch coverage (Constitution VI).
- [ ] T009 [P] Create `.github/workflows/ci.yml` with these jobs:
  - ruff, mypy, lint-imports;
  - gitleaks;
  - a grep that fails if `api-m.paypal.com` appears anywhere outside `specs/` (FR-039);
  - the migrations check;
  - Tier 1 pytest with coverage on a PostgreSQL 16 service.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Domain, schema, the single status writer, audit, the PayPal client, the app
skeleton and the test harness. Every story depends on these.

**⚠️ CRITICAL**: No user story work can begin until this phase is complete.

### Tests for Foundational (write first, must fail)

- [ ] T010 [P] Create `tests/conftest.py` (test infrastructure; Constitution VI) with:
  - `pytest-socket` blocking all network except the `db-test` host;
  - a migrated test database with per-test cleanup;
  - the Tier 2 guard: `sandbox_e2e` tests abort before any request unless `RUN_SANDBOX_E2E=1` is set, the Sandbox credentials are present, and the base URL is the Sandbox URL (Constitution VI).
- [ ] T011 [P] Test the Tier 2 guard and default marker exclusion. The default run must collect 0 `sandbox_e2e` tests, and the guard must abort when the flag, credentials or Sandbox URL are missing. File: `tests/unit/test_tier2_guard.py` (test infrastructure; Constitution VI).
- [ ] T012 [P] Test exact `Decimal` totals: line total = unit price × quantity, order total = sum, no float, 2 decimal places, USD only. File: `tests/unit/test_money.py` (FR-002, research R3).
- [ ] T013 [P] Test public ID generation and validation: `ord_`, `pay_` and `prd_` prefixes, 22 base64url characters, ≥ 128 bits of entropy, not sequential, and malformed IDs rejected. File: `tests/unit/test_ids.py` (FR-018).
- [ ] T014 [P] Test the state machine. Every allowed transition in data-model.md § Payment state machine succeeds. At least one disallowed transition per status is rejected. `requires_review` maps to the customer-facing `processing`. File: `tests/unit/test_state_machine.py` (INV-005, FR-017).
- [ ] T015 [P] Test settings in `tests/unit/test_config.py` (FR-039, FR-040, FR-045):
  - secrets are `SecretStr` and never appear in `repr`;
  - a non-Sandbox `PAYPAL_BASE_URL` marks the service not ready;
  - an operator key shorter than 32 characters is invalid;
  - a previous operator key is accepted.
- [ ] T016 [P] Test logging in `tests/unit/test_logging.py` (FR-041, FR-042, Constitution VII):
  - JSON output contains `correlation_id`;
  - the redaction processor drops keys matching secret, token, authorization, key, email and payer patterns.
- [ ] T017 [P] Test the schema constraints on real PostgreSQL in `tests/integration/test_schema_constraints.py`:
  - currency CHECKs on data-model.md `products.currency`, `orders.currency` and `payments.currency`;
  - data-model.md `order_lines.quantity` range and `order_lines.line_total` equality;
  - data-model.md `orders.total_amount` bounds, and the `orders.status`/`orders.paid_payment_id` and `orders.status`/`orders.paid_at` consistency CHECKs;
  - data-model.md `payments.status` value CHECK, and `payments.amount > 0`;
  - the two partial unique indexes on data-model.md `payments.order_id`;
  - the completed-evidence CHECK on `payments.paypal_capture_id`, `payments.captured_amount`, `payments.captured_currency`, `payments.capture_requested_at` and `payments.paypal_capture_request_id`, including the NULL cases (a completed row with NULL `captured_amount` must be rejected);
  - the processing CHECK on `payments.capture_requested_at` and `payments.paypal_capture_request_id`, and the `payments.paypal_order_id` CHECK from `approved` onward;
  - the composite FK from data-model.md `payments.amount` to `orders.total_amount` (a payment amount different from the order total is rejected, and the order total cannot change once a payment exists);
  - the composite FK on data-model.md `orders.paid_payment_id` (an order paid by another order's payment is rejected);
  - the deferred `order_paid_pairing` trigger: a completed payment whose order stays unpaid, an order paid by a failed payment, and a paid order whose payment leaves `completed` are each rejected at commit, while the normal flow (insert → approved → processing → completed + order paid in one transaction) commits;
  - the `audit_entries` status-change CHECK on `audit_entries.from_status` and `audit_entries.to_status`;
  - the immutability triggers, which make UPDATE, DELETE, `TRUNCATE` and `TRUNCATE payments CASCADE` raise (INV-001, INV-002, INV-003, INV-006, FR-012, FR-037; plan.md § Design Review V2, V5).
- [ ] T018 [P] Test `transition()` in `tests/integration/test_transitions.py` (INV-005, INV-007, FR-013, FR-035):
  - each transition writes exactly one `status_change` audit entry in the same transaction;
  - a rollback leaves neither the change nor the entry;
  - `→ completed` sets the order paid;
  - `→ requires_review` sets `orders.review_hold`;
  - an invalid transition raises with no writes.
- [ ] T019 [P] Test the PayPal client contract with `respx` in `tests/contract/test_paypal_client.py` (FR-019, FR-025, FR-039, R7):
  - OAuth token cached and refreshed 5 min before expiry;
  - a 5 s connect and 15 s read timeout on every call;
  - retries happen only on transport errors, 5xx and 429, at most 3 attempts, always with the same `PayPal-Request-Id`;
  - 4xx other than 429 is never retried;
  - the base URL is fixed;
  - payer fields are absent from the mapped results.

  Fixtures go in `tests/fixtures/paypal/`.
- [ ] T020 [P] Test health and the error envelope in `tests/contract/test_health_and_errors.py` (FR-042, FR-043):
  - `/health/live` returns 200;
  - `/health/ready` returns 200 with the database up and 503 with failing `checks` when it is down;
  - every response has an `X-Correlation-ID` header;
  - error bodies match `Error` in `contracts/openapi.yaml`.

### Implementation for Foundational

- [ ] T021 Implement `Settings` in `src/payment_service/config.py`. It holds all the R13 settings, the thresholds (recovery threshold 10 min, configurable 1–60 min, max recovery 24 h, idempotency retention 24 h, approval window 2 h 45 min with a 2 h 50 min maximum, create lease 90 s per research R6) and the FR-051 rate-limit defaults. It exposes readiness facts: the Sandbox URL in use, credentials present, webhook ID present, and operator key validity (FR-039, FR-040, FR-045).
- [ ] T022 [P] Implement structlog JSON logging in `src/payment_service/observability/logging.py`, with a redaction processor and a `contextvars` correlation ID (FR-041, FR-042).
- [ ] T023 [P] Implement `Money` and the order-total computation in `src/payment_service/domain/money.py` (FR-002, R3).
- [ ] T024 [P] Implement public ID generation and validation, the 128-bit IDs of data-model.md `products.public_id`, `orders.public_id` and `payments.public_id`, in `src/payment_service/domain/ids.py` (FR-018).
- [ ] T025 [P] Implement `PaymentStatus`, the transition table and the customer-facing mapping in `src/payment_service/domain/states.py`. Use the values of data-model.md `payments.status` and `orders.status`, and the table in data-model.md § Payment state machine (INV-005, FR-017).
- [ ] T026 [P] Implement the domain errors in `src/payment_service/domain/errors.py`. Each maps 1:1 to the `Error.code` values in `contracts/openapi.yaml` and to the ERR-### IDs (ERR-001 to ERR-019; infrastructure).
- [ ] T027 Implement the ports in `src/payment_service/domain/ports.py`. They are typed `Protocol`s: `PayPalGateway` and its result and error types exactly as in `contracts/paypal-integration.md`, plus `Clock`, `IdGenerator`, the repository protocols and `UnitOfWork` (FR-025; Constitution II; infrastructure).
- [ ] T028 Implement the SQLAlchemy ORM models for all eight entities in `src/payment_service/repositories/models.py`. Every column, type, nullability and CHECK must match data-model.md (`products.*`, `orders.*`, `order_lines.*`, `payments.*`, `idempotency_keys.*`, `webhook_events.*`, `audit_entries.*`, `review_flags.*`). Make `orders.paid_payment_id` a `use_alter` composite FK `(paid_payment_id, id) → payments (id, order_id)`, deferrable (plan K8), and declare the composite FK from `payments.(order_id, amount, currency)` to `orders.(id, total_amount, currency)` (INV-001, INV-002, INV-003, INV-006).
- [ ] T029 Create the Alembic migration `migrations/versions/0001_initial.py` (INV-001, INV-003, FR-037; infrastructure) with:
  - all tables, CHECKs and unique constraints from data-model.md;
  - the partial unique indexes on data-model.md `payments.order_id`;
  - the `(status, updated_at)` index on data-model.md `payments.status`;
  - the `audit_entries_immutable` row trigger and the `audit_entries_no_truncate` statement trigger in raw SQL;
  - the deferred `order_paid_pairing` constraint trigger on `orders` and `payments`, in raw SQL (INV-006);
  - the composite FKs and unique keys of data-model.md `payments.amount` and `orders.paid_payment_id` (the latter deferred);
  - a complete `downgrade()` (Constitution V).
- [ ] T030 [P] Implement the engine, session factory and `UnitOfWork` (READ COMMITTED, explicit commit and rollback) in `src/payment_service/repositories/session.py` (FR-013, INV-007; infrastructure).
- [ ] T031 [P] Implement an insert-only audit repository in `src/payment_service/repositories/audit_repo.py`. It writes data-model.md `audit_entries.kind`, `audit_entries.event_type`, `audit_entries.source`, `audit_entries.correlation_id`, `audit_entries.client_reference`, `audit_entries.details` (no PII), `audit_entries.payment_id`, `audit_entries.order_id`, `audit_entries.paypal_reference` and `audit_entries.created_at`, and provides an ordered history query per payment (FR-035, FR-036, FR-038).
- [ ] T032 Implement `transition(payment, to, source, evidence, ctx)` in `src/payment_service/services/transitions.py`. It is the only writer of data-model.md `payments.status` and increments `payments.version`. It applies the order side effects to data-model.md `orders.status`, `orders.paid_payment_id`, `orders.paid_at` and `orders.review_hold`, and writes one audit entry through the audit port (INV-005, INV-007, FR-013).
- [ ] T033 [P] Implement the test fakes: `FakePayPalGateway` in `tests/fakes/paypal.py`, and `FakeClock` and `FakeIds` in `tests/fakes/system.py` (FR-025, FR-030; test infrastructure). The fake gateway must:
  - replay results for a repeated `PayPal-Request-Id`;
  - allow one capture per order (`ORDER_ALREADY_CAPTURED`);
  - support scripted outcomes for every row in `contracts/paypal-integration.md`;
  - support "response lost after success" and "verify unavailable" modes.
- [ ] T034 [P] Implement the OAuth token cache in `src/payment_service/integrations/paypal/auth.py`: lock-protected, refreshed 5 min early (FR-025, FR-041).
- [ ] T035 [P] Implement the mapping from PayPal JSON to typed results in `src/payment_service/integrations/paypal/mapping.py`. It drops payer, `payment_source` and shipping data, and maps issue codes to `PayPalRejected` (FR-019).
- [ ] T036 Implement `PayPalClient` (the `PayPalGateway` implementation) in `src/payment_service/integrations/paypal/client.py`. It covers `create_order`, `get_order`, `capture_order` and `verify_webhook`, with the request shapes, timeouts and retry policy in `contracts/paypal-integration.md`. The base URL is the fixed Sandbox URL (FR-025, FR-039).
- [ ] T037 [P] Implement the domain-error → HTTP mapping and the `Error` envelope with `correlation_id` in `src/payment_service/api/errors.py`, following `contracts/openapi.yaml` (FR-042, ERR-001 to ERR-019).
- [ ] T038 [P] Implement the correlation middleware in `src/payment_service/api/middleware.py`. It generates an ID per request, sets the contextvar and the `X-Correlation-ID` header, and records `X-Client-Reference` only if it is at most 64 characters of `[A-Za-z0-9_-]`, which also bounds data-model.md `audit_entries.client_reference` (FR-042).
- [ ] T039 Implement the app factory in `src/payment_service/main.py` (middleware, exception handlers, routers), the composition-root skeleton in `src/payment_service/api/deps.py`, and `/health/live` and `/health/ready` in `src/payment_service/api/routes/health.py`. Readiness checks the database, the Sandbox URL, credentials, webhook ID and operator key (FR-043).

**Checkpoint**: The foundation is ready. T010–T020 pass, `scripts/check_migrations.sh` passes,
and lint-imports reports 0 violations.

---

## Phase 3: User Story 1 - Pay for an order with PayPal (Priority: P1) 🎯 MVP

**Goal**: Catalog → immutable order → initiate → approval in PayPal Checkout → explicit capture →
order paid, for exactly the server total.

**Independent Test**: With `FakePayPalGateway` and real PostgreSQL, create an order (2×10.00 +
1×5.25 = 25.25), initiate, simulate approval, and capture. The order is `paid` exactly once with
a payment of exactly 25.25. A decline makes the payment `failed`, and a new attempt can then
succeed (spec US1-1 to US1-10).

### Tests for User Story 1 (write first, must fail)

- [ ] T040 [P] [US1] Test order creation in `tests/unit/test_ordering_service.py`: snapshot of name and price, total 25.25, rejection of an unknown or inactive product, quantity outside 1–100, more than 20 lines, or a total above 10,000.00 (ERR-015), and no update path (FR-001, FR-002, FR-008).
- [ ] T041 [P] [US1] Test initiation in `tests/unit/test_payments_initiate.py` (FR-004, FR-005, FR-006, FR-044, FR-048):
  - T1 persists the payment as `awaiting_approval` with `paypal_create_request_id` **before** the gateway call;
  - T2 stores `paypal_order_id`, `approval_url` and `approval_expires_at` (create time + 2 h 45 min);
  - unknown order → ERR-001;
  - paid order → ERR-002;
  - zero total → ERR-004;
  - `review_hold` → `order_under_review`;
  - an active attempt is returned instead of creating a new one;
  - the create response is lost → 503 `provider_unavailable`, not stored; a retry with the same key re-sends `create_order` with the same `paypal_create_request_id` and gets 201 **with** `approval_url`; PayPal holds 1 order;
  - a retry while `payments.create_lease_expires_at` is in the future → 409 `request_in_progress`, no gateway call;
  - a new key (FR-049) on an attempt whose reference is not yet known never stores a body without `approval_url`, and returns the link once known (plan.md § Design Review V1; research R6).
- [ ] T042 [P] [US1] Test capture in `tests/unit/test_payments_capture.py`. Cover every row of the capture result mapping in `contracts/paypal-integration.md`:
  - COMPLETED → completed and order paid;
  - PENDING → processing;
  - DECLINED or `INSTRUMENT_DECLINED` → failed;
  - `ORDER_ALREADY_CAPTURED` → re-read and apply;
  - amount mismatch → requires_review;
  - timeout → processing.

  Also cover these cases:
  - the approval check runs first when the local status is `awaiting_approval`, and gives ERR-005 when PayPal does not show the order approved;
  - a final status returns the recorded outcome with no gateway call (ERR-006);
  - a failed attempt allows a new attempt that completes (FR-007, FR-009, FR-011 to FR-015, ERR-006, ERR-009).
- [ ] T043 [P] [US1] Test the redirects in `tests/unit/test_checkout_redirects.py` (FR-009, FR-034, FR-046):
  - return → approval check only, never a capture;
  - cancel → `cancelled` if PayPal shows the order not approved, `approved` if it shows it approved, unchanged if PayPal is unreachable;
  - a local `approved` payment whose PayPal order is `VOIDED` or not found, inside the window → unchanged (contracts/paypal-integration.md order status mapping; plan.md § Design Review V4).
- [ ] T044 [P] [US1] Test the API contract in `tests/contract/test_orders_payments_api.py` (FR-003, FR-020, ERR-003, ERR-015):
  - `POST /v1/orders`, `POST /v1/orders/{id}/payments`, `POST /v1/payments/{id}/capture` and `GET /v1/checkout/{return,cancel}` validate against `contracts/openapi.yaml`;
  - any `amount`, `price`, `currency`, `total` or `value` key at any depth → 422 `amount_fields_not_accepted`;
  - a non-empty body on initiate or capture → 422;
  - a missing or invalid `Idempotency-Key` → 422 `invalid_request`.
- [ ] T045 [P] [US1] Test the full pay flow in `tests/integration/test_pay_flow.py` with real PostgreSQL and the fake gateway: create → initiate → approve → capture. Exactly 1 completed payment exists; `payments.captured_amount` equals `orders.total_amount`; the order becomes paid in the same transaction as the payment completes. A tampered-amount request at every step leaves the charged amount equal to `orders.total_amount` (INV-001, INV-002, INV-003, FR-013, SC-004).

### Implementation for User Story 1

- [ ] T046 [P] [US1] Implement the products repository in `src/payment_service/repositories/products_repo.py`. It lists active products and fetches by public ID, using data-model.md `products.public_id`, `products.name`, `products.unit_price`, `products.currency` and `products.active` (FR-001, FR-002).
- [ ] T047 [P] [US1] Implement the orders repository in `src/payment_service/repositories/orders_repo.py`. It inserts an order with data-model.md `orders.total_amount` (≤ 10,000.00) and `orders.currency`, and its snapshotted lines (data-model.md `order_lines.order_id`, `order_lines.product_id`, `order_lines.line_no`, `order_lines.product_name`, `order_lines.unit_price`, `order_lines.quantity`, `order_lines.line_total`), and provides `get_for_update`. It has no general update method (FR-008).
- [ ] T048 [P] [US1] Implement the payments repository in `src/payment_service/repositories/payments_repo.py`. It provides insert, get by public ID or `paypal_order_id`, `lock_order_then_payment()` (the only way to lock a payment: plain read for `order_id`, then `orders` FOR UPDATE, then `payments` FOR UPDATE; research R5), the active-attempt lookup, the create-lease take and clear on data-model.md `payments.create_lease_expires_at`, and setters for data-model.md `payments.paypal_create_request_id`, `payments.paypal_order_id`, `payments.approval_url`, `payments.approval_expires_at`, `payments.paypal_capture_request_id`, `payments.capture_requested_at`, `payments.paypal_capture_id`, `payments.captured_amount`, `payments.captured_currency` and `payments.failure_reason`. It sets data-model.md `payments.amount` and `payments.currency` from `orders.total_amount` at initiation (INV-002). All status changes go only through `transition()` (FR-005, FR-006, FR-013, FR-024, FR-048).
- [ ] T049 [P] [US1] Implement the catalog service in `src/payment_service/services/catalog.py` (FR-001).
- [ ] T050 [US1] Implement the ordering service in `src/payment_service/services/ordering.py`: validation bounds, `Money` totals, an immutable insert, and `get_order` (FR-002, FR-004, FR-008).
- [ ] T051 [US1] Implement `initiate_payment` in `src/payment_service/services/payments.py`, using the T1/PayPal/T2 pattern of plan.md § Design 2. Send `custom_id` and `invoice_id` set to the payment's public ID. T1 sets the create lease. On `PayPalUnavailable`, clear the lease, return a retryable `provider_unavailable` that is not stored as the key's outcome, and leave the attempt `awaiting_approval`. T2 calls `lock_order_then_payment()` (research R5, R6) (FR-005, FR-006, FR-048, ERR-011).
- [ ] T052 [US1] Implement `check_approval` and `check_cancel` in `src/payment_service/services/payments.py`, following the order status mapping table in `contracts/paypal-integration.md`. Each applies its result in a T2 that calls `lock_order_then_payment()` (research R5) (FR-009, FR-046).
- [ ] T053 [US1] Implement `capture_payment` in `src/payment_service/services/payments.py` (FR-011 to FR-015, FR-044):
  - T1: approval check if needed, then → processing with `capture_requested_at` and a new `paypal_capture_request_id`;
  - call PayPal;
  - T2: map the outcome per `contracts/paypal-integration.md`.
- [ ] T054 [P] [US1] Implement the request and response schemas in `src/payment_service/api/schemas.py`: `CreateOrderRequest` (extra fields forbidden), `EmptyObject`, a recursive amount-key detector raising `amount_fields_not_accepted`, `Idempotency-Key` header validation, and serialization of `Payment` and `Order` per `contracts/openapi.yaml` (FR-003, FR-020).
- [ ] T055 [US1] Implement `GET /v1/products` in `src/payment_service/api/routes/catalog.py` and `POST /v1/orders` in `src/payment_service/api/routes/orders.py` (FR-001, FR-002, FR-003, ERR-015).
- [ ] T056 [US1] Implement `POST /v1/orders/{order_id}/payments` and `POST /v1/payments/{payment_id}/capture` in `src/payment_service/api/routes/payments.py`. Capture returns 200 for a final status and 202 for processing (FR-005, FR-011, FR-020, FR-030).
- [ ] T057 [US1] Implement `GET /v1/checkout/return` and `GET /v1/checkout/cancel` in `src/payment_service/api/routes/checkout.py`, with a 303 redirect to `STOREFRONT_RESULT_URL` when set and JSON otherwise (research R15) (FR-009, FR-046).
- [ ] T058 [US1] Wire the real adapters (`PayPalClient`, repositories, `SystemClock`, `SecureIds`) into the services in `src/payment_service/api/deps.py`, and add a `seed` command that inserts the demo catalog in `src/payment_service/seed.py` (FR-001, FR-039).

**Checkpoint**: US1 is complete and testable on its own. T040–T045 pass.

---

## Phase 4: User Story 2 - Check payment status (Priority: P1)

**Goal**: Truthful, non-enumerable status for payments and orders.

**Independent Test**: Seed payments in every status directly in the database. `GET` each one by
payment ID and by order ID. Statuses and amounts match, `requires_review` shows as `processing`,
malformed and unknown IDs give identical 404 responses, and no secret or PII appears (spec
US2-1 to US2-6).

### Tests for User Story 2 (write first, must fail)

- [ ] T059 [P] [US2] Test the status contract in `tests/contract/test_status_api.py` (FR-016 to FR-019, SC-004):
  - `GET /v1/payments/{id}` and `GET /v1/orders/{id}` validate against `contracts/openapi.yaml` for every status;
  - `requires_review` is serialized as `processing`;
  - `completed` and `failed` appear only when PayPal evidence exists;
  - malformed, unknown and non-existent IDs give byte-identical 404 bodies, apart from `correlation_id`;
  - responses contain no PayPal IDs, secrets or payer fields.
- [ ] T060 [P] [US2] Test `GET /v1/orders/{id}` in `tests/integration/test_status_queries.py`: it returns `paid` together with the completed payment, and otherwise the active or most recent attempt (FR-016).

### Implementation for User Story 2

- [ ] T061 [US2] Implement `get_payment_status` and `get_order_status` in `src/payment_service/services/payments.py`. Choose the order's displayed payment as the completed one, else the active one, else the most recent (FR-016, FR-017).
- [ ] T062 [US2] Implement `GET /v1/payments/{payment_id}` in `src/payment_service/api/routes/payments.py` and `GET /v1/orders/{order_id}` in `src/payment_service/api/routes/orders.py`. Validate the ID format before lookup, and return the same `not_found` error for every miss (FR-018).

**Checkpoint**: US1 and US2 both work on their own.

---

## Phase 5: User Story 3 - Safe retries and duplicate requests (Priority: P1)

**Goal**: Repeats of initiate or capture, sequential or concurrent, give one financial effect and
the same recorded outcome.

**Independent Test**: Send 100 duplicate initiate and capture requests (sequential and threaded)
against PostgreSQL with the fake gateway. The result is exactly 1 PayPal order and 1 capture,
every response is identical or `409 request_in_progress` followed by identical, and key reuse
with another target gives 422 (spec US3-1 to US3-8, SC-002).

### Tests for User Story 3 (write first, must fail)

- [ ] T063 [P] [US3] Test the idempotency service in `tests/unit/test_idempotency_service.py` (FR-020 to FR-023, FR-026, FR-049, INV-008, ERR-007, ERR-008):
  - keys are scoped by (operation, target);
  - a replay returns the stored status and body;
  - a different operation or target → `idempotency_key_conflict`;
  - an `in_progress` key → `request_in_progress` with `retry_after_seconds=2`;
  - capture: lazy completion once the linked payment is final;
  - initiate: an `in_progress` key completes as soon as the payment has `paypal_order_id` (for example recorded by recovery) or is final, and the stored body contains `approval_url`; it re-drives `create_order` when the create lease is free and answers 409 when it is held; `provider_unavailable` is never stored;
  - a new key on an active attempt maps to that attempt and follows the initiate rules;
  - after retention, a key is treated as new but cannot cause a second effect.
- [ ] T064 [P] [US3] Test same-key concurrency in `tests/integration/test_idempotency_concurrency.py`. Run 2–20 threads with the same key for initiate and for capture. Exactly 1 `create_order` or `capture_order` reaches the fake gateway, 1 transition and 1 audit entry are written, and all completed responses are identical (Constitution III, FR-023).
- [ ] T065 [P] [US3] Test conflicting-key concurrency in `tests/integration/test_conflicting_concurrency.py`. Run parallel initiates with different keys on one order, and parallel captures with different keys on one payment. At most 1 active attempt and at most 1 capture exist, the invariants hold, and the losers get the recorded outcome or a valid error (FR-024, INV-001, INV-004).
- [ ] T066 [P] [US3] Test SC-002 in `tests/integration/test_duplicate_load.py`: 100 mixed sequential and concurrent duplicates across initiate and capture. 0 orders are charged twice, and 100% of the outcomes match (SC-002).

### Implementation for User Story 3

- [ ] T067 [P] [US3] Implement the idempotency repository in `src/payment_service/repositories/idempotency_repo.py`. It does `insert … ON CONFLICT (key) DO NOTHING`, `get`, `complete`, and deletes expired rows while skipping non-final payments. It uses data-model.md `idempotency_keys.key`, `idempotency_keys.operation`, `idempotency_keys.target_public_id`, `idempotency_keys.state`, `idempotency_keys.payment_id`, `idempotency_keys.response_status`, `idempotency_keys.response_body`, `idempotency_keys.created_at` and `idempotency_keys.expires_at` (FR-026).
- [ ] T068 [US3] Implement the `begin`, `replay`, `complete`, `complete_lazily` and `cleanup_expired` services in `src/payment_service/services/idempotency.py`, with the separate capture and initiate completion rules of research R6 (FR-020, FR-021, FR-022, FR-023, FR-026, FR-048, FR-049).
- [ ] T069 [US3] Integrate idempotency into `initiate_payment` and `capture_payment` in `src/payment_service/services/payments.py`. The key is recorded in T1. A capture key is completed with the exact response in T2. An initiate key is completed only when the payment has its PayPal reference or a final status, and a `provider_unavailable` answer is not stored (research R6). For FR-049, a new key on an active attempt is bound to that attempt; it is completed with 200 and the approval link once the link is known.
- [ ] T070 [US3] Map `request_in_progress` to `409` with a `Retry-After` header and `idempotency_key_conflict` to 422, and make replays return the stored status code. Files: `src/payment_service/api/routes/payments.py` and `src/payment_service/api/errors.py` (FR-022, FR-023, ERR-007, ERR-008).

**Checkpoint**: US1–US3 (all P1) are complete. This is the MVP's core payment-safety slice.

---

## Phase 6: User Story 4 - Trustworthy PayPal notifications (Priority: P2)

**Goal**: Only verified webhooks change state, each at most once, in any order. Failures lead
PayPal to redeliver.

**Independent Test**: Post a valid event, a duplicate, a forged signature, missing headers,
"verify unavailable", an unknown payment, an amount mismatch, an unsupported type and an
out-of-order pair. Only the expected changes happen, each with the correct HTTP code (spec
US4-1 to US4-9).

### Tests for User Story 4 (write first, must fail)

- [ ] T071 [P] [US4] Test the webhook service in `tests/unit/test_webhook_service.py`. Cover every row of the webhook event mapping in `contracts/paypal-integration.md`, including stale events, an additional capture on a completed payment → review flag, unrequested capture → requires_review, and unsupported type → flagged (FR-028, FR-029, FR-044, FR-050, ERR-013, ERR-016).
- [ ] T072 [P] [US4] Test the webhook API in `tests/contract/test_webhook_api.py` (FR-027, FR-047, ERR-012, ERR-018, INV-009):
  - the raw body bytes reach `verify_webhook` unmodified;
  - `FAILURE` or missing transmission headers → 400, no `webhook_events` row, and a security audit event;
  - verification unavailable → 503 and no state change;
  - an exception during processing → 503 with full rollback;
  - a duplicate → 200 with no change.
- [ ] T073 [P] [US4] Test webhook processing on PostgreSQL in `tests/integration/test_webhook_processing.py` (FR-028, FR-029, FR-044, SC-003, SC-010):
  - a forged event with a real event's ID does not block the real event later (R11);
  - `PAYMENT.CAPTURE.COMPLETED` before `CHECKOUT.ORDER.APPROVED` ends `completed` with no backward transition;
  - an amount mismatch → `requires_review`, the order gets `review_hold`, and a new initiate → `order_under_review`.
- [ ] T074 [P] [US4] Test the race between a customer capture request and a verified `PAYMENT.CAPTURE.COMPLETED` for the same payment in `tests/integration/test_capture_webhook_race.py`. Also race a recovery T2 and a return redirect check on the same payment. Repeat at least 20 times. Exactly 1 transition to `completed` and 1 status-change audit entry are written, and no transaction fails with a deadlock (SQLSTATE `40P01`) (US3-9, FR-024, INV-007; plan.md § Design Review V3).

### Implementation for User Story 4

- [ ] T075 [P] [US4] Implement the webhook events repository in `src/payment_service/repositories/webhook_events_repo.py`. It inserts with a unique `paypal_event_id`, and stores only data-model.md `webhook_events.paypal_event_id`, `webhook_events.event_type`, `webhook_events.resource_type`, `webhook_events.resource_id`, `webhook_events.related_paypal_order_id`, `webhook_events.custom_id`, `webhook_events.amount`, `webhook_events.currency`, `webhook_events.resource_status`, `webhook_events.payment_id`, `webhook_events.processing_result` and `webhook_events.correlation_id`. It never stores the raw payload (FR-019).
- [ ] T076 [P] [US4] Implement the review flags repository in `src/payment_service/repositories/review_flags_repo.py`, using data-model.md `review_flags.reason`, `review_flags.payment_id`, `review_flags.webhook_event_id`, `review_flags.created_at` and `review_flags.resolved_at` (always NULL in the MVP), with a list query (FR-029, FR-033, FR-044).
- [ ] T077 [US4] Implement `raise_flag(reason, payment, event, ctx)` in `src/payment_service/services/review.py`. It inserts a flag, writes an audit `event` entry and emits a `CRITICAL` log line with the payment ID and correlation ID. Together these form the "operator alert" defined in spec.md Context (FR-033, FR-044, FR-050).
- [ ] T078 [US4] Implement `handle_webhook(headers, raw_body)` in `src/payment_service/services/webhooks.py` (FR-027 to FR-029, FR-047, FR-050):
  1. verify;
  2. in one transaction: look up the payment without a lock (`custom_id`, then the PayPal order ID), `lock_order_then_payment()`, then the dedupe insert, then apply the mapping table through `transition()` or `raise_flag` (research R5: no write that references the payment before the locks);
  3. commit.
- [ ] T079 [US4] Implement `POST /v1/webhooks/paypal` in `src/payment_service/api/routes/webhooks.py`. Read `await request.body()` raw, apply no rate limit, and map results to 200, 400 and 503 per `contracts/openapi.yaml` (FR-027, FR-047, FR-051, ERR-012, ERR-018).

**Checkpoint**: US4 works on its own using the fake gateway's verification modes.

---

## Phase 7: User Story 5 - Recover from ambiguous outcomes (Priority: P2)

**Goal**: A worker resolves every non-final payment from PayPal's truth, never captures on its
own initiative, and flags payments that stay unresolved.

**Independent Test**: In the fake gateway, script "capture succeeded, response lost". Capture
returns 202 `processing`. After a worker run, the payment is `completed` with the correct capture
ID and only 1 capture was made. Expiry, stale initiation, pending and 24-hour flag scenarios
behave as specified (spec US5-1 to US5-8, SC-005).

### Tests for User Story 5 (write first, must fail)

- [ ] T080 [P] [US5] Test the recovery rules in `tests/unit/test_recovery_rules.py`. Cover every row of research.md R9 with the fake gateway and fake clock (FR-010, FR-014, FR-030 to FR-034, FR-048, ERR-014):
  - stale `awaiting_approval` with no reference → replay create with the same request ID → reference recorded, or `failed` on a non-transient error;
  - window passed → `expired`, or `requires_review` if a capture is found;
  - `approved` within the window → no change, or `requires_review` on a capture; `approved` past the window with `VOIDED` or not found → `expired`;
  - the stale-create rule skips a payment whose create lease is held;
  - `processing` → completed, failed, unchanged (pending), or re-sent capture with the same capture request ID;
  - `processing` older than 24 h → one flag and one alert, status kept.
- [ ] T081 [P] [US5] Test crash windows in `tests/integration/test_crash_windows.py` (FR-025, FR-030, FR-048, ERR-010, ERR-011):
  - kill between T1 and T2 on capture → status stays `processing`, a customer retry with the same key → 409 or 202, and after the worker runs → `completed` with no second capture;
  - kill between T1 and T2 on initiate → a retry with the same key reuses the attempt, PayPal creates no second order, and the retry's response contains `approval_url`;
  - initiate with PayPal down, then the worker records the reference → the next same-key retry gets 201 with `approval_url` (not 409, not a stored 503) (FR-048, ERR-011, US5-6; plan.md § Design Review V1).
- [ ] T082 [P] [US5] Test the worker on PostgreSQL in `tests/integration/test_recovery_worker.py`. Two workers running at once with `SKIP LOCKED` process each payment once. Idempotency cleanup removes only expired keys whose payments are final. SC-005 timing is measured with the fake clock (SC-005).

### Implementation for User Story 5

- [ ] T083 [P] [US5] Add the recovery selection queries to `src/payment_service/repositories/payments_repo.py`. They claim batches by status and age with `FOR UPDATE SKIP LOCKED`, skip a stale `awaiting_approval` payment whose data-model.md `payments.create_lease_expires_at` is in the future, and stamp data-model.md `payments.last_recovery_check_at` and `payments.manual_review_flagged_at` (FR-031, FR-033, FR-048).
- [ ] T084 [US5] Implement the recovery rules in `src/payment_service/services/recovery.py`, exactly as in research.md R9: PayPal is queried outside any transaction, and outcomes are applied in a T2 that calls `lock_order_then_payment()` and then `transition()` and `raise_flag()`. The create replay takes the create lease first. Never start a capture the customer did not request (FR-030 to FR-034, FR-048).
- [ ] T085 [US5] Implement the worker loop in `src/payment_service/worker/main.py` and `src/payment_service/worker/__main__.py`. It runs every 60 s and acts as the worker's composition root, with graceful shutdown, a daily idempotency cleanup and a correlation ID per run (FR-042).

**Checkpoint**: US5 works on its own. Ambiguous payments always reach a final status or are
flagged.

---

## Phase 8: User Story 6 - Audit trail and operator access (Priority: P3)

**Goal**: Operators, authenticated by key, can reconstruct any payment's history and see every
item that needs review.

**Independent Test**: Run approve → capture → duplicate webhook. With a valid key, history lists
each transition once, in order, with its source and evidence. A missing or invalid key → 401
with no data. Key rotation works. A weak key → operator endpoints unavailable (spec US6-1 to
US6-6).

### Tests for User Story 6 (write first, must fail)

- [ ] T086 [P] [US6] Test the operator API in `tests/contract/test_operator_api.py` (FR-038, FR-045, ERR-017):
  - history and review items validate against `contracts/openapi.yaml`;
  - a missing or invalid `X-Operator-Key` → 401 with no payment data, recorded as a security event;
  - current and previous keys are both accepted, and a removed key is rejected;
  - a key shorter than 32 characters → 503, and readiness shows `operator_key: failing`.
- [ ] T087 [P] [US6] Test the audit trail in `tests/integration/test_audit_trail.py` (FR-035 to FR-037, SC-007, INV-007):
  - over a full flow, 100% of status changes have exactly one `status_change` entry, in time order;
  - non-status events (rejected webhook, idempotency conflict, flag) are recorded as `event`;
  - UPDATE, DELETE and TRUNCATE on `audit_entries` fail.

### Implementation for User Story 6

- [ ] T088 [US6] Implement `get_payment_history` and `list_review_items` in `src/payment_service/services/operator.py`. They expose data-model.md `payments.status` as `internal_status`, `payments.paypal_order_id` and `payments.paypal_capture_id`, plus the audit entries in time order (FR-038).
- [ ] T089 [US6] Implement the operator-key dependency in `src/payment_service/api/deps.py`. It does a constant-time comparison against the current and previous keys, returns 503 when no valid key is configured, and records a security audit event on failure (FR-045).
- [ ] T090 [US6] Implement `GET /v1/operator/payments/{payment_id}/history` and `GET /v1/operator/review-items` in `src/payment_service/api/routes/operator.py` (FR-038, FR-045).

**Checkpoint**: US6 works on its own.

---

## Phase 9: User Story 7 - Safe Sandbox-only operation (Priority: P3)

**Goal**: Misconfiguration blocks payments. Live PayPal cannot be used. No secrets leak. Rate
limits hold. Every log and audit entry can be traced to a request.

**Independent Test**: Start with missing credentials, a live URL or a weak key → readiness 503
and payment operations refused without contacting PayPal. Exceed the limits → 429. A full flow's
logs, responses and audit entries carry correlation IDs and contain no secret, token, key or PII
(spec US7-1 to US7-7, SC-008).

### Tests for User Story 7 (write first, must fail)

- [ ] T091 [P] [US7] Test the readiness gate in `tests/contract/test_readiness_gate.py` (FR-039, FR-040, FR-043):
  - missing credentials or webhook ID, or a non-Sandbox `PAYPAL_BASE_URL` → `/health/ready` 503;
  - initiate and capture → 503 `service_not_ready`, with 0 gateway calls;
  - a valid config → 200.
- [ ] T092 [P] [US7] Test rate limits in `tests/contract/test_rate_limits.py` (FR-051, ERR-019):
  - the 31st mutation and the 121st status query within a minute from one address → 429 with `Retry-After`;
  - 10 invalid operator keys → a 15-minute lockout that blocks even a valid key and is recorded as a security event;
  - the webhook route is never limited.
- [ ] T093 [P] [US7] Test correlation IDs in `tests/integration/test_correlation.py` (FR-042). Over initiation, capture, a webhook and a recovery run, every log line and audit entry carries the correlation ID of its originating request, event or run. An invalid `X-Client-Reference` is ignored.
- [ ] T094 [P] [US7] Write a leak scan in `tests/integration/test_secret_leak_scan.py` (FR-019, FR-041, SC-008). Run a full flow while capturing all logs, responses and audit `details`. Assert 0 occurrences of the client secret, access token, operator keys, and payer email or name from fixtures.

### Implementation for User Story 7

- [ ] T095 [US7] Implement the readiness gate in `src/payment_service/api/deps.py`. It is a dependency on initiate, capture and the redirects that raises `service_not_ready` before any gateway call when the config is not ready (FR-039, FR-040).
- [ ] T096 [US7] Implement the fixed-window, per-client-address rate limiter with the FR-051 defaults in `src/payment_service/api/middleware.py`. It covers the mutation, status-query and operator-lockout buckets, excludes `/v1/webhooks/paypal`, and does not trust forwarded headers (research R12).
- [ ] T097 [US7] Check that the correlation ID reaches every component: PayPal client log lines, the webhook handler and the worker runs. Fill any gaps found by T093 in `src/payment_service/integrations/paypal/client.py`, `src/payment_service/services/webhooks.py` and `src/payment_service/worker/main.py` (FR-042).

**Checkpoint**: All user stories work on their own.

---

## Phase 10: Polish & Cross-Cutting Concerns

- [ ] T098 [P] Test SC-006 in `tests/integration/test_status_latency.py`. After a confirmed outcome (webhook or capture response), a status query reflects it within 5 s for 95% of 200 sampled payments.
- [ ] T099 [P] Write the Tier 2 Sandbox E2E tests in `tests/e2e_sandbox/test_sandbox_flows.py`, marked `@pytest.mark.sandbox_e2e`. They cover the happy path (quickstart § 5) and the confirmations K3 and K7 (FR-005, FR-009, FR-011, FR-015, FR-025, SC-001):
  - replaying create with the same `PayPal-Request-Id`;
  - `ORDER_ALREADY_CAPTURED`;
  - `INSTRUMENT_DECLINED` through negative testing;
  - the name of the capture-declined event;
  - the order's capture window;
  - per run, the time from initiate to the first `paid` status query, excluding time spent in PayPal Checkout, and the share of payments completed within 2 minutes (SC-001).

  They run only through the T010 guard and with explicit human authorization.
- [ ] T100 [P] Create `specs/001-paypal-payment-mvp/sandbox-runs.md` with a record template: date, authorizer, scenarios, outcome, SC-001 timing, deviations (SC-001; Constitution VI; infrastructure).
- [ ] T101 [P] Update the "Project status" section of `CLAUDE.md`. The stack is now decided, so list the real commands: compose up, migrations, `docker compose run --rm test`, running a single test, and the Tier 2 command (infrastructure: documentation).
- [ ] T102 Run `scripts/check_coverage.sh`, `scripts/check_migrations.sh`, ruff, mypy, lint-imports and gitleaks through `compose.yaml`'s `test` service, and fix any gaps. All gates must pass, and a re-run of `/speckit-analyze` must report 100% FR and INV coverage (SC-009; Constitution VI).
- [ ] T103 Run the Tier 1 validation in `specs/001-paypal-payment-mvp/quickstart.md` §§ 3–4 end to end, and correct the quickstart if any command changed (infrastructure: validation).
- [ ] T104 Request a pstack review of the implementation against plan.md § Constitution Check and resolve or explicitly accept its findings (Constitution workflow; infrastructure).

### Spec-alignment checks (K1 / K2 resolved)

- [ ] T105 Check that `src/payment_service/services/recovery.py` and `tests/unit/test_recovery_rules.py` match the amended FR-048 text: the stale initiation without a reference is resolved by a create replay, and only a non-transient error makes it `failed` (FR-048).
- [ ] T106 Check that the approval-window default in `src/payment_service/config.py` and `tests/unit/test_payments_initiate.py` is 2 h 45 min with a 2 h 50 min maximum, as in the amended FR-010 (FR-010).
- [ ] T107 After the Tier 2 confirmations (T099), update research.md R7 and R8 and plan.md K3 and K7 in `specs/001-paypal-payment-mvp/` with the verified PayPal facts. If no Tier 2 run is authorized, K3 and K7 stay open in plan.md (infrastructure: documentation).

---

## Dependencies & Execution Order

### Phase dependencies

- **Setup (Phase 1)** has no dependencies.
- **Foundational (Phase 2)** depends on Setup and **blocks every story**.
- **US1, US2 and US3 (P1)** start after Foundational. US2 and US3 extend `services/payments.py`
  and its routes, which US1 creates, so do them in the order US1 → US2 → US3. Each can still be
  tested on its own, because its tests seed state directly.
- **US4 (P2)** needs Foundational and the T048 payments repository. It is otherwise independent
  of US1 to US3. T074 (race with capture) needs T053.
- **US5 (P2)** needs Foundational, T048, and the capture and initiate services (T051, T053) for
  the crash-window tests. T077 (`raise_flag`) comes from US4.
- **US6 (P3)** needs Foundational. Its audit data comes from any story; tests seed it directly.
- **US7 (P3)** needs Foundational. Its leak and correlation scans (T093, T094) exercise
  US1, US4 and US5 flows, so run them after those stories.
- **Polish** depends on all stories. T107 depends on Tier 2.

### Within each story

Tests (must fail) → repositories → services → routes and wiring → checkpoint.

### Story completion graph

```text
Setup → Foundational ─┬─ US1 → US2 → US3 ─┬─ US5 ─┐
                      ├─ US4 ─────────────┘       ├─ US7 → Polish
                      └─ US6 ─────────────────────┘
```

---

## Parallel Examples

```text
# Foundational tests (all different files):
T011 test_tier2_guard  | T012 test_money | T013 test_ids | T014 test_state_machine
T015 test_config       | T016 test_logging | T017 test_schema_constraints
T018 test_transitions  | T019 test_paypal_client | T020 test_health_and_errors

# Foundational implementation after T027/T028:
T022 logging | T023 money | T024 ids | T025 states | T026 errors | T030 session
T031 audit_repo | T033 fakes | T034 auth | T035 mapping | T037 api/errors | T038 middleware

# US1 tests, then repositories:
T040 | T041 | T042 | T043 | T044 | T045   →   T046 | T047 | T048 | T049 | T054

# US3 tests:
T063 | T064 | T065 | T066

# US4 and US6 can run in parallel with US2/US3 once Foundational is done:
US4: T071 | T072 | T073 → T075 | T076
US6: T086 | T087
```

---

## Implementation Strategy

### MVP first

1. Phase 1 Setup, then Phase 2 Foundational. Validate with the checkpoint (tests, migrations,
   import contracts).
2. Phase 3 (US1). **Stop and validate** the pay flow with the fake gateway.
3. Phases 4–5 (US2, US3). This completes the P1 set and is the **minimum shippable slice**:
   correct payments, truthful status, and no double charges.

### Incremental delivery

4. US4 (webhooks), then US5 (recovery). This adds asynchronous truth and crash safety (P2).
5. US6 (operator and audit), then US7 (guard rails) (P3).
6. Polish. A Tier 2 Sandbox run is done only with explicit authorization, and it is recorded.

### Notes

- Every task cites FR, INV, ERR or SC IDs, or a data-model field (Constitution I).
- Do not implement anything outside `tasks.md`. New work goes through `/speckit-tasks` or
  `/speckit-converge`.
- Commit after each task or logical group, referencing task IDs.
