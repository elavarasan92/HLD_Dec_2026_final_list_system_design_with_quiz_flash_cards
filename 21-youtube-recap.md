# Design YouTube: Quick Recap

> A 5-minute refresher. Full walkthrough: [21-youtube-detailed.md](21-youtube-detailed.md). Based on [Hello Interview](https://www.hellointerview.com/learn/system-design/problem-breakdowns/youtube) ([video](https://youtu.be/IUrQ5_g3XKs)).

## The story in 30 seconds

The uploader sends only the **metadata** to our Video Service, which saves it in **Cassandra** and hands back a **presigned URL**. The client uploads the video **straight to S3** in chunks (**multipart upload**), tracking each chunk so it can **resume**. When the upload completes, S3 fires an event that starts a **processing DAG**: split the video into short segments, **transcode** each one into several formats in parallel, then build **manifest files**. To watch, the player fetches the metadata, reads the manifest, and pulls segments from a **CDN**, switching quality as the network changes (**adaptive bitrate streaming**). A cache in front of the DB handles hot videos.

## Requirements

**Functional.** Users should be able to:

1. Upload videos.
2. Watch (stream) videos.

*Out of scope:* view counts, search, comments, recommendations, channels, subscriptions.

**Non-functional.** The system should:

1. Be highly available (availability over consistency).
2. Support very large videos, tens of GB.
3. Stream with low latency, even on poor connections.
4. Scale to ~1M uploads and ~100M views a day.
5. Support resumable uploads.

*Out of scope:* content moderation, bot protection, monitoring.

## Numbers worth remembering

- **1M uploads a day** is about **365M metadata rows a year**. That's why we pick a database that partitions easily.
- **100M views a day** against 1M uploads: reads win about **100 to 1**. Caching and a CDN do most of the work.
- A **10 GB** video takes **13+ minutes** to download on 100 Mbps. That's why we stream segments instead.
- Upload chunks are about **5–10 MB**. Video segments are **a few seconds** long.

## Video terms in one line

- **Codec**: how video is compressed (H.264, VP9, AV1).
- **Container**: how it's packaged in a file (MP4, WebM).
- **Bitrate**: bits per second the video needs to play.
- **Manifest**: an index file. The primary one lists the versions, each media one lists that version's segments.
- **Transcoding**: converting video from one encoding to another.

## Entities and API

**User**, **Video**, **VideoMetadata**.

```text
POST /presigned_url        { VideoMetadata }   -> presigned URL
GET  /videos/{videoId}                         -> VideoMetadata
PATCH /videos/{id}/chunks  { part, ETag }      -> chunk status
```

The first sketch was `POST /upload` with the video in the body, and `GET /videos/{id}` returning the video. Both change once we send bytes straight to and from S3.

## High-level design, step by step

1. **Upload.** Client calls `POST /presigned_url`. The Video Service saves the metadata and returns a presigned URL. The client uploads directly to S3.
   - *Bad:* store the raw file only. Many devices can't play it.
   - *Good:* S3 event triggers a Video Processing Service that converts it into several formats. But each format is one big file.
   - *Great:* split into **segments** first, then convert every segment into every format.
2. **Watch.** `GET /videos/{id}` returns metadata with the URLs.
   - *Bad:* download the whole file, then play. Slow, and a network blip loses everything.
   - *Good:* fetch segments one by one in a fixed format. Buffers when the network gets worse.
   - *Great:* **adaptive bitrate streaming**. Read the manifest, then pick the quality of each next segment based on current network speed.

## Final design

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    GW["API Gateway<br/>& Load Balancer<br/>- Routing<br/>- Authentication<br/>- Rate Limiting"]
    VS["Video Service"]
    CACHE[("Video<br/>Metadata<br/>Cache")]
    MDB[("Video Metadata DB<br/>Cassandra<br/>VideoMetadata")]
    CDN["CDN"]
    S3[("S3<br/>Store<br/>- DAG temp files<br/>- Video segments<br/>- Manifest files")]
    UM["Upload Monitor (Lambda)"]
    VPS["Video Processing Service<br/>- Video Splitter<br/>- Transcoding<br/>- Audio Processing<br/>- Transcript Generation<br/>- Build + store manifest files<br/>- Mark video upload as done"]
    C -->|"POST /presigned_url<br/>GET /video"| GW
    GW -->|"getPresignedURL()"| VS
    VS -->|"Store Video Metadata"| MDB
    VS -->|"Get Video Metadata"| CACHE
    CACHE --> MDB
    C -->|"Upload directly via presigned URL"| S3
    C -->|"Get video manifest / segments"| CDN
    CDN -->|"Cache frequently accessed files"| S3
    S3 -->|"S3 event notification"| UM
    UM -->|"Store chunk data"| MDB
    S3 -->|"S3 event notification"| VPS
    VPS -->|"Store S3 URLs for<br/>manifest files"| MDB
```

## Deep dives

**1. Processing video for adaptive bitrate streaming.**
Output: segments in every format, plus a primary manifest and one media manifest per format, all in S3. Steps: split with ffmpeg, transcode each segment (plus audio and transcript) in parallel, build manifests, mark done. That's a **DAG**. Transcoding is the CPU-heavy part, so spread it across many workers. Run it with an orchestrator like **Temporal**. Workers pass **S3 URLs**, not files.

**2. Resumable uploads.**
Client splits the file into 5–10 MB chunks with a fingerprint each. VideoMetadata stores a `chunks` list, all *NotUploaded* at first. Each part uploaded to S3 returns an ETag. The client reports it, and the backend verifies and marks the chunk *Uploaded*. `CompleteMultipartUpload` fires one S3 event that starts processing. To resume, fetch the metadata and skip chunks already done. AWS multipart upload does most of this for you.

**3. Scaling to 1M uploads and 100M views a day.**
- Video Service is stateless, so just add instances.
- Cassandra partitioned by `videoId` scales out, but a viral video makes a **hot** node. Fix: more replicas plus an **LRU metadata cache**, also partitioned by `videoId`.
- Processing has an internal queue for bursts and scales workers on queue length.
- S3 is in one region, so far-away viewers buffer. Fix: a **CDN** caching both segments and manifests.

## Things worth saying out loud

- "Big files never go through our servers. The client uploads straight to S3 with a presigned URL."
- "We split into segments first, then transcode each one, so the player can fetch small pieces in any format."
- "The manifest is the index. It's what lets the player switch quality mid-video."
- "Once segments are split, the work has no dependencies, so it's a DAG we can run in parallel."
- "We only look up one video at a time, so partitioning by `videoId` is all we need."
- "Reads outnumber writes by about 100 to 1, so a cache and a CDN carry most of the load."
- *(extra)* "Each processing step writes to a predictable S3 key, so retries are safe."

## Quick follow-up answers *(extra)*

| Question | Short answer |
|---|---|
| Faster uploads? | Client splits into segments while uploading, and the backend starts processing early |
| Resume watching? | Store a playback position per user per video in a key-value store |
| View counts? | Stream view events and count in batches. Approximate if exact isn't needed |
| Worker crashes mid-transcode? | The orchestrator retries it, and idempotent S3 keys make that safe |
| Private videos? | Private bucket, signed CDN URLs or cookies that expire |
| HLS or DASH? | Both are ABR protocols. HLS uses `.m3u8`, DASH uses `.mpd` |

## What's expected at each level

- **Mid-level:** a working upload and playback design, multipart upload, direct-to-S3, segment-based streaming, and some clarity on one deep dive.
- **Senior:** a fast high-level design, then depth on video processing and resumable uploads, including how the pipeline produces segments and manifests for ABR.
- **Staff+:** depth on all of it, clear trade-offs, and possibly steering into a topic of their choice as a peer.

## Red flags

Uploading through your own API servers. Storing only the original file. One big file per format. Downloading the whole video before playing. No manifests. Transcoding in sequence on one box. No resumable upload. No CDN and no cache for hot videos.

<!-- QUIZ-START -->

---

## Quiz & Flashcards <a id="quiz-and-flashcards"></a>

> Also available as a separate file: [21-youtube-quiz.md](21-youtube-quiz.md). All topics together: [00-all-topics-quiz.md](00-all-topics-quiz.md). Click each item to reveal the answer.

### Flashcards

<details><summary><b>1.</b> What are the two core functional requirements for YouTube in this design?</summary>

Users can upload videos, and users can watch (stream) videos. Search, comments, recommendations, view counts, channels and subscriptions are out of scope.

</details>

<details><summary><b>2.</b> What are the five core non-functional requirements?</summary>

High availability (over consistency), support for very large videos (tens of GB), low-latency streaming even on poor connections, scale to ~1M uploads and ~100M views a day, and resumable uploads.

</details>

<details><summary><b>3.</b> Why is availability preferred over consistency here?</summary>

If a new video shows up a few seconds late for some viewers, nobody minds. Staying up and serving videos matters more than everyone seeing the exact same state at once.

</details>

<details><summary><b>4.</b> Roughly how many uploads and views per second do 1M uploads and 100M views a day mean?</summary>

About 12 uploads per second and about 1,200 views per second on average. Reads outnumber writes roughly 100 to 1.

</details>

<details><summary><b>5.</b> What is the difference between a codec and a container?</summary>

The codec (H.264, VP9, AV1) decides how the video is compressed. The container (MP4, WebM) decides how video, audio and metadata are packaged into one file.

</details>

<details><summary><b>6.</b> What is the difference between a primary manifest and a media manifest?</summary>

The primary manifest lists every available version of the video, like 1080p, 720p and 480p. Each version has a media manifest that lists the URLs of its short segments.

</details>

<details><summary><b>7.</b> What are the three core entities?</summary>

User, Video (the actual video data), and VideoMetadata (uploader, name, description, status, chunks, and links to where the video files live).

</details>

<details><summary><b>8.</b> What is a presigned URL and why do we use it?</summary>

It is a temporary, signed link that lets the client write one specific object to S3 without AWS credentials. It keeps gigabyte uploads off our own API servers.

</details>

<details><summary><b>9.</b> Why is `videoId` the partition key for the metadata DB?</summary>

We only ever look up one video at a time, so point lookups by `videoId` are the only access pattern. Partitioning by it also spreads videos evenly across nodes.

</details>

<details><summary><b>10.</b> What does `GET /videos/{videoId}` return in the final design?</summary>

Only the VideoMetadata, which contains the manifest URL. The video bytes themselves come from S3 through the CDN.

</details>

<details><summary><b>11.</b> What is adaptive bitrate streaming (ABR)?</summary>

The player switches quality segment by segment based on current network speed. It needs segments stored in several formats and a manifest that lists them.

</details>

<details><summary><b>12.</b> What triggers the Video Processing Service to start?</summary>

An S3 event notification. With multipart upload, S3 fires one `ObjectCreated:CompleteMultipartUpload` event when the client calls CompleteMultipartUpload.

</details>

<details><summary><b>13.</b> What are the steps of the processing pipeline, in order?</summary>

Split the original into segments (e.g. with ffmpeg), transcode each segment into every format in parallel along with audio and transcript work, build the manifests, then mark the upload as done.

</details>

<details><summary><b>14.</b> Why is the processing pipeline called a DAG?</summary>

Work fans out after splitting, every segment is processed independently, then it fans back in to build manifests, with no loops. That is a directed acyclic graph.

</details>

<details><summary><b>15.</b> Which pipeline step is the most expensive, and what does that imply?</summary>

Transcoding, because it is CPU-heavy. We want as many machines and cores as possible working on segments in parallel.

</details>

<details><summary><b>16.</b> Why do workers pass S3 URLs instead of files?</summary>

Intermediate files like segments and audio tracks are large. Storing them in S3 and passing URLs avoids moving big files between workers directly.

</details>

<details><summary><b>17.</b> How does the system know which chunks of an upload are already done?</summary>

VideoMetadata has a `chunks` list with a fingerprint and status per chunk. The client reports each part's ETag from S3, the backend verifies it and marks the chunk Uploaded.

</details>

<details><summary><b>18.</b> Why can't the Upload Monitor alone track per-chunk progress from S3 events?</summary>

S3 doesn't send an event for each individual part of a multipart upload, only one when the whole object is complete. Per-chunk progress comes from the client reporting ETags.

</details>

<details><summary><b>19.</b> What two fixes come out of the scaling deep dive?</summary>

An LRU metadata cache (partitioned by `videoId`) plus more Cassandra replicas for hot videos, and a CDN in front of S3 caching segments and manifests for distant viewers.

</details>

<details><summary><b>20.</b> Why must processing steps write to predictable S3 keys?</summary>

The orchestrator retries failed tasks. A predictable key like `videoId/720p/seg_0042.ts` makes a retry overwrite the same file, so steps are idempotent.

</details>

### Quiz

**1. Where should the client send the raw video bytes during upload?**

- A) To the Video Service, which streams them to S3
- B) Directly to S3 using a presigned URL
- C) To the API Gateway, which buffers them in memory
- D) To the Cassandra metadata DB as a blob

<details><summary>Answer</summary>

**B.** Big files should never go through our own servers; the client uploads straight to S3 with a presigned URL. Routing through the Video Service (A) wastes bandwidth and server capacity on gigabytes of data.

</details>

**2. In the "what do we store" options, why is "convert the video into several formats, one file each" only a good (not great) solution?**

- A) It doesn't support enough devices
- B) S3 can't store more than one file per video
- C) It requires a relational database
- D) Each format is one big file, so the player can't fetch small parts

<details><summary>Answer</summary>

**D.** Good streaming needs small pieces, and one big file per format gives the player no clean way to fetch part of it. Device support (A) is actually what this option fixes compared to storing the raw file.

</details>

**3. What is the great solution for what to store after upload?**

- A) Split into short segments first, then convert each segment into every format
- B) Convert into every format first, then compress the files
- C) Keep the raw upload and transcode on demand when a viewer requests it
- D) Store only the highest quality version and let the player downscale

<details><summary>Answer</summary>

**A.** Splitting first and converting each segment lets the player fetch small pieces in whichever format suits it at that moment. Keeping one high-quality version (D) forces slow connections to download huge segments and buffer.

</details>

**4. A 10 GB video on a 100 Mbps connection takes over 13 minutes to download. Which watch option does this number argue against?**

- A) Adaptive bitrate streaming
- B) Fetching segments one at a time in a fixed format
- C) Downloading the whole file, then playing
- D) Serving segments from a CDN

<details><summary>Answer</summary>

**C.** Download-then-play makes the user wait for the whole file and a network blip near the end loses all progress. Fixed-format segments (B) start playing within seconds, so the number doesn't argue against it.

</details>

**5. A user starts watching at 1080p with fixed-format segment streaming, then walks into a lift and the video buffers. Which change fixes this?**

- A) Adaptive bitrate streaming, switching to lower-quality segments when the network slows
- B) Making segments longer so fewer requests are needed
- C) Downloading the whole file in advance
- D) Raising Cassandra's replication factor

<details><summary>Answer</summary>

**A.** ABR lets the player switch quality segment by segment based on current network speed. Cassandra replication (D) helps hot metadata reads, not segment download speed.

</details>

**6. The interviewer asks, "Why not just download the file in 5 MB byte-range chunks instead of real segments?" What is the best answer?**

- A) Byte ranges are not supported by HTTP
- B) S3 charges more for byte-range requests
- C) 5 MB chunks are too small for a CDN to cache
- D) Many formats aren't playable from an arbitrary byte range, while real segments each play on their own

<details><summary>Answer</summary>

**D.** Only some formats happen to be playable from any byte range; real segments starting on keyframes are independently playable and lead naturally to ABR. HTTP does support byte ranges (A), so that's not the reason.

</details>

**7. Which database does the design pick for VideoMetadata, and why?**

- A) PostgreSQL, because we need ACID transactions per video
- B) Cassandra, because it partitions horizontally, is highly available, and we only do point lookups by `videoId`
- C) Redis, because metadata must live in memory only
- D) S3, because metadata is just another file

<details><summary>Answer</summary>

**B.** About 365M rows a year with single-key reads and availability over consistency fits Cassandra well. ACID per entity (A) is the Ticketmaster reason for a sharded relational DB, which this problem doesn't need (though sharded PostgreSQL could also work).

</details>

**8. What happens right after the original video is split into segments in the processing DAG?**

- A) Manifests are built
- B) The video is marked as done
- C) Transcoding, audio processing and transcript generation run in parallel
- D) The client is asked to upload again

<details><summary>Answer</summary>

**C.** After splitting, every segment is independent, so transcoding and other work fan out across workers in parallel. Manifests (A) can only be built after that work fans back in.

</details>

**9. The interviewer asks how you would run the processing DAG reliably. What do you propose?**

- A) A cron job on one large machine that runs each step in sequence
- B) Have the client run ffmpeg and upload finished segments
- C) Put all steps in the Video Service request handler
- D) Use an orchestrator like Temporal that schedules tasks to workers and retries failures

<details><summary>Answer</summary>

**D.** An orchestrator builds the task graph, hands work to workers at the right time and retries failures. Running steps in sequence on one machine (A) is a listed common mistake because transcoding should run in parallel.

</details>

**10. A transcoding worker crashes halfway through a segment. What happens in the design?**

- A) The orchestrator retries the task on another worker, and the predictable S3 key means the retry just overwrites partial output
- B) The whole upload is lost and the user must upload again
- C) The video is marked READY with that segment missing
- D) The CDN fills in the missing segment from another video

<details><summary>Answer</summary>

**A.** Idempotent steps writing to fixed keys make retries safe, and the video stays PROCESSING until the DAG finishes. Losing the whole upload (B) doesn't happen because the original stays in S3.

</details>

**11. For resumable uploads, roughly what chunk size does the client split the file into?**

- A) A few seconds of video each
- B) About 1 KB each
- C) About 5–10 MB each
- D) About 1 GB each

<details><summary>Answer</summary>

**C.** Upload chunks are about 5–10 MB with a fingerprint each. "A few seconds" (A) describes playback segments produced by the pipeline, not upload chunks.

</details>

**12. An upload drops at 80%. How does the client resume?**

- A) It restarts from zero, since S3 discards partial multipart uploads immediately
- B) It fetches VideoMetadata, sees which chunks are marked Uploaded, and sends only the rest
- C) It asks the CDN for the parts it already sent
- D) It waits for the Upload Monitor to re-upload the missing parts

<details><summary>Answer</summary>

**B.** The `chunks` list records which parts are done, so the client skips them. S3 keeps uploaded parts until completion or cleanup (A is wrong), and S3's `ListParts` can even serve as a backup source of truth.

</details>

**13. One viral video's metadata row is overloading a few Cassandra nodes. What is the main fix?**

- A) Put a distributed LRU cache, partitioned by `videoId`, in front of the DB and raise replication
- B) Repartition the DB by uploader id
- C) Move metadata into S3
- D) Add more Video Service instances

<details><summary>Answer</summary>

**A.** The cache serves popular videos from memory and extra replicas let several nodes serve the hot row. Adding Video Service instances (D) helps the stateless tier but does nothing for the hot DB partition.

</details>

**14. Viewers far from the S3 region see slow starts and buffering. What should the CDN cache?**

- A) Only the VideoMetadata rows
- B) Only the original uploaded file
- C) Only the primary manifest
- D) Both segments and manifests

<details><summary>Answer</summary>

**D.** If segments and manifests are both in the CDN, playback never touches our backend after the first metadata call. Caching only the manifest (C) still forces every segment fetch back to the distant S3 region.

</details>

**15. Which balance of breadth and depth is expected from a Senior (E5) candidate?**

- A) About 80% breadth, 20% depth, with the interviewer driving the deep dives
- B) About 20% breadth, 80% depth, skipping the high-level design
- C) About 60% breadth, 40% depth, moving fast to go deep on video processing and resumable uploads
- D) About 40% breadth, 60% depth, steering the discussion as a peer

<details><summary>Answer</summary>

**C.** Seniors move quickly through the high-level design to spend time on the pipeline and multipart upload. Option D describes Staff+, and A describes Mid-level.

</details>

<!-- QUIZ-END -->
