# Design a File Upload API

A file upload API accepts files from clients and makes them available for download. Small files fit in one request. Large files do not, because a network failure at 95 percent would force the client to start again. The design therefore turns on resumable, multi-part upload sent directly to object storage.

## Requirements to clarify

- What is the maximum file size: 10 MB, or 50 GB?
- Do clients upload from browsers and phones, where connections drop often?
- Is processing needed after upload, such as a virus scan or a thumbnail?
- Who may download: the owner, named users, or anyone with a link?

## Resources

| Resource | Notes |
|---|---|
| File | Metadata: name, size, content type, checksum, status |
| Upload session | A temporary object that tracks the parts of one upload in progress |
| Part | One numbered chunk of the file inside a session |

Separating the upload session from the file keeps unfinished uploads out of file listings.

## Endpoints

| Method | Path | Purpose |
|---|---|---|
| POST | `/uploads` | Start a session and receive part URLs |
| GET | `/uploads/{id}` | List which parts have arrived, in order to resume |
| POST | `/uploads/{id}/complete` | Assemble the parts into a file |
| DELETE | `/uploads/{id}` | Abort and discard the parts |
| GET | `/files/{id}` | Read file metadata |
| GET | `/files/{id}/download` | Receive a short-lived download URL |
| DELETE | `/files/{id}` | Delete a file |

## One operation in detail

```http
POST /uploads
Authorization: Bearer tok_abc
Content-Type: application/json

{
  "filename": "lecture.mp4",
  "size_bytes": 524288000,
  "content_type": "video/mp4",
  "sha256": "9f86d081884c7d65"
}
```

```http
HTTP/1.1 201 Created

{
  "id": "upl_52",
  "part_size_bytes": 10485760,
  "part_count": 50,
  "parts": [
    { "number": 1, "url": "https://storage.example.com/upl_52/1?sig=ab12" },
    { "number": 2, "url": "https://storage.example.com/upl_52/2?sig=cd34" }
  ],
  "expires_in_seconds": 86400
}
```

The client sends each part with `PUT` to its URL. PUT is idempotent, so a failed part is simply sent again.

| Failure | Status | Error code |
|---|---|---|
| Size over the maximum | 413 | `file_too_large` |
| Content type not allowed | 415 | `unsupported_media_type` |
| Storage quota exhausted | 403 | `quota_exceeded` |
| Complete called with parts missing | 409 | `upload_incomplete` |
| Checksum does not match on complete | 400 | `checksum_mismatch` |

## The decisions that matter

1. **Presigned URLs.** A presigned URL is a storage address with a signature that grants one action for a short time. File bytes go from the client to object storage and never through the API servers. The API handles only metadata, so its servers stay small.
2. **Parts and resumption.** With 10 MB parts, a failure costs at most 10 MB of repeated work. After a restart the client calls `GET /uploads/{id}`, reads the list of stored parts, and sends only the missing ones. Parts can also upload in parallel.
3. **Processing after upload.** `complete` returns the file with `status: "processing"`. A scan then moves it to `ready` or `rejected`. This is the [long-running operation](../concepts/long-running-operations.md) pattern, and a webhook can report the result.

## What the interviewer probes

- "Why not one `POST` with `multipart/form-data`?" It is fine under about 10 MB. Offer it as a second, simpler endpoint.
- "What happens to sessions that are never completed?" They expire after 24 hours, and the parts are deleted.
- "How do you stop a client from uploading 50 GB after declaring 5 MB?" The signature fixes the size of each part, and `complete` verifies the total size and the checksum.
- "How are downloads secured?" `GET /files/{id}/download` checks permission, then returns a URL that expires in minutes.

## Go deeper

- [Grokking Modern API Design Interview](https://www.designgurus.io/course/grokking-modern-api-design-interview?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-file-upload-api) has a lesson on large uploads and downloads and a complete file storage API design.
- Lesson: [Large Uploads and Downloads](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/large-uploads-and-downloads?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-file-upload-api), in Grokking Modern API Design Interview
- Lesson: [Interview Question: Design a File Storage API](https://www.designgurus.io/course-play/grokking-modern-api-design-interview/doc/interview-question-design-a-file-storage-api?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-file-upload-api), in Grokking Modern API Design Interview
- Lesson: [Designing Dropbox](https://www.designgurus.io/course-play/grokking-the-system-design-interview/doc/designing-dropbox?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-file-upload-api), in Grokking the System Design Interview
- Related: [idempotency](../concepts/idempotency.md) and [HTTP methods](../cheat-sheets/http-methods.md).
- Free article: [How to Design a Cloud Storage Service](https://www.designgurus.io/blog/design-cloud-storage-service?utm_source=github&utm_medium=repo&utm_campaign=api-design-interview&utm_content=questions-design-a-file-upload-api), the storage architecture that receives these uploads.
