# Design a Notifications API

A notifications API lets other services send a message to a user by email, SMS, or mobile push. The caller wants a fast answer, and the real delivery takes seconds and can fail later. The design therefore turns on an asynchronous send: the API accepts the request with 202, and the caller follows the result through a status resource or a webhook.

## Requirements to clarify

- Which channels: email, SMS, push, or all three?
- Does the caller send finished text, or a template name with variables?
- Do users have preferences, such as "no marketing SMS"?
- Does the caller need per-recipient delivery status?
- Is there a batch send to thousands of recipients?

## Resources

| Resource | Notes |
|---|---|
| Notification | One message to one recipient on one channel, with a status |
| Template | Named content with variables, managed by the caller's team |
| Preference | A user's opt-in and opt-out choices by channel and category |
| Batch | A group of notifications created by one request |

## Endpoints

| Method | Path | Purpose |
|---|---|---|
| POST | `/notifications` | Send one notification |
| GET | `/notifications/{id}` | Read delivery status |
| POST | `/notification_batches` | Send to many recipients |
| GET | `/notification_batches/{id}` | Read batch progress |
| PUT | `/templates/{name}` | Create or replace a template |
| GET | `/users/{id}/preferences` | Read preferences |
| PATCH | `/users/{id}/preferences` | Update preferences |

## One operation in detail

```http
POST /notifications
Authorization: Bearer key_service_orders
Idempotency-Key: e3d1c2b4-7a69-4f58-8c0d-1b2a3c4d5e6f
Content-Type: application/json

{
  "recipient_id": "u_7",
  "channel": "email",
  "category": "transactional",
  "template": "order_shipped",
  "variables": { "order_id": "ord_81", "carrier": "UPS" }
}
```

```http
HTTP/1.1 202 Accepted
Location: /notifications/ntf_3390

{
  "id": "ntf_3390",
  "status": "queued"
}
```

| Failure | Status | Error code |
|---|---|---|
| Unknown template | 400 | `template_not_found` |
| A required template variable is missing | 400 | `invalid_template_variables` |
| Recipient does not exist | 404 | `recipient_not_found` |
| Caller over its send limit | 429 | `rate_limit_exceeded` |

The status moves through `queued`, `sent`, `delivered`, and `failed`. A user who has opted out produces the status `suppressed`. That outcome is not an error, because the request was valid and the system correctly chose not to send.

## The decisions that matter

1. **202 and a status resource.** The email provider may take seconds, or it may reject the address minutes later. Returning 202 with a `Location` header keeps the request fast and gives the caller a place to check. See [long-running operations](../concepts/long-running-operations.md).
2. **Idempotency key.** A retried request must not send a second SMS. The key is required on this endpoint, not optional. See [idempotency](../concepts/idempotency.md).
3. **Templates over free text.** A template name with variables keeps wording under the control of one team, allows translation, and lets the API validate variables at request time with a clear 400.
4. **Preferences enforced by the server.** The caller states a `category`, and the API applies the user's choices. Callers cannot be trusted to check preferences one by one.

## What the interviewer probes

- "How does the caller learn about a bounce?" A [webhook](../concepts/webhooks.md) with the event `notification.failed`, plus the status endpoint.
- "How do you send to 50,000 users?" The batch endpoint accepts a list or a segment identifier, returns 202, and reports counts by status.
- "What stops one service from sending 100 SMS to one user in an hour?" A limit for each recipient and channel, in addition to the limit for each caller.
- "Does `delivered` mean the user read it?" No. It means the provider accepted or delivered it, and the contract should define each status precisely.

## Go deeper

- [Grokking Modern API Design Interview](https://www.designgurus.io/course/grokking-modern-api-design-interview?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-notifications-api) has a notification API capstone that covers webhooks, asynchronous sends, and batch operations.
- Lesson: [Capstone: Design a Live Notification API](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/capstone-design-a-live-notification-api?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-notifications-api), in Grokking Modern API Design Interview
- Lesson: [Real Time Delivery: WebSockets, SSE, and Long Polling](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/real-time-delivery-websockets-sse-and-long-polling?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-notifications-api), in Grokking Modern API Design Interview
- [Grokking Microservices for System Design Interviews](https://www.designgurus.io/course/grokking-microservices-for-system-design-interviews?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-notifications-api) covers the event-driven services behind this contract.
- Return to the [questions index](README.md).
