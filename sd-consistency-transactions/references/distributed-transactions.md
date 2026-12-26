# Distributed transactions: 2PC, 3PC and modern designs

Contents: First, avoid it · Two-phase commit · Failure table · Running XA for real · Three-phase commit · 2PC over consensus · Costs in numbers · Choosing

Sagas and the outbox are in `sagas-outbox.md`.

## First, avoid it

A distributed transaction makes several independent stores commit together or not at all. Before building one:

1. Can the data live in one database? Merging two over-split services is often the right answer.
2. Can one shard key hold everything that changes together?
3. Is only one write critical, with the rest derivable? Commit it with an outbox row.
4. Is a temporary intermediate state acceptable to the business? Then use a saga.

[Life Beyond Distributed Transactions](https://queue.acm.org/detail.cfm?id=3025012) develops this view: treat each entity as the unit of atomicity and connect entities with messages.

## Two-phase commit

1. **Prepare**: the coordinator asks each participant. A participant that votes yes has durably logged its changes, keeps its locks, and has **given up the right to abort alone**.
2. **Decide**: if every vote is yes, the coordinator durably logs COMMIT. *That log write is the commit point.* Any no or timeout means ABORT.
3. **Complete**: the coordinator repeats the decision until each participant acknowledges, then forgets it.

> **Source correction.** One source says a failure during the commit phase rolls the transaction back. Failures before the decision do. Once COMMIT is logged it can never roll back; the coordinator retries for as long as it takes.

*Presumed abort*: a missing record means abort, so aborts need no forced log write. *Read-only* participants vote and leave after phase one. With a single participant, skip prepare and commit in one phase.

2PC gives atomic commit, not isolation: a reader may see participant A committed and B not yet. For global isolation, all participants must use strict 2PL or a shared commit timestamp.

## Failure table

| Failure | Result | Recovery |
|---|---|---|
| Participant dies before voting | Coordinator times out, aborts | Automatic |
| Participant dies after yes | It restarts **in doubt** with locks held | Asks the coordinator |
| Coordinator dies before the decision is logged | Prepared participants block | Coordinator restarts and aborts |
| Coordinator dies after logging, before telling anyone | Prepared participants block | Restart, replay log, commit |
| Coordinator's disk is lost | Blocked indefinitely | A human makes a *heuristic* decision, which may break atomicity |
| Participant unreachable after yes | Others commit; its rows stay locked | Retry until it returns |

This is why 2PC is called blocking: a prepared participant cannot tell commit from abort without the coordinator, or a peer that knows.

## Running XA for real

PostgreSQL (needs `max_prepared_transactions > 0`; the default is 0):

```sql
BEGIN; UPDATE account SET bal = bal - 10 WHERE id = 1;
PREPARE TRANSACTION 'pay-7f3a:A';     -- survives restart, keeps locks
-- coordinator durably records its decision here
COMMIT PREPARED 'pay-7f3a:A';
SELECT gid, prepared, database FROM pg_prepared_xacts ORDER BY prepared;
```

MySQL: `XA START` / `XA END` / `XA PREPARE` / `XA COMMIT`, and `XA RECOVER` to list in-doubt transactions.

Rules: name transactions so the coordinator can find its own; run a recovery loop at startup; alert on anything prepared for more than a minute, because it pins vacuum and blocks rows; test by killing the coordinator between phases. Never clear an old prepared transaction by guessing: look up the decision log first.

Most brokers, SaaS APIs and many cloud databases do not support XA, which rules it out for most microservice flows. Kafka transactions are atomic only within Kafka: offsets plus output topics, not your database.

## Three-phase commit

3PC inserts **pre-commit** between voting and committing. A participant in pre-commit knows that everyone voted yes, so if the coordinator goes silent the survivors can elect a new one and finish:

- someone reached pre-commit: commit
- nobody did: abort

> **Source correction.** 3PC is often said to solve blocking. It does so only when crashes are detected reliably and the network has bounded delay. In a partition, one side can hold pre-commit nodes that commit while the other side times out and aborts: atomicity is lost. It also adds a round trip.

So 3PC is rarely deployed. In practice people make the coordinator's decision fault tolerant instead.

## 2PC over consensus

Blocking came from single points holding votes and decisions. Replicate each and it nearly disappears:

- **Spanner**: every shard is a Paxos group. 2PC runs *between groups*, so participants and the coordinator survive machine loss. TrueTime supplies ordering (`clocks.md`).
- **CockroachDB**: write intents plus a replicated transaction record; the commit point is one status change. *Parallel commits* cut a round trip by deriving commitment from the presence of all writes.
- **Percolator / TiDB**: the client coordinates using a *primary* key lock. Committing the primary is the commit point, and later readers resolve leftover secondary locks. Snapshot isolation, with timestamps from a central oracle.
- **Calvin-style**: agree on transaction order first, then execute deterministically everywhere. No 2PC, but read and write sets must be known up front.
- **Paxos Commit** (Gray & Lamport): each participant's vote is its own consensus instance; 2PC is the case with zero tolerated failures.
- **FoundationDB**: optimistic; resolvers check conflicts at a commit version. Transactions are limited to about 5 seconds.
- **DynamoDB transactions**: up to 100 items and 4 MB per call (check current quotas), and roughly double the capacity cost.
- **GRIT** (eBay, [2019](https://tech.ebayinc.com/engineering/grit-a-protocol-for-distributed-transactions-across-microservices/)): optimistic ACID across services with separate databases. Database services capture read and write sets during execution. Per-database managers check conflicts, a global manager combines the votes, and the transaction is committed when the write sets are in replicated logs; stores apply them later in log order. Unlike Calvin, sets need not be known in advance. It needs rare conflicts and a cooperating layer in front of every database, so external APIs are excluded. The article shows a single-database example and no measurements.

### Case: adding 2PC to a live store (Dropbox Edgestore, 2018)

[Edgestore](https://dropbox.tech/infrastructure/cross-shard-transactions-at-10-million-requests-per-second) serves 10 million requests/s over thousands of MySQL nodes and had transactions only within one shard. Changes to textbook 2PC:
- **External transaction record.** The leader writes it as pending first; the transaction commits when the record flips to committed. Readers and writers that meet a staged change look there, so they contact at most two nodes. Anyone may abort a pending transaction, so a dead leader does not block the others.
- **Stage the mutation, not a full copy**, in a side table, and apply it on commit. Up to 95% less write amplification than copying whole objects. Readers pay one lookup in a small in-memory table.
- **Validation.** A fault-injecting harness rebuilt the precedence graph from the full history: a cycle breaks serialisability, an incomplete participant graph breaks atomicity. A shadow protocol then ran on live traffic, and the MySQL binlog proved that staged and real data matched.

Fits because only 5-10% of transactions cross shards and a consistent cache absorbs over 95% of reads. The authors warn that without those two facts latency and lock contention could be unacceptable.

## Costs in numbers

- **Availability multiplies.** Five participants at 99.9% each: 0.999⁵ = 99.50%, or 3.6 h of unavailability in a 30-day month against 43 min for one.
- **Latency**: two round trips plus forced log writes. At 1 ms RTT and 1 ms fsync: prepare 2 ms + decision log 1 ms + commit 2 ms = 5 ms. At 65 ms RTT: 66 + 1 + 66 = 133 ms.
- **Contention**: locks last from the first write through the commit. If that is 133 ms, a hot row allows about 7.5 transactions/s.
- **Tail**: the slowest participant sets the pace. With 5 participants each slow 1% of the time, 1 − 0.99⁵ = 4.9% of transactions are slow.
- **A real decision on these costs (Google App Engine, 2009).** Across datacentres the team put Paxos at about 150 ms extra per write and 2PC writes near 200 ms, against about 5 ms for a write in a relational database and 30-40 ms for their own. They chose asynchronous primary-replica between sites and accepted a small window of loss, kept transactions inside one *entity group*, and used Paxos only for small coordination state such as which site serves an application ([slides](http://snarfed.org/transactions_across_datacenters_io.html), [notes](http://highscalability.com/blog/2009/8/24/how-google-serves-data-from-multiple-datacenters.html)). The full comparison of five approaches is in `sd-interview`, `scaling-and-regions.md`.

## Choosing

| Situation | Use |
|---|---|
| Tables in one database | Local transaction |
| Rows across shards of a distributed SQL database | Its native transactions; co-locate hot sets |
| Two databases you run, same data centre, low rate, strict atomicity | XA with a tested recovery process |
| Services owned by different teams | Saga plus outbox |
| External API involved | Saga; make the API call idempotent |
| Database plus queue or search index | Outbox or change data capture |
| Reserve then confirm, short holds | TCC (`sagas-outbox.md`) |

Monitor: in-doubt count and age, prepare-to-commit time, abort ratio by reason, lock wait on involved tables, heuristic outcomes (should be zero).

Deeper: Gray 1978; Skeen 1981 (3PC); Gray & Lamport 2006; Corbett 2012; Peng & Dabek 2010 (Percolator); Thomson 2012 (Calvin).
