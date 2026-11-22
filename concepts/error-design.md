# Error Design

Error design is the part of the contract that describes failure. A good design has one error shape for the whole API, a stable machine-readable code for every failure, and an HTTP status code that tells the client whether a retry can help. Interviewers ask about it because candidates usually specify only the successful response.

## One shape for every error

```json
{
  "error": {
    "code": "insufficient_funds",
    "message": "The card has insufficient funds for this payment.",
    "param": "source",
    "request_id": "req_8c41"
  }
}
```

| Field | Audience | Rule |
|---|---|---|
| `code` | Client code | A stable string. Clients branch on it, so it never changes |
| `message` | The developer | Human-readable. It may be reworded at any time |
| `param` | Client code | The request field at fault, when one exists |
| `request_id` | Support | Lets a support engineer find the request in the logs |

Clients must branch on `code` and never on `message`. Saying this sentence protects the team's freedom to improve the wording later. A public standard for this shape exists as well: RFC 9457, "Problem Details for HTTP APIs", with the media type `application/problem+json`.

## Choosing the status code

The first digit carries the most important fact: 4xx means the client must change the request, and 5xx means the server failed.

| Failure | Status | Retry helps? |
|---|---|---|
| Malformed JSON, missing or invalid field | 400 | No |
| No credentials, or invalid credentials | 401 | No, until the client authenticates |
| Valid credentials, not allowed | 403 | No |
| Resource does not exist | 404 | No |
| Conflict with current state, such as a duplicate or a taken slot | 409 | Only after the client reads the new state |
| `If-Match` precondition failed | 412 | After fetching the latest version |
| Well-formed request that breaks a business rule | 422 or 400 | No |
| Too many requests | 429 | Yes, after `Retry-After` |
| Unexpected server failure | 500 | Yes, with backoff |
| Dependency down or server overloaded | 503 | Yes, after `Retry-After` |

The full list is in [HTTP status codes](../cheat-sheets/http-status-codes.md).

## 400, 409, and 422

These three cause the most confusion.

- **400** means the request itself is wrong, whatever the state of the server.
- **409** means the request is valid, and it conflicts with the current state of the resource. The same request could succeed at another time.
- **422** means the syntax is correct and the content cannot be processed, for example an end date before a start date.

Some APIs use 422 for semantic validation. Others return 400 for every invalid input, so that clients handle one code. Both are defensible. Choose one, state it, and keep it across the whole API.

## Rules that hold everywhere

1. Never return 200 with an error in the body. Caches, monitors, and client libraries all read the status code.
2. Return every validation failure in one response, as a list, so the client can fix all fields at once.
3. Do not leak internals. A stack trace or a database message in a 500 response is a security problem.
4. Use 404 in place of 403 when the existence of the resource is itself private.
5. Document which errors are retryable. A boolean `retryable` field is a reasonable addition.

## What the interviewer probes

- "The payment provider times out. What does your API return?" A 503 or 504 with a retryable code, and the [idempotency key](idempotency.md) makes the retry safe.
- "How does a client handle an error code it has never seen?" It falls back to the status code class.

## Go deeper

- [Grokking Modern API Design Interview](https://www.designgurus.io/course/grokking-modern-api-design-interview?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-error-design) covers status codes, error contracts, and reliability in full lessons.
- Lesson: [Status Codes and Error Design](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/status-codes-and-error-design?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-error-design), in Grokking Modern API Design Interview
- Lesson: [The Reliability Contract](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/the-reliability-contract?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-error-design), in Grokking Modern API Design Interview
- Next concept: [authentication and authorization](authentication-and-authorization.md).
