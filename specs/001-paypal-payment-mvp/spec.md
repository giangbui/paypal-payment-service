# Feature Specification: PayPal Sandbox Payment Service MVP

**Feature Branch**: `001-paypal-payment-mvp` (spec directory; no git branch was created by a hook)

**Created**: 2026-12-07

**Status**: Approved (2026-12-07, together with plan.md and tasks.md, after `/speckit-analyze`.
FR-010 and FR-048 were amended with the owner's approval; see Clarifications.)

**Input**: User description: "Create a feature specification for a PayPal Sandbox Payment Service
MVP. The system serves a simulated single merchant selling products with trusted server-side order
amounts in USD. Customers must be able to initiate a payment, approve it through PayPal Checkout,
capture the payment, and query its status. The service must prevent duplicate financial effects
from repeated requests, verify PayPal webhooks, maintain an audit trail, and recover from ambiguous
payment outcomes. Define user stories, functional requirements with stable IDs, payment
invariants, error scenarios, and measurable acceptance criteria. Exclude refunds, subscriptions,
multiple payment providers, real-money transactions, and multi-currency support from the MVP."

## Context & Scope

A simulated single merchant sells a small catalog of products. Customers pay for an order with
PayPal Checkout in the PayPal **Sandbox** environment. No real money moves.

The merchant's server is the only authority on what an order costs. PayPal is the only authority
on whether money was collected. This service connects the two and must never record a payment
outcome that PayPal has not confirmed. It must also never cause the same order to be charged more
than once.

Terms used throughout this spec:

- **Trusted PayPal evidence**: information about a PayPal order or capture that the service
  either received directly from PayPal in answer to its own server-to-server request (including
  recovery queries), or received in a notification that passed verification (FR-027). Customer
  redirects, client-reported values, and unverified notifications are never trusted PayPal
  evidence.
- **Operator alert**: an entry added to the operator review list (FR-038), together with a
  high-severity log event that carries the payment identifier and the correlation identifier.

**In scope**: payment initiation for an order, customer approval via PayPal Checkout, capture of an
approved payment, payment status queries, protection against duplicate financial effects,
verification of PayPal notifications (webhooks), an audit trail, and recovery from ambiguous
outcomes.

**Out of scope (MVP)**: refunds (full or partial), subscriptions or recurring billing, payment
providers other than PayPal, real-money (live) transactions, currencies other than USD, partial
captures, authorize-now-capture-later flows, multiple merchants, customer accounts or login,
merchant back-office UI, disputes and chargebacks, and production deployment.

## Clarifications

### Session 2026-12-07

- Q: When a client includes an amount, currency, or price in a payment initiation request, how
  should the service respond? → A: Initiation (and order creation) requests accept no amount,
  currency, or price fields at all. Any request that contains one is rejected as an invalid
  request (FR-003, ERR-003).
- Q: Can an order's total change after the order is created? → A: No. Orders are immutable, prices
  are snapshotted at creation, and changes require a new order (FR-008).
- Q: When PayPal declines a capture because the funding source is declined, does the attempt end
  or can the customer re-approve it? → A: The attempt ends as "failed" (final), and the customer
  starts a new attempt for the same order. There is no re-approval of the same attempt
  (FR-015).
- Q: PayPal confirms funds were captured, but the capture cannot be recorded normally (amount or
  currency mismatch, attempt already cancelled, expired or failed, or order already paid). What
  should happen? → A: The payment moves to the internal status "requires review", and the
  capture evidence is kept. The order is locked against new attempts, customers see
  "processing", and an operator is alerted. Resolution is manual and outside the MVP (FR-044).
- Q: Who may view audit history and review alerts, and how is that access protected? → A: Only
  operators, through endpoints that require a dedicated operator access key from configuration.
  Missing or invalid keys are rejected and logged (FR-045).
- Q: How should recovery treat a payment that is "approved" but not yet captured? → A: Within the
  approval window, recovery only checks against PayPal and makes no status change. After the
  window, recovery confirms there is no capture and moves the payment to "expired". Any capture
  the service never requested moves the payment to "requires review" (FR-031, FR-034, FR-044).
- Q: What evidence moves a payment to "cancelled"? → A: The customer's cancel return only
  triggers a check with PayPal. Not approved means "cancelled". Approved means "approved" (the
  cancel is ignored). If PayPal is unreachable, the status is unchanged (FR-046).
- Q: How should the service answer a webhook it cannot verify yet (e.g. PayPal verification is
  unavailable)? → A: With a temporary failure, so that PayPal redelivers. There is no state
  change and the event is logged. A processing failure after verification is answered the same
  way. Only a definitive verification failure is rejected as a client error (FR-047, ERR-018).
- Q: How is an interrupted payment initiation handled? → A: The attempt is recorded before
  PayPal is contacted, and retries reuse the same operation identity. Recovery repeats the create
  request with the same operation identity and records the resulting PayPal reference. It marks
  the attempt "failed" only on a non-transient PayPal error (FR-048, FR-025, ERR-011).
- Q: What is the scope of an idempotency key, and when are two requests the same? → A: A key is
  scoped to an operation type and a target (initiate→order, capture→payment). The same key,
  type and target means a replay. The same key with a different type or target means a
  conflict. A new key for an order with an active attempt returns that attempt (FR-020, FR-022,
  FR-049, INV-008).
- Q: Who may view an anonymous customer's order or payment status, and how unguessable must
  identifiers be? → A: Anyone holding the identifier. Identifiers are random with at least 128
  bits and are not sequential. Malformed, unknown and non-existent identifiers all get the same
  "not found" response (FR-018).
- Q: What payer data may the service store, return, or log? → A: None. Only PayPal order and
  capture references, statuses, amounts and reasons are kept. Logs and audit entries never
  contain credentials, access tokens, the operator key, or payer personal data (FR-019,
  FR-041).
- Q: Does the MVP need request-rate limits, and where? → A: Yes, per client address, with
  configurable defaults. Order creation, initiate and capture are limited to 30 per minute,
  status queries to 120 per minute, and 10 invalid operator-key attempts per minute trigger a
  15-minute block. The webhook endpoint is not limited (FR-051, ERR-019).
- Q: How strong must the operator access key be, and how is it rotated? → A: Random, at least 32
  characters. A weaker key makes operator endpoints unavailable. A current key and a previous
  key may both be configured, which allows rotation without interruption (FR-045).
- Q: Is the correlation identifier supplied by the client or generated by the service? → A: The
  service always generates it and returns it. A valid client reference (at most 64 characters
  of `[A-Za-z0-9_-]`) is only recorded alongside. Invalid ones are ignored (FR-042).
- Q: PayPal keeps an order capturable for only 3 hours after creation. What is the default
  approval window? → A: 2 hours 45 minutes, configurable up to 2 hours 50 minutes (FR-010;
  decided after `/speckit-analyze`, plan K2).
- Q: PayPal cannot look up an order by request ID. How does recovery resolve an initiation with
  no PayPal reference? → A: It repeats the create request with the same operation identity. This
  returns the existing order or creates it exactly once. Only a non-transient error makes the
  attempt "failed" (FR-048; decided after `/speckit-analyze`, plan K1).

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Pay for an order with PayPal (Priority: P1)

A customer has an order with a total the merchant has calculated. The customer starts a payment,
is sent to PayPal Checkout to approve it, returns to the merchant, and the payment is captured.
The customer then sees that the order is paid.

**Why this priority**: This is the core value of the service. Without it, no payment can be taken
at all. Every other story protects or explains this flow.

**Independent Test**: Create an order, start a payment, approve it with a PayPal Sandbox buyer
account, request capture, and confirm that the order is paid exactly once for exactly the
merchant-calculated amount.

**Acceptance Scenarios**:

1. **Given** an unpaid order totalling USD 42.50, **When** the customer initiates a payment,
   **Then** the service creates a payment for exactly USD 42.50 and returns a PayPal approval
   link, and the payment status is "awaiting approval" (FR-005).
2. **Given** a payment awaiting approval, **When** the customer approves it in PayPal Checkout and
   then requests capture, **Then** the service captures the funds through PayPal, records the
   PayPal capture reference, marks the payment "completed", and marks the order "paid" (FR-009,
   FR-011, FR-012, FR-013).
3. **Given** a payment initiation request that includes any amount, currency or price field
   (matching the order total or not), **When** it is submitted, **Then** the request is rejected
   as an invalid request, no payment is created, and nothing is charged (ERR-003, FR-003).
4. **Given** the customer cancels in PayPal Checkout, **When** they return to the merchant,
   **Then** the service checks with PayPal. If the payment is not approved, it becomes
   "cancelled", the order stays unpaid, and the customer can start a new payment attempt. If
   PayPal shows it was in fact approved (e.g. in another tab), it becomes "approved" instead
   (FR-046).
5. **Given** PayPal declines the capture (e.g. the funding source is declined), **When** capture
   is requested, **Then** the payment is marked "failed" with a reason, the order stays unpaid,
   and no completed payment exists. The customer can then initiate a new attempt for the same
   order, and that attempt can complete normally (FR-007, FR-015, ERR-009).
6. **Given** catalog products A (USD 10.00) and B (USD 5.25), **When** the customer creates an
   order for 2 × A and 1 × B, **Then** an unpaid order is created with snapshotted line items and
   a total of exactly USD 25.25 (FR-001, FR-002, FR-008).
7. **Given** an order-creation request with an unknown product, a quantity outside 1–100, more than
   20 line items, or a total above USD 10,000.00, **When** it is submitted, **Then** it is rejected
   as an invalid request listing the offending fields, and no order is created (FR-002, ERR-015).
8. **Given** an order identifier that does not exist, **When** a payment is initiated for it,
   **Then** the request is rejected as "order not found" and nothing is created (FR-005,
   ERR-001).
9. **Given** an order whose total is zero, **When** a payment is initiated, **Then** the request
   is rejected as "order not payable" and no payment is created (FR-004, ERR-004).
10. **Given** a payment that PayPal does not show as approved, even though the customer was
    redirected back on the success path, **When** capture is requested, **Then** the request is
    rejected as "payment not approved yet" and nothing is captured (FR-009, FR-011, ERR-005).

---

### User Story 2 - Check payment status (Priority: P1)

A customer, or the merchant's storefront acting for them, asks for the current status of a payment
or order. They receive a truthful answer that reflects only outcomes PayPal has confirmed.

**Why this priority**: Customers and the storefront must know whether to show "paid", "retry" or
"still processing". A wrong answer either loses a sale or ships unpaid goods.

**Independent Test**: Put a payment into each status (awaiting approval, approved, processing,
completed, failed, cancelled/expired). Query it each time and confirm that the reported status
and amount match the recorded state.

**Acceptance Scenarios**:

1. **Given** a completed payment, **When** its status is queried, **Then** the response shows
   "completed", the amount and currency, the order reference, and the time of completion (FR-016).
2. **Given** a payment whose outcome is not yet confirmed by PayPal, **When** its status is
   queried, **Then** the response shows "processing" (never "completed" and never "failed") (FR-017,
   FR-030).
3. **Given** a malformed or non-existent payment identifier, **When** its status is queried,
   **Then** the response is "not found", and it does not reveal whether the identifier exists
   (FR-018).
4. **Given** an order whose payment is completed, **When** its status is queried by order
   identifier, **Then** the response shows the order as paid, with the completed payment's status,
   amount, currency and time of the last status change (FR-016).
5. **Given** a payment in the internal status "requires review", **When** a customer queries its
   status, **Then** the response shows "processing" (FR-017).
6. **Given** any payment or order status response, **When** it is returned, **Then** it contains
   no secrets, provider credentials, or payer personal data
   (FR-019, FR-041).

---

### User Story 3 - Safe retries and duplicate requests (Priority: P1)

Networks fail and clients retry. Customers double-click and storefronts resend requests. Any
repetition of "initiate payment" or "capture payment" must produce the same result as the first
request, never a second charge or a second payment for the same order.

**Why this priority**: Duplicate charges are the most damaging failure a payment service can
have. This is mandated by the constitution (Principle III).

**Independent Test**: Send the same initiate request and the same capture request several times,
both in sequence and concurrently. Confirm that exactly one payment and one capture exist, and
that every response reports the same outcome.

**Acceptance Scenarios**:

1. **Given** a capture request that already succeeded, **When** the same request is repeated with
   the same idempotency key, **Then** the response reports the same completed outcome and no
   second capture occurs (FR-021).
2. **Given** two identical capture requests arriving at the same moment, **When** both are
   processed, **Then** exactly one capture occurs. Both callers receive the same completed
   outcome, or one of them receives "in progress, retry shortly" and later the same outcome (FR-023,
   ERR-008).
3. **Given** an order that is already paid, **When** a new payment is initiated for it, **Then**
   the request is rejected as "order already paid" and no new payment is created (INV-001, ERR-002).
4. **Given** an idempotency key that was already used for a different request (different order or
   operation), **When** it is reused, **Then** the request is rejected as a key conflict (FR-022,
   ERR-007).
5. **Given** an order with an active payment attempt, **When** the customer initiates a payment
   again with a new idempotency key, **Then** the existing attempt and its approval link are
   returned, and no new attempt or PayPal order is created (FR-049, FR-006).
6. **Given** an initiate or capture request without an idempotency key, **When** it is submitted,
   **Then** it is rejected as an invalid request and nothing is created or captured (FR-020,
   ERR-015).
7. **Given** a completed payment, **When** capture is requested with a new idempotency key,
   **Then** the recorded completed outcome is returned and nothing new is captured (FR-011,
   ERR-006).
8. **Given** an initiate request that succeeded 23 hours earlier, **When** it is repeated with the
   same idempotency key, **Then** the original recorded outcome is returned (FR-026).
9. **Given** a customer capture request and a verified capture-completed notification for the same
   payment arriving at the same moment, **When** both are processed, **Then** exactly one status
   transition to "completed" occurs, with exactly one status-change audit entry (FR-024,
   INV-007).

---

### User Story 4 - Trustworthy PayPal notifications (Priority: P2)

PayPal sends asynchronous notifications (webhooks) about approvals and capture results. The
service accepts only notifications that are proven to come from PayPal. It uses them to confirm
or advance payment state, and it processes each notification at most once in effect.

**Why this priority**: Webhooks let the service learn outcomes the customer never returned to
report, and they are a main input to recovery. A forged webhook could mark an unpaid order as
paid.

**Independent Test**: Send a valid notification, a duplicate of it, a notification with an
invalid signature, and one with no signature. Confirm that only the first valid one changes state
and that the rejected ones change nothing.

**Acceptance Scenarios**:

1. **Given** a payment awaiting capture confirmation, **When** a verified PayPal notification
   reports the capture as completed for the matching amount, **Then** the payment becomes
   "completed" and an audit entry records the notification as the evidence (FR-012, FR-029).
2. **Given** a notification that fails authenticity verification, **When** it is received,
   **Then** it is rejected, logged as a security event, and no payment or order state changes
   (FR-027, INV-009, ERR-012).
3. **Given** a verified notification that was already processed, **When** PayPal delivers it
   again, **Then** it is acknowledged and causes no further state change (FR-028).
4. **Given** a verified notification for a payment the service does not know, **When** it is
   received, **Then** no state changes, and the event is recorded and flagged for review (FR-029,
   ERR-013).
5. **Given** a verified notification reporting a completed capture whose amount or currency does
   not match the recorded payment, **When** it is received, **Then** the payment moves to
   "requires review" with the capture evidence recorded. The order is not marked paid. A new
   payment attempt for the order is rejected as "order under review". An operator alert is
   raised (FR-044, ERR-016).
6. **Given** PayPal's verification is unavailable, **When** a notification arrives, **Then** the
   service answers with a temporary failure, changes no state, and logs the event. When PayPal
   redelivers after verification is available again, the notification is processed exactly once
   (FR-047, ERR-018).
7. **Given** a verified notification whose processing fails part-way, **When** it is answered,
   **Then** the answer is a temporary failure, and no partial state change remains (FR-047).
8. **Given** a verified "capture completed" notification that arrives before the "approved"
   notification for the same payment, **When** both are processed, **Then** the payment ends
   "completed". The later "approved" notification causes no backward transition (FR-029).
9. **Given** a verified notification of a kind the service does not act on (e.g. a capture
   reversed on PayPal's side), **When** it is received, **Then** it is recorded and flagged for
   review, and no payment or order state changes (FR-050).

---

### User Story 5 - Recover from ambiguous outcomes (Priority: P2)

Sometimes the service cannot tell whether PayPal completed an action: a request times out, the
connection drops after sending, or the service restarts mid-operation. The service must mark such
payments as "processing", never guess, and later resolve them to their true outcome by asking
PayPal.

**Why this priority**: Without recovery, payments get stuck. Customers may then pay twice, or
the merchant may ship unpaid goods. This is mandated by the constitution (Principle V).

**Independent Test**: Simulate a capture where PayPal completes the capture but the service never
receives the response. Confirm that the payment shows "processing" and that recovery later moves
it to "completed" with the correct capture reference, without a second capture.

**Acceptance Scenarios**:

1. **Given** a capture request whose PayPal response is lost (timeout), **When** the customer
   queries status, **Then** the status is "processing", not "failed" and not "completed" (FR-030,
   ERR-010).
2. **Given** a payment stuck in "processing" longer than the recovery threshold, **When**
   recovery runs, **Then** the service asks PayPal for the authoritative state and moves the
   payment to "completed" or "failed" accordingly, with an audit entry naming recovery as the
   source (FR-031).
3. **Given** a customer who retries capture while the payment is "processing", **When** the retry
   reaches PayPal, **Then** it reuses the original operation's identity, so PayPal does not
   capture twice (FR-025, FR-032).
4. **Given** a payment that was approved but never captured because the customer did not return,
   **When** its approval window passes, **Then** recovery does not capture it. After confirming
   with PayPal that no capture exists, recovery marks it "expired" and leaves the order unpaid
   (FR-034).
5. **Given** a payment still awaiting approval after its approval window has passed, **When**
   recovery runs, **Then** the payment becomes "expired" and the order can be paid with a new
   attempt (FR-010, ERR-014).
6. **Given** an initiation whose PayPal response is lost, **When** the customer retries with the
   same idempotency key, **Then** the same attempt is reused and PayPal does not create a second
   order. After the recovery threshold, recovery repeats the create request with the same
   operation identity and records the PayPal reference, so the customer can approve the same
   attempt. If PayPal rejects it with a non-transient error, the attempt becomes "failed" and the
   customer can start a new attempt (FR-048, FR-025, ERR-011).
7. **Given** PayPal reports a capture as pending, **When** the customer queries status, **Then**
   the status is "processing" until PayPal confirms completion or failure (FR-014).
8. **Given** a payment still "processing" after the maximum recovery period (24 hours), **When**
   recovery runs, **Then** the payment remains "processing" and is flagged for manual review,
   with an audit entry (FR-033, FR-036).

---

### User Story 6 - Audit trail for every money-relevant change (Priority: P3)

An operator or reviewer can reconstruct the full history of any payment: every status change,
what caused it (customer request, PayPal notification, recovery), the PayPal evidence behind it,
and when it happened.

**Why this priority**: Auditability is required by the constitution (Principle VII) and is needed
to investigate disputes and defects. It adds no direct customer-facing value, so it ranks after
the flows it records.

**Independent Test**: Run a payment through approval, capture and one duplicate notification.
Retrieve its history and confirm that every transition has exactly one entry with its source and
evidence, and that the duplicate is recorded as ignored.

**Acceptance Scenarios**:

1. **Given** any payment status change, **When** the history is retrieved, **Then** it contains an
   entry with the previous status, new status, source, PayPal reference (if any), correlation
   identifier, and a UTC timestamp (FR-035).
2. **Given** an existing audit entry, **When** anyone attempts to modify or delete it through the
   service, **Then** the attempt is not possible (FR-037).
3. **Given** an operator request with a missing or invalid operator access key, **When** it is
   submitted, **Then** it is rejected as unauthorized, reveals no payment data, and is recorded as
   a security event (FR-045, ERR-017).
4. **Given** a valid operator access key, **When** the operator requests a payment's history and
   the review list, **Then** the complete time-ordered history and all payments in "requires
   review" or flagged for manual review are returned (FR-038).
5. **Given** a current and a previous operator key are both configured, **When** operator requests
   use either key, **Then** both are accepted. After the previous key is removed from
   configuration, requests using it are rejected as unauthorized (FR-045, ERR-017).
6. **Given** the only configured operator key is shorter than 32 characters, **When** readiness is
   requested, **Then** it reports operator endpoints as unavailable, and operator requests are
   refused (FR-045, FR-043).

---

### User Story 7 - Safe Sandbox-only operation (Priority: P3)

The team running the service can trust that it talks only to the PayPal Sandbox, never leaks
credentials, refuses to take payments when misconfigured, and can be traced end to end.

**Why this priority**: These are guard rails that the constitution requires (Principles IV and
VII). They prevent harm, but they deliver no customer-facing flow on their own.

**Independent Test**: Start the service with missing, live-environment, and valid Sandbox
configurations. Exercise one payment flow and inspect the readiness reports, responses, logs and
audit entries.

**Acceptance Scenarios**:

1. **Given** Sandbox credentials or the webhook registration are missing or invalid, **When** the
   service runs, **Then** readiness reports "not ready" and every initiate or capture request is
   refused without contacting PayPal (FR-040, FR-043).
2. **Given** configuration that points at live PayPal or at any address other than the PayPal
   Sandbox, **When** the service runs, **Then** readiness reports "not ready", and every initiate
   or capture request is refused without contacting PayPal (FR-039).
3. **Given** a valid Sandbox configuration and a reachable data store, **When** liveness and
   readiness are requested, **Then** both report healthy (FR-043).
4. **Given** one payment flow covering initiation, capture, a notification, and a recovery run,
   **When** its logs and audit entries are inspected, **Then** every entry carries the
   correlation identifier of the request or event that caused it (FR-042).
5. **Given** any response, log line, audit entry, or error message produced in the scenarios
   above, **When** it is scanned, **Then** it contains no PayPal credentials and no operator
   access key (FR-041, FR-045).
6. **Given** a client that has made 10 invalid operator access-key attempts within a minute,
   **When** it makes another operator request, even with a valid key, **Then** the request is
   rejected as "too many requests" for 15 minutes and recorded as a security event. Verified
   PayPal notifications at any rate are still accepted (FR-051, ERR-019).
7. **Given** a request that carries a client reference containing control characters or more than
   64 characters, **When** it is processed, **Then** the client reference is ignored, and the
   response and logs carry only the service-generated correlation identifier (FR-042).

---

### Edge Cases

- The customer approves in PayPal but closes the browser before returning. The service never
  captures automatically. The payment stays "approved" until the customer requests capture, or
  until the approval window passes, when it expires (FR-034).
- The capture response is lost after PayPal captured the funds. The payment is "processing" until
  it is resolved, and it is never captured twice.
- Capture returns "pending" from PayPal (e.g. under review). The payment stays "processing"
  until a final confirmation arrives.
- Two different payment attempts for the same order are started at the same time. At most one
  becomes active, and at most one can ever complete.
- A catalog price changes after an order was created. The order keeps its snapshotted prices and
  total, and payments for it charge the original total (FR-008).
- Notifications arrive out of order (e.g. "capture completed" before "order approved"). The final
  state is still correct and only valid forward transitions happen.
- PayPal reports a capture whose amount differs from the recorded amount, or that belongs to an
  attempt already cancelled, expired or failed, or to an already-paid order. The payment moves to
  "requires review", the order is locked against new attempts, and an operator is alerted
  (FR-044, ERR-016).
- A payment is cancelled (confirmed with PayPal as not approved), and the customer later approves
  the same PayPal order in another tab. The payment stays "cancelled" and can never be captured
  (ERR-006). The customer pays with a new attempt. If PayPal ever shows a capture for it, FR-044
  applies.
- PayPal is unreachable, or its response is lost, during initiation. The attempt stays "awaiting
  approval" without a PayPal reference. Retries reuse it, and PayPal never creates a second order.
  Recovery records the PayPal reference (creating the order once, if needed) or, on a
  non-transient error, marks the attempt "failed", so the order is never blocked permanently
  (FR-048).
- The service restarts in the middle of an operation. Committed state stays consistent and
  incomplete operations are recovered (FR-030–FR-033).
- The Sandbox credentials are missing or the environment is configured for live PayPal. The
  service refuses to process payments (FR-040).

#### Error Scenarios

| ID | Scenario | Expected outcome for the caller | State effect |
|---|---|---|---|
| ERR-001 | Order not found | "Order not found" | None |
| ERR-002 | Order already paid | "Order already paid" | None |
| ERR-003 | Order creation or payment initiation request contains any amount, currency or price field | "Invalid request: amount fields are not accepted", rejected | None |
| ERR-004 | Order total is zero, negative, or not USD | "Order not payable" | None |
| ERR-005 | Capture requested before customer approval | "Payment not approved yet" | None |
| ERR-006 | Capture requested on a completed, failed, cancelled or expired payment | Current recorded outcome is returned. Nothing new is captured | None |
| ERR-007 | Idempotency key reused with a different operation type or target | "Idempotency key conflict" | None |
| ERR-008 | Identical request still in progress | "In progress, retry shortly" | None (first request continues) |
| ERR-009 | PayPal definitively declines the capture (incl. declined funding source) | "Payment failed" with reason; customer may start a new attempt | Payment → failed (final) |
| ERR-010 | PayPal does not respond or the response is lost | "Processing" | Payment → processing |
| ERR-011 | PayPal unavailable, or its response lost, during initiation | Retryable "provider unavailable"; a retry with the same idempotency key reuses the same attempt | Attempt stays "awaiting approval" without a PayPal reference until it is resolved, then recovered or "failed" (FR-048) |
| ERR-012 | Webhook authenticity verification fails | Rejected (client error) | None; security event logged |
| ERR-013 | Verified webhook for an unknown payment | Acknowledged and flagged for review | None |
| ERR-014 | Payment approval window passed | "Payment expired" | Payment → expired |
| ERR-015 | Malformed or missing required input | "Invalid request", listing the fields | None |
| ERR-016 | PayPal evidence shows funds captured, but the amount or currency mismatches, the payment is already cancelled, expired or failed, the order is already paid by another payment, or the service never requested the capture | Webhook acknowledged; customer sees "processing"; new attempts for the order rejected as "order under review" | Payment → requires review; operator alerted (FR-044) |
| ERR-017 | Operator request with a missing or invalid operator access key | Rejected as unauthorized, no data revealed | None; security event logged |
| ERR-018 | Webhook authenticity cannot be determined (verification unavailable), or processing of a verified webhook fails | Temporary failure, so that PayPal redelivers | None; logged (FR-047) |
| ERR-019 | Client exceeds a request-rate limit | "Too many requests" with a suggested retry delay | None; security event logged for operator endpoints (FR-051) |

## Requirements *(mandatory)*

### Functional Requirements

**Orders & pricing**

- **FR-001**: The system MUST provide a merchant catalog of products, each with a USD unit price
  set on the server.
- **FR-002**: The system MUST let a customer create an order from catalog products and quantities.
  The order total MUST be calculated on the server from catalog prices. Each line total is the
  unit price × quantity, and the order total is the sum of the line totals. All values are exact
  USD amounts with two decimal places, so no rounding is applied. Line items that reference
  unknown products, have quantities below 1 or above 100, or make the order exceed 20 line items
  or a total of USD 10,000.00, MUST be rejected (ERR-015).
- **FR-003**: The system MUST treat the server-calculated order total and its currency (USD) as
  the only source of the amount charged. Order creation and payment initiation requests MUST NOT
  accept any amount, currency, or price field. A request that contains one MUST be rejected as
  an invalid request before any order or payment is created (ERR-003). This applies whether or
  not the value matches the server total.
- **FR-004**: The system MUST reject payment initiation for an order whose total is zero or
  negative, or that is not in USD (ERR-004).

**Payment initiation & approval**

- **FR-005**: A customer MUST be able to initiate a payment for an unpaid order. The system
  creates a corresponding PayPal Sandbox order for the exact server total and returns an approval
  link for PayPal Checkout. Initiation for an unknown order MUST be rejected (ERR-001).
  Initiation for an already-paid order MUST be rejected (ERR-002).
- **FR-006**: An order MUST have at most one active (non-final) payment attempt at a time.
  Initiating again while an attempt is active MUST return that existing attempt rather than
  create a new one.
- **FR-007**: After a payment attempt ends as failed, cancelled or expired, a customer MUST be
  able to start a new attempt for the same unpaid order, unless any payment of that order is in
  "requires review" (FR-044).
- **FR-008**: Orders MUST be immutable once created. Line items, quantities, and unit prices are
  snapshotted at creation, and later catalog price changes do not affect existing orders. There
  is no operation to edit an order. A customer who wants different items creates a new order.
  Every payment attempt for an order MUST therefore use the order's original snapshotted total.
- **FR-009**: The system MUST record customer approval only on trusted PayPal evidence, never
  because the customer was redirected back.
- **FR-010**: An attempt not approved within the approval window MUST become "expired". The
  window is measured from PayPal order creation. Its default is 2 hours 45 minutes, configurable
  up to 2 hours 50 minutes, so that capture stays within PayPal's 3-hour capture period.
- **FR-048**: A payment attempt MUST be recorded as "awaiting approval", with no PayPal reference
  yet, before PayPal is contacted. If the PayPal reference is not obtained (timeout, lost
  response, restart), a repeated initiate request with the same idempotency key MUST reuse the
  same attempt and the same operation identity (FR-025). It then returns the original approval
  link once known. Recovery MUST find attempts that have had no PayPal reference for longer than
  the recovery threshold. Recovery resolves such an attempt by repeating the original create
  request with the same operation identity (FR-025). If PayPal already had the order, this
  returns it; if not, PayPal creates it exactly once. Either way recovery records the reference
  and the attempt continues normally, still expiring under FR-010. If PayPal rejects the request
  with a non-transient error, recovery moves the attempt to "failed", so that the order can be
  paid with a new attempt. No money moves before capture.
- **FR-046**: A customer's return through the PayPal "cancel" path MUST NOT by itself cancel a
  payment. The system MUST check with PayPal first. If the payment is not approved, it becomes
  "cancelled". If it is approved, it becomes "approved" and the cancel is ignored. If PayPal
  cannot be reached, the status MUST stay unchanged and the payment is later resolved by
  recovery or by the approval window (FR-010, FR-031).

**Capture**

- **FR-011**: A customer MUST be able to request capture of an approved payment. The system then
  captures the full approved amount in a single capture. If the payment is still "awaiting
  approval" locally, the system MUST first check approval with PayPal (FR-009). The payment MUST
  move to "processing" before PayPal is asked to capture. Capture of a payment that PayPal does
  not show as approved MUST be rejected (ERR-005). Capture of a payment in a final status MUST
  return its recorded outcome without capturing (ERR-006).
- **FR-012**: The system MUST mark a payment "completed" only when trusted PayPal evidence shows
  the capture as completed, for the same amount and currency as recorded, and for a capture the
  service requested.
- **FR-013**: When the payment is completed, the order MUST be marked "paid" in the same atomic
  change.
- **FR-014**: If PayPal reports the capture as pending, the payment MUST remain "processing" until
  final confirmation. Recovery keeps checking it (FR-031), and FR-033 applies once the maximum
  recovery period has passed.
- **FR-015**: If PayPal definitively declines or fails the capture, including a declined funding
  source, the payment MUST become "failed" (final) with the provider's reason. The order MUST
  remain unpaid. The system MUST NOT send the customer back to re-approve the same payment. The
  customer retries by initiating a new payment attempt for the same order (FR-007). A capture
  whose outcome is unknown is not a decline and follows FR-030 instead.

**Status query**

- **FR-016**: A customer or storefront MUST be able to query a payment by its identifier, and an
  order's payment status by the order identifier. The response includes the status, amount,
  currency, order reference, and the time of the last status change.
- **FR-017**: Reported statuses MUST be limited to: awaiting approval, approved, processing,
  completed, failed, cancelled, expired. "Completed" and "failed" MUST appear only for outcomes
  confirmed by PayPal. The internal status "requires review" (FR-044) MUST be reported to
  customers as "processing".
- **FR-018**: Possessing a payment or order identifier is the only authorization for customer
  status queries. Identifiers exposed to clients MUST be random, carry at least 128 bits of
  entropy, and MUST NOT be sequential or derived from other data. Malformed, unknown, and
  non-existent identifiers MUST all receive the same "not found" response, so a caller cannot
  tell which case applies.
- **FR-019**: The system MUST NOT store, return, or log payer personal data received from PayPal,
  such as name, email, address, phone, or payer account identifiers. The only PayPal data it
  keeps about a payment are the PayPal order and capture references, statuses, amounts, and
  reasons. Status responses MUST NOT expose secrets or provider credentials.

**Idempotency & concurrency**

- **FR-020**: Every initiate and capture request MUST carry a client-supplied idempotency key.
  Requests without one MUST be rejected (ERR-015). A key is scoped to one operation type and one
  target: "initiate" is bound to an order, and "capture" is bound to a payment. Two requests are
  "the same request" when they share the key, the operation type, and the target. Order creation
  is deliberately not idempotent. A duplicate order has no financial effect, because it stays
  unpaid until it is paid through an idempotent initiate and capture.
- **FR-021**: Repeating the same request (FR-020) MUST return the same recorded outcome. It MUST
  NOT create a second payment attempt, a second PayPal order,
  a second capture, or a second status change.
- **FR-022**: Reusing an idempotency key with a different operation type or a different target
  MUST be rejected as a key conflict (ERR-007).
- **FR-049**: An initiate request with a new idempotency key, for an order that already has an
  active attempt, MUST return that existing attempt and its approval link (FR-006). It MUST NOT
  create a new attempt, a new PayPal order, or a status change. The new key MUST then be
  recorded as mapping to that same outcome.
- **FR-023**: When identical requests arrive concurrently, exactly one MUST perform the operation.
  The others MUST return the same recorded outcome, or "in progress, retry shortly" if the
  outcome is not yet recorded (ERR-008). That response MUST include a suggested retry delay
  (default 2 seconds). An operation still in progress after the recovery threshold is handled
  by recovery (FR-031, FR-048).
- **FR-024**: Conflicting concurrent operations on the same payment or order (e.g. two different
  attempts, or a capture racing a notification or a recovery run) MUST be serialized. Only valid
  status transitions may apply. The first transition to commit wins. Each later operation MUST
  re-evaluate against the newly committed status. If that status already reflects its intended
  outcome, the operation returns the recorded outcome with no further change. Otherwise it is
  rejected as an invalid transition, or handled by FR-044.
- **FR-025**: If the service retries a request to PayPal, every retry MUST present PayPal with the
  same operation identity, so that PayPal cannot perform the operation twice. This applies to
  both creating the PayPal order (initiation) and capturing it.
- **FR-026**: The system MUST retain idempotency records for at least 24 hours, and for the life of
  any payment that is not yet final. After a record is removed, its key is treated as new. Even
  so, no duplicate financial effect is possible: a new-key initiate returns the active attempt
  (FR-049) or is rejected for a paid order (ERR-002), and a new-key capture of a final payment
  returns its recorded outcome (ERR-006).

**Webhooks (PayPal notifications)**

- **FR-027**: The system MUST verify the authenticity of every incoming PayPal notification with
  PayPal's verification mechanism, against the merchant's configured webhook registration,
  before acting on it. Unverified notifications MUST be rejected with no state change and logged
  as security events (ERR-012).
- **FR-028**: Each verified notification MUST be processed at most once in effect. Redeliveries
  are acknowledged and cause no further state change.
- **FR-047**: Two outcomes MUST be answered with a temporary-failure response so that PayPal
  redelivers. These outcomes MUST cause no state change and MUST be logged:
  - the notification's authenticity cannot be determined (e.g. PayPal's verification is
    unavailable or times out);
  - a verified notification fails during processing.
  Only a notification that definitively fails verification is rejected as a client error
  (FR-027). A notification is acknowledged as successful only after its effect, or its
  duplicate/flagged outcome, has been recorded.
- **FR-029**: Verified notifications MUST change state normally only when they reference a known
  payment and match its recorded amount and currency. A verified notification for an unknown
  payment MUST be recorded and flagged for review without any state change (ERR-013). A verified
  notification that reports funds captured but cannot be applied normally is handled by FR-044
  (ERR-016). Out-of-order notifications MUST NOT cause invalid or backward transitions.
- **FR-050**: The system MUST act on four kinds of verified notification: customer approval of a
  PayPal order, capture completed, capture pending, and capture declined or failed. Any other
  verified notification kind MUST be recorded and flagged for review, with no state change.
  Examples are a capture reversed or refunded on PayPal's side, which is out of MVP scope.

**Recovery from ambiguous outcomes**

- **FR-030**: When the outcome of a request to PayPal cannot be determined (timeout, lost
  response, interruption), the payment MUST be marked "processing". The system MUST NOT report it
  as completed or failed.
- **FR-031**: The system MUST periodically find payments that have been in "processing" longer
  than a threshold (default 10 minutes). It MUST query PayPal for their authoritative state and
  move each one to the matching final status. Recovery MUST also check "approved" payments
  against PayPal. While a payment is within its approval window, recovery MUST NOT change its
  status unless PayPal shows a capture (FR-034, FR-044).
- **FR-032**: Recovery MUST obey all invariants and idempotency rules. It MUST NOT cause a second
  capture.
- **FR-033**: Payments still unresolved after the maximum recovery period (default 24 hours) MUST
  be flagged for manual review with an operator alert, and remain "processing". Recovery MUST
  keep checking them, so that a later PayPal outcome is still applied.
- **FR-044**: When trusted PayPal evidence shows funds were captured for a payment, but the
  capture cannot be applied
  normally, the payment MUST move to the internal status "requires review", with the PayPal
  capture evidence recorded. This covers four cases: the captured amount or currency differs
  from the recorded payment; the payment is already cancelled, expired or failed; the order is
  already paid by another payment; or the service never requested a capture for that payment. While
  any payment of an order is in "requires review":
  - the order MUST NOT be marked "paid" by that payment;
  - no new payment attempt may be initiated for the order (rejected as "order under review");
  - an operator alert and an audit entry MUST be raised.
  Resolution is a manual operator action outside this MVP. The service MUST NOT automatically
  move a payment out of "requires review".
  If trusted PayPal evidence shows an additional capture on a payment that is already
  "completed", the payment MUST stay "completed" and the order stays "paid". The additional
  capture evidence MUST be recorded, and the payment flagged for manual review with an operator
  alert.
- **FR-034**: For a payment approved by the customer whose capture was never requested, recovery
  MUST NOT capture on the customer's behalf. Only an explicit customer capture request may start
  a capture. When the approval window (FR-010) passes, recovery MUST first confirm with PayPal
  that no capture exists, and then move the payment to "expired". The order then remains unpaid
  and can be paid with a new attempt (FR-007). If PayPal shows a capture for a payment the
  service never requested to capture, at any time, the payment MUST move to "requires review"
  (FR-044). It MUST NOT be resolved as "completed".

**Audit trail**

- **FR-035**: Every payment status change MUST produce exactly one status-change audit entry
  (INV-007). The entry records
  the payment, previous and new status, source (customer request, notification, or recovery, the
  only sources of status changes), PayPal reference (if any), correlation identifier, and UTC
  timestamp. The entry MUST be recorded
  together with the change, so neither exists without the other.
- **FR-036**: Rejected notifications, flagged mismatches, idempotency conflicts, items flagged for
  manual review, and operator access attempts MUST also be recorded in the audit trail. Each
  entry records its source (notification, customer request, recovery, or operator request), the
  correlation identifier, and a UTC timestamp.
- **FR-037**: Audit entries MUST be append-only. They cannot be modified or deleted through the
  service.
- **FR-038**: Operators MUST be able to retrieve the complete, time-ordered history of any payment,
  and the list of payments in "requires review" or flagged for manual review.
- **FR-045**: Operator capabilities (FR-038) MUST require a dedicated operator access key, supplied
  through configuration and distinct from the PayPal credentials. Requests with a missing or
  invalid key MUST be rejected without revealing any payment data, and recorded as security
  events. The operator key MUST NOT appear in responses, logs, or audit entries. Customer-facing
  status queries (FR-016) do not grant operator access. Each operator key MUST be a random value of
  at least 32 characters. If no configured key meets this, operator endpoints MUST be unavailable
  and readiness MUST report it (FR-043). Up to two keys MAY be configured at once, a current key
  and a previous key, and both are accepted. This lets a key be rotated without interruption, by
  adding the new key and then removing the old one.

**Security & environment**

- **FR-039**: The system MUST operate against PayPal Sandbox only. The only PayPal address it
  accepts is the Sandbox address (`api-m.sandbox.paypal.com`). If any other PayPal address is
  configured, including the live address, readiness MUST report "not ready" and every payment
  operation MUST be refused before PayPal is contacted. No setting may enable live PayPal or real
  money. Compliance is verifiable in two ways: by configuring a non-Sandbox address and observing
  the refusal, and by confirming that the live address (`api-m.paypal.com`) appears nowhere in
  the service's configuration or defaults (Constitution Principle IV).
- **FR-040**: The system MUST refuse to process payments if Sandbox credentials or the webhook
  registration are missing or invalid, and report this through its readiness status.
- **FR-041**: PayPal credentials, PayPal access tokens, the operator access key, and payer personal
  data (FR-019) MUST NOT appear in any response, log, audit entry, or error message.
- **FR-042**: The service MUST generate its own correlation identifier for every incoming request,
  notification, and recovery run. It MUST carry that identifier through the resulting work and
  return it in every response. The identifier appears in logs and audit entries. A client may
  send its own reference. If that reference has at most 64 characters drawn only from letters,
  digits, "-" and "_", it is recorded alongside as a secondary reference. Otherwise it is
  ignored. A client value is never used as the service's correlation identifier.
- **FR-051**: The system MUST limit request rates per client address. The defaults are
  configurable:
  - order creation, payment initiation, and capture: 30 requests per minute combined;
  - status queries: 120 requests per minute;
  - operator endpoints: after 10 invalid operator access-key attempts within a minute, that
    client is blocked from operator endpoints for 15 minutes.
  Requests over a limit MUST be rejected as "too many requests", with a suggested retry delay
  and no state change (ERR-019). Rejections on operator endpoints are recorded as security
  events. The PayPal webhook endpoint MUST NOT be rate limited, because it is protected by
  verification (FR-027) and dropping genuine events would break FR-047.
- **FR-043**: The system MUST report its liveness, and its readiness (data store reachable,
  Sandbox configuration valid).

### Payment Invariants

These MUST hold at all times, including under retries, concurrency, notifications and recovery.

- **INV-001**: An order is paid at most once. At most one payment per order is ever "completed".
- **INV-002**: A completed payment's captured amount and currency equal the server-calculated
  order total at initiation (USD), exactly.
- **INV-003**: No payment is "completed" without recorded trusted PayPal evidence of its capture,
  including the capture reference.
- **INV-004**: Each payment has at most one capture. The captured total never exceeds the approved
  amount.
- **INV-005**: Status changes follow only the allowed transitions:
  awaiting approval → approved (FR-009) | cancelled (FR-046) | expired (FR-010) | failed (FR-048);
  approved → processing (customer capture request, FR-011) | expired (FR-034);
  processing → completed (FR-012) | failed (FR-015);
  any status except completed → requires review, only on trusted PayPal evidence of a capture
  that cannot be applied normally (FR-044).
  Completed, failed, cancelled and expired are final for normal processing. They can be left only
  through the FR-044 exception path. "Requires review" is left only by manual operator action
  outside the MVP.
- **INV-006**: An order is "paid" if and only if exactly one of its payments is "completed".
- **INV-007**: Every status change has exactly one matching status-change audit entry, and every
  status-change audit entry corresponds to exactly one status change. Other audit entries, such
  as rejected notifications, flagged mismatches, idempotency conflicts, manual-review flags and
  security events (FR-036, FR-045), record events that are not status changes. They never
  represent or cause a status change.
- **INV-008**: The same idempotency key always maps to the same operation type, the same target,
  and the same outcome.
- **INV-009**: No unverified notification has ever caused a state change.

### Key Entities

- **Product**: an item the merchant sells, with a name and a server-set USD unit price.
- **Order**: a customer's purchase of products in quantities. It is immutable after creation. It
  holds snapshotted line items (product, quantity, unit price at creation), a server-calculated
  USD total, and a payment state (unpaid or paid). It has zero or more payment attempts.
- **Payment (attempt)**: one attempt to pay an order through PayPal. It holds the amount,
  currency, status, PayPal order reference (once known), PayPal capture reference (once captured),
  approval window, and timestamps. The status is one of: awaiting approval, approved, processing,
  completed, failed, cancelled, expired, or the internal status requires review (FR-044), which
  customers see as processing (FR-017).
- **Idempotency Record**: the link between a client-supplied key, its operation type and target
  (order or payment), and the recorded outcome.
- **Webhook Event**: a notification received from PayPal, with its provider event identifier,
  verification result, processing result (applied, duplicate, rejected, flagged), and time
  received.
- **Audit Entry**: an append-only record of a status change or security-relevant event (see
  FR-035, FR-036).

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: In manual Sandbox runs, at least 95% of payments complete within 2 minutes. The
  time is measured from the customer's initiate request to the first status query that shows
  "paid". Time between being sent to PayPal Checkout and returning from it is excluded.
- **SC-002**: In a test of 100 duplicate requests (sequential and concurrent) across initiate and
  capture, 0 orders are charged more than once and 100% of duplicates receive the same outcome as
  the original (or "in progress, retry" followed by it).
- **SC-003**: 100% of notifications that fail authenticity verification are rejected, and 0 of them
  change any payment or order.
- **SC-004**: 0 payments are ever shown as "completed" without PayPal confirmation, and 0 are
  charged an amount different from the server total. This is verified across all acceptance tests
  including tampered-amount attempts.
- **SC-005**: 95% of payments left ambiguous are resolved to their true final outcome within 15
  minutes of PayPal becoming reachable, meaning the first moment PayPal successfully answers a
  request from the service, as measured in simulated-outage tests. 100% are either resolved or
  flagged for manual review within 24 hours.
- **SC-006**: After PayPal confirms an outcome, a status query reflects it within 5 seconds in 95%
  of cases.
- **SC-007**: 100% of payment status changes have a matching audit entry, and a reviewer can
  reconstruct any payment's full history from the audit trail alone.
- **SC-008**: 0 occurrences of PayPal credentials, access tokens, the operator access key, or payer
  personal data in responses, logs or audit entries, verified by automated scanning of test output.
- **SC-009**: Every functional requirement (FR-001–FR-051) and invariant (INV-001–INV-009) has at
  least one passing acceptance test.
- **SC-010**: In tests where PayPal reports a capture that cannot be applied normally, 100% of
  affected payments end in "requires review" with an operator alert, and 0 of their orders accept
  another payment attempt.

## Assumptions

- The single merchant and its product catalog are simulated and preconfigured. Catalog management
  is out of scope.
- Customers are anonymous. There are no accounts or login. Access to an order or payment depends
  on holding its random identifier of at least 128 bits (FR-018).
- The storefront or client that calls this service is trusted to relay customer actions, but not
  trusted for amounts (FR-003).
- All amounts are USD with two decimal places. Partial capture and authorize-then-capture are out
  of scope. Payment uses PayPal's immediate capture intent.
- Default thresholds may be tuned during planning within these bounds:
  - Approval window: 2 hours 45 minutes (FR-010), at most 2 hours 50 minutes. It MUST NOT exceed
    the period during which PayPal Sandbox keeps an approved order capturable (3 hours, verified
    during planning).
  - Recovery threshold: 10 minutes, bounded 1–60 minutes. This is long enough for normal PayPal
    responses and notifications to arrive first.
  - Maximum recovery period: 24 hours. It must be at least the approval window.
  - Idempotency retention: at least 24 hours. This is longer than any retry a client could
    reasonably make.
- Order limits (100 per line, 20 lines, USD 10,000.00 total) are MVP defaults chosen to stay well
  within Sandbox limits.
- PayPal Sandbox accounts (merchant and buyer) and a webhook registration are available to the
  team. If the webhook registration is missing or invalid at runtime, the service is not ready
  and refuses payments (FR-040). Manual Sandbox end-to-end runs follow the constitution's Tier 2
  rules.
- Operator access to audit history is internal (no customer-facing UI) and is protected by an
  operator access key (FR-045). The exact interface is decided during planning.
- Audit and payment records are retained for the life of the Sandbox project. No deletion policy
  is required for the MVP.
