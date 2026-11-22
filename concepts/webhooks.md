# Webhooks

A webhook is an HTTP request that the API provider sends to a URL the client registered, to report that an event happened. It reverses the usual direction: the server calls the client. Webhooks replace polling when events are rare and the client needs to know soon.

## Polling versus webhooks

| Property | Polling | Webhook |
|---|---|---|
| Who initiates | Client | Server |
| Delay before the client knows | Up to one polling interval | Seconds |
| Wasted requests | Most polls return nothing | None |
| Client needs a public endpoint | No | Yes |
| Delivery guarantee | The client controls it | The provider must retry |

## Registration

```http
POST /webhook_endpoints
Content-Type: application/json

{
  "url": "https://shop.example.com/hooks/payments",
  "events": ["payment.succeeded", "payment.failed"]
}
```

The response includes a signing secret, which is shown once. The client subscribes to named event types and never to "everything", so new event types do not surprise old integrations.

## The event payload

```json
{
  "id": "evt_5521",
  "type": "payment.succeeded",
  "created": 1767225600,
  "data": { "payment_id": "pay_77", "amount": 4500, "currency": "usd" }
}
```

Every event has its own identifier, a type in `resource.action` form, and a creation time. There are two payload styles. A full payload carries the resource. A thin payload carries only identifiers, and the client fetches the current state. Thin payloads avoid stale data and leak less if a request reaches the wrong URL.

## Five rules for delivery

| Rule | Detail |
|---|---|
| Sign every request | The provider computes an HMAC (a keyed hash) of the timestamp and body with the shared secret, and sends it in a header. The client recomputes it and rejects a mismatch |
| Prevent replay | The signature covers a timestamp, and the client rejects requests older than about 5 minutes |
| Retry on failure | Any response outside 2xx, or no response within a few seconds, triggers retries with exponential backoff over hours or days |
| Deliver at least once | The same event can arrive twice, so the client deduplicates on the event `id` |
| Do not promise order | Event B can arrive before event A. The client compares timestamps or fetches the current resource |

## What the client must do

1. Verify the signature before reading the body.
2. Return 2xx quickly, within a few seconds, and do the real work in a background job.
3. Store processed event identifiers, and skip any identifier already seen.

A client that does slow work before responding causes timeouts, the timeouts cause retries, and the retries cause duplicate processing.

## Operations the provider should expose

- `GET /events` so a client can list recent events and recover after an outage.
- A way to resend a specific event.
- A delivery log for each endpoint, showing response codes.
- Automatic disabling of an endpoint that has failed for several days, with an email to the owner.

The first item is the important one. Webhooks are a notification, and the events list is the source of truth.

## What the interviewer probes

- "How does the client know a webhook is really from you?" The signature, never an IP allowlist alone.
- "The client was down for a day. What happens?" Retries with backoff, and then the events endpoint for recovery.
- "Why not keep a connection open instead?" WebSockets and server-sent events suit browsers and live screens. Webhooks suit server-to-server integration.

## Go deeper

- [Grokking Modern API Design Interview](https://www.designgurus.io/course/grokking-modern-api-design-interview?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-webhooks) has full lessons on webhooks, real-time delivery, and asynchronous APIs.
- Lesson: [Webhooks: Designing the API That Calls Back](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/webhooks-designing-the-api-that-calls-back?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-webhooks), in Grokking Modern API Design Interview
- See webhooks in use in [Design a notifications API](../questions/design-a-notifications-api.md).
- Next concept: [long-running operations](long-running-operations.md).
- Free article: [Grokking Webhooks](https://www.designgurus.io/blog/grokking-webhooks?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-webhooks), a guide to pushing events to clients in place of polling.
- Free answer: [What are webhooks and how do they differ from traditional API calls?](https://www.designgurus.io/answers/detail/what-are-webhooks-and-how-do-they-differ-from-traditional-api-calls-in-system-integration?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-webhooks)
