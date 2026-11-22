# Resource Modeling

Resource modeling is the step that turns a product feature into a small set of nouns with identifiers and relationships. In a REST API, a resource is anything the client can name with a URL and act on with an HTTP method. The model decides what clients can ever ask for, so a wrong model cannot be repaired by adding endpoints later.

## From feature to resources

Start with the sentences a product manager would use, and underline the nouns. For a food ordering product: "A customer places an order at a restaurant, and a courier delivers it."

| Noun | Resource? | Reason |
|---|---|---|
| Customer | Yes | Has an identity and a lifetime |
| Restaurant | Yes | Clients list and read it |
| Order | Yes | The central object, with a status that changes |
| Order item | Yes, nested | Exists only inside an order |
| Delivery | Yes | Has its own status and its own caller, the courier app |
| Price | No | A field on the order, not something clients address |

A noun becomes a resource when clients must create, read, or change it on its own. A noun that only describes another resource is a field.

## URL rules

| Rule | Good | Avoid |
|---|---|---|
| Plural nouns for collections | `/orders` | `/order`, `/getOrders` |
| Identifier after the collection | `/orders/ord_81` | `/orders?id=ord_81` |
| Nest only for ownership | `/orders/ord_81/items` | `/restaurants/r_2/customers/c_9/orders/ord_81/items` |
| One level of nesting | `/orders/ord_81/items` | Three or more levels |
| Verbs come from HTTP methods | `DELETE /orders/ord_81` | `POST /deleteOrder` |

Use opaque string identifiers with a type prefix, such as `ord_81`. A prefix makes logs readable. An opaque value does not reveal how many orders exist, which a sequential integer does.

## When an action is not a noun

Some operations do not fit create, read, update, or delete. Canceling an order and capturing a payment are examples. There are two accepted forms.

| Form | Example | When to choose it |
|---|---|---|
| Model the action as a resource | `POST /orders/ord_81/cancellations` | The action has its own data, such as a reason and a refund |
| Use a custom action on the resource | `POST /orders/ord_81:cancel` or `POST /orders/ord_81/cancel` | The action is a simple state change |

Either form is acceptable in an interview. What matters is that the candidate states the choice and applies it the same way everywhere.

## State machines

A resource with a `status` field needs a stated set of allowed transitions. For the order: `placed`, `accepted`, `picked_up`, `delivered`, with `canceled` reachable only from the first two. Say which caller may trigger each transition. This one table answers a large share of follow-up questions.

## What the interviewer probes

- "Why is delivery a separate resource?" Answer with the second caller: the courier app updates the delivery and never needs to change the order.
- "What happens to the URL if an order moves to another restaurant?" A flat `/orders/ord_81` survives. A nested URL would change, which is the reason to avoid nesting by association.
- "How does the client get the restaurant name with the order?" Offer an expanded field or an `expand` parameter, and name the cost in response size.

## Go deeper

- [Grokking Modern API Design Interview](https://www.designgurus.io/course/grokking-modern-api-design-interview?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-resource-modeling) has a full chapter on resource modeling, URL design, and field types.
- Lesson: [Resources, Not Actions](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/resources-not-actions?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-resource-modeling), in Grokking Modern API Design Interview
- Lesson: [URL Design](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/url-design?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-resource-modeling), in Grokking Modern API Design Interview
- Lesson: [From Feature to Data Model](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/from-feature-to-data-model?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-resource-modeling), in Grokking Modern API Design Interview
- Next concept: [REST versus gRPC versus GraphQL](rest-vs-grpc-vs-graphql.md).
- See the model applied in [Design a booking API](../questions/design-a-booking-api.md).
- Free answer: [What is REST API design?](https://www.designgurus.io/answers/detail/what-is-rest-api-design?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-resource-modeling)
- Free article: [API Design Best Practices: 10 Rules for Clean, Scalable APIs](https://www.designgurus.io/blog/10-best-api-design-practices?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-resource-modeling), including the rules for naming resources.
