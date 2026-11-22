# Rate Limiting in the API Contract

Rate limiting caps how many requests a caller may make in a period. In a system design round the question is how to build the limiter. In an API design round the question is how the limit appears to the client: which status code, which headers, and what the client should do next.

## The response when a caller is over the limit

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 30
Content-Type: application/json

{
  "error": {
    "code": "rate_limit_exceeded",
    "message": "Limit of 100 requests per minute exceeded. Retry after 30 seconds."
  }
}
```

The status is 429 Too Many Requests. The `Retry-After` header gives the number of seconds to wait, or an HTTP date. A 429 without `Retry-After` forces every client to guess, and clients that guess tend to retry at once.

## Headers on every response

Clients should see their remaining budget before they reach the limit.

| Header | Meaning |
|---|---|
| `RateLimit-Limit` | Requests allowed in the current window |
| `RateLimit-Remaining` | Requests left in the current window |
| `RateLimit-Reset` | Seconds until the window resets |

Many APIs use the older `X-RateLimit-` prefix for the same three values. Either naming is acceptable. The point is that the budget is visible.

## What to limit by

| Key | Use |
|---|---|
| API key or client identifier | The default for authenticated callers |
| User | When one client application serves many users |
| IP address | Only for unauthenticated endpoints, such as login |
| Endpoint | Expensive operations get a lower limit than cheap reads |
| Tenant | A cap for a whole organization, above its per-user limits |

State at least two levels. For example: 100 requests per minute for each API key, and 10 per minute on `POST /exports`, because one export costs far more than one read.

## Algorithms in one table

| Algorithm | Behavior the client sees |
|---|---|
| Fixed window | Simple counters. A client can send double the limit across a window boundary |
| Sliding window | Smooth enforcement with no boundary burst |
| Token bucket | Allows short bursts up to the bucket size, then a steady rate |
| Leaky bucket | Forces a constant output rate with no bursts |

A token bucket is the common choice for public APIs, because real clients send traffic in bursts.

## What the client should do

Document the expected client behavior as part of the contract.

1. On 429, wait for the `Retry-After` value.
2. On repeated 429 or 503 responses, use exponential backoff: wait 1 second, then 2, then 4, up to a cap.
3. Add jitter, which is a small random delay. Without it, 1,000 clients that were limited together all retry in the same second.
4. Send an [idempotency key](idempotency.md) on writes, so that a retry is safe.

## Limits beyond request counts

| Limit | Example |
|---|---|
| Concurrency | At most 5 exports running at once for each account |
| Quota | 50,000 requests each month on the free plan, answered with 429 or 403 and a distinct error code |
| Cost-based | Each request consumes points in proportion to its work, which suits GraphQL and AI model APIs |
| Payload size | 413 Content Too Large for a body over the stated maximum |

## What the interviewer probes

- "Does a rejected request count against the limit?" State a choice. Counting it discourages abuse.
- "How does a large customer get a higher limit?" Limits are a property of the plan, stored per client and not written into code.
- "429 or 503?" Use 429 when this caller sent too much, and 503 when the server is overloaded for everyone.

## Go deeper

- [Grokking Modern API Design Interview](https://www.designgurus.io/course/grokking-modern-api-design-interview?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-rate-limiting) covers rate limiting for classic APIs and for compute-heavy AI APIs.
- Lesson: [Rate Limiting in the Contract](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/rate-limiting-in-the-contract?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-rate-limiting), in Grokking Modern API Design Interview
- Lesson: [Rate Limiting Expensive Compute](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/rate-limiting-expensive-compute?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-rate-limiting), in Grokking Modern API Design Interview
- Lesson: [Token Bucket vs Leaky Bucket](https://www.designgurus.io/course-play/grokking-the-system-design-interview/doc/token-bucket-vs-leaky-bucket?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-rate-limiting), in Grokking the System Design Interview
- [Grokking the System Design Interview](https://www.designgurus.io/course/grokking-the-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-rate-limiting) covers how to build a distributed rate limiter.
- Next concept: [webhooks](webhooks.md).
- Free article: [How to Design a Rate Limiter: Algorithms, Architecture, and Trade-offs](https://www.designgurus.io/blog/grokking-rate-limiters?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-rate-limiting), the server side of the limits in the contract.
- Free answer: [What is token bucket vs leaky bucket?](https://www.designgurus.io/answers/detail/what-is-token-bucket-vs-leaky-bucket?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-rate-limiting)
