# HTTP Methods: Safe and Idempotent

Each HTTP method carries two promises that clients, caches, and proxies depend on. A safe method does not change server state. An idempotent method has the same effect on server state whether it is sent once or several times. These two properties decide which requests can be cached and which can be retried without risk.

## The table

| Method | Purpose | Safe | Idempotent | Request body | Cacheable |
|---|---|---|---|---|---|
| GET | Read a resource or a collection | Yes | Yes | No | Yes |
| HEAD | Read headers only | Yes | Yes | No | Yes |
| OPTIONS | Ask which methods are allowed | Yes | Yes | No | No |
| PUT | Replace a resource completely, or create it at a known URL | No | Yes | Yes | No |
| DELETE | Remove a resource | No | Yes | Rarely | No |
| POST | Create a resource, or run an action | No | No | Yes | Rarely |
| PATCH | Change part of a resource | No | Not guaranteed | Yes | No |

## Reading the table correctly

- **Idempotent describes server state, not the response.** The first `DELETE /orders/ord_81` returns 204, and the second may return 404. The state is the same after both, so DELETE is idempotent.
- **PUT replaces the whole resource.** A field omitted from a PUT body is removed or reset. Use PATCH to change one field.
- **PATCH depends on the body.** A patch that sets `"status": "paid"` is idempotent. A patch that says "increase quantity by 1" is not. The standard therefore does not guarantee it.
- **POST is neither.** Two identical POST requests create two resources unless the API uses an [idempotency key](../concepts/idempotency.md).
- **Safe methods must stay safe.** A GET that deletes or sends something will be triggered by crawlers, link previews, and browser prefetching.

## Typical success codes

| Operation | Method and path | Success code | Response body |
|---|---|---|---|
| List | `GET /orders` | 200 | A page of orders |
| Read | `GET /orders/{id}` | 200 | The order |
| Create | `POST /orders` | 201, with a `Location` header | The new order |
| Start slow work | `POST /exports` | 202 | A status resource |
| Replace | `PUT /orders/{id}` | 200, or 204 with no body | The order, or nothing |
| Partial update | `PATCH /orders/{id}` | 200 | The updated order |
| Delete | `DELETE /orders/{id}` | 204 | None |
| Action | `POST /orders/{id}/cancel` | 200 | The updated order |

## PUT or POST to create

| Who chooses the identifier | Method | Example |
|---|---|---|
| The server | POST to the collection | `POST /orders` returns `/orders/ord_81` |
| The client | PUT to the final URL | `PUT /templates/order_shipped` |

Creation by PUT is idempotent with no extra mechanism. That makes it a good fit for resources with natural names, such as templates, settings, and a like on a post.

## PUT or PATCH to update

| Property | PUT | PATCH |
|---|---|---|
| Body | The complete resource | Only the changed fields |
| Omitted field | Cleared | Left unchanged |
| Risk | The client overwrites a field it never read | Ambiguity about `null`: clear the field, or ignore it? |
| Idempotent | Yes | Only if the patch sets values |

Most public APIs use PATCH for updates, with the rule that an omitted field is unchanged and an explicit `null` clears it. State this rule when you draw the endpoint table.

## Retry rules that follow

| Method | Automatic retry after a timeout |
|---|---|
| GET, HEAD, OPTIONS, PUT, DELETE | Allowed |
| POST | Only with an idempotency key |
| PATCH | Only with a key, or with an `If-Match` precondition |

## Go deeper

- [Grokking Modern API Design Interview](https://www.designgurus.io/course/grokking-modern-api-design-interview?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=cheat-sheets-http-methods) has lessons on HTTP methods, URL design, and cases where REST does not fit.
- Lesson: [HTTP Methods and Their Semantics](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/http-methods-and-their-semantics?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=cheat-sheets-http-methods), in Grokking Modern API Design Interview
- Next reference: [HTTP status codes](http-status-codes.md).
- Free article: [How to Design a RESTful API: Resources, Methods, and Status Codes](https://www.designgurus.io/blog/what-is-restful-api?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=cheat-sheets-http-methods), which shows the methods applied to a full API.
