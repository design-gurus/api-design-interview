# Pagination: Offset versus Cursor

Pagination splits a long list into pages so that no single response is unbounded. Offset pagination asks for "20 items after skipping 40". Cursor pagination asks for "20 items after this marker". Use a cursor for any list that is large or that changes while clients read it, and use an offset only for small, stable lists.

## The two requests

```http
GET /orders?limit=20&offset=40
GET /orders?limit=20&cursor=b3JkXzgx
```

A cursor is an opaque string that encodes the position of the last item returned, usually its sort key and its identifier. Opaque means the client must not parse it. The server is then free to change the encoding later.

## Comparison

| Property | Offset | Cursor |
|---|---|---|
| Jump to page 40 | Yes | No |
| Total count | Easy to add | Usually omitted |
| Cost of a deep page | Grows with the offset, because the database scans and discards the skipped rows | Constant, because the database seeks to the marker through an index |
| Items inserted during reading | Later pages repeat items | No repeats |
| Items deleted during reading | Later pages skip items | No skips |
| Client complexity | Low | Low, if the server returns the next cursor |

## Why offset pagination breaks

A client reads page 1 of a feed sorted newest first, which holds items 1 to 20. Three new items then arrive. Page 2 with `offset=20` now starts at what was item 18, so the client sees items 18, 19, and 20 a second time. A cursor that says "after item 20" is not affected by the new arrivals.

The cost problem is separate. With `offset=1000000`, most databases read one million rows and discard them. A cursor query uses the index and reads 20 rows.

## The response shape

```json
{
  "data": [
    { "id": "ord_81", "status": "placed" },
    { "id": "ord_80", "status": "delivered" }
  ],
  "next_cursor": "b3JkXzgw",
  "has_more": true
}
```

State four rules with this shape.

1. The server sets a default `limit` (for example 20) and a maximum (for example 100). A request above the maximum is clamped or rejected with 400, and the candidate should say which.
2. The sort order must be total. Sorting by creation time alone is not enough, because two items can share a timestamp. Sort by creation time and then by identifier.
3. The last page returns `has_more: false` and no cursor.
4. Filters are fixed for the life of a cursor. A cursor created with `status=placed` is invalid with another filter, and the server returns 400.

## When offset is acceptable

An admin table with 300 rows, a search result where users expect page numbers, or any list that is small and rarely changes. Saying "offset is fine here because the list is capped at a few hundred rows" is a stronger answer than using a cursor everywhere without a reason.

## What the interviewer probes

- "How does the client show a total count?" Offer an approximate count on a separate field or endpoint, and explain that an exact count on a large table costs a full scan.
- "How long is a cursor valid?" Either forever, if it encodes only a position, or for a stated period, if it points at a server-side snapshot.
- "What about paging backward?" Add a `prev_cursor`, or accept `before` and `after` parameters.

## Go deeper

- [Grokking Modern API Design Interview](https://www.designgurus.io/course/grokking-modern-api-design-interview?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-pagination) has full lessons on pagination, filtering, and bulk operations.
- Lesson: [Pagination from the Consumer's View](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/pagination-from-the-consumers-view?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-pagination), in Grokking Modern API Design Interview
- Lesson: [Filtering, Sorting, and Search](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/filtering-sorting-and-search?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-pagination), in Grokking Modern API Design Interview
- See a cursor under load in [Design a social feed API](../questions/design-a-social-feed-api.md).
- Next concept: [idempotency](idempotency.md).
- Free answer: [Offset vs Cursor Pagination: Trade-offs and When to Use Each](https://www.designgurus.io/answers/detail/pagination-patterns-offset-vs-cursor?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=concepts-pagination)
