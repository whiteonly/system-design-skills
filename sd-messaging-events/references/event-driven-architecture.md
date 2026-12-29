# Event-driven architecture

## What event-driven means

An event states that something happened: past tense, immutable, no expected reaction. A command asks for something: imperative, one handler, may be refused. `OrderPlaced` is an event. `ReserveStock` is a command. An "event" named `SendWelcomeEmailRequested` is a command in disguise, and couples the producer to one consumer's job.

Parts: producers, a router or broker, consumers. The dependency is reversed: the producer does not know its consumers, and each consumer knows the event's contract. Coupling moves from calls to schema and meaning, but does not vanish.

**What should not be an event.** A step whose answer the caller needs before going on is a call. Checking a password is the clear case: the user waits, and "no" must stop the login. Publish `UserLoggedIn` *afterwards*, for audit, risk scoring and welcome messages.

> Source corrections, to Confluent's [introduction to event-driven architecture](https://www.confluent.io/learn/event-driven-architecture/) (undated, from a vendor): it lists credential checks at login as an event use. It says more than 72% of organisations use the style, without naming a survey, and that scaling is nearly impossible without it; plenty of large systems are mostly synchronous. It also treats event sourcing and CQRS as parts of the style. They are separate choices, as the next section shows.

## Four patterns that share the name

Martin Fowler's [article](https://martinfowler.com/articles/201701-event-driven.html) separates these. Ask which one people mean.

| Pattern | The event carries | Gain | Price |
|---|---|---|---|
| Notification | An ID; consumers call back for details | Small, private | Load on the producer; the callback may show a newer state |
| Event-carried state transfer | The data consumers need | Consumers work when the producer is down | Copied data, stale data, wider privacy scope |
| Event sourcing | The state change itself, as the record of truth | Full history | See `event-sourcing-cqrs.md` |
| CQRS | Often used to feed read models | Reads and writes optimised apart | Eventual consistency |

Fowler's reason for separating them (2017): teams blame the wrong one. A project manager told him event sourcing had doubled the cost of every change, but the work described, updating a read and a write model, is a cost of CQRS, and the tech lead blamed asynchronous messaging, which neither pattern requires. When a team says "events hurt us", ask which of the four caused it.

He names the main trap of notification too: each link is simple, yet no code shows the whole flow, so people learn it by watching production. A related smell is the event sent as a hidden command, where the sender does depend on somebody acting. Send a command then.

Default to event-carried state with a version number: include what most consumers need, leave out secrets and personal data, and link to an API for the rest.

**Thin or fat?** Notification suits sensitive or very large data. If more than a couple of consumers call back for every event, the event is too thin, and each release produces a burst of identical reads on the producer.

## Choreography or orchestration

- **Choreography**: services react to each other's events. Good for independent reactions (email, analytics, search).
- **Orchestration**: one component tells the others what to do and tracks progress. Good for a process with steps, deadlines and compensation.

Signals that choreography has gone too far: nobody can draw the flow, a new step means editing three services, or "why is this order stuck?" needs a search through logs. Then introduce an orchestrator for that process and keep events for side reactions. Sagas are covered in `sd-consistency-transactions`.

## Designing events

1. Run event storming with domain experts: list facts in the past tense, then the commands and owners.
2. Name by business meaning (`InvoiceSettled`), not by database action (`InvoiceUpdated`). A generic "updated" event makes every consumer compute the difference.
3. One owning service per event type. Shared ownership ends in inconsistent meaning.
4. Granularity: one event per business decision. Emit one `OrderPlaced` with its lines, not one event per line, since consumers cannot tell when a set is complete.
5. Distinguish **domain events** (internal, free to change) from **integration events** (public, versioned). Translate at the boundary.
6. **Topic layout**: one topic per entity type, keyed by entity ID, holding all event types whose relative order matters. `OrderPlaced` and `OrderCancelled` in different topics have no order between them.

Bounded contexts give the natural boundaries. Cases in the sources: domain-driven design at [Alibaba](https://medium.com/swlh/creating-coding-excellence-with-domain-driven-design-88f73d2232c3), [Weebly](https://medium.com/weebly-engineering/how-to-organize-your-monolith-before-breaking-it-into-services-69cbdb9248b0) and [Moonpig](https://engineering.moonpig.com/development/modelling-for-domain-driven-design). Service boundaries themselves belong to `sd-architecture-microservices`.

## Publishing reliably: outbox and CDC

Commit the business change and an outbox row in one transaction. A relay publishes the rows.

```sql
CREATE TABLE outbox (
  id           uuid PRIMARY KEY,
  aggregate_id text NOT NULL,        -- becomes the message key
  type         text NOT NULL,
  payload      jsonb NOT NULL,
  created_at   timestamptz NOT NULL DEFAULT now()
);
```

| Relay | Latency | Load | Watch out for |
|---|---|---|---|
| Polling with `SKIP LOCKED` | Poll interval | Constant queries | Parallel pollers break per-key order |
| Log-based CDC (Debezium outbox router) | Usually under a second | Low | Replication slot retains WAL if the connector stops, and can fill the database disk |

With log-based CDC you can insert and delete the row in the same transaction: the log still contains the insert, and the table stays empty. Set `max_slot_wal_keep_size` in PostgreSQL to protect the primary, knowing that exceeding it forces a new snapshot. Both relays publish at least once, so consumers deduplicate.

**CDC on business tables** suits replication to search, cache and warehouse. It exposes the table schema, and loses intent: a row change does not say why. Snapshot plus stream also needs care: apply snapshot rows only if no newer change was already seen.

**Why a shared stream pays off.** [Yelp](https://engineeringblog.yelp.com/2016/07/billions-of-messages-a-day-yelps-real-time-data-pipeline.html) (2016) did the arithmetic for 150 services: linking every pair takes 150 x 149 = 22,350 one-way connections, a shared bus takes 150. Pulling does not scale either: refreshing 86 million objects once a day is about 1,000 requests a second, forever. They publish database changes to keyed, compacted topics, so a new consumer reads the current table from the topic and needs no bulk export. The bus moves the coupling into the schemas, which then need owners.

**Three ways large companies wired it**

- *Message inside the database log.* [Wormhole at Facebook](https://code.facebook.com/posts/188966771280871/wormhole-pub-sub-system-moving-data-through-space-and-time/) (2013): producers embed the message in the database's binary log together with the write, so it exists exactly when the write committed. A publisher tails the log, one ordered stream per shard, with at-least-once delivery and rewind. Over 1 trillion messages a day on the user databases alone, or about 11.6 million a second on average. Against the previous system, database CPU fell 40%, I/O 60%, and latency went from a day to seconds. Subscribers are grouped so that dozens of consumers do not each read the log. After an outage, a consumer may take live data first and the backlog in parallel, if it compares versions.
- *One managed CDC and mirroring service.* [Brooklin at LinkedIn](https://engineering.linkedin.com/blog/2019/brooklin-open-source) (2019): thousands of streams and over 2 trillion messages a day, with pipelines created by a REST call. Consumers scale without querying the source database, and connectors can supply a snapshot first and keep transaction boundaries. Its mirroring role is in `kafka-operations.md`.
- *Best-effort ping plus a scan.* [Cape at Dropbox](https://dropbox.tech/infrastructure/introducing-cape) (2017): source services send an asynchronous ping outside the critical path, so Cape being down cannot hurt file saves. Pings can therefore be lost. Refresh workers keep scanning the source databases for recent events that were missed and ping again, which restores at-least-once. It works because each event has a subject ID and an increasing sequence ID. Choose this when you cannot add an outbox or read the log, and when the source can be scanned cheaply by recent change.

## Living with eventual consistency

- **Read your own writes**: return the new state from the command, update the UI optimistically, or pass the written version so the reader waits for it or falls back to the source.
- **Missing parent**: a consumer receives `OrderPaid` before `OrderPlaced`. Store a partial record and fill it in, or retry shortly.
- **State the lag target** ("search reflects changes in 5 s at p99") and measure it, by publishing time in and applied time out.
- **Reconcile**: a periodic job compares source and copy, and repairs. Every long-lived copy drifts eventually. Let the job raise an alert with a snapshot of both sides, and log every write to the copy with entity ID, version, content and stack trace. That pair is how [Zillow](https://www.zillow.com/engineering/debugging-production-event-logging/) (2018) found why its search index disagreed with SQL: the causes are in `task-queues-and-db-queues.md` under "Designing tasks". Gaps in the index version numbers exposed a retry job that wrote past the common code path.
- **Bootstrap**: a new consumer needs history. Provide a compacted topic, long retention, or a snapshot export with an offset.

## When it goes wrong

| Problem | Symptom | Remedy |
|---|---|---|
| Hidden workflow | No one knows the end-to-end path | Orchestrate it; keep an event catalogue (AsyncAPI) with owners and consumers |
| Event loop | A updates B, B's event updates A; traffic grows without users | Carry the causation ID; ignore events you caused; do not emit when nothing changed |
| Replay side effects | Rebuilding a view re-sends emails | Separate projections from reactions; gate side effects by event age or a replay flag |
| Broken traces | Spans end at the producer | Propagate `traceparent` in headers; use span links for batches |
| Event as RPC | Producer waits for a response event | Use a synchronous call |
| Distributed monolith | Services must be released together | Fix the contracts: `schema-evolution.md` |
| Personal data spread | Deletion request cannot be fulfilled | Keep personal data out of events, or encrypt per person and destroy the key |

**Use it for** fan-out of business facts, integrating systems with different owners, audit and activity streams, and absorbing bursts. **Avoid it for** simple request and answer, strong consistency between two writes (keep those in one database), and small systems with one team.

## Real-time messaging to people and devices

Broker messaging ends at your servers. Reaching clients needs a connection layer: WebSocket gateways that register `user -> gateway` in a fast store, consumers that look up the gateway and push, and an offline path to mobile push. Use a log or queue behind it, never one Kafka consumer group per user. Persist each message with a per-conversation sequence so that a reconnecting client asks for "everything after N".

**Two shapes for the routing tier**

| | Central session table | Channel servers |
|---|---|---|
| Example | [Riot Messaging Service](https://engineering.riotgames.com/news/riot-messaging-service) (about 2016; the page has no date) | [Slack](https://slack.engineering/real-time-messaging/) (2023) |
| Routing key | Recipient: a clustered tier maps player ID to the edge nodes holding a session | Channel: consistent hashing maps a channel ID to one stateful server |
| Edge tier | Independent nodes that do not know each other, so one failure stays local | Gateways in several regions; each subscribes to the channel servers of its users |
| Send path | A service posts a message with a recipient list; the router splits it by edge node | Web app, then the channel's server, then every subscribed gateway, then sockets |
| Fits | State-change signals to known users | Rooms with many readers |

Numbers: Slack reported up to about 16 million channels per host at peak, a replacement channel server in service in under 20 seconds, and worldwide delivery in 500 ms. Riot measured at least 10 million connections on one r3.8xlarge and about 15 ms from publish to receive at over 20,000 messages a second.

**What to copy from them**
- *Send a signal, not the state.* Riot's message names the service, resource and version, and the client re-fetches from the owner. A missed or repeated signal is harmless. For big audiences spread the re-fetches out, or they hit the owner together.
- *Do not run at the tested maximum.* Riot deliberately used much smaller edge nodes. In their load test clients logged in at almost 2,000 a second. At that rate 10 million lost sessions would need 10,000,000 / 2,000 = 5,000 s, about 83 minutes, to return. Size nodes by reconnect time, and add jitter to client reconnects.
- *Make restarts invisible.* On an unexpected disconnect Riot holds the session and its messages in memory for a few minutes, so edge nodes can be replaced without draining. A client that returns later re-syncs from every service. The buffer is dropped first when memory runs low.
- *Separate transient events.* Slack sends typing indicators over the socket and never stores them; messages go through the web app.
- *Limit presence.* Slack clients get presence only for users visible on screen.
- *Expect the top of the hour.* Reminders and scheduled messages gave Slack regular spikes.
- *Test the network, not just the load.* Riot used Jepsen to partition its routing tier and found serious bugs. A load generator holds only about 60,000 connections per client IP because of TCP ports, so 10 million took 170 machines.

More cases: [Netflix Zuul Push](https://www.infoq.com/presentations/neflix-push-messaging-scale) (a 2018 talk on millions of persistent connections; only its abstract was read), [Netflix in-app messaging](https://medium.com/netflix-techblog/building-a-cross-platform-in-app-messaging-orchestration-service-86ba614f92d8). Protocol detail is in `sd-networking`; whole designs are in `sd-case-studies`.

## Pub/sub across an organisation

Large companies converge on similar lessons: a paved-road client library with safe defaults, topic creation by reviewed configuration, a schema registry, an owner per topic, quotas, and cost shown to each team. For large *datasets* rather than events, publish a version pointer and let subscribers fetch the data, as in [Netflix's dataset pub/sub](https://medium.com/netflix-techblog/how-netflix-microservices-tackle-dataset-pub-sub-4a068adcc9a).

Event tracking (analytics clicks and views) is a separate stream with other priorities: high volume, tolerant of small loss, strict on schema. See [Udemy](https://medium.com/udemy-engineering/designing-the-new-event-tracking-system-at-udemy-a45e502216fd). Keep it on separate topics or clusters, so a tracking burst cannot delay orders.
