# Messaging, presence and push

Tags: [V] opened and checked December 2026, [S] secondary, [R] recalled.

Contents: Discord, Slack (message path, start-up and edge cache, shared channels), WhatsApp, Telegram, Push notification systems, Netflix push, LinkedIn presence, Messenger at New Year, Riot chat, LINE stickers, Mailbox launch, Others, Comparison

## Discord: message storage

Source: [How Discord Stores Trillions of Messages, March 2023](https://discord.com/blog/how-discord-stores-trillions-of-messages) [V]; the earlier MongoDB history is from the source guide [S].

| Year | Store | Size | Why it changed |
|---|---|---|---|
| 2015 | One MongoDB replica set | 100 million messages by about November | Data and index outgrew RAM; latency unpredictable [S] |
| 2017 | Cassandra, 12 nodes | Billions | Growth [V] |
| Early 2022 | Cassandra, 177 nodes | Trillions | Hot partitions, compaction backlog, GC pauses, on-call load [V] |
| May 2022 | ScyllaDB, 72 nodes at 9 TB | Trillions | Current as of the 2023 post [V] |

**Data model** [V]: partition key = (channel ID, time bucket); rows ordered by a time-sortable ID. A bucket keeps partitions bounded. A busy channel still puts its whole current load on one partition, replicated three times, and quorum reads let one slow partition hurt unrelated queries on the same nodes.

**The fix had two halves** [V]:

1. *Data services* in Rust between the API and the database, one gRPC endpoint per query and no business logic. Requests are routed by consistent hash of channel ID, so all readers of a channel meet in one process, where identical in-flight reads share one database query.
2. *ScyllaDB*: Cassandra-compatible, C++, one shard per core, no garbage collector.

**Results, p99** [V]: history fetch from 40-125 ms to 15 ms; insert from 5-70 ms to a steady 5 ms. Both halves shipped, so do not credit the database alone.

**Coalescing, the part worth copying.** It works at any scale and needs no new database.

```go
// golang.org/x/sync/singleflight: concurrent callers with one key share one result
var g singleflight.Group

func Recent(ctx context.Context, ch, bucket int64) ([]Msg, error) {
    key := fmt.Sprintf("%d:%d", ch, bucket)
    res := g.DoChan(key, func() (any, error) {
        // Detached context: one caller cancelling must not fail the others
        c, cancel := context.WithTimeout(context.Background(), 2*time.Second)
        defer cancel()
        return db.RecentMessages(c, ch, bucket)
    })
    select {
    case r := <-res:
        if r.Err != nil { return nil, r.Err }
        return r.Val.([]Msg), nil   // shared: callers must not modify it
    case <-ctx.Done():
        return nil, ctx.Err()
    }
}
```

Without routing by key, N instances still send up to N queries. If 50,000 people open one channel within the same 10 ms query, 100 randomly balanced instances send up to 100 queries; hash routing sends one. The cost is a hot instance, so cap concurrent waiters and watch its CPU.

**Migration** [V]: dual write, then a custom Rust migrator reading token ranges with checkpoints in SQLite, up to 3.2 million messages/s, about 9 days against 3 months estimated for the Spark tool. It stalled at 99.9999% on ranges full of old tombstones, which needed compaction first. Plan for the tail.

**Watch**: per-partition read rate, requests per coalesced group, compaction backlog, tombstones scanned per read.

## Slack: journey of a message

Source: [Real-time Messaging, April 2023](https://slack.engineering/real-time-messaging/) [V].

| Component | State | Job |
|---|---|---|
| Webapp | Stateless | API; accepts the send |
| Admin Server (AS) | Stateless | Finds the right channel server |
| Channel Server (CS) | In memory | Owns channels chosen by consistent hash; about 16 million channels per host at peak |
| Gateway Server (GS) | In memory, many regions | Holds the client WebSocket and its subscriptions |
| Presence Server (PS) | In memory | Who is online; users hashed to servers |
| CHARM | - | Manages the channel server hash ring, with Consul for discovery |

**Send path**: client → Webapp → AS → CS (hash of channel ID) → every GS worldwide subscribed to that channel → each client's WebSocket. Envoy fronts the edge. Stated delivery is about 500 ms worldwide.

**Why two stateful tiers?** GS scales with connections and belongs near users. CS scales with channels and must be the one place that orders a channel's messages. One tier would force every connection server to know every channel.

**Failure** [V]: a replacement CS is ready in under 20 seconds; meanwhile its channels see delays. The socket is a delivery path, not the record, so clients must refetch from the API after a reconnect [R]. Design for that: give each message a per-channel position and have clients ask "what came after N?".

**Presence** is the hidden cost. Broadcasting every status to a large workspace is quadratic: 10,000 users each changing state 10 times a day, seen by 10,000 = 1 billion notifications a day. Slack sends presence only for users visible on screen [V].

**Storage**: [Vitess, December 2020](https://slack.engineering/scaling-datastores-at-slack-with-vitess/) [V]. The first scheme put each workspace on one MySQL shard, which failed when one customer outgrew a shard. Vitess allowed sharding by other keys such as channel. Evaluation began in 2016, migration in 2017, and 99% of query load was on it by late 2020. Peak 2.3 million queries/s, median 2 ms, p99 11 ms. Rejected: writing sharding into the application (coupling), NoSQL and NewSQL (too much disruption to the relational model and MySQL tooling). Tenant-as-shard-key is a good start and a predictable trap: ask on day one what happens when one tenant is 100 times the median.

Slack's cell-style zones are in [incidents-reversals.md](incidents-reversals.md).

## Slack: start-up payload and edge cache

Source: transcript of [Scaling Slack](https://www.infoq.com/presentations/slack-scalability), QCon San Francisco 2017 [V]. Scale then: over 6 million daily users, over 5 million simultaneous connections at peak.

**Problem, from 2015**: a client began by downloading a snapshot of the whole team, then applied over 100 types of live event to it. This was quick to build and pleasant for a few dozen users. The payload grew with users and channels, so large teams connected slowly, and a network blip made everyone fetch the snapshot at once.

**Step 1, cheap fixes**: send only objects changed since the last visit, drop closed conversations, shorten avatar URLs to a hash (several megabytes for 10,000 users), open one channel first (over 30% less perceived wait), rate limits, load tests with synthetic large teams.

**Step 2, change the model**: clients load on demand from *Flannel*, a cache at the edge holding users, channels and membership. It also answers name completion and the channel switcher. At peak it served over 1 million queries/s, and a 200,000-user test team that could not load before now loaded.

Details worth copying:

- **Bridge for old clients**: old code assumed all data was local. Flannel watched the stream, guessed which user a client lacked, and sent a synthetic user-changed event just before the message. The client could then be converted gradually.
- **Subscribe, do not broadcast**: presence was 60% of all events. In a 1,000-person team, one change each makes 1 million deliveries. Clients now subscribe only to people on screen, which cut presence events by five times.
- **Store shared objects once**: each host kept a copy per team, wasteful once teams shared channels. One shared key space saved 22 GB per host and 1.1 TB overall. For the largest customer, p99 connect time fell from 40 s to 4 s.
- **Shard by topic, not team**: one message server per team was a single point of failure. With topics (a channel, a user, a direct message), a lost server hides some channels instead of locking a team out, and recovery is automatic, in seconds instead of minutes.

**Still unsolved at the talk**: two weeks earlier, half of all sockets dropped and reconnected together. The load balancer could not scale fast enough, and a new one had to be built and ramped up. Lazy loading reduces the cost of each reconnect, not their number, so add jittered backoff and admission control.

**Order of work**: they shipped a first design they knew was not ideal because it reached users sooner, then improved it over two years.

## Slack: shared channels

Source: [Slack engineering, September 2019](https://slack.engineering/how-slack-built-shared-channels-8d42c895b19f) [V].

From 2014 the workspace was the unit of everything: database shard, message server shard, search shard, permissions. A channel between two companies belongs to neither.

| Option | Verdict |
|---|---|
| Copy the channel into both workspaces' shards | Rejected: doubles data at over a billion messages a week, and two writes can disagree on history |
| One copy on the originating workspace's shard, plus a `shared_channels` row for each side | Chosen: reads and writes go to the single home |

Each side's row can override the name, topic and purpose, so two companies see one channel in their own terms.

**What it cost**

- Privacy was encoded in the ID prefix (`C` public, `G` private) and in the table used. Each side needed its own setting, so privacy became an explicit flag, and new `conversations.*` API methods replaced two older families. Never put a changeable property in an ID.
- "Can A see B?" stopped being "same workspace?" and became "do they share a channel?".
- The edge cache did not know outside users, so misses fell back to the main API and could overload it. It was taught to load outside profiles.
- Remaining work: per-request loops over members or workspaces, retention rules and encryption keys that differ on each side. One large customer had 160,000 active users and over 5,000 shared channels.

**Lesson**: a tenant shard key is also a product assumption. Before choosing it, ask whether two tenants will ever need to own one object together.

## WhatsApp: connections per server

Source: [High Scalability, February 2014](http://highscalability.com/blog/2014/2/26/the-whatsapp-architecture-facebook-bought-for-19-billion.html) [V]. It mixes 2014 totals with a 2012 talk on tuning, and warns that the overall architecture is only partly known.

**Totals, February 2014**: 450 million active users, 32 engineers, or about 14 million users each. 50 billion messages a day counting inbound and outbound, which averages 579,000 per second. Erlang on FreeBSD, hundreds of nodes, over 8,000 cores.

**Progress by measurement, not redesign (2012 talk)**

| Connections per server | What happened |
|---|---|
| 200,000 | Starting point; brittle under bursts |
| 425,000 | First wall: schedulers 95% busy while the CPU was 35-45% used, a sign of lock contention |
| Over 1 million | After the first round of fixes |
| 2 million | About a month later |
| 2.8 million | Peak |
| 3 million | Failed: message queues grew faster than they drained |

Fixes were in the scheduler, timers, the time-of-day lock, the memory allocator and the kernel's connection table. Only 16% of CPU went to running Erlang code, so rewriting application logic could never have saved more than that. Measure the ceiling of a fix before doing it.

**How they tested**: scripted load was of little use at this scale, since 1 million connections needs about 30 client hosts to have enough ports. They copied live traffic to a test system where side effects were safe, and also sent one server double or triple its normal share. One-minute metrics hid the trouble; one-second metrics showed it.

**Main health signal**: queue length of every process. A process with 600,000 queued messages, dequeuing 40,000/s, was projected to need 41 seconds to drain. At zero arrivals it would take 15 s, so arrivals were about 25,400/s: 600,000 / (40,000 - 25,400) = 41. The general rule is `drain = backlog / (service rate - arrival rate)`. It goes to infinity as the rates meet, which is why a system near capacity does not recover on its own.

**Hand-off model** [V]: the server queues a message until the recipient's client fetches it, tells the sender, and wipes it. Media goes to an HTTP server and only a link with a thumbnail passes through chat. This keeps server storage small. It suits one-to-one messaging with history on the device, not a searchable team archive.

**Headroom**: a football match raised outbound messages 35% exactly at the daily peak. Few servers was a goal, but so was deliberate spare capacity.

**What transfers**: few parts, one job, per-second metrics, copied production traffic, start from an existing server (ejabberd) and replace parts. **What does not**: a custom VM patch set, or Erlang by itself; the same article says Facebook's own chat left Erlang because it was hard to hire for. Later servers often held fewer connections because per-user work grew [R]. Losing a 2-million-connection host also means 2 million reconnects, so blast radius limits density before hardware does.

> Source note: the article once gives the starting load as 200 connections per server. Its other passages say 200,000.

## Is Telegram secure?

Source: [Telegram FAQ](https://telegram.org/faq) [V] and a source guide [S].

| | Cloud chats (default, and all groups) | Secret chats |
|---|---|---|
| Encryption | Client to server; stored encrypted by Telegram | End to end |
| Who could read | Telegram holds the ability to decrypt; keys are split between jurisdictions | Only the two devices |
| Sync over devices | Yes | No, bound to the device; lost on logout |
| Groups | Yes | One to one only [R] |

The architectural point: multi-device sync, server search and large groups are easy when the server can read content and hard when it cannot. Splitting keys between countries is a legal and operational control. It is not end-to-end encryption, because the operator can still assemble them. By contrast WhatsApp and Signal encrypt end to end by default [R].

> Source correction: the guide says third parties can intercept ordinary Telegram messages. They are encrypted in transit, so a network observer cannot simply read them; the exposure is to the operator and anyone who compels or breaches it. The guide also says secret chats do not work for normal one-to-one chat. They *are* one-to-one chats, but separate, started on purpose and not synced. Client support varies by platform; check the current apps.

For protocol design see sd-security-identity.

## How a push notification system works

Based on the source guide's outline [S], with production detail added [R].

```text
services ─► gateway ─► validate, dedupe ─► preferences ─► template ─► priority queues
                                                                       │ one per channel
             tracking ◄── provider callbacks ◄── APNs/FCM/SMS/email ◄── channel workers
```

1. **Gateway**: single and batch calls, authentication, per-caller quota. Requires an idempotency key such as `order-812:shipped`.
2. **Distribution**: user preferences, quiet hours, frequency caps, template and language. Decide *whether* to send before rendering.
3. **Queues**: separate by channel and by priority. One-time passcodes must never wait behind a marketing batch.
4. **Channel workers**: hold provider rate limits, retry with backoff, circuit-break per provider, fail over between SMS vendors.
5. **Tracking**: accepted, delivered, opened, failed. Provider "accepted" does not mean seen.

**Sizing**: a campaign to 20 million devices in 10 minutes needs 20,000,000 / 600 = 33,300 sends/s. If each provider call takes 100 ms, that is 3,330 in flight (Little's law). HTTP/2 multiplexing to APNs and FCM makes this practical.

**Failure modes**

| Symptom | Cause | Fix |
|---|---|---|
| Users get the same push twice | Retry after an ambiguous timeout | Idempotency key with a sent-record; accept at-least-once and use a collapse key |
| Passcodes arrive late during a sale | Shared queue | Separate priority queue and workers |
| Delivery rate decays | Dead device tokens | Delete tokens when the provider reports them unregistered |
| Users disable notifications | No frequency cap across teams | Central cap and digest |
| Backend spikes after a campaign | Everyone opens the app at once | Spread the send; pre-warm caches |
| Message is stale on arrival | Long queue or offline device | Set expiry; drop past-deadline work |

**Watch**: age of oldest message per queue, provider error by code, token invalidation rate, opt-out rate, end-to-end time for passcodes.

## Netflix: push at scale

Sources: guide [S], [RENO post](https://netflixtechblog.com/rapid-event-notification-system-at-netflix-6deb1d2b57d1) (refused loading; search excerpts only), [talk](https://www.infoq.com/presentations/neflix-push-messaging-scale).

- Events from users, systems or timers enter an event engine, are routed into queues by priority, and are handled by separate processing clusters, so a flood of low-value events cannot delay important ones [S].
- Every notification is also stored in Cassandra per device. Online devices get a push; others pull on their next start [S]. The pair gives low latency *and* eventual delivery. Copy this one.
- Delivery: FCM for Android, APNs for Apple, and Netflix's own Zuul Push (WebSocket or SSE) for TVs and browsers [S]. TVs have no common vendor push service, which is why it was built.
- Secondary sources give about 150,000 events/s at peak and 5.5 million connected clients at different dates [S]. The guide cites 220 million users, a membership count of around 2022, not concurrent connections.

Zuul Push practice [R]: a registry maps device to server; connections are closed on purpose after a random lifetime so that deploys and rebalancing never cause a reconnect storm; scale on open connections, not CPU.

## LinkedIn: presence

Source: [LinkedIn engineering, January 2018](https://engineering.linkedin.com/blog/2018/01/now-you-see-me--now-you-dont--linkedins-real-time-presence-platf) [V]. Goal: show who is online among about 500 million members.

1. Each client holds a persistent connection. The connection tier emits a heartbeat for that member every `d` seconds.
2. A heartbeat writes a key-value entry that expires after `d + e`, where `e` is a small margin. If no live entry existed, publish "online".
3. Absence needs its own detector. Each online member has a timer, reset by every heartbeat, that fires after `d + 2e`. If the entry has expired by then, publish "offline".
4. Viewers read the current state once and subscribe to that member's topic for changes.

```text
heartbeat(m):  fresh = not store.exists(m)
               store.set(m, now, ttl = d + e)
               if fresh: publish(m, ONLINE)
               timers[m].reset(d + 2e)          # one lightweight actor per member
timer(m):      if not store.exists(m): publish(m, OFFLINE)
```

A drop shorter than `d` changes nothing, so tunnels and lifts do not make the dot flicker or flood subscribers.

- **Choosing `d`**: small means more load, large means slow detection of leaving. The post gives no value. Example with assumed numbers: 10 million online and `d` = 60 s is 167,000 heartbeats/s, or 93 nodes at the 1,800 requests/s per node reported.
- State lives only in the shared store, so any node can process any heartbeat. Members are hashed to nodes only to avoid duplicate timers.
- Timers are in memory, so a node waits `d + 2e` before a deploy restarts it. A crash loses its timers [R]: add a sweep over expired entries, or members stay "online".
- Result: a change reached viewers in under 200 ms at p99.

## Messenger: surviving New Year's Eve

Source: [IEEE Spectrum, December 2018](https://spectrum.ieee.org/how-facebooks-software-engineers-prepare-messenger-for-new-years-eve) [V], an interview. 1.3 billion monthly users; the company gave no message counts.

Midnight arrives as a wall of traffic, one time zone after another. Group chats and receipts multiply each message, media share rises, and people resend when delivery looks slow, so falling behind feeds itself.

Prepared in advance:

- **Load tests** against a forecast from earlier years, to learn what one server can take.
- **Moving traffic** between data centres. One struggled the previous year, and tools for this were built afterwards.
- **Shedding by value**: queued items carry a timeout by type, so read receipts are dropped before messages people wrote.
- **Degrading quietly**: refresh the online dot less often; postpone clean-up jobs by a few hours.
- **Batching by affinity**: merge requests for the same recipient or back end. It costs a few milliseconds and can be raised as load grows.

**Transfer**: write the list of what to give up, in order, with an owner and a switch for each, before the event. The previous year needed none of these degradation steps, so rehearse them or they will not work.

## Riot Games: chat persistence

Source: [Riot, part 3 of a series](https://engineering.riotgames.com/news/chat-service-architecture-persistence) [V]. Undated page; the text places it in late 2015. Protocol and server parts were not read.

**Problem**: League of Legends chat ran on ejabberd (Erlang, XMPP) with one MySQL primary per region for friend lists, blocks and offline messages. The primary needed ever larger hardware, small stalls broke friend lists, and schema changes meant hours of downtime.

**Rejected**: sharded MySQL and MySQL Cluster (slow recovery from replication faults in tests), Cassandra (schema constraints). **Chosen**: Riak, an always-writable key-value store, on the existing chat servers.

**Conflicts are the price.** Two people invite Alice at once through different servers, so two versions exist. Each friend list is stored as its state plus a log of changes, and versions are merged on the next read. No update is lost and no lock is taken. This works because adding and removing friends can be merged. A balance or a stock count cannot be handled this way.

**Learned the hard way**: objects over 1 MB, or many unmerged versions, could cause downtime. Compressing the JSON cut the 95th percentile from about 100 KB to 10 KB.

**Results**: 99.9% of store queries within about 8 ms, since the friend graph nearly fits in memory. Slow queries on one region fell from tens of thousands per server to under 50 a day. Half of players had moved after months of work. A second cluster takes snapshots, which guards against a mistaken mass delete and supplies realistic data for load tests.

**Has it aged?** The merge method has. Riak's commercial backer later closed [R], so check who maintains a store before copying the choice.

## LINE: sticker shop

Source: [slides, about 2018](https://www.slideshare.net/linecorp/architecture-sustaining-line-sticker-services) [V, slides and speaker notes].

In 2015 one Java application handled buying, serving and ranking stickers, and a restart took over three hours. By 2018 it was about 30 services with 1 million stickers and 70,000 requests/s at peak.

- **No proxy between services**: clients pick servers themselves from a list in Central Dogma, a replicated, versioned configuration store. This saves a hop on heavy paths, but every client needs a good library (Armeria here).
- **Circuit breakers**, because one dead dependency could block every application thread and take LINE down with it.
- **Tracing** with Zipkin, since no single service shows where time went.
- **Rollout by configuration**: commit a percentage to a file, servers reload it, and production follows within 10 minutes with history kept.

The slides give no cost or before-and-after latency.

## Mailbox: launching behind a queue

Source: [High Scalability, June 2013](http://highscalability.com/blog/2013/6/18/scaling-mailbox-from-0-to-one-million-users-in-6-weeks-and-1.html) [V], notes on a press interview, with few technical details.

A mail app reached 1 million users in six weeks with about 14 people, and over 100 million messages a day by April 2013. New users joined through a reservation queue, so load rose at a rate the team chose. A video before launch had shown demand, and an IMAP prototype under production-like load found faults that would have been hard to fix live. Problems still appeared after launch.

**Transfer**: admission control works for sign-ups as well as requests. It fits when each user brings heavy background work. It does not fit a product that is useless until friends have joined.

## Others

| System | Link | Note |
|---|---|---|
| Facebook real-time infrastructure | [SREcon talk](https://www.usenix.org/conference/srecon17americas/program/presentation/erlich) | Title only |
| Swiggy Kabootar | [post](https://bytes.swiggy.com/kabootar-swiggys-communication-platform-e5a43cc25629) | Company-wide communication platform; title only |

## Comparison

| Decision | Discord | Slack | WhatsApp |
|---|---|---|---|
| Record of truth | Server, forever | Server, by retention policy | The device; server only until delivery [V] |
| Ordering owner | Channel partition | Channel server | Per chat [R] |
| Hard part | Hot public channels | Large tenants, presence | Connections per host |
| Storage key | Channel + time bucket | Workspace first, then channel and others via Vitess | Recipient queue [R] |
| Rule to take | Merge identical reads | Split connection tier from ordering tier | Profile before redesign |
