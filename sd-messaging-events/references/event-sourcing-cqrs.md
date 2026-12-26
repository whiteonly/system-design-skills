# Event sourcing and CQRS

Two independent patterns. CQRS without event sourcing is common and often enough. Event sourcing almost always needs some CQRS, because an event log is awkward to query.

## Event sourcing: the mechanism

Store each state change as an immutable event. Current state is a fold: `state = events.reduce(apply, initial)`.

Handling a command:
1. Load the entity's stream and fold it into state.
2. Check the business rules against that state. Refuse, or produce new events.
3. Append them, on condition that the stream version is still the one you read.
4. Projections update read models from the appended events.

`decide(state, command) -> events` and `apply(state, event) -> state` must be pure. `apply` never validates or fails: the event already happened. It must not call the clock, random numbers or other services, or replay gives different results. Put such values into the event.

| | CRUD | Event sourced |
|---|---|---|
| Stored | Latest row | Every change |
| Update | Overwrites | Appends |
| "Why is it so?" | Needs a separate audit log | In the data |
| Bug in logic | Data is damaged | Fix the projection and replay; wrong *events* need a compensating event |
| Query | Direct SQL | Needs a read model |
| Schema change | Migrate once | Support old event versions for good |

Example: an order holds `OrderPlaced`, `PaymentAuthorised`, `ItemRemoved`, `OrderShipped`. A payment that arrives twice is refused by folding the stream, and support can see the exact sequence.

## Event sourcing, event-driven and CDC are different

- *Event-driven*: events as **communication** between services.
- *Event sourcing*: events as **storage** inside one service.
- *CDC*: rows are the truth, and changes are extracted from them.

You can have any one without the others. Do not publish the internal events of an event-sourced service directly, or its storage format becomes a public contract.

Two misconceptions from [Fowler's article](https://martinfowler.com/articles/201701-event-driven.html) (2017), with version control as his example. Event sourcing need not be asynchronous: a commit is a synchronous append. And most code need not know the log exists: an editor works on files, not commits. Keep the code that derives current state apart from the domain logic that uses it; he suspects that mixing them causes much of the reported complexity.

Source corrections: the sources list CDC and shared Kafka topics as ways to do event sourcing. CDC records what changed in rows, not the business reason, and the table remains the source of truth. One also says event sourcing needs very efficient networks; its real costs are event versioning, projections and operational skill.

## Building an event store

On PostgreSQL:

```sql
CREATE TABLE events (
  position    bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  stream_id   text   NOT NULL,
  version     int    NOT NULL,
  type        text   NOT NULL,
  data        jsonb  NOT NULL,
  metadata    jsonb  NOT NULL,          -- correlation, causation, actor
  tx          xid8   NOT NULL DEFAULT pg_current_xact_id(),
  recorded_at timestamptz NOT NULL DEFAULT now(),
  UNIQUE (stream_id, version)
);
```

The unique constraint is the concurrency control. Two writers that both read version 7 try to insert version 8, and one fails. It then reloads, re-runs `decide`, and retries.

**The position gap trap.** Identity values are taken at insert but become visible at commit. Transaction A takes 100, B takes 101 and commits first. A projector reads 101, stores it as its checkpoint, and never sees 100. Fix: read only rows whose transaction is older than every running one, and order the checkpoint accordingly:

```sql
SELECT * FROM events
WHERE (tx, position) > ($last_tx, $last_position)
  AND tx < pg_snapshot_xmin(pg_current_snapshot())
ORDER BY tx, position LIMIT 500;
```
Add an index on `(tx, position)`. Alternatives are serialising appends with an advisory lock, or reading through logical decoding. A long-running transaction stalls the query above, so alert on it.

**Kafka as an event store?** It lacks two requirements: conditional append at an expected version, and efficient loading of a single entity's events from a shared partition. Use a database or a purpose-built store (KurrentDB, formerly EventStoreDB; Axon Server; DynamoDB with a conditional put) as the write side, and Kafka to distribute. It can work when a single stream processor owns each partition and keeps state locally. Scaling write-ups: [Jet.com](https://medium.com/@eulerfx/scaling-event-sourcing-at-jet-9c873cac33b8), [Netflix Downloads](https://www.infoq.com/presentations/netflix-scale-event-sourcing) (a 2017 talk on a Cassandra-backed store; only its abstract was read).

## Stream design, snapshots and size

- **A stream is a consistency boundary.** Rules that must hold at once must be in one stream. Rules across streams ("email is unique") need a reservation stream, a unique constraint in a side table, or detection afterwards.
- **Keep streams short.** End them at a business boundary: one stream per account per month, opened with a balance carried forward. This beats snapshots.
- **Snapshots** store folded state at version N; loading reads the snapshot and later events. They are a cache: disposable, tagged with a schema version, never the truth. Add them only when measured load time requires it. Reading 1,000 events of 300 bytes is 300 KB, typically milliseconds from one index range.
- **Storage**: 10 million orders a year with 12 events of 500 bytes is 60 GB a year before indexes and replicas. Volume is rarely the obstacle.

## Projections

A projection folds events into a read model and saves its checkpoint. Save **both in one transaction** to get an exactly-once effect.

- *Rebuild without downtime*: build version 2 beside version 1 from position 0, wait until it catches up, switch reads, drop version 1.
- *Rebuild time*: 500 million events at 20,000/s is 25,000 s, almost 7 hours. Measure this before you need it. Parallelise by stream hash and batch the writes.
- *Synchronous projections* in the append transaction give immediate consistency, at the price of write latency. Use them for the few views that need it.
- *Failure*: a projection that skips an event is silently wrong. Stop and alert instead.
- *Reactions* (emails, payments) are not projections. They must not run during replay and need their own deduplication.

## Deleting personal data

Append-only storage conflicts with erasure rights. Options, best first: keep personal data in a separate mutable store and refer to it by ID; encrypt personal fields with a key per person and destroy the key (crypto-shredding), remembering that projections, snapshots, logs and backups also hold copies; or rewrite the stream. Ask legal counsel whether destroyed keys satisfy your regulator.

## CQRS

Separate the model that changes data from the models that answer questions. There is a scale, and you should stop at the first level that solves the problem:

1. Separate code paths for commands and queries, same tables.
2. Same database, with views or denormalised tables for reads.
3. Separate read store (search index, cache, document store) fed by events or CDC.
4. Level 3, with an event-sourced write side.

Levels 3 and 4 bring lag, duplicate handling, rebuilds and reconciliation.

**Use it when** reads and writes differ strongly in shape or rate, several very different views exist of one data set, or a complex domain is being bent to fit its screens. **Avoid it for** plain CRUD, or where users expect every list to show a change instantly and nobody has agreed a lag target.

Commands return acceptance plus the new version or ID, or a validation error. The strict rule that commands return nothing is usually more trouble than it is worth.

**Handling lag in the UI:**

| Technique | How |
|---|---|
| Optimistic update | Show the expected result, correct it if refused |
| Version wait | Command returns version 8; the query says "at least 8", waits up to a limit, then falls back |
| Read from the write side | For the page right after the edit |
| Push | Notify the client when the projection has applied the change |

Example: a social feed. Posts are written once, and a projection fans them out into per-user lists for reading. [Brainly](https://medium.com/engineering-brainly/scalable-content-feed-using-event-sourcing-and-cqrs-patterns-e09df98bf977) describes a content feed with both patterns.

## Introducing event sourcing into an existing system

1. Choose **one** domain where history is the business: ledger, claims, bookings, inventory. Do not convert everything.
2. Import current state as an opening event (`AccountImported`), not as invented history.
3. Put the event-sourced module behind the existing interface, and project into the old tables so existing readers keep working.
4. Run in parallel and compare projected and old state until they match, then move the writes.
5. Publish integration events for others through a translation layer.

Known shapes in practice: The New York Times keeps its published content in a log and derives search and other views from it ([article](https://open.nytimes.com/publishing-with-apache-kafka-at-the-new-york-times-7f0e3b7d2077)); a shopping cart emits add and remove events that fraud, billing and email consume independently. More cases: [FREE NOW](https://medium.com/inside-freenow/event-sourcing-an-evolutionary-perspective-31e7387aa6f1), [Nike](https://medium.com/nikeengineering/moving-faster-with-aws-by-creating-an-event-stream-database-dedec8ca3eeb).

**Case: eBay's delivery pipeline** ([2018](https://www.ebayinc.com/stories/blogs/tech/event-sourcing-in-action-with-ebays-continuous-delivery-team/)): an orchestrator for software releases on MongoDB, with over 2.2 million events for almost 200,000 runs, so about 11 events per stream. History per run was the point, and short streams needed no snapshots.
- *Worth copying*: separate code for interpreting input, folding, and reacting. A view is saved only if its event number is at least the stored one, so out-of-order projection is harmless. Views lag by under a second.
- *Avoid*: on a duplicate `(runId, eventId)` they add one to the number and insert again. That keeps the event but skips the business check against the event that won. Reload and decide again.
- *Avoid*: workers mark an event as processed before reacting to it. A crash in between loses the reaction, so this is at most once, although the article calls it exactly once. Use a lease, and mark after the work.

## Failure modes and monitoring

| Symptom | Cause | Remedy |
|---|---|---|
| Many version conflicts | Stream too coarse, or a hot entity | Split the stream; retry; serialise per entity |
| View misses rare events | Position gaps | Query shown above |
| Command latency grows with age | Long streams | Close periods, then snapshots |
| View differs from the events | Projection bug or a non-deterministic `apply` | Rebuild and compare |
| Old events fail to load | Missing upcaster | Fixture test for each version: `schema-evolution.md` |

Monitor: projection lag in seconds and positions, append conflict rate, p99 stream length, rebuild duration, and differences found by reconciliation.
