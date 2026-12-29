# CAP and PACELC

Contents: What CAP actually says · Why "pick two" misleads · Using CAP per operation · PACELC and the latency bill · Where real systems sit · Partition behaviour in production · Going to papers

## What CAP actually says

Gilbert and Lynch (2002) proved a narrow statement about one read/write register on an asynchronous network:

- **C** is linearizability: each operation appears to take effect at one instant between its call and its response. It is not the C of ACID (application invariants).
- **A** is: every request received by a *non-failing* node eventually gets a non-error response. No latency bound, and no exemption for nodes on the minority side.
- **P** is: the network may lose arbitrarily many messages between nodes.

Proof sketch: split nodes into G1 and G2 with no messages crossing. Write v1 in G1; availability forces it to succeed. Read in G2; availability forces a reply, and G2 cannot know about v1, so it returns v0. That is not linearizable. So during a partition, one side must either refuse or risk being wrong.

## Why "pick two" misleads

- Partitions happen to you; they are not a feature you choose. The real choice is what each operation does **while** partitioned: refuse/wait (C) or answer with possibly stale or conflicting data (A).
- "CA" is not a class of distributed database. A single node has no replicas to partition from, and CAP does not describe it.
- Many systems are neither C nor A in the theorem's sense. A primary with async replicas and read-from-replica is not linearizable, and clients cut off from the primary cannot write. Snapshot isolation on a single leader is also outside both boxes.
- CAP covers only partitions. Crashes, slow disks, GC pauses, operator error and bugs cause most outages.
- CAP-available is not SLO-available. A CP system with 3 zones and a client that can reach the majority can have five nines; an AP system can be down because of a bad deploy.
- **C and A are all-or-nothing in the theorem.** One stale read, or one request that never gets a proper answer, is enough to lose the property. So "CP" and "AP" say only which one breaks first in a bad moment, not how often. Until messages are actually lost, a system may well deliver both ([CAP FAQ](https://github.com/henryr/cap-faq), 2013).
- **A crashed node is not a partitioned node.** A crashed node is excused from answering; a partitioned one is alive, receives requests, and must answer. The theorem holds even if no machine fails. A slow node is neither, but the others cannot tell the difference, which is why timeouts decide in practice.
- **Why linearizability and not serializability.** If I read 10 and phone you, your next read must not return 5. A merely serializable store may return 5, because it may order your read before the write. Any channel outside the database (a phone call, a queue, a webhook) exposes this.
- **You cannot be consistent "only while nothing is lost" and always available, if the network has no time bound**: waiting may be for ever, and answering early may be wrong. With bounded message delay and processing time this compromise *is* possible, which is what timeout-based designs assume.

> **Source correction.** One source lists PostgreSQL and MariaDB as "CA" and MongoDB as "CP". Classify a *configuration and operation*, not a product. PostgreSQL with async replicas and automatic failover can lose acknowledged writes. MongoDB is linearizable only for `readConcern: "linearizable"` on the primary with majority writes; `local` reads can be stale or later rolled back.
> **Source correction.** Another source defines strong consistency as synchronous replication. Synchronous replication protects durability; reads are linearizable only if the read path also prevents stale reads (leader check, quorum read, or commit wait).

Links: [CAP FAQ](https://github.com/henryr/cap-faq) (best short treatment of what the theorem covers), [plain English CAP](http://ksat.me/a-plain-english-introduction-to-cap-theorem) (two people answering one phone number from two notebooks; good for a first explanation), [CAP theorem revisited](https://robertgreiner.com/cap-theorem-revisited/) (2014; its author withdrew an earlier "pick any two" post in favour of "partitions happen, so choose how to respond"), [CP and AP databases](https://blog.andyet.com/2014/10/01/right-database) (2014; argues for a different store per data type rather than one for everything).

> **Source correction.** Popular posts quietly change the definitions, which then change the verdicts.
> - "Consistent = a client sees its most recent write" (*revisited*) is read-your-writes, far weaker than linearizability. "Available = a reasonable answer in reasonable time" adds a latency bound that the theorem does not have; useful as an SLO, but not CAP.
> - "Most SQL databases are CP, and you can still read during a partition" (*CP and AP*) contradicts itself. Reads from a cut-off replica may be stale, so that configuration is not C; writes stop without the primary, so it is not A either.
> - "Partition tolerant = you can still read the data" describes availability. P says only that messages may be lost.

> **Source correction.** The notebook story presents "email the absent partner, who reads it before taking calls" as consistent and available until the partners stop talking. It works only because absence is *known*. Over a network you cannot tell an absent partner from a silent one, so the failure appears as soon as messages can be lost. The story also ends with "pick two of three"; see above.

## Using CAP per operation

Ask of each operation: *if this node cannot reach the others, is a wrong answer worse than no answer?*

| Operation | During a partition | Reason |
|---|---|---|
| Claim a unique username | Refuse | Two winners cannot be merged |
| Add to cart | Accept | Union merge is acceptable to the business; removals need more, see below |
| Show like count | Accept, stale | Nobody acts on exactness |
| Withdraw from an account | Refuse, or accept up to a cap | A bounded overdraft can be priced |
| Sell the last seat | Refuse, or oversell deliberately | Depends on compensation cost |
| Revoke a credential | Accept the write; make readers fail closed after a lease expires | Stale "allowed" is the danger |
| Read a feature flag | Accept, last known value | Stopping the app is worse |

**Cart merges and removals.** A 2026 [CAP lesson](https://algomaster.io/learn/system-design/cap-theorem) works through one shop in two regions, operation by operation, and merges carts by combining the items. That is right for two additions. Now let the phone remove the book while the laptop, cut off, still holds it: the union brings the book back. Record removals too (an OR-Set in [conflict-resolution-crdts.md](conflict-resolution-crdts.md)), or accept that removed items sometimes return and show the cart again before payment.

Refusing has two forms: return an error at once, or wait and perhaps time out. Prefer the quick error. A wait ties up threads, and its timeout leaves the caller not knowing whether the write happened.

Either choice hands work to the caller ([Vogels, 2008](https://www.allthingsdistributed.com/2008/12/eventually_consistent.html)). If you refuse, someone must decide what happens to the data that could not be written. If you accept, someone must decide whether a read may miss it. Write down who, for each row of the table.

The middle option is **escrow**: give each site a pre-allocated share of the invariant (region A may sell 60, region B 40). Each site stays available and correct until its share runs out, and rebalancing needs coordination only occasionally.

Brewer's later refinement: detect the partition, enter an explicit partition mode that limits risky operations, then reconcile and compensate. Decide these three in design review, not in the incident.

## PACELC and the latency bill

**If Partition: A or C. Else: L or C.** The "else" branch applies nearly all the time, so it usually drives the design. Abadi's point is that replication by itself forces the latency/consistency choice, partition or not.

Worked numbers (illustrative RTTs; measure yours): leader in US-East, replicas in US-West (65 ms) and EU-West (75 ms).

| Configuration | Write latency added | Read latency added | Risk |
|---|---|---|---|
| Async replication, local reads | 0 | 0 | Loses the lag window at failover; stale reads |
| Majority commit (leader + nearest) | 65 ms | 0 at a leader with a valid lease | Leader region loss costs an election |
| Wait for all three | 75 ms | 0 anywhere | Any one region down blocks writes |
| Linearizable read from EU | – | 75 ms to the leader | – |

The hidden cost is contention. If a transaction holds a row lock across a 65 ms commit, that row supports at most 1 / 0.065 ≈ 15 transactions per second, whatever the hardware. Same-zone replication at 1 ms allows about 1000. So "strongly consistent, multi-region, hot row" does not work without splitting the row, batching, or homing it in one region.

Ways to pay less: home data near its writers; put the quorum in nearby zones or regions; use bounded-staleness follower reads; batch commits; make operations commute (see `conflict-resolution-crdts.md`).

## Where real systems sit

Treat these as defaults to verify, because nearly every product is tunable.

| System | Partition | Else | Notes |
|---|---|---|---|
| Cassandra, Riak-style | A | L | Per-request consistency level; LWT is the linearizable path |
| DynamoDB single Region | C for writes and `ConsistentRead` | L by default | Eventually consistent read is the default |
| DynamoDB global tables, MREC | A | L | Async, last writer wins |
| DynamoDB global tables, MRSC | C | C | Reads are still eventual unless `ConsistentRead` is set. Exactly three Regions, one may be a witness; no transactions, TTL or LSI (AWS docs, Dec 2026) |
| Spanner, CockroachDB | C | C | Follower/stale reads trade C for L explicitly |
| etcd, ZooKeeper, Consul | C | C for writes | ZooKeeper reads are local and may be stale; etcd reads linearizable by default |
| MongoDB replica set | C for majority | tunable | Depends on read/write concern |
| PostgreSQL primary + async replica | writes stop on the losing side | L | Split brain if failover lacks fencing |

An isolated MRSC replica can still serve eventually consistent reads but not writes or strong reads: a concrete example of per-operation choice.

## Partition behaviour in production

- **Partial partitions**: A–B and B–C work, A–C does not. Leaders can flap or a stale leader may keep serving. Raft needs pre-vote and check-quorum here (`consensus.md`).
- **One-way loss**: heartbeats go out, acks do not come back. The leader must step down on missing acks.
- **Client-side partition**: replicas are healthy but the client reaches only a minority. Retry through another endpoint.
- **Slow equals partitioned**: past the timeout, a 10 s GC pause is indistinguishable from a cut link.
- **Two-site trap**: two data centres cannot provide automatic failover that is both safe and available. Add a third site, even a small witness.

Test it: drop traffic with `iptables`/`tc netem`, Chaos Mesh, Toxiproxy or a cloud fault injector. Assert (a) the minority refuses strong writes, (b) no acknowledged write is missing after healing, (c) recovery completes within target.

Monitor: replication lag in seconds and bytes, quorum-loss time, leader changes, error rate split by strong and weak operations, count of conflicts merged after healing.

## Going to papers

Gilbert & Lynch 2002 (proof); Brewer 2012, "CAP Twelve Years Later"; Abadi 2012 (PACELC); Kleppmann 2015, "A Critique of the CAP Theorem"; Bailis et al., "Highly Available Transactions" (which guarantees survive without coordination). Further links: [CAP trade-offs](http://robertgreiner.com/2014/08/cap-theorem-revisited/), [CAP video](https://www.youtube.com/watch?v=k-Yaq8AHlFA).
