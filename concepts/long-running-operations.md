# Long-Running Operations

A long-running operation is work that takes longer than a client should wait on one HTTP request, such as a video transcode, a data export, or a batch import. The standard design accepts the request at once with 202 Accepted, returns a status resource, and lets the client poll that resource or receive a webhook when the work ends.

## Why not keep the request open

Load balancers and proxies commonly close idle connections after 30 to 60 seconds. A mobile client can lose its connection at any moment. If the only copy of the result is the response to one long request, a dropped connection loses the work. A status resource gives the result an address that outlives the connection.

## The three calls

**1. Start the work.**

```http
POST /exports
Idempotency-Key: 0d4f6c1e-52a7-4c0b-9a0e-3b7f1f1d9c55
Content-Type: application/json

{ "format": "csv", "range_days": 90 }
```

```http
HTTP/1.1 202 Accepted
Location: /operations/op_314

{ "id": "op_314", "status": "pending" }
```

**2. Check the status.**

```http
GET /operations/op_314
```

```json
{
  "id": "op_314",
  "status": "running",
  "progress_percent": 40
}
```

**3. Read the result.** When `status` becomes `succeeded`, the body gains a `result` field with a link such as `/exports/exp_88`. When it becomes `failed`, the body gains the standard `error` object.

## The status resource

| Field | Purpose |
|---|---|
| `id` | Identifier of the operation |
| `status` | One of `pending`, `running`, `succeeded`, `failed`, `canceled` |
| `progress_percent` | Optional. Include it only if the value is meaningful |
| `result` | Link to the created resource, present on success |
| `error` | The error object, present on failure |
| `expires_at` | When the status record and the result are deleted |

`GET /operations/op_314` returns 200 for every state, including `failed`. The request for the status succeeded, even though the operation did not.

## Polling without waste

| Technique | Effect |
|---|---|
| `Retry-After` on the status response | The server tells the client when to ask again |
| Exponential backoff in the client | Poll after 1 second, then 2, then 4, up to a cap such as 30 |
| Webhook on completion | The client polls only as a fallback |
| Long polling | The server holds the status request open until the state changes or about 30 seconds pass |

Offering both polling and a [webhook](webhooks.md) is the strongest answer. Polling works for every client, and the webhook removes the delay for clients that can receive one.

## Cancellation and retries

- `POST /operations/op_314/cancel` requests cancellation. It returns 200 with the current state, because cancellation may not be immediate.
- The start request takes an [idempotency key](idempotency.md), so a retried `POST /exports` returns the same operation and does not start a second export.
- A concurrency limit, such as 5 running exports for each account, protects the workers. A request above the limit returns 429.

## Operation resource or status on the resource

There are two forms. A generic `/operations` collection, shown above, works for any kind of slow work. The other form puts `status` on the target resource itself, as in `GET /exports/exp_88` returning `"status": "processing"`. The second form is simpler when the API has only one kind of slow work.

## What the interviewer probes

- "How long is the result kept?" State a period, such as 7 days, and return it in `expires_at`.
- "What does the client see if a worker crashes halfway?" The operation returns to `pending` and is retried, or it moves to `failed` with a retryable error code.
- "When is 202 wrong?" When the work finishes in under a second. Then a normal 201 is simpler.

## Go deeper

- [Grokking Modern API Design Interview](https://www.designgurus.io/course/grokking-modern-api-design-interview?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-long-running-operations) has full lessons on asynchronous APIs and on streaming responses from AI models.
- Lesson: [Async APIs for Long Running Work](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/async-apis-for-long-running-work?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-long-running-operations), in Grokking Modern API Design Interview
- Lesson: [Polling vs. Long-Polling vs. WebSockets vs. Webhooks](https://www.designgurus.io/course-play/grokking-the-system-design-interview/doc/polling-vs-longpolling-vs-webhooks?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-long-running-operations), in Grokking the System Design Interview
- See the pattern in [Design a file upload API](../questions/design-a-file-upload-api.md).
- Next concept: [caching and conditional requests](caching-and-conditional-requests.md).
- Free answer: [What is polling vs long-polling vs webhooks?](https://www.designgurus.io/answers/detail/what-is-polling-vs-long-polling-vs-webhooks?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-long-running-operations), the ways a client learns that an operation has finished.
