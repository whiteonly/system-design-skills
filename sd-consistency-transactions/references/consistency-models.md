# Consistency models

Contents: The ladder · Weak, eventual and strong in plain terms · Linearizable vs serializable · Session guarantees · Implementing read-your-writes · Strong reads through a cache · Patterns for eventual consistency · Bounding and measuring staleness · Testing

## The ladder

Strongest first. Each row allows everything the row above does, plus more surprises (session guarantees are partial and combine).

| Model | Guarantee | Can stay available in a partition? |
|---|---|---|
| Strict serializable (external consistency) | Transactions in one order that matches real time | No |
| Linearizable | The same for single-object operations | No |
| Sequential | One total order respecting each client's order; may lag real time | No |
| Causal | Causes seen before effects; concurrent writes in any order | Yes, if clients stay with their replica |
| Session guarantees | One client's own view is sensible | Yes with sticky clients (read-your-writes needs it) |
| Bounded staleness | At most t seconds or k versions behind | No, once the bound is reached |
| Eventual | Copies converge if writes stop | Yes |

Causal+ (causal with convergent conflict handling) is close to the strongest model that remains available.

## Weak, eventual and strong in plain terms

- **Weak**: no promise that a later read sees the write. Fits live voice, video and game state, where old data has no value; also a best-effort cache.
- **Eventual**: converges, with no deadline. DNS is the classic case, where the TTL bounds typical staleness. Usually milliseconds behind, but minutes during an incident; design for the incident.
- **Strong**: normally means linearizable. Vendors use the word loosely, so ask: strong within which scope (key, partition, region, global) and for which operation?

**The inconsistency window** is the time from an update until every observer is sure to see it. The term is from [Vogels, 2008](https://www.allthingsdistributed.com/2008/12/eventually_consistent.html), who treats its length as something the designer sets. Without failures it depends on network delay, load and the number of replicas; with failures it has no bound. His practical target is *user-perceived* consistency: keep the window shorter than the time until that user's next page load. That covers people who click, not code that reads straight after writing, and not redirects after a form post.

You probably run an eventually consistent system already: any relational primary with asynchronous read replicas is one, and after a failover before the log was shipped, the promoted copy serves old values.

> **Source corrections**, to a [2023 overview of consistency patterns](https://systemdesign.one/consistency-patterns/) whose weak, eventual and strong split is otherwise the one above:
> - It lists S3 as eventually consistent. That ended in December 2020.
> - It gives Cassandra's lightweight transactions as an example of causal consistency. They run Paxos on one partition and are linearizable there; ordinary Cassandra operations are not even causal.
> - It draws strong consistency as "wait for the replicas to acknowledge". That protects durability. A replica may have received a write without applying it, and reads during a failover can still go back in time. Strong reads also need a rule for *who may answer*.
> - It places two-phase commit among consensus protocols. 2PC blocks when its coordinator is lost; consensus continues with a majority.
>
> Its best advice: whether stale data is acceptable is a question for the business owner of that data, and one system can use several models at once.

> **Source corrections**, to a June 2025 [comparison of strong and eventual consistency](https://blog.algomaster.io/p/strong-vs-eventual-consistency):
> - It lists unique ID generation as needing strong consistency. IDs made from a node number plus a counter, or random UUIDs, need no coordination per ID. What needs it is claiming a *chosen* value, such as a username.
> - It offers last-write-wins as one way to settle carts edited on two devices. That throws away one device's items; merge instead.
> - Its example for monotonic writes promises that *other* users always see "Hello" before "World". The guarantee orders the writer's updates at each replica. A reader who moves between replicas also needs monotonic reads.

Further reading: [Transactions across data centers](http://snarfed.org/transactions_across_datacenters_io.html).

## Linearizable vs serializable

- **Linearizable**: single object, real-time order. Says nothing about grouping operations.
- **Serializable**: multi-object transactions, *some* serial order. It may legally run your read "before" a write that finished a minute ago.
- **Strict serializable** = both. Spanner provides it; PostgreSQL serializable on one primary does in practice for the primary's clients, not for reads on replicas. CockroachDB is serializable with single-key linearizability, and transactions on unrelated keys may be ordered against real time ("causal reverse").

Where it bites: Alice deposits, phones Bob, Bob checks a serializable replica and sees nothing. No serializability rule was broken; real time was. The channel outside the database (the phone, a queue message, a webhook) is what makes linearizability matter. **If a message can outrun replication, carry a version in the message.**

## Session guarantees

| Guarantee | Bug without it |
|---|---|
| Read your writes | "I saved my profile and it reverted" |
| Monotonic reads | Refreshing makes a comment vanish and return |
| Monotonic writes | An edit is applied before the create it depends on |
| Writes follow reads | A reply appears without the message it answers |

If you can afford only two, take read-your-writes and monotonic reads; Vogels (2008) singles these out as the most useful in practice. Both come easily when a client stays on one server, at the price of harder balancing and failover. A guarantee tied to a **session** ends with the session: after a reconnect to another server, nothing carries over unless the client brings a version. The client can also enforce both by itself, by remembering the highest version it has seen and discarding anything older.

These four cover most user complaints about staleness and cost far less than global strong consistency. Users notice their own writes, not someone else's 200 ms delay.

## Implementing read-your-writes

| Technique | How | Weak point |
|---|---|---|
| Read from the primary after a write | Pin the user for N seconds | Lag can exceed N; loads the primary |
| Version token | Return the log position; replica waits until it has caught up | Must carry the token across devices and services |
| Sticky replica | Hash the session to one replica | Replica failure breaks the guarantee |
| Return the new state | Response of the write updates the client cache | Covers only that screen |
| Synchronous apply | Replica applies before the commit is acknowledged | Slowest replica sets write latency |

PostgreSQL 19 has the token method built in:

```sql
-- primary, after commit
SELECT pg_current_wal_insert_lsn();               -- e.g. 0/0306EE20; send to the client
-- standby, first statement, outside a transaction
WAIT FOR LSN '0/0306EE20' WITH (TIMEOUT '200ms', NO_THROW);
-- 'success' -> read here;  'timeout' or 'not in recovery' -> read from the primary
```

Before 19, poll `pg_last_wal_replay_lsn() >= :lsn`. MySQL: `WAIT_FOR_EXECUTED_GTID_SET(gtid, timeout)`. MongoDB: causally consistent sessions with majority read and write concern. DynamoDB: `ConsistentRead=true`. After a failover, compare timelines as well as positions.

A cache in front undoes all of this unless it checks the version too: a slow reader can put an old value back after an invalidation. sd-caching covers that race.

## Strong reads through a cache: the S3 witness

Usually a cache makes reads weaker than the store behind it. [Amazon S3, as described in 2025](https://newsletter.systemdesign.one/p/s3-strong-consistency) (public part), shows how to keep both. S3 holds object metadata apart from the bytes, with a cache in front. The cache is partitioned, so a write could land in one part while a read asked another and got old metadata.

- **Write**: the coordinator updates cache and metadata store synchronously, and tells a small in-memory service, the *witness*, that this object has a newer version. The store keeps a log that orders the changes.
- **Read**: take the cached entry, ask the witness whether it is current, and go to the store only if it is not.

Why it pays: the check is far smaller than the data. The witness keeps one version per object and never the metadata itself, so it can stay in memory and answer quickly, and most reads still end at the cache.

To reuse the idea, settle these (my reasoning, not the article's):
- The witness may be wrong in **one direction only**. "Stale" about a fresh entry costs one extra read. "Fresh" about a stale entry breaks the guarantee. After a restart it must answer "unknown", and unknown means go to the store.
- It must learn of the new version before the write is acknowledged. Told afterwards, there is a window in which a reader gets old data marked fresh.
- It sits on every read, so its availability multiplies into yours. Falling back to the store keeps answers correct, and the store must survive that load.

It suits large values with cheap version checks. If the value is about as small as its version, read the store. S3 has been strongly consistent since December 2020, so application code that waits or retries for a new object to appear can go.

## Patterns for eventual consistency

| Pattern | Mechanism | Typical delay | Watch for |
|---|---|---|---|
| Event-based | Service commits, publishes; others update their copy | ms to s | Dual writes (use an outbox), duplicates, reordering |
| Background sync | Scheduled job compares and repairs | minutes to hours | Deletes missed by "changed since" queries |
| Saga | Chain of local commits with compensation | s to days | Visible intermediate states |
| CQRS | Writes to one model, projections for reads | ms to s | Read-your-writes in the UI; rebuild time |

Use the first *and* the second together: events for speed, reconciliation for truth. Every event pipeline eventually drops or misapplies something.

Consumer rules: carry `(entity_id, version)`; apply only if the version is newer; make effects idempotent (sd-reliability); keep delete markers. For projections, rebuild from the log into a new table and swap.

```sql
INSERT INTO product_view(id, version, data) VALUES (:id, :v, :data)
ON CONFLICT (id) DO UPDATE SET version = EXCLUDED.version, data = EXCLUDED.data
WHERE product_view.version < EXCLUDED.version;
```

UI rules: show pending state honestly, update optimistically and reconcile, and never let a stale read drive an irreversible action. Recheck at the point of commitment: search may show stale stock, checkout may not.

## Bounding and measuring staleness

- Turn "eventual" into an objective: "99.9% of profile changes visible in all regions within 2 s".
- Measure end to end with a canary: write a timestamped record each second in every region, read it everywhere, export the delay histogram.
- Byte lag misleads when writes are idle or bursty; time lag misleads when nothing is written (it appears to grow). Heartbeat rows fix both.
- Alert on the oldest unreplicated change, not the average. Remove a replica from the read pool past its bound, and keep a floor so all replicas do not leave at once.

## Testing

- **Jepsen** drives real clusters through partitions, pauses and clock jumps. **Elle** infers transaction anomalies from recorded histories; **Knossos** and **Porcupine** check linearizability. Read the published analysis for your database *and version* before trusting its claims.
- In your own tests: record (invoke, ok/fail/unknown) for each operation on one key, inject faults, feed the history to Porcupine.
- **TLA+** or P for protocols you invent. Deterministic simulation (the FoundationDB approach) for systems you build.

Deeper: Herlihy & Wing 1990 (linearizability); Terry et al. 1994 (session guarantees); Viotti & Vukolić 2016 (survey of models); the consistency map at jepsen.io.
