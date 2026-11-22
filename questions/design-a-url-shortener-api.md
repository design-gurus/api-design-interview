# Design a URL Shortener API

A URL shortener API turns a long URL into a short code and redirects anyone who visits the code. It is the smallest complete question in this round, with two resources and five operations, which makes it the right place to practice the [six-step framework](../framework.md) from start to finish.

## Requirements to clarify

- Can callers choose their own code, called a custom alias?
- Do links expire?
- Does the owner need click counts?
- Does creating the same long URL twice return one link or two?
- Who may create links: anyone, or only authenticated accounts?

## Resources

| Resource | Notes |
|---|---|
| Link | The short code, the destination URL, the owner, an optional expiry time |
| Link statistics | Click counts for a link, read-only |

The short code serves as the identifier of the link. That choice is reasonable, because the code is already unique and already public.

## Endpoints

| Method | Path | Purpose |
|---|---|---|
| POST | `/links` | Create a link |
| GET | `/links/{code}` | Read link details, for the owner |
| PATCH | `/links/{code}` | Change the destination or the expiry |
| DELETE | `/links/{code}` | Delete a link |
| GET | `/links/{code}/stats` | Read click counts |
| GET | `/{code}` | Redirect a visitor to the destination |

The last row has a different consumer. The first five serve a developer with a token, and the redirect serves any browser with no credentials. Naming the two consumers is the answer to step 1.

## One operation in detail

```http
POST /links
Authorization: Bearer tok_abc
Content-Type: application/json

{
  "url": "https://example.com/catalog/shoes?color=blue",
  "alias": "blue-shoes",
  "expires_in_days": 30
}
```

```http
HTTP/1.1 201 Created
Location: /links/blue-shoes

{
  "code": "blue-shoes",
  "short_url": "https://sho.rt/blue-shoes",
  "url": "https://example.com/catalog/shoes?color=blue",
  "expires_in_days": 30
}
```

| Failure | Status | Error code |
|---|---|---|
| `url` missing or not a valid http or https URL | 400 | `invalid_url` |
| Alias has illegal characters or a reserved word such as `links` | 400 | `invalid_alias` |
| Alias already taken | 409 | `alias_unavailable` |
| Destination is on a blocklist | 400 | `url_not_allowed` |
| Too many links created | 429 | `rate_limit_exceeded` |

## The decisions that matter

1. **301 or 302 for the redirect.** A 301 is permanent, so browsers cache it and later visits never reach the server. That lowers load and makes click counts wrong. A 302 is temporary, so every visit reaches the server and is counted. Choose 302 when statistics are a requirement, and 301 when they are not.
2. **Duplicate long URLs.** Returning a new code each time is simpler and lets each owner have separate statistics. Returning the existing code saves storage and leaks the fact that another user shortened the same URL. State the choice.
3. **Expired and deleted links.** A deleted or expired code returns 410 Gone, and an unknown code returns 404. Decide whether a code can ever be reused. Reuse sends old printed links to a new destination, so the safe answer is never.

## What the interviewer probes

- "What stops someone from shortening a link to a harmful site?" A blocklist at creation time, a report endpoint, and the ability to disable a link.
- "How do you retry link creation safely?" With a custom alias, the retry receives a 409 that the client can interpret. Without an alias, send an [idempotency key](../concepts/idempotency.md).
- "Can the destination change after creation?" Yes through PATCH, and that is a second reason to prefer a 302.
- "Why are statistics a separate path?" They are large, slow to compute, and not needed on most reads.

## Go deeper

- [Grokking Modern API Design Interview](https://www.designgurus.io/course/grokking-modern-api-design-interview?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-url-shortener-api) uses a URL shortener as its first complete design.
- Lesson: [Capstone: Design a URL Shortener API](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/capstone-design-a-url-shortener-api?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-url-shortener-api), in Grokking Modern API Design Interview
- Lesson: [Designing a URL Shortening Service like TinyURL](https://www.designgurus.io/course-play/grokking-the-system-design-interview/doc/designing-a-url-shortening-service-like-tinyurl?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-url-shortener-api), in Grokking the System Design Interview
- The matching system design question, with storage and scale, is in the [grokking-system-design](https://github.com/design-gurus/grokking-system-design) repository.
- Related: [HTTP status codes](../cheat-sheets/http-status-codes.md).
- Free article: [How to Design a URL Shortener](https://www.designgurus.io/blog/url-shortening?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-url-shortener-api), the system design behind this API.
