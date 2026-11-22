# The Six-Step Framework for an API Design Interview

A strong answer in this round follows six steps in a fixed order: consumers, resources, operations, one operation in complete detail, the hard parts, and trade-offs. The order starts from the caller and ends with a contract, and the time budget below adds up to 45 minutes.

## The budget

| Step | Minutes | What you produce | What the interviewer learns |
|---|---|---|---|
| 1. Consumers and their jobs | 5 | Who calls the API and what each must finish | Whether you design for a caller or for a database |
| 2. Resources | 5 | Nouns, identifiers, relationships | Whether the model matches the product |
| 3. Operations | 10 | An endpoint table | Whether you can cover the product with a small surface |
| 4. One operation in complete detail | 10 | Request, response, failures, retries | Whether you can write a real contract |
| 5. The hard parts | 10 | Decisions on the two or three risks that matter | Whether you know where APIs break |
| 6. Trade-offs | 5 | Options rejected and their cost | Whether the choices were deliberate |

The budget is a target, and an interviewer may interrupt at any point. Answer the interruption, then return to the unfinished step.

## Step 1: Consumers and their jobs

A consumer is any program that calls the API. Name each one and the job it must complete. A first-party mobile app needs few calls per screen. An internal automation needs safe retries. A public partner needs stable versions, explicit permissions, and rate limits. Each consumer changes the design, which is why this step comes first.

## Step 2: Resources

A resource is a noun the API exposes, such as a payment, a booking, or a message. Write each resource with its identifier and its parent. Stop at four to six resources. See [resource modeling](concepts/resource-modeling.md).

## Step 3: Operations

List the operations as a table of method, path, and purpose. Mark the three or four that carry the product, and say that the others exist without specifying them. Ten well-chosen rows are stronger than thirty.

## Step 4: One operation in complete detail

This is the step that must never be cut. Choose the most important write, and specify all of the following.

- The request: headers, body fields, which fields are required, and the validation rule for each.
- The success response: the status code and the full body.
- The named failures: one stable error code for each way the request can fail.
- The retry behavior: what happens when the client sends the same request twice.

A candidate who lists 20 endpoints and specifies none has shown a table of contents. A candidate who specifies one operation completely has shown the skill the round measures.

## Step 5: The hard parts

Pick the two or three that apply to the question. Do not recite all of them.

| Hard part | When it matters | Page |
|---|---|---|
| Idempotency | Any write that costs money or sends something | [Idempotency](concepts/idempotency.md) |
| Pagination | Any list that can grow past one page | [Pagination](concepts/pagination.md) |
| Concurrency | Two callers can change the same resource | [Caching and conditional requests](concepts/caching-and-conditional-requests.md) |
| Rate limiting | Public or partner callers | [Rate limiting](concepts/rate-limiting.md) |
| Versioning | Callers you cannot upgrade yourself | [Versioning](concepts/versioning.md) |
| Slow work | The operation takes longer than a request should | [Long-running operations](concepts/long-running-operations.md) |

## Step 6: Trade-offs

Close by naming two or three choices, the option rejected in each, and the cost accepted. For example: "I chose cursor pagination. Clients cannot jump to page 40, and in return the list stays correct while new items arrive."

## Compressing to 15 minutes

When API design is a segment inside a system design round, keep the order and shrink the steps.

| Step | Minutes |
|---|---|
| Consumers and resources | 3 |
| Operations table | 4 |
| One operation in detail | 5 |
| One hard part and one trade-off | 3 |

Step 4 keeps the largest share in every version.

## Go deeper

- [Grokking Modern API Design Interview](https://www.designgurus.io/course/grokking-modern-api-design-interview?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=framework) teaches this framework in its first chapter and applies it to a complete design at the end of each chapter.
- Lesson: [A Framework for API Design Answers](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/a-framework-for-api-design-answers?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=framework), in Grokking Modern API Design Interview
- Lesson: [Requirements Gathering for an API](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/requirements-gathering-for-an-api?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=framework), in Grokking Modern API Design Interview
- Lesson: [The 10 Minute API Answer](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/the-10-minute-api-answer?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=framework), in Grokking Modern API Design Interview
- Practice it on [Design a URL shortener API](questions/design-a-url-shortener-api.md), the smallest question in this repository.
- Check your answer against the [common mistakes](cheat-sheets/common-mistakes.md).
- Free article: [The API Design Checklist: 10 Decisions to Make Before You Write Code](https://www.designgurus.io/blog/api-design-checklist?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=framework)
- Free answer: [What are the stages of API design?](https://www.designgurus.io/answers/detail/what-are-the-stages-of-api-design?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=framework)
