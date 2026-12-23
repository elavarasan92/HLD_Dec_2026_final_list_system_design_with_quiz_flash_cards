# Design Netflix (OTT Video Streaming)

> Based on the [Interview With Bunny OTT platform breakdown](https://www.interviewwithbunny.com/systemdesign/04) and the [video walkthrough](https://youtu.be/NH-f955mvGg). Diagram style follows the [Hello Interview YouTube breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/youtube). Short version: [05-netflix-recap.md](05-netflix-recap.md).
>
> Sections marked *(extra)* go beyond the original breakdown. They cover follow-up questions interviewers like to ask and a few production details. Treat them as bonus material.

**Difficulty:** Medium *(extra)*

---

## Understanding the Problem

**What is Netflix?** Netflix is an OTT ("over the top") platform. It streams movies and TV shows straight to people over the internet, with no cable or satellite company in between. Amazon Prime Video and Hotstar are the same kind of product. Users pay a monthly subscription, find something to watch, and press play on their phone, laptop or TV.

The system has two sides: **viewers** who sign up, search and watch, and **content creators** (the studio or content team) who upload titles.

### Functional Requirements

Start by agreeing on what we're building. For a product like this, functional requirements are the "Users should be able to..." statements. Pick the few that matter and clearly park everything else "below the line".

**Core requirements**

1. Users should be able to create an account and subscribe to a plan.
2. Content creators should be able to upload movies and shows, along with metadata like title, description, genre and cast.
3. Users should be able to search for movies and shows by title or name.
4. Users should be able to watch a video in a resolution that suits their device and network (4K, 1080p, 720p, 480p and so on), with little or no buffering.

The source lists "watch without buffering" as its own feature. We fold it into requirement 4 here, because it's really about *how well* playback works, and we'll pick it up again as a non-functional requirement.

**Below the line (out of scope)**

- Personalised recommendations and home page rows.
- Resuming a video where you left off. We'll come back to this as a deep dive if there's time.
- Offline downloads on mobile.
- Live streaming, such as sports. *(extra)*
- Ratings, reviews and multiple profiles per account. *(extra)*

Naming a few out-of-scope features shows product sense and lets the interviewer pull one back in if they care about it.

*(extra)* Good clarifying questions to ask up front:

- Is this a fixed studio catalogue (Netflix) or user uploads (YouTube)? Fixed catalogue. That means uploads are rare and reads dominate.
- Global audience? Yes. That later justifies a CDN and regional storage.
- Live content? No, video on demand only.

### Non-Functional Requirements

Non-functional requirements are the "The system should..." statements. They describe qualities, not features, and they're what drive the deep dives later.

**Core requirements**

1. The system should **scale** to about 200M registered users, 20M daily active users, and a catalogue of about 10k titles, each roughly an hour long.
2. The system should be **highly available** rather than strongly consistent for browsing, search and video metadata. If a new title shows up in search a few seconds late, nobody minds.
3. The system should be **strongly consistent for subscriptions and payments**. Someone who paid must get access, and nobody should be charged twice.
4. The system should offer **low-latency streaming with minimal buffering**: video starts within 2 to 3 seconds and keeps playing smoothly, even on a poor network.

**Below the line (out of scope)**

- Piracy protection (DRM). We'll touch on it in the follow-ups.
- Monitoring, analytics and alerting.
- Disaster recovery across regions.
- Easy deploys without downtime (CI/CD). *(extra)*

The split in requirements 2 and 3 is worth saying out loud. Almost everything in this system can be eventually consistent. Money is the exception.

### Back-of-the-envelope numbers

You don't need to be precise. The point is to find what shapes the design.

- **Storage.** One hour of video, kept as the original plus every resolution we transcode it into, comes to roughly **40 GB**. 10k titles times 40 GB is about **400 TB**. Big, but plain blob storage handles that easily.
- **Bandwidth.** 20M daily users watching about 2 hours a day at an average of 5 Mbps is about 4.5 GB per user per day, or roughly **90 PB a day** in total. (The source rounds the per-user figure differently and gets a larger total. The order of magnitude is what matters.)
- **Peak.** If 10% of daily users watch at the same time in the evening, that's **2M concurrent streams**. At 5 Mbps each, that's **10 Tbps**. No fleet of application servers can push that. It has to come from a CDN.
- **Metadata.** 10k titles at about 5 KB each is **50 MB**. That fits in memory on one machine. User records, at about 1 KB each, add up to around 200 GB.
- **Uploads.** Maybe **100 new titles a day**. Transcoding one long 4K movie takes **30 to 60 minutes** even on parallel GPU machines.

So we really have two different problems. One is a small, read-heavy catalogue with a payment flow that must be correct. The other is a huge amount of video bytes that must reach people quickly, and those bytes should never pass through our own servers.

---

## The Set Up

### Planning the Approach

Build the design one functional requirement at a time. Once each one works, use the non-functional requirements to pick the deep dives. Don't optimise before the basic flow works.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| Core entities | ~2 min |
| API | ~5 min |
| High-level design | ~10–15 min |
| Deep dives | ~10–15 min |

### Core Entities

A short list is enough to keep us and the interviewer on the same page. The source names the first four. The last two come from its database schema and diagram.

1. **User**: a customer. Name, email, hashed password, subscription status and when it expires.
2. **User Metadata**: extra details that change often or vary in shape, like devices, viewing patterns and preferences.
3. **Video**: one title. Title, description, genre, duration, content rating, release date.
4. **Video Metadata & Static Image**: everything around the title. Thumbnails and posters, cast and director, subtitle and audio tracks, and, importantly, where the playable files live: the manifest URL, the available resolutions and the processing status.
5. **Subscription & Plan**: which plan a user is on, when it started and ends. Plans define the price, the maximum resolution and how many screens can watch at once.
6. **Payment**: one charge, with its status and the id the payment gateway gave it.

#### Data model

If the interviewer wants columns, this is close to what the source proposes:

```text
users          (user_id, name, email UNIQUE, password_hash,
                subscription_status: ACTIVE | INACTIVE | CANCELLED,
                subscription_id, expire_date, metadata JSON)
plans          (plan_id, name, price, currency, max_resolution,
                max_screens, billing_period)
subscriptions  (subscription_id, user_id, plan_id,
                status: ACTIVE | CANCELLED | EXPIRED | PAYMENT_FAILED,
                start_date, end_date, payment_id, auto_renew)
payments       (payment_id, user_id, subscription_id, status)
video_metadata (video_id, title, description, genre[], actors[], director,
                duration, release_date, content_rating, language[],
                subtitle_tracks, audio_tracks, thumbnail_url, poster_url,
                manifest_url, resolutions[],
                processing_status: UPLOADING | PROCESSING | COMPLETED | FAILED)
```

A few details that pay off later:

- Users, plans, subscriptions and payments go in a relational database (MySQL or PostgreSQL), because subscriptions need transactions.
- Video metadata goes in a document store like MongoDB. A movie, a series episode and a documentary all carry slightly different fields, and a flexible schema handles that without migrations.
- The video files themselves never go in a database. They live in blob storage (S3).

### API

**Register and log in.** The user signs up and gets back a token. Login and logout work the same way.

```text
POST /v1/users/register -> { userId, token }
Body: { name, email, password }
```

**List plans and subscribe.** The user sees the plans, picks one and pays.

```text
GET  /v1/subscription/plans -> Plan[]

POST /v1/subscriptions -> Subscription
Body: { planId, paymentDetails }
```

The source also puts `userId` in the subscribe body. We take it from the token instead (see the warning below).

**Upload a title.** The content creator sends the metadata and gets back an id and a place to upload the file. *(extra: the exact request shape is ours. The source only describes the Uploader's behaviour.)*

```text
POST /v1/videos -> { videoId, uploadUrl }
Body: { title, description, genre, actors, director, language, ... }
```

**Search.** Returns a page of partial video records: just enough to draw the result tiles.

```text
GET /v1/videos/search?q={name}&page={n} -> VideoSummary[]
```

**Video details.** Full metadata, thumbnails and available resolutions for one title.

```text
GET /v1/videos/{videoId} -> Video
```

**Start playback.** We check the subscription and return the URL of the video's manifest file. The player takes it from there.

```text
GET /v1/videos/{videoId}/play -> { manifestUrl, resumeFrom? }
```

The source also lists `GET /v1/videos/{videoId}/stream/{resolution}` for the video chunks. In practice those chunk requests are plain file downloads that go to the CDN, not to our API servers. That distinction matters a lot once we look at bandwidth.

**Report progress.** While playing, the client sends a small heartbeat so we know where the user stopped.

```text
POST /v1/videos/{videoId}/progress -> 204
Body: { positionSeconds, deviceId }
```

> **Don't trust the client.** Never take `userId`, prices or timestamps from the request body. The user comes from the session token, the server sets timestamps, and the price is looked up from the plan using `planId`.

---

## High-Level Design

We'll build this up one requirement at a time.

### 1) Users can create an account and subscribe

The user signs up, picks a plan and pays. We need a front door, two services and a database.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client<br/>(Web, Mobile, TV)"]
    GW["API Gateway & Load Balancer<br/>- routing<br/>- authentication & authorization<br/>- rate limiting"]
    US["User Service<br/>- Handles register, login, logout"]
    SS["Subscription Service<br/>- Lists plans<br/>- Creates subscriptions"]
    PS["Payment Service<br/>- Talks to the payment gateway"]
    PG["3rd Party<br/>Payment Gateway<br/>(Stripe, Razorpay)"]
    PDB[("Payment DB<br/>- paymentId<br/>- userId<br/>- status<br/>- subscriptionId")]
    subgraph UDB["User DB (MySQL)"]
        USER["User<br/>- id<br/>- name<br/>- email<br/>- password<br/>- subscription status<br/>- expire date"]
        PLAN["Plan<br/>- planId<br/>- price<br/>- maxResolution<br/>- maxScreens"]
        SUB["Subscription<br/>- id<br/>- userId<br/>- planId<br/>- status<br/>- endDate"]
    end
    C --> GW
    GW -->|"register()"| US
    GW -->|"getPlans()<br/>subscribe()"| SS
    US --> UDB
    SS --> UDB
    SS --> PS
    PS --> PG
    PS --> PDB
```

The components we need:

1. **Client**: the web, mobile or TV app.
2. **API Gateway & Load Balancer**: the single front door. It routes requests, checks who you are, and rate-limits.
3. **User Service**: registration, login and logout. Passwords are stored as a bcrypt hash, never in plain text.
4. **Subscription Service**: lists the plans and creates subscriptions.
5. **Payment Service**: wraps the third-party **Payment Gateway** (Stripe, Razorpay) and records each charge in the **Payment DB**.
6. **User DB**: users, plans and subscriptions.

How it works:

1. The user signs up with `POST /v1/users/register`. The User Service hashes the password, saves the user and returns a token.
2. The app calls `GET /v1/subscription/plans` to show Basic, Standard and Premium.
3. The user picks one and calls `POST /v1/subscriptions`. The Subscription Service checks the plan exists and asks the Payment Service to charge the user.
4. The Payment Service calls the gateway and records the payment.
5. On success, the Subscription Service saves an **ACTIVE** subscription with an end date, and updates the user's subscription status and expiry.

### 2) Content creators can upload videos

A raw upload is one huge file, maybe a 50 GB 4K master. We can't stream that as is. Three ideas, each in one line:

- **Transcoding**: converting the video into other formats and sizes, for example 4K, 1080p, 720p, 480p and 360p.
- **Encoding**: compressing it with a codec like H.264 or H.265 at a chosen bitrate. A lower bitrate means a smaller file and lower quality.
- **Chunking**: cutting each version into small segments, 2 to 10 seconds long, plus a **manifest file** that lists them.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    CC["Content Creator<br/>Client"]
    GW["API Gateway & Load Balancer"]
    UP["Uploader<br/>- Creates videoId<br/>- Stores raw file and metadata"]
    VE["Video Encoder<br/>- Transcodes to 4K, 1080p,<br/>720p, 480p, 360p<br/>- H.264 / H.265"]
    CH["Chunker<br/>- Splits encoded video into<br/>2-10 s segments<br/>- Generates manifest file<br/>(.m3u8 for HLS, .mpd for DASH)"]
    S3[("Blob Storage (S3)<br/>- raw video files<br/>- processed segments<br/>- image files")]
    subgraph VDB["Video Metadata DB (MongoDB)"]
        VM["Video<br/>- videoId<br/>- title<br/>- description<br/>- genre, actors<br/>- manifestUrl<br/>- resolutions<br/>- processingStatus"]
    end
    CC --> GW
    GW -->|"uploadVideo()"| UP
    UP -->|"raw file, images"| S3
    UP -->|"metadata, status PROCESSING"| VDB
    UP -->|"start processing"| VE
    VE -->|"read raw file"| S3
    VE --> CH
    CH -->|"segments + manifests"| S3
    CH -->|"save the manifest URL"| VDB
```

New components:

1. **Uploader**: creates a `videoId`, stores the raw file (plus thumbnail and poster images) in S3, and saves the metadata with status **PROCESSING**.
2. **Blob Storage (S3)**: holds raw files, processed segments, manifests and images.
3. **Video Metadata DB**: one document per title.
4. **Video Encoder**: transcodes the raw file into each resolution and bitrate.
5. **Chunker**: splits each encoded version into segments and writes the manifest files.

How it works:

1. The creator calls `POST /v1/videos` with the metadata and uploads the file.
2. The Uploader stores the raw file at `videos-raw/{videoId}/original.mp4` and images at `video-images/{videoId}/`. It saves the metadata with status **PROCESSING**.
3. The Video Encoder reads the raw file and produces one version per resolution.
4. The Chunker cuts each version into segments, writes them to `videos-processed/{videoId}/{resolution}/`, and generates the manifest files.
5. The Chunker saves the manifest URL and the list of resolutions in the Video Metadata DB and marks the title **COMPLETED**.

Running a 30 to 60 minute job inline like this is fragile. Deep Dive 3 makes it asynchronous and parallel.

### 3) Users can search for movies and shows

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client<br/>(Web, Mobile, TV)"]
    GW["API Gateway & Load Balancer<br/>- routing<br/>- authentication & authorization<br/>- rate limiting"]
    US["User Service"]
    SR["Search Service<br/>- Handles search by title or name"]
    UDB[("User DB")]
    subgraph VDB["Video Metadata DB (MongoDB)"]
        VM["Video<br/>- videoId<br/>- title<br/>- description<br/>- genre, actors<br/>- thumbnailUrl"]
    end
    C --> GW
    GW --> US
    GW -->|"search(q)"| SR
    US --> UDB
    SR -->|"find by title"| VDB
```

New component: **Search Service**, which takes a query and returns matching titles.

How it works:

1. The user types "Inception" and the app calls `GET /v1/videos/search?q=Inception`.
2. The API Gateway authenticates and forwards to the Search Service.
3. The Search Service queries the Video Metadata DB for titles that match.
4. It returns a page of partial records (id, title, thumbnail, duration, genre). Thumbnails load from S3 as the user scrolls.

This works for exact titles. It won't handle typos, searching by actor, or ranking well. Deep Dive 4 fixes that.

### 4) Users can watch in the right resolution

Here's the key idea. Our servers don't send video. They only hand out a **manifest file**: a small text file that lists every available resolution and, for each one, the URLs of its segments. The video player on the device reads the manifest and downloads segments directly from storage, one after another.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client<br/>(Web, Mobile, TV)<br/>- Video player"]
    GW["API Gateway & Load Balancer<br/>- routing<br/>- authentication & authorization<br/>- rate limiting"]
    US["User Service"]
    SR["Search Service"]
    PL["Play Service<br/>- Checks subscription<br/>- Sends the manifest file<br/>URL in the response"]
    UDB[("User DB<br/>- subscription status<br/>- expire date")]
    VDB[("Video Metadata DB<br/>- manifestUrl<br/>- resolutions")]
    S3[("Blob Storage (S3)<br/>- manifest files<br/>- video segments")]
    C --> GW
    GW --> US
    GW --> SR
    GW -->|"play(videoId)"| PL
    PL -->|"active subscription?"| UDB
    PL -->|"get manifest URL"| VDB
    C -.->|"fetch manifest,<br/>then video segments"| S3
```

New component: **Play Service**, which decides whether you may watch and tells your player where the video is.

How it works:

1. The user presses play. The app calls `GET /v1/videos/{videoId}/play`.
2. The Play Service checks the user has an active subscription that hasn't expired. If not, it returns **403** with an upgrade prompt.
3. It reads the manifest URL and available resolutions from the Video Metadata DB and returns the URL.
4. The player downloads the master manifest and sees, for example, 1080p at 8 Mbps, 720p at 5 Mbps and 480p at 2.5 Mbps.
5. It picks a resolution based on the device and the current network speed, and starts downloading segments.
6. Every few segments it measures the speed again. If the network gets worse, it switches to a lower resolution for the next segment.

This works, but it won't hold up. Every segment comes from one storage region, so a viewer far away waits. 10 Tbps at peak would melt any origin. Search is weak, uploads are fragile and payments have gaps. That's what the deep dives fix.

---

## Potential Deep Dives

Now we use the non-functional requirements to harden the design. At mid-level the interviewer may lead. At senior and staff, you should spot these problems yourself.

### 1) How do we keep playback smooth when the network changes?

This is the question interviewers almost always ask: "How does adaptive bitrate streaming work?"

#### Bad solution: one big file per title

**Approach.** Store one MP4 per title and let the player download it from the start, playing as it goes.

**Challenges.** There's only one quality. If the file is 1080p and the user is on a weak mobile connection, the video stalls. Jumping to minute 80 means asking for byte ranges deep inside a huge file. And there's no way to adapt when the network changes halfway through.

#### Good solution: chunk the video at a single quality

**Approach.** Split the video into small segments, say 10 seconds each, and list them in a playlist. The player downloads segments in order and keeps a few ahead in its buffer. Seeking is easy: jump to the right segment.

**Challenges.** One quality still doesn't fit everyone. 4K on a phone on 3G stalls constantly. 480p on a big TV looks awful. And conditions change during a single viewing.

#### Great solution: adaptive bitrate streaming (HLS or DASH)

**Approach.** Transcode every title into several resolutions, and chunk every resolution at the **same time boundaries**. Write a **master manifest** that lists each resolution with its bitrate, and a playlist per resolution that lists its segments. The player then chooses the resolution **segment by segment**.

A master manifest in HLS looks like this:

```text
#EXTM3U
#EXT-X-STREAM-INF:BANDWIDTH=8000000,RESOLUTION=1920x1080
1080p/playlist.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=5000000,RESOLUTION=1280x720
720p/playlist.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=2500000,RESOLUTION=854x480
480p/playlist.m3u8
```

The player's logic is simple:

1. Measure throughput: segment size divided by how long it took to download.
2. Pick a resolution that fits. Roughly: above 8 Mbps use 1080p, 5 to 8 Mbps use 720p, 2.5 to 5 Mbps use 480p, below that 360p.
3. Keep 20 to 40 seconds of video buffered (3 to 5 segments ahead). If the buffer drops below about 10 seconds, step down a level before it runs dry.
4. If several segments fail in a row, drop two levels at once instead of one.

Example: a user starts on Wi-Fi at 8 Mbps and gets 1080p. They walk to another room and the connection drops to 3 Mbps. The player notices the next segment downloaded slowly and asks for the 480p version of the following segment. Playback never stops. The picture just gets a little softer.

**The keyframe detail.** A switch can only happen cleanly at a **keyframe**: a full picture that doesn't depend on earlier frames. So the encoder must place a keyframe at the start of every segment, in every resolution. Then at each segment boundary, the player can either continue at the same resolution or jump to another one, and the picture lines up. Without this, switching causes visible glitches.

The player also tracks three numbers that tell us how good playback is: **time to first frame** (target under 2 seconds), **rebuffering** (how often playback stalls) and **bitrate switches** (too many is annoying to watch).

**Challenges.** We store and transcode five or so versions of every title, which costs storage and compute. Keyframes must be aligned across all versions. And a player that switches too eagerly gives a flickery experience, so it needs some damping.

**HLS or DASH?** Both are "adaptive streaming over HTTP". Most platforms serve both.

| | HLS (HTTP Live Streaming) | DASH (Dynamic Adaptive Streaming over HTTP) |
|---|---|---|
| Who made it | Apple | MPEG (open standard) |
| Manifest | `.m3u8` playlist | `.mpd` XML file |
| Segments | `.ts` (or `.m4s`) | `.m4s` (fragmented MP4) |
| Codecs | Mostly H.264, can do H.265 | Any: H.264, H.265, VP9, AV1 |
| Where it plays | Native on Safari and iOS, most TVs. Chrome and Firefox via hls.js | Chrome, Firefox, Edge via dash.js. Not Safari |

So in practice: HLS for Apple devices, DASH for everything else.

### 2) How do we deliver video fast to millions of viewers worldwide?

We need 10 Tbps at peak, to viewers on every continent, with segments arriving in tens of milliseconds.

#### Bad solution: serve every segment from S3

**Approach.** This is our high-level design. The player downloads segments straight from one S3 bucket in one region.

**Challenges.** A viewer in Mumbai fetching from a US bucket waits 200 ms or more per request. And one storage region can't serve 10 Tbps. It's slow, expensive and a single point of failure.

#### Good solution: put a CDN in front of storage

**Approach.** A **CDN** (content delivery network) is a large set of cache servers, called edge locations or PoPs, spread around the world. DNS sends each viewer to the nearest one. The edge checks its cache. On a hit, it serves the segment in 10 to 50 ms. On a miss, it fetches from S3 (the "origin"), keeps a copy for next time, and serves it.

The Play Service now returns a **signed CDN URL** for the manifest, valid for about 4 hours. The signature proves the URL came from us, so people can't share or hotlink it.

**Challenges.** The first viewer of each segment in each region pays the slow miss. When a big new season drops, thousands of edges miss at the same moment and all hit the origin together. And rarely watched titles ("the long tail") have low hit rates.

#### Great solution: a multi-tier CDN with pre-warming

**Approach.** Add layers and get ahead of demand:

1. **Origin shield.** A middle cache between the edges and S3. When 100 edges miss on the same segment, the shield turns that into a single request to the origin. That cuts origin load by about 90%.
2. **Pre-warm popular releases.** We know when a new season launches, so we push its segments to the edges before launch. The first viewer gets a cache hit.
3. **Regional storage.** Keep copies of the files in S3 buckets in several regions (US, EU, Asia) so a miss travels a short distance.
4. **Sensible caching rules.** Segments never change once written, so cache them for a long time (24 hours or more) and evict with LRU (least recently used). Compress manifest files with gzip or Brotli. Don't bother compressing segments, they're already compressed.

With this, about **95% of requests** are served from an edge in **under 50 ms**, and only about 5% ever reach S3.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client<br/>- Video player"]
    PL["Play Service<br/>- Returns signed<br/>manifest URL"]
    CDN["CDN Edge<br/>- Manifest file<br/>- Video chunks<br/>- Nearest PoP to the user"]
    SH["Origin Shield<br/>- Collapses repeated misses"]
    S3[("S3 (regional buckets)<br/>- video files<br/>- image files")]
    C -->|"play(videoId)"| PL
    C -.->|"GET manifest and segments"| CDN
    CDN -->|"in case of miss"| SH
    SH -->|"in case of miss,<br/>fetch from S3"| S3
```

**Challenges.** CDN bandwidth is by far the biggest bill in the whole system, tens of millions of dollars a month at list price. The levers are a high cache hit rate, better compression (below) and volume deals with the CDN provider.

*(extra)* Netflix goes one step further with **Open Connect**: its own cache servers placed inside internet providers' networks. Because the catalogue is known in advance, it fills those boxes overnight with what each region is likely to watch the next day.

### 3) How do we process uploads reliably and quickly?

A 2-hour 4K movie takes 30 to 60 minutes to transcode even with good hardware. Uploads are rare, but each one is heavy.

#### Bad solution: transcode inside the upload request

**Approach.** The Uploader receives the file and transcodes it right there before replying.

**Challenges.** The request runs for an hour and times out. If the server restarts, all the work is lost and nobody knows the title is stuck. One big upload ties up a server that should be handling other requests.

#### Good solution: an asynchronous queue

**Approach.** The Uploader stores the raw file in S3 using a **multipart upload** (the file goes up in parallel pieces, and a failed piece can be retried on its own). When the upload completes, it publishes a `video.uploaded` event with `{videoId, s3Path}` to a queue such as Kafka or SQS, and replies right away. A worker picks up the event, transcodes, chunks, writes the results and updates the title's status.

**Challenges.** A single worker does all five resolutions one after another, so it's slow. If the worker dies near the end, the whole job starts over.

#### Great solution: a parallel, auto-scaling pipeline

**Approach.**

1. Split the work. Each resolution is a separate job on its own GPU machine, so all five run at the same time. That's how a long 4K movie finishes in about 30 minutes.
2. Scale the workers based on queue depth, for example between 10 and 100 machines.
3. Use **spot instances** (spare cloud capacity sold cheaply that can be taken back at short notice). Transcoding is a batch job, so an interruption just means a retry.
4. Make every job safe to retry. Output paths are fixed by `videoId`, resolution and segment number, so a retry simply overwrites the same files.
5. Track progress in the title's `processing_status` (UPLOADING, PROCESSING, COMPLETED, FAILED). When everything is done, the Chunker saves the manifest URL and publishes `video.transcoded`, which lets search pick up the new title.

The storage layout ends up like this:

```text
videos-raw/{videoId}/original.mp4
videos-processed/{videoId}/master.m3u8
videos-processed/{videoId}/{resolution}/playlist.m3u8
videos-processed/{videoId}/{resolution}/segment_001.ts, segment_002.ts, ...
video-images/{videoId}/thumbnail.jpg, poster.jpg
subtitles/{videoId}/{language}.vtt
```

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    UP["Uploader<br/>- Multipart upload to S3<br/>- Publishes video.uploaded"]
    K[["Kafka<br/>(for video processing)"]]
    VE["Video Encoder workers<br/>- One job per resolution<br/>- GPU spot instances<br/>- Scale on queue depth"]
    CH["Chunker<br/>- Splits into segments<br/>- Generates manifest file"]
    S3[("S3<br/>- video files<br/>- image files")]
    VDB[("Video Metadata DB")]
    UP -->|"raw file"| S3
    UP -->|"status PROCESSING"| VDB
    UP -->|"video.uploaded"| K
    K --> VE
    VE -->|"read raw file"| S3
    VE --> CH
    CH -->|"segments + manifests"| S3
    CH -->|"save the manifest file URL,<br/>status COMPLETED"| VDB
```

**Challenges.** More moving parts: a queue, a worker fleet, and logic to know when all five jobs for a title are done. Spot interruptions add retries. For a handful of uploads a day that's still clearly worth it, because a stuck title means a missed launch.

*(extra)* Netflix also splits the source file itself into time-based chunks and transcodes those chunks in parallel, then stitches the results. That turns an hour-long job into minutes.

### 4) How do we make search fast and forgiving?

Users misspell titles, search by actor, and expect the popular result first.

#### Bad solution: a LIKE query on the metadata database

**Approach.** `WHERE title LIKE '%incep%'` on the Video Metadata DB.

**Challenges.** A leading wildcard can't use an index, so every search scans every title. No typo tolerance, no searching across actors and description at once, and no sensible ranking.

#### Good solution: Elasticsearch, written to by the app

**Approach.** Use **Elasticsearch**, a search engine built on an **inverted index** (a map from each word to the titles that contain it), so full-text lookups are fast. Whenever a title is created or changed, the service writes to both the metadata DB and Elasticsearch. *(extra: the source goes straight to the CDC version below.)*

**Challenges.** Writing to two systems from the app is a "dual write". If one write fails, the two drift apart, and the search index quietly shows stale or missing titles.

#### Great solution: Elasticsearch fed by CDC, with a Redis cache

**Approach.**

1. **CDC** (change data capture) streams every change in the Video Metadata DB into Kafka. An indexer reads those events and updates Elasticsearch. The database stays the single source of truth, and new titles become searchable within a second or two.
2. Index the fields that people search: `title`, `description`, `actors`, `director` as text, and `genre`, `language` as exact-match keywords for filters.
3. Boost title matches (for example three times more weight than description) and sort by a `popularity_score` built offline from view counts, rating and recency.
4. Cache popular queries in **Redis** for about 10 minutes, keyed by a hash of the query plus filters. Popular searches like a just-released show then skip Elasticsearch entirely.

Searches come back in **under 100 ms**.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    SR["Search Service<br/>- Builds the query<br/>- Applies filters"]
    R[("Redis<br/>- Popular search results<br/>- TTL 10 min")]
    ES[("Elastic Search<br/>- title, actors, director<br/>- genre, language filters<br/>- popularity score")]
    VDB[("Video Metadata DB<br/>(MongoDB)")]
    K[["Kafka"]]
    SR -->|"check cache"| R
    SR -->|"on miss"| ES
    VDB -->|"CDC"| K
    K -->|"index changes"| ES
```

*(extra)* For type-ahead suggestions, add a separate index using edge n-grams (indexing "inc", "ince", "incep" and so on) and debounce keystrokes on the client by about 300 ms.

**Challenges.** Search is now eventually consistent: a new title can take a second or two to appear. That's fine under our requirements. It's one more cluster to run and monitor.

### 5) How do we keep subscriptions and payments consistent?

This is the one place we need strong consistency. A user who paid must get access. A user must never be charged twice.

#### Bad solution: trust the client

**Approach.** The app opens the payment page, and when the user comes back, the app tells our server "payment done" and we mark them active.

**Challenges.** Anyone can fake that call and watch for free. And if the user closes the app right after paying, we never hear about it, so they paid but have no access.

#### Good solution: charge synchronously in the request

**Approach.** The Subscription Service calls the payment gateway inside the `POST /v1/subscriptions` request, waits for the result, and writes the subscription.

**Challenges.** Many payments need an extra step from the user, such as 3-D Secure, so they can't finish inside one request. If our service crashes after the charge but before saving, the user paid and got nothing. If the client retries, we might charge twice.

#### Great solution: payment intent, webhook and events

**Approach.**

1. The Subscription Service checks the plan and asks the Payment Service to create a **payment intent** with the gateway, carrying `userId` and `planId` as metadata. It returns that to the client, which completes payment directly with the gateway.
2. When the payment succeeds, the gateway calls our **webhook** (`POST /webhooks/payment`). We verify its signature so nobody can fake it.
3. **Idempotency check.** If we've already processed this `paymentId`, we return 200 and stop. Gateways retry webhooks, so this matters.
4. In **one transaction**, we insert the subscription as ACTIVE (start now, end in 30 days) and record the payment. Either both happen or neither does.
5. We publish `subscription.created` to Kafka. A **consumer** updates the user's subscription status and expiry in the User DB, and the **Notification Service** sends a welcome email.

The strong consistency lives where the money is: the subscription and payment rows. The copy on the user record may lag by a second.

**Renewal and cancellation.** A daily job finds subscriptions ending in the next 3 days and triggers renewal (or the gateway charges automatically). If payment fails, we notify the user and give a **7-day grace period** before downgrading. Cancelling marks the subscription CANCELLED but keeps access until `end_date`.

**Checking access on play.** Every play request needs "does this user have an active plan, and does it allow this?" We cache `user:{userId}:subscription` in Redis for about an hour and delete it whenever the subscription changes. The plan also tells us the **maximum resolution** (Basic 720p, Standard 1080p, Premium 4K) and the **number of screens** allowed at once.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    SS["Subscription Service<br/>- Validates plan<br/>- Handles payment webhook<br/>- Writes subscription in a transaction"]
    PS["Payment Service<br/>- Creates payment intent"]
    PG["3rd Party<br/>Payment Gateway"]
    PDB[("Payment DB (MySQL)<br/>- paymentId<br/>- userId<br/>- status<br/>- subscriptionId")]
    K[["Kafka<br/>subscription.created"]]
    CO["Consumer<br/>- Will update the User DB"]
    NS["Notification Service<br/>- Welcome and payment<br/>failure emails"]
    UDB[("User DB")]
    SS --> PS
    PS --> PG
    PS --> PDB
    PG -.->|"payment webhook"| SS
    SS --> K
    K --> CO
    CO --> UDB
    K --> NS
```

*(extra)* Saving to the database and then publishing to Kafka are two steps, and a crash between them loses the event. The usual fix is a **transactional outbox**: write the event to an outbox table in the same transaction, and have a separate process publish it.

**Challenges.** More pieces: webhooks, an event pipeline and a renewal job. But this is money, so correctness wins.

### 6) How do we let users resume where they left off?

This was below the line, but the source covers it and it's a common follow-up. The client sends a heartbeat every 10 seconds with its current position.

How much traffic is that? With 2M people watching at peak, one heartbeat every 10 seconds each is about **200k writes per second**. (The source quotes 2M per second by counting all 20M daily users at once. Either way, it's far too much for a single relational database.)

#### Bad solution: write every heartbeat to PostgreSQL

**Approach.** Update a `watch_progress` row on every heartbeat.

**Challenges.** Hundreds of thousands of row updates per second on a relational database means lock contention and a database that can't keep up. And nearly every write gets overwritten 10 seconds later anyway.

#### Good solution: write straight to Cassandra

**Approach.** Use **Cassandra** (or DynamoDB), which is built for heavy write traffic. Partition by `user_id` and sort by `watched_at`, newest first, so "what did this user watch recently" is one fast read.

**Challenges.** It handles the writes, but we're still doing a disk write for every heartbeat, and every resume reads from the database.

#### Great solution: Redis for the hot position, batched into Cassandra

**Approach.**

1. Each heartbeat updates a Redis hash `watch_progress:{userId}:{videoId}` with the current time and a timestamp. It expires after 7 days.
2. Every 60 seconds, a background job writes the latest positions to Cassandra in a batch. Cassandra keeps the long-term watch history.
3. When the user presses play, the Play Service reads Redis and returns `resumeFrom`. The player seeks to that spot.
4. Each progress update also goes out as a `video.watched` event on Kafka, which feeds analytics and recommendations.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client<br/>- Heartbeat every 10 s"]
    GW["API Gateway & Load Balancer"]
    PL["Play Service<br/>- Saves progress<br/>- Returns resumeFrom"]
    R[("Redis<br/>- watch_progress per user + video<br/>- TTL 7 days")]
    WH[("Watch History<br/>(Cassandra)<br/>- partition: userId<br/>- sort: watchedAt desc")]
    K[["Kafka<br/>video.watched"]]
    AN["Analytics & Recommendation<br/>consumers"]
    C --> GW
    GW -->|"progress()"| PL
    PL --> R
    R -->|"batch write every 60 s"| WH
    PL --> K
    K --> AN
```

**Challenges.** If Redis crashes, we can lose up to a minute of positions. The worst case is a user rewatching the last minute of an episode. Replicas and Redis persistence (AOF) make even that rare.

---

## Final Design

After applying the "Great" solutions, the whiteboard should look roughly like this:

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client<br/>(Web, Mobile, TV)<br/>- Picks resolution based on<br/>bandwidth and plan<br/>- Requests next segment<br/>at each keyframe"]
    CC["Content Creator<br/>Client"]
    CDN["CDN<br/>- Manifest file<br/>- Video chunks<br/>- In case of miss, fetch from S3"]
    GW["Load Balancer +<br/>API Gateway<br/>- Routing<br/>- Rate Limiting<br/>- Authorization & Authentication"]
    US["User Service"]
    SR["Search Service"]
    PL["Play Service<br/>- Checks subscription<br/>- Sends the manifest<br/>file URL in the response"]
    SS["Subscription Service"]
    PS["Payment Service"]
    PG["Payment Gateway"]
    PDB[("Payment DB<br/>(MySQL)")]
    NS["Notification Service"]
    CO["Consumer<br/>- Updates User DB"]
    KS[["Kafka<br/>subscription events"]]
    UP["Uploader"]
    KV[["Kafka<br/>for video processing"]]
    VE["Video Encoder<br/>- H.264, H.265<br/>- 480p, 720p, 1080p, 4K"]
    CH["Chunker<br/>- 2-10 s segments<br/>- .m3u8 for HLS, .mpd for DASH"]
    S3[("S3<br/>- video files<br/>- image files")]
    ES[("Elastic Search")]
    R[("Redis<br/>- search cache<br/>- watch progress<br/>- subscription cache")]
    WH[("Watch History<br/>(Cassandra)")]
    subgraph UDB["User DB (MySQL)"]
        USER["User<br/>- name<br/>- email<br/>- password<br/>- subscription status<br/>- expire date"]
        SUB["Subscription<br/>- planId<br/>- status<br/>- endDate"]
    end
    subgraph VDB["Video Metadata DB (MongoDB)"]
        VM["Video<br/>- title<br/>- description<br/>- structure varies by<br/>content type<br/>- manifestUrl"]
    end
    C -.->|"manifest + chunks"| CDN
    CDN -.->|"in case of miss"| S3
    C --> GW
    CC --> GW
    GW --> US
    GW --> SR
    GW --> PL
    GW --> SS
    GW --> UP
    US --> UDB
    SR --> R
    SR --> ES
    VDB -->|"CDC"| ES
    PL --> R
    PL --> VDB
    PL --> UDB
    R -->|"batch"| WH
    SS --> PS
    PS --> PG
    PS --> PDB
    SS --> KS
    KS --> CO
    CO --> UDB
    KS --> NS
    UP --> S3
    UP --> VDB
    UP --> KV
    KV --> VE
    VE --> CH
    CH --> S3
    CH -->|"save the manifest file"| VDB
```

| Component | What it does |
|---|---|
| Load Balancer + API Gateway | Routing, authentication, authorization, rate limiting |
| User Service | Register, login, logout |
| User DB (MySQL) | Users, plans, subscriptions |
| Search Service | Full-text search with filters |
| Elastic Search | Search index, kept in sync from the metadata DB through CDC |
| Redis | Popular search results, watch progress, cached subscription status |
| Play Service | Checks the subscription and plan, returns the signed manifest URL and resume point, records progress |
| CDN (with origin shield) | Serves manifests and video segments from the edge, about 95% hit rate |
| S3 | Raw uploads, processed segments, manifests, images, subtitles |
| Uploader | Creates the title, multipart upload to S3, publishes `video.uploaded` |
| Kafka (video processing) | Queues transcoding work so it survives crashes and spikes |
| Video Encoder | Transcodes into each resolution and bitrate, one job per resolution |
| Chunker | Splits into segments, writes HLS and DASH manifests, saves the manifest URL |
| Video Metadata DB (MongoDB) | One flexible document per title |
| Subscription Service | Plans, payment webhook, subscription transaction, renewals |
| Payment Service, Payment DB, Payment Gateway | Charges and payment records |
| Kafka (subscription events), Consumer, Notification Service | Updates the user record and sends emails after subscription changes |
| Watch History (Cassandra) | Long-term watch history, partitioned by user |

### Pressing play, end to end *(extra)*

```mermaid
sequenceDiagram
    autonumber
    participant U as Client Player
    participant GW as API Gateway
    participant P as Play Service
    participant R as Redis
    participant V as Video Metadata DB
    participant CDN as CDN Edge
    participant S3 as S3 Origin
    U->>GW: GET /v1/videos/videoId/play
    GW->>P: forward with userId from token
    P->>R: get cached subscription and resume position
    R-->>P: ACTIVE, plan Standard, resume at 1245 s
    P->>V: get manifest URL and resolutions
    V-->>P: master manifest URL
    P-->>U: signed manifest URL and resumeFrom
    U->>CDN: GET master manifest
    CDN-->>U: list of resolutions
    loop every segment
        U->>CDN: GET next segment at chosen resolution
        alt cache hit
            CDN-->>U: segment in 10 to 50 ms
        else cache miss
            CDN->>S3: fetch segment
            S3-->>CDN: segment
            CDN-->>U: segment
        end
        U->>U: measure speed and buffer, pick resolution for next segment
    end
```

### Video processing lifecycle *(extra)*

```mermaid
stateDiagram-v2
    [*] --> UPLOADING: creator starts upload
    UPLOADING --> PROCESSING: raw file in S3
    UPLOADING --> FAILED: upload aborted
    PROCESSING --> COMPLETED: all resolutions and manifests written
    PROCESSING --> FAILED: transcoding keeps failing
    FAILED --> PROCESSING: retry
    COMPLETED --> [*]
```

Only titles in COMPLETED show up in search and can be played.

---

## More Follow-up Questions

Most of these come from the source's interview Q&A. Ones marked *(extra)* don't.

**How do you stop people pirating the content?**
Use **DRM** (digital rights management). Segments are encrypted during packaging. To play, the player asks a **license server** for the decryption key, and the server only gives it if the user's subscription is active and the device is allowed. There are three DRM systems to support: Widevine (Chrome, Android), FairPlay (Apple) and PlayReady (Microsoft). Add signed URLs that expire, limits on concurrent streams, and invisible watermarks that identify the account if a copy leaks.

**How do you keep storage and bandwidth costs down?**
Bandwidth dominates, so a high CDN hit rate is the first lever. Then better codecs: H.265 compresses about 40 to 50% better than H.264, and AV1 better still, at the cost of slower encoding and less device support. Only make 4K versions for titles likely to be watched in 4K. Move old, rarely watched titles to cheaper storage tiers (S3 Infrequent Access, then Glacier) with lifecycle rules. Run transcoding on spot instances.

**A new season drops at midnight. What happens?**
Pre-warm the CDN with the first episodes before launch, scale up the API servers ahead of time, and have the player preload the first 2 or 3 segments of the next episode while the current one finishes, so binge-watchers start instantly.

**How do you enforce "2 screens at once" on the Standard plan?**
Keep a record of active playback sessions per user, refreshed by the heartbeat. On each play request, count the user's active sessions. If it's already at the plan's `max_screens`, return 403 with a "too many devices" message. Sessions that stop sending heartbeats expire on their own.

**How do recommendations work?**
The `video.watched` events feed a recommendation pipeline. It combines "people who watched X also watched Y" (collaborative filtering) with "similar genre and cast" (content-based) and a trained model. A nightly batch job computes the top picks per user and stores them in Redis for 24 hours.

**What if a whole region goes down?**
Run in several regions. S3 replicates video across regions, the relational database streams to a standby in another region, and Cassandra replicates across data centres. DNS health checks move traffic to the healthy region within minutes. The CDN keeps serving whatever it already has cached, which is most of the traffic, so many viewers won't notice.

**How do you track how well playback is going?**
The player sends events (started, paused, finished, buffering, quality switch, error) to Kafka. A stream processor like Flink aggregates them into dashboards: concurrent viewers, buffering ratio, CDN hit rate, top titles by region. Raw events land in an S3 data lake for later analysis.

**How do offline downloads work?**
The mobile app downloads the encrypted segments plus a license that expires, for example after 30 days or when the subscription ends. Without a valid license, the files on the phone won't play.

**How do thumbnails stay fast?**
Generate a few sizes per image, serve WebP (about 30% smaller than JPEG) through the CDN, and load them lazily as the user scrolls.

**How would live streaming change this design?** *(extra)*
You can't transcode ahead of time. The encoder and chunker run continuously on the incoming feed, segments are shorter (a few seconds or less), the manifest keeps changing, and the CDN must cache very fresh content. Latency targets change from "starts in 2 seconds" to "a few seconds behind real life".

**Is the same bitrate ladder right for every title?** *(extra)*
No. A cartoon with flat colours looks perfect at a much lower bitrate than an action movie. Netflix's "per-title encoding" analyses each title and picks its own set of bitrates, which saves a lot of bandwidth.

---

## What is Expected at Each Level? *(extra)*

**Mid-level (E4).** Mostly breadth. Clear requirements, API and entities, and a working high-level design that separates the API servers from video delivery: blob storage for the files, a manifest from the Play Service, the player fetching segments. Knowing that videos are transcoded into several resolutions and chunked. It's fine if the interviewer drives the deep dives.

**Senior (E5).** Move quickly through the high-level design, then go deep on **at least two** of: adaptive bitrate streaming (including the keyframe detail), CDN design, the transcoding pipeline, and search with CDC. Explain why money needs strong consistency and everything else doesn't, and handle the payment webhook and idempotency properly.

**Staff+ (E6+).** Go deep on **three or more** areas and spot problems before being asked: the bandwidth numbers that force a CDN, launch-day cache misses, dual writes drifting, the outbox problem, cost levers like codecs and storage tiers. Bring real-world experience. The interviewer should only need to steer, not lead.

---

## Common Mistakes

- Streaming video bytes through the application servers instead of from a CDN.
- Transcoding inside the upload request instead of in an asynchronous, queue-based pipeline.
- Forgetting that adaptive switching needs a keyframe at the start of every segment.
- Storing one resolution only, or one big file per title.
- Writing every progress heartbeat straight to a relational database.
- Searching with `LIKE '%...%'` on the main database.
- Marking a subscription active on the client's word, or without an idempotency check on the payment webhook.
- Taking `userId` or the price from the request body.
- *(extra)* Treating the whole system as strongly consistent. Only payments and subscriptions need it.
- *(extra)* Spending time on recommendations before playback works.

---

## Real-World Trivia *(extra)*

Nice to drop in at senior or staff level. Don't build your answer around it.

- **Open Connect** is Netflix's own CDN. Its cache appliances sit inside internet providers' networks and are filled during quiet hours with what's likely to be watched next.
- Netflix popularised **per-title encoding** in 2015, choosing a separate bitrate ladder for each title instead of one fixed ladder for everything.
- Netflix built **Chaos Monkey**, which randomly shuts down production servers to prove the system survives failures.
- Netflix is one of the largest users of **Cassandra**, and runs its own caching layer, **EVCache**, built on memcached.

<!-- QUIZ-START -->

---

## Quiz & Flashcards <a id="quiz-and-flashcards"></a>

> Also available as a separate file: [05-netflix-quiz.md](05-netflix-quiz.md). All topics together: [00-all-topics-quiz.md](00-all-topics-quiz.md). Click each item to reveal the answer.

### Flashcards

<details><summary><b>1.</b> What are the four core functional requirements?</summary>

Users can create an account and subscribe, creators can upload titles with metadata, users can search by title or name, and users can watch in a resolution that suits their device and network with little buffering.

</details>

<details><summary><b>2.</b> Which part of the system needs strong consistency, and which parts can be eventually consistent?</summary>

Subscriptions and payments need strong consistency, so a paying user gets access and nobody is charged twice. Browsing, search and video metadata can be eventually consistent.

</details>

<details><summary><b>3.</b> What peak bandwidth do the numbers give, and what does it force?</summary>

About 2M concurrent streams at 5 Mbps, which is roughly 10 Tbps. No fleet of app servers can push that, so video must come from a CDN.

</details>

<details><summary><b>4.</b> Roughly how much storage does the catalogue need?</summary>

About 40 GB per one-hour title (original plus all resolutions), so 10k titles come to about 400 TB. Plain blob storage handles that.

</details>

<details><summary><b>5.</b> Why is video metadata stored in MongoDB and users in MySQL?</summary>

Movies, episodes and documentaries carry different fields, so a flexible document schema avoids migrations. Users, plans, subscriptions and payments need transactions, so they go in a relational database.

</details>

<details><summary><b>6.</b> What does the Play Service return when the user presses play?</summary>

It checks the subscription, then returns a signed manifest URL (and an optional `resumeFrom`). It does not send any video bytes.

</details>

<details><summary><b>7.</b> What is a manifest file?</summary>

A small text file that lists every available resolution with its bitrate and, for each one, the URLs of its segments. The player reads it and downloads segments directly.

</details>

<details><summary><b>8.</b> What is the difference between transcoding, encoding and chunking?</summary>

Transcoding converts the video into other sizes (4K, 1080p, 720p...). Encoding compresses it with a codec like H.264 or H.265 at a chosen bitrate. Chunking cuts each version into 2 to 10 second segments plus a manifest.

</details>

<details><summary><b>9.</b> Why must every segment start with a keyframe?</summary>

A keyframe is a full picture that doesn't depend on earlier frames. Aligned keyframes at every segment boundary in every resolution let the player switch quality cleanly without glitches.

</details>

<details><summary><b>10.</b> How does the player decide which resolution to fetch next?</summary>

It measures throughput (segment size divided by download time) and checks its buffer, then picks a resolution that fits. If the buffer drops below about 10 seconds it steps down early.

</details>

<details><summary><b>11.</b> HLS vs DASH: what are the manifest formats and where does each play?</summary>

HLS (Apple) uses `.m3u8` and plays natively on Safari and iOS. DASH (MPEG open standard) uses `.mpd` and plays on Chrome, Firefox and Edge, but not Safari.

</details>

<details><summary><b>12.</b> What does an origin shield do?</summary>

It is a middle cache between CDN edges and S3. When many edges miss on the same segment, it turns those into a single origin request, cutting origin load by about 90%.

</details>

<details><summary><b>13.</b> Why does the Play Service hand out a signed CDN URL?</summary>

The signature proves the URL came from us and it expires after about 4 hours, so people can't share or hotlink it.

</details>

<details><summary><b>14.</b> Why are spot instances fine for transcoding?</summary>

Transcoding is a batch job and every job is safe to retry, because output paths are fixed by videoId, resolution and segment number. An interruption just means a retry that overwrites the same files.

</details>

<details><summary><b>15.</b> What is the problem with the app writing to both the metadata DB and Elasticsearch?</summary>

It is a dual write. If one write fails, the two drift apart and search quietly shows stale or missing titles.

</details>

<details><summary><b>16.</b> What does CDC give the search design?</summary>

Change data capture streams every change in the metadata DB into Kafka, and an indexer updates Elasticsearch. The DB stays the single source of truth and new titles are searchable within a second or two.

</details>

<details><summary><b>17.</b> Why is an idempotency check needed on the payment webhook?</summary>

Gateways retry webhooks. If we already processed that `paymentId`, we return 200 and stop, so the user isn't given a duplicate subscription or charged twice.

</details>

<details><summary><b>18.</b> What is a transactional outbox and why is it needed here?</summary>

Saving to the DB and then publishing to Kafka are two steps, and a crash between them loses the event. The outbox writes the event to a table in the same transaction, and a separate process publishes it.

</details>

<details><summary><b>19.</b> How many writes per second do resume heartbeats create at peak?</summary>

2M concurrent viewers sending one heartbeat every 10 seconds is about 200k writes per second, far too much for a single relational database.

</details>

<details><summary><b>20.</b> What separates a Staff+ candidate from a Senior one in this interview?</summary>

Senior goes deep on at least two areas and handles the payment flow correctly. Staff+ goes deep on three or more and raises problems like bandwidth, launch-day misses, dual writes, the outbox and cost before being asked.

</details>

### Quiz

**1. Where should video segments be downloaded from in the final design?**

- A) From the Play Service, which streams them over HTTP
- B) From the nearest CDN edge, which falls back to S3 on a miss
- C) Directly from the Video Metadata DB
- D) From the API Gateway, which caches them

<details><summary>Answer</summary>

**B.** Our servers only hand out a manifest; the player pulls segments from the CDN. Streaming through the Play Service (A) is a listed common mistake because app servers can't push 10 Tbps.

</details>

**2. A user pays, then closes the app before it reports back. In the "trust the client" design, what happens?**

- A) The webhook activates the subscription anyway
- B) The user is charged twice on next login
- C) The user paid but never gets access, and anyone could fake the "payment done" call
- D) The payment gateway automatically refunds the user

<details><summary>Answer</summary>

**C.** The server only learns about the payment from the client, so a closed app means no activation, and the call is easy to fake. A (webhook) is the great solution, not part of the bad one.

</details>

**3. Why is `WHERE title LIKE '%incep%'` a bad search approach?**

- A) A leading wildcard can't use an index, so every search scans every title, with no typo tolerance or ranking
- B) MongoDB does not support string comparison
- C) It returns results too quickly to cache
- D) It only works on numeric fields

<details><summary>Answer</summary>

**A.** The leading wildcard forces a full scan and gives no fuzzy matching or ranking. B is wrong; the issue is performance and quality, not missing support.

</details>

**4. The interviewer asks: "A big new season drops at midnight. What do you do?"**

- A) Disable the CDN so everyone gets the freshest copy from S3
- B) Transcode the episodes on demand when the first viewer presses play
- C) Switch search to strong consistency
- D) Pre-warm the CDN with the first episodes, scale API servers ahead, and preload the next episode's first segments

<details><summary>Answer</summary>

**D.** We know the launch time, so we push segments to edges early and avoid a stampede of misses on the origin. A would do the opposite and overload one S3 region.

</details>

**5. In the "good" upload solution (single worker off a queue), what is the main remaining problem?**

- A) The upload request times out after an hour
- B) One worker does all five resolutions one after another, and if it dies near the end the whole job restarts
- C) Raw files cannot be stored in S3
- D) Kafka can't hold events with a videoId

<details><summary>Answer</summary>

**B.** The queue fixes timeouts, but the work is serial and not resumable. A is the problem of the bad (inline) solution, which the queue already solves.

</details>

**6. Which plan rule does the Play Service enforce besides "is the subscription active"?**

- A) The user's preferred subtitle language
- B) Which CDN edge the user must use
- C) The plan's maximum resolution and maximum concurrent screens
- D) The codec the creator uploaded with

<details><summary>Answer</summary>

**C.** Plans define max resolution (Basic 720p, Standard 1080p, Premium 4K) and `max_screens`. B is wrong because DNS picks the nearest edge, not the plan.

</details>

**7. Why is the "great" resume design Redis plus batched writes to Cassandra, rather than Cassandra alone?**

- A) Redis absorbs the frequent heartbeats in memory, and Cassandra gets one batch every 60 seconds instead of a disk write per heartbeat
- B) Cassandra cannot handle writes at all
- C) Redis is the long-term source of watch history
- D) It makes progress strongly consistent

<details><summary>Answer</summary>

**A.** Most heartbeats are overwritten 10 seconds later, so keeping the hot position in Redis avoids wasted disk writes. B is wrong: Cassandra handles the load (that's the good solution), it's just wasteful.

</details>

**8. What is the trade-off accepted in the Redis-plus-Cassandra resume design?**

- A) Users must re-subscribe if Redis restarts
- B) Search results become stale
- C) Every resume reads from Cassandra
- D) If Redis crashes, up to a minute of positions can be lost

<details><summary>Answer</summary>

**D.** Batching every 60 seconds means a crash can lose the last minute; replicas and AOF make it rare. C is wrong because resume reads come from Redis.

</details>

**9. Why does the "good" synchronous payment solution fall short?**

- A) It never calls the payment gateway
- B) It stores payments in MongoDB
- C) 3-D Secure can't finish in one request, a crash after charging loses the subscription, and client retries can double-charge
- D) It trusts the client's price

<details><summary>Answer</summary>

**C.** Charging inside the request breaks on extra user steps, crashes and retries. D describes a separate mistake (prices always come from the plan), not this solution's weakness.

</details>

**10. In the great payment flow, what is written in one transaction?**

- A) The user's subscription status and the welcome email
- B) The ACTIVE subscription row and the payment record
- C) The Kafka event and the Elasticsearch index
- D) The payment intent and the client token

<details><summary>Answer</summary>

**B.** Subscription and payment are saved together so either both happen or neither does. A is wrong: the user record and email are updated later by a Kafka consumer and may lag a second.

</details>

**11. A user on 8 Mbps Wi-Fi drops to 3 Mbps mid-episode. What should the ABR player do?**

- A) Fetch the 480p version of the next segment and keep playing
- B) Pause and re-download the whole file at a lower bitrate
- C) Stay on 1080p and wait for the buffer to refill
- D) Ask the Play Service for a new manifest URL

<details><summary>Answer</summary>

**A.** The player switches resolution at the next segment boundary, so playback continues with a softer picture. C would drain the buffer and cause rebuffering.

</details>

**12. Why is Netflix's catalogue described as two different problems?**

- A) Search and recommendations need different databases
- B) Mobile and TV clients use different codecs
- C) Uploads and payments run in different regions
- D) A small read-heavy catalogue with a correct payment flow, versus a huge volume of video bytes that should never pass through our servers

<details><summary>Answer</summary>

**D.** Metadata is about 50 MB while video is about 400 TB and 10 Tbps at peak, so they need very different designs. A is wrong; recommendations are out of scope.

</details>

**13. How does the design enforce "2 screens at once" on the Standard plan?**

- A) Limit the number of devices that can register an account
- B) Rate-limit the API Gateway to two requests per second
- C) Track active playback sessions refreshed by heartbeats, and return 403 on play if the count already equals `max_screens`
- D) Give each signed URL a single-use token

<details><summary>Answer</summary>

**C.** Active sessions are counted on each play request and stale ones expire when heartbeats stop. A is wrong because the limit is on concurrent playback, not registered devices.

</details>

**14. Which caching rule fits video segments on the CDN?**

- A) Cache them for a long time (24 hours or more) with LRU eviction, and don't gzip them
- B) Cache them for 10 seconds because they change often
- C) Compress them with Brotli before caching
- D) Never cache them; only cache manifests

<details><summary>Answer</summary>

**A.** Segments never change once written and are already compressed, so long TTLs and no extra compression make sense. C is wrong: only manifests benefit from gzip or Brotli.

</details>

**15. The interviewer asks how to cut costs. Which answer best matches the doc?**

- A) Store only the 4K version and downscale on the client
- B) Raise the CDN hit rate, use H.265 or AV1, make 4K only for likely titles, tier old titles to cheaper storage, and use spot instances
- C) Serve all traffic from S3 to avoid CDN bills
- D) Drop adaptive streaming and keep one bitrate per title

<details><summary>Answer</summary>

**B.** Bandwidth dominates, so hit rate and better codecs are the main levers, plus storage tiers and spot capacity. C would be slower and couldn't handle 10 Tbps.

</details>

<!-- QUIZ-END -->
