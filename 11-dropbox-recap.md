# Design Dropbox: Quick Recap

> A 5-minute refresher. Full walkthrough: [11-dropbox-detailed.md](11-dropbox-detailed.md). Based on [Hello Interview](https://www.hellointerview.com/learn/system-design/problem-breakdowns/dropbox) ([video](https://youtu.be/_UZ1ngy-kOI)).

## The story in 30 seconds

Our servers never touch file bytes. The **File Service** saves metadata and hands out **presigned URLs**, and the client uploads straight to **S3**. S3 tells us when the upload is done. Downloads come from a **CDN** through short-lived signed URLs. Sharing is a **SharedFiles** table keyed by user. Big files are **chunked on the client**, fingerprinted, and sent with S3 multipart upload, so uploads can show progress and resume. Sync uses a **WebSocket push** for speed and **polling** as a safety net.

## Requirements

**Functional.** Users should be able to:

1. Upload a file from any device.
2. Download a file from any device.
3. Share a file and see the files shared with them.
4. Have files sync automatically across devices.

*Out of scope:* editing files, previewing without downloading.

**Non-functional.** The system should:

1. Be highly available. Availability over consistency, since a few seconds of delay is fine.
2. Support files up to 50 GB.
3. Be secure and reliable, so lost or corrupted files can be recovered.
4. Make upload, download and sync as fast as possible.

*Out of scope:* storage quotas, versioning, virus scanning.

## Numbers worth remembering

- **50 GB at 100 Mbps takes about 4,000 seconds, over an hour.** One request can't do that.
- **Amazon API Gateway caps requests at 10 MB.** Big files can't go through our API.
- Chunks are **5–10 MB**. Signed download URLs last about **5 minutes**. Sync polling runs every **few minutes** as a backup.

## Entities and API

**File**, **FileMetadata**, **User**.

```text
POST /files/presigned-url          { FileMetadata }   -> PresignedUrl
GET  /files/{fileId}/presigned-url                     -> PresignedUrl
POST /files/{fileId}/share         { User[] }          -> Success
GET  /files/changes?since={timestamp}                  -> ChangeEvent[]
PATCH /files/{fileId}/chunks       { chunks with ETags } -> Success
```

The first sketch is `POST /files` and `GET /files/{fileId}`. Say up front that upload and download will change. The user always comes from the JWT, never the request body.

## High-level design, step by step

1. **Upload.** Bad: save to the server's disk. Good: server forwards to S3, but the file travels twice. Great: client gets a presigned URL, the metadata is saved as *uploading*, the client `PUT`s straight to S3, and an S3 notification flips it to *uploaded*.
2. **Download.** Bad: stream through the backend. Good: presigned S3 URL. Great: signed **CDN** URL, so users download from the nearest edge. Use cache headers and invalidation to control cost.
3. **Share.** Bad: a `sharelist` on each file (finding "shared with me" means scanning everything). Good: a reverse user-to-files cache, updated in the same transaction. Great: a **SharedFiles** table (`userId` PK, `fileId` SK).
4. **Sync.** A local agent watches the folder (FileSystemWatcher, FSEvents) and uploads changes, using last write wins. For remote changes, one WebSocket per device pushes events, and polling `GET /files/changes` catches anything missed.

## Final design

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    UP["Uploader<br/>- Chunk file on<br/>client & calculate<br/>fingerprints"]
    DL["Downloader"]
    GW["API Gateway & Load<br/>Balancer<br/>- routing<br/>- authentication<br/>- rate limiting"]
    FS["File Service<br/>- generate presignedUrl"]
    S3[("S3<br/>- Stores the actual file")]
    CDN["CDN<br/>- Cache frequently accessed files"]
    DB[("File Metadata DB<br/>FileMetata (status, chunks)<br/>SharedFiles (userId, fileId)")]
    UP --> GW
    DL --> GW
    GW --> FS
    FS --> DB
    UP -->|"Upload file chunks directly to<br/>S3 via pre-signed URL"| S3
    S3 -->|"s3 Notification on<br/>completed upload"| FS
    DL -->|"Download File"| CDN
    CDN --> S3
```

## Deep dives

**1. Large files (the main one).**
- One big `POST` fails: timeouts, size limits, network drops, no progress bar.
- **Chunk on the client** into 5–10 MB pieces. Chunking on the server is a classic mistake.
- Track chunk status on FileMetadata so uploads can resume.
- *Bad:* trust the client's `PATCH` saying a chunk is uploaded.
- *Great:* **trust but verify.** The client sends each part's **ETag**, and the backend checks it with S3 **ListParts**. S3 doesn't send notifications for individual parts.
- **Fingerprint** (SHA-256) the whole file and each chunk to find resumable uploads and duplicates. The fingerprint identifies content, while `fileId` (a UUID) identifies the record.
- Flow: CreateMultipartUpload, one presigned URL per part, upload parts, verify, CompleteMultipartUpload, mark *uploaded*.
- Downloads don't need chunks. Use HTTP Range requests for parallel or resumed downloads.

**2. Speed.**
- CDN for downloads. **Parallel chunks** and adaptive chunk sizes for uploads.
- **Delta sync:** only send chunks that changed. Fixed-size chunks break when you insert a byte, so use **content-defined chunking** with a rolling hash (Rabin).
- **Compress on the client**, only when it pays off (text yes, images and video no). Zstandard is a strong pick. **Compress before encrypting.**

**3. Security.**
- HTTPS in transit, S3 encryption at rest, SharedFiles as the access list.
- Short-lived **signed URLs** (about 5 minutes) for S3 and CloudFront. They're bearer tokens, so add IP binding or cookies for stricter cases.

## Things worth saying out loud

- "The File Service is the control plane. The bytes go straight between the client and S3 or the CDN."
- "Availability over consistency. Seeing a new file a few seconds late is fine."
- "Chunking has to happen on the client, or it doesn't help."
- "We trust the client for the progress bar, but we verify with S3 before marking anything done."
- "A fingerprint identifies content. A fileId identifies a record."
- "Fixed chunks ruin delta sync. Content-defined chunking keeps a small edit small."
- "Push for speed, poll for safety."
- *(extra)* "Last write wins is simple. A real product would keep a conflicted copy, which needs versioning."

## Quick follow-up answers *(extra)*

| Question | Short answer |
|---|---|
| Abandoned uploads? | S3 lifecycle rule aborts incomplete multipart uploads. A job cleans up rows stuck in *uploading* |
| Dedupe across users? | Store chunks by hash and skip ones that exist. It can leak file existence, so often done per account |
| Why not trust `since=timestamp`? | Clocks drift. A per-user cursor (sequence number) is safer |
| Deletes in sync? | Tombstone the row so devices see the delete, then clean up later |
| Scale metadata? | Partition by `userId`. Most queries start from a user |
| Notify sharers? | Look up SharedFiles and push to their devices. Use a queue for big fan-outs |

## What's expected at each level

- **Mid-level:** clear API and data model, a working design for upload, download and share. You can reach presigned URLs and chunking with hints.
- **Senior:** a quick high-level design, then a proactive deep dive on large uploads (multipart, resume, verification) with clear trade-offs.
- **Staff+:** deep on every topic, steer toward what you know best, and discuss trade-offs as a peer.

## Red flags

`userId` from the request body. Files on the server's disk. Bytes going through the backend. One giant `POST`. Chunking on the server. Trusting the client about chunk status. Identifying files by name. Polling only, or WebSocket only.

<!-- QUIZ-START -->

---

## Quiz & Flashcards <a id="quiz-and-flashcards"></a>

> Also available as a separate file: [11-dropbox-quiz.md](11-dropbox-quiz.md). All topics together: [00-all-topics-quiz.md](00-all-topics-quiz.md). Click each item to reveal the answer.

### Flashcards

<details><summary><b>1.</b> What are the four core functional requirements for Dropbox?</summary>

Users can upload a file from any device, download a file from any device, share a file and see files shared with them, and have files sync automatically across devices.

</details>

<details><summary><b>2.</b> Why does Dropbox pick availability over consistency?</summary>

A stale read does no real harm here. If a colleague sees a new file a few seconds late, nothing breaks, so we keep the system available instead.

</details>

<details><summary><b>3.</b> How long does a 50 GB upload take over a 100 Mbps connection, and why does it matter?</summary>

About 4,000 seconds, a bit over an hour. No single HTTP request should live that long, which is why we need chunking.

</details>

<details><summary><b>4.</b> What request body size limit does Amazon API Gateway have?</summary>

10 MB, and it can't be raised. So big files physically cannot go through our API layer.

</details>

<details><summary><b>5.</b> What is the difference between the control plane and the data plane in this design?</summary>

The control plane is the small part: metadata, permissions and signed URLs, handled by the File Service. The data plane is the file bytes, which move directly between the client and S3 or the CDN.

</details>

<details><summary><b>6.</b> What are the three core entities?</summary>

File (the raw bytes), FileMetadata (name, size, MIME type, uploader, etc.) and User.

</details>

<details><summary><b>7.</b> Where should the server get the userId from?</summary>

From the session token or JWT. Never from the request body or a custom header, because those can be faked.

</details>

<details><summary><b>8.</b> What is a presigned URL?</summary>

A link with a signature that gives permission to read or write one specific object for a short time. The File Service creates it locally with its credentials, without calling S3.

</details>

<details><summary><b>9.</b> In the great upload flow, how does the file status move from "uploading" to "uploaded"?</summary>

The File Service saves metadata as uploading when it hands out the presigned URL. When the object lands in S3, an S3 Event Notification tells the backend, which flips the status to uploaded.

</details>

<details><summary><b>10.</b> What is the main downside of the "good" download solution (presigned S3 URL), and what fixes it?</summary>

The bucket lives in one region, so far-away users get slow downloads. Putting a CDN like CloudFront in front of S3 serves files from the nearest edge.

</details>

<details><summary><b>11.</b> How do you keep CDN costs under control?</summary>

Set Cache-Control headers to decide how long files stay cached, and invalidate the cache when a file is updated or deleted. That way you pay to cache popular files, not ones nobody opens.

</details>

<details><summary><b>12.</b> What does the SharedFiles table look like in DynamoDB?</summary>

One row per (user, file) pair, with userId as the partition key and fileId as the sort key. "Files shared with me" becomes a simple query on userId.

</details>

<details><summary><b>13.</b> What chunk size does the design use, and where must chunking happen?</summary>

About 5 to 10 MB per chunk, and chunking must happen on the client. Chunking on the server doesn't help because the whole file was already uploaded in one go.

</details>

<details><summary><b>14.</b> What is an ETag in S3 multipart upload?</summary>

A hash S3 returns as a receipt for each uploaded part. The client sends it to the backend, and the backend uses it to verify the part and later to complete the upload.

</details>

<details><summary><b>15.</b> What is the difference between a fingerprint and a fileId?</summary>

A fingerprint is a hash of the content (e.g. SHA-256) and identifies the bytes. A fileId is a UUID that identifies the metadata record, so two users uploading the same file share a fingerprint but have different fileIds.

</details>

<details><summary><b>16.</b> Do downloads also need chunking?</summary>

Not really. After CompleteMultipartUpload, S3 holds one normal object, so one signed URL works. For huge files, HTTP Range requests allow parallel or resumed downloads.

</details>

<details><summary><b>17.</b> Why does fixed-size chunking break delta sync, and what is the fix?</summary>

Inserting one byte near the start shifts every later boundary, so almost every chunk gets a new fingerprint. Content-defined chunking with a rolling hash (like Rabin) cuts based on content, so a small edit only changes nearby chunks.

</details>

<details><summary><b>18.</b> Why must you compress before you encrypt?</summary>

Encrypted data looks random, and random data does not compress. So compression has to come first.

</details>

<details><summary><b>19.</b> Why are signed URLs not fully private, and how long should download URLs live?</summary>

A signed URL is a bearer token: anyone holding it can use it while it's valid. Keep it short, around 5 minutes, and bind it to an IP or an auth cookie for stricter cases.

</details>

<details><summary><b>20.</b> What do you do about multipart uploads that never finish?</summary>

An S3 lifecycle rule aborts incomplete multipart uploads after a few days, and a cleanup job deletes metadata rows stuck in "uploading" past the same deadline.

</details>

### Quiz

**1. Which of these is listed as out of scope for the Dropbox design?**

- A) Sharing files with other users
- B) Previewing files without downloading them
- C) Syncing files across devices
- D) Supporting files up to 50 GB

<details><summary>Answer</summary>

**B.** Editing and previewing files are below the line. Supporting 50 GB files (D) is a core non-functional requirement and actually drives the biggest deep dive.

</details>

**2. What is the "great" solution for storing uploaded file bytes?**

- A) Write files to the File Service's local disk
- B) Have the File Service receive the file and forward it to S3
- C) Store the file bytes inside the metadata database
- D) Have the client upload directly to S3 using a presigned URL

<details><summary>Answer</summary>

**D.** The client sends bytes straight to S3, so our servers stay out of the byte path. Forwarding through the File Service (B) is only "good" because each file travels twice and the two writes can get out of sync.

</details>

**3. Why is storing files on the File Service's local disk the "bad" upload option?**

- A) Storage doesn't scale easily, you must track which server holds which file, and a dead server loses its files
- B) Local disks cannot store files larger than 10 MB
- C) It makes generating presigned URLs impossible
- D) It forces us to choose consistency over availability

<details><summary>Answer</summary>

**A.** You keep buying disks, have to map files to servers, and lose files when a server dies. The 10 MB limit (B) belongs to API Gateway, not local disks.

</details>

**4. An interviewer says: "Finding files shared with me is slow." Your design has a `sharelist` array on each file. What is the best fix?**

- A) Add more replicas of the metadata database
- B) Cache each file's sharelist in Redis
- C) Create a SharedFiles table with userId as partition key and fileId as sort key
- D) Scan all files in parallel across many workers

<details><summary>Answer</summary>

**C.** A normalized SharedFiles table makes "shared with me" a simple query by userId with one copy of the truth. Caching the per-file list (B) still needs a scan; the "good" option is a reverse user-to-files mapping, which then has to be kept in sync.

</details>

**5. Why does the design use both a WebSocket and polling for remote-to-local sync?**

- A) WebSockets can only carry metadata, so polling is needed for file bytes
- B) Push makes sync feel instant, while polling catches changes missed when connections drop
- C) Polling is faster than WebSockets for small files
- D) Each file needs its own WebSocket, so polling reduces connection count

<details><summary>Answer</summary>

**B.** "Push for speed, poll for safety." Option D is wrong because each device keeps just one WebSocket, not one per file.

</details>

**6. Which of these is NOT a reason a single 50 GB POST fails?**

- A) S3 cannot store objects larger than 10 MB
- B) Servers and clients time out before an hour-long request finishes
- C) A single network drop forces the whole upload to restart
- D) The user gets no progress feedback

<details><summary>Answer</summary>

**A.** The 10 MB cap is on Amazon API Gateway request bodies, not on S3 objects. B, C and D are all real reasons listed in the deep dive.

</details>

**7. Why is it a mistake to chunk large files on the server?**

- A) Servers can't compute SHA-256 hashes
- B) S3 rejects chunks created by servers
- C) Server chunks are always too big for S3 multipart upload
- D) By the time the server has the file, it was already uploaded in one go, so chunking doesn't help

<details><summary>Answer</summary>

**D.** The whole point of chunking is to avoid one huge upload request, so it must happen on the client. A, B and C are made up and not real limitations.

</details>

**8. How should the backend keep the `chunks` status list accurate?**

- A) Trust the client's PATCH, since a bad client only breaks its own file
- B) Wait for S3 Event Notifications for each individual part
- C) Accept the client's PATCH with ETags for progress, then verify with S3 ListParts before marking chunks uploaded
- D) Re-download every chunk from S3 and hash it on the server

<details><summary>Answer</summary>

**C.** "Trust but verify" gives instant progress and correct data. B doesn't work because S3 doesn't send notifications for individual parts, only for the finished object.

</details>

**9. When resuming an upload, how does the client know it has tried this file before?**

- A) It looks up the file by its name
- B) It looks up the file by its content fingerprint for that user
- C) It looks up the file by the fileId UUID it generates fresh each time
- D) It asks S3 to list all objects in the bucket

<details><summary>Answer</summary>

**B.** The fingerprint is a hash of the bytes, so the same content gives the same ID. Names (A) are a common mistake because many files share names.

</details>

**10. Which S3 call stitches uploaded parts into one object at the end of a multipart upload?**

- A) CompleteMultipartUpload
- B) CreateMultipartUpload
- C) ListParts
- D) PutObject

<details><summary>Answer</summary>

**A.** The backend calls CompleteMultipartUpload with part numbers and ETags, then marks the file uploaded. CreateMultipartUpload (B) starts the upload and returns the uploadId.

</details>

**11. A user inserts one byte at the start of a large file. With fixed 5 MB chunks, what happens on sync?**

- A) Only the first chunk is re-uploaded
- B) Nothing is re-uploaded because the fingerprint of the whole file is unchanged
- C) Almost every chunk gets a new fingerprint and is re-uploaded
- D) The upload fails because chunk sizes no longer match

<details><summary>Answer</summary>

**C.** Every boundary after the insert shifts, so most chunks change. Option A is what content-defined chunking achieves, not fixed-size chunking.

</details>

**12. A user uploads a large folder of PNG and MP4 files. What should the client do about compression?**

- A) Always compress with Gzip because every browser supports it
- B) Compress on the server after upload to save client CPU
- C) Encrypt first, then compress with Zstandard
- D) Skip compression, since images and videos are already compressed

<details><summary>Answer</summary>

**D.** Already-compressed media barely shrinks, so compressing just wastes CPU; the client decides per file. Option C is wrong because you must compress before encrypting.

</details>

**13. An interviewer asks: "An allowed user posts the download link publicly. What limits the damage?"**

- A) The SharedFiles table blocks anyone not on it from using the URL
- B) Short-lived signed URLs (about 5 minutes), optionally tied to an IP or auth cookie
- C) S3 server-side encryption makes the bytes unreadable to outsiders
- D) HTTPS prevents others from opening the link

<details><summary>Answer</summary>

**B.** Signed URLs are bearer tokens, so short expiry plus IP or cookie binding limits sharing. SharedFiles (A) is only checked before the URL is issued, not when the URL is used.

</details>

**14. Why is `since=timestamp` risky for the changes endpoint, and what is safer?**

- A) Server clocks drift, so events can be skipped or repeated; a per-user increasing cursor is safer
- B) Timestamps are too large to send in a query string; use the fileId instead
- C) Timestamps leak user location; use a random token instead
- D) Timestamps force strong consistency; use polling only instead

<details><summary>Answer</summary>

**A.** A sequence-number cursor from the metadata store or change log doesn't depend on clocks. B, C and D aren't the problem described.

</details>

**15. At senior level (E5), what does the interviewer mainly expect?**

- A) Mostly breadth, reaching presigned URLs only with heavy hints
- B) Deep knowledge of Magic Pocket and the Nucleus sync engine
- C) A quick high-level design, then a proactive deep dive on large file uploads with clear trade-offs
- D) Going deep on every topic and steering the interview as a peer

<details><summary>Answer</summary>

**C.** Seniors move fast through the basics and go deep on multipart, resume and verification. A describes mid-level and D describes staff+; Magic Pocket (B) is just trivia.

</details>

<!-- QUIZ-END -->
