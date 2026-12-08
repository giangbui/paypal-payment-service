# Data Model: PayPal Sandbox Payment Service MVP

**Feature**: [spec.md](spec.md) | **Plan**: [plan.md](plan.md) | **Research**: [research.md](research.md)

This model covers PostgreSQL 16 accessed through SQLAlchemy 2 and Alembic. Shared conventions:

- Every table has a `BIGINT GENERATED ALWAYS AS IDENTITY` primary key named `id`, which is
  never exposed. Public identifiers are separate columns (R3).
- Money is `NUMERIC(12,2)`. `currency` is `CHAR(3)` with `CHECK (currency = 'USD')`.
- Timestamps are `TIMESTAMPTZ` in UTC, and default to `now()` from the database clock.
- Status values are `TEXT` with `CHECK (… IN (…))`. Native enums are avoided because they make
  Alembic downgrades harder.
- No column stores payer personal data (FR-019).
- A transaction that changes a payment locks its `orders` row, then its `payments` row, before any
  other write that touches or references the payment (research R5).

---

## Entity relationship overview

```text
products 1───* order_lines *───1 orders 1───* payments 1───* audit_entries
                                    │             │
                                    │             ├──* review_flags
                                    │             ├──* webhook_events
                                    │             └──* idempotency_keys
                                    └──* audit_entries (order-level events)
```

---

## products

| Column | Type | Rules |
|---|---|---|
| public_id | TEXT UNIQUE NOT NULL | `prd_` prefix and 22 random base64url characters |
| name | TEXT NOT NULL | |
| unit_price | NUMERIC(12,2) NOT NULL | `CHECK (unit_price >= 0)` |
| currency | CHAR(3) NOT NULL | `'USD'` |
| active | BOOLEAN NOT NULL DEFAULT true | Only active products can be ordered |

Products are seeded by a migration or seed command (catalog management is out of scope).
Requirement: FR-001.

## orders

| Column | Type | Rules |
|---|---|---|
| public_id | TEXT UNIQUE NOT NULL | `ord_` prefix and 128 random bits (FR-018) |
| status | TEXT NOT NULL | `unpaid` \| `paid` |
| total_amount | NUMERIC(12,2) NOT NULL | Sum of line totals; `CHECK (total_amount >= 0 AND total_amount <= 10000.00)` |
| currency | CHAR(3) NOT NULL | `'USD'` |
| review_hold | BOOLEAN NOT NULL DEFAULT false | true while any payment of the order is `requires_review` (FR-044) |
| paid_payment_id | BIGINT NULL | Composite FK `(paid_payment_id, id) → payments (id, order_id)`, `DEFERRABLE INITIALLY DEFERRED`. Set in the same transaction that completes the payment (FR-013) |
| created_at, paid_at | TIMESTAMPTZ | |

- Constraints:
  - `CHECK ((status = 'paid') = (paid_payment_id IS NOT NULL))` and
    `CHECK ((status = 'paid') = (paid_at IS NOT NULL))` (INV-006);
  - `UNIQUE (id, total_amount, currency)`, the target of the payments amount FK below (INV-002).
    Because payments reference it, the order total cannot change once a payment exists (FR-008);
  - the composite FK on `paid_payment_id` means an order can only be paid by one of its own
    payments (INV-006);
  - the deferred constraint trigger `order_paid_pairing` (see payments) checks at commit that a
    paid order's `paid_payment_id` is `completed` (INV-006).
- The order is immutable after creation: no service updates any column except `status`,
  `paid_payment_id`, `paid_at` and `review_hold` (FR-008).
- Requirements: FR-002, FR-004, FR-008, FR-013, INV-001, INV-002, INV-006.

## order_lines

| Column | Type | Rules |
|---|---|---|
| order_id | BIGINT FK → orders.id NOT NULL | |
| line_no | SMALLINT NOT NULL | 1–20, `UNIQUE (order_id, line_no)` |
| product_id | BIGINT FK → products.id NOT NULL | |
| product_name | TEXT NOT NULL | Snapshot taken at creation |
| unit_price | NUMERIC(12,2) NOT NULL | Snapshot taken at creation |
| quantity | INTEGER NOT NULL | `CHECK (quantity BETWEEN 1 AND 100)` |
| line_total | NUMERIC(12,2) NOT NULL | `unit_price * quantity`, checked by `CHECK (line_total = unit_price * quantity)` |

Requirements: FR-002, FR-008.

## payments

| Column | Type | Rules |
|---|---|---|
| public_id | TEXT UNIQUE NOT NULL | `pay_` prefix and 128 random bits. Also sent to PayPal as `custom_id` and `invoice_id` |
| order_id | BIGINT FK → orders.id NOT NULL | |
| status | TEXT NOT NULL | See the state machine below |
| amount | NUMERIC(12,2) NOT NULL | `CHECK (amount > 0)` (ERR-004). Copied from `orders.total_amount` at initiation, enforced by the composite FK `(order_id, amount, currency) → orders (id, total_amount, currency)` (INV-002) |
| currency | CHAR(3) NOT NULL | `'USD'` |
| paypal_create_request_id | UUID UNIQUE NOT NULL | `PayPal-Request-Id` for create, reused on every retry (FR-025, FR-048) |
| paypal_order_id | TEXT UNIQUE NULL | Set once known (FR-048). Required from `approved` onward (CHECK below) |
| create_lease_expires_at | TIMESTAMPTZ NULL | While in the future, one request is calling `create_order` for this payment; others get `request_in_progress` (research R6, FR-023, FR-048). Set in T1 and on each re-drive; cleared when the call returns |
| approval_url | TEXT NULL | `payer-action` or `approve` link |
| approval_expires_at | TIMESTAMPTZ NULL | PayPal order creation time + approval window (2 h 45 min, R7) |
| paypal_capture_request_id | UUID UNIQUE NULL | Generated when the customer requests capture (T1), reused on retries |
| capture_requested_at | TIMESTAMPTZ NULL | NULL means the service never asked for a capture (FR-034, FR-044) |
| paypal_capture_id | TEXT UNIQUE NULL | |
| captured_amount | NUMERIC(12,2) NULL | From trusted PayPal evidence |
| captured_currency | CHAR(3) NULL | |
| failure_reason | TEXT NULL | Provider reason or internal reason code, never PII |
| last_recovery_check_at | TIMESTAMPTZ NULL | |
| manual_review_flagged_at | TIMESTAMPTZ NULL | Set once by FR-033 |
| version | INTEGER NOT NULL DEFAULT 0 | Incremented on every update (secondary guard, R5) |
| created_at, updated_at | TIMESTAMPTZ | |

**Indexes and constraints**

- `UNIQUE (order_id) WHERE status IN ('awaiting_approval','approved','processing')`: at most
  one active attempt per order (FR-006).
- `UNIQUE (order_id) WHERE status = 'completed'`: at most one completed payment per order
  (INV-001).
- `UNIQUE (id, order_id)`: the target of the `orders.paid_payment_id` composite FK (INV-006).
- `FOREIGN KEY (order_id, amount, currency) REFERENCES orders (id, total_amount, currency)`: the
  payment amount always equals the order total (INV-002).
- `CHECK (status <> 'completed' OR (paypal_capture_id IS NOT NULL AND captured_amount IS NOT NULL
  AND captured_currency IS NOT NULL AND captured_amount = amount AND captured_currency = currency
  AND capture_requested_at IS NOT NULL AND paypal_capture_request_id IS NOT NULL))`: a completed
  payment has capture evidence, the exact amount, and a capture the service requested (INV-002,
  INV-003, FR-012). The `IS NOT NULL` terms are required because a CHECK that evaluates to NULL
  passes.
- `CHECK (status <> 'processing' OR (capture_requested_at IS NOT NULL AND
  paypal_capture_request_id IS NOT NULL))`: processing exists only after a customer capture
  request, and always has the request ID that retries and recovery reuse (FR-011, FR-025).
- `CHECK (status NOT IN ('approved','processing','completed') OR paypal_order_id IS NOT NULL)`.
- Constraint trigger `order_paid_pairing`: `AFTER INSERT OR UPDATE` on both `orders` and
  `payments`, `DEFERRABLE INITIALLY DEFERRED`. At commit it raises if the order's
  `paid_payment_id` is not `completed`, or if a `completed` payment of the order is not its
  `paid_payment_id`. With the partial unique index above, this makes INV-006 ("paid if and only
  if exactly one completed payment") a database guarantee.
- Index `(status, updated_at)` for recovery selection.

### Payment state machine (INV-005)

```text
                    ┌──────────── cancelled (FR-046)
                    │
awaiting_approval ──┼──────────── expired   (FR-010)
   │                │
   │                └──────────── failed    (FR-048: create never resolved)
   │ approved on trusted evidence (FR-009)
   ▼
approved ─────────────────────── expired   (FR-034, window passed, no capture)
   │ customer capture request (FR-011)
   ▼
processing ───── completed (FR-012, matching capture the service requested)
           └──── failed    (FR-015, definitive decline)

any status except completed ──► requires_review   (FR-044, trusted evidence of a capture that
                                                    cannot be applied; terminal for the MVP)
```

| From | To | Trigger | Source |
|---|---|---|---|
| awaiting_approval | approved | PayPal shows the order APPROVED (return check, capture check, webhook, recovery) | customer_request, notification, recovery |
| awaiting_approval | cancelled | Cancel return, and PayPal shows the order not approved (FR-046) | customer_request |
| awaiting_approval | expired | Window passed, PayPal shows no approval or capture | recovery |
| awaiting_approval | failed | Create could not be resolved (non-transient error) (FR-048) | customer_request, recovery |
| approved | processing | Customer capture request (T1) | customer_request |
| approved | expired | Window passed, PayPal shows no capture (FR-034) | recovery |
| processing | completed | Trusted evidence: capture COMPLETED with matching amount | customer_request, notification, recovery |
| processing | failed | Trusted evidence: capture DECLINED or FAILED (FR-015) | customer_request, notification, recovery |
| any except completed | requires_review | FR-044 cases | notification, recovery, customer_request |

Final statuses: `completed`, `failed`, `cancelled`, `expired`. `requires_review` is internal and
is shown to customers as `processing` (FR-017). An additional capture on a `completed` payment
causes no transition. It creates a `review_flags` row instead (FR-044).

Side effects on the order, in the same transaction as the transition:

- → `completed`: set `orders.status = 'paid'`, `paid_payment_id` and `paid_at` (FR-013).
- → `requires_review`: set `orders.review_hold = true` (FR-044).

## idempotency_keys

| Column | Type | Rules |
|---|---|---|
| key | TEXT PRIMARY KEY | 1–255 characters of `[A-Za-z0-9_-]` |
| operation | TEXT NOT NULL | `initiate` \| `capture` |
| target_public_id | TEXT NOT NULL | Order public ID for initiate, payment public ID for capture |
| state | TEXT NOT NULL | `in_progress` \| `completed`. An `initiate` key completes only once its payment has `paypal_order_id` or a final status; a `provider_unavailable` answer is never stored (research R6) |
| payment_id | BIGINT NULL FK → payments.id | |
| response_status | SMALLINT NULL | Set when completed |
| response_body | JSONB NULL | The exact replayed body, never containing PII. For `initiate` it is rendered from the payment when the key completes, so it always carries the approval link (research R6) |
| created_at | TIMESTAMPTZ NOT NULL | |
| expires_at | TIMESTAMPTZ NOT NULL | `created_at + 24h`. Cleanup also skips rows whose payment is not final |

Requirements: FR-020 to FR-023, FR-026, FR-049, INV-008.

## webhook_events

| Column | Type | Rules |
|---|---|---|
| paypal_event_id | TEXT UNIQUE NOT NULL | Inserted only after successful verification (R11) |
| event_type | TEXT NOT NULL | |
| resource_type | TEXT NULL | |
| resource_id | TEXT NULL | Capture ID or order ID |
| related_paypal_order_id | TEXT NULL | |
| custom_id | TEXT NULL | Payment public ID echoed by PayPal |
| amount | NUMERIC(12,2) NULL | |
| currency | CHAR(3) NULL | |
| resource_status | TEXT NULL | |
| payment_id | BIGINT NULL FK → payments.id | |
| processing_result | TEXT NOT NULL | `applied` \| `no_change` \| `stale_ignored` \| `requires_review` \| `flagged_unknown_payment` \| `flagged_unsupported` |
| correlation_id | TEXT NOT NULL | |
| received_at, processed_at | TIMESTAMPTZ | |

The raw payload is not stored (FR-019). Redeliveries hit the unique constraint and are
acknowledged with no change (FR-028). Requirements: FR-027 to FR-029, FR-047, FR-050.

## audit_entries (append-only)

| Column | Type | Rules |
|---|---|---|
| kind | TEXT NOT NULL | `status_change` \| `event` |
| event_type | TEXT NOT NULL | e.g. `payment.status_changed`, `webhook.rejected`, `webhook.flagged`, `idempotency.conflict`, `review.flagged`, `operator.access_denied`, `operator.rate_limited` |
| payment_id | BIGINT NULL FK → payments.id | |
| order_id | BIGINT NULL FK → orders.id | |
| from_status, to_status | TEXT NULL | Required when the kind is `status_change` (CHECK) |
| source | TEXT NOT NULL | `customer_request` \| `notification` \| `recovery` \| `operator_request` |
| paypal_reference | TEXT NULL | Order ID, capture ID or event ID |
| correlation_id | TEXT NOT NULL | Generated by the service (FR-042) |
| client_reference | TEXT NULL | A valid client reference only |
| details | JSONB NOT NULL DEFAULT '{}' | Reason codes and amounts only, never secrets or PII |
| created_at | TIMESTAMPTZ NOT NULL DEFAULT now() | |

- A row trigger `audit_entries_immutable` raises on `UPDATE` and `DELETE`, and a statement
  trigger `audit_entries_no_truncate` raises on `TRUNCATE`, including a `TRUNCATE … CASCADE`
  that reaches the table (FR-037). Row triggers do not fire on `TRUNCATE`.
- `CHECK (kind <> 'status_change' OR source IN ('customer_request','notification','recovery'))`
  (FR-035).
- Requirements: FR-035 to FR-038, INV-007.

## review_flags

| Column | Type | Rules |
|---|---|---|
| payment_id | BIGINT NULL FK → payments.id | NULL for unknown-payment events |
| webhook_event_id | BIGINT NULL FK → webhook_events.id | |
| reason | TEXT NOT NULL | `requires_review` \| `unresolved_after_max_recovery` \| `additional_capture` \| `unknown_payment_event` \| `unsupported_event` |
| created_at | TIMESTAMPTZ NOT NULL | |
| resolved_at | TIMESTAMPTZ NULL | Always NULL in the MVP (resolution is manual and outside the system) |

Each insert is written together with a `CRITICAL` log event, and together they form an
"operator alert" (spec terms). Requirements: FR-033, FR-038, FR-044, FR-050.

---

## Validation rules (by entry point)

| Input | Rule | Error |
|---|---|---|
| Create order body | Only `items[{product_id, quantity}]`; extra fields rejected; any `amount`, `price`, `currency`, `total`, `value` key anywhere → reject | ERR-003 / ERR-015 |
| Line items | 1–20 lines, quantity 1–100, active product, total ≤ 10,000.00 | ERR-015 |
| Initiate / capture | Body empty or `{}` only; `Idempotency-Key` header required and valid | ERR-003 / ERR-015 |
| Public IDs in path | Malformed, unknown or not found → identical `404 not_found` | FR-018 |
| Operator key | `X-Operator-Key` constant-time compared to current/previous key | ERR-017 |
| Client reference | `X-Client-Reference` ≤ 64 characters of `[A-Za-z0-9_-]`, otherwise ignored | FR-042 |
