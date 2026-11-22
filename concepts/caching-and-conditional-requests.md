# Caching and Conditional Requests

HTTP caching lets a client or an intermediary reuse a response without asking the server again. A conditional request asks the server to act only if a resource has, or has not, changed. One mechanism, the ETag, serves both purposes: it saves bandwidth on reads and prevents lost updates on writes.

## Cache-Control

The `Cache-Control` response header states who may store a response and for how long.

| Directive | Meaning |
|---|---|
| `max-age=60` | The response is fresh for 60 seconds |
| `private` | Only the user's own client may store it, never a shared cache |
| `public` | Shared caches, such as a content delivery network, may store it |
| `no-cache` | A cache may store it, and must revalidate with the server before each use |
| `no-store` | Nothing may store it. Use this for sensitive data |

`no-cache` does not mean "do not cache". That meaning belongs to `no-store`. Interviewers ask this question often.

## ETag and If-None-Match

An ETag (entity tag) is an opaque string that identifies one version of a resource, usually a hash of the content or a version number.

```http
GET /products/p_12

HTTP/1.1 200 OK
ETag: "v7"
Cache-Control: private, max-age=0, must-revalidate
```

The client stores the body and the ETag. On the next read it sends the tag back.

```http
GET /products/p_12
If-None-Match: "v7"

HTTP/1.1 304 Not Modified
```

A 304 response has no body. The client reuses its stored copy, and the server has saved the bandwidth and often the work of building the response.

## If-Match and lost updates

A lost update happens when two clients read the same resource, both edit it, and the second write silently overwrites the first. `If-Match` prevents it. This technique is called optimistic concurrency control, because it assumes conflicts are rare and checks only at write time.

| Step | Client A | Client B |
|---|---|---|
| 1 | `GET` returns ETag `"v7"` | `GET` returns ETag `"v7"` |
| 2 | `PUT` with `If-Match: "v7"` returns 200, new ETag `"v8"` | |
| 3 | | `PUT` with `If-Match: "v7"` returns 412 Precondition Failed |
| 4 | | Reads `"v8"`, merges, and writes again |

Two more status codes belong here. An API can require the header on every update and answer a request without it with 428 Precondition Required. The 412 code means the condition was checked and failed.

## Summary of the conditional headers

| Header | Sent with | Server action when the condition fails |
|---|---|---|
| `If-None-Match` | GET | Returns 304 when the tag still matches |
| `If-Match` | PUT, PATCH, DELETE | Returns 412 when the tag no longer matches |
| `If-Modified-Since` | GET | Returns 304. It uses a timestamp with one-second precision, so ETags are preferred |

## What to cache in an API

| Response | Policy |
|---|---|
| Public catalog data | `public, max-age=300` |
| A user's own data | `private`, with an ETag for revalidation |
| Lists that change constantly | Short `max-age`, or none |
| Responses to POST | Not cached |
| Tokens and payment details | `no-store` |

Add `Vary: Authorization` or mark the response `private` whenever the body depends on who is asking. A shared cache that serves one user's response to another user is a data leak.

## What the interviewer probes

- "Two admins edit the same product. What happens?" The `If-Match` flow above, ending in 412.
- "Why not a `version` field in the body?" It works. The header keeps the precondition out of the resource and follows the HTTP standard.
- "How do you invalidate a cached response?" Short lifetimes with revalidation, or a new URL for each version of static content.

## Go deeper

- [Grokking Modern API Design Interview](https://www.designgurus.io/course/grokking-modern-api-design-interview?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-caching-and-conditional-requests) has full lessons on caching, concurrency control, and read-your-writes consistency.
- Lesson: [Caching in the Contract](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/caching-in-the-contract?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-caching-and-conditional-requests), in Grokking Modern API Design Interview
- Lesson: [Concurrency and Conditional Requests](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/concurrency-and-conditional-requests?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-caching-and-conditional-requests), in Grokking Modern API Design Interview
- Return to the [concepts index](README.md), or practice with [Design a booking API](../questions/design-a-booking-api.md).
