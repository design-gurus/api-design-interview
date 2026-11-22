# API Versioning

Versioning is the practice of changing an API without breaking the clients that already depend on it. The first rule is to avoid new versions by making additive changes. The second rule is to have a version scheme ready on the first day, because a breaking change will eventually be necessary.

## Breaking and non-breaking changes

A breaking change is one that can make a correct existing client fail.

| Change | Breaking? |
|---|---|
| Add an optional request field | No |
| Add a response field | No, if clients ignore unknown fields |
| Add a new endpoint | No |
| Add a new value to an enum in a response | Often yes, because clients may not handle it |
| Remove or rename a field | Yes |
| Change a field type, such as string to number | Yes |
| Make an optional request field required | Yes |
| Change a default, such as the page size | Yes |
| Change a status code or an error code | Yes |
| Tighten validation | Yes |

State in the contract that clients must ignore unknown fields and must handle unknown enum values. That one rule turns most future changes into additive ones.

## Where the version lives

| Scheme | Example | Strength | Cost |
|---|---|---|---|
| URL path | `/v2/orders` | Visible, easy to route and cache | A new version copies every path |
| Header | `API-Version: 3` | URLs stay stable | Harder to test from a browser |
| Media type | `Accept: application/vnd.shop.v2+json` | Follows HTTP content negotiation | Unfamiliar to many client developers |
| Dated version pinned per account | `API-Version` set to a release date | Small, frequent changes, and each client moves when ready | The server must keep a chain of transformations |
| Query parameter | `/orders?version=2` | Simple | Easy to omit, and it mixes with filters |

For an interview, URL path versioning is the clearest choice. Say "v1 in the path, and only breaking changes create v2". A candidate who knows the dated scheme can mention it as the option for a large public API with thousands of integrations.

## Retiring a version

A version that never ends is a permanent cost. Describe a deprecation policy in four parts.

1. **Announce.** Publish the retirement date, for example 12 months ahead.
2. **Signal in responses.** Return a `Deprecation` header, and a `Sunset` header carrying the retirement date, on every call to the old version.
3. **Measure.** Track which clients still call the old version, and contact the largest ones directly.
4. **Remove.** After the date, return 410 Gone with an error body that links to the migration guide.

## Worked example

An orders API returns `"total": 45.00` as a number of dollars. The team needs multiple currencies.

- **Breaking approach:** change `total` to an object. Every client fails.
- **Additive approach:** keep `total`, add `total_amount: 4500` in minor units and `currency: "usd"`. Mark `total` as deprecated in the documentation. Remove it only in v2.

The additive approach ships the feature without a new version, which is the result to aim for.

## What the interviewer probes

- "How do internal services version?" gRPC with Protocol Buffers adds fields under new field numbers and never reuses a number.
- "How many versions do you support at once?" A stated number, such as the current and the previous one.
- "A security fix needs a breaking change. What now?" Ship it to all versions, with notice, because safety outranks compatibility.

## Go deeper

- [Grokking Modern API Design Interview](https://www.designgurus.io/course/grokking-modern-api-design-interview?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-versioning) has a full lesson on versioning and compatibility.
- Lesson: [Versioning and Backward Compatibility](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/versioning-and-backward-compatibility?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-versioning), in Grokking Modern API Design Interview
- Lesson: [Field Types That Break Contracts](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/field-types-that-break-contracts?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-versioning), in Grokking Modern API Design Interview
- Next concept: [error design](error-design.md).
- Related: [common mistakes](../cheat-sheets/common-mistakes.md).
- Free answer: [API Versioning Best Practices for Microservices](https://www.designgurus.io/answers/detail/what-are-the-best-practices-for-api-versioning-in-microservices?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-versioning), which compares URI, header, and semantic versioning.
