# Idempotency and Idempotency Keys

An operation is idempotent when performing it twice leaves the server in the same state as performing it once. An idempotency key is a unique value the client attaches to a write, so that the server can recognize a retry and return the first result without repeating the work. It is the standard answer to the question "what happens if the client sends the payment twice?"

## Why retries happen

A client sends `POST /payments` and the connection drops before the response arrives. The client cannot know whether the server processed the request. Without protection it has two bad options: retry and risk a second charge, or stop and risk no charge. An idempotency key removes the risk from the retry.

## Which methods need a key

| Method | Idempotent by definition | Needs a key |
|---|---|---|
| GET, HEAD | Yes | No |
| PUT | Yes | No |
| DELETE | Yes | No |
| POST | No | Yes, for any write that must not repeat |
| PATCH | Not guaranteed | Yes, when the patch is relative, such as "add 1" |

See [HTTP methods](../cheat-sheets/http-methods.md) for the full table.

## The request

```http
POST /payments
Idempotency-Key: 7f9c2ba4-e88f-41d1-9c1a-1f0c3a5d2b6e
Content-Type: application/json

{ "amount": 4500, "currency": "usd", "source": "card_19" }
```

The client generates the key, normally a random UUID (universally unique identifier), once for each logical operation. Every retry of that operation sends the same key.

## Server behavior

| Situation | Response |
|---|---|
| Key not seen before | Process the request, store the key with the response, return the response |
| Same key, same body, first request finished | Return the stored response, including the original status code |
| Same key, first request still running | 409 Conflict, so the client waits and retries |
| Same key, different body | 400 Bad Request with an error code such as `idempotency_key_reused` |
| Key older than the retention period | Treated as new |

Three details complete the answer.

1. **Scope.** The key is unique for each API client, not across all clients. Store it as the pair of client identifier and key.
2. **Atomicity.** The server must record the key and perform the write in one transaction, or two parallel retries can both pass the check. A unique index on the key column is the simplest guard.
3. **Retention.** Keys are kept for a stated period, commonly 24 hours. The period must be longer than the longest client retry window.

Some APIs answer a reused key with a different body using 409 or 422. The exact code matters less than choosing one and documenting it.

## What to store

Store the key, a hash of the request body, the response status, and the response body. The hash is what makes the "different body" check possible. Failed requests need a decision too. A validation failure can be stored and replayed. A server error should usually not be stored, so that the retry can succeed.

## Natural idempotency

A key is not the only tool. `PUT /users/u_7/settings` with a full body is idempotent with no key at all. A client-chosen identifier, as in `PUT /orders/ord_81`, makes creation idempotent as well. Mentioning this shows that the key is a deliberate choice and not a habit.

## What the interviewer probes

- "What if the server crashes after charging the card and before storing the key?" Explain the single transaction, or the lookup against the payment provider on retry.
- "Does the key guarantee exactly-once processing?" No. It gives at-least-once delivery from the client and deduplication at the server, which together produce one effect.

## Go deeper

- [Grokking Modern API Design Interview](https://www.designgurus.io/course/grokking-modern-api-design-interview?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-idempotency) has a full lesson on idempotency keys and a payment API capstone that depends on them.
- Lesson: [Idempotency Keys](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/idempotency-keys?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-idempotency), in Grokking Modern API Design Interview
- Apply it in [Design a payments API](../questions/design-a-payments-api.md).
- Next concept: [versioning](versioning.md).
- Free article: [Grokking Idempotency in System Design](https://www.designgurus.io/blog/grokking-idempotency?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-idempotency), the same idea on the server side of the contract.
