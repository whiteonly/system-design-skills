# Chat, notifications and email

Designs: WhatsApp-type chat, a small chat on Redis, Facebook chat and presence, push notifications, email delivery, Gmail.

## Design a chat app like WhatsApp

**Scope.** One-to-one and group chat, media, sent/delivered/read receipts, last seen, offline delivery, several devices per user. Quality: online delivery p99 under 500 ms in a region, no acknowledged message lost, one order per conversation. Out: calls, payments.

**Estimates.** 50M daily users x 40 messages = 2 billion a day: 23k/s, peak 70k/s. At 100 B of text plus 100 B of metadata: 400 GB a day, 1.2 TB with three copies. Media: 5% of messages x 100 KB = 10 TB a day. Connections: 25M at peak; 250k per server gives 100 servers plus zone headroom. The source of load is connections and fan-out, not message bytes.

At WhatsApp scale, for comparison: the [2025 walk-through](https://newsletter.systemdesign.one/p/whatsapp-system-design) assumes 500M daily users x 20 messages = 10 billion a day, 115k/s on average, 350-500k/s at peak, 10 TB a day at 1 KB each, and 50M open connections. Most of that is deleted from the server soon after delivery, so what you store is the undelivered part (30 days) plus whatever history the product keeps.

> Source correction: it then takes 10 KB/s per open connection and gets 500 GB/s. Its own message rate says otherwise: 115k/s x 1 KB, in and out, is about 0.23 GB/s on average and about 1 GB/s at peak. Idle connections cost memory and heartbeats, not bandwidth.

**Data model.**

```
conversations(conv_id PK, type, title, last_seq)
members(conv_id, user_id, role, joined_seq)      + reverse index user_id -> conv_id
messages: partition conv_id (+ bucket), sort seq -> sender_id, client_msg_id, body, media_key, created_at
read_state(conv_id, user_id, delivered_seq, read_seq)
device_inbox: partition device_id, sort inbox_seq -> conv_id, seq      -- until acknowledged
sessions(user_id -> [device_id, server_id, expires])                   -- in memory
```

A wide-column store suits `messages`: append-heavy, read as a range by conversation. Add a bucket (for example seq / 100,000) so a busy group does not grow an unbounded partition. Receipts are two high-water marks per member, not one row per message per reader: a 100-person group with 1,000 messages would otherwise create 100,000 rows.

> Source corrections: the [AlgoMaster lesson](https://algomaster.io/learn/system-design-interviews/design-whatsapp) (June 2026) keeps a receipt row per message and member. With its own numbers (20 billion messages a day, 30% to groups of 20) that is 6 billion x 19 + 14 billion = 128 billion rows a day, 1.5M/s, six times the message rate. It also says that the key `(group_id, user_id)` answers "which groups is Ana in?". It does not: that needs the reverse index above.

*A one-to-one chat needs no lookup to find its ID.* Sort the two user IDs and hash the pair: both sides compute the same `conv_id`, and two people who write to each other first at the same moment do not create two chats. Groups get a random ID.

**The chat list** is the first screen, and easy to forget: my conversations, newest first, with a preview and an unread count. Two ways:

- *A row per member, rewritten on each message* (the lesson's choice): one read to show, but a message to a 500-person group rewrites 500 rows. If time is part of the sort key in a wide-column store, each move is a delete plus an insert, and the tombstones pile up in the partition you read most.
- *Derive it*: unread = `last_seq - read_seq`, and the client keeps its own sorted list and asks only for conversations that changed. Choose this for apps with a local database. Use the first way for a web client that starts empty, update it asynchronously, and keep `conv_id` alone in the key.

**API.** HTTP for history, media and settings; a WebSocket for live traffic.

```
-> send    {client_msg_id, conv_id, body}
<- ack     {client_msg_id, seq, server_time}         -- "sent": durable on the server
<- deliver {conv_id, seq, sender, body}     -> delivered {conv_id, seq}     -> read {conv_id, seq}
GET /v1/conversations/{id}/messages?before_seq=&limit=50
```

**High-level design.**

```
client <=> connection servers <-> session registry
              |  send
              v
        chat service -> assign seq + persist -> log -> delivery workers
                                                        |-> online device: its connection server
                                                        |-> offline: device inbox + push notification
media: client -> presigned upload -> object store; the message carries key, hash, thumbnail
```

Connection servers hold sockets and nothing else, so they change rarely. Business logic deploys behind them without dropping connections. They come and go, so they register themselves: address, region and capacity in a service registry with a health check, and the load balancer follows that list ([example with Consul: heartbeat every 10 s, removed after 30 s](https://newsletter.systemdesign.one/p/whatsapp-system-design)).

> Source corrections: (1) that article acknowledges the sender first and puts the message in the queue afterwards. A crash between the two loses a message shown as "sent", against its own requirement. Acknowledge after the log has it on several replicas. (2) WebSocket does not need a layer 4 balancer; common layer 7 proxies pass the upgrade. What matters is a long idle timeout and slow draining. Sticky sessions are not needed either, although the AlgoMaster lesson asks for them: a WebSocket is one TCP connection and stays where it was opened. On reconnect any server will do, because the registry is updated. (3) It uses a client heartbeat of 30 s in one place and 5 s in another. For 50M connections that is 1.7M/s against 10M/s, so the choice matters.

**Deep dive 1: ordering and duplicates.** Clocks on phones are unreliable, so the server assigns a sequence per conversation: a conditional increment of `last_seq` on the partition that owns the conversation. Total order inside a conversation is enough; a global sequence would be a bottleneck with no product benefit. The client creates `client_msg_id`; a unique constraint on `(conv_id, client_msg_id)` makes retries safe. Delivery is at-least-once, and the receiver drops a `seq` it already has. A gap in `seq` tells the client to fetch the missing range.

> Source correction: a queue with best-effort ordering does not give the order that chat needs, and a broker does not give end-to-end exactly-once. Order comes from the per-conversation sequence, and exactly-once *effect* from the IDs.

**Deep dive 2: finding the recipient.** The registry maps user to server with a TTL refreshed by heartbeats. Routing choices: look up and call the right server directly (precise, needs a fresh registry), publish to a per-server topic (simpler to retry), or publish to a per-user channel. If the entry is stale, the target server answers "not here" and the worker falls back to inbox plus push. The message is already durable, so no path loses it.

The [second part of that walk-through](https://newsletter.systemdesign.one/p/design-a-chat-system) (2025) compares the ways for servers to reach each other:

| Way | Verdict there | Remember |
|---|---|---|
| Kafka topic per user | No: at an assumed 50 KB per topic, 1 billion users is 50 TB of metadata | Kafka is for thousands of busy topics |
| Hash the user to a fixed server | Works, no registry | Every server talks to every other; adding a server moves live connections |
| Redis Pub/Sub channel per user | Its choice: the server holding Bob subscribes to `user:bob` | At-most-once, so it carries only the live copy |

With per-user channels, subscribe *before* reading the inbox when a device connects, then merge by `seq`; the other order leaves a gap. "Nobody was listening" is your signal to send a push. `PUBLISH` returns the number of receivers, but in a Redis Cluster it counts only those on the same node, so use sharded Pub/Sub or the registry for that decision.

**Deep dive 3: groups.** For groups up to about 1,000, write once to the conversation and fan out *pointers* to member devices. Look up all members' servers in one batch and send one call per *server* with a list of recipients, not one per member. The connection server can do this itself for small groups (the lesson suggests under 100) and leave larger ones to queue workers; a crash halfway is harmless, as members fetch by cursor. For channels with 100k members, do not write per-member inboxes: online members subscribe, others pull from `last_read_seq` on open.

> Source note: a 100-person cap appears in the source, and 200 in [another course](https://interviewready.io/learn/system-design-course/whats_app_system_design/system_requirements). WhatsApp's limit has been raised several times since (1,024 when last known; check current docs).

**Deep dive 4: several devices and offline.** Each device has its own cursor. On reconnect it sends `{conv_id: last_seq}` for changed conversations and gets the difference. Delete from an inbox only on acknowledgement. Expire undelivered items after a stated period, such as 30 days.

> Source correction: the lesson keeps *one* marker per user, "last message ID received", and reads everything after it from the message store. Two things break. Messages are partitioned by conversation, so no single range holds "everything for Ana". And its IDs are timestamps from many servers: a message stamped earlier but stored later falls behind the marker and is never delivered. Use a cursor per conversation over a sequence given by one writer, or an inbox per device with its own sequence. Syncing by timestamp has the same hole.

**Storage writers.** Consumers read the log in batches, group by partition, write, and only then commit the offset. A crash repeats a batch, which is harmless when the row key is `(conv_id, seq)`. Send broken messages to a dead-letter queue so they do not block the rest. Alert on lag in *seconds*: the article's threshold of 10,000 messages is a tenth of a second of traffic at 115k/s.

> Source correction: the article batches 1,000 messages per database shard and says that Cassandra applies such a batch as all or nothing. That holds in full only inside one partition. A logged batch over many partitions gets there eventually, without isolation, and loads one coordinator. Send concurrent single-partition writes instead. There is also no "duplicate key" error to catch, since an insert overwrites.

**Deep dive 5: presence and last seen.** 25M heartbeats every 30 s is 833k/s. Handle them on the connection server; write to the shared store only on change plus a slow refresh. Send presence only to people with that chat open, not to all contacts: a user with 500 contacts who flaps on a train would otherwise trigger thousands of updates. Wait about 10-30 s before announcing "offline". For *last seen*, let the client mark each request as made by the person or by the app: a background poll or a delivery receipt must not make somebody look awake ([course](https://interviewready.io/learn/system-design-course/whats_app_system_design/system_requirements)). Presence is also the first thing to drop under load, for example at New Year. The full design, with timers, flapping and hand-over between servers, is in `live-interaction.md`.

**Deep dive 6: end-to-end encryption.** The server stores ciphertext and public keys. Each device publishes identity and one-time prekeys; pairs use the Double Ratchet, groups use sender keys. The initial key exchange uses the recipient's identity key, one signed prekey that is replaced from time to time, and a one-time prekey taken from a stock that the device refills; that is what lets Alice write while Bob is offline. For one-to-one chats encrypt once per recipient *device*, which includes the sender's other devices. For groups, each sender distributes a sender key once, then encrypts each message a single time; replace it when somebody leaves. Consequences to state: no server-side search, no server-side media transcoding, and abuse reports must carry content from the client. (`sd-security-identity`)

> Source corrections to the [encryption part](https://newsletter.systemdesign.one/p/design-a-chat-system): "100 signed prekeys" mixes two kinds; it is one signed prekey and a batch of one-time ones. Message keys advance with every message, but a new Diffie-Hellman step comes only when the conversation changes direction. Push previews are possible: the app decrypts on the device before showing the alert. And its storage service extracts mentions and links and feeds a search index, which cannot be done on ciphertext. Say early whether the design is encrypted end to end, because it removes boxes from the diagram.

**Bottlenecks and failures.**

| Failure | Effect | Response |
|---|---|---|
| Connection server dies | 250k clients reconnect | Exponential backoff with jitter; spare capacity; resume from cursor |
| Registry down | Cannot route live | Deliver by inbox and push; clients poll slowly |
| Message partition unavailable | Those chats cannot send | Quorum replicas; client queues and shows "pending" |
| Push provider slow | Late alerts | Separate queue; chat unaffected |

Watch: send-to-ack p99, ack-to-deliver p99, undelivered age, reconnect rate, sequence gaps per client.

**Follow-ups.** Message edit and delete (new events that refer to a seq), search (client index if encrypted), region choice (home a conversation in one region so that one writer assigns seq), backup, spam control. Real scale: [The WhatsApp architecture](http://highscalability.com/blog/2014/2/26/the-whatsapp-architecture-facebook-bought-for-19-billion.html).

### Simplified one-to-one flow

If you have five minutes: Alice connects by WebSocket; presence marks her online and tells interested friends. She sends to chat server A. A gets a sequence, stores the message, and puts it on a sync queue. A worker checks Bob: if online, it forwards to his chat server B, which pushes on his socket; if offline, it calls the push provider. Bob's client acknowledges, and Alice sees "delivered".

## Build a small chat with Redis

For hundreds to a few tens of thousands of users, one Redis can hold the state and move the messages.

**Scope and estimates.** 10k users online, 50 messages/s into rooms of 20: 1,000 deliveries/s. Tiny for Redis.

**Data model.** `room:{id}:members` set; `room:{id}:messages` stream (or a sorted set scored by time); `user:{id}` hash. **API.** WebSocket `join`, `send`, `leave`; HTTP for history.

**High-level design.** Each app server holds sockets and *one* subscriber connection per process, separate from the connection used for commands (a RESP2 connection in subscribe mode cannot run normal commands). Joining loads members and the last 50 messages, then announces the member. Sending does this:

```
XADD room:42:messages MAXLEN ~ 10000 * from alice body "hi"
PUBLISH room:42 "{...}"
```

**Deep dive: pub/sub forgets.** Redis Pub/Sub delivers at most once. A subscriber that blinks misses the message, and a slow one is disconnected when its output buffer limit is exceeded. So treat the publish as a hint: the client keeps the last stream ID and calls `XRANGE` after reconnecting, or servers read with `XREAD BLOCK`. A sorted set scored only by arrival time also has a trap: identical members collapse and equal scores sort by content. Streams give a unique, ordered ID.

**Bottlenecks.** Memory (trim, archive to a database); asynchronous replication means a failover can lose the last writes; in a cluster, ordinary Pub/Sub is broadcast to all nodes, so use sharded Pub/Sub (Redis 7+). **Follow-ups.** When to leave: durable history, more than one region, or rooms so big that one key is hot. Then move to the design above.

## Design Facebook chat

The same messaging core with two twists: it lives in a web page, and it shows which *friends* are online.

**Scope and estimates.** 100M online users with 50 friends each. Naive presence: if each user changes state 10 times a day, 100M x 10 x 50 = 50 billion updates a day, 579k/s. Messages are far fewer: Facebook reported over 800 million a day in 2009, an average of 9,300/s. So presence is the hard part.

**Data model and API.** `presence(user_id -> last_active, state)` in memory, partitioned by user; `GET /v1/presence?friends=batch` and a stream of deltas on the open connection.

**High-level design.** Channel servers hold the connections (long polling historically, now WebSocket or server-sent events). Presence servers collect activity in memory from channel servers and answer batch queries.

**Deep dives.** *Pull and batch presence*: the client asks for the friends visible on screen every 30-60 s, instead of a push for every change. *Several tabs*: share one connection per browser through a `SharedWorker` or `BroadcastChannel`; a message read in one tab clears in the others. *Launch safely*: dark-launch, where real pages send invisible chat traffic to prove capacity before any UI appears. *Runtime choice*: Erlang-type lightweight processes suit millions of mostly idle connections; Go and event loops do too.

**Case: how Facebook launched it (2007-2009).** From [an engineer's slides](http://www.erlang-factory.com/upload/presentations/31/EugeneLetuchy-ErlangatFacebook.pdf):

- *Split.* The web tier (PHP) accepts a sent message by ordinary AJAX and passes it to the *channel* servers (Erlang) and to a chat logger (C++) that keeps history between page loads. A channel is one short, sequence-numbered queue per user, read by long polling, one open request per tab. The friends list is polled separately.
- *Presence.* Channel servers are the authority on who is connected and periodically ship that to in-memory presence servers (C++), which clients query.
- *Partitioning.* User IDs are divided, and each part is served by a small cluster, where any node can route.
- *Launch.* A one-night hackathon prototype in January 2007, then about four engineers from autumn. Hidden load tests began in February 2008, the first real message was sent on 6 April, and all 70 million users had it on 23 April.
- *One year on.* 200 million active users, 7+ million channels at peak on 100+ machines (roughly 70,000 each). Work grew 9-10 times and machines about twice.
- *Erlang in practice.* A bug kills one user's process instead of the server; code is replaced in about 20 seconds without dropping connections; idle processes hibernate to save memory. Error logging itself could exhaust a node's memory, so limit it.

Take the split and the dark launch today. Long polling per tab was right for the browsers of 2008; use a WebSocket now.

**Bottlenecks.** Connection memory, reconnect storms, presence fan-out. **Follow-ups.** Typing indicators (ephemeral, never stored), history, blocked users.

## Design a push notification service

**Scope.** Internal services request notifications; users get them by mobile push, web push, SMS or email, subject to preferences. Quality: transactional within 5 s p95; marketing may take minutes; never send a duplicate for the same event; at-least-once internally.

**Estimates.** 1 billion a day: 11.6k/s average. A broadcast to 100M devices in 10 minutes is 167k/s, which sets the peak. Tokens: 200M users x 2 devices x 250 B = 100 GB.

**How provider push works.** The app gets a device token from the platform (Apple Push Notification service, Firebase Cloud Messaging, Web Push) and sends it to your server. Your server calls the provider with the token and payload. The provider keeps one shared connection per device, which saves battery, stores for offline devices within a time limit, and may collapse messages. Provider acceptance does not prove delivery or display.

> Source correction: current FCM servers authenticate with short-lived OAuth 2.0 credentials on the HTTP v1 API. The older flow with a server key was retired in 2024. A registration token is also not permanent: it changes on reinstall, restore or data clear.

**Data model.**

```
devices(user_id, device_id, platform, token, last_seen, status)
preferences(user_id, category, channel, enabled, quiet_hours, timezone)
templates(id, locale, version, body)
notifications(notification_id PK, dedupe_key UNIQUE, user_id, category, state, attempts, created_at)
```

**API.** `POST /v1/notifications {dedupe_key, user_id | segment, template, params, priority, expires_at}` returns 202.

**High-level design.**

```
services -> API -> validate + dedupe -> log
   -> planner (preferences, quiet hours, caps, locale) -> queue per channel and priority
   -> senders (rate limits, retries) -> APNs / FCM / SMS / SMTP -> receipts -> status + analytics
```

**Deep dives.**

- *Isolation.* Separate queues for one-time codes, transactional and marketing, and inside each a queue per channel, so a slow SMS provider does not hold back email. A 100M broadcast must never delay a login code.
- *Segment expansion.* Split 100M recipients into chunks of 10k user IDs; each chunk is a retryable job with a checkpoint.
- *Failure handling.* Retry timeouts and 429 or 5xx with backoff and jitter, up to `expires_at`. Delete a token when the provider says it is unregistered. Dead-letter the rest. A retry after a timeout may duplicate: use collapse IDs and client-side dedupe.
- *Scheduled sends.* Store `(due_minute, shard, notification_id)`. Partitioning by time alone, as in the [AlgoMaster design](https://algomaster.io/learn/system-design-interviews/design-notification-service) (June 2026), puts all of "9:00 tomorrow" on one partition; its own peak is a million messages in one minute, about 16,700/s. For "9:00 in the user's time zone", store the wish and the zone name and compute the instant late, since clock rules and travel change it. Pick rows with `due <= now` that nobody has claimed, never `due = now`.
- *Check twice.* Preferences, opt-outs and quiet hours are read when the request arrives, but a scheduled message may leave a week later. Check again just before sending. Login codes and security alerts skip quiet hours and caps; marketing never does.
- *One event, several channels.* The dedupe key is (event, user, channel). For most alerts choose an order instead of sending all at once: push first, then SMS if it is not opened in some minutes. It is cheaper and less annoying.
- *Address by user.* Callers send a `user_id`; the service finds the email or token. Otherwise each caller holds contact data and can bypass an opt-out.
- *Frequency caps.* A per-user counter in a sliding window, reserved in the same atomic step that checks it (two senders that both read "1 of 2 used" will send three). Add digesting: "Ana and 4 others". Too many alerts lose the permission for good, so the cap protects the channel.
- *Payload.* About 4 KB on the common platforms (check current docs), and content passes through a third party: send an ID and let the app fetch private data.

**Bottlenecks.** Provider limits, SMS cost (and SMS pumping fraud: cap by prefix and country), token table write load at app start. Watch: queue age per priority, acceptance rate per provider, unregistered rate, open rate. **Follow-ups.** In-app inbox (same event, separate store), scheduled local-time sends, provider failover for SMS and email.

## How email is delivered

Know the roles, then the protocol steps.

| Role | Job |
|---|---|
| MUA, mail user agent | The app a person writes and reads in |
| MSA, submission agent | Accepts mail from an authenticated sender (port 587 or 465) |
| MTA, mail transfer agent | Relays between domains by SMTP on port 25 |
| MDA, delivery agent | Files the message in a mailbox, applies rules |
| IMAP / POP3 / JMAP or a private API | Lets the reader's client fetch mail |

Alice sends to bob@example.com. Her client submits with authentication. Her server signs the message (DKIM) and queues it. It asks DNS for the MX records of `example.com`, connects to the lowest preference number first, upgrades to TLS, and sends. Bob's server checks the source address, SPF, DKIM and DMARC, runs spam and malware filters, then answers `250` and takes responsibility. A `4xx` means retry later; `5xx` means bounce. Retries commonly run for several days. Bob's client then syncs with IMAP (keeps mail and state on the server) or POP3 (downloads it).

> Source correction: MTA stands for mail *transfer* agent. Outlook against Exchange uses its own protocol, not SMTP, between client and server; standard clients use SMTP submission.

## Design Gmail

**Scope.** Send, receive, threads, labels, search, attachments up to 25 MB, spam filtering, sync over many devices. Quality: a received message is never lost after `250`; mailbox list p99 under 300 ms; search over the whole mailbox.

**Estimates.** 100M users x 30 messages a day = 3 billion: 34.7k/s, peak 100k/s. Metadata 2 KB each: 6 TB a day. Bodies and attachments 50 KB on average: 150 TB a day, 55 PB a year before redundancy. Reads are roughly equal to writes, and most mail is never opened, so cheap storage matters.

**Data model.** Everything a request needs belongs to one user, so partition by `user_id`.

```
messages(user_id, message_id, thread_id, from, subject, snippet, received_at, blob_ref, flags)
labels(user_id, label_id, received_at desc, message_id)     -- a label is an index entry, not a folder
threads(user_id, thread_id, last_message_at, participants)
history(user_id, change_id, op, message_id)                 -- drives sync
blobs(sha256 -> object)                                     -- attachments
```

**API.** `GET /v1/messages?label=&cursor=`, `GET /v1/threads/{id}`, `POST /v1/messages/send` with an idempotency key, `POST /v1/messages:batchModify`, `GET /v1/history?since=change_id`, `GET /v1/search?q=`. IMAP is a gateway on the same store.

**High-level design.**

```
inbound:  internet -> SMTP edge (reputation, limits) -> durable queue -> auth checks, malware, spam model
            -> delivery worker -> mailbox store + blob store -> index update -> push to devices
outbound: API -> outbox (undo window) -> sign -> per-domain queues -> remote MX
read:     client -> API -> mailbox store / cache
```

**Deep dives.**

- *Acceptance.* Reply `250` only after the message is on durable, replicated storage. Senders retry, so deduplicate on message ID plus recipient plus content hash.
- *Threads.* Use `References` and `In-Reply-To`; fall back to subject and participants inside a time window. Store the thread ID at delivery.
- *Search.* An index per user, not one global index: queries never cross users, deletion is clean, and the index lives beside the mailbox. Update asynchronously with a few seconds of lag.
- *Sync.* A device remembers the last `change_id`, asks for changes since then, and falls back to a full sync if history has been trimmed. Push only says "something changed".
- *Spam.* Layers: connection reputation, authentication results, content model, user reports. False positives cost more than misses, so quarantine instead of dropping.
- *Outbound reputation.* Queue per destination domain with adaptive rates; warm up new addresses; process bounces and complaints; separate bulk from personal traffic.
- *Attachments.* Content-addressed storage removes duplicates. If each user has their own encryption key, cross-user dedupe is lost: choose.

**Bottlenecks and failures.** One huge mailbox (split by time bucket), a mailbox partition outage (mail queues at the edge, so nothing is lost), index lag, an outbound domain that throttles you. Watch: queue age by domain, time to inbox, spam-report rate, bounce rate.

**Follow-ups.** Snooze and scheduled send (a delay queue), legal hold and retention, shared mailboxes, end-to-end encryption (kills server search), migration by IMAP import. Interface growth story: [Scaling Mailbox](http://highscalability.com/blog/2013/6/18/scaling-mailbox-from-0-to-one-million-users-in-6-weeks-and-1.html).
