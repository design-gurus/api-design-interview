# API Design Interview versus System Design Interview

A system design interview asks how a service is built: which servers, databases, and queues it needs and how it scales. An API design interview asks what the service promises to its callers: which resources and operations it exposes and how it behaves when a request fails. The two rounds share vocabulary and grade different work, so an answer prepared for one often fails the other.

## Side by side

| Property | API design interview | System design interview |
|---|---|---|
| The central question | "What does the client see?" | "How does the server do it?" |
| Main artifact | An endpoint table and one fully specified operation | An architecture diagram |
| Point of view | The developer who calls the API | The team that operates the service |
| Starting point | Consumers and their jobs | Functional requirements and scale estimates |
| Numbers that matter | Page sizes, rate limits, timeouts, payload sizes | Requests per second, storage, latency targets |
| Typical deep dive | Idempotency, pagination, versioning, error contract | Sharding, replication, caching, queues |
| Failure discussion | Which status and error code the client receives | How the system stays available |
| A weak answer | 20 endpoints and no request body | Boxes with no data flow |

## Three names for the round

| Name | Where it is commonly reported | Shape |
|---|---|---|
| API design interview | Companies with public developer platforms | A full round of 45 to 60 minutes |
| Product architecture interview | Meta | A full round centered on the API and the data model of a product feature |
| The API step of system design | Most large companies | 5 to 15 minutes inside a system design round |

No company publishes a complete description of its loop, so treat these as commonly reported and confirm with your recruiter.

## How to tell which round you are in

| The interviewer says | You are in |
|---|---|
| "Design the API for a ride-hailing app." | API design |
| "Design a ride-hailing system for 10 million daily users." | System design |
| "What does the client send when it retries?" | API design |
| "How many servers do you need?" | System design |
| "Show me the request and the response." | API design |
| "Where is the bottleneck?" | System design |

When the question is ambiguous, ask: "Should I spend the time on the contract, or on the architecture behind it?"

## The same question in both rounds

Take a URL shortener.

| Topic | API design answer | System design answer |
|---|---|---|
| Creating a link | `POST /links`, the body fields, 409 when an alias is taken | How unique codes are generated across servers |
| Redirect | 301 versus 302 and the effect on click counts | A cache in front of the database for a read-heavy workload |
| Scale | A rate limit for each API key, with 429 and `Retry-After` | Partitioning billions of rows |
| Deletion | 410 Gone, and whether a code can be reused | Removing entries from caches |

## Mistakes when crossing over

- **Drawing servers in an API round.** The interviewer asked for a contract. Say "behind this sits a queue" in one sentence, and return to the request body.
- **Estimating traffic first.** Capacity math takes five minutes that the API round needs for step 4 of the [framework](../framework.md).
- **Naming endpoints only in a system design round.** There, three or four endpoints in two minutes is enough.
- **Skipping failures.** In the API round, the failure table is half of the grade.

## Preparing for both

The rounds reinforce each other. A clear contract makes the architecture easier to explain, and knowledge of the architecture makes the contract realistic. If your loop has both, prepare system design first and add 8 to 10 hours for the API round.

## Go deeper

- [Grokking Modern API Design Interview](https://www.designgurus.io/course/grokking-modern-api-design-interview?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=cheat-sheets-api-design-vs-system-design-interview) prepares the API round, including the product architecture format.
- Lesson: [How API Design Shows Up in Interviews](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/how-api-design-shows-up-in-interviews?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=cheat-sheets-api-design-vs-system-design-interview), in Grokking Modern API Design Interview
- Lesson: [What Interviewers Actually Grade](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/what-interviewers-actually-grade?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=cheat-sheets-api-design-vs-system-design-interview), in Grokking Modern API Design Interview
- [Grokking the System Design Interview](https://www.designgurus.io/course/grokking-the-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=cheat-sheets-api-design-vs-system-design-interview) prepares the architecture round.
- [What is a product architecture interview at Meta?](https://www.designgurus.io/answers/detail/what-is-a-product-architecture-interview-at-meta-facebook?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=cheat-sheets-api-design-vs-system-design-interview)
- Free article: [Types of System Design Interviews: Product, Infrastructure, OOD, and API Design](https://www.designgurus.io/blog/types-of-system-design-interviews?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=cheat-sheets-api-design-vs-system-design-interview), which places the API design round among the other design rounds.
