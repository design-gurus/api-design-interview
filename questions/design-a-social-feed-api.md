# Design a Social Feed API

A social feed API returns a list of posts for one user, and lets that user create posts, follow accounts, and like posts. The feed is a list that changes while the client reads it, so the design turns on pagination, on the shape of one feed item, and on how many requests one screen costs.

## Requirements to clarify

- Is the feed in time order, or ranked by a model? A ranked feed changes how cursors work.
- What does one feed card show: author name, avatar, like count, whether the viewer liked it?
- Are media uploads in scope? If so, refer to [Design a file upload API](design-a-file-upload-api.md).
- Must new posts appear without a refresh?

## Resources

| Resource | Notes |
|---|---|
| Post | Author, text, media references, creation time, counters |
| Feed | A computed, read-only list of posts for the viewer |
| Follow | A relationship between two users |
| Like | A relationship between a user and a post |

The feed is not stored as a client-writable resource. It has one operation, which is to read it.

## Endpoints

| Method | Path | Purpose |
|---|---|---|
| GET | `/feed` | Read the viewer's feed |
| POST | `/posts` | Create a post |
| GET | `/posts/{id}` | Read one post |
| DELETE | `/posts/{id}` | Delete a post |
| PUT | `/posts/{id}/like` | Like a post |
| DELETE | `/posts/{id}/like` | Remove a like |
| PUT | `/users/{id}/follow` | Follow a user |
| DELETE | `/users/{id}/follow` | Stop following |
| GET | `/users/{id}/posts` | Read one user's posts |

Like and follow use PUT and DELETE on a single sub-resource. Both are idempotent, so a double tap or a retry cannot produce two likes.

## One operation in detail

```http
GET /feed?limit=20&cursor=eyJ0IjoxNzY3MjI1NjAwfQ
Authorization: Bearer tok_abc
```

```json
{
  "data": [
    {
      "id": "post_9001",
      "text": "First snow of the season.",
      "author": { "id": "u_12", "name": "Mina", "avatar_url": "https://cdn.example.com/a/u_12.jpg" },
      "media": [{ "type": "image", "url": "https://cdn.example.com/m/77.jpg", "width": 1080, "height": 720 }],
      "like_count": 214,
      "viewer_has_liked": false
    }
  ],
  "next_cursor": "eyJ0IjoxNzY3MjI1NTAwfQ",
  "has_more": true
}
```

| Failure | Status | Error code |
|---|---|---|
| `limit` above 100 | 400 | `invalid_limit` |
| Cursor malformed or expired | 400 | `invalid_cursor` |
| Token missing or expired | 401 | `unauthenticated` |

## The decisions that matter

1. **Cursor pagination.** New posts arrive constantly. With an offset, page 2 would repeat items from page 1. A cursor that encodes the last item seen keeps the list stable. See [pagination](../concepts/pagination.md).
2. **Embed what the card needs.** The response includes the author's name and avatar and the `viewer_has_liked` flag. Without them, a screen of 20 posts would need 20 more requests for authors. The cost is a larger response and author data that can be seconds old.
3. **Counts are approximate.** `like_count` may lag by a few seconds. Stating this in the contract frees the server to cache counters.
4. **New posts.** The client sends `GET /feed?since_cursor=...&count_only=true` every 30 seconds to show "12 new posts", and then loads them when the user asks. Pushing every new post would move the list while the user is reading it.

## What the interviewer probes

- "How does a cursor work for a ranked feed?" The server stores a short-lived ranked list for the session, and the cursor is a position in that list. The cursor then expires, which is why `invalid_cursor` exists.
- "A post is deleted while it is on screen." Later requests for it return 404, and the client removes the card.
- "How does the phone avoid downloading a 4,000-pixel image?" The media object lists several sizes, or the URL accepts a width parameter.
- "Why is `viewer_has_liked` in the feed and not a separate call?" The same reason as the author embed: one request for one screen.

## Go deeper

- [Grokking Modern API Design Interview](https://www.designgurus.io/course/grokking-modern-api-design-interview?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-social-feed-api) has a chapter on designing an API for one screen, with a news feed worked in full.
- Lesson: [Interview Question: Design the API Behind a News Feed Screen](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/interview-question-design-the-api-behind-a-news-feed-screen?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-social-feed-api), in Grokking Modern API Design Interview
- Lesson: [Capstone: Design the Twitter API](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/capstone-design-the-twitter-api?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-social-feed-api), in Grokking Modern API Design Interview
- Lesson: [Designing Facebook's Newsfeed](https://www.designgurus.io/course-play/grokking-the-system-design-interview/doc/designing-facebooks-newsfeed?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-social-feed-api), in Grokking the System Design Interview
- The client side of the same feed is in the [frontend-system-design-interview](https://github.com/design-gurus/frontend-system-design-interview) repository.
- Related: [caching and conditional requests](../concepts/caching-and-conditional-requests.md).
- Free article: [How to Design a Social Media News Feed](https://www.designgurus.io/blog/design-social-media-news-feed?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-social-feed-api), the system design behind this API.
