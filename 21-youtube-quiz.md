# Design YouTube: Quiz & Flashcards

> Test yourself on [21-youtube-detailed.md](21-youtube-detailed.md). Click each item to reveal the answer.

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
