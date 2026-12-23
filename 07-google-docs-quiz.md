# Design Google Docs (Collaborative Editing): Quiz & Flashcards

> Test yourself on [07-google-docs-detailed.md](07-google-docs-detailed.md). Click each item to reveal the answer.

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
