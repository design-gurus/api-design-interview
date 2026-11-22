# Design a Payments API

A payments API lets a merchant's server charge a customer and refund the charge later. The whole design turns on one requirement: a request that is retried after a network failure must never charge the customer twice. Every other decision is secondary to that one.

## Requirements to clarify

- Who calls the API: the merchant's server only, or a browser as well? Card numbers should never pass through the merchant's server.
- Is the charge one step, or authorize first and capture later? Hotels and marketplaces need two steps.
- Are partial refunds and multiple refunds allowed?
- How does the merchant learn about results that arrive later, such as a bank transfer that settles after two days?

## Resources

| Resource | Notes |
|---|---|
| Payment | Amount, currency, status, a reference to a payment method |
| Refund | Belongs to a payment and has its own status |
| Payment method | A token that stands for card details, created by the client library |
| Event | A record of each state change, delivered by webhook |

Amounts are integers in minor units, so 4500 means 45.00 dollars. A floating-point amount is an error that interviewers notice immediately.

## Endpoints

| Method | Path | Purpose |
|---|---|---|
| POST | `/payments` | Create and authorize a payment |
| GET | `/payments/{id}` | Read a payment |
| GET | `/payments` | List payments, with cursor pagination |
| POST | `/payments/{id}/capture` | Capture an authorized payment |
| POST | `/payments/{id}/cancel` | Release an authorization |
| POST | `/payments/{id}/refunds` | Refund all or part of a payment |
| GET | `/events` | List events, for recovery after missed webhooks |

## One operation in detail

```http
POST /payments
Authorization: Bearer sk_live_abc
Idempotency-Key: 7f9c2ba4-e88f-41d1-9c1a-1f0c3a5d2b6e
Content-Type: application/json

{
  "amount": 4500,
  "currency": "usd",
  "payment_method": "pm_19",
  "capture": true,
  "metadata": { "order_id": "ord_81" }
}
```

```http
HTTP/1.1 201 Created

{
  "id": "pay_77",
  "status": "succeeded",
  "amount": 4500,
  "currency": "usd",
  "amount_refunded": 0
}
```

| Failure | Status | Error code |
|---|---|---|
| Missing or negative amount | 400 | `invalid_amount` |
| Card declined | 402 | `card_declined` |
| Same key, different body | 400 | `idempotency_key_reused` |
| Same key, first request still running | 409 | `request_in_progress` |
| Bank or card network unavailable | 503 | `processor_unavailable` |

## The decisions that matter

1. **Idempotency.** The key and the payment are written in one transaction. A retry with the same key returns the stored response. See [idempotency](../concepts/idempotency.md).
2. **A status that can be "not yet known".** Some payment methods finish later, so `status` includes `processing` and `requires_action`. The final result arrives by [webhook](../concepts/webhooks.md), and `GET /payments/{id}` always returns the current truth.
3. **Refund as a resource.** A refund has its own identifier, amount, and status. The server rejects a refund larger than `amount` minus `amount_refunded` with 400.

## What the interviewer probes

- "The client timed out and never saw a response. What does it do?" It retries with the same key and receives the original result.
- "Two refund requests arrive at once, and each is valid alone." The check and the update run in one transaction on the payment row, so the second request fails.
- "Why is a declined card a 402 and not a 200 with `status: failed`?" Both designs exist. State one and apply it everywhere.
- "How do you keep card numbers away from the merchant?" The browser sends them directly to the provider and receives a token.

## Go deeper

- [Grokking Modern API Design Interview](https://www.designgurus.io/course/grokking-modern-api-design-interview?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-payments-api) has a payment API capstone with every operation, state, and failure specified.
- Lesson: [Capstone: Design a Payment API](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/capstone-design-a-payment-api?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-payments-api), in Grokking Modern API Design Interview
- Lesson: [Interview Question: Design a Checkout API](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/interview-question-design-a-checkout-api?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-payments-api), in Grokking Modern API Design Interview
- Lesson: [Idempotency Keys](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/idempotency-keys?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-payments-api), in Grokking Modern API Design Interview
- [Grokking the System Design Interview](https://www.designgurus.io/course/grokking-the-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-payments-api) covers the systems behind the contract.
- Related: [error design](../concepts/error-design.md).
- Free article: [Designing an Online Payment Processing System](https://www.designgurus.io/blog/design-online-payment-processing-system?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-payments-api), the system design behind this API.
- Free answer: [Stripe API Design Interview: What to Expect and How to Prepare](https://www.designgurus.io/answers/detail/stripe-api-design-interview-expectations?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-payments-api)
