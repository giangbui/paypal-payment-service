# Contract: Outbound PayPal Integration and Webhook Event Mapping

**Feature**: [../spec.md](../spec.md) | **Research**: [../research.md](../research.md) R7, R8, R9

This file defines what the service sends to PayPal (Orders v2, **Sandbox only**) and how each
PayPal response or event maps to a payment transition. The `PayPalGateway` port
(`domain/ports.py`) is the code-level contract. Its fake in Tier 1 tests MUST implement exactly
these behaviors.

Base URL: `https://api-m.sandbox.paypal.com`. It is fixed, and any other value makes the service
not ready (FR-039). All calls use HTTPS, a connect timeout of 5 s and a read timeout of 15 s.

## Port: `PayPalGateway`

| Operation | HTTP | Idempotency | Retries (R7) |
|---|---|---|---|
| `get_access_token()` | `POST /v1/oauth2/token` (client credentials) | n/a | transport/5xx/429 ×3 |
| `create_order(request_id, payment_public_id, amount)` | `POST /v2/checkout/orders` | `PayPal-Request-Id: {payments.paypal_create_request_id}` | transport/5xx/429 ×3, same ID |
| `get_order(paypal_order_id)` | `GET /v2/checkout/orders/{id}` | read-only | transport/5xx/429 ×3 |
| `capture_order(paypal_order_id, request_id)` | `POST /v2/checkout/orders/{id}/capture` | `PayPal-Request-Id: {payments.paypal_capture_request_id}` | transport/5xx/429 ×3, same ID |
| `verify_webhook(headers, raw_body)` | `POST /v1/notifications/verify-webhook-signature` | read-only | **none** (an unavailable verify API gives 503, and PayPal redelivers, FR-047) |

The gateway returns typed results that contain **no payer data**:

- `PayPalOrder(id, status, approval_url, captures: list[PayPalCapture])`
- `PayPalCapture(id, status, amount: Decimal, currency, reason)`
- errors: `PayPalUnavailable` (ambiguous or transient), `PayPalRejected(issue_code)`
  (definitive 4xx), `PayPalAuthError`.

## create_order request body (fixed shape)

```json
{
  "intent": "CAPTURE",
  "purchase_units": [{
    "reference_id": "default",
    "custom_id": "<payment public_id>",
    "invoice_id": "<payment public_id>",
    "amount": { "currency_code": "USD", "value": "<orders.total_amount as string>" }
  }],
  "payment_source": { "paypal": { "experience_context": {
    "user_action": "PAY_NOW",
    "shipping_preference": "NO_SHIPPING",
    "return_url": "<PUBLIC_BASE_URL>/v1/checkout/return",
    "cancel_url": "<PUBLIC_BASE_URL>/v1/checkout/cancel"
  }}}
}
```

The amount always comes from the order row (FR-003). No client input reaches this body.

## Capture result mapping (customer request or recovery)

| PayPal result | Payment transition | Customer HTTP |
|---|---|---|
| Capture `COMPLETED`, amount and currency equal `payments.amount` | processing → completed; order → paid | 200 |
| Capture `COMPLETED`, amount or currency mismatch | → requires_review (FR-044) | 202 (shown as processing) |
| Capture `PENDING` | stays processing; store capture ID | 202 |
| Capture `DECLINED` / `FAILED`, or 422 `INSTRUMENT_DECLINED`, `PAYER_ACTION_REQUIRED`-type declines | processing → failed (reason = issue code) | 200 |
| 422 `ORDER_ALREADY_CAPTURED` | `get_order`, then apply the existing capture per the rows above | 200/202 |
| 422 `ORDER_NOT_APPROVED` | processing → failed (`paypal_order_not_approved`). This should not happen, because approval is recorded only on trusted evidence before T1, so it is logged at ERROR level. | 200 |
| 404 / order VOIDED or expired | processing → failed (`paypal_order_expired`) | 200 |
| Timeout, transport error, 5xx after retries | stays processing (ambiguous, FR-030) | 202 |

## Order status mapping (approval, cancel and recovery checks)

| PayPal order status | Local awaiting_approval | Local approved |
|---|---|---|
| `CREATED` / `PAYER_ACTION_REQUIRED` | no change (cancel path → cancelled, FR-046; past window → expired) | n/a |
| `APPROVED`, no captures | → approved | no change (recovery past window → expired, FR-034) |
| `COMPLETED` or any capture present | → requires_review (unrequested capture, FR-044) | → requires_review |
| `VOIDED` / 404 | past window → expired, otherwise no change | past window → expired (FR-034), otherwise no change; recovery keeps checking (FR-031) |

## Webhook event mapping (after verification SUCCESS; one DB transaction per event)

Locking: the payment is first looked up without a lock. The transaction then locks the
`orders` row, then the `payments` row, and only then inserts the `webhook_events` row and applies
the effect (research R5). The `webhook_events` insert has an FK to the payment, so inserting it
before the locks would take a lock on the payment ahead of the order. An event for an unknown
payment takes no row locks.

Payment lookup order:

1. `custom_id` (payment public ID);
2. for capture resources, `supplementary_data.related_ids.order_id`, and for order resources,
   `resource.id`, matched against `payments.paypal_order_id`.

| Event type | Condition | Effect | `processing_result` |
|---|---|---|---|
| any | event ID already stored | none | (duplicate, 200, not re-stored) |
| any | payment not found | review flag `unknown_payment_event` (ERR-013) | flagged_unknown_payment |
| `CHECKOUT.ORDER.APPROVED` | payment awaiting_approval | → approved | applied |
| `CHECKOUT.ORDER.APPROVED` | payment already past approved | none | stale_ignored |
| `PAYMENT.CAPTURE.COMPLETED` | processing, capture requested, amount matches | → completed, order paid | applied |
| `PAYMENT.CAPTURE.COMPLETED` | already completed with the same capture ID | none | no_change |
| `PAYMENT.CAPTURE.COMPLETED` | completed with a **different** capture ID | review flag `additional_capture` (FR-044) | requires_review |
| `PAYMENT.CAPTURE.COMPLETED` | amount mismatch, capture never requested, or payment cancelled, expired or failed, or order paid by another payment | → requires_review, order review_hold | requires_review |
| `PAYMENT.CAPTURE.PENDING` | processing | store capture ID, stay processing | no_change |
| `PAYMENT.CAPTURE.DENIED` / `PAYMENT.CAPTURE.DECLINED` | processing | → failed | applied |
| `PAYMENT.CAPTURE.DENIED` / `DECLINED` | final status | none | stale_ignored |
| anything else (e.g. `PAYMENT.CAPTURE.REVERSED`, `…REFUNDED`) | any | review flag `unsupported_event` (FR-050) | flagged_unsupported |

HTTP answers:

- **200** after the transaction commits.
- **400** when verification returns `FAILURE` or headers are missing. No row is written to
  `webhook_events`; a security audit `event` entry is written instead.
- **503** when verification is unavailable, or on any exception during processing. The
  transaction is rolled back, so PayPal redelivers.

## Tier 1 fakes and fixtures

- `FakePayPalGateway` is in-memory. It honors `PayPal-Request-Id` replay semantics and the
  one-capture-per-order rule, and it can be scripted to return any row of the tables above,
  including a "capture succeeded but the response was lost" mode.
- Recorded JSON fixtures for `respx` tests of the real HTTP client live in
  `tests/fixtures/paypal/`. They are stripped of payer data before commit.
