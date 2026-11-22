# API Design Interview Question Bank

This page lists 40 questions in five groups. The first group contains design questions that take a full round. The other four contain follow-up questions, which interviewers ask after the endpoint table is on the board. Each group starts with one line on what a strong answer shows.

## Design questions

A strong answer follows the [six-step framework](../framework.md) and specifies one operation completely.

1. [Design a payments API.](../questions/design-a-payments-api.md)
2. [Design a URL shortener API.](../questions/design-a-url-shortener-api.md)
3. [Design a chat API.](../questions/design-a-chat-api.md)
4. [Design a file upload API.](../questions/design-a-file-upload-api.md)
5. [Design a ride-hailing API.](../questions/design-a-ride-hailing-api.md)
6. [Design a social feed API.](../questions/design-a-social-feed-api.md)
7. [Design a booking API.](../questions/design-a-booking-api.md)
8. [Design a notifications API.](../questions/design-a-notifications-api.md)
9. Design an API for a shopping cart and checkout.
10. Design a calendar API with recurring events.
11. Design an API for a collaborative document editor.
12. Design a feature flag API.
13. Design an API for a food delivery order, used by a customer, a restaurant, and a courier.
14. Design an API that serves responses from a large language model, including streaming.

## Resources and HTTP

A strong answer applies one rule everywhere and can explain the rule.

15. How do you decide whether something is a resource or a field?
16. When do you nest a resource under another in the URL?
17. How do you model an action such as "cancel" or "approve" in REST?
18. What is the difference between PUT and PATCH?
19. Which HTTP methods are idempotent, and why does it matter?
20. When do you return 201, 202, or 204?
21. When do you return 400, 409, or 422?
22. How does a client request only some fields, or related objects, in one call?

Reference pages: [resource modeling](../concepts/resource-modeling.md), [HTTP methods](http-methods.md), [HTTP status codes](http-status-codes.md).

## Reliability and retries

A strong answer describes what the client sees on the second attempt.

23. A client times out on a write and retries. How do you prevent a duplicate?
24. What does the server store for an idempotency key, and for how long?
25. What happens when the same idempotency key arrives with a different body?
26. Two users edit the same resource at once. How does the API prevent a lost update?
27. An operation takes five minutes. What does the API return?
28. How does a client learn that a slow operation finished?
29. What should a client do when it receives a 429 or a 503?
30. How do you design a bulk endpoint when some items succeed and others fail?

Reference pages: [idempotency](../concepts/idempotency.md), [long-running operations](../concepts/long-running-operations.md), [caching and conditional requests](../concepts/caching-and-conditional-requests.md).

## Lists, limits, and security

A strong answer includes numbers: a default page size, a maximum, a limit, a token lifetime.

31. Why does offset pagination fail on a feed that changes?
32. What is inside a cursor, and why is it opaque?
33. How do filtering and sorting interact with pagination?
34. How do rate limits appear in responses before the client reaches the limit?
35. What is the difference between authentication and authorization?
36. How do you stop user A from reading user B's order by guessing its identifier?
37. How does a receiver verify that a webhook came from your service?

Reference pages: [pagination](../concepts/pagination.md), [rate limiting](../concepts/rate-limiting.md), [authentication and authorization](../concepts/authentication-and-authorization.md), [webhooks](../concepts/webhooks.md).

## Change over time and style choice

A strong answer names the cost of the option it chooses.

38. Which changes to an API are breaking, and which are not?
39. How do you retire an old version that 200 clients still call?
40. When would you choose gRPC or GraphQL over REST?

Reference pages: [versioning](../concepts/versioning.md), [REST versus gRPC versus GraphQL](../concepts/rest-vs-grpc-vs-graphql.md).

## How to use this page

Answer each follow-up question aloud in under 90 seconds. Start with the decision, give the reason, and name one cost. For the design questions, set a 45-minute timer and write the endpoint table by hand.

## Go deeper

- [Grokking Modern API Design Interview](https://www.designgurus.io/course/grokking-modern-api-design-interview?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=cheat-sheets-question-bank) answers these questions in full lessons and tests them in chapter assessments.
- Lesson: [Short Review Questions](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/rapid-fire-questions?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=cheat-sheets-question-bank), in Grokking Modern API Design Interview
- Lesson: [The 10 Minute API Answer](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/the-10-minute-api-answer?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=cheat-sheets-question-bank), in Grokking Modern API Design Interview
- Questions about APIs between services are in the [microservices-interview-questions](https://github.com/design-gurus/microservices-interview-questions) repository.
- Review the [common mistakes](common-mistakes.md) after each practice round.
- Free article: [API Design Interview Questions: 10 Worked Answers and a Method](https://www.designgurus.io/blog/api-design-interview-questions?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=cheat-sheets-question-bank)
- Free article: [API Interview Questions and Answers: REST, API Gateway, and Design](https://www.designgurus.io/blog/mastering-the-api-interview-common-questions-and-expert-answers?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=cheat-sheets-question-bank), for the short knowledge questions.
