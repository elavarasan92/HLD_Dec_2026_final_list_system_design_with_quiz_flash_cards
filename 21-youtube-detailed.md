# Design YouTube

> Based on the [Hello Interview YouTube breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/youtube) and the [video walkthrough](https://youtu.be/IUrQ5_g3XKs). Short version: [21-youtube-recap.md](21-youtube-recap.md).
>
> Sections marked *(extra)* go beyond the original breakdown. They cover follow-up questions interviewers like to ask and a few production details. Treat them as bonus material.

**Difficulty:** Medium

---

## Understanding the Problem

**What is YouTube?** YouTube is a video-sharing site. People upload videos, and other people watch them. It's one of the most visited websites in the world.

If you've done the Dropbox problem, a lot of this will feel familiar. Uploading a huge video is just uploading a huge file. The new part is what happens after the upload, and how we stream it back out.

### Functional Requirements

YouTube has a lot of features, so it's worth a quick back-and-forth with the interviewer to agree on which part they care about. Usually it's the video part: getting videos in and getting them out.

**Core requirements**

1. Users should be able to upload videos.
2. Users should be able to watch (stream) videos.

**Below the line (out of scope)**

- Seeing information about a video, like view counts.
- Searching for videos.
- Commenting on videos.
- Recommended videos.
- Creating and managing a channel.
- Subscribing to channels.

### Non-Functional Requirements

With only two functional requirements, the non-functional ones carry most of the weight. "Upload" and "watch" sound simple. These requirements are what make them hard, so spend a minute getting them right.

**Core requirements**

1. The system should be **highly available**. We prefer availability over consistency. If a new video shows up a few seconds late for some viewers, nobody minds.
2. The system should support uploading and streaming **large videos**, up to tens of gigabytes.
3. The system should provide **low-latency streaming**, even on slow or unstable connections.
4. The system should **scale** to about **1M uploads a day** and **100M views a day**.
5. The system should support **resumable uploads**. If the connection drops at 80%, we shouldn't start again from zero.

**Below the line (out of scope)**

- Blocking harmful or illegal content.
- Stopping bots and fake accounts from uploading or watching.
- Monitoring and alerting.

*(extra)* Good clarifying questions to ask up front:

- Do we need live streaming? Assume no, only pre-recorded videos.
- How fast should a video be watchable after upload? A few minutes of processing is fine.
- Which devices? All of them: phones, browsers, smart TVs. That's what forces us to store several formats.

### Back-of-the-envelope numbers *(extra)*

You don't need to be precise. The point is to see where the pressure is.

- **1M uploads a day** is only about **12 uploads per second**. But each one could be gigabytes, so it's a bandwidth and processing problem, not a request-count problem.
- **100M views a day** is about **1,200 views per second** on average, with much higher peaks. Reads outnumber writes about 100 to 1.
- **1M new metadata rows a day** is about **365M rows a year**. That's too many for one comfortable database node, so we want something that partitions easily.
- If the average upload is around 500 MB and we keep several formats, we're adding **petabytes of storage a year**. Only a blob store like S3 makes sense for that.

So the shape is clear: a modest number of very heavy uploads that need expensive processing, and a huge number of reads that need to be fast and close to the viewer.

---

## The Set Up

### Video basics you should know

You don't need to be a video expert, but four terms come up again and again. Know them in one line each.

- **Codec**: the algorithm that compresses and decompresses video (H.264, H.265, VP9, AV1). Codecs trade off speed, device support, file size and quality.
- **Container**: the file format that wraps the video, audio and metadata together (MP4, WebM). The codec decides *how* it's compressed. The container decides *how it's packaged*. Not every device supports every container.
- **Bitrate**: how many bits per second the video needs, usually in kbps or Mbps. Higher resolution and frame rate means a higher bitrate, which means more data to send.
- **Manifest file**: a small text file that lists the pieces of a video. There are two kinds. The **primary manifest** lists every available version (for example 1080p, 720p, 480p). Each version has a **media manifest** that lists the URLs of its short segments, a few seconds each. The player uses these as an index.

In this doc, a **video format** just means one codec plus container combination.

### Planning the Approach

Same plan as any product question. Build the design one functional requirement at a time. Once both work, use the non-functional requirements to pick the deep dives.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| Core entities | ~2 min |
| API | ~5 min |
| High-level design | ~10–15 min |
| Deep dives | ~10–15 min |

### Core Entities

A short list is enough for now. We'll add fields as the design needs them.

1. **User**: anyone using the system, either uploading or watching.
2. **Video**: the actual video data that gets uploaded and watched.
3. **VideoMetadata**: everything we know about a video: who uploaded it, its name and description, and links to where the video files live. We'll fill in the details during the design.

#### Data model *(extra)*

If the interviewer wants columns, this is a reasonable starting point. It's where the design ends up after the deep dives:

```text
video_metadata (
  video_id        PARTITION KEY,
  uploader_id,
  name,
  description,
  status          UPLOADING | PROCESSING | READY | FAILED,
  chunks          list of { fingerprint, status: NOT_UPLOADED | UPLOADED },
  manifest_url    S3 / CDN URL of the primary manifest,
  created_at
)
```

A few details that pay off later:

- `video_id` is the partition key because we only ever look up one video at a time.
- `chunks` is what makes resumable uploads work (Deep Dive 2).
- `status` lets the watch page show "processing" until the pipeline finishes.

### API

We'll start simple and change it as the design evolves. It's worth telling the interviewer that up front: "I'll sketch simple APIs now and may come back to them."

**Upload a video.** The obvious first version sends the video and its metadata together.

```text
POST /upload
Body: { Video, VideoMetadata }
```

**Watch a video.** The obvious first version returns the video and its metadata.

```text
GET /videos/{videoId} -> Video & VideoMetadata
```

Both of these change quite a bit in the high-level design. Pushing gigabytes through our own API servers is a bad idea, and so is returning a whole video in one response.

*(extra)* As always, the uploader's id comes from the session or JWT, not from the request body.

---

## High-Level Design

### 1) Users can upload videos

When a video comes in, we have three questions to answer:

1. Where does the **metadata** go (name, description and so on)?
2. Where does the **video data** go (frames and audio)?
3. **What** video data do we actually store?

**Metadata.** At about 1M uploads a day we'll have roughly 365M rows a year. We want a database that partitions horizontally without fuss, like **Cassandra**. It's highly available and lets us choose the partition key. We'll partition by `videoId`, because we only ever fetch one video at a time. We never need "all videos by X" in this design.

Not every system needs careful partitioning. Ticketmaster, for example, needs ACID transactions per event, so it shards a relational database by event id. Here we only do point lookups by `videoId`, so almost any key-value style store works.

**Video data.** This is the Dropbox pattern. Big files should never go through our own servers. Instead, the client uploads **directly to S3** using a **presigned URL**. A presigned URL is a temporary, signed link that lets the client write one specific object to S3 without having AWS credentials. For big files we use **multipart upload**: the file is sent as many separate parts that S3 stitches back together at the end.

That changes our API. Instead of uploading the video to us, the client asks us for a presigned URL and only sends the metadata:

```text
POST /presigned_url -> presigned URL
Body: { VideoMetadata }
```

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
    S3[("S3")]
    subgraph MDB["Video Metadata DB"]
        VM["VideoMetadata<br/>- videoId<br/>- uploaderId<br/>- name<br/>- description<br/>- S3 URLs<br/>..."]
    end
    C -->|"POST /presigned_url"| GW
    GW -->|"getPresignedURL()"| VS
    VS -->|"Store Video Metadata"| MDB
    C -->|"Upload directly via presigned URL"| S3
```

How it works:

1. The client calls `POST /presigned_url` with the video's metadata.
2. The API Gateway authenticates and rate-limits the request, then sends it to the Video Service.
3. The Video Service saves a VideoMetadata row in the database.
4. It creates a presigned URL for S3 and returns it.
5. The client uploads the file straight to S3 using that URL.

Now the third question: **what do we store?** This is where it gets interesting.

#### Bad solution: store the raw video as uploaded

**Approach.** Keep exactly the file the user gave us. No processing at all.

**Challenges.** This doesn't work in practice. Different devices need different formats to play a video. A file recorded on one phone may not play on a smart TV or in a particular browser. We have to convert it.

#### Good solution: convert the video into several formats

**Approach.** After the upload finishes, S3 sends an **event notification** to a new **Video Processing Service**. That service converts the original into several formats so every device has something it can play. It writes each format back to S3 as its own file and saves those URLs on the VideoMetadata row.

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
    S3[("S3")]
    VPS["Video Processing Service"]
    subgraph MDB["Video Metadata DB"]
        VM["VideoMetadata<br/>- videoId<br/>- uploaderId<br/>- name<br/>- description<br/>- S3 URLs<br/>..."]
    end
    C -->|"POST /presigned_url"| GW
    GW -->|"getPresignedURL()"| VS
    VS -->|"Store Video Metadata"| MDB
    C -->|"Upload directly via presigned URL"| S3
    S3 -->|"S3 event notification"| VPS
    VPS -->|"Store different video formats"| S3
    VPS -->|"Store S3 URLs for each format"| MDB
```

**Challenges.** Each format is still one big file. The player has no clean way to fetch just a *part* of the video, and as we'll see in the next section, fetching small parts is exactly what good streaming needs.

#### Great solution: split into segments, then convert each segment

**Approach.** First split the video into short **segments**, each a few seconds long and playable on its own. Then convert every segment into every format. This is strictly better than the previous option, because the player can now fetch small pieces in whichever format suits it at that moment.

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
    S3[("S3")]
    VPS["Video Processing Service<br/>Pipeline that:<br/>1. Splits up a video<br/>2. Converts each segment<br/>into various formats"]
    subgraph MDB["Video Metadata DB"]
        VM["VideoMetadata<br/>- videoId<br/>- uploaderId<br/>- name<br/>- description<br/>- S3 URLs<br/>..."]
    end
    C -->|"POST /presigned_url"| GW
    GW -->|"getPresignedURL()"| VS
    VS -->|"Store Video Metadata"| MDB
    C -->|"Upload directly via presigned URL"| S3
    S3 -->|"S3 event notification"| VPS
    VPS -->|"Store different video<br/>formatted segments"| S3
    VPS -->|"Store S3 URLs for each<br/>formatted segment"| MDB
```

**Challenges.** The processing service becomes a **pipeline**: split first, then convert each piece. We also need a sensible way to keep track of thousands of segment files so the player can find them later. That's a deep dive of its own.

### 2) Users can watch videos

When someone opens a video, the client first fetches its VideoMetadata. Since the actual video lives in S3, `GET /videos/{videoId}` now only returns the **metadata**, which contains the URLs the player needs.

```text
GET /videos/{videoId} -> VideoMetadata
```

How should the player get the video itself?

#### Bad solution: download the whole file, then play

**Approach.** The client downloads the full video from S3 and plays it once it's done. Strictly speaking this isn't streaming, it's download and play.

**Challenges.** Two big problems:

1. **The wait.** A 10 GB video takes over 13 minutes to download on a 100 Mbps connection. Nobody will wait that long.
2. **Fragility.** It's one long HTTP request. If the network blips near the end, we lose all that progress and start over.

This doesn't work for a video service.

#### Good solution: download segments one at a time

**Approach.** Since we stored the video as segments, the client can fetch them one by one. It picks a format based on the device, bandwidth and user settings (say, 1080p if the user asked for HD). It downloads the first segment, starts playing within seconds, and keeps fetching the next segments in the background.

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
    S3[("S3")]
    VPS["Video Processing Service<br/>Pipeline that:<br/>1. Splits up a video<br/>2. Converts each segment<br/>into various formats"]
    subgraph MDB["Video Metadata DB"]
        VM["VideoMetadata<br/>- videoId<br/>- uploaderId<br/>- name<br/>- description<br/>- S3 URLs<br/>..."]
    end
    C -->|"POST /presigned_url<br/>GET /video"| GW
    GW -->|"getPresignedURL()"| VS
    VS -->|"Store Video Metadata"| MDB
    VS -->|"Get Video Metadata"| MDB
    C -->|"Upload directly via presigned URL"| S3
    S3 -->|"Download segments"| C
    S3 -->|"S3 event notification"| VPS
    VPS -->|"Store different video<br/>formatted segments"| S3
    VPS -->|"Store S3 URLs for each<br/>formatted segment"| MDB
```

**Challenges.** The format is fixed for the whole video. If the user starts on 1080p and then walks into a lift, 1080p segments arrive too slowly and the video buffers.

> **Why not just download the file in 5 MB chunks?** Some formats happen to be playable from any byte range, but many aren't. Splitting into real, playable segments makes it obvious to the interviewer that each piece can be played on its own, and it gets us most of the way to the great solution.

#### Great solution: adaptive bitrate streaming

**Approach.** **Adaptive bitrate streaming** (ABR) means the player switches quality segment by segment, depending on how fast the network is right now. For that it needs two things we've already set up: segments stored in several formats, and a **manifest** that lists them all. The processing pipeline writes the manifests to S3 during upload.

The player does this:

1. Fetch the VideoMetadata. It holds the URL of the primary manifest in S3.
2. Download the primary manifest.
3. Pick a format based on network speed and user settings. Look up the first segment's URL in that format's media manifest and download it.
4. Play that segment while downloading the next ones.
5. Keep measuring. If the network slows down, switch to smaller, lower-resolution segments so playback doesn't stall. If it speeds up, switch back up.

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
    S3[("S3")]
    VPS["Video Processing Service<br/>Pipeline that:<br/>1. Splits up a video<br/>2. Converts each segment<br/>into various formats"]
    subgraph MDB["Video Metadata DB"]
        VM["VideoMetadata<br/>- videoId<br/>- uploaderId<br/>- name<br/>- description<br/>- S3 URLs<br/>..."]
    end
    C -->|"POST /presigned_url<br/>GET /video"| GW
    GW -->|"getPresignedURL()"| VS
    VS -->|"Store Video Metadata"| MDB
    VS -->|"Get Video Metadata"| MDB
    C -->|"Upload directly via presigned URL"| S3
    S3 -->|"Download segments<br/>(adaptive bitrate streaming)"| C
    S3 -->|"S3 event notification"| VPS
    VPS -->|"Store different video<br/>formatted segments"| S3
    VPS -->|"Store S3 URLs for each<br/>formatted segment"| MDB
```

**Challenges.** It's the most complex option, and the client does real work. That's not a bad thing, but it depends on all the earlier choices: splitting into segments, storing several formats, and building manifests.

*(extra)* The two common ABR protocols are **HLS** (Apple, `.m3u8` manifests) and **MPEG-DASH** (`.mpd` manifests). A tiny HLS primary manifest looks like this:

```text
#EXTM3U
#EXT-X-STREAM-INF:BANDWIDTH=5000000,RESOLUTION=1920x1080
1080p/index.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=2500000,RESOLUTION=1280x720
720p/index.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=800000,RESOLUTION=640x360
360p/index.m3u8
```

At this point both requirements work. But we haven't said how the pipeline actually runs, how uploads resume, or how we serve 100M views a day. That's what the deep dives are for.

---

## Potential Deep Dives

### 1) How do we process a video to support adaptive bitrate streaming?

Smooth playback depends on this. The pipeline takes the original upload and produces two outputs, both in S3:

1. **Segment files** in every format (codec and container combination).
2. **Manifest files**: one primary manifest plus one media manifest per format, each pointing at its segment files.

The steps, in order:

1. **Split** the original into segments with a tool like **ffmpeg**.
2. **Transcode** each segment, meaning convert it from one encoding to another, once per output format. Alongside that, handle the audio and generate a transcript.
3. **Build the manifests** that reference all those segments.
4. **Mark the upload as done** so the video becomes watchable.

Look at the dependencies. Splitting has to happen first. After that, every segment is independent, so all the transcoding, audio processing and transcript work can run in parallel on different machines. Then everything comes back together to build the manifests. Work that fans out and fans back in, with no loops, is a **DAG** (directed acyclic graph).

Transcoding is by far the most expensive step. It's CPU-heavy, so we want as many machines and cores working on it at once as we can get.

To run the DAG, use an existing **orchestrator** like **Temporal**. It builds the graph of tasks, hands work to workers at the right time, and retries anything that fails. Temporal has explicit support for media-processing workflows like this.

Workers shouldn't pass big files to each other directly. Every intermediate file (segments, audio tracks and so on) goes to S3, and workers pass around **URLs** instead.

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
    S3[("S3<br/>Store<br/>- DAG temp files<br/>- Video segments<br/>- Manifest files")]
    subgraph VPS["Video Processing Service"]
        SPLIT["Video Splitter"]
        T1["Transcoding"]
        T2["Transcoding"]
        T3["Transcoding"]
        AUD["Audio<br/>Processing"]
        TR["Transcript<br/>Generation"]
        MORE["... and more"]
        MAN["Build + store<br/>manifest files"]
        DONE["Mark video<br/>upload as<br/>done"]
        SPLIT --> T1
        SPLIT --> T2
        SPLIT --> T3
        SPLIT --> AUD
        SPLIT --> TR
        SPLIT --> MORE
        T1 --> MAN
        T2 --> MAN
        T3 --> MAN
        AUD --> MAN
        TR --> MAN
        MORE --> MAN
        MAN --> DONE
    end
    subgraph MDB["Video Metadata DB"]
        VM["VideoMetadata<br/>- videoId<br/>- uploaderId<br/>- name<br/>- description<br/>- S3 URLs<br/>..."]
    end
    C -->|"POST /presigned_url<br/>GET /video"| GW
    GW -->|"getPresignedURL()"| VS
    VS -->|"Store Video Metadata"| MDB
    VS -->|"Get Video Metadata"| MDB
    C -->|"Upload directly via presigned URL"| S3
    S3 -->|"Download segments<br/>(adaptive bitrate streaming)"| C
    S3 -->|"S3 event notification"| SPLIT
    MAN -->|"Store S3 URLs for<br/>manifest files"| MDB
```

You don't need to draw every step or know exact ffmpeg flags. What matters is that you can say what goes in, what comes out, and why the work runs in parallel.

This design waits for the full upload before processing starts. Some services start earlier: the client splits the video into segments while uploading, and the backend starts processing the first pieces before the last ones arrive. That's faster but more complex, so we keep it as an optimisation (see follow-ups).

*(extra)* Two details interviewers like:

- **Idempotent steps.** Orchestrators retry failed tasks, so each step should write to a predictable S3 key (for example `videoId/720p/seg_0042.ts`). Running it twice just overwrites the same file.
- **Segment boundaries.** Segments must start on a keyframe so each one plays on its own. ffmpeg handles this when you split for HLS or DASH.

### 2) How do we support resumable uploads?

A 20 GB upload over home Wi-Fi will get interrupted sometimes. We need to remember how far it got. Note this is about the *original* upload, not the processed segments.

This overlaps heavily with the Dropbox large-file deep dive. In short:

1. The client splits the file into **chunks** of about 5–10 MB and computes a **fingerprint** (a hash) for each one.
2. VideoMetadata gets a new `chunks` field: a list of entries, each with a fingerprint and a status.
3. Before uploading, the client sends the chunk list to the backend, with every chunk marked **NotUploaded**.
4. The client uploads each chunk to S3 as one part of a multipart upload.
5. For each part, S3 returns the part number and an **ETag** (S3's checksum for that part). The client passes this to the backend, for example `PATCH /videos/{id}/chunks`. The backend checks it against S3 and marks that chunk **Uploaded**.
6. When every part is in, the client calls **CompleteMultipartUpload**. S3 then fires one object-level event (`ObjectCreated:CompleteMultipartUpload`), which kicks off processing.
7. If the upload stops, the client fetches the VideoMetadata, sees which chunks are already uploaded, and only sends the rest.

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
    S3[("S3<br/>Store<br/>- DAG temp files<br/>- Video segments<br/>- Manifest files")]
    UM["Upload Monitor (Lambda)"]
    VPS["Video Processing Service<br/>Video Splitter, Transcoding,<br/>Audio Processing, Transcript Generation,<br/>Build + store manifest files,<br/>Mark video upload as done"]
    subgraph MDB["Video Metadata DB"]
        VM["VideoMetadata<br/>- videoId<br/>- uploaderId<br/>- name<br/>- description<br/>- chunks<br/>- S3 URLs<br/>..."]
    end
    C -->|"POST /presigned_url<br/>GET /video"| GW
    GW -->|"getPresignedURL()"| VS
    VS -->|"Store Video Metadata"| MDB
    VS -->|"Get Video Metadata"| MDB
    C -->|"Upload directly via presigned URL"| S3
    S3 -->|"Download segments<br/>(adaptive bitrate streaming)"| C
    S3 -->|"S3 event notification"| UM
    UM -->|"Store chunk data"| MDB
    S3 -->|"S3 event notification"| VPS
    VPS -->|"Store S3 URLs for<br/>manifest files"| MDB
```

The whiteboard shows an **Upload Monitor** (a small Lambda function) that listens to S3 events and writes chunk progress to the metadata DB. One subtlety: S3 doesn't send an event for each individual part of a multipart upload, only one when the whole object is complete. So per-chunk progress really comes from the client reporting each ETag to the backend, as in step 5. The S3 event is what starts processing.

In practice, **AWS multipart upload** does most of this for you. Still, walking through the steps shows the interviewer you understand how big uploads really work.

*(extra)* S3 itself can tell you which parts it already has (`ListParts` for a given upload id). That makes a decent backup if our own chunk records ever drift. Also set a lifecycle rule to clean up multipart uploads that were abandoned, or you pay to store half-uploaded videos forever.

### 3) How do we scale to 1M uploads and 100M views a day?

Go through each component and ask how it scales and where it hurts.

- **Video Service.** Stateless. It hands out presigned URLs and looks up metadata by id. Put it behind a load balancer and add instances.
- **Video Metadata DB (Cassandra).** Scales out well thanks to leaderless replication and consistent hashing. Partitioning by `videoId` spreads videos evenly. **Problem:** one viral video always lands on the same nodes, which can become **hot**.
- **Video Processing Service.** Can grow to handle lots of uploads and spreads DAG tasks across workers. It almost certainly has an internal queue (not drawn) to absorb bursts of uploads. Queue length is a good signal for auto-scaling workers.
- **S3.** Handles huge traffic and file counts. A bucket lives in one region, copied across availability zones there. **Problem:** viewers far from that region get a slower start and more buffering.

Two fixes come out of this.

**Hot videos.** Raise Cassandra's replication so several nodes can serve the same popular row. More importantly, put a **cache** in front of the database for video metadata. A distributed cache, using LRU eviction (drop the least recently used entries first) and also partitioned by `videoId`, serves popular videos from memory and shields the database.

**Distant viewers.** Put a **CDN** in front of S3. A CDN is a network of servers spread around the world that keep copies of popular files near viewers. It should cache both segments *and* manifests. If everything a player needs is in the CDN, playback never touches our backend after the first metadata call.

This is the classic **scaling reads** pattern. A popular video is uploaded once and watched millions of times, so caching does most of the work.

*(extra)* Not every video belongs in the CDN. Most views go to a small share of videos. Let the CDN pull on demand for the long tail, and push the first few segments of trending or brand-new videos from big creators ahead of time.

---

## Final Design

After applying all the deep dives, the whiteboard looks roughly like this:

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
    CDN["CDN"]
    S3[("S3<br/>Store<br/>- DAG temp files<br/>- Video segments<br/>- Manifest files")]
    UM["Upload Monitor (Lambda)"]
    subgraph VPS["Video Processing Service"]
        SPLIT["Video Splitter"]
        T1["Transcoding"]
        T2["Transcoding"]
        T3["Transcoding"]
        AUD["Audio<br/>Processing"]
        TR["Transcript<br/>Generation"]
        MORE["... and more"]
        MAN["Build + store<br/>manifest files"]
        DONE["Mark video<br/>upload as<br/>done"]
        SPLIT --> T1
        SPLIT --> T2
        SPLIT --> T3
        SPLIT --> AUD
        SPLIT --> TR
        SPLIT --> MORE
        T1 --> MAN
        T2 --> MAN
        T3 --> MAN
        AUD --> MAN
        TR --> MAN
        MORE --> MAN
        MAN --> DONE
    end
    subgraph MDB["Video Metadata DB"]
        VM["VideoMetadata<br/>- videoId<br/>- uploaderId<br/>- name<br/>- description<br/>- chunks<br/>- S3 URLs<br/>..."]
    end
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
    S3 -->|"S3 event notification"| SPLIT
    MAN -->|"Store S3 URLs for<br/>manifest files"| MDB
```

| Component | What it does |
|---|---|
| API Gateway & Load Balancer | Routing, authentication, rate limiting |
| Video Service | Saves metadata, hands out presigned URLs, serves video metadata. Stateless |
| Video Metadata DB (Cassandra) | One row per video, partitioned by `videoId`. Holds chunk progress and manifest URLs |
| Video Metadata Cache | LRU cache in front of the DB, partitioned by `videoId`. Absorbs hot videos |
| S3 | Original uploads, temporary pipeline files, finished segments and manifests |
| Upload Monitor (Lambda) | Reacts to S3 events and records upload progress |
| Video Processing Service | Runs the DAG: split, transcode in parallel, audio, transcript, build manifests, mark done |
| CDN | Serves manifests and segments from servers close to the viewer |

### The whole flow, end to end *(extra)*

```mermaid
sequenceDiagram
    autonumber
    participant U as Uploader
    participant VS as Video Service
    participant DB as Metadata DB
    participant S3 as S3
    participant P as Video Processing
    participant CDN as CDN
    participant V as Viewer
    U->>VS: POST /presigned_url (metadata, chunk list)
    VS->>DB: save VideoMetadata, chunks NotUploaded
    VS-->>U: presigned URLs
    loop for each chunk
        U->>S3: upload part
        S3-->>U: part number and ETag
        U->>VS: PATCH /videos/id/chunks (ETag)
        VS->>DB: mark chunk Uploaded
    end
    U->>S3: CompleteMultipartUpload
    S3->>P: object created event
    P->>P: split, transcode in parallel, audio, transcript
    P->>S3: store segments and manifests
    P->>DB: save manifest URL, status READY
    V->>VS: GET /videos/videoId
    VS-->>V: VideoMetadata with manifest URL
    V->>CDN: get primary manifest
    CDN-->>V: list of formats
    loop while playing
        V->>CDN: get next segment at current quality
        CDN-->>V: segment
    end
```

---

## More Follow-up Questions *(extra)*

The first three come from the source's list of extra deep dives. The rest are common interviewer follow-ups.

**How can we make uploads faster?**
Pipeline the upload and the processing. The client splits the video into segments itself and uploads them one by one. The backend starts transcoding each segment as soon as it lands, instead of waiting for the whole file. The cost: the client now does part of the processing, and an abandoned upload leaves useless segments behind that need cleaning up. On average it's a noticeably better experience.

**How do we let users resume watching where they left off?**
Store a playback position per user per video. The player sends its position every so often (say every 10–30 seconds, and on pause). A key-value store keyed by `userId + videoId` is enough. It's write-heavy but tiny, and losing a few seconds of position is fine.

**How do we count views?**
This can be a whole deep dive. Writing a counter on every view creates a hot row for popular videos. Instead, send view events to a stream like Kafka, count them in batches, and update the stored total every few seconds. If an estimate is acceptable, approximate counters are cheaper still. Exact counts need deduplication (so refreshing doesn't count twice), which costs more.

**How does the player choose a quality?**
It watches how fast the last few segments downloaded and how many seconds of video are buffered. If downloads are slower than the bitrate or the buffer is shrinking, it steps down. If there's plenty of headroom, it steps up. Starting low and ramping up gets the first frame on screen faster.

**What if a transcoding worker crashes halfway?**
The orchestrator notices the task didn't finish and retries it on another worker. Since steps write to predictable S3 keys, a retry just overwrites any partial output. The video stays in PROCESSING until the DAG finishes.

**Why Cassandra and not PostgreSQL?**
We only need point lookups by id, and we want availability over consistency, plus easy horizontal growth. Cassandra fits that well. PostgreSQL sharded by `videoId` would also work. What matters is explaining that the access pattern is single-key reads.

**How do we keep people from reading private videos straight from S3 or the CDN?**
Keep the bucket private. Serve video through the CDN with **signed URLs or signed cookies** that expire, issued by the Video Service after it checks the viewer is allowed to watch.

**Do we need a new format for every device?**
No. A handful of renditions (for example 1080p, 720p, 480p, 360p) in one or two codecs covers almost everything. Newer codecs like AV1 save bandwidth but cost far more CPU to encode, so they're often only produced for popular videos.

---

## What is Expected at Each Level?

**Mid-level (E4).** Mostly breadth (about 80% breadth, 20% depth). Clear API endpoints and data model, and a high-level design where upload and playback both work. You don't need to be a video expert, but you should arrive at multipart upload, uploading straight to something like S3, and segment-based streaming. You should help bring clarity to at least one deep dive. It's fine if the interviewer drives the later part.

**Senior (E5).** About 60% breadth, 40% depth. Move quickly through the high-level design so there's time for the hard parts: how video gets processed and how uploads work in detail. Know multipart upload and how it gives you resumable uploads. Explain how the processing pipeline efficiently produces the segments and manifests needed for adaptive bitrate streaming.

**Staff+ (E6+).** About 40% breadth, 60% depth. Go deep on all of the topics above, and possibly steer towards one you find especially interesting. Understand the trade-offs between options and explain them clearly, talking to the interviewer as a peer. The interviewer should only need to focus the discussion, not steer it.

---

## Common Mistakes

- Sending gigabyte uploads through your own API servers instead of straight to S3 with a presigned URL.
- Storing only the original file, with no conversion for different devices.
- Converting into formats but keeping each as one big file, so the player can't fetch small pieces.
- "Streaming" by downloading the whole video first.
- Forgetting manifests, so the player has no way to find segments or switch quality.
- Running the whole pipeline on one machine in sequence, when the transcoding can run in parallel.
- Passing large files between workers instead of passing S3 URLs.
- No way to resume an upload, so a dropped connection means starting over.
- Serving every viewer from one S3 region with no CDN, and no cache for hot video metadata.
- *(extra)* Trusting the uploader id from the request body instead of the session.

---

## Real-World Trivia *(extra)*

Nice to drop in at senior or staff level. Don't build your answer around it.

- YouTube designed its own video transcoding chip, called **Argos**, because software transcoding at its scale was too expensive.
- **HLS** was created by Apple. **MPEG-DASH** is the open standard. Most big players support both.
- Google co-founded the **Alliance for Open Media**, which produced the royalty-free **AV1** codec. YouTube was one of its early large users.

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
