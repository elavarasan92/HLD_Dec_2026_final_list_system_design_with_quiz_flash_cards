# Design Dropbox

> Based on the [Hello Interview Dropbox breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/dropbox) and the [video walkthrough](https://youtu.be/_UZ1ngy-kOI). Short version: [11-dropbox-recap.md](11-dropbox-recap.md).
>
> Sections marked *(extra)* go beyond the original breakdown. They cover follow-up questions interviewers like to ask and a few production details. Treat them as bonus material.

**Difficulty:** Easy

---

## Understanding the Problem

**What is Dropbox?** Dropbox is a cloud file storage service. You put files in it, and you can get them back from any device, share them with other people, and have them stay in sync everywhere.

There's one backend and many kinds of clients: a web browser, a mobile app, and a desktop app that watches a local folder.

### Functional Requirements

Start the interview by agreeing on what we're building. For a product like this, functional requirements are the "Users should be able to..." statements. Pick the core few and park the rest "below the line".

**Core requirements**

1. Users should be able to upload a file from any device.
2. Users should be able to download a file from any device.
3. Users should be able to share a file with other users and see the files shared with them.
4. Users' files should sync automatically across their devices.

**Below the line (out of scope)**

- Editing files inside the product.
- Previewing files without downloading them.

Designing blob storage itself (how S3 works under the hood) is a separate interview question. Here we just use it.

*(extra)* Good clarifying questions to ask up front:

- Is there a maximum file size? Yes, 50 GB. That single number drives the biggest deep dive.
- Do we need version history? No, but we shouldn't design ourselves into a corner.
- Does sharing mean "with specific people" or "public link"? Specific people, by email, like Google Drive.

### Non-Functional Requirements

Non-functional requirements are the "The system should..." statements. They describe qualities, not features, and they drive the deep dives later.

**Core requirements**

1. The system should be **highly available**, choosing availability over consistency.
2. The system should support **files up to 50 GB**.
3. The system should be **secure and reliable**. If a file gets lost or corrupted, we should be able to recover it.
4. Upload, download and sync should be **as fast as possible** (low latency).

**Below the line (out of scope)**

- A storage quota per user.
- File versioning.
- Virus and malware scanning.

A lot of candidates get the CAP choice wrong here. You only pick consistency when a stale read would actually break something, like two people buying the last share of a stock. For Dropbox, if someone in Germany uploads a file and a colleague in the US doesn't see it for a few seconds, nothing bad happens. So we pick availability.

### Back-of-the-envelope numbers *(extra)*

You don't need to be precise. The point is to see where the pain is.

- The source does one useful bit of math: a **50 GB file over a 100 Mbps connection takes about 4,000 seconds, a bit over an hour**. No single HTTP request should live that long. This is why chunking matters.
- Many gateways cap the request body far below that. Amazon API Gateway, for example, stops at **10 MB**. So big files physically can't go through our API layer.
- Metadata is tiny (a few hundred bytes per file) next to the file bytes. That tells us to split the system into a small **control plane** (metadata, permissions, URLs) and a huge **data plane** (the bytes themselves), and keep our servers out of the data plane.

---

## The Set Up

### Planning the Approach

For product-style questions like this, the plan is simple. Build the design one functional requirement at a time. Once they all work, use the non-functional requirements to pick the deep dives.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| Core entities | ~2 min |
| API | ~5 min |
| High-level design | ~10–15 min |
| Deep dives | ~10–15 min |

### Core Entities

This one is short. We don't need columns yet, just enough to agree with the interviewer on the nouns.

1. **File**: the raw bytes users upload, download and share.
2. **FileMetadata**: information about a file, such as its name, size, MIME type and who uploaded it.
3. **User**: someone using the system.

#### Data model *(extra)*

If the interviewer wants columns, this is where we'll end up after the deep dives:

```text
file_metadata (fileId PK, name, size, mimeType, uploadedBy, status: uploading | uploaded,
               s3Url, fingerprint, chunks: [{ id, partNumber, etag, status }], updatedAt)
shared_files  (userId PK, fileId SK)
users         (id, email, name)
```

A few details that pay off later:

- `fileId` is a UUID, while `fingerprint` is a hash of the content. They're different things (see Deep Dive 1).
- `status` lets us tell half-finished uploads apart from real files.
- `updatedAt` is what the sync endpoint filters on.

### API

We need roughly one endpoint per functional requirement. It's worth telling the interviewer up front: "I'll sketch simple APIs now and come back to change them." Upload and download in particular will change a lot.

**Upload a file.** The first, naive version sends the file and its metadata together.

```text
POST /files
Body: { File, FileMetadata }
```

**Download a file.**

```text
GET /files/{fileId} -> File & FileMetadata
```

**Share a file.** We pass the people we want to share with.

```text
POST /files/{fileId}/share
Body: { User[] }
```

**Get remote changes.** For sync, a device needs to ask "what changed since I last looked?"

```text
GET /files/changes?since={timestamp} -> ChangeEvent[]
```

Each `ChangeEvent` holds the `fileId`, what kind of change it was (created, updated or deleted) and the new metadata. Passing `since` means the device only gets what's new.

> **Don't trust the client.** Never take the `userId` from the request body or a custom header, since anyone can fake those. Get the user from the session token or JWT, and check that user is allowed to touch the file they're asking about.

---

## High-Level Design

We'll build this one requirement at a time.

### 1) Users can upload a file from any device

Storing a file means answering two questions: where do the **bytes** go, and where does the **metadata** go?

**Metadata** goes in a database. The source picks **DynamoDB**, a managed NoSQL store from AWS. Our metadata has few relationships and the main query is "give me this user's files", so it fits well. PostgreSQL would be just as fine. Don't spend long on this choice.

```text
{ "id": "123", "name": "file.txt", "size": 1000, "mimeType": "text/plain", "uploadedBy": "user1" }
```

For the **bytes**, there are three options.

#### Bad solution: store files on the File Service's local disk

**Approach.** The client sends the file and metadata to `POST /files`. Our backend, the **File Service**, writes the file to its own file system and saves the metadata in the database.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    UP["Uploader"]
    GW["API Gateway &<br/>Load Balancer<br/>- routing<br/>- authentication<br/>- rate limiting"]
    FS["File Service<br/>Store File in Local File<br/>System"]
    subgraph DB["File Metadata DB"]
        FM["FileMetata<br/>- fileId<br/>- name<br/>- size<br/>- mimeType<br/>- uploadedBy"]
    end
    UP --> GW
    GW --> FS
    FS --> DB
```

**Challenges.** As files pile up, we keep buying disks or adding servers and have to figure out which server holds which file. Worse, if that server dies, every file on it is gone or unreachable. Luckily this problem is already solved: blob storage.

#### Good solution: the File Service forwards files to blob storage

**Approach.** The client still uploads to our backend, but the backend now pushes the bytes into **blob storage** like Amazon S3 or Google Cloud Storage, and saves the metadata with a link to the object. Blob storage scales for us, keeps copies, and survives our servers going down. We also get bonus features like lifecycle rules and versioning, if we ever need them.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    UP["Uploader"]
    GW["API Gateway &<br/>Load Balancer<br/>- routing<br/>- authentication<br/>- rate limiting"]
    FS["File Service"]
    S3[("S3<br/>- Stores the actual file")]
    subgraph DB["File Metadata DB"]
        FM["FileMetata<br/>- fileId<br/>- name<br/>- size<br/>- mimeType<br/>- uploadedBy<br/>- s3Url (link to file in s3)"]
    end
    UP --> GW
    GW --> FS
    FS -->|"1"| S3
    FS -->|"2"| DB
```

**Challenges.** Two problems. First, the file and the metadata are written in two places, so one can succeed while the other fails. We need to make sure we only keep metadata for files that really made it into storage, and the other way round. Second, every file travels twice: once into our server and once out to S3. That's wasted time and bandwidth.

#### Great solution: upload straight to blob storage with a presigned URL

**Approach.** Let the client send the bytes directly to S3. Our backend hands out a **presigned URL**: a link that carries a signature giving permission to write one specific object for a short time. The File Service creates it locally with its AWS credentials. It doesn't even need to call S3 to do that.

Upload is now three steps instead of one:

1. The client asks for an upload URL. The File Service saves the metadata with status **uploading** and returns the presigned URL.

   ```text
   POST /files/presigned-url -> PresignedUrl
   Body: { FileMetadata }
   ```

2. The client sends a `PUT` with the file as the body directly to that URL.
3. When the object is stored, **S3 Event Notifications** tell our backend, and the File Service flips the status to **uploaded**.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    UP["Uploader"]
    GW["API Gateway &<br/>Load Balancer<br/>- routing<br/>- authentication<br/>- rate limiting"]
    FS["File Service<br/>- generate presignedUrl"]
    S3[("S3<br/>- Stores the actual file")]
    subgraph DB["File Metadata DB"]
        FM["FileMetata<br/>- fileId<br/>- name<br/>- size<br/>- mimeType<br/>- uploadedBy<br/>- status<br/>- s3Url (link to file in s3)"]
    end
    UP --> GW
    GW --> FS
    FS --> DB
    UP -->|"Upload file directly to<br/>S3 via pre-signed URL"| S3
    S3 -->|"s3 Notification on<br/>completed upload"| FS
```

How it works:

1. The user picks a file. The client calls `POST /files/presigned-url` with the metadata.
2. The API Gateway authenticates and rate-limits the request, then forwards it to the File Service.
3. The File Service saves the metadata with status **uploading**, signs a URL and returns it.
4. The client uploads the bytes straight to S3 using that URL. Our servers never see them.
5. S3 sends a notification when the upload finishes, and the File Service marks the file **uploaded**.

This is the general **handling large blobs** pattern: keep application servers out of the byte path, use signed URLs for permission, and (as we'll see) chunk for reliability.

### 2) Users can download a file from any device

Same idea in reverse. Again, three options.

#### Bad solution: download through the backend

**Approach.** The File Service pulls the file from S3 and then streams it to the client. This is what most candidates suggest first.

**Challenges.** The file moves twice again, which is slow and costs bandwidth.

#### Good solution: download straight from blob storage with a presigned URL

**Approach.** The client asks for a short-lived presigned **download** URL, then fetches the file from S3 directly.

```text
GET /files/{fileId}/presigned-url -> PresignedUrl
```

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    UP["Uploader"]
    DL["Downloader"]
    GW["API Gateway &<br/>Load Balancer<br/>- routing<br/>- authentication<br/>- rate limiting"]
    FS["File Service<br/>- generate presignedUrl"]
    S3[("S3<br/>- Stores the actual file")]
    subgraph DB["File Metadata DB"]
        FM["FileMetata<br/>- fileId<br/>- name<br/>- size<br/>- mimeType<br/>- uploadedBy<br/>- status<br/>- s3Url (link to file in s3)"]
    end
    UP --> GW
    DL --> GW
    GW --> FS
    FS --> DB
    UP -->|"Upload file directly to<br/>S3 via pre-signed URL"| S3
    S3 -->|"s3 Notification on<br/>completed upload"| FS
    DL -->|"Download via presigned Url<br/>directly from S3"| S3
```

**Challenges.** This is almost optimal. The catch is distance. The bucket lives in one region, so users on the other side of the world get slow downloads.

#### Great solution: serve downloads from a CDN

**Approach.** Put a **CDN** (content delivery network) like CloudFront in front of S3. A CDN is a set of servers around the world that keep copies of popular files and serve each user from the closest one. The File Service now hands out a **CDN signed URL** instead of an S3 one. On the first request the CDN fetches the file from S3 (a cache miss). After that, nearby users get it from the edge (a cache hit).

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    UP["Uploader"]
    DL["Downloader"]
    GW["API Gateway &<br/>Load Balancer<br/>- routing<br/>- authentication<br/>- rate limiting"]
    FS["File Service<br/>- generate presignedUrl"]
    S3[("S3<br/>- Stores the actual file")]
    CDN["CDN<br/>- Cache frequently accessed files"]
    subgraph DB["File Metadata DB"]
        FM["FileMetata<br/>- fileId<br/>- name<br/>- size<br/>- mimeType<br/>- uploadedBy<br/>- status<br/>- s3Url (link to file in s3)"]
    end
    UP --> GW
    DL --> GW
    GW --> FS
    FS --> DB
    UP -->|"Upload file directly to<br/>S3 via pre-signed URL"| S3
    S3 -->|"s3 Notification on<br/>completed upload"| FS
    DL -->|"Download File"| CDN
    CDN --> S3
```

How it works:

1. The client calls `GET /files/{fileId}/presigned-url`.
2. The File Service checks the user can read the file, then returns a short-lived signed CDN URL.
3. The client downloads from the nearest CDN edge. If the edge doesn't have it, it pulls it from S3 once and keeps it.

**Challenges.** CDNs aren't cheap. So be choosy: set `Cache-Control` headers to decide how long files stay cached, and invalidate the cache when a file is updated or deleted. That way we pay to cache popular files, not the ones nobody opens.

### 3) Users can share a file with other users

We'll share by email, like Google Drive, and assume users are already logged in. The interesting part is making "show me everything shared with me" fast.

#### Bad solution: a share list on the file's metadata

**Approach.** Add a `sharelist` array of user IDs to each file's metadata. On share, add the user. On download, check they're in the list.

```text
{ "id": "123", "name": "file.txt", ..., "uploadedBy": "user1", "sharelist": ["user2", "user3"] }
```

**Challenges.** "My files" is easy with an index on `uploadedBy`. But "files shared with me" means scanning every file's share list to see if I'm in it. That gets very slow.

#### Good solution: also keep a reverse mapping in a cache

**Approach.** Keep the `sharelist`, and add a reverse lookup from user to the files shared with them, such as `user1: ["fileId1", "fileId2"]`. Opening the app becomes a single key lookup.

**Challenges.** Now two copies of the same fact must agree. The easy fix is to store the reverse mapping in the same database and update both in one transaction.

#### Great solution: a separate SharedFiles table

**Approach.** Normalize it. Drop `sharelist` and create a **SharedFiles** table with one row per (user, file) pair. In DynamoDB, `userId` is the partition key and `fileId` the sort key. In SQL it's a composite primary key on both. "Files shared with me" is a simple query on `userId`, and there's only one copy of the truth to keep correct.

```text
| userId (PK) | fileId (SK) |
|-------------|-------------|
| user1       | fileId1     |
| user1       | fileId2     |
| user2       | fileId3     |
```

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    UP["Uploader"]
    DL["Downloader"]
    GW["API Gateway & Load<br/>Balancer<br/>- routing<br/>- authentication<br/>- rate limiting"]
    FS["File Service"]
    S3[("S3<br/>- Stores the actual file")]
    CDN["CDN<br/>- Cache frequently accessed files"]
    subgraph DB["File Metadata DB"]
        FM["FileMetata<br/>- fileId<br/>- name<br/>- size<br/>- mimeType<br/>- uploadedBy<br/>- status<br/>- s3Url (link to file in s3)"]
        SF["SharedFiles<br/>- userId (PK)<br/>- fileId"]
    end
    UP --> GW
    DL --> GW
    GW --> FS
    FS --> DB
    UP -->|"Upload file directly to<br/>S3 via pre-signed URL"| S3
    S3 -->|"s3 Notification on<br/>completed upload"| FS
    DL -->|"Download File"| CDN
    CDN --> S3
```

How it works:

1. The owner calls `POST /files/{fileId}/share` with the people to share with.
2. The File Service checks the caller owns the file, looks up each user by email, and writes one SharedFiles row per user.
3. When a user opens the app, the File Service lists their own files (by `uploadedBy`) and the files shared with them (by `userId` in SharedFiles).
4. On download, the same table is our permission check before we hand out a URL.

**Challenges.** Querying through an index is a touch slower than a single key lookup. That's a fair price for not having to keep two lists in sync.

### 4) Users' files sync automatically across devices

Each device keeps a local copy of the files, and the cloud keeps the master copy. So sync runs in two directions: **local to remote** and **remote to local**.

**Local to remote.** The remote copy is the source of truth, so local edits should get there fast. A sync agent on the device:

1. Watches the local Dropbox folder using the operating system's file events (FileSystemWatcher on Windows, FSEvents on macOS).
2. Puts any changed file on a local upload queue.
3. Uploads it with our normal upload API, along with updated metadata.
4. Resolves conflicts with **last write wins**: if two people edit the same file, the newest edit is kept.

Versioning is out of scope, but in a real system you wouldn't overwrite the only copy. You'd write the new file (or just its new chunks) and move a version pointer in the metadata.

**Remote to local.** Devices need to find out when something changed in the cloud. Two options:

1. **Polling.** Every so often the device asks "anything new since my last sync?" The server looks for files this user can see whose `updatedAt` is newer. Simple, but slow to notice changes and wasteful when nothing changed.
2. **WebSocket or SSE.** The server keeps a connection open and pushes a message when something changes. Real-time, but more moving parts.

We'll use **both**. Each device keeps **one** WebSocket (or SSE) connection, not one per file. The server pushes change events for any file the user can access, so sync feels instant. Connections drop, though, and messages get lost. So the device also polls `GET /files/changes?since=...` every few minutes as a safety net. Push gives speed and polling makes sure nothing is missed.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    UP["Uploader<br/>- Watch for changes and<br/>upload to remote"]
    DL["Downloader<br/>- poll for changes in<br/>remote and sync"]
    GW["API Gateway & Load<br/>Balancer<br/>- routing<br/>- authentication<br/>- rate limiting"]
    FS["File Service"]
    S3[("S3<br/>- Stores the actual file")]
    CDN["CDN<br/>- Cache frequently accessed files"]
    subgraph DB["File Metadata DB"]
        FM["FileMetata<br/>- fileId<br/>- name<br/>- size<br/>- mimeType<br/>- uploadedBy<br/>- status<br/>- s3Url (link to file in s3)"]
        SF["SharedFiles<br/>- userId (PK)<br/>- fileId"]
    end
    UP --> GW
    DL --> GW
    GW -->|"getPresignedUrl()"| FS
    FS --> DB
    UP -->|"Upload file directly to<br/>S3 via pre-signed URL"| S3
    S3 -->|"s3 Notification on<br/>completed upload"| FS
    DL -->|"Download File"| CDN
    CDN --> S3
```

How it works:

1. The user saves a file on their laptop. The sync agent notices and queues it.
2. The agent uploads it through the presigned URL flow from step 1. S3 notifies the File Service, which updates the metadata and `updatedAt`.
3. The File Service pushes a change event over the WebSocket to the user's other devices (and anyone the file is shared with).
4. Each of those devices downloads the new version through the CDN.
5. If a device missed the push, its next `GET /files/changes?since=...` poll catches it.

### Tying it all together

At this point every functional requirement works. The pieces:

- **Uploader**: any client that sends files (web, mobile, desktop). It also spots local changes and pushes them up.
- **Downloader**: any client that fetches files. It can be the same app as the uploader. It also notices remote changes and pulls them down.
- **API Gateway & Load Balancer**: routes requests, terminates SSL, rate-limits and validates requests.
- **File Service**: the control plane. Reads and writes metadata and signs URLs. It never touches file bytes.
- **File Metadata DB**: file metadata plus the SharedFiles table, which doubles as our permission check.
- **S3**: where the bytes live.
- **CDN**: caches files near users and serves downloads through signed URLs.

---

## Potential Deep Dives

Now we use the non-functional requirements to harden the design. At mid-level the interviewer may drive. At senior and staff, you should bring these up yourself.

### 1) How do we support large files (up to 50 GB)?

This is the heart of the problem, and where most of the interview time usually goes. Start from the user's point of view. Two things matter:

1. **Progress.** The user wants to see how far along the upload is and how long is left.
2. **Resume.** If the Wi-Fi drops or they close the laptop at 49 GB, they should continue from there, not start over.

Why a single big `POST` can't work:

- **Timeouts.** At 100 Mbps a 50 GB upload takes over an hour. Servers and clients will time out long before.
- **Size limits.** Browsers, servers and gateways cap request size. Amazon API Gateway, which we use, allows only 10 MB, and you can't raise it.
- **Network drops.** One blip and the whole upload starts again.
- **No feedback.** The user stares at a spinner for an hour.

The fix is **chunking**: split the file into pieces of about **5–10 MB** and upload them one by one or several at a time. The splitting has to happen **on the client**. A common mistake is chunking on the server, but by then the whole file has already been uploaded in one go, so it doesn't help.

Progress is now easy: count finished chunks. For resume, we need to remember which chunks are done. We'll store that on the FileMetadata record:

```text
{
  "id": "123", "name": "file.txt", "size": 1000, "mimeType": "text/plain",
  "uploadedBy": "user1", "status": "uploading",
  "chunks": [
    { "id": "chunk1", "status": "uploaded" },
    { "id": "chunk2", "status": "uploading" },
    { "id": "chunk3", "status": "not-uploaded" }
  ]
}
```

On resume, the client reads this list and only sends the chunks that aren't done. The real question is: **how do we keep `chunks` accurate?**

#### Bad solution: let the client report chunk status

**Approach.** The client uploads each chunk to S3. When S3 says OK, the client tells our backend.

```text
PATCH /files/{fileId}/chunks
Body: { "chunks": [ { "id": "chunk1", "status": "uploaded" } ] }
```

**Challenges.** We're trusting the client. A buggy or malicious client could mark every chunk as uploaded without sending anything. They'd only break their own file, but we'd end up with inconsistent data that's painful to debug.

#### Great solution: trust but verify with ETags

**Approach.** S3 doesn't send event notifications for individual parts of a multipart upload, only when the whole object is finished. So we use S3's multipart API directly. Each uploaded part comes back with an **ETag** (a hash S3 returns as a receipt for that part). The client includes the ETag in its `PATCH`. That gives the user instant progress updates. Before we mark anything as truly uploaded, the backend checks with S3's **ListParts** API, which returns every uploaded part and its ETag in one call. We accept what the client says for the progress bar, but we confirm with S3 before we rely on it.

**Challenges.** A few more calls between our backend and S3, and a bit more state to manage. Worth it for a correct `chunks` list.

#### Identifying files and chunks: fingerprints

When resuming, we first need to answer: have I tried to upload this file before, and if so, which chunks made it? The file name can't answer that, since lots of files share names. We need an ID based on the **content**: a **fingerprint**, which is a hash of the bytes (for example SHA-256). Same bytes give the same fingerprint, no matter the name or who uploads it.

Keep the two IDs separate. The fingerprint identifies the **content**. The `fileId` (a UUID) identifies the **record**. Two users uploading the same file get the same fingerprint but different records. We store the fingerprint as its own field and use it for dedup and resume checks. For resume we also fingerprint **each chunk**, so we know exactly which pieces are already there.

#### Putting the upload flow together

1. The client splits the file into 5–10 MB chunks and fingerprints each chunk and the whole file.
2. It asks the backend whether this user already has a file with that fingerprint. If it exists with status **uploading**, the client fetches the chunk statuses and resumes.
3. If not, it asks to start a multipart upload. The backend calls S3 **CreateMultipartUpload** to get an `uploadId`, signs one presigned URL per part (each URL includes the `uploadId` and part number), saves the metadata as **uploading**, and returns the `uploadId` and URLs.
4. The client uploads each chunk to its URL. After each one it sends a `PATCH` with the chunk status and ETag. The backend checks with **ListParts** before marking that chunk uploaded.
5. When every chunk is uploaded, the backend calls S3 **CompleteMultipartUpload** with the part numbers and ETags. S3 stitches the parts into one object. Only after S3 confirms does the backend mark the file **uploaded**.

Throughout, the client updates the progress bar.

None of this is new. It's exactly what **S3 Multipart Upload** does, and the AWS JavaScript SDK will do the chunking for you. In practice you'd use it. In the interview, though, "I'd use multipart upload" isn't enough on its own. You should be able to explain how it works and how you'd build it yourself. Mentioning it still helps, because it shows hands-on experience.

**Do we need chunked downloads too?** Not really. After CompleteMultipartUpload, S3 holds one normal object, so download is a single signed URL. For huge files, HTTP **Range requests** let the client fetch byte ranges in parallel or pick up a broken download where it stopped. The client doesn't need to know where the original chunks started and ended.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    UP["Uploader<br/>- Chunk file on<br/>client & calculate<br/>fingerprints"]
    FS["File Service<br/>- generate presignedUrl"]
    S3[("S3<br/>- Stores the actual file")]
    subgraph DB["File Metadata DB"]
        FM["FileMetata<br/>- fileId (PK)<br/>- status<br/>- s3Url (link to file in s3)<br/>- chunks: Chunk[]"]
    end
    UP --> FS
    FS --> DB
    UP -->|"Upload file chunks directly to<br/>S3 via pre-signed URL"| S3
    S3 -->|"s3 Notification on<br/>completed upload"| FS
```

### 2) How do we make upload, download and sync as fast as possible?

We already have two speed wins. Downloads come from a **CDN** near the user. Uploads are **chunked**, which also helps speed. Bandwidth is fixed, but sending **several chunks in parallel**, and picking chunk sizes based on network conditions, uses that bandwidth fully.

**Only sync what changed.** Chunks also make sync cheaper. When a file changes, we only send the chunks whose fingerprints changed, not the whole file. This is called **delta sync**.

**Fixed-size chunks break delta sync.** Here's the catch. If chunks are cut every 5 MB, inserting one byte near the start shifts every boundary after it, so every later chunk gets a new fingerprint and we re-upload almost everything. The fix is **content-defined chunking (CDC)**. Instead of cutting at fixed offsets, we slide a **rolling hash** (such as Rabin fingerprinting) over the bytes and cut wherever the hash hits a certain pattern. Because boundaries depend on the content, a small edit only changes the chunks right around it. This is how Dropbox really does delta sync.

**Compression.** Fewer bytes means faster transfers. Because uploads go straight to S3, compression is done entirely on the client: compress before upload, store as-is, decompress after download. Our backend stays out of the byte path.

Only compress when it pays off. Images and videos are already compressed, so a PNG barely shrinks and you just waste CPU. Text compresses very well: a 5 GB text file could drop to 1 GB or less. So the client should decide per file, based on type, size and network speed.

Common algorithms:

- **Gzip**: the oldest and supported everywhere.
- **Brotli**: better ratios than Gzip, especially for text, and every modern browser supports it.
- **Zstandard (zstd)**: much faster than Gzip at similar ratios, and tunable from "fast" to "small". A strong default for client-side compression in a product like this.

One rule: **compress first, then encrypt**. Encrypted data looks random, and random data doesn't compress.

### 3) How do we keep files secure?

Three layers:

1. **Encryption in transit.** HTTPS everywhere. Everyone says this, and that's fine.
2. **Encryption at rest.** Turn on S3 server-side encryption. S3 encrypts each object with a key stored separately, so stolen bytes are useless without the key.
3. **Access control.** The SharedFiles table is our access list. We only hand out download links to users who are on it.

**What if an allowed user posts the link publicly?** This is where signed URLs earn their keep. Download URLs are only valid for a few minutes, say **5 minutes**. Keep in mind a signed URL works like a **bearer token**: whoever holds it, while it's valid, can use it. The short expiry limits the damage but doesn't fully prevent sharing. For stricter cases, tie the URL to an IP address or require an auth cookie alongside it.

Signed URLs work with S3 and with CDNs like CloudFront:

1. **Generate.** Our server builds a signature over the path, an expiry time and any extra rules (like an IP). For CloudFront this uses our private key.
2. **Hand out.** We give the URL to the allowed user, who uses it to fetch the file from the CDN.
3. **Check.** The CDN verifies the signature with the public key we registered, checks expiry and the other rules, and either serves the file or refuses.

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
    UP["Uploader<br/>- Chunk file on<br/>client & calculate<br/>fingerprints"]
    DL["Downloader"]
    GW["API Gateway & Load<br/>Balancer<br/>- routing<br/>- authentication<br/>- rate limiting"]
    FS["File Service<br/>- generate presignedUrl"]
    S3[("S3<br/>- Stores the actual file")]
    CDN["CDN<br/>- Cache frequently accessed files"]
    subgraph DB["File Metadata DB"]
        FM["FileMetata<br/>- fileId (PK)<br/>- name<br/>- size<br/>- mimeType<br/>- uploadedBy<br/>- status<br/>- s3Url (link to file in s3)<br/>- chunks: Chunk[]"]
        SF["SharedFiles<br/>- userId (PK)<br/>- fileId"]
    end
    UP --> GW
    DL --> GW
    GW --> FS
    FS --> DB
    UP -->|"Upload file chunks directly to<br/>S3 via pre-signed URL"| S3
    S3 -->|"s3 Notification on<br/>completed upload"| FS
    DL -->|"Download File"| CDN
    CDN --> S3
```

| Component | What it does |
|---|---|
| Uploader | Chunks files and fingerprints them on the client, watches the local folder, uploads chunks straight to S3 |
| Downloader | Listens for change pushes, polls as a backup, downloads from the CDN |
| API Gateway & Load Balancer | Routing, authentication, rate limiting, SSL termination |
| File Service | Control plane: metadata, permissions, multipart setup, signed S3 and CDN URLs. Never handles bytes |
| File Metadata DB (DynamoDB) | FileMetadata with status and chunk list, plus the SharedFiles table |
| S3 | Stores the file bytes, encrypted at rest. Notifies the File Service when an upload completes |
| CDN (CloudFront) | Serves downloads from the nearest edge through short-lived signed URLs |

### Large file upload, end to end *(extra)*

```mermaid
sequenceDiagram
    autonumber
    participant C as Uploader
    participant FS as File Service
    participant DB as File Metadata DB
    participant S3 as S3
    C->>C: split into chunks and fingerprint each chunk and the file
    C->>FS: does a file with this fingerprint exist for me
    FS->>DB: look up by fingerprint and user
    alt found with status uploading
        FS-->>C: chunk statuses, upload only the missing ones
    else not found
        FS->>S3: CreateMultipartUpload
        S3-->>FS: uploadId
        FS->>DB: save metadata with status uploading
        FS-->>C: uploadId and one presigned URL per part
    end
    loop for each remaining chunk, several in parallel
        C->>S3: PUT chunk to its presigned URL
        S3-->>C: ETag
        C->>FS: PATCH chunk status with ETag
        FS->>S3: ListParts to verify
        FS->>DB: mark chunk uploaded
    end
    FS->>S3: CompleteMultipartUpload with part numbers and ETags
    S3-->>FS: object assembled
    FS->>DB: mark file uploaded
    FS-->>C: push change event to the user's other devices
```

---

## More Follow-up Questions *(extra)*

**Last write wins loses data. Can we do better?**
Yes. Send the version the client started from along with each upload. If the server's version has moved on, don't overwrite. Keep both and save the loser as a "conflicted copy", which is what Dropbox actually does. It needs versioning, which is why it's below the line here.

**How do we dedupe across users?**
Store chunks by their fingerprint. If a chunk with that hash already exists, skip the upload and just point the new file at it. It saves a lot of storage for common files. The downside is that "does this hash exist?" can leak whether someone else has a file, so many systems only dedupe within one account.

**What happens to uploads that never finish?**
They leave orphan parts in S3 and **uploading** rows in the database. An S3 lifecycle rule can abort incomplete multipart uploads after a few days, and a cleanup job can delete metadata stuck in **uploading** past the same deadline.

**Why `since=timestamp` and not something else?**
Clocks on different servers drift, so a timestamp can skip or repeat events. A per-user, always-increasing **cursor** (a sequence number from the metadata store or a change log) is safer. The device stores the last cursor it saw and sends it back.

**How do we notify everyone a file is shared with?**
When a file changes, look up who can see it in SharedFiles and push to each of their connected devices. For a file shared with thousands of people, put the change on a queue and fan out in the background rather than in the request.

**How do we scale the metadata database?**
Partition by `userId` (or `fileId`). DynamoDB does this for us. Most queries are "my files" or "shared with me", which both start from a user, so they stay on one partition.

**How do we support deletes in sync?**
Don't remove the row right away. Mark it deleted (a "tombstone") so the change shows up in `GET /files/changes`. Other devices delete their local copy, and a background job cleans up later.

**What about the reliability requirement?**
S3 copies every object across several availability zones. For extra safety, turn on cross-region replication and S3 versioning, so a bad overwrite or a lost region can still be recovered.

---

## What is Expected at Each Level?

**Mid-level (E4).** Mostly breadth (about 80% breadth, 20% depth). Clear API endpoints and data model, and a working high-level design for upload, download and sharing. You're not expected to know presigned URLs, direct S3 uploads or chunking right away. But when the interviewer asks "you're uploading the file twice, how do we avoid that?" or "how would you show progress and allow resuming?", you should be able to reason your way to an answer with some back and forth.

**Senior (E5).** About 60% breadth, 40% depth. Move quickly through the high-level design so there's time to go deep on **large file uploads**. Be proactive: weigh several options and land on a sensible one. Explain trade-offs clearly. Many candidates will have built file uploads before and can talk about real APIs like multipart upload.

**Staff+ (E6+).** About 40% breadth, 60% depth. Go deep on every topic above, and maybe steer toward an area you know really well. Breeze through the basics, spot problems before you're asked, and discuss trade-offs with the interviewer as a peer. The interviewer should only need to focus the conversation, not steer it.

---

## Common Mistakes

- Taking the `userId` from the request body or headers instead of the auth token.
- Choosing consistency over availability for a file store.
- Storing files on the application server's disk.
- Sending file bytes through the backend on upload or download.
- Trying to upload 50 GB in one request.
- Chunking on the server instead of the client.
- Trusting the client's word that chunks are uploaded, without checking with S3.
- Identifying files by name instead of a content fingerprint.
- *(extra)* Using fixed-size chunks and then promising efficient delta sync.
- Compressing after encrypting, or compressing images and videos that won't shrink.
- Relying only on WebSockets for sync, with no polling fallback.
- Treating signed URLs as private. They're bearer tokens, so keep them short-lived.

---

## Real-World Trivia *(extra)*

Nice to drop in at senior or staff level. Don't build your answer around it.

- Dropbox originally stored file blocks in S3, then moved most of them into its own storage system, **Magic Pocket**, around 2016.
- Dropbox's desktop sync engine was rewritten in Rust as **Nucleus**, released around 2020.
- Dropbox splits files into blocks of up to **4 MB** and identifies each one by its SHA-256 hash.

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
