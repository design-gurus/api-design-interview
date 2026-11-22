# Design a Ride-Hailing API

A ride-hailing API connects a rider who requests a trip with a driver who accepts it. The central resource, the ride, changes state through the actions of two different apps and of the server itself. The design turns on a clear state machine, on which caller may trigger each transition, and on how each app learns about changes it did not make.

## Requirements to clarify

- Does the rider see a price before requesting? This requires a quote step.
- Does a driver accept an offer, or is a driver assigned automatically?
- How fresh must the driver's position be on the rider's map: 1 second, or 5?
- Are scheduled rides and shared rides in scope? Leave both out unless asked.

## Resources

| Resource | Notes |
|---|---|
| Quote | A price for a pickup and a destination, valid for a few minutes |
| Ride | The trip, with a status, a rider, and later a driver |
| Driver location | The latest position of a driver, overwritten on every update |
| Offer | An invitation sent to one driver to take one ride |

## The state machine

| From | To | Triggered by |
|---|---|---|
| `requested` | `matched` | Driver accepts an offer |
| `requested` | `canceled` | Rider, or the server after no driver is found |
| `matched` | `arrived` | Driver |
| `matched` | `canceled` | Rider or driver |
| `arrived` | `in_progress` | Driver |
| `in_progress` | `completed` | Driver |

Any other transition returns 409 Conflict with the code `invalid_state_transition`.

## Endpoints

| Method | Path | Caller | Purpose |
|---|---|---|---|
| POST | `/quotes` | Rider | Get a price and an arrival estimate |
| POST | `/rides` | Rider | Request a ride from a quote |
| GET | `/rides/{id}` | Both | Read the current state |
| POST | `/rides/{id}/cancel` | Both | Cancel |
| POST | `/offers/{id}/accept` | Driver | Accept an offer |
| POST | `/rides/{id}/arrive`, `/start`, `/complete` | Driver | Advance the state |
| PUT | `/drivers/me/location` | Driver | Report position |
| GET | `/rides/{id}/events` | Both | Receive a stream of ride updates |

## One operation in detail

```http
POST /rides
Authorization: Bearer tok_rider
Idempotency-Key: 5b1e7a90-3c4d-4e2f-8a6b-0d9c1e2f3a4b
Content-Type: application/json

{
  "quote_id": "quo_301",
  "payment_method": "pm_19"
}
```

```http
HTTP/1.1 201 Created

{
  "id": "ride_640",
  "status": "requested",
  "pickup": { "lat": 37.7749, "lng": -122.4194 },
  "fare": { "amount": 1850, "currency": "usd" },
  "driver": null
}
```

| Failure | Status | Error code |
|---|---|---|
| Quote expired | 400 | `quote_expired` |
| Rider already has an active ride | 409 | `ride_already_active` |
| No service in this area | 400 | `area_not_served` |
| Payment method declined | 402 | `payment_method_declined` |

## The decisions that matter

1. **A quote before the ride.** The quote fixes the price the rider saw. `POST /rides` refers to it by identifier, so the client never sends a price that the server would have to trust.
2. **One winner for each offer.** Two drivers can accept at nearly the same moment. The first acceptance moves the ride to `matched`, and the second receives 409 with `offer_no_longer_available`. The check is a conditional update on the ride status.
3. **Location as PUT.** Each update replaces the previous position, so the request is idempotent and a lost update does no harm. At one update every 4 seconds for each driver, this is the highest-volume endpoint, and its response should be an empty 204.
4. **Updates by stream.** The rider app opens a server-sent events connection for ride state and driver position. `GET /rides/{id}` remains the source of truth after a reconnect.

## What the interviewer probes

- "The rider taps request twice." The idempotency key covers a retry, and the `ride_already_active` conflict covers a second distinct request.
- "The driver app loses its connection during the trip." State transitions are idempotent, so completing a completed ride returns 200 with the ride.
- "How does a cancellation fee work?" The cancel response returns the fee, calculated on the server from the state at the time of cancellation.

## Go deeper

- [Grokking Modern API Design Interview](https://www.designgurus.io/course/grokking-modern-api-design-interview?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-ride-hailing-api) includes a complete ride sharing API design and a ten-minute version of the answer.
- Lesson: [Interview Question: Design a Ride Sharing API](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/interview-question-design-a-ride-sharing-api?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-ride-hailing-api), in Grokking Modern API Design Interview
- Lesson: [Designing Uber Backend](https://www.designgurus.io/course-play/grokking-the-system-design-interview/doc/designing-uber-backend?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-ride-hailing-api), in Grokking the System Design Interview
- [Grokking the System Design Interview](https://www.designgurus.io/course/grokking-the-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-ride-hailing-api) covers matching and location storage at scale.
- Related: [resource modeling](../concepts/resource-modeling.md).
- Free article: [How to Design a Ride Sharing Service](https://www.designgurus.io/blog/ride-sharing-service?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-ride-hailing-api), the system design behind this API.
