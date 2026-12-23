# Design Google Docs (Collaborative Editing): Quick Recap

> A 5-minute refresher. Full walkthrough: [07-google-docs-detailed.md](07-google-docs-detailed.md). Based on [Medium](https://medium.com/@shivamhonrao2002/system-design-of-google-docs-and-google-sheets-how-thousands-of-people-type-into-the-same-page-22c3154c97c0) ([video](https://youtu.be/-eMtcFqj8vI)), with OT and CRDTs explained along the lines of [Hello Interview](https://www.hellointerview.com/learn/system-design/problem-breakdowns/google-docs) ([video](https://www.youtube.com/watch?v=EX5uZV3Tzss)).

## The story in 30 seconds

Clients never send the whole document. They send tiny **operations** like "insert 's' at 3" over a **WebSocket**. Every editor of a document is routed to the **same WebSocket server** using **consistent hashing** on the document ID. That server puts operations in order, fixes up their positions with **Operational Transformation**, appends them to **Cassandra**, and broadcasts them to everyone else. The base document lives as a blob in **object storage** behind a **CDN**. When the last editor leaves, a **queue** triggers a **compaction worker** that folds the edit log into a new blob. Cursors live only in memory.

## Requirements

**Functional.** Users should be able to:

1. Create, open, update and delete documents.
2. Edit the same document at the same time as others.
3. See each other's changes in real time.
4. See other users' cursors and presence.

*Out of scope:* rich formatting, permissions, version history.

**Non-functional.** The system should:

1. Converge: everyone ends with the same text, and no edit is lost.
2. Show edits to others within about 200 ms.
3. Scale to millions of users and documents, with up to ~100 editors per document.
4. Keep acknowledged edits safe through crashes.

*Out of scope:* security, monitoring, CI/CD.

## Numbers worth remembering

- **~100 editors per document**, **≤200 ms** to see an edit. The cap is what keeps one document on one server.
- 100 people at ~5 keystrokes a second is **~500 ops/s for one document** *(extra)*. Each op is **under 100 bytes**.
- Millions of documents is a scale problem (add servers). One busy document is a consistency problem (order its edits in one place).

## Entities and API

**Editor**, **Document**, **Edit (operation)**, **Cursor**.

```text
POST   /documents       { title }   -> Document
GET    /documents/:id               -> Document
PUT    /documents/:id   { title }   -> Document
DELETE /documents/:id               -> Success/Error

WS /documents/:id
  SEND insert { position, text } | delete { position, length } | updateCursor { position }
  RECV ops with seq, and other users' cursors
```

There is no "save whole document" call. The author comes from the JWT, and the server assigns `seq`.

## High-level design, step by step

1. **CRUD.** Client, API Gateway, stateless **Document Service**. Metadata in a DB, content as a blob in **S3**, cached by a **CDN**.
2. **Concurrent editing.** Client opens a WebSocket to the **WebSocket Service**, sends small operations. The server transforms them with OT, assigns a `seq` and appends to **Cassandra** before acknowledging.
3. **Real time.** On open: load the blob and replay pending operations. On edit: the client shows it immediately, the server saves it and broadcasts just that operation. Clients also transform incoming edits against their own unconfirmed ones.
4. **Cursors.** Sent over the same WebSocket, kept in server memory, broadcast to others, removed on disconnect.

## OT and CRDT in one example

Document reads `cat`. Alice and Bob both type at position 3 at the same moment: Alice adds "s", Bob adds "!".

- **Without help:** each copy applies its own edit first and the other's as written. Alice sees `cats!`, Bob sees `cat!s`. They've diverged.
- **OT:** the server picks an order (Alice first) and **transforms** Bob's `insert(3, "!")` into `insert(4, "!")`. Everyone gets `cats!`. Same idea for insert vs delete: an insert before your delete shifts your delete to the right.
- **CRDT:** every character has a permanent ID and a position between its neighbours. Ties are broken by user ID, the same way everywhere, so all copies agree without a central server. Deletes leave tombstones.
- **Pick OT here** because we already have one server per document. CRDTs win for peer-to-peer and offline-first.

## Final design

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
    WS["WebSocket Service<br/>- stateful, consistent hashing<br/>- orders and transforms ops (OT)<br/>- broadcasts ops and cursors"]
    CDN["CDN<br/>- caches document blobs"]
    OS[("Object Storage<br/>- S3<br/>- base document blob")]
    ODB[("Document Operations DB<br/>- Cassandra<br/>- edits since last snapshot")]
    Q[["Message Queue<br/>- compaction jobs"]]
    CW["Compaction Workers<br/>- blob + ops = new blob"]
    DB[("Document Metadata DB<br/>title, owner, blobUrl")]
    C --> GW
    C -.->|"read content"| CDN
    CDN --> OS
    GW -->|"createDocument()<br/>getDocument()"| DS
    GW <-->|"websocket<br/>insert() / delete()<br/>updateCursor()"| WS
    DS --> DB
    DS --> OS
    WS -->|"append op"| ODB
    WS -->|"last editor left"| Q
    Q --> CW
    CW --> ODB
    CW --> OS
```

## Deep dives: bad, good, great

**1. Scaling WebSockets.**
- *Bad:* round robin. Editors of one doc land on different servers and order edits differently.
- *Good:* `hash(docId) % N`. Works until a server is added, then almost everyone is disconnected.
- *Great:* **consistent hashing** on the document ID, so only nearby documents move. A **lease** keeps exactly one owner per document during failover. One doc can't span servers, which is why we cap editors near 100.

**2. Storing edits.**
- *Bad:* rewrite the S3 blob on every keystroke.
- *Good:* base blob in S3 plus an **append-only log** in Cassandra. The log grows forever, so opening old docs gets slow.
- *Great:* **compaction** when a document has zero editors. A queue triggers a worker that builds a new blob from blob plus ops, writes it, and clears the applied ops.

**3. Fast opens.**
- *Good:* Document Service reads from S3 every time.
- *Great:* **CDN** in front of S3, then the WebSocket catches the client up from the blob's `seq`.

**4. Google Sheets.** Same skeleton. Ops target cells, so most edits don't conflict. Inserting rows or columns is the hard 2-D transform case. Add a formula **dependency graph** and recalculation engine, and store cells sparsely.

## Things worth saying out loud

- "Edits are operations, not snapshots. Sending the whole document loses other people's work."
- "OT needs one place to order a document's edits, so every editor of that document goes to the same server."
- "The Document Service is stateless and easy to scale. The WebSocket Service is stateful, so it needs consistent hashing and leases."
- "The current document is the base blob plus the edit log. Compaction keeps the log short."
- "We save an edit before we acknowledge it, so a crash never loses confirmed work."
- "CRDTs are the better fit if we need offline or peer-to-peer editing."

## Quick follow-up answers *(extra)*

| Question | Short answer |
|---|---|
| Client reconnects after a drop? | Sends its last `seq`, gets every op since, transforms its pending ops and resends |
| Duplicate op after retry? | Client-generated op ID, server ignores repeats |
| 10,000 viewers on one doc? | Limited live editors, everyone else gets a read-only delayed stream |
| Version history? | Keep old blobs and the op log for a while, replay to any `seq` |
| Doc never goes idle? | Also compact when the log passes N ops |

## What's expected at each level

- **Mid-level:** HTTP for CRUD and WebSocket for editing, a working design, and knowing whole-document saves lose edits. Awareness of OT or CRDTs.
- **Senior:** explain OT with an example and compare it to CRDTs, consistent hashing for the WebSocket tier, blob plus log storage with compaction.
- **Staff+:** leases and single ownership, crash recovery, the hot-document ceiling, safe compaction, all raised before you're asked.

## Red flags

Sending whole documents. Applying operations without transforming them. Round-robin WebSockets. `hash % N` routing. Rewriting the blob per keystroke. No compaction. Cursors in a database. Acknowledging before saving.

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
