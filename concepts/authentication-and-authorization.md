# Authentication and Authorization

Authentication answers "who is calling?" and authorization answers "is this caller allowed to do this?". An API design answer needs one sentence on the first and a specific rule for the second. Most real API security failures are authorization failures, which is why interviewers ask more about that half.

## Authentication options

| Mechanism | How it works | Fits |
|---|---|---|
| API key | A long secret string sent in a header | Server-to-server calls from one known partner |
| OAuth 2.0 access token | A short-lived token issued by an authorization server after the user consents | Third-party apps acting for a user |
| JWT (JSON Web Token) | A signed token that carries claims, such as the user identifier and an expiry time | Any case where services must verify a token without a database lookup |
| Session cookie | A server-side session referenced by a cookie | First-party web apps |
| Mutual TLS | Both sides present certificates | Service-to-service calls inside a company |

OAuth 2.0 is a framework for delegated access: a user lets an application call an API for them without sharing a password. A JWT is a token format. The two are often used together, since an OAuth access token is frequently a JWT.

Send credentials in the `Authorization` header, as in `Authorization: Bearer <token>`. Never put a secret in a URL, because URLs are written to logs and browser history.

## Tokens and their lifetimes

| Token | Typical lifetime | Reason |
|---|---|---|
| Access token | Minutes to one hour | A stolen token stops working soon |
| Refresh token | Days to months | Lets the client get a new access token without the user |
| API key | Until rotated | Simple, so it needs rotation and a way to revoke |

A signed JWT cannot be revoked before it expires unless the server keeps a list of revoked tokens. That is the cost of avoiding a database lookup, and it is the reason access tokens are short-lived.

## Authorization

| Level | Question | Example |
|---|---|---|
| Scope | May this token use this part of the API? | `orders:read` allows `GET /orders` and nothing else |
| Role | May this kind of user perform this action? | Only an admin may refund |
| Object | May this user act on this specific resource? | User 7 may read order 81 only if user 7 owns it |

The object-level check is the one candidates omit. A token for user 7 that can read `/orders/ord_82`, which belongs to user 9, is the most common serious API flaw. It is known as broken object-level authorization. State the rule in the design: "Every read and write checks that the resource belongs to the caller's account."

## 401 versus 403

- **401 Unauthorized:** the request has no valid credentials. The response includes a `WWW-Authenticate` header.
- **403 Forbidden:** the credentials are valid, and the caller is not allowed to perform the action.
- **404 Not Found:** an acceptable replacement for 403 when the existence of the resource must stay private.

## Multiple tenants

A tenant is one customer organization in a shared system. Derive the tenant from the token, never from a request parameter. A request body that says `"account_id": "acct_9"` must not let a caller from another account act on account 9.

## What the interviewer probes

- "How does a partner rotate an API key with no downtime?" Allow two active keys for each client, so the new one can be deployed before the old one is revoked.
- "Where do you check permissions, at the gateway or in the service?" Scopes at the gateway, and object ownership in the service that owns the data.
- "How do webhooks authenticate?" With a signature. See [webhooks](webhooks.md).

## Go deeper

- [Grokking Modern API Design Interview](https://www.designgurus.io/course/grokking-modern-api-design-interview?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-authentication-and-authorization) has full lessons on authentication, authorization, and APIs with many tenants.
- Lesson: [Authentication and Authorization for APIs](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/authentication-and-authorization-for-apis?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-authentication-and-authorization), in Grokking Modern API Design Interview
- Lesson: [Designing for Many Tenants](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/designing-for-many-tenants?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-authentication-and-authorization), in Grokking Modern API Design Interview
- Next concept: [rate limiting](rate-limiting.md).
- Free answer: [What is OAuth 2.0 and how is it used for secure API authentication?](https://www.designgurus.io/answers/detail/what-is-oauth-20-and-how-is-it-used-for-secure-api-authentication-in-system-design?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-authentication-and-authorization)
- Free answer: [How to understand OAuth and authentication for interviews](https://www.designgurus.io/answers/detail/how-to-understand-oauth-and-authentication-for-interviews?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-authentication-and-authorization)
