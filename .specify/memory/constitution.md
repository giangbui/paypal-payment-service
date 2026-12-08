# PayPal Payment Service Constitution

## Core Principles

### I. Spec-Driven Development & Requirements Traceability

Spec Kit owns specifications, plans and tasks. Code exists only to satisfy an approved
requirement. No code may be written without one.

- Every feature MUST have an approved `spec.md`, `plan.md` and `tasks.md` under `specs/NNN-*/`
  before implementation starts.
- Each functional requirement MUST have a stable ID (`FR-###`). Tasks and tests MUST reference
  the IDs they satisfy.
- An approved specification MUST NOT be modified silently. Any change MUST be visible to the
  user and re-approved before implementation relies on it.
- Claude Code implements only approved tasks. Work outside `tasks.md` MUST first be added
  through the Spec Kit workflow (`/speckit-tasks` or `/speckit-converge`).

**Compliance criteria**
- 100% of `FR-###` IDs in `spec.md` map to at least one task in `tasks.md` and at least one
  automated test. `/speckit-analyze` reports zero unmapped requirements.
- 100% of tasks in `tasks.md` reference at least one `FR-###` or are marked as setup or
  infrastructure tasks.
- Every merged change references the task ID(s) it implements.
- Changes to an approved `spec.md` appear in version control with an explicit approval note.
  The count of unapproved spec edits is 0.

### II. Modular Architecture & Separation of Concerns

The service MUST be layered with one-way dependencies:
API (FastAPI routers and schemas) → Services (domain and payment logic) → Repositories
(SQLAlchemy persistence) and Integrations (PayPal client).

- Routers MUST only validate input, call services, and map results and errors to HTTP. They
  MUST NOT contain business rules, SQL, or PayPal calls.
- Domain and payment logic MUST live in the service layer and MUST NOT depend on FastAPI.
- A service MUST receive its collaborators through constructor or dependency injection. These
  are repositories, the PayPal client, the clock, ID generators and settings. Each MUST be
  typed against an interface (e.g. `typing.Protocol` or an abstract base class), not a concrete
  class. Unit tests MAY replace any of them with in-memory fakes that implement the same
  interface. Production wiring is assembled only in the composition layer (FastAPI
  dependencies).
- Only the repository layer MAY issue database queries. Only the PayPal integration module MAY
  make HTTP calls to PayPal.
- Configuration and secrets MUST be loaded in one settings module and injected through
  dependencies, never read ad hoc.

**Compliance criteria**
- An automated import-boundary check runs in CI and reports 0 violations of the dependency
  direction above.
- 0 imports of `sqlalchemy` in router modules. 0 imports of the PayPal HTTP client outside the
  integration module. 0 imports of `fastapi` in service modules.
- 0 direct reads of environment variables (`os.environ` or `os.getenv`) outside the settings
  module.
- Service-layer unit tests run without the web app, a database, or a network. Every
  collaborator is a fake that implements the declared interface.
- 0 service modules construct a concrete repository, database session, or PayPal client
  directly. All of them are injected.

### III. Financial Correctness, Idempotency & Concurrency Safety

Money must never be created, lost or duplicated by this service.

- Amounts, currency and line items MUST be derived on the server from trusted records. Amounts
  provided by a client MUST NOT be trusted. A mismatch MUST reject the request.
- Monetary values MUST use `Decimal` in code and `NUMERIC` in PostgreSQL, with an explicit ISO
  4217 currency. `float` MUST NOT be used for money.
- Payment status MUST follow an explicit state machine with a defined set of allowed
  transitions. Any other transition MUST be rejected.
- A payment MUST NOT become successful without trusted provider evidence. Trusted evidence is a
  server-to-server PayPal API response or a verified webhook. Client redirects or
  client-reported status do not qualify.
- Idempotency is defined by business outcome and financial effect, not by how many HTTP
  requests are sent. Every operation that moves money or changes payment state is keyed by an
  idempotency key or a provider event ID. Repeating it with the same key MUST return the same
  recorded outcome and MUST cause at most one financial effect: no duplicate order, capture,
  refund, or state transition.
- Outbound PayPal calls MAY be retried (Principle V). Every attempt for the same logical
  operation MUST reuse the same `PayPal-Request-Id`, so that PayPal itself also deduplicates
  the operation.
- Concurrent duplicate requests (same idempotency key) MAY all complete from the caller's point
  of view. Exactly one of them performs the state transition. The others MUST return the
  recorded outcome of that transition. If the transition has not yet committed, they MUST
  return a defined "in progress, retry" response. They MUST NOT perform a second transition or
  return a different outcome.
- Conflicting concurrent updates to the same payment (different keys or different operations)
  MUST be serialized. Use row-level locking (`SELECT … FOR UPDATE`) or optimistic versioning
  so that lost updates and double transitions are impossible.
- Invariants: captured total ≤ authorized or ordered total, and refunded total ≤ captured total.

**Compliance criteria**
- 0 uses of `float` for monetary fields, checked by review and by a schema test.
- The state-machine transition table is covered by tests. 100% of allowed transitions and at
  least one disallowed transition per state are tested.
- Replaying the same create, capture or refund request N ≥ 2 times in sequence yields: the
  same recorded outcome in every response, exactly 1 state transition, exactly 1 financial
  effect (one provider order, capture or refund ID), and one `PayPal-Request-Id` shared by all
  outbound attempts. A test proves this.
- A concurrency test sends ≥ 2 parallel requests with the same idempotency key against
  PostgreSQL. Every completed response reports the same outcome, and exactly 1 state
  transition and 1 audit record exist.
- A concurrency test sends ≥ 2 parallel conflicting transitions (different keys) on the same
  payment against PostgreSQL. Exactly one is applied, the others are rejected, and the
  invariants still hold.
- A test proves that a tampered client amount is rejected. A test proves that a payment is
  never marked successful without provider evidence.

### IV. Secure PayPal Sandbox Integration & Webhook Verification

- The service MUST target the PayPal Sandbox only. Live base URLs and live credentials MUST NOT
  appear in code or configuration. Nothing may be deployed to production.
- The PayPal Client ID and Secret MUST come only from environment or secret configuration. They
  MUST NOT be committed, logged, returned in responses, or exposed to clients.
- Every incoming webhook MUST be verified with PayPal's webhook signature verification, against
  the configured webhook ID, before its payload is processed. A webhook that fails verification
  MUST be rejected and logged, and MUST NOT change state.
- All outbound PayPal calls MUST use HTTPS, explicit connect and read timeouts, and cached
  OAuth tokens that are refreshed before they expire.

**Compliance criteria**
- 0 occurrences of a live PayPal base URL (`api-m.paypal.com`) in the repository. The sandbox
  URL is the only configured default.
- A secret scan in CI reports 0 findings. A test asserts that the Client Secret never appears
  in log output or API responses.
- 100% of webhook routes go through the verification step. Tests prove that invalid, missing,
  or forged signatures produce a 4xx response with 0 state changes.
- 100% of outbound PayPal calls have explicit timeouts, verified by review and by tests of the
  integration module.

### V. Database Consistency, Retries & Failure Recovery

- Each payment state change, together with its audit record, MUST commit in a single database
  transaction.
- Every schema change MUST go through an Alembic migration with a working `downgrade`. Manual
  DDL changes are not allowed.
- Integrity MUST be enforced in the database through unique constraints on idempotency keys,
  provider order and capture IDs, and processed webhook event IDs, plus foreign keys and
  `NOT NULL` where required.
- Retries MUST be applied only to idempotent operations. They MUST use bounded exponential
  backoff with a configured maximum number of attempts. Non-transient errors MUST NOT be
  retried.
- Webhook processing MUST be at-least-once safe. Duplicates are skipped by event ID. A
  processing failure MUST return a non-2xx response so that PayPal redelivers.
- A recovery path MUST exist for payments stuck in non-final states. It reconciles them against
  the PayPal API after a configured timeout.

**Compliance criteria**
- `alembic upgrade head` → `downgrade base` → `upgrade head` succeeds in CI on PostgreSQL.
- 0 schema differences between the ORM models and the migrations, checked by an autogenerate
  diff in CI.
- Every retry policy declares a maximum attempt count and backoff in code or settings. 0
  unbounded retry loops.
- A test proves that a redelivered webhook event produces 0 extra state changes.
- A test proves that a failure in the middle of a transaction leaves no partial state.
- A reconciliation test moves a stale pending payment to its correct final state.

### VI. Test-First Development & Automated Verification (NON-NEGOTIABLE)

- Payment logic MUST be developed test-first: write the test, see it fail, then implement. In
  `tasks.md`, test tasks MUST come before the implementation tasks they cover.
- Tests come in two distinct tiers:
  - **Tier 1, automated (CI):** fully isolated. Unit tests use fakes (Principle II).
    Integration tests run against PostgreSQL through Docker Compose, not SQLite. PayPal is
    always replaced by fakes or recorded responses. These tests MUST NOT reach any network
    endpoint outside the local Docker Compose services. CI MUST run lint, type checking, the
    full Tier 1 suite, and migration checks on every change. A failure in any of them blocks
    merge.
  - **Tier 2, manual PayPal Sandbox E2E:** runs against the real PayPal Sandbox, and only when
    a human explicitly authorizes a specific run. These tests MUST be opt-in behind a
    dedicated Pytest marker and an explicit enable flag. They MUST refuse to run unless the
    base URL is the Sandbox and Sandbox credentials come from the environment. They MUST NOT
    run in the default test command or in CI by default. They complement Tier 1 and MUST NOT
    replace it. A Tier 2 pass is never accepted in place of a missing Tier 1 test.
- The live PayPal environment MUST NOT be used by either tier.

**Compliance criteria**
- Line coverage is ≥ 90% for the service layer and the PayPal integration module, and ≥ 80%
  overall. Branch coverage is reported.
- 0 lint errors and 0 type-check errors in CI.
- 0 skipped or `xfail` tests without a linked task ID and a reason.
- 0 outbound network calls beyond local Docker Compose services during the Tier 1 run. The
  test session enforces this.
- The default `pytest` invocation and the CI pipeline collect 0 Tier 2 (Sandbox E2E) tests.
- Tier 2 tests abort before any request when the opt-in flag is missing, Sandbox credentials
  are missing, or the base URL is not the Sandbox URL. A Tier 1 test proves this guard.
- Every Tier 2 run is authorized explicitly, and its date, scenario and outcome are recorded
  in the feature's `specs/NNN-*/` directory.
- For every payment-logic task, the test task appears earlier in `tasks.md`.

### VII. Maintainability, Observability & Audit Logging

- Logs MUST be structured (JSON) and include a request or correlation ID, which is propagated
  from the incoming request through PayPal calls and webhook handling.
- Logs MUST NOT contain secrets, access tokens, full payer PII, or card data.
- Every payment state transition MUST write an append-only audit record. The record captures
  the payment ID, previous and new state, actor or source (API, webhook, reconciliation),
  provider reference, correlation ID, and a UTC timestamp. Audit records MUST NOT be updated or
  deleted by application code.
- The service MUST expose a liveness endpoint and a readiness endpoint. The readiness endpoint
  checks the database.
- Public functions in the service and integration layers MUST have type hints. Complexity
  MUST be justified in the plan.

**Compliance criteria**
- 100% of payment state transitions have a matching audit record, verified by tests.
- 0 `UPDATE` or `DELETE` paths on the audit table in application code.
- A test asserts that log output contains a correlation ID and no secret or token values.
- The health and readiness endpoints exist and are covered by tests.
- The type checker reports 0 errors, consistent with Principle VI.

## Technology & Environment Constraints

- Stack: Python 3.12+, FastAPI, SQLAlchemy 2, PostgreSQL, Alembic, Pytest, Docker Compose.
- Local development and test environments MUST run through Docker Compose.
- The only external payment provider is the PayPal Sandbox. Deployment to production is out of
  scope.
- Changing the stack is a constitution amendment and follows the Governance process.

## Development Workflow

- Roles: Spec Kit owns specifications, plans and tasks. pstack reviews designs and
  implementation quality. Claude Code implements approved tasks.
- Flow: `/speckit-specify` → (`/speckit-clarify`) → spec approval → `/speckit-plan` → plan
  approval → `/speckit-tasks` → (`/speckit-analyze`) → `/speckit-implement`.
- Every `plan.md` MUST include a Constitution Check against Principles I–VII. Any deviation
  MUST be recorded in the plan's Complexity Tracking with its justification.
- pstack review MUST run on the design (plan) and on the implementation before merge. Its
  findings MUST be resolved or explicitly accepted.

## Governance

- This constitution overrides all other project practices. CLAUDE.md gives runtime guidance and
  MUST stay consistent with it. If they conflict, the constitution wins until it is amended.
- Amendments MUST be made through `/speckit-constitution`, with a Sync Impact Report and an
  explicit user approval.
- Versioning follows semantic versioning:
  - MAJOR: a principle is removed or redefined in a backward-incompatible way.
  - MINOR: a principle or section is added, or guidance is materially expanded.
  - PATCH: clarifications and wording fixes.
- Compliance: every plan (Constitution Check), every pstack review, and every merge MUST verify
  the compliance criteria above. A change that fails any criterion MUST NOT be merged unless it
  has an approved, documented exception.

**Version**: 2.1.0 | **Ratified**: 2026-12-07 | **Last Amended**: 2026-12-07
