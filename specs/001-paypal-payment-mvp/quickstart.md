# Quickstart & Validation Guide: PayPal Sandbox Payment Service MVP

**Feature**: [spec.md](spec.md) | **Plan**: [plan.md](plan.md) | **API**: [contracts/openapi.yaml](contracts/openapi.yaml)

This guide shows how to run the service locally and check that it behaves as the spec requires.
It contains no implementation code. Exact commands may be adjusted during implementation; if so,
update this file in the same change.

## 1. Prerequisites

- Docker with Docker Compose v2.
- A PayPal **Sandbox** REST app (client ID and secret) and a Sandbox buyer account, from the
  PayPal developer dashboard. Live credentials MUST NOT be used (Constitution IV).
- Needed **only for Tier 2** (Section 5):
  - a public HTTPS tunnel to your machine, e.g. a tunnelling tool of your choice;
  - a Sandbox webhook registered at `<tunnel-url>/v1/webhooks/paypal` for the events
    `CHECKOUT.ORDER.APPROVED`, `PAYMENT.CAPTURE.COMPLETED`, `PAYMENT.CAPTURE.PENDING` and
    `PAYMENT.CAPTURE.DENIED`. Note its **webhook ID**.

## 2. Configure

Copy `.env.example` to `.env` and fill in these values (never commit `.env`):

| Variable | Notes |
|---|---|
| `PAYPAL_CLIENT_ID`, `PAYPAL_CLIENT_SECRET` | Sandbox app |
| `PAYPAL_WEBHOOK_ID` | From the webhook registration |
| `PAYPAL_BASE_URL` | Leave at the default `https://api-m.sandbox.paypal.com` |
| `OPERATOR_KEY_CURRENT` | ≥ 32 random characters, e.g. `python -c "import secrets;print(secrets.token_urlsafe(32))"` |
| `PUBLIC_BASE_URL` | `http://localhost:8000`, or your tunnel URL for Tier 2 |
| `STOREFRONT_RESULT_URL` | Optional. If unset, the redirect endpoints return JSON |

## 3. Run

```bash
docker compose up -d db                       # PostgreSQL 16
docker compose run --rm api alembic upgrade head
docker compose run --rm api python -m payment_service.seed   # demo catalog
docker compose up -d api worker               # API on :8000 + recovery worker
curl -s localhost:8000/health/ready           # expect {"status":"ok", ...}
```

## 4. Tier 1 verification (automated, isolated, runs in CI)

```bash
docker compose run --rm test                  # lint, types, import contracts, pytest (Tier 1 only)
docker compose run --rm test pytest tests/unit/test_state_machine.py -q            # single file
docker compose run --rm test pytest -k "idempotency and concurrent" -q             # by keyword
docker compose run --rm test ./scripts/check_migrations.sh   # upgrade→downgrade→upgrade + alembic check
```

Expected outcomes:

- All tests pass, and the coverage gates hold (≥ 90% for services and the PayPal integration,
  ≥ 80% overall).
- The run collects **0** `sandbox_e2e` tests (Constitution VI).
- No network calls go anywhere except the `db-test` container.

Key Tier 1 scenarios, by spec reference:

| Scenario | Spec |
|---|---|
| Order 2×A(10.00) + 1×B(5.25) totals exactly 25.25 | US1-6, FR-002 |
| Any `amount` / `price` field → 422 `amount_fields_not_accepted` | US1-3, FR-003 |
| 100 duplicate initiate and capture requests, sequential and threaded → 1 PayPal order, 1 capture, identical outcomes | US3, SC-002 |
| Capture request races `PAYMENT.CAPTURE.COMPLETED` → exactly 1 transition and 1 audit entry | US3-9, FR-024 |
| Forged, missing or invalid webhook signature → 400, 0 state change | US4-2, SC-003 |
| Verify API unavailable → 503, then redelivery is processed exactly once | US4-6, FR-047 |
| Capture response lost → `processing`, then the worker resolves it to `completed` with no 2nd capture | US5-1/2/3, SC-005 |
| Unrequested capture, or amount mismatch → `requires_review` (shown as `processing`), order blocked | US4-5, FR-044, SC-010 |
| Updating or deleting an audit entry raises an error | US6-2, FR-037 |
| Non-Sandbox `PAYPAL_BASE_URL` → `/health/ready` 503, initiate → 503 | US7-2, FR-039 |
| Secret, token, key and PII scan over all captured logs and responses → 0 hits | US7-5, SC-008 |

## 5. Tier 2 verification (manual Sandbox E2E, only with explicit authorization)

Do this only when a human explicitly authorizes a specific run (Constitution VI).

```bash
RUN_SANDBOX_E2E=1 docker compose run --rm test pytest -m sandbox_e2e -v
```

The guard refuses to run unless `RUN_SANDBOX_E2E=1` is set, the Sandbox credentials are present,
and the base URL is the Sandbox URL.

Manual happy path, using a browser and curl against [contracts/openapi.yaml](contracts/openapi.yaml):

1. `GET /v1/products` → choose products. `POST /v1/orders` → `order_id`.
2. `POST /v1/orders/{order_id}/payments` with an `Idempotency-Key` → open `approval_url`, then
   log in as the Sandbox buyer and approve.
3. The browser lands on `/v1/checkout/return`, and the status is `approved`.
4. `POST /v1/payments/{payment_id}/capture` with a new `Idempotency-Key` → 200 `completed`.
   `GET /v1/orders/{order_id}` → `paid`.
5. Operator: `GET /v1/operator/payments/{payment_id}/history` with `X-Operator-Key` → shows the
   ordered transitions, including the `PAYMENT.CAPTURE.COMPLETED` webhook as `no_change` or
   `applied`.

Tier 2 must also confirm these items (research.md, marked *to confirm in Tier 2*):

- [ ] Re-sending `create_order` with the same `PayPal-Request-Id` returns the same PayPal order.
- [ ] A second capture of a captured order returns `ORDER_ALREADY_CAPTURED`.
- [ ] Sandbox negative testing produces an `INSTRUMENT_DECLINED` → payment `failed`, and a new
  attempt succeeds.
- [ ] The exact name of the capture-declined event (`PAYMENT.CAPTURE.DENIED` vs `…DECLINED`).
- [ ] The time an order remains capturable after creation is ≥ the configured approval window
  plus a margin.

Record each run (date, operator, scenarios, outcome, any deviations) in
`specs/001-paypal-payment-mvp/sandbox-runs.md`.

## 6. Troubleshooting

- `/health/ready` returns 503: the `checks` field names the failing item (database, Sandbox
  URL, credentials, webhook ID, operator key). Secret values are never shown.
- Webhooks return 400 in Tier 2: check that `PAYPAL_WEBHOOK_ID` is the **webhook** ID (not the
  client ID), and that the event comes from a real Sandbox transaction. Simulator events cannot
  be verified.
