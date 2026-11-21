# Concepts

These eleven pages cover the topics an interviewer probes after the endpoint table is on the board. Each page gives the decision, the options, and the sentence to say. Read them in order the first time, because later pages use terms defined in earlier ones.

| Page | The decision |
|---|---|
| [Resource modeling](resource-modeling.md) | Which nouns the API exposes and how URLs name them |
| [REST versus gRPC versus GraphQL](rest-vs-grpc-vs-graphql.md) | Which API style fits the callers |
| [Pagination](pagination.md) | Offset or cursor |
| [Idempotency](idempotency.md) | How a retried write stays safe |
| [Versioning](versioning.md) | How to change an API that clients depend on |
| [Error design](error-design.md) | One error shape and the right status code |
| [Authentication and authorization](authentication-and-authorization.md) | Who the caller is and what the caller may do |
| [Rate limiting](rate-limiting.md) | How limits appear in the contract |
| [Webhooks](webhooks.md) | How the server tells the client that something happened |
| [Long-running operations](long-running-operations.md) | How to answer when the work takes minutes |
| [Caching and conditional requests](caching-and-conditional-requests.md) | How ETags save bandwidth and prevent lost updates |

## Go deeper

[Grokking Modern API Design Interview](https://www.designgurus.io/course/grokking-modern-api-design-interview?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-readme) teaches every topic on this list as a full lesson with diagrams and an assessment. Return to the [main page](../README.md) for the questions and cheat sheets.
