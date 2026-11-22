# Design a Booking API

A booking API lets clients find available slots and reserve one, for a hotel room, a doctor's appointment, or a restaurant table. Availability is limited, and two callers can request the same slot in the same second. The design turns on how the contract prevents a double booking and how it holds a slot while the customer pays.

## Requirements to clarify

- Is the inventory an identified unit, such as seat 14C, or a count, such as 3 rooms of one type?
- Is payment required to confirm? If so, the booking needs a temporary hold.
- What are the cancellation and change rules?
- Who are the callers: the customer app, and also the provider who manages the calendar?

## Resources

| Resource | Notes |
|---|---|
| Listing | The thing that can be booked: a room type, a doctor, a table |
| Availability | A computed, read-only view of open slots for a listing |
| Booking | A reservation with a status, a customer, a slot, and a price |

Availability is derived from listings and bookings. Clients read it and never write it.

## The booking states

| Status | Meaning |
|---|---|
| `held` | The slot is reserved for 10 minutes while the customer pays |
| `confirmed` | Payment succeeded |
| `expired` | The hold ran out, and the slot is open again |
| `canceled` | Canceled by the customer or the provider |

## Endpoints

| Method | Path | Purpose |
|---|---|---|
| GET | `/listings/{id}/availability?from=...&to=...` | Read open slots in a date range |
| POST | `/bookings` | Create a hold on a slot |
| POST | `/bookings/{id}/confirm` | Confirm the booking with a payment |
| GET | `/bookings/{id}` | Read a booking |
| PATCH | `/bookings/{id}` | Change the date or the guest count |
| POST | `/bookings/{id}/cancel` | Cancel |
| GET | `/bookings` | List my bookings |

## One operation in detail

```http
POST /bookings
Authorization: Bearer tok_abc
Idempotency-Key: 2a6f0c3d-91b4-4f7e-b2a8-6e5d4c3b2a19
Content-Type: application/json

{
  "listing_id": "lst_40",
  "slot_id": "slot_0915_tue",
  "party_size": 2
}
```

```http
HTTP/1.1 201 Created

{
  "id": "bkg_771",
  "status": "held",
  "listing_id": "lst_40",
  "slot_id": "slot_0915_tue",
  "hold_expires_in_seconds": 600,
  "price": { "amount": 12000, "currency": "usd" }
}
```

| Failure | Status | Error code |
|---|---|---|
| Unknown listing or slot | 404 | `slot_not_found` |
| Slot already held or booked | 409 | `slot_unavailable` |
| Party size above capacity | 400 | `invalid_party_size` |
| Confirm called after the hold expired | 409 | `hold_expired` |

## The decisions that matter

1. **The slot is taken at creation.** The server performs a conditional write: mark the slot as taken only if it is still open. The database enforces this with a unique constraint or a conditional update. One caller receives 201 and the other receives 409. A read of availability followed by a separate write would allow a double booking.
2. **Hold, then confirm.** Two steps keep the slot safe during payment and give it back if the customer leaves. The expiry time is in the response, so the client can show a countdown.
3. **Availability can be stale.** The availability response may be seconds old, and the contract says so. The 409 on `POST /bookings` is the real check. This lets the server cache availability with a short `max-age`.
4. **Changes use a precondition.** `PATCH /bookings/{id}` carries `If-Match` with the booking's ETag, so a change by the customer and a change by the provider cannot overwrite each other. See [caching and conditional requests](../concepts/caching-and-conditional-requests.md).

## What the interviewer probes

- "The client retries `POST /bookings` after a timeout." The idempotency key returns the same held booking. Without the key, the retry would receive 409 against the client's own hold.
- "How do counted rooms differ from identified seats?" The conditional write decrements a counter only if it is above zero.
- "What time zone are slots in?" Timestamps carry an offset, and the listing has a named time zone.
- "Should the 409 suggest other slots?" It can include nearby open slots in the error body, which saves one request.

## Go deeper

- [Grokking Modern API Design Interview](https://www.designgurus.io/course/grokking-modern-api-design-interview?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-booking-api) works a booking API, a calendar API, and a checkout API in full.
- Lesson: [Interview Question: Design a Booking API](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/interview-question-design-a-booking-api?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-booking-api), in Grokking Modern API Design Interview
- Lesson: [Designing Ticketmaster](https://www.designgurus.io/course-play/grokking-the-system-design-interview/doc/designing-ticketmaster?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-booking-api), in Grokking the System Design Interview
- Related: [idempotency](../concepts/idempotency.md) and [error design](../concepts/error-design.md).
- Free article: [Designing an E-Ticketing and Booking System](https://www.designgurus.io/blog/design-ticketing-system?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-booking-api), the system design behind this API.
