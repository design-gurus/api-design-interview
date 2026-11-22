# Design a Chat API

A chat API lets clients send messages into conversations and receive new messages within about a second. The design needs two channels: ordinary HTTP requests for sending and for history, and a persistent connection for delivery. The interview turns on ordering, duplicates, and what happens when a client reconnects.

## Requirements to clarify

- One-to-one conversations only, or groups? What is the maximum group size?
- Are delivered and read receipts required?
- Must a user see the same history on several devices?
- Are attachments in scope? If so, see [Design a file upload API](design-a-file-upload-api.md).

## Resources

| Resource | Notes |
|---|---|
| Conversation | Has members, a type (direct or group), and a last message |
| Message | Belongs to a conversation, with a sender, a body, and a server-assigned sequence number |
| Membership | Links a user to a conversation and stores the last sequence number the user has read |

## Endpoints

| Method | Path | Purpose |
|---|---|---|
| POST | `/conversations` | Create a conversation with a list of members |
| GET | `/conversations` | List my conversations, most recent first |
| POST | `/conversations/{id}/messages` | Send a message |
| GET | `/conversations/{id}/messages` | Read history, with cursor pagination |
| PUT | `/conversations/{id}/read_marker` | Set the last read sequence number |
| GET | `/stream` | Open a WebSocket for live events |

A WebSocket is a connection that stays open so that either side can send data at any time. The server uses it to push `message.created` and `read_marker.updated` events.

## One operation in detail

```http
POST /conversations/conv_4/messages
Authorization: Bearer tok_abc
Content-Type: application/json

{
  "client_message_id": "c0a8-41f2-9b",
  "body": "Running ten minutes late."
}
```

```http
HTTP/1.1 201 Created

{
  "id": "msg_9031",
  "conversation_id": "conv_4",
  "sender_id": "u_7",
  "sequence": 1182,
  "body": "Running ten minutes late.",
  "client_message_id": "c0a8-41f2-9b"
}
```

| Failure | Status | Error code |
|---|---|---|
| Empty body, or body over the size limit | 400 | `invalid_body` |
| Sender is not a member | 403 | `not_a_member` |
| Conversation does not exist | 404 | `conversation_not_found` |
| Too many messages in a short period | 429 | `rate_limit_exceeded` |

A retry with the same `client_message_id` returns the original message with 200 and creates nothing new.

## The decisions that matter

1. **Client message identifier.** The client generates it before sending. It makes the send idempotent, and it lets the client match the server's copy to the message already shown on screen.
2. **Server-assigned sequence numbers.** Each conversation has a counter, and every message receives the next value. Clients sort by `sequence` and never by device clock, because device clocks disagree.
3. **Reconnection.** After a dropped connection, the client calls `GET /conversations/{id}/messages?after_sequence=1182` to fetch what it missed. The persistent connection is an optimization, and the history endpoint is the source of truth.
4. **Read state as one marker.** One number for each member replaces a flag on every message. Setting it is a PUT, since repeating the request changes nothing.

## What the interviewer probes

- "Why send over HTTP and not over the WebSocket?" HTTP gives a status code, standard authentication, and simple retries. Sending over the socket is also valid and needs its own acknowledgment message.
- "How does a group of 500 members receive one message?" The contract stays the same. Delivery to many members is a system design question.
- "How do edits and deletes work?" `PATCH` and `DELETE` on the message, each of which produces an event with the same sequence position.
- "How does the client show unread counts?" The conversation list returns `last_sequence` and `read_sequence` for each conversation.

## Go deeper

- [Grokking Modern API Design Interview](https://www.designgurus.io/course/grokking-modern-api-design-interview?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-chat-api) works a chat API and a messaging app in full, with a lesson on real-time delivery.
- Lesson: [Interview Question: Design a Chat API](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/interview-question-design-a-chat-api?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-chat-api), in Grokking Modern API Design Interview
- Lesson: [Interview Question: Design the API Behind a Messaging App](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/interview-question-design-the-api-behind-a-messaging-app?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-chat-api), in Grokking Modern API Design Interview
- Lesson: [Designing Facebook Messenger](https://www.designgurus.io/course-play/grokking-the-system-design-interview/doc/designing-facebook-messenger?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-chat-api), in Grokking the System Design Interview
- [Grokking the System Design Interview](https://www.designgurus.io/course/grokking-the-system-design-interview?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-chat-api) covers the messaging system behind this contract.
- Related: [pagination](../concepts/pagination.md).
- Free article: [How to Design a Real-Time Chat Application](https://www.designgurus.io/blog/design-chat-application?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-chat-api), the system design behind this API.
