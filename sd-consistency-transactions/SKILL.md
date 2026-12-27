---
name: sd-consistency-transactions
description: "Choose and debug correctness guarantees for data under concurrency, replication and failure: CAP/PACELC, consistency models, quorums, CRDTs, isolation levels, MVCC, locks, deadlocks, 2PC, sagas, outbox, Raft/Paxos, leader election, fencing, clocks. Use for symptoms too: double booking, overselling, stale reads after saving, lost updates, a job that ran twice, two leaders, updating a database and a queue together, or keeping services in sync. For replication layout use sd-data-scaling; for retries and idempotency keys sd-reliability; for broker delivery sd-messaging-events."
---

# Consistency and transactions

Most tasks here come down to one question: **what must never be observed, and what is the cheapest mechanism that prevents it?** Start from the invariant, not from a product or a theorem.

## How to work a problem here

1. **Write the invariants as sentences.** "A seat has at most one confirmed booking." "Ledger entries sum to zero." Without one, there is nothing to protect, and eventual consistency is probably fine.
2. **Find the scope of each.** One row, several rows in one database, several shards, several services, several regions. Cost rises steeply along that list, so try to shrink the scope first by moving data together.
3. **List what runs concurrently** and draw the bad interleaving with real steps. If you cannot draw one, you may not need the mechanism. If you can, it becomes the test.
4. **Ask what a violation costs** and whether it can be repaired. An oversold T-shirt gets an apology; a double-spent balance does not. This decides between preventing and compensating.
5. **Decide per operation** what happens when nodes cannot reach each other: refuse, serve stale, or accept and merge. Then ask what latency each choice adds on a normal day, because that bill comes on every request.
6. **Pick the lowest rung that holds** from the ladder below.
7. **Walk the failures**: crash between any two steps, timeout with unknown outcome, duplicate, reordering, a paused process that wakes late, a wrong clock.
8. **Add detection.** A scheduled query that checks the invariant finds the bugs the design missed.

Ask the user only what changes the answer: the invariant, the engine and version, isolation level in use, write rate on the hottest key, number of regions, and what the business does when it goes wrong. If they cannot say, state an assumption and go on.

## Decision guide

### Ladder of mechanisms

Stop at the first that works.

| Rung | Mechanism | Holds when | Move on when |
|---|---|---|---|
| 1 | Constraint: unique, check, exclusion, foreign key | The database can express the invariant | It spans rows it cannot express |
| 2 | One atomic statement: `UPDATE … WHERE qty >= 1` | Check and write touch the same row | Decision needs application logic |
| 3 | Version check (optimistic) | Conflicts are rare, or a human is editing | Conflict chance above roughly 20% |
| 4 | Row lock (pessimistic) | Short work, known rows | Rows do not exist yet, or remote calls inside |
| 5 | Serializable isolation with retries | Multi-row invariant in one database | Hot spots make aborts frequent |
| 6 | Native transactions of a distributed database | Data is sharded in one product | Several products or teams |
| 7 | Outbox plus idempotent consumers | One write is the truth, the rest follow | Later steps can be refused |
| 8 | Saga or TCC | Several services, compensation exists | Intermediate states are unacceptable |
| 9 | 2PC/XA | Strict atomicity, few stores, you run them all | Any participant lacks XA |

### Which consistency for which read

| Need | Choose | Flip it when |
|---|---|---|
| Users see their own changes | Read-your-writes by version token or primary read | Other people must see it at once: linearizable |
| Feeds, counts, search | Eventual, with a stated staleness objective | An irreversible action depends on the value: recheck at commit |
| Locks, uniqueness, configuration, money limits | Linearizable, from consensus or a single primary | Region outage must not stop it: escrow shares per region |
| Reports with totals | One snapshot for all reads | Must also exclude serialization anomalies: serializable read-only |
| Offline or multi-writer editing | CRDT or field merge | There is a bound such as `>= 0` |

### Quick rules

- Same row read then written by several clients: look for a **lost update**. Different rows written after reading a shared condition: **write skew**; snapshot isolation will not stop it.
- "Repeatable read" and "serializable" mean different things per engine. Check the table in `isolation-and-anomalies.md` before advising.
- R + W > N shows a completed write to later readers. It does not give linearizability or compare-and-set.
- A lock that protects correctness needs a **fencing token** checked by the resource. If the resource cannot check, make the work idempotent and say that overlap remains possible.
- A timeout means *unknown*. Never treat it as a failure.
- Two sites cannot fail over safely by themselves; three can.
- Wall-clock timestamps do not order events between machines.
- Multi-region strong writes cost a cross-region round trip, held as lock time on hot rows. Calculate 1 / commit latency for the hottest key.

## Reference map

Load only what the question needs.

| File | Read it for |
|---|---|
| `references/cap-pacelc.md` | Theorem claims, "is X CP or AP?", partition behaviour, multi-region latency cost |
| `references/consistency-models.md` | Stale reads, read-your-writes code, linearizable vs serializable, strong reads through a cache (S3 witness), patterns for eventual consistency, Jepsen-style testing |
| `references/quorums.md` | N/R/W choice, why quorum reads still misbehave, hinted handoff in operation, Cassandra levels, repair |
| `references/conflict-resolution-crdts.md` | Multi-writer, last writer wins, version vectors, CRDTs, escrow |
| `references/isolation-and-anomalies.md` | ACID/BASE, transaction states, anomalies, real engine behaviour, write skew fixes, retry loop |
| `references/mvcc.md` | Snapshots, undo and vacuum, bloat, long transactions, xid wraparound |
| `references/locking-deadlocks.md` | Lock types, optimistic vs pessimistic, hot rows, SQL job queues, deadlocks, lock-free queues |
| `references/distributed-transactions.md` | 2PC and its failures, XA, 3PC, Spanner/Percolator/Calvin, cost arithmetic |
| `references/sagas-outbox.md` | Cross-service workflows, compensation, TCC, dual writes, outbox relay and ordering |
| `references/consensus.md` | Paxos, Raft, linearizable reads, membership, etcd sizing and faults |
| `references/distributed-locks.md` | Locks and leases, fencing, Redis/etcd/ZooKeeper/SQL, Redlock, leader election |
| `references/clocks.md` | NTP, monotonic time, leap seconds, Lamport/HLC, TrueTime |
| `references/sources.md` | Every external link in this area, for primary reading |

Usual combinations: overselling = isolation + locking. Service sync = sagas + consistency models. "Job ran twice" = distributed locks + clocks. Multi-region design = CAP + quorums + conflict resolution.

## Going deeper

Answer at the level asked, then offer the next one.

| Level | What it covers | Where |
|---|---|---|
| 1 Concept | What the guarantee means, a bad interleaving | Opening sections of each file |
| 2 Mechanism | Why it works: snapshots, quorum overlap, log matching, fencing | Middle sections |
| 3 Implementation | SQL, settings, client code, defaults | Code blocks and engine tables |
| 4 Production | Symptoms, metrics, recovery, sizing | Failure and monitoring sections |
| 5 Research and source | Papers, engine source trees, Jepsen reports, open problems | "Deeper" line ending each file, then `references/sources.md` |

Beyond the files, open the primary source: the engine's documentation for the user's exact version, the paper, or the code. Then say which statements you **verified** and which you are **recalling**. Defaults, limits and isolation behaviour change between versions, so verify those before they enter a design.

To go further on a design: write the invariant and the steps as a small TLA+ or P model, or as a two-session test script that forces the interleaving. Open problems worth raising with advanced users: coordination-free invariants (CALM, I-confluence), leaderless consensus in practice, transaction isolation across services, and fast geo-replicated serializability.

## Common mistakes

1. **Choosing a database by its CAP letter.** Settings and operations decide; see the per-operation table in `cap-pacelc.md`.
2. **Assuming the default isolation level is safe.** Read committed allows read-then-write races. Check the default and the ORM's behaviour.
3. **Retrying only the failed statement** after a serialization error. The whole transaction, with its reads and decisions, must rerun.
4. **Calling an API inside a transaction.** It holds locks during network time and cannot be rolled back.
5. **Writing to the database and then to the broker**, and calling the gap unlikely. At volume it happens daily. Use an outbox.
6. **Treating a Redis lock as mutual exclusion** for data that matters.
7. **Compensations that assume the original step happened.** They can arrive first, or for work that never ran.
8. **`SELECT … FOR UPDATE` to prevent an insert.** Missing rows cannot be locked in most engines; use a constraint or a parent row.
9. **Last writer wins on whole documents**, losing edits to other fields.
10. **Forgetting the idle transaction.** It stops cleanup for the entire database.
11. **Four consensus nodes, or two data centres**, bought as extra safety.
12. **Strong consistency everywhere.** It moves the problem to latency and availability. Spend it where an invariant needs it.

**Source corrections.** Notes marked "Source correction" compare an article with general knowledge, not with a second article, unless they carry a link. Check current documentation before relying on a limit, default or version.

## Related skills

- `sd-data-scaling`: replication topologies, sharding, failover layout
- `sd-databases`: choosing an engine, indexes, schema
- `sd-reliability`: idempotency, retries, timeouts
- `sd-messaging-events`: delivery semantics, ordering, event sourcing and CQRS
- `sd-caching`: invalidation races and stale caches
- `sd-architecture-microservices`: service boundaries that remove distributed transactions
- `sd-payments-fintech`: ledgers, reconciliation
- `sd-core-principles`: general trade-off thinking; `system-design`: the router when the topic is unclear
