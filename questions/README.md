# Questions

These eight pages apply the [six-step framework](../framework.md) to the questions asked most often. Each page gives the requirements to clarify, the resources, an endpoint table, one request and response, the decisions that matter, and what the interviewer probes. Each stops at the approach and the trade-offs, so none is a complete solution.

| Question | Difficulty | The decision it turns on |
|---|---|---|
| [Design a URL shortener API](design-a-url-shortener-api.md) | Starter | Custom aliases and redirect status codes |
| [Design a notifications API](design-a-notifications-api.md) | Starter | An asynchronous send with a status |
| [Design a social feed API](design-a-social-feed-api.md) | Medium | Cursor pagination over a changing list |
| [Design a booking API](design-a-booking-api.md) | Medium | Two callers who want one slot |
| [Design a file upload API](design-a-file-upload-api.md) | Medium | Resumable uploads of large files |
| [Design a chat API](design-a-chat-api.md) | Medium | Ordering and delivery over a persistent connection |
| [Design a ride-hailing API](design-a-ride-hailing-api.md) | Hard | A state machine driven by two apps |
| [Design a payments API](design-a-payments-api.md) | Hard | A retried charge that must not charge twice |

## How to practice

1. Set a timer for 45 minutes and answer the question aloud before reading the page.
2. Compare your endpoint table with the one on the page.
3. Check that you specified one operation completely, including its failures.
4. Answer each item under "What the interviewer probes" in two sentences.

More questions without worked pages are in the [question bank](../cheat-sheets/question-bank.md).

## Go deeper

[Grokking Modern API Design Interview](https://www.designgurus.io/course/grokking-modern-api-design-interview?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-readme) works each of these designs in full, with every operation specified, sequence diagrams, and the follow-up questions answered.
