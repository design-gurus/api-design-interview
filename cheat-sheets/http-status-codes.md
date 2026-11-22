# HTTP Status Codes for API Design Interviews

A status code is the first thing a client reads, and its first digit tells the client what to do next. About 20 codes cover every API design interview. This page lists them with the rule for each and the pairs that candidates confuse.

## The classes

| Class | Meaning | Client action |
|---|---|---|
| 2xx | The request succeeded | Continue |
| 3xx | The answer is elsewhere, or unchanged | Follow the redirect, or use the cached copy |
| 4xx | The request is wrong | Change the request before sending it again |
| 5xx | The server failed | Retry later, with backoff |

## Success and redirection

| Code | Name | Return it when |
|---|---|---|
| 200 | OK | A read, an update, or an action succeeded and there is a body |
| 201 | Created | A resource was created. Include a `Location` header |
| 202 | Accepted | The work was queued and has not finished |
| 204 | No Content | Success with no body, typically after DELETE |
| 301 | Moved Permanently | The resource has a new permanent URL. Clients cache it |
| 302 | Found | A temporary redirect. Clients ask again next time |
| 304 | Not Modified | The client's cached copy is current, after `If-None-Match` |

## Client errors

| Code | Name | Return it when |
|---|---|---|
| 400 | Bad Request | Malformed syntax, or a missing or invalid field |
| 401 | Unauthorized | Credentials are missing or invalid |
| 403 | Forbidden | The caller is known and is not allowed |
| 404 | Not Found | The resource does not exist, or its existence is private |
| 405 | Method Not Allowed | The path exists and does not support this method |
| 409 | Conflict | The request conflicts with current state: a duplicate, a taken slot, an invalid state transition |
| 410 | Gone | The resource existed and was removed permanently |
| 412 | Precondition Failed | An `If-Match` ETag no longer matches |
| 413 | Content Too Large | The body exceeds the size limit |
| 415 | Unsupported Media Type | The `Content-Type` is not accepted |
| 422 | Unprocessable Content | Correct syntax, and the content breaks a rule |
| 429 | Too Many Requests | The caller exceeded a rate limit. Include `Retry-After` |

## Server errors

| Code | Name | Return it when |
|---|---|---|
| 500 | Internal Server Error | An unexpected failure in the server |
| 502 | Bad Gateway | A gateway received an invalid response from the service behind it |
| 503 | Service Unavailable | Overload or maintenance. Include `Retry-After` |
| 504 | Gateway Timeout | A gateway did not receive a response in time |

## The pairs that cause confusion

| Pair | The difference |
|---|---|
| 401 and 403 | 401 means "who are you?". 403 means "I know who you are, and the answer is no" |
| 400 and 422 | 400 covers any invalid request. 422 is a narrower code for valid syntax with invalid meaning. Many APIs use only 400. Choose one policy |
| 409 and 422 | 409 depends on the current state of the server and could succeed later. 422 would fail regardless of state |
| 409 and 412 | 412 is for a failed `If-Match` or similar header. 409 is for every other state conflict |
| 404 and 410 | 410 says the resource will never return, so clients can stop asking |
| 200 and 204 | 204 has no body at all. Do not return 204 if the client needs the updated resource |
| 201 and 202 | 201 means the resource exists now. 202 means the work has only been accepted |
| 301 and 302 | 301 is cached by browsers, so later visits skip the server |
| 429 and 503 | 429 is about this caller's traffic. 503 is about the server's condition |
| 502 and 504 | 502 is a bad response from the service behind the gateway. 504 is no response |

## Three rules

1. Never return 200 with an error in the body.
2. Return a machine-readable error code with every 4xx and 5xx response. The status code is a class, and the error code is the exact reason. See [error design](../concepts/error-design.md).
3. Tell the client whether to retry: 4xx no, 429 and 503 after `Retry-After`, other 5xx with backoff.

## Go deeper

- [Grokking Modern API Design Interview](https://www.designgurus.io/course/grokking-modern-api-design-interview?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=cheat-sheets-http-status-codes) has a full lesson on status codes and a closing lesson of review cheat sheets.
- Lesson: [Status Codes and Error Design](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/status-codes-and-error-design?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=cheat-sheets-http-status-codes), in Grokking Modern API Design Interview
- Previous reference: [HTTP methods](http-methods.md).
- Free article: [How to Design a RESTful API: Resources, Methods, and Status Codes](https://www.designgurus.io/blog/what-is-restful-api?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=cheat-sheets-http-status-codes), which shows the status codes applied to a full API.
