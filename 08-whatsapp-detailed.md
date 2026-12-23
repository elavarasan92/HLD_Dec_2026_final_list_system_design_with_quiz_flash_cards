# Design WhatsApp

> Based on the [Hello Interview WhatsApp breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/whatsapp) and the [video walkthrough](https://youtu.be/cr6p0n0N-VA). Short version: [08-whatsapp-recap.md](08-whatsapp-recap.md).
>
> Sections marked *(extra)* go beyond the original breakdown. They cover follow-up questions interviewers like to ask and a few production details. Treat them as bonus material.

**Difficulty:** Medium

---

## Understanding the Problem

**What is WhatsApp?** WhatsApp is a messaging app. People use it on their phones and computers to send each other encrypted messages, photos and videos, either one-to-one or in groups. It's famous for being built on Erlang and for serving a huge number of users with a tiny team and not much hardware.

Everything in this design hangs off one idea: each app keeps a long-lived connection open to our servers, and messages flow both ways over it.

### Functional Requirements

Chat apps have endless features. The interviewer doesn't want all of them. Grab the obvious ones, confirm them, and move on quickly so there's time left for the interesting parts.

**Core requirements**

1. Users should be able to start group chats with multiple participants (up to 100).
2. Users should be able to send and receive messages.
3. Users should be able to receive messages that were sent while they were offline (up to 30 days).
4. Users should be able to send and receive media in their messages.

The third one isn't obvious to everyone, but it's where a lot of the interesting design lives. If you don't bring it up, a good interviewer will probably nudge you towards it.

**Below the line (out of scope)**

- Audio and video calls.
- Interactions with businesses.
- Registration and profile management.

*(extra)* Good clarifying questions to ask up front:

- Mostly 1:1 chats, or big groups? Mostly 1:1. That drives the pub/sub decision later.
- How many messages does a typical user send? About 20 a day.
- Do we need to keep message history on the server forever? No. Once a message is delivered, the device holds the history.

### Non-Functional Requirements

If you don't use WhatsApp much, ask how people actually use it before writing these down. Are chats mostly between two people? How often do they send messages? These aren't requirements as such, but the answers shape a lot of decisions later.

**Core requirements**

1. The system should deliver messages to online users with **low latency**, under 500 ms.
2. The system should **guarantee delivery**. Messages must eventually reach the people they were sent to.
3. The system should handle **billions of users** with high throughput.
4. The system should **not keep messages** on central servers longer than it needs to.
5. The system should be **fault tolerant**, so the failure of one component doesn't break things.

**Below the line (out of scope)**

- A thorough treatment of security.
- Spam and scraping prevention.

Out-of-scope items are a nice-to-have. They show product sense and give the interviewer a chance to reprioritise. If none come to mind quickly, skip them.

### Back-of-the-envelope numbers

The source suggests doing math "just in time", when you need it to spot a bottleneck, rather than all up front. These are the numbers that come up along the way:

- **200 million daily active users** sending about **20 messages each** is **4 billion messages a day**, or roughly **40K messages per second**.
- Each 1:1 message means one write to the Message table and one to the recipient's Inbox. With group chats on top, that's around **100K writes per second**. DynamoDB handles that fine when partitioned by user.
- With **1 billion users**, expect about **200 million connected at once**. WhatsApp famously ran **1–2 million connections per host**, so we need **hundreds of chat servers**.

*(extra)* Storage is small because we delete messages once they're delivered. Even if 4 billion messages a day at ~1 KB each sat around for the full 30 days, that's about 120 TB. Most are delivered within seconds, so the real number is much lower.

---

## The Set Up

### Planning the Approach

Two observations before we draw anything:

1. A 1:1 chat is just a group chat with two people. So we'll design for groups and get 1:1 for free.
2. The problem splits into two halves. One half is **durably** getting messages to users, even if they're offline. The other half is doing it in **real time** when they're online.

The plan is the usual one. Walk through each functional requirement and solve it as simply as we can, even if that means a single server that clearly won't scale. Then use the deep dives to fix scale and failure handling.

| Step | Time |
|---|---|
| Requirements | ~5 min |
| Core entities | ~2 min |
| API | ~5 min |
| High-level design | ~10–15 min |
| Deep dives | ~10–15 min |

### Core Entities

Entities are just the nouns we'll keep using. The interviewer isn't grading the list, but getting it wrong means building on a shaky base, so take a moment.

1. **User**: a person with an account.
2. **Chat**: a conversation between 2 and 100 users.
3. **Message**: one message in a chat, with text and optional attachments.
4. **Client**: one device belonging to a user. A user can have several (phone, laptop, tablet).

### API

Most products get a REST API. A chat app is different. Messages are flying in both directions all the time, and the server needs to push to the client without being asked. That's a perfect fit for a **WebSocket**: a connection that stays open so either side can send at any time.

We'll use WebSockets over TLS. A custom protocol over a raw TLS connection would also work. When the app opens, it connects, and from then on our "API" is just a set of commands sent over that socket.

**Commands the client sends**

Create a chat:

```text
-> createChat
{ participants: [], name } -> { chatId }
```

Send a message:

```text
-> sendMessage
{ chatId, message, attachments: [] } -> { status: SUCCESS | FAILURE, messageId }
```

Create an attachment (we'll change this one later when we design media):

```text
-> createAttachment
{ body, hash } -> { attachmentId }
```

Add or remove someone from a chat:

```text
-> modifyChatParticipants
{ chatId, userId, operation: ADD | REMOVE } -> SUCCESS | FAILURE
```

**Commands the client receives**

Each of those has a matching command the server pushes to other clients. When a client gets one, it replies with an **ack** ("got it, don't send again").

```text
<- chatUpdate
{ chatId, participants: [] } -> RECEIVED

<- newMessage
{ chatId, userId, message, attachments: [] } -> RECEIVED
```

> **The ack matters.** It's easy to skip, but it's how we know for sure a message actually reached the device. Without it we can't safely delete anything from the server, and we can't guarantee delivery.

In a real interview you don't need to write out every payload. Listing the command names is often enough, and saying "I'll come back to this as I learn more" is fine.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    SENT["Commands Sent<br/>* createChat<br/>* sendMessage<br/>* createAttachment<br/>* modifyParticipants"]
    RECV["Commands Received<br/>* newMessage<br/>* chatUpdate"]
```

*(extra)* Same rule as any API: don't trust the client for identity. The sender's `userId` comes from the authenticated connection, not from the payload, and the server sets the timestamp.

---

## High-Level Design

We'll build this up one requirement at a time.

### 1) Users can start group chats with up to 100 participants

We start with a single **Chat Server** behind a load balancer. It writes chat details to a database. We'll use **DynamoDB** because it gives fast key-value lookups and scales easily, but plenty of other databases would work.

Why an **L4 load balancer**? An L4 balancer just forwards TCP connections. An L7 balancer understands HTTP, so it can route by path or header, or spread separate HTTP requests over many servers. Many L7 balancers support WebSockets, but we don't need any of those HTTP features here. A long-lived socket only needs to land on one server and stay there, and L4 does that with less overhead.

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
    subgraph DB["Database (DynamoDB)"]
        CHAT["Chat<br/>id<br/>name<br/>metadata"]
        CP["ChatParticipant<br/>chatId<br/>participantId"]
    end
    C -->|"WS Connection"| LB
    LB --> CS
    CS --> DB
```

How it works:

1. The user connects and sends `createChat`.
2. The Chat Server writes a **Chat** row, plus one **ChatParticipant** row for each member. Small chats fit in a single DynamoDB transaction (up to 100 items). For chats near the 100 limit we may need to split the writes into batches.
3. The server returns the `chatId`.

How we key the tables:

- **Chat**: we only ever look it up by id, so a simple primary key on `id` is enough.
- **ChatParticipant**: we need two lookups. "Who's in this chat?" and "Which chats is this user in?"
  - The table's key is `chatId` (partition key) plus `participantId` (sort key). Querying by `chatId` gives every member of a chat.
  - A **Global Secondary Index** (GSI) flips it: `participantId` as partition key, `chatId` as sort key. A GSI is a second copy of the table with a different key, and DynamoDB keeps it in sync for us. Querying it gives every chat a user belongs to.

### 2) Users can send and receive messages

Now we use the WebSocket. To keep things simple, we'll pretend there's **only one Chat Server**. That obviously won't scale, and it's worth saying so out loud so the interviewer doesn't worry. But it lets us get the mechanics right first.

> For infrastructure-style problems, reason about one machine first. The path to scale is usually clear from there. If you jump straight to scale without knowing how the basic flow works, it's easy to paint yourself into a corner.

The Chat Server keeps an **in-memory map from user id to WebSocket connection**. That tells it who is online and how to reach them. The whiteboard doesn't change from step 1.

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
    subgraph DB["Database (DynamoDB)"]
        CHAT["Chat<br/>id<br/>name<br/>metadata"]
        CP["ChatParticipant<br/>chatId<br/>participantId"]
    end
    C -->|"WS Connection"| LB
    LB --> CS
    CS --> DB
```

How it works:

1. The sender sends `sendMessage` to the Chat Server.
2. The server looks up everyone in the chat from the ChatParticipant table.
3. For each participant, it finds their connection in its map and sends the message.

We're making big assumptions: everyone is online, everyone is on this one server, and every connection is healthy. Under those conditions it works. We'll remove the assumptions one at a time.

### 3) Users can receive messages sent while they were offline (up to 30 days)

To deliver to people who are offline, we have to **store messages**. While we're at it, this also makes delivery more reliable.

We give every user an **Inbox**: a list of messages that haven't been delivered to them yet. Every message goes into each recipient's inbox. If they're online, we try to deliver right away. If not, it waits there until they come back.

Is the extra writing a problem? About 40K messages per second, each written once to Message and once per recipient to Inbox, comes to roughly 100K writes per second including groups. That's comfortable for DynamoDB with `userId` as the partition key.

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
    subgraph DB["Database (DynamoDB)"]
        CHAT["Chat<br/>id<br/>name<br/>metadata"]
        CP["ChatParticipant<br/>chatId<br/>participantId"]
        INBOX["Inbox<br/>recipientId<br/>messageId"]
        MSG["Message<br/>id<br/>chatId<br/>contents<br/>creatorId<br/>timestamp"]
    end
    C -->|"WS Connection"| LB
    LB --> CS
    CS -->|"Chat<br/>Messages"| DB
```

Sending a message:

1. The sender sends `sendMessage` to the Chat Server.
2. The server looks up the chat's participants.
3. It writes the message to the **Message** table and adds an **Inbox** entry for each recipient.
4. It returns SUCCESS or FAILURE to the sender, with the final message id.
5. It looks up each recipient's connection and tries to deliver with `newMessage`.
6. Each connected client acks. The server then deletes that client's Inbox entry.

When an offline user comes back:

1. The server reads their Inbox to find undelivered message ids.
2. It loads each message from the Message table.
3. It sends them down the connection as `newMessage`.
4. The client acks each one.
5. The server deletes the matching Inbox entries.

Finally, we don't want to keep anything forever. A **TTL** (time to live) on Inbox and Message items lets DynamoDB delete them automatically after 30 days.

The order matters here: **save first, then deliver**. Because the message is durable before we even try to push it, a failed push just means it waits in the Inbox. That's what gives us guaranteed delivery.

### 4) Users can send and receive media

Media is heavy. It eats bandwidth and storage, and our Chat Servers and DynamoDB aren't built for it. It's better to use tools made for the job. This is also how WhatsApp really works: attachments go through a separate HTTP service, not the chat connection.

#### Bad solution: send media through the Chat Server into the database

**Approach.** The client sends the file over the WebSocket. The Chat Server stores it in the database, and we add another command so recipients can fetch it.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    CS["Chat Server"]
    DB[("Database")]
    C --> CS
    CS --> DB
```

**Challenges.** Most databases, DynamoDB included, aren't designed to hold large binary files. And our Chat Servers waste their bandwidth shuffling bytes around instead of delivering messages.

#### Good solution: Chat Server forwards media to blob storage

**Approach.** The Chat Server still receives the file, but saves it to **blob storage** (like S3) with a 30-day TTL, since we don't keep things forever. Recipients download directly from blob storage using a **pre-signed URL**: a link that grants temporary access to one file. A CDN in front won't help much, because with at most 100 people in a chat, the same file isn't downloaded many times.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    CS["Chat Server"]
    DB[("Database")]
    BLOB[("Blob Storage")]
    C --> CS
    CS --> DB
    CS -->|"Write Media"| BLOB
    C -->|"Read Media"| BLOB
```

**Challenges.** The Chat Server is still a pointless middle step for uploads. We also don't delete media once everyone has downloaded it, and encryption needs extra work.

#### Great solution: upload directly to blob storage with pre-signed URLs

**Approach.** The client asks the Chat Server for an upload target (for example a `getAttachmentTarget` command) and gets back a pre-signed upload URL. It uploads straight to blob storage. Then it sends the resulting URL in its message as an opaque string. Downloads work the same as in the good solution: recipients fetch directly from blob storage with a pre-signed URL.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    CS["Chat Server"]
    DB[("Database")]
    BLOB[("Blob Storage")]
    C -->|"Retrieve Upload<br/>Target"| CS
    CS --> DB
    C -->|"Read/Write<br/>Media"| BLOB
```

**Challenges.** We still don't delete media as soon as every recipient has it, and encryption and security need extra steps.

*(extra)* This replaces the earlier `createAttachment` command. The `hash` field from that command is still useful: if the same file was uploaded recently, we can skip the upload.

At this point we have real-time delivery, offline delivery and media. It just doesn't scale yet.

---

## Potential Deep Dives

Now we use the non-functional requirements to harden the design. At every level you should be quick to say that one Chat Server won't scale. Beyond that, at mid-level the interviewer may drive. At senior and staff, you should spot the problems yourself.

### 1) How do we handle billions of simultaneous users?

One server can't hold billions of users, and it would make deploys and failures a nightmare. So we need many Chat Servers. With 1 billion users and about 200 million online at once, at 1–2 million connections per host, that's hundreds of servers.

But more servers creates a new problem. The sender and the recipients might be connected to **different servers**.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    A["User A"]
    B["User B"]
    C["User C"]
    CS1["Chat Server 1"]
    CS2["Chat Server 2"]
    A -->|"1. User A tries to send<br/>a message to B and C"| CS1
    CS1 -->|"2. Message is delivered to B"| B
    CS1 -.->|"3. Message can't be delivered to C<br/>because not connected to Server 1"| C
    C --- CS2
```

So this is a **routing** problem: how does Server 1 get a message to the server that holds User C's connection?

#### Bad solution: just add a load balancer and more servers

**Approach.** Put a load balancer in front and add hosts.

**Challenges.** It doesn't work. The server that receives a message has no idea where the recipients are connected, so it can't deliver. Don't propose this in an interview.

#### Bad solution: a Kafka topic per user

**Approach.** A lot of candidates reach for a queue. The idea: make one Kafka topic per user, acting as their inbox. When a user connects, their Chat Server subscribes to their topic. To send to someone, publish to their topic, and whichever server is subscribed passes it to their socket.

**Challenges.** Kafka isn't built for billions of topics. Each topic costs roughly 50 KB of overhead, so 1 billion users means 50 TB or more just in topic overhead. You could group users into "super topics" per server, but you'd end up reinventing the better options below.

#### Good solution: consistent hashing of users to Chat Servers

**Approach.** Always assign each user to a specific Chat Server based on their user id. Then we always know which server owns which user. **Consistent hashing** is a way to split ids across servers so that adding or removing a server only moves a small share of users.

A central registry, such as **Etcd** or **ZooKeeper**, keeps track of the servers, their addresses and which part of the hash space each one owns. When a user connects, we send them to their assigned server. When a message needs to go to someone, the sending server looks up the owner and calls it directly, and that server pushes it down the socket if the user is online.

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    CS1["Chat Server"]
    CS2["Chat Server"]
    CS3["Chat Server"]
    REG[("Etcd<br/>Chat Server Registry")]
    DB[("Database<br/>(DynamoDB)")]
    C -->|"WS Connection"| CS1
    CS1 -->|"Look Up<br/>Chat Server Address"| REG
    CS1 --> CS2
    CS1 --> CS3
    CS1 --> DB
```

**Challenges.**

- Every Chat Server needs a connection to every other Chat Server. That pushes us towards a small number of very large servers.
- Adding servers is delicate. We have to drop connections in a controlled way so users move to their new server without all reconnecting at once (a **thundering herd**). During the move, we have to send events to both the old and new server so nothing is lost.

All solvable, but the interviewer will expect you to explain how. That's why this is "good" rather than "great".

#### Great solution: Redis Pub/Sub

**Approach.** Use a system built for passing messages between servers. **Redis Pub/Sub** lets a server subscribe to a named channel and receive anything published to it. Internally it's a light map from channel names to subscriber connections.

On connect:

1. The user's Chat Server subscribes to the channel for that user id.
2. Anything published there gets forwarded to the user's WebSocket.

On send:

1. Publish the message to the channel of each recipient's user id.
2. Whichever Chat Server is subscribed receives it.
3. That server forwards it down the user's WebSocket.

Why not Kafka again? Kafka stores messages on disk and tracks consumer offsets, so every topic carries real overhead. Redis Pub/Sub stores nothing. A channel is basically an in-memory pointer to its subscribers. We still wouldn't run it all on one Redis node. We'd shard channels across a Redis cluster by user id.

Pub/Sub is **at-most-once**: if nobody is listening or Redis hiccups, the message is dropped. That's fine, because of the order we already chose:

1. Write to the Message table and create Inbox entries (durable).
2. Return success to the sender.
3. Publish to Pub/Sub for real-time delivery (best effort).

If step 3 fails, the message is still safe. The recipient gets it when they reconnect and sync their Inbox, or through a catch-up mechanism for connected clients (see Deep Dive 4).

```mermaid
---
config:
  look: handDrawn
  theme: neutral
---
flowchart LR
    C["Client"]
    CS1["Chat Server"]
    CS2["Chat Server"]
    PS[("Redis Pub/Sub")]
    DB[("Database<br/>(DynamoDB)")]
    C -->|"WS Connection"| CS1
    CS1 -->|"Subscribe to Topics<br/>for UserId"| PS
    CS2 -->|"Subscribe to Topics<br/>for UserId"| PS
    CS1 --> DB
    CS2 --> DB
```

Worried Redis can't keep up? Canva published a benchmark where one Redis host handled 100,000 mouse-position updates per second at 27% CPU. Pub/Sub just passes messages along, so it's very efficient.

**Challenges.** Going through Redis adds a few milliseconds of latency. Each Chat Server also needs a connection to each Redis node, but there aren't many of those, so it's manageable.

#### Should channels be per user or per chat?

A natural follow-up: why one channel per **user** instead of one per **chat**? It depends on how many chats each user has and how big they are. Two scenarios make it clear.

**Scenario 1: lots of 1:1 chats** (say each user has 250 of them).

- *Per chat:* each Chat Server has to subscribe to 250 channels for every connected user. Sending publishes to 1 channel.
- *Per user:* 1 subscription per connected user. Sending publishes to 1 channel (the recipient's).

Per user wins easily: 1 subscription instead of 250.

**Scenario 2: one big chat with 100 people.**

- *Per chat:* 1 subscription per user, and a send publishes to 1 channel.
- *Per user:* 1 subscription per user, but a send has to publish to 99 channels.

Here per chat saves a lot of publishing.

WhatsApp is mostly 1:1 chats, and we've capped groups at 100. So **per user** is the right default.

For senior and staff candidates, this is a small version of the **celebrity problem**: a rare case (big groups) causing a lot of the load. A fix is to switch strategy by chat size. When a user connects, also subscribe them to the channels of any chats above a threshold, say 25 people. Messages in those big chats go to the chat channel. Messages in small chats go to user channels. The tricky part is when a chat crosses the threshold: servers need time to subscribe, so for a short while we publish to both.

### 2) How do we handle multiple devices for one user?

So far each user has one device. In reality people have a phone, a laptop, maybe a tablet. If my phone got a message but my laptop was off, the laptop still needs that message when it wakes up. A per-user Inbox can't track that.

Multiple devices means we need to:

- Find all the active clients for a user.
- Retire clients that no longer exist, so we don't keep storing messages for them.
- Deliver each message to every client.

We can do this with small changes:

- Add a **Clients** table that maps each user to their client ids.
- When looking up a chat's participants, also look up each participant's clients.
- Make the **Inbox per client** instead of per user.
- When sending, write an Inbox entry and deliver to every client of each recipient.
- **Pub/Sub doesn't change.** Chat Servers still subscribe by user id.

To keep storage and throughput under control, cap it, for example at 3 clients per account.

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
    CS --> PS
```

### 3) What if the WebSocket connection silently dies?

People are often on bad networks. The socket can look open while nothing actually gets through, and we only find out when a send times out. TCP's own keepalive can take minutes to notice, which is far too slow for chat.

#### Bad solution: do nothing

**Approach.** Wait for TCP to time out and close the socket. The client reconnects and syncs from its Inbox.

**Challenges.** That can take minutes. The user stares at an app that looks connected but isn't, missing messages the whole time.

#### Good solution: ack timeouts on delivery

**Approach.** When the server sends a message, it waits for the client's ack. If no ack arrives within a short timeout (500 ms to 2 s), it retries. After a few failed tries it assumes the socket is dead and closes it, which forces the client to reconnect and sync from the Inbox. This reuses the ack we already have for clearing the Inbox.

**Challenges.** It only catches failures while we're sending. If the connection dies during a quiet period, we won't know until the next message.

#### Great solution: heartbeats

**Approach.** The server sends a small ping every 10 to 30 seconds. The client must reply with a pong within a few seconds (say 5). No pong, and the server closes the connection. The client reconnects and syncs from the Inbox. Dead connections are found in seconds, not minutes.

**Challenges.** It adds traffic. With 200 million connected users and a 10-second interval, that's 20 million ping/pong pairs per second. They're tiny, so in practice it's fine. The bonus is a clear upper limit on detection time: a 10 s interval plus a 5 s timeout means any dead connection is caught within 15 seconds.

### 4) What if Redis drops a message?

Pub/Sub is at-most-once. Because we write to the Inbox first, **every message is eventually delivered**. The question is how a client that's still connected finds out quickly that it missed one.

#### Good solution: periodic polling

**Approach.** Every 30 to 60 seconds, the client sends a "sync" request. The server checks its Inbox and sends anything still undelivered.

**Challenges.** Load grows with connected users. 200 million clients polling every 30 seconds is about 7 million queries per second just for syncing. Longer intervals help, but cost latency. Still, it's a tunable knob and "good enough" for a lot of cases.

#### Good solution: sequence numbers per chat

**Approach.** Give every message in a chat an increasing **sequence number**. Clients remember the last one they saw. If they get #5 but last saw #3, they know #4 is missing and ask for a re-sync. A separate Redis instance can hand out the numbers with `INCR`, which is an atomic increment.

**Challenges.** You only notice a gap when the next message arrives. If the chat goes quiet right after the missed message, nobody notices. You still need polling as a backstop.

#### Great solution: heartbeats plus a per-user sequence number

**Approach.** Combine the heartbeat from Deep Dive 3 with sequence numbers:

1. Keep **one counter per user**. Every message to that user increments it.
2. Put the user's current counter in every heartbeat ping.
3. If the client's own counter is behind, it requests a sync right away.

Missed messages are found within one heartbeat interval, and it costs almost nothing extra because we're already sending heartbeats.

**Challenges.** The per-user counter needs an atomic increment, which means another dependency like Redis `INCR`. The upside is that one counter catches missed messages across all of that user's chats.

In practice, real systems layer all of this: heartbeats catch dead connections, sequence numbers catch missed messages, and polling is the last safety net.

### 5) How do we handle out-of-order messages?

The short answer: **we mostly don't**.

Guaranteeing exact order in a distributed system is a lot of work. You'd have to hold messages back for a while in case an earlier one is late, then re-order them. Flink does this with watermarks. But chat users would rather see new messages immediately than wait for perfect order.

So we keep it simple:

1. All Chat Servers sync their clocks with **NTP** (Network Time Protocol). It isn't perfect, but it's close.
2. When a message reaches a Chat Server, the server stamps it with the time it was received.
3. Clients sort messages by that server timestamp.

Every client then shows the same order, even if messages arrive in a different order. Now and then a message will appear "above" one that was actually sent later. Users are fine with that.

### 6) How do we add "last seen"?

The interviewer asks: "How would you show when someone was last online?" We want it to be cheap and to scale.

#### Bad solution: write a timestamp on every action

**Approach.** Update a `lastSeen` field in the database every time the user does anything: sends, receives, or answers a heartbeat.

**Challenges.** Huge write volume. With 200 million connected users and heartbeats every 10 to 30 seconds, that's millions of writes per second for a feature that doesn't matter much. And the value is stale the moment it's written, so we're paying for consistency we don't need.

#### Great solution: store the last disconnect, and ask live servers for "online"

**Approach.** Two insights:

- We already know when a user **disconnects**, because their socket closes (or we close it after missed heartbeats).
- If a user is **online**, their Chat Server can just tell us.

So we keep a **LastSeen** table in DynamoDB with one row per user: the time of their last disconnect. We only write it when someone disconnects. A **conditional write** ("only update if the new time is later than the stored one") stops two servers from overwriting a newer value with an older one.

Two new commands:

```text
-> getLastSeen
{ targetUserId, requestingUserId }

<- updateLastSeen
{ targetUserId, reporter: DATABASE | SERVER, lastSeen: ONLINE | <date> }
```

How a lookup works:

1. The client sends `getLastSeen` for the person it wants to check.
2. The Chat Server does two things in parallel:
   - Reads the LastSeen table and publishes an `updateLastSeen` with that date to the requester's Pub/Sub channel.
   - Publishes a `getLastSeen` to the **target user's** Pub/Sub channel.
3. If the target is connected, their Chat Server receives that and publishes an `updateLastSeen` saying **ONLINE** to the requester's channel.
4. The client merges the two answers. If it got ONLINE, show the green dot. If not, show the last disconnect time.

This needs one row per user and one write per disconnect. Very cheap.

**Challenges.** For an online user, the two answers can arrive at slightly different times. The client should either wait a moment before showing anything or update the display smoothly. And we rely on Chat Servers to record disconnects, so if a server crashes it may not write them. Users still connected will reconnect to another server shortly anyway. To be safer, we can also write to the LastSeen table on connect.

---

## Final Design

After the deep dives, the whiteboard looks roughly like this:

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

The source's final whiteboard is the "adding clients" picture. Blob Storage comes from the media step, so it's drawn here too.

| Component | What it does |
|---|---|
| Client | Phone or computer app. Keeps one WebSocket open, acks every message, uploads and downloads media directly |
| L4 LB | Forwards long-lived TCP/WebSocket connections to a Chat Server |
| Chat Server | Holds user connections, writes messages and Inbox entries, publishes and subscribes on Pub/Sub, sends heartbeats |
| Redis Pub/Sub | Passes messages between Chat Servers. One channel per user, sharded by user id. At-most-once, stores nothing |
| Database (DynamoDB) | Chat, ChatParticipant (with a GSI by participant), Message, Inbox (per client), Clients. TTL clears old data after 30 days |
| Blob Storage | Holds media with a 30-day TTL. Accessed with pre-signed URLs |

### Sending a message, end to end *(extra)*

```mermaid
sequenceDiagram
    autonumber
    participant A as Sender Client
    participant S1 as Chat Server 1
    participant DB as DynamoDB
    participant PS as Redis Pub/Sub
    participant S2 as Chat Server 2
    participant B as Recipient Client
    A->>S1: sendMessage (chatId, message)
    S1->>DB: get participants and their clients
    S1->>DB: write Message and one Inbox row per client
    S1-->>A: SUCCESS with messageId
    S1->>PS: publish to recipient user channel
    PS->>S2: deliver (S2 is subscribed for that user)
    S2->>B: newMessage
    B-->>S2: ack RECEIVED
    S2->>DB: delete Inbox row for that client
    Note over B,S2: If Pub/Sub drops it, the Inbox row stays and the client syncs later
```

### Reconnect and sync *(extra)*

```mermaid
sequenceDiagram
    autonumber
    participant B as Client
    participant S as Chat Server
    participant PS as Redis Pub/Sub
    participant DB as DynamoDB
    B->>S: open WebSocket
    S->>PS: subscribe to user channel
    S->>DB: read Inbox rows for this client
    S->>DB: load those messages
    S->>B: newMessage for each one
    B-->>S: ack each one
    S->>DB: delete acked Inbox rows
```

---

## More Follow-up Questions *(extra)*

**How do offline users find out they have a message?**
If the recipient has no live connection, the Chat Server (or a small notification worker) sends a push notification through APNs or FCM. The push just wakes the app. The message itself still comes from the Inbox when the app connects.

**How do read receipts and "delivered" ticks work?**
They're just more messages. When a client acks, the server can tell the sender "delivered". When the user opens the chat, the client sends a "read up to message X" event, which travels through the same Pub/Sub path. In groups, only show "read" when everyone has read it.

**What about typing indicators?**
Send them over Pub/Sub only. Don't store them, and it's fine if some get lost. Throttle them on the client to one every few seconds.

**How does end-to-end encryption change things?**
The server can't read messages. Clients encrypt for each recipient device (that's the Signal protocol), so the server stores and forwards ciphertext. Our design barely changes, but it's another reason the Inbox is per client: each device gets its own encrypted copy. Media is encrypted before upload, and the key travels inside the message.

**How do we stop duplicate messages when the client retries?**
Have the client generate a message id (or an idempotency key) before sending. If the server sees the same id twice, it returns the original result instead of writing again. Clients also ignore a `newMessage` they've already shown.

**What if a Chat Server crashes?**
All its users lose their sockets, reconnect through the L4 LB to other servers, resubscribe, and sync from their Inbox. Nothing is lost, since everything was saved before delivery. Add random jitter to reconnects to avoid a thundering herd.

**How would you go multi-region?**
Keep users' connections in the nearest region. Pub/Sub stays regional, and cross-region messages go through a replicated store or a regional relay. The source mentions regionalization and cell-based architecture as good staff-level topics.

**What if groups had to be much bigger, like 1,000+?**
Fan-out per user gets expensive. Lean on the per-chat channel idea from Deep Dive 1, and consider storing one copy of the message with a per-member "read up to" pointer instead of one Inbox row per member.

---

## What is Expected at Each Level?

**Mid-level (E4).** Mostly breadth (about 80% breadth, 20% depth). Define the API clearly and get to a working high-level design that meets the requirements. Expect to be asked what a WebSocket is and how it works. The scaling story can have rough edges, as long as you know where they are. It's fine if the interviewer drives the later part.

**Senior (E5).** About 60% breadth, 40% depth. Move quickly through the high-level design so there's time for scaling and reliability. Knowing consistent hashing and how long-lived sockets behave is expected. Be able to argue trade-offs, for example per-user versus per-chat channels, in terms of scale, performance and maintainability.

**Staff+ (E6+).** About 40% breadth, 60% depth. Go two or three levels deep on failure modes and bottlenecks, and spot problems before being asked. Good topics include fault tolerance, database tuning, regionalization and cell-based architecture. The interviewer should only need to focus the conversation, not steer it.

---

## Common Mistakes

- Using REST and polling for the main message flow instead of a WebSocket.
- Skipping the client ack, so there's no way to know a message really arrived.
- Pushing to the recipient before saving the message, so a dropped push means a lost message.
- Adding more Chat Servers behind a load balancer without solving routing between them.
- One Kafka topic per user.
- Sending media through the Chat Server or storing it in the database.
- Relying on TCP keepalives to notice dead connections.
- Trying to guarantee perfect message ordering instead of sorting by server time.
- Writing "last seen" on every heartbeat.
- *(extra)* Trusting a `userId` sent by the client instead of the authenticated connection.
- *(extra)* Keeping messages forever, which breaks the "don't store longer than needed" requirement.

---

## Real-World Trivia *(extra)*

Nice to drop in at senior or staff level. Don't build your answer around it.

- WhatsApp ran on **Erlang** and FreeBSD. In 2012 they reported over 2 million concurrent connections on a single server.
- When Facebook bought WhatsApp in 2014, it had about 450 million users and roughly 50 engineers.
- WhatsApp's end-to-end encryption is built on the **Signal protocol**, rolled out to all users in 2016.
- Its wire protocol started as a trimmed-down version of **XMPP**, sometimes called FunXMPP.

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
