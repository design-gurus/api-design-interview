# API Design Interview

> The free, open companion to **[Grokking Modern API Design Interview](https://www.designgurus.io/course/grokking-modern-api-design-interview?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=readme)** by DesignGurus.io, created by Arslan Ahmad.

[![GitHub stars](https://img.shields.io/github/stars/design-gurus/api-design-interview?style=social)](https://github.com/design-gurus/api-design-interview/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/design-gurus/api-design-interview)](https://github.com/design-gurus/api-design-interview/commits/main)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

An API design interview asks a candidate to design the contract between a service and its callers: the resources, the operations, the request and response shapes, and the behavior when something fails. It is a different round from system design. A system design round grades how data moves between servers, while an API design round grades what a client developer sees and depends on.

Most public material on API design is a style guide written for teams that already have an API. This repository is written for the interview. It gives a method for a 45-minute round, the concepts interviewers probe, and eight questions worked to the level of approach and trade-offs.

## Start here

| Your situation | Read this first |
|---|---|
| The interview is this week | [The six-step framework](framework.md), then [common mistakes](cheat-sheets/common-mistakes.md) |
| You have never had this round | [API design versus system design](cheat-sheets/api-design-vs-system-design-interview.md) |
| You know REST but stall on retries and failures | [Idempotency](concepts/idempotency.md) and [error design](concepts/error-design.md) |
| You want practice questions | [Design a payments API](questions/design-a-payments-api.md), then the [question bank](cheat-sheets/question-bank.md) |
| You need a quick reference | [HTTP methods](cheat-sheets/http-methods.md) and [HTTP status codes](cheat-sheets/http-status-codes.md) |

## The framework at a glance

The method has six steps and a time budget that adds up to 45 minutes. The full explanation is in [framework.md](framework.md).

| Step | Minutes | What you produce |
|---|---|---|
| 1. Consumers and their jobs | 5 | A list of who calls the API and what each caller must finish |
| 2. Resources | 5 | The nouns, their identifiers, and how they relate |
| 3. Operations | 10 | An endpoint table: method, path, purpose |
| 4. One operation in complete detail | 10 | Request, response, named failures, and retry behavior |
| 5. The hard parts | 10 | Idempotency, pagination, concurrency, limits, and versioning as they apply |
| 6. Trade-offs | 5 | The options you rejected and what each choice costs |

## Concepts

| Page | What it answers |
|---|---|
| [Resource modeling](concepts/resource-modeling.md) | How to turn a product feature into resources, identifiers, and URLs |
| [REST versus gRPC versus GraphQL](concepts/rest-vs-grpc-vs-graphql.md) | Which style fits which caller, and how to defend the choice |
| [Pagination](concepts/pagination.md) | Offset versus cursor, and why large lists need a cursor |
| [Idempotency](concepts/idempotency.md) | How an idempotency key makes a retried write safe |
| [Versioning](concepts/versioning.md) | Which changes break clients and how to ship them |
| [Error design](concepts/error-design.md) | One error shape, stable codes, and the right status |
| [Authentication and authorization](concepts/authentication-and-authorization.md) | API keys, OAuth 2.0 tokens, scopes, and object-level checks |
| [Rate limiting](concepts/rate-limiting.md) | Limits as part of the contract: 429, Retry-After, and quota headers |
| [Webhooks](concepts/webhooks.md) | Server-to-client events with signatures, retries, and deduplication |
| [Long-running operations](concepts/long-running-operations.md) | 202 Accepted, a status resource, and polling |
| [Caching and conditional requests](concepts/caching-and-conditional-requests.md) | ETag, If-None-Match, and If-Match |

## Questions

Each page stops at the approach and the trade-offs. None is a complete solution.

| Question | The decision it turns on |
|---|---|
| [Design a payments API](questions/design-a-payments-api.md) | A retried charge must never charge twice |
| [Design a URL shortener API](questions/design-a-url-shortener-api.md) | Custom aliases, redirects, and what a duplicate request means |
| [Design a chat API](questions/design-a-chat-api.md) | Ordering, delivery over a persistent connection, and message history |
| [Design a file upload API](questions/design-a-file-upload-api.md) | Large files that must resume after a network failure |
| [Design a ride-hailing API](questions/design-a-ride-hailing-api.md) | A resource whose state changes on its own |
| [Design a social feed API](questions/design-a-social-feed-api.md) | A list that changes while the client scrolls |
| [Design a booking API](questions/design-a-booking-api.md) | Two callers who want the same slot |
| [Design a notifications API](questions/design-a-notifications-api.md) | An asynchronous send with a status the caller can check |

## Cheat sheets

| Page | Use it for |
|---|---|
| [HTTP methods](cheat-sheets/http-methods.md) | Which methods are safe and which are idempotent |
| [HTTP status codes](cheat-sheets/http-status-codes.md) | The codes that matter and when to return each |
| [API design versus system design interview](cheat-sheets/api-design-vs-system-design-interview.md) | What each round grades |
| [Question bank](cheat-sheets/question-bank.md) | 40 questions grouped by topic |
| [Common mistakes](cheat-sheets/common-mistakes.md) | Ten errors that cost candidates the round |

## FAQ

### What is an API design interview?

It is a round of 45 to 60 minutes in which the candidate designs the interface of a service. The output is a set of resources, an endpoint table, and at least one operation specified in full. Some companies run it as a separate round, and others spend 10 to 15 minutes on it inside a system design round.

### What questions are asked in an API design interview?

Most questions name a familiar product: a payments API, a chat API, a booking API, or a file upload API. Follow-up questions then move to retries, pagination, versioning, and failure responses. The [question bank](cheat-sheets/question-bank.md) lists 40 of both kinds.

### How is it different from a system design interview?

A system design answer is a diagram of servers, queues, and databases. An API design answer is a contract that a client developer could code against. The [comparison page](cheat-sheets/api-design-vs-system-design-interview.md) sets the two rounds side by side.

### Should I use REST, gRPC, or GraphQL in the interview?

REST over HTTP is the safe default for a public API, because every interviewer can read it. Choose gRPC or GraphQL only when the question gives a reason, and state that reason. See [REST versus gRPC versus GraphQL](concepts/rest-vs-grpc-vs-graphql.md).

### What is an idempotency key?

It is a unique value that the client sends with a write request. The server stores it with the result, so a retry of the same request returns the first result and does not repeat the work. The [idempotency page](concepts/idempotency.md) gives the full behavior.

### What is a product architecture interview?

It is the name Meta commonly uses for a design round centered on the API and the data model of a product feature. Design Gurus explains it in [What is a product architecture interview at Meta?](https://www.designgurus.io/answers/detail/what-is-a-product-architecture-interview-at-meta-facebook?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=readme)

## Course lessons to start with

- [A Framework for API Design Answers](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/a-framework-for-api-design-answers?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=readme): the order of steps for a complete answer, in Grokking Modern API Design Interview
- [What Interviewers Actually Grade](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/what-interviewers-actually-grade?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=readme): the criteria behind the score for this round, in Grokking Modern API Design Interview
- [Resources, Not Actions](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/resources-not-actions?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=readme): how to model a feature as nouns before choosing endpoints, in Grokking Modern API Design Interview
- [Status Codes and Error Design](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/status-codes-and-error-design?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=readme): which code to return and what an error body should contain, in Grokking Modern API Design Interview
- [Pagination from the Consumer's View](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/pagination-from-the-consumers-view?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=readme): cursor and offset pagination as the client experiences them, in Grokking Modern API Design Interview
- [Idempotency Keys](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/idempotency-keys?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=readme): how to make a retried write safe, in Grokking Modern API Design Interview
- [Versioning and Backward Compatibility](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/versioning-and-backward-compatibility?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=readme): how to change an API without breaking its clients, in Grokking Modern API Design Interview
- [REST vs gRPC vs GraphQL](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/rest-vs-grpc-vs-graphql?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=readme): how to choose a style and state its costs, in Grokking Modern API Design Interview
- [Capstone: Design a Payment API](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/capstone-design-a-payment-api?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=readme): a complete worked design with states and failures, in Grokking Modern API Design Interview
- [Designing an API Rate Limiter](https://www.designgurus.io/course-play/grokking-the-system-design-interview/doc/designing-an-api-rate-limiter?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=readme): the system behind the limits an API contract states, in Grokking the System Design Interview

- Free article: [API Design Interview Questions: 10 Worked Answers and a Method](https://www.designgurus.io/blog/api-design-interview-questions?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=readme): practice questions with full answers.
- Free article: [The API Design Checklist: 10 Decisions to Make Before You Write Code](https://www.designgurus.io/blog/api-design-checklist?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=readme): a review list for any design.
- Free article: [API Design Best Practices: 10 Rules for Clean, Scalable APIs](https://www.designgurus.io/blog/10-best-api-design-practices?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=readme): the rules behind a clear contract.
- Free article: [How to Design a RESTful API: Resources, Methods, and Status Codes](https://www.designgurus.io/blog/what-is-restful-api?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=readme): the REST basics in one place.
- Free article: [REST vs GraphQL vs gRPC](https://www.designgurus.io/blog/rest-graphql-grpc-system-design?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=readme): differences, performance, and when to use each.
- Free article: [Grokking Idempotency in System Design](https://www.designgurus.io/blog/grokking-idempotency?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=readme): how safe retries work.
- Free article: [Grokking Webhooks](https://www.designgurus.io/blog/grokking-webhooks?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=readme): how a service pushes events to its clients.
- Free answer: [Stripe API Design Interview: What to Expect and How to Prepare](https://www.designgurus.io/answers/detail/stripe-api-design-interview-expectations?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=readme): one company's version of this round.

## Go deeper

This repository is an index and a set of short references. The full course teaches each topic with diagrams, complete worked designs, and chapter assessments.

- [Grokking Modern API Design Interview](https://www.designgurus.io/course/grokking-modern-api-design-interview?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=readme): the complete course for this round, including APIs for AI products.
- [Grokking the System Design Interview](https://www.designgurus.io/course/grokking-the-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=readme): for the round that usually sits next to this one.
- [Grokking Microservices for System Design Interviews](https://www.designgurus.io/course/grokking-microservices-for-system-design-interviews?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=readme): for APIs between services.

Related free repositories: [grokking-system-design](https://github.com/design-gurus/grokking-system-design), [microservices-interview-questions](https://github.com/design-gurus/microservices-interview-questions), and [frontend-system-design-interview](https://github.com/design-gurus/frontend-system-design-interview).

For the system design round, see [Grokking System Design](https://github.com/design-gurus/grokking-system-design), the free companion guide with 30 patterns, 59 question walkthroughs, and 35 cheat sheets.

## More free guides

Every guide below is free, follows the same short-page format, and comes from DesignGurus.io.

- **Core guides:** [Grokking System Design](https://github.com/design-gurus/grokking-system-design), [Grokking Coding Interview](https://github.com/design-gurus/grokking-coding-interview), [Grokking AI System Design](https://github.com/design-gurus/grokking-ai-system-design), [Design Patterns](https://github.com/design-gurus/design-patterns), [Best System Design Resources](https://github.com/design-gurus/best-system-design-resources), [Best System Design Courses](https://github.com/design-gurus/best-system-design-courses)
- **By interview round:** [System Design Numbers](https://github.com/design-gurus/system-design-numbers), [Frontend System Design Interview](https://github.com/design-gurus/frontend-system-design-interview), [Mobile System Design Interview](https://github.com/design-gurus/mobile-system-design-interview), [Microservices Interview Questions](https://github.com/design-gurus/microservices-interview-questions), [Concurrency Interview](https://github.com/design-gurus/concurrency-interview)
- **By role:** [DevOps and SRE Interview](https://github.com/design-gurus/devops-sre-interview), [Data Engineering Interview](https://github.com/design-gurus/data-engineering-interview), [Forward Deployed Engineer Interview](https://github.com/design-gurus/forward-deployed-engineer-interview), [Forward Deployed Engineer Roadmap](https://github.com/design-gurus/forward-deployed-engineer-roadmap), [Solutions Architect Interview](https://github.com/design-gurus/solutions-architect-interview)
- **Seniority and behavioral:** [Staff Engineer Interview](https://github.com/design-gurus/staff-engineer-interview), [Engineering Manager Interview](https://github.com/design-gurus/engineering-manager-interview), [Amazon Leadership Principles](https://github.com/design-gurus/amazon-leadership-principles), [Software Engineer Levels](https://github.com/design-gurus/software-engineer-levels)
- **By company:** [Google Interview Guide](https://github.com/design-gurus/google-interview-guide), [Meta Interview Guide](https://github.com/design-gurus/meta-interview-guide), [Amazon Interview Guide](https://github.com/design-gurus/amazon-interview-guide), [Microsoft Interview Guide](https://github.com/design-gurus/microsoft-interview-guide), [Apple Interview Guide](https://github.com/design-gurus/apple-interview-guide), [Netflix Interview Guide](https://github.com/design-gurus/netflix-interview-guide), [OpenAI Interview Guide](https://github.com/design-gurus/openai-interview-guide), [Anthropic Interview Guide](https://github.com/design-gurus/anthropic-interview-guide)

## Contributing

Corrections and new questions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## License

The content is licensed under [CC BY 4.0](LICENSE). [NOTICE.md](NOTICE.md) explains what the license covers and how to attribute.
