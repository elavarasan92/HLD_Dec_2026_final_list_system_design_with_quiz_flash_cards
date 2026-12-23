# Design Google Docs (Collaborative Editing)

> Based on [System Design of Google Docs and Google Sheets (Medium)](https://medium.com/@shivamhonrao2002/system-design-of-google-docs-and-google-sheets-how-thousands-of-people-type-into-the-same-page-22c3154c97c0) ([video](https://youtu.be/-eMtcFqj8vI)), with Operational Transformation and CRDTs explained along the lines of the [Hello Interview Google Docs breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/google-docs) ([video](https://www.youtube.com/watch?v=EX5uZV3Tzss)). Short version: [07-google-docs-recap.md](07-google-docs-recap.md).
>
> Sections marked *(extra)* go beyond the original sources. They cover follow-up questions interviewers like to ask and a few production details. Treat them as bonus material.
>
> Note: the body of the Hello Interview article sits behind a paywall, so its whiteboard images couldn't be pulled. Diagram labels below follow the Medium architecture and the public Hello Interview outline.

**Difficulty:** Hard

---

## Understanding the Problem

**What is Google Docs?** Google Docs is a text editor that runs in the browser. Many people can open the same document and type into it at the same time, and everyone sees everyone else's changes almost instantly.

Storing a document is easy. It's just a blob of text. The hard part is **convergence**: no matter who typed what, and in which order the server heard about it, every screen must end up showing exactly the same text, and nobody's keystroke can quietly disappear.

### Functional Requirements

For a user-facing product, functional requirements are the "Users should be able to..." statements. Pick the top few and clearly park everything else "below the line".

**Core requirements**

1. Users should be able to create, open, update and delete documents.
2. Multiple users should be able to edit the same document at the same time.
3. Users should see each other's changes in real time.
4. Users should see the cursor position and presence of other users.

**Below the line (out of scope)**

- Rich document structure. We'll assume a plain text editor.
- Permissions and sharing levels (who can view or edit).
- Document history and versioning.

Listing these shows product sense and gives the interviewer a chance to pull one back in. Don't spend long on it.

*(extra)* Good clarifying questions to ask up front:

- How many people edit one document at once? Assume up to about 100. That number shapes the whole design.
- Do we need offline editing? Assume no. That matters when we pick OT over CRDTs.
- Is it only Docs, or Sheets too? Start with Docs and talk about Sheets at the end.

### Non-Functional Requirements

Non-functional requirements are the "The system should..." statements. They drive the deep dives later.

**Core requirements**

1. The system should **converge**: every editor ends up with the identical document, and no edit is ever silently dropped. This is the one property we never trade away.
2. The system should have **low latency**: an edit shows up on other screens within about **200 ms**.
3. The system should **scale** to millions of users and documents, with up to about **100 concurrent editors per document**.
4. The system should be **durable**: once an edit is acknowledged, it survives server crashes and restarts.

**Below the line (out of scope)**

- Security and privacy of user data.
- Monitoring, logging and alerting.
- CI/CD and zero-downtime deploys.

It's worth saying the "100 per document" cap out loud. Millions of documents is a **scale** problem, and we know how to solve those: add servers. Many people hammering **one** shared document is a **consistency** problem, and that's the genuinely hard part. Capping editors per document keeps it manageable.

### Back-of-the-envelope numbers *(extra)*

You don't need to be precise. The point is to see where the load is.

- A fast typist produces maybe **5 keystrokes per second**. With 100 people typing in one document, that's **~500 operations per second** for that single document. Small, but they all have to go through one place in a strict order.
- One operation is tiny, something like "insert 'H' at 240". Call it **under 100 bytes**. Sending the whole document on every keystroke would be thousands of times more.
- Most documents have **zero or one** person in them at any moment. Busy, many-editor documents are rare. So the system is mostly lots of small, independent rooms.

The takeaway: total traffic is large but spreads easily across machines. The tricky part is ordering edits **inside** one document.

---

## The Set Up

### Planning the Approach

Build the design one functional requirement at a time. Once the basic flow works, use the non-functional requirements to pick the deep dives.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| Core entities | ~2 min |
| API | ~5 min |
| High-level design | ~10–15 min |
| Deep dives | ~10–15 min |

### Core Entities

A short list is enough to keep us and the interviewer on the same page.

1. **Editor**: a user who has a document open. Name and some way to identify them.
2. **Document**: the thing being edited. Metadata like title and owner, plus the actual text content.
3. **Edit (operation)**: one small change to a document, such as "insert this text at this position" or "delete this many characters from here". This is the most important entity in the design.
4. **Cursor**: where an editor's cursor or selection is right now, plus whether they're still connected.

#### Data model *(extra)*

If the interviewer wants columns, this is a reasonable starting point:

```text
documents   (id, title, owner_id, blob_url, created_at, updated_at)
operations  (document_id, seq, author_id, type: INSERT | DELETE,
             position, text_or_length, created_at)
             -- partition key: document_id, clustering key: seq
cursors     -- not stored. Lives in memory on the WebSocket server.
```

A few details that pay off later:

- `seq` is a number the server hands out per document. It gives every operation a single agreed order.
- Partitioning operations by `document_id` means "give me all edits for this doc since seq N" is one fast read.
- Cursors change constantly and are worthless a minute later, so they never touch a database.

### API

The requirements split the API into two very different kinds of traffic.

**Document management** is slow, occasional, ask-and-answer work. Plain HTTP is fine.

```text
POST   /documents        -> Document      Body: { title }
GET    /documents/:id    -> Document      (loads the current text)
PUT    /documents/:id    -> Document      Body: { title }   (metadata only)
DELETE /documents/:id    -> Success/Error
```

**Live editing** needs the server to **push** other people's edits to us the moment they happen, without us asking. Request and response can't do that well, so we open a **WebSocket**, which is a two-way connection that stays open.

```text
WS /documents/:id

SEND { type: "insert", position, text }
SEND { type: "delete", position, length }
SEND { type: "updateCursor", position }

RECV { type: "insert" | "delete", ..., seq }
RECV { type: "cursor", userId, position }
```

Notice what's missing: there's **no "save the whole document" call**. Any whole-document write would wipe out edits other people made at the same time. Clients can only submit small operations.

> **Don't trust the client.** The author of an edit comes from the session or JWT, not from the message body. The server assigns `seq` and timestamps.

---

## High-Level Design

We'll build this up one requirement at a time.

### 1) Users can create, open, update and delete documents

This part is ordinary request and response work. Nothing about it is real-time.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client<br/>(Browser)"]
    GW["API Gateway<br/>- routing<br/>- authentication"]
    DS["Document Service<br/>- CRUD for document metadata<br/>- serves stored content"]
    OS[("Object Storage<br/>- S3<br/>- document content blobs")]
    CDN["CDN<br/>- caches documents near users"]
    subgraph DB["Document Metadata DB"]
        DOC["Document<br/>- id<br/>- title<br/>- ownerId<br/>- blobUrl"]
    end
    C --> GW
    GW -->|"createDocument()<br/>getDocument()"| DS
    DS --> DB
    DS --> OS
    C -.->|"read content"| CDN
    CDN --> OS
```

The components we need:

1. **Client**: the browser app with the editor in it.
2. **API Gateway**: the single front door. It authenticates requests and routes them to the right service.
3. **Document Service**: handles create, read, update and delete for document metadata (title, owner) and hands back the stored content when you open a doc. It keeps nothing in memory between requests.
4. **Object Storage (S3)**: where the document's actual text lives, as one blob per document. It's cheap, very durable and good at big files.
5. **CDN**: caches document content close to users, so opening a doc is fast anywhere in the world.

How it works:

1. The user clicks "New document". The client calls `POST /documents`.
2. The API Gateway authenticates the request and forwards it to the Document Service.
3. The Document Service writes a metadata row and an empty blob in object storage, then returns the new document.
4. When someone opens a doc later, the content comes from object storage, usually through the CDN.

### 2) Multiple users can edit the same document at the same time

This is the heart of the problem. Before drawing boxes, we need to decide **what** a client sends when the user types.

Here's the starting state for every example below. Alice and Bob both have a document open that reads `cat`.

#### Bad solution: send the whole document on every change

**Approach.** Each time the user types, the client sends the full document text to the server, which saves it. Whoever saves last wins.

**Challenges.** Two problems, and one is fatal. First, it's wildly wasteful: resending a 50-page document because someone typed one letter. Second, it **loses work**. Alice changes `cat` to `cats` and saves. Bob, who never saw her change, changes `cat` to `cat!` and saves. Bob's copy doesn't contain Alice's "s", so his save overwrites it. This is the classic **lost update** problem, except the thing being fought over is the entire document.

#### Good solution: send small operations

**Approach.** Instead of "here is the new document", the client describes **what changed**: `insert(3, "s")` or `delete(1, 1)`. These are a few bytes each. The server stores each operation and forwards it to everyone else, who applies it to their own copy.

**Challenges.** Positions drift. Say the doc is `cat`. At the same moment, Alice does `insert(0, "A ")` to get `A cat`, and Bob does `delete(2, 1)` to remove the "t" and get `ca`. The server applies Alice's insert first, so the doc becomes `A cat`. Then it applies Bob's `delete(2, 1)` exactly as written. But position 2 in `A cat` is now "c", not "t". We end up with `A at`. Bob deleted a letter he never touched, and his screen (which applied his own edit first) shows something different from Alice's. The copies have **diverged**.

#### Great solution: Operational Transformation (OT)

**Approach.** Before the server applies an incoming operation, it **transforms** it to account for anything that landed first that the sender hadn't seen yet.

In the example above, Alice's insert put 2 characters at position 0, which is before Bob's target. So everything Bob was pointing at has moved 2 places to the right. OT rewrites Bob's `delete(2, 1)` into `delete(4, 1)`. Apply that to `A cat` and we remove the "t", giving `A ca`. Both intentions survive and both screens match.

Now the case the interviewer will push on: **two users typing at the same spot**. The doc is `cat`. Alice does `insert(3, "s")` and Bob does `insert(3, "!")`. Both want position 3. The server needs a rule that every copy applies the same way, for example "if two inserts hit the same position, the one the server ordered first stays left". If Alice's arrived first, the doc becomes `cats`, Bob's insert gets transformed to `insert(4, "!")`, and everyone ends up with `cats!`. The exact rule doesn't matter much. What matters is that it's **the same everywhere**.

In general OT is a small set of transform functions, one for each pair of operation types (insert against insert, insert against delete, delete against delete). Each one answers: "given that this other edit already happened, what should my edit become so it still means what I meant?"

OT needs **one place** that decides the order of operations for a document. That's fine for us, since we're going to route every editor of a document to the same server anyway.

**Challenges.** The transform functions are fiddly to get exactly right, especially once you add rich text. And OT depends on a central server to order things, so it doesn't fit peer-to-peer or long offline editing well.

#### The alternative: CRDTs

A **CRDT** (Conflict-free Replicated Data Type) avoids transforming positions at all. Instead of saying "the 3rd character", every character gets a **permanent unique ID** and a position that sits **between** its neighbours, like a fraction.

Same example. In `cat`, say the characters sit at positions 0.2, 0.4 and 0.6. Alice wants to add "s" after "t", so she gives it position 0.8. Bob also wants to add "!" after "t", and also picks 0.8. To break the tie, each character's ID also includes who created it, and everyone sorts the same way (say, by position and then by user ID). Every copy ends up with `cats!` or `cat!s`, but they all end up with the **same** one, with no server needed to decide. Deletes don't remove the character. They mark it as deleted (a "tombstone"), so a late-arriving insert that references it still knows where to go.

**Why we still pick OT here.** CRDTs shine when there's no central server, such as peer-to-peer apps or offline-first editing. The cost is extra metadata on every character and tombstones that pile up. We already have one server per document, so OT is the natural fit and keeps each operation tiny. It's worth knowing both and saying why you chose one.

*(extra)* Real-world anchor: Google Docs uses OT. Libraries like Yjs and Automerge are popular CRDTs.

With the "what to send" question settled, here's the design:

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client<br/>(Browser)"]
    GW["API Gateway<br/>- routing<br/>- authentication"]
    DS["Document Service<br/>- CRUD for document metadata<br/>- serves stored content"]
    WS["WebSocket Service<br/>- holds editor connections<br/>- orders and transforms ops (OT)<br/>- broadcasts ops"]
    OS[("Object Storage<br/>- S3<br/>- document content blobs")]
    ODB[("Document Operations DB<br/>- Cassandra<br/>- append-only edit log")]
    subgraph DB["Document Metadata DB"]
        DOC["Document<br/>- id<br/>- title<br/>- ownerId<br/>- blobUrl"]
    end
    C --> GW
    GW -->|"createDocument()<br/>getDocument()"| DS
    GW <-->|"websocket<br/>insert() / delete()"| WS
    DS --> DB
    DS --> OS
    WS -->|"append op"| ODB
```

New pieces:

1. **WebSocket Service**: keeps an open connection to every active editor. It receives operations, puts them in order, transforms them with OT, saves them and sends them out.
2. **Document Operations DB (Cassandra)**: the log of every edit. This is a firehose of tiny writes and almost no complex queries, which is exactly what a write-optimised store like Cassandra is good at.

How it works:

1. The user opens a doc. The client opens a WebSocket to `/documents/:id`.
2. The user types. The client sends a small operation like `insert(240, "H")`.
3. The WebSocket Service transforms it against anything that arrived first, gives it the next `seq` number and appends it to the operations DB.
4. Once it's saved, the edit is acknowledged. Saving before acknowledging is what makes it durable.

### 3) Users see each other's changes in real time

No new boxes. We need two flows: what happens when a document is opened, and what happens when someone types.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    CA["Client A<br/>(Browser)"]
    CB["Client B<br/>(Browser)"]
    GW["API Gateway"]
    WS["WebSocket Service<br/>- holds editor connections<br/>- orders and transforms ops (OT)<br/>- broadcasts ops"]
    OS[("Object Storage<br/>- S3<br/>- base document blob")]
    ODB[("Document Operations DB<br/>- Cassandra<br/>- edits since last snapshot")]
    CA <-->|"websocket"| GW
    CB <-->|"websocket"| GW
    GW <--> WS
    WS -->|"1. load base blob"| OS
    WS -->|"2. replay pending ops"| ODB
    WS -.->|"broadcast op"| CB
```

**When a document is loaded:**

1. The client connects over the WebSocket.
2. The server needs the current text. The true current state is the **base blob in object storage plus every edit in the operations DB since that blob was written**.
3. It loads the blob, replays the pending operations on top, and sends the result to the client along with the latest `seq`.

**When updates happen:**

1. Alice types a letter. Her client shows it **immediately** on her own screen, without waiting for the server, and sends the operation.
2. The WebSocket Service transforms it, stamps the next `seq`, and saves it.
3. It then **broadcasts only that operation**, a few bytes, to every other client on the same document.
4. Bob's client applies it, and the letter appears on his screen a few milliseconds later.

Because Alice's client shows her change before the server confirms it, her client may get Bob's edits that were ordered **before** hers. So the client runs OT too: it transforms incoming operations against its own not-yet-confirmed ones. That way her screen ends up matching the server's order.

### 4) Users see other users' cursors and presence

Cursors are a different kind of data. They change constantly, nobody needs them a minute later, and losing one is harmless.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    CA["Client A<br/>(Browser)"]
    CB["Client B<br/>(Browser)"]
    GW["API Gateway"]
    WS["WebSocket Service<br/>- holds editor connections<br/>- orders and transforms ops (OT)<br/>- broadcasts ops<br/>- cursor and presence in memory"]
    ODB[("Document Operations DB<br/>- Cassandra")]
    CA <-->|"updateCursor()"| GW
    CB <-->|"websocket"| GW
    GW <--> WS
    WS --> ODB
    WS -.->|"broadcast cursor"| CB
```

How it works:

1. When the cursor moves, the client sends `updateCursor` over the same WebSocket.
2. The WebSocket Service keeps each user's cursor **in memory** for that document. It's never written to a database.
3. It broadcasts the new position to the other editors, who draw a coloured cursor with the person's name.
4. When a new editor joins, the server sends them the current list of cursors.
5. When a connection closes, the server removes that cursor and tells everyone else the user left.

This works, but it has gaps. Every editor of one document has to land on the **same** WebSocket server, or OT breaks. The operations log grows forever, so opening an old document gets slower and slower. That's what the deep dives fix.

---

## Potential Deep Dives

How much you lead here depends on level. At mid-level the interviewer may drive. At senior and staff, you should spot these problems yourself.

### 1) How do we scale the WebSocket Service to millions of connections?

The Document Service is easy to scale. It's **stateless**: any instance can handle any request, so we put a load balancer in front, use round robin, and add servers as traffic grows. If one crashes, the load balancer routes around it.

The WebSocket Service is the opposite. It's **stateful**. Each connection lives on one specific machine. And for OT to work, all edits to one document must go through **one** place that orders them. If two servers each ordered edits for the same document, they'd produce different results.

So the hard rule is: **every editor of a document must connect to the same WebSocket server.**

#### Bad solution: round-robin load balancing

**Approach.** Treat the WebSocket Service like the Document Service and spread connections evenly.

**Challenges.** Alice and Bob end up on different servers. Each server orders the edits it sees on its own, and the document diverges. You could have the servers forward every operation to each other, but then nobody owns the order.

#### Good solution: hash the document ID, modulo the server count

**Approach.** Compute `hash(documentId) % N` to pick a server. Everyone opening the same document lands on the same machine, and different documents spread across the fleet.

**Challenges.** Servers come and go. When `N` changes from 10 to 11, almost every document maps to a new server, so nearly every user gets disconnected at once.

#### Great solution: consistent hashing on the document ID

**Approach.** Place servers on a **hash ring**. Hash the document ID onto the same ring and walk clockwise to the first server. That server owns the document. When a server is added or removed, only the documents next to it on the ring move. Everyone else keeps editing without noticing.

*(extra)* Something has to know the current ring, so new connections go to the right server. A coordination service like ZooKeeper can hold the ring, and the gateway (or the server a client first hits) looks it up and redirects if needed.

A few consequences of this design:

- **Exactly one owner at a time.** During crashes or rebalancing, two servers might briefly both think they own a document. To prevent that, a server holds a **lease** on each document: an ownership claim that expires unless the server keeps renewing it. If the owner dies, the lease runs out and another server can safely take over.
- **Crash recovery is contained.** Edits are saved before they're acknowledged, so a crash loses nothing that was confirmed. The new owner reloads the blob plus the saved operations, and the affected users reconnect. Only that document's editors notice a short blip.
- **The hot-document ceiling.** One document means one server, so a single document can't be spread across machines. That's why we capped editors at about 100. For a viral document with thousands of people in it, the options are to batch rapid keystrokes into fewer broadcasts, and to give most visitors a **read-only, slightly delayed** view while only a limited number get live editing.

**Challenges.** Moving documents between servers during scale-up or failure has to be done carefully, and the lease adds a short delay before a new owner can take over.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client<br/>(Browser)"]
    GW["API Gateway<br/>- routes by hash(documentId)"]
    ZK[("Coordination Service<br/>- ZooKeeper<br/>- hash ring and leases")]
    WS1["WebSocket Server 1<br/>- owns docs A, D"]
    WS2["WebSocket Server 2<br/>- owns docs B, E"]
    WS3["WebSocket Server 3<br/>- owns docs C, F"]
    C <-->|"websocket"| GW
    GW -->|"look up owner"| ZK
    GW <--> WS1
    GW <--> WS2
    GW <--> WS3
    WS1 -.->|"renew lease"| ZK
```

### 2) Where do edits get stored, and how do we keep storage under control?

The base document lives as a blob in object storage. Should we rewrite that blob on every keystroke? No. Object storage is built for big, occasional writes, not for 100 people typing several characters a second. That would be the "whole document write" mistake again, in a different costume.

#### Bad solution: rewrite the blob on every edit

**Approach.** Apply each operation and write the full updated document back to object storage.

**Challenges.** Slow and expensive. Every keystroke becomes a multi-kilobyte upload, and two servers doing this could still overwrite each other.

#### Good solution: hybrid storage with an append-only edit log

**Approach.** Keep the **base document as a blob** in object storage, and append each **individual operation** to Cassandra. The current document is the blob with all logged operations replayed on top. The blob is the checkpoint. The log is everything since.

**Challenges.** If the log is never trimmed, it grows forever. Opening a document that's been edited for months means replaying millions of operations, so loading gets slower and slower.

#### Great solution: compaction when a document goes idle

**Approach.** Periodically fold the logged operations back into the blob. This is called **compaction**. The trigger is simple: **when a document has zero active editors**, nobody is touching it, so it's a safe moment for heavy work. The WebSocket Service drops a message on a **message queue**, and a background **Compaction Worker** picks it up and:

1. Reads the base blob from object storage.
2. Applies every pending operation, in `seq` order, to build the full current document.
3. Writes the new blob to object storage.
4. Deletes the operations that were folded in.

After that the blob is fully up to date and the log is empty, ready for the next session.

Why a queue and workers instead of doing it inline? Compaction is slow and no user is waiting on it. That's the textbook case for background work. The queue also absorbs bursts, for example when thousands of documents close at 6 p.m. at once.

*(extra)* To make the swap safe, write the new blob under a **new key**, then point the document's metadata row at it, then delete the old operations. If the worker crashes halfway, the old blob and the log are still intact and the job can simply be retried. Also only delete operations up to the `seq` that was compacted, in case someone reopened the document mid-compaction.

**Challenges.** A document that never goes idle (always someone in it) never compacts. *(extra)* A fallback trigger like "compact when the log passes N operations" covers that, with the owning server writing a snapshot itself since it already holds the current text.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    WS["WebSocket Service"]
    ODB[("Document Operations DB<br/>- Cassandra<br/>- edits since last snapshot")]
    Q[["Message Queue<br/>- compaction jobs"]]
    CW["Compaction Workers<br/>- blob + ops = new blob<br/>- clear applied ops"]
    OS[("Object Storage<br/>- S3<br/>- base document blob")]
    WS -->|"append op"| ODB
    WS -->|"last editor left"| Q
    Q --> CW
    CW -->|"read pending ops"| ODB
    CW -->|"read old / write new blob"| OS
```

### 3) How do we make opening documents fast?

Most of the time people read documents rather than edit them.

#### Good solution: serve everything from the Document Service

**Approach.** The Document Service reads the blob from object storage and returns it.

**Challenges.** It works, but every open goes all the way to the origin, which is slow for users far away.

#### Great solution: put a CDN in front of object storage

**Approach.** The **CDN** caches document blobs at edge locations close to users. Opening a document fetches the bulk of the text from a nearby edge, then the WebSocket catches the client up on any operations since that blob. The stateless Document Service only handles the small metadata calls, so it scales by simply adding instances behind the load balancer.

**Challenges.** The cached blob can be stale. That's fine as long as the client then replays operations from the blob's last `seq`, which the WebSocket server provides.

### 4) What about Google Sheets?

Sheets uses the same skeleton: WebSockets, operations instead of snapshots, one owner per sheet, OT-style conflict handling and compaction. But the shape of the data changes a few things.

- **The unit is a cell, not a character.** An operation looks like `setCell(row, col, value)`.
- **Most concurrency gets easier.** Alice editing B2 and Bob editing F17 don't conflict at all. Only edits to the **same** cell clash, which is rare.
- **Structural edits get harder.** If Alice inserts a row above row 5 while Bob edits A5, Bob's edit has to move to A6. It's the same "insert shifts everything after it" problem as text, but in two dimensions and for whole ranges at once.
- **Formulas need a calculation engine.** A cell like `=SUM(B2:B10)` depends on other cells. The system keeps a **dependency graph**, recomputes every affected cell in the right order when one changes, catches circular references, and broadcasts the new values.
- **Grids are huge but sparse.** Store only filled cells, keyed by `(sheetId, row, col)`, and load only the part of the sheet that's on screen.

In one line: Sheets is Docs' collaboration engine, plus a cell model, plus a formula engine.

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
    C["Client<br/>(Browser)"]
    GW["API Gateway & Load Balancer<br/>- routing<br/>- authentication<br/>- routes websockets by hash(documentId)"]
    DS["Document Service<br/>- stateless<br/>- CRUD for document metadata"]
    WS["WebSocket Service<br/>- stateful, consistent hashing<br/>- orders and transforms ops (OT)<br/>- broadcasts ops and cursors<br/>- cursor and presence in memory"]
    ZK[("Coordination Service<br/>- ZooKeeper<br/>- hash ring and leases")]
    CDN["CDN<br/>- caches document blobs"]
    OS[("Object Storage<br/>- S3<br/>- base document blob")]
    ODB[("Document Operations DB<br/>- Cassandra<br/>- edits since last snapshot")]
    Q[["Message Queue<br/>- compaction jobs"]]
    CW["Compaction Workers<br/>- blob + ops = new blob"]
    subgraph DB["Document Metadata DB"]
        DOC["Document<br/>- id<br/>- title<br/>- ownerId<br/>- blobUrl"]
    end
    C --> GW
    C -.->|"read content"| CDN
    CDN --> OS
    GW -->|"createDocument()<br/>getDocument()"| DS
    GW <-->|"websocket<br/>insert() / delete()<br/>updateCursor()"| WS
    GW -->|"look up owner"| ZK
    DS --> DB
    DS --> OS
    WS -->|"append op"| ODB
    WS -->|"load blob"| OS
    WS -->|"last editor left"| Q
    Q --> CW
    CW --> ODB
    CW --> OS
    CW -->|"point to new blob"| DB
```

| Component | What it does |
|---|---|
| API Gateway & Load Balancer | Single entry point. Authenticates, sends CRUD calls to the Document Service and WebSockets to the owning server |
| Document Service | Stateless CRUD for document metadata. Scales by adding instances |
| Document Metadata DB | Title, owner and a pointer to the current blob |
| CDN | Caches document blobs near users for fast opens |
| Object Storage (S3) | The base copy of every document, as one blob each |
| WebSocket Service | Holds live connections, orders and transforms edits with OT, broadcasts edits and cursors. One owner per document |
| Coordination Service (ZooKeeper) *(extra)* | Holds the hash ring and ownership leases |
| Document Operations DB (Cassandra) | Append-only log of edits since the last snapshot, partitioned by document |
| Message Queue | Holds compaction jobs when a document goes idle |
| Compaction Workers | Fold the edit log into a new blob and clear the log |

### The whole flow, end to end *(extra)*

```mermaid
sequenceDiagram
    autonumber
    participant A as Alice Client
    participant B as Bob Client
    participant W as WebSocket Server
    participant O as Operations DB
    participant S as Object Storage
    participant Q as Message Queue
    A->>W: open websocket for doc 42
    W->>S: load base blob
    W->>O: read ops since blob
    W-->>A: current text and latest seq
    B->>W: open websocket for doc 42
    W-->>B: current text, latest seq, cursors
    A->>W: insert at 3 the letter s (based on seq 10)
    B->>W: insert at 3 the mark ! (based on seq 10)
    W->>W: order Alice first, transform Bob to insert at 4
    W->>O: append op seq 11 and seq 12
    W-->>A: ack seq 11, Bob op as seq 12
    W-->>B: Alice op as seq 11, ack seq 12
    Note over A,B: both screens now read cats!
    A->>W: close connection
    B->>W: close connection
    W->>Q: doc 42 has no editors, compact it
```

---

## More Follow-up Questions *(extra)*

**How does the client know an edit was saved?**
Each operation carries the last `seq` the client had seen. The server replies with an ack and the new `seq`. Until the ack arrives, the client keeps the operation in a "pending" list and resends it after a reconnect. The server ignores duplicates by checking a client-generated operation ID.

**What happens when a user's connection drops for a minute?**
On reconnect, the client says "my last seq was 120". The server sends every operation after 120, the client transforms its pending edits against them and resends. If the gap is huge, the client just reloads the whole document.

**Why not use a relational database for the edit log?**
You could at small scale. But the workload is a constant stream of tiny appends read back in order by document. Cassandra partitioned by `documentId` with `seq` as the clustering key fits that exactly and scales writes by adding nodes.

**How would you add version history?**
Keep old blobs instead of deleting them after compaction, and keep the operation log for a while. Any point in time is "nearest blob plus operations up to that seq".

**How would you support a document with 10,000 viewers?**
Separate readers from editors. A limited number connect as live editors. Everyone else gets a read-only stream fed from a pub/sub fan-out tier, a second or so behind.

**How would you handle permissions?**
Check them at the gateway when the WebSocket opens, and again in the WebSocket Service before accepting each operation, since access can be revoked while someone is connected.

**OT or CRDT if offline editing becomes a requirement?**
That's the main reason to look at CRDTs. A client can edit for hours offline and merge later without a server deciding the order. The cost is more metadata per character and tombstones to clean up.

---

## What is Expected at Each Level?

**Mid-level (E4).** Mostly breadth. A clear API that splits HTTP management calls from a WebSocket for editing, a working high-level design, and an understanding that sending whole documents loses edits. You should know OT or CRDTs exist and roughly what problem they solve, even if you can't walk through the transforms. It's fine if the interviewer drives the deep dives.

**Senior (E5).** Move quickly through the high-level design, then explain OT with a concrete example and compare it to CRDTs. Explain why the WebSocket Service is stateful and how consistent hashing pins a document to one server. Talk about the hybrid blob plus edit log storage and when to compact, with clear trade-offs.

**Staff+ (E6+).** Go deep on several areas and raise problems before you're asked: single ownership during failover (leases), crash recovery without losing acknowledged edits, the hot-document ceiling, and safe compaction. The interviewer should only need to focus the discussion, not steer it.

---

## Common Mistakes

- Sending the whole document on every change, and letting the last save win.
- Sending operations but applying them as written, so positions drift and copies diverge.
- Load-balancing WebSocket connections round robin, so editors of one document land on different servers.
- Using `hash % N` and disconnecting nearly everyone when a server is added.
- Rewriting the blob in object storage on every keystroke.
- Letting the edit log grow forever with no compaction.
- Storing cursor positions in a database.
- Acknowledging an edit before it's saved.
- *(extra)* Choosing CRDTs without being able to say why, when a central server already exists.

---

## Real-World Trivia *(extra)*

Nice to drop in at senior or staff level. Don't build your answer around it.

- OT dates back to a 1989 research system called GROVE. Google Wave, and later Google Docs, used OT.
- Figma uses a server-ordered approach inspired by CRDTs rather than classic OT.
- Yjs and Automerge are widely used open-source CRDT libraries for collaborative apps.

<!-- QUIZ-START -->

---

## Quiz & Flashcards <a id="quiz-and-flashcards"></a>

> Also available as a separate file: [07-google-docs-quiz.md](07-google-docs-quiz.md). All topics together: [00-all-topics-quiz.md](00-all-topics-quiz.md). Click each item to reveal the answer.

### Flashcards

<details><summary><b>1.</b> What is the hardest part of designing Google Docs?</summary>

Convergence. Every screen must end up with exactly the same text no matter who typed what or in which order the server heard it, and no keystroke may silently disappear.

</details>

<details><summary><b>2.</b> What are the four core functional requirements?</summary>

Create, open, update and delete documents; let many users edit the same document at once; show each other's changes in real time; and show other users' cursors and presence.

</details>

<details><summary><b>3.</b> What is left "below the line" for functional requirements?</summary>

Rich document structure (we assume plain text), permissions and sharing levels, and document history or versioning.

</details>

<details><summary><b>4.</b> What latency target do we set for edits to appear on other screens?</summary>

About 200 ms.

</details>

<details><summary><b>5.</b> Why do we cap a document at about 100 concurrent editors?</summary>

All edits to one document go through one server, so one document can't be spread across machines. The cap keeps that single-owner consistency problem manageable.

</details>

<details><summary><b>6.</b> Roughly how many operations per second does one busy document produce?</summary>

About 500 ops/s: 100 editors at roughly 5 keystrokes per second. Each op is under 100 bytes.

</details>

<details><summary><b>7.</b> What are the four core entities?</summary>

Editor, Document, Edit (operation) and Cursor. The Edit is the most important one.

</details>

<details><summary><b>8.</b> Why is the API split between HTTP and a WebSocket?</summary>

Document management (CRUD) is occasional request and response work, so HTTP fits. Live editing needs the server to push others' edits instantly, which needs a two-way connection that stays open.

</details>

<details><summary><b>9.</b> Why is there no "save the whole document" API call?</summary>

Any whole-document write would wipe out edits other people made at the same time. Clients can only send small operations.

</details>

<details><summary><b>10.</b> What is `seq` and who assigns it?</summary>

A per-document number the server gives each operation so every operation has one agreed order. The server assigns it, never the client.

</details>

<details><summary><b>11.</b> What does Operational Transformation (OT) do?</summary>

Before applying an incoming operation, the server rewrites it to account for operations that landed first that the sender hadn't seen, so the edit still means what the user intended.

</details>

<details><summary><b>12.</b> How does a CRDT avoid transforming positions?</summary>

Every character gets a permanent unique ID and a position that sits between its neighbours, like a fraction. Ties are broken the same way everywhere (for example by user ID), so all copies agree without a central server.

</details>

<details><summary><b>13.</b> What is a tombstone in a CRDT?</summary>

A deleted character is only marked as deleted, not removed, so a late-arriving insert that refers to it still knows where to go. Tombstones pile up over time.

</details>

<details><summary><b>14.</b> Why are cursors never stored in a database?</summary>

They change constantly, are worthless a minute later, and losing one is harmless. They live in memory on the WebSocket server.

</details>

<details><summary><b>15.</b> How is the current text of a document built when it is opened?</summary>

Load the base blob from object storage, then replay every operation in the operations DB written since that blob.

</details>

<details><summary><b>16.</b> Why does the client also run OT?</summary>

The client shows its own edits immediately before the server confirms them, so it must transform incoming operations against its own unconfirmed ones to end up matching the server's order.

</details>

<details><summary><b>17.</b> What is a lease and why do we need one?</summary>

An ownership claim on a document that expires unless the server keeps renewing it. It ensures exactly one server owns a document, even during crashes or rebalancing.

</details>

<details><summary><b>18.</b> What triggers compaction, and what is the fallback trigger?</summary>

Compaction runs when a document has zero active editors. The fallback is compacting once the log passes N operations, for documents that never go idle.

</details>

<details><summary><b>19.</b> Why is Cassandra a good fit for the operations log?</summary>

The workload is a firehose of tiny appends read back in order per document. Partitioning by `document_id` with `seq` as the clustering key makes "all edits since seq N" one fast read and scales writes by adding nodes.

</details>

<details><summary><b>20.</b> In one line, how does Google Sheets differ from Docs?</summary>

Sheets is Docs' collaboration engine plus a cell model plus a formula engine with a dependency graph.

</details>

### Quiz

**1. Alice changes `cat` to `cats` and Bob, who never saw her change, changes `cat` to `cat!`. Both clients send the whole document and the last save wins. What happens?**

- A) Both edits are merged into `cats!`
- B) Alice's "s" is lost because Bob's save overwrites it
- C) The server rejects Bob's save as a conflict
- D) The copies diverge but no data is lost

<details><summary>Answer</summary>

**B.** This is the classic lost update problem: Bob's copy doesn't contain Alice's "s", so his full save overwrites it. Nothing in a last-write-wins design merges the two edits, so A is wrong.

</details>

**2. The doc is `cat`. Alice sends `insert(0, "A ")` and Bob sends `delete(2, 1)` at the same time. The server applies Alice's first and then Bob's as written. What is the result?**

- A) `A ca`
- B) `ca`
- C) `A cat`
- D) `A at`

<details><summary>Answer</summary>

**D.** Position 2 in `A cat` is now "c", so applying Bob's delete as written removes the wrong letter. `A ca` (A) is what you get only after OT shifts Bob's delete to `delete(4, 1)`.

</details>

**3. In the same scenario, what does OT turn Bob's `delete(2, 1)` into?**

- A) `delete(4, 1)`
- B) `delete(0, 1)`
- C) `delete(2, 3)`
- D) It drops Bob's operation

<details><summary>Answer</summary>

**A.** Alice inserted 2 characters before Bob's target, so everything Bob pointed at moved 2 places right. Dropping the operation (D) would break the "no edit is silently lost" rule.

</details>

**4. Alice and Bob both insert at position 3 of `cat`. What matters most about the tie-break rule OT uses?**

- A) It always favours the document owner
- B) It must put the shorter insert first
- C) It must be applied the same way on every copy
- D) It must use client timestamps

<details><summary>Answer</summary>

**C.** The exact rule (for example "server-ordered first stays left") doesn't matter much; what matters is that it is the same everywhere so copies converge. Client timestamps (D) can't be trusted, and the server owns ordering.

</details>

**5. The interviewer asks: "Why pick OT over CRDTs for this design?" What is the best answer?**

- A) CRDTs can't guarantee convergence
- B) We already route every editor of a document to one server, so OT fits and keeps each operation tiny
- C) OT supports long offline editing better
- D) OT needs no transform functions

<details><summary>Answer</summary>

**B.** OT needs a central place to order edits, which we already have, while CRDTs add per-character metadata and tombstones. C is backwards: offline and peer-to-peer editing are where CRDTs shine.

</details>

**6. A new requirement arrives: users must edit for hours offline and merge later. Which change makes the most sense?**

- A) Look at CRDTs, since they merge without a server deciding the order
- B) Keep OT and make clients send whole documents on reconnect
- C) Switch WebSocket routing to round robin
- D) Store cursors in Cassandra

<details><summary>Answer</summary>

**A.** Offline editing is the main reason to consider CRDTs, at the cost of extra metadata and tombstones. Sending whole documents (B) brings back the lost update problem.

</details>

**7. Why does load-balancing WebSocket connections round robin break the design?**

- A) Round robin can't handle long-lived connections
- B) It overloads the API Gateway
- C) It makes cursors disappear
- D) Editors of one document land on different servers that each order edits on their own, so the document diverges

<details><summary>Answer</summary>

**D.** OT needs one place that owns the order per document. Round robin is fine for the stateless Document Service, so A misses the real issue: state and ordering, not connection length.

</details>

**8. What is the problem with routing WebSockets by `hash(documentId) % N`?**

- A) Different documents all land on the same server
- B) Editors of one document land on different servers
- C) When N changes, almost every document maps to a new server and nearly every user is disconnected
- D) It needs a coordination service on every request

<details><summary>Answer</summary>

**C.** Modulo hashing does keep one document on one server (so B is wrong), but adding or removing a server reshuffles nearly everything. Consistent hashing fixes this by moving only documents next to the changed server on the ring.

</details>

**9. During a server crash, two WebSocket servers briefly both think they own document 42. What prevents this?**

- A) A lease on each document that expires unless the owner keeps renewing it
- B) Round-robin failover in the load balancer
- C) Having clients pick the owner
- D) Rewriting the blob after each edit

<details><summary>Answer</summary>

**A.** The lease guarantees exactly one owner; if the owner dies the lease runs out and another server safely takes over. Letting clients choose (C) would recreate split ordering.

</details>

**10. When should the server acknowledge an edit to the client?**

- A) As soon as it arrives, before transforming it
- B) After it is transformed, given a `seq` and saved to the operations DB
- C) After it is broadcast to other clients
- D) After the next compaction

<details><summary>Answer</summary>

**B.** Saving before acknowledging makes the edit durable, so a crash never loses confirmed work. Acking on arrival (A) is a listed common mistake.

</details>

**11. Which storage approach is the "good" (not great) option for edits?**

- A) Rewrite the S3 blob on every keystroke
- B) Store the whole document in Cassandra on every change
- C) Base blob in object storage plus an append-only operation log in Cassandra, never trimmed
- D) Keep everything only in WebSocket server memory

<details><summary>Answer</summary>

**C.** Blob plus log works, but the log grows forever and loading old documents gets slow; compaction makes it great. Rewriting the blob per keystroke (A) is the bad option: slow, costly, and prone to overwrites.

</details>

**12. Why is compaction run through a message queue and background workers rather than inline?**

- A) The queue is needed to assign `seq` numbers
- B) Workers are needed to broadcast edits
- C) Compaction must finish before the user can close the document
- D) Compaction is slow, no user is waiting on it, and the queue absorbs bursts like many documents closing at 6 p.m.

<details><summary>Answer</summary>

**D.** It's textbook background work. C is wrong because compaction is triggered after the last editor leaves, so nobody waits on it.

</details>

**13. How should a compaction worker swap in the new blob safely?**

- A) Write the new blob under a new key, point the metadata row at it, then delete only ops up to the compacted `seq`
- B) Delete the operations first, then overwrite the old blob
- C) Overwrite the old blob in place and delete all ops
- D) Ask clients to upload their copy

<details><summary>Answer</summary>

**A.** If the worker crashes halfway, the old blob and log are still intact and the job can be retried, and edits from someone who reopened mid-compaction are kept. Deleting ops first (B) risks losing data on a crash.

</details>

**14. A user opens a doc and gets a slightly stale blob from the CDN. Is that a problem?**

- A) Yes, the CDN must be disabled for documents
- B) Yes, the user must wait for compaction
- C) No, the WebSocket catches the client up by sending operations after the blob's last `seq`
- D) No, because stale text is acceptable in Docs

<details><summary>Answer</summary>

**C.** The CDN serves the bulk of the text fast and the WebSocket replays the rest. D is wrong: convergence is never traded away; staleness is only fine because it gets fixed.

</details>

**15. At which level is the candidate expected to raise leases, crash recovery, the hot-document ceiling and safe compaction before being asked?**

- A) Mid-level (E4)
- B) Staff+ (E6+)
- C) Senior (E5)
- D) Any level, but only if the interviewer asks

<details><summary>Answer</summary>

**B.** Staff+ should go deep on several areas unprompted. Senior (C) is expected to explain OT vs CRDTs, consistent hashing and blob plus log with compaction, but not necessarily all these failure details unprompted.

</details>

<!-- QUIZ-END -->
