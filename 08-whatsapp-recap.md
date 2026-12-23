# Design WhatsApp: Quick Recap

> A 5-minute refresher. Full walkthrough: [08-whatsapp-detailed.md](08-whatsapp-detailed.md). Based on [Hello Interview](https://www.hellointerview.com/learn/system-design/problem-breakdowns/whatsapp) ([video](https://youtu.be/cr6p0n0N-VA)).

## The story in 30 seconds

Every app keeps a **WebSocket** open to a **Chat Server** behind an **L4 load balancer**. When someone sends a message, the server first **saves it** to the Message table and adds an **Inbox** row for every recipient device, then replies "success". Only after that does it try real-time delivery by publishing to each recipient's **Redis Pub/Sub** channel. Whichever server holds that user's socket pushes the message down, the device **acks**, and the Inbox row is deleted. If anything is lost along the way, the Inbox still has it, so the device gets it on its next sync. Media skips the chat path entirely and goes **straight to blob storage** with pre-signed URLs.

## Requirements

**Functional.** Users should be able to:

1. Start group chats with up to 100 participants.
2. Send and receive messages.
3. Receive messages sent while they were offline (up to 30 days).
4. Send and receive media.

*Out of scope:* audio and video calls, business chats, registration and profiles.

**Non-functional.** The system should:

1. Deliver to online users in under 500 ms.
2. Guarantee delivery.
3. Handle billions of users.
4. Not keep messages on the server longer than needed.
5. Survive the failure of individual components.

*Out of scope:* a full security treatment, spam and scraping prevention.

## Numbers worth remembering

- **200M daily users x 20 messages = 4B a day, ~40K messages per second.** With Inbox writes and groups, about **100K writes per second**. Fine for DynamoDB.
- **1B users, ~200M online at once.** At **1–2M connections per host**, that's hundreds of Chat Servers.
- A Kafka topic costs **~50 KB**, so one per user is **50 TB+**. That's why we don't.
- Heartbeat every **10 s** with a **5 s** timeout catches any dead connection within **15 s**.
- Polling every 30 s from 200M clients is **~7M queries per second**.

## Entities and API

**User**, **Chat**, **Message**, **Client** (one device).

Commands over the WebSocket:

```text
Sent by client                         Received by client
-> createChat                          <- newMessage   -> RECEIVED
-> sendMessage                         <- chatUpdate   -> RECEIVED
-> createAttachment (later: getAttachmentTarget)
-> modifyChatParticipants
```

Every received command gets an ack. That's what lets us delete it from the server and still guarantee delivery.

## High-level design, step by step

1. **Create a chat.** The Client connects through an L4 LB to the Chat Server, which writes a Chat row and one ChatParticipant row per member in DynamoDB. ChatParticipant is keyed by `chatId` and `participantId`, with a GSI the other way round to find a user's chats.
2. **Send messages.** Assume one Chat Server for now. It keeps a map from user id to socket, looks up the participants and pushes to each.
3. **Offline delivery.** Save to Message, add an Inbox row per recipient, return success, then try to deliver. On ack, delete the Inbox row. On reconnect, replay the Inbox. A TTL clears everything after 30 days.
4. **Media.** The client gets a pre-signed URL from the Chat Server, uploads straight to blob storage (30-day TTL), and sends the URL in the message. Recipients download directly.

## Final design

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    LB["L4 LB"]
    CS["Chat Server"]
    PS[("Redis Pub/Sub")]
    BLOB[("Blob Storage")]
    subgraph DB["Database (DynamoDB)"]
        CHAT["Chat<br/>id<br/>name<br/>metadata"]
        CP["ChatParticipant<br/>chatId<br/>participantId"]
        INBOX["Inbox<br/>recipientClientId<br/>messageId"]
        MSG["Message<br/>id<br/>contents<br/>creatorId<br/>timestamp"]
        CLIENTS["Clients<br/>id<br/>userId"]
    end
    C -->|"WS Connection"| LB
    LB --> CS
    CS -->|"Chat<br/>Messages<br/>Clients"| DB
    CS -->|"Subscribe to Topics<br/>for UserId"| PS
    PS -.-> CS
    C -->|"Read/Write<br/>Media"| BLOB
```

## Deep dives: bad, good, great

**Media (part of the high-level design).**
- *Bad:* send files over the socket into the database. Databases aren't built for big files, and it wastes Chat Server bandwidth.
- *Good:* the Chat Server forwards files to blob storage. Still a pointless middle step.
- *Great:* **pre-signed URLs**. The client uploads and downloads directly. Deleting media once everyone has it is still not handled.

**1. Billions of users across many Chat Servers.**
- *Bad:* add a load balancer and more servers. Messages can't find recipients on other servers.
- *Bad:* a Kafka topic per user. Too much overhead per topic.
- *Good:* **consistent hashing** with a registry (Etcd/ZooKeeper). Every server talks to every other server, and scaling needs careful connection handoff.
- *Great:* **Redis Pub/Sub**, one channel per user, sharded across a cluster. At-most-once, which is fine because we save to the Inbox first.
- *Per user or per chat?* Per user, because most chats are 1:1. For big groups, switch to a chat channel above a size threshold.

**2. Multiple devices.**
- Add a **Clients** table, make the **Inbox per client**, deliver to every client. Pub/Sub stays per user. Cap at about 3 devices.

**3. Dead WebSocket.**
- *Bad:* wait for TCP keepalive. Takes minutes.
- *Good:* ack timeout and retry, then close. Misses quiet periods.
- *Great:* **heartbeats** every 10–30 s. Dead connections are found within seconds.

**4. Redis drops a message.**
- *Good:* the client polls for a sync every 30–60 s. Lots of load.
- *Good:* per-chat sequence numbers to spot gaps. Only works when the next message arrives.
- *Great:* **a per-user sequence number inside each heartbeat**. The client sees it's behind and syncs.

**5. Out-of-order messages.**
- Don't fight it. Clocks synced with NTP, the server stamps each message on arrival, and clients sort by that.

**6. "Last seen".**
- *Bad:* write a timestamp on every heartbeat. Millions of writes a second.
- *Great:* store only the **last disconnect** (conditional write), and ask the target's Chat Server over Pub/Sub whether they're **online** right now. The client merges both answers.

## Things worth saying out loud

- "A 1:1 chat is just a group of two, so I'll design for groups."
- "Chat is two-way and constant, so a WebSocket, behind an L4 load balancer because we need no HTTP features."
- "Save first, then deliver. The Inbox is what guarantees delivery, Pub/Sub is just the fast path."
- "Clients ack every message, so we know when it's safe to delete."
- "Let me reason about one server first, then scale."
- "Redis Pub/Sub stores nothing, so a channel per user is cheap. Kafka topics aren't."
- "Users would rather see messages fast than in perfect order."

## Quick follow-up answers *(extra)*

| Question | Short answer |
|---|---|
| Offline user notification? | Push via APNs/FCM to wake the app. The message still comes from the Inbox |
| Read receipts? | Another event over Pub/Sub: "read up to message X" |
| Typing indicators? | Pub/Sub only, not stored, throttled on the client |
| End-to-end encryption? | Server forwards ciphertext. Each device gets its own copy, which fits the per-client Inbox |
| Duplicate sends on retry? | Client-generated message id, so the server can ignore repeats |
| Chat Server crashes? | Clients reconnect elsewhere (with jitter) and sync from the Inbox. Nothing is lost |

## What's expected at each level

- **Mid-level:** a clear API and a working high-level design. The scaling story can be rough as long as you know its flaws.
- **Senior:** a quick high-level design, then deep on scaling and reliability. Know consistent hashing and socket behaviour, and argue per-user versus per-chat channels.
- **Staff+:** two or three levels deep on failure modes, plus topics like regionalization and cell-based architecture. Spot problems before being asked.

## Red flags

REST polling for messages. No acks. Delivering before saving. More servers with no routing plan. A Kafka topic per user. Media through the Chat Server. Relying on TCP keepalives. Chasing perfect ordering. Writing "last seen" on every heartbeat.

<!-- QUIZ-START -->

---

## Quiz & Flashcards <a id="quiz-and-flashcards"></a>

> Also available as a separate file: [08-whatsapp-quiz.md](08-whatsapp-quiz.md). All topics together: [00-all-topics-quiz.md](00-all-topics-quiz.md). Click each item to reveal the answer.

### Flashcards

<details><summary><b>1.</b> What are the four core functional requirements?</summary>

Users can start group chats with up to 100 people, send and receive messages, get messages sent while they were offline (up to 30 days), and send and receive media.

</details>

<details><summary><b>2.</b> What are the five core non-functional requirements?</summary>

Delivery to online users in under 500 ms, guaranteed delivery, scale to billions of users, don't keep messages on servers longer than needed, and fault tolerance.

</details>

<details><summary><b>3.</b> Why can we design only for group chats?</summary>

A 1:1 chat is just a group chat with two people. If groups work, 1:1 works for free.

</details>

<details><summary><b>4.</b> What are the four core entities?</summary>

User, Chat (2 to 100 users), Message (text plus optional attachments) and Client (one device of a user).

</details>

<details><summary><b>5.</b> Why use a WebSocket instead of a REST API?</summary>

Messages flow both ways all the time and the server must push to clients without being asked. A WebSocket stays open so either side can send at any time.

</details>

<details><summary><b>6.</b> Why an L4 load balancer instead of L7?</summary>

A long-lived socket only needs to land on one server and stay there. We need none of the HTTP routing features of L7, so L4 does the job with less overhead.

</details>

<details><summary><b>7.</b> Why does the client ack every message it receives?</summary>

The ack proves the message reached the device. Only then can the server safely delete its Inbox entry, which is what makes guaranteed delivery possible.

</details>

<details><summary><b>8.</b> How is the ChatParticipant table keyed, and why is there a GSI?</summary>

Partition key `chatId`, sort key `participantId`, to find all members of a chat. A GSI flips it (`participantId` then `chatId`) to find all chats a user belongs to.

</details>

<details><summary><b>9.</b> What is the Inbox?</summary>

A list of messages not yet delivered to a recipient. Every message gets an Inbox row per recipient, and the row is deleted once the client acks.

</details>

<details><summary><b>10.</b> What is the key ordering rule for sending a message?</summary>

Save first, then deliver. Write the Message and Inbox rows, return success, and only then try real-time delivery. A failed push just means the message waits in the Inbox.

</details>

<details><summary><b>11.</b> How do we meet "don't keep messages longer than needed"?</summary>

Delete Inbox rows on ack, and put a 30-day TTL on Inbox, Message and blob storage items so they are cleaned up automatically.

</details>

<details><summary><b>12.</b> Roughly how many messages per second and writes per second?</summary>

200M daily users x 20 messages is 4B a day, about 40K messages per second. With Inbox writes and groups, about 100K writes per second, which DynamoDB handles when partitioned by user.

</details>

<details><summary><b>13.</b> Why do we need hundreds of Chat Servers?</summary>

With 1B users about 200M are online at once, and one host holds about 1–2M connections. 200M divided by 1–2M is hundreds of servers.

</details>

<details><summary><b>14.</b> Why is a Kafka topic per user a bad idea?</summary>

Kafka isn't built for billions of topics. Each topic costs about 50 KB, so 1B users means 50 TB or more of overhead alone.

</details>

<details><summary><b>15.</b> What delivery guarantee does Redis Pub/Sub give, and why is that OK?</summary>

At-most-once: if nobody listens or Redis hiccups, the message is dropped. That's fine because the message was already saved to the Inbox, so the client gets it on sync.

</details>

<details><summary><b>16.</b> What changes to support multiple devices per user?</summary>

Add a Clients table, make the Inbox per client instead of per user, and deliver to every client. Pub/Sub still subscribes by user id. Cap at about 3 clients per account.

</details>

<details><summary><b>17.</b> What is the heartbeat setup and its worst-case detection time?</summary>

The server pings every 10–30 s and expects a pong within about 5 s. With a 10 s interval and 5 s timeout, any dead connection is caught within 15 seconds.

</details>

<details><summary><b>18.</b> How do we handle out-of-order messages?</summary>

We mostly don't. Servers sync clocks with NTP, stamp each message on arrival, and clients sort by that server timestamp. Users prefer speed over perfect order.

</details>

<details><summary><b>19.</b> How does the great "last seen" design work?</summary>

Store only the last disconnect time (with a conditional write), and ask the target's Chat Server over Pub/Sub whether they are online now. The client merges both answers.

</details>

<details><summary><b>20.</b> What is the breadth vs depth split expected at each level?</summary>

Mid-level about 80/20, senior about 60/40, staff+ about 40/60 breadth to depth.

</details>

### Quiz

**1. Why is Redis Pub/Sub a better fit than Kafka for routing messages between Chat Servers?**

- A) Redis guarantees exactly-once delivery while Kafka does not
- B) Redis Pub/Sub stores nothing, so a channel is just a cheap in-memory pointer to subscribers
- C) Kafka cannot be sharded across many nodes
- D) Redis keeps messages on disk for 30 days

<details><summary>Answer</summary>

**B.** Pub/Sub channels are almost free because nothing is stored, while each Kafka topic carries disk and offset overhead (~50 KB). A is wrong: Redis Pub/Sub is at-most-once, not exactly-once.

</details>

**2. The interviewer asks: "A message is published to Redis but the recipient's server misses it. Is the message lost?" What do you say?**

- A) Yes, Pub/Sub is at-most-once, so the message is gone
- B) No, Redis retries until the recipient acks
- C) No, it was already saved to the Message table and Inbox before publishing, so the client gets it on sync
- D) No, the sender's client resends it automatically after 30 seconds

<details><summary>Answer</summary>

**C.** Save first, then deliver: the Inbox row stays until the client acks. A is the trap; Pub/Sub can drop it, but the durable Inbox means it is never lost.

</details>

**3. Which media design is rated "great"?**

- A) The client gets a pre-signed URL and uploads straight to blob storage, then sends the URL in the message
- B) The Chat Server receives the file and forwards it to blob storage
- C) The file is sent over the WebSocket and stored in DynamoDB
- D) The file is pushed through a CDN to all recipients

<details><summary>Answer</summary>

**A.** Direct upload with pre-signed URLs keeps heavy bytes off the Chat Server entirely. B is only "good" because the Chat Server is still a pointless middle step.

</details>

**4. Why does the design say a CDN in front of blob storage won't help much?**

- A) CDNs cannot serve encrypted files
- B) Pre-signed URLs don't work with CDNs
- C) Media is deleted too quickly for caching
- D) A chat has at most 100 people, so the same file isn't downloaded many times

<details><summary>Answer</summary>

**D.** CDNs pay off when one file is read many times, which small chats don't do. C sounds plausible but the TTL is 30 days, so that isn't the reason given.

</details>

**5. What is the main weakness of consistent hashing users to Chat Servers?**

- A) Users can never be found once assigned
- B) Every server must talk to every other server, and adding servers needs careful handoff to avoid a thundering herd
- C) It needs one Kafka topic per server
- D) It cannot work with an L4 load balancer

<details><summary>Answer</summary>

**B.** All-to-all connections push you to few large servers, and rebalancing must move users gradually and dual-send during the move. A is wrong: the registry (Etcd/ZooKeeper) always knows the owner.

</details>

**6. Why is "just add a load balancer and more servers" rated bad?**

- A) The server that receives a message doesn't know where recipients are connected, so it can't deliver
- B) Load balancers cannot handle WebSockets
- C) It costs too much hardware
- D) DynamoDB can't handle the extra servers

<details><summary>Answer</summary>

**A.** It ignores the routing problem between servers. B is wrong: the design already uses an L4 load balancer for WebSockets.

</details>

**7. Most chats are 1:1 and each user has about 250 of them. Which Pub/Sub channel scheme fits best?**

- A) One channel per chat, because sends publish to one channel
- B) One channel per message
- C) One channel per user, because each connected user needs only one subscription
- D) One global channel for all users

<details><summary>Answer</summary>

**C.** Per user means 1 subscription instead of 250 per connected user. A saves publishing only for big groups, which are rare here.

</details>

**8. A senior candidate is asked how to handle a few large groups under the per-user channel scheme. Best answer?**

- A) Ban groups over 25 people
- B) Switch everything to per-chat channels
- C) Write big-group messages to Kafka instead
- D) Use per-chat channels only for chats above a size threshold (say 25), publishing to both while a chat crosses it

<details><summary>Answer</summary>

**D.** A hybrid handles this small "celebrity problem" without hurting the common 1:1 case. B is wrong because it brings back hundreds of subscriptions per user for 1:1 chats.

</details>

**9. How is a silently dead WebSocket best detected?**

- A) Wait for TCP keepalive to time out
- B) Server heartbeats every 10–30 s with a short pong timeout
- C) Ack timeouts on message delivery only
- D) Ask the client to reconnect every minute

<details><summary>Answer</summary>

**B.** Heartbeats find dead connections within seconds, even during quiet periods. C is only "good" because it only notices failures while a message is being sent.

</details>

**10. Which is the "great" way for a connected client to notice it missed a message?**

- A) Put a per-user sequence number in each heartbeat; if the client is behind, it syncs
- B) Poll the Inbox every 30 seconds
- C) Use per-chat sequence numbers only
- D) Rely on TCP retransmission

<details><summary>Answer</summary>

**A.** It reuses heartbeats, catches gaps across all chats within one interval, and costs almost nothing. C only notices a gap when the next message in that chat arrives.

</details>

**11. Why is polling every 30 seconds only "good"?**

- A) It can't find missed messages at all
- B) It needs a Kafka topic per user
- C) 200M clients polling every 30 s is about 7M queries per second just for syncing
- D) It breaks the 30-day TTL

<details><summary>Answer</summary>

**C.** It works and is tunable, but the load grows with connected users. A is wrong: polling does find missed messages, just slowly and expensively.

</details>

**12. Why make the Inbox per client instead of per user?**

- A) To reduce the number of DynamoDB tables
- B) So Pub/Sub can subscribe by device
- C) Because users can't log in on more than one device
- D) So a laptop that was off still gets a message the phone already acked

<details><summary>Answer</summary>

**D.** Each device must track its own undelivered messages. B is wrong: Pub/Sub still subscribes by user id; only the Inbox changes.

</details>

**13. Why is writing `lastSeen` on every heartbeat a bad design?**

- A) It creates millions of writes per second for a low-value feature that is stale the moment it's written
- B) DynamoDB can't store timestamps
- C) Heartbeats don't carry the user id
- D) It shows users as online when they are offline

<details><summary>Answer</summary>

**A.** The great design writes only on disconnect and asks live servers for "online". D is not the issue; the problem is cost, not correctness.

</details>

**14. In the "last seen" design, why use a conditional write on the LastSeen table?**

- A) To enforce the 30-day TTL
- B) So an older disconnect time from one server can't overwrite a newer one from another
- C) To make the write exactly-once in Redis
- D) To block users from seeing each other's status

<details><summary>Answer</summary>

**B.** "Only update if the new time is later" stops out-of-date overwrites. C is wrong: the LastSeen table lives in DynamoDB, not Redis.

</details>

**15. The interviewer says: "Messages sometimes arrive out of order. Should we buffer and reorder them?" What do you say?**

- A) Yes, use Flink-style watermarks on every Chat Server
- B) Yes, route all messages through one global sequencer
- C) No, stamp messages with NTP-synced server time and let clients sort by it; users prefer speed over perfect order
- D) No, let each client sort by its own local clock

<details><summary>Answer</summary>

**C.** Server timestamps give every client the same order without delaying delivery. D is wrong because different client clocks would show different orders.

</details>

<!-- QUIZ-END -->
