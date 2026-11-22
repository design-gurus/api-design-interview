# Common Mistakes in the API Design Interview

Most candidates who fail this round know REST well. They fail because the answer stays at the level of endpoint names and never becomes a contract. The ten mistakes below are ordered by how often they decide the result, and each has a correction that fits in one sentence.

## The ten mistakes

| # | Mistake | Correction |
|---|---|---|
| 1 | Listing many endpoints and specifying none | Specify one important write completely: request, response, failures, retries |
| 2 | Starting from database tables | Start from the consumers and the jobs each must finish |
| 3 | Describing only the successful response | Add a failure table with a status and an error code for each row |
| 4 | Ignoring retries on writes | Add an idempotency key to every POST that costs money or sends something |
| 5 | Returning unbounded lists | Give every list a default page size, a maximum, and a cursor |
| 6 | Using verbs in URLs | Use nouns for resources and HTTP methods for actions |
| 7 | Returning 200 for errors | Use 4xx and 5xx, with a stable error code in the body |
| 8 | Forgetting object-level authorization | State that every request checks ownership of the resource |
| 9 | Making no trade-off explicit | Name the option rejected and the cost accepted |
| 10 | Drawing the architecture | Keep the servers to one sentence and return to the contract |

## The first three in detail

**Mistake 1: endpoints without a contract.** A table of 20 paths takes 10 minutes and proves little, because any candidate can produce it. The round measures whether you can decide field names, required fields, validation rules, and failure behavior. Spend 10 minutes on one operation, as step 4 of the [framework](../framework.md) describes.

**Mistake 2: the database as the API.** An API that mirrors tables forces clients to make several calls for one screen, and it exposes internal structure that can never change afterward. Ask what the mobile app needs to draw its main screen, and design the response for that.

**Mistake 3: success only.** Interviewers commonly ask "what if this fails?" within the first 15 minutes. A prepared failure table with four or five named rows answers the question before it is asked.

## Smaller errors that add up

| Error | Why it matters |
|---|---|
| Money as a floating-point number | Rounding errors. Use integers in minor units with a currency code |
| Timestamps with no time zone | Clients interpret them differently. Use RFC 3339 with an offset |
| Sequential integer identifiers in public URLs | They reveal volume and invite guessing |
| A boolean where a status is needed | `is_paid` cannot express `refunded`. Use an enum |
| Inconsistent naming | `user_id` in one response and `userId` in another signals carelessness |
| Secrets in query strings | URLs are stored in logs |
| No `request_id` in errors | Support cannot trace a failed call |
| Page size with no maximum | One client can request a million rows |

## Communication mistakes

- **Not asking who the callers are.** A public partner API and an internal API have different answers for versioning, authentication, and limits.
- **Reciting every hard part.** Choose the two or three that the question makes important. A payments API needs idempotency, and a feed needs pagination.
- **Defending a choice as the only option.** Say what the alternative is and when it would be better.
- **Running out of time before step 4.** If 20 minutes have passed and no request body is on the board, move to it at once.

## A five-item check before you finish

1. Is there one operation with a complete request and response?
2. Is there a failure table?
3. Is every write safe to retry?
4. Does every list have a limit and a cursor?
5. Did you state two trade-offs?

## Go deeper

- [Grokking Modern API Design Interview](https://www.designgurus.io/course/grokking-modern-api-design-interview?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=cheat-sheets-common-mistakes) includes a critique exercise on a flawed API and a lesson on the warning signs interviewers record.
- Lesson: [Interview Question: Critique This API](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/interview-question-critique-this-api?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=cheat-sheets-common-mistakes), in Grokking Modern API Design Interview
- Lesson: [Warning Signs and Decision Cheat Sheets](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/red-flags-and-decision-cheat-sheets?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=cheat-sheets-common-mistakes), in Grokking Modern API Design Interview
- Practice against these mistakes with [Design a booking API](../questions/design-a-booking-api.md).
- Return to the [cheat sheets index](README.md).
- Free article: [API Design Best Practices: 10 Rules for Clean, Scalable APIs](https://www.designgurus.io/blog/10-best-api-design-practices?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=cheat-sheets-common-mistakes), the practices that prevent most of these mistakes.
