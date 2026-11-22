# REST versus gRPC versus GraphQL

REST is the default for a public API, gRPC fits calls between internal services, and GraphQL fits clients that need many shapes of the same data. The interview does not reward a favorite. It rewards a choice tied to the callers named in the question.

## The three styles

REST (Representational State Transfer) exposes resources at URLs and acts on them with HTTP methods. gRPC is a remote procedure call framework that sends binary Protocol Buffers messages over HTTP/2 and generates client code from a schema file. GraphQL is a query language in which the client sends one query that names exactly the fields it wants.

| Property | REST | gRPC | GraphQL |
|---|---|---|---|
| Contract | Often OpenAPI, optional | `.proto` schema, required | Typed schema, required |
| Payload | JSON text | Binary Protocol Buffers | JSON text |
| Transport | HTTP/1.1 or HTTP/2 | HTTP/2 | Usually HTTP POST to one endpoint |
| HTTP caching | Works with standard caches | Not available | Hard, since most queries are POST |
| Streaming | Limited (server-sent events) | Four modes, including bidirectional | Subscriptions |
| Browser support | Native | Needs a proxy (gRPC-Web) | Native |
| Over-fetching | Common | Common | Avoided by design |
| Error signal | HTTP status code | gRPC status code | Usually 200 with an `errors` array |

Over-fetching means the response carries fields the client does not need. Under-fetching means the client must make several calls to assemble one screen.

## How to choose

| The question says | Choose | The sentence to say |
|---|---|---|
| Public API for third-party developers | REST | "Every language has an HTTP client, and responses can be cached by standard infrastructure." |
| Service-to-service calls inside one company | gRPC | "Both ends are ours, so a strict schema and generated clients remove a class of bugs, and binary encoding lowers latency." |
| A mobile app with many screens over the same data | GraphQL | "Each screen asks for exactly its fields in one round trip, so slow networks cost less." |
| Live updates in both directions | gRPC streaming or WebSocket | "The server must push, and request and response alone cannot do that." |
| Not stated | REST | "I will use REST unless a requirement gives a reason to change." |

## The costs to name

A choice without a stated cost reads as a preference. Name one cost for the style you pick.

- **REST:** several round trips for one screen, and no enforced schema unless the team adds one.
- **gRPC:** browsers cannot call it directly, and binary payloads are harder to inspect during debugging.
- **GraphQL:** one expensive query can load the database heavily, so the server needs query depth limits and cost limits. Rate limiting by request count stops working, because requests differ in cost by a factor of 100 or more.

## A common strong answer

Many real products use two styles. The public surface is REST. The services behind it call each other with gRPC. Saying this in one sentence shows that the choice follows the caller and not the product.

## What the interviewer probes

- "Why not GraphQL for the public API?" Caching, cost control, and a harder learning step for partners.
- "How do you version each one?" REST versions in the URL or a header. Protocol Buffers add fields with new field numbers and never reuse an old number. GraphQL adds fields and marks old ones as deprecated.
- "How does the client learn about an error in GraphQL?" The body has an `errors` array, and partial data can arrive next to it.

## Go deeper

- [Grokking Modern API Design Interview](https://www.designgurus.io/course/grokking-modern-api-design-interview?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-rest-vs-grpc-vs-graphql) has separate lessons on gRPC contract design, GraphQL schema design, and real-time delivery.
- Lesson: [REST vs gRPC vs GraphQL](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/rest-vs-grpc-vs-graphql?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-rest-vs-grpc-vs-graphql), in Grokking Modern API Design Interview
- Lesson: [gRPC Contract Design](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/grpc-contract-design?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-rest-vs-grpc-vs-graphql), in Grokking Modern API Design Interview
- Lesson: [GraphQL Schema Design](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/graphql-schema-design?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-rest-vs-grpc-vs-graphql), in Grokking Modern API Design Interview
- [Grokking Microservices for System Design Interviews](https://www.designgurus.io/course/grokking-microservices-for-system-design-interviews?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-rest-vs-grpc-vs-graphql) covers communication between services.
- Next concept: [pagination](pagination.md).
- Free article: [REST vs GraphQL vs gRPC: Differences, Performance, and When to Use](https://www.designgurus.io/blog/rest-graphql-grpc-system-design?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-rest-vs-grpc-vs-graphql)
- Free article: [10 API Protocols Every Engineer Should Know](https://www.designgurus.io/blog/api-protocols-every-engineer-should-know?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-rest-vs-grpc-vs-graphql), which covers the protocols beyond these three.
