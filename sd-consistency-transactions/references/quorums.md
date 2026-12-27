# Quorums

Contents: The overlap rule · Why R + W > N is not linearizable · Making quorum reads linearizable · Availability and latency arithmetic · Sloppy quorums, hinted handoff, repair · Running hinted handoff · Cassandra and DynamoDB in practice · Failures and monitoring

Topology choice (single leader, multi-leader, leaderless) belongs to sd-data-scaling. This file is about what a quorum does and does not guarantee.

## The overlap rule

N replicas; a write is acknowledged by W, a read consults R.

- `R + W > N`: every read set intersects every completed write set, so the read *sees* the latest completed write among its replies and can pick it by version.
- `2W > N`: two write sets intersect, so conflicting writes cannot both succeed unseen. Needed for compare-and-set, not provided by `R + W > N` alone.

| N | W | R | Tolerates down (write / read) | Use |
|---|---|---|---|---|
| 3 | 2 | 2 | 1 / 1 | Default balance |
| 3 | 3 | 1 | 0 / 2 | Rare writes, fast reads |
| 3 | 1 | 1 | 2 / 2 | Metrics, caches; no overlap |
| 5 | 3 | 3 | 2 / 2 | Survive a failure during maintenance |

Even N buys little: N=4 needs a majority of 3 and tolerates one failure, the same as N=3.

The same letters describe ordinary replication ([Vogels, 2008](https://www.allthingsdistributed.com/2008/12/eventually_consistent.html), which popularised them). Primary plus synchronous standby is N=2, W=2, R=1: either copy may answer, and losing one stops writes. With an asynchronous standby that also serves reads it is N=2, W=1, R=1, so R+W = N and stale reads are possible. Two more rules from there:
- If you accept R+W ≤ N on purpose, use R=1. Reading more copies then costs latency without giving the guarantee.
- Read-heavy systems may have tens or hundreds of copies with R=1; there W is set for durability, and the rest are filled lazily.

## Why R + W > N is not linearizable

> **Source correction.** Vogels' 2008 article says that overlap guarantees strong consistency. It does so only for a completed write with no concurrent or failed writes around it. The cases below break it.

1. **In-flight write.** N=3, W=2, R=2. A write of x=1 has reached only replica A. Reader 1 asks A,B and returns 1. Reader 2 starts *after* Reader 1 finished, asks B,C and returns 0. New then old: a violation.
2. **Failed write.** A write reaches one replica, times out and is reported as failed. Nothing rolls it back, and read repair can later spread it. Treat a timeout as *unknown*, never as *did not happen*.
3. **Concurrent writes** resolved by wall clock: a write with a slow clock is acknowledged and then silently discarded.
4. **Sloppy quorums**: W acknowledgements from stand-in nodes need not overlap R home nodes.
5. **Read-modify-write**: two clients both quorum-read 5 and both write 6.

## Making quorum reads linearizable

- **ABD register** (Attiya, Bar-Noy, Dolev): the reader takes the highest version from a majority and *writes it back to a majority before returning*. Writers first read a majority to choose a higher version. This gives a linearizable register without consensus, at 2 round trips.
- Blocking read repair approximates that write-back.
- A register still cannot do compare-and-set. CAS, unique keys and locks need consensus (`consensus.md`), such as Cassandra LWT.

## Availability and latency arithmetic

With node availability p and independent failures, availability of a majority is the binomial tail. For p = 0.99:

- N=3, needs 2: 0.99³ + 3·0.99²·0.01 = 0.970299 + 0.029403 = **0.999702**
- N=5, needs 3: 0.950990 + 0.048030 + 0.000970 = **0.999990**

Correlated failures (one zone, one bad deploy) dominate in reality, so placement matters more than N: three replicas across three zones.

Latency of a quorum is the q-th fastest reply, so majorities hide one slow node, while W=N always waits for the slowest. If each replica is slow (say over 50 ms) 1% of the time, W=3 of 3 is slow 1 − 0.99³ ≈ 2.97% of the time, and W=2 of 3 only 1 − 0.999702 ≈ 0.03%.

**Flexible quorums** (Howard et al.): in Multi-Paxos only leader-election and replication quorums must intersect. With N=5, replicate to 2 and elect with 4: faster commits, but elections stop once 2 nodes are down.

## Sloppy quorums, hinted handoff, repair

- **Sloppy quorum**: if home replicas are unreachable, other nodes accept the write and keep a hint. This raises write availability and gives up the overlap guarantee until handoff completes.
- **Hinted handoff** is best effort. Hints expire (Cassandra's `max_hint_window` is 3 h by default; check your version), and a longer outage needs repair.
- Hints are weaker than replicas. The hint often has a single copy, so losing the node that holds it loses the write until repair. In Cassandra a stored hint does not count towards `QUORUM`: too few live replicas is an error to the client. Dynamo let the stand-in count.
- **Read repair** fixes only keys that are read.
- **Anti-entropy** compares Merkle trees and fixes cold data. In Cassandra, finish repair inside `gc_grace_seconds` (default 10 days). Otherwise a replica that missed a delete can bring the row back after others purged the tombstone.

### Running hinted handoff

A hint is the mutation plus target node, version and timestamp. The [pattern write-up](https://systemdesign.one/hinted-handoff/) (2023) is most useful on its costs, and quotes an engineer at InfluxData who says they would never build it again by choice.

| Trouble | Why | Do |
|---|---|---|
| Healthy nodes slow down as more fail | they take their own writes and also journal for the missing | cap concurrent hints and disk; put hints on a separate volume |
| The returning node falls over | every peer replays at once | throttle replay per node, stagger it, and keep the node out of reads until it has caught up |
| Alerts nobody can act on | short hints are normal | alert on age of the oldest hint and on growth, not on existence |
| Hints for nothing | node decommissioned or table dropped | delete the hints in the same procedure |
| Old data returns | a hint outlives its tombstone or TTL | hint window well inside the tombstone grace period |

Size it before trusting it: a node that takes 5,000 writes/s of 1 KB and is away for 3 h leaves 54 million hints, 54 GB, across its peers. Replayed at 10 MB/s in total that takes 1.5 h, while live writes continue. If that hurts, shorten the window and repair instead.

It is a poor form of load shedding, because the work does not disappear; it moves to nodes that are already short of help. The alternative is a **durable log in front** (such as Kafka): each replica reads at its own pace, and a returning node simply continues from its offset. That costs one more system and makes every write asynchronous.

## Cassandra and DynamoDB in practice

```sql
CONSISTENCY LOCAL_QUORUM;            -- overlap within one data centre only
CONSISTENCY SERIAL;                  -- for reads that must see LWT outcomes
INSERT INTO users(name, id) VALUES ('ada', 42) IF NOT EXISTS;
```

- `LOCAL_QUORUM` writes in DC1 and `LOCAL_QUORUM` reads in DC2 do not overlap. For cross-DC overlap use `EACH_QUORUM` writes with `LOCAL_QUORUM` reads, or `QUORUM` on both.
- LWT is Paxos per partition. It costs several round trips, and contention on one partition collapses throughput. Do not mix LWT and plain writes on the same cells: they use different timestamps and ordering.
- `LOCAL_SERIAL` scopes the Paxos round to one DC; two DCs using it can both win.
- A logged batch gives eventual all-or-nothing across partitions, not isolation: readers can observe half of it.
- DynamoDB: `ConsistentRead=true` for the latest value in-Region (not available on GSIs), `ConditionExpression` for CAS.

## Failures and monitoring

| Symptom | Likely cause | Fix |
|---|---|---|
| Value flips between reads | R+W ≤ N, or in-flight writes | QUORUM both sides; route by session |
| Deleted rows return | Repair older than the tombstone grace | Scheduled repair; alert on repair age |
| Acknowledged write vanished | Clock skew with LWW | Fix time sync; use CAS or versions |
| LWT timeouts under load | Paxos contention | Queue per key, redesign the hot partition |
| Quorum errors in one zone event | Two replicas in one zone | Zone-aware placement |

How often do versions really diverge? In [Dynamo's 2007 production data](https://www.allthingsdistributed.com/2007/10/amazons_dynamo.html), 99.94% of shopping-cart requests over 24 hours saw one version. The authors attribute growth in divergence to concurrent writers, mostly automated clients, more than to failures. Vector clocks were cut to the newest entries at a threshold of about 10, which can lose ancestry; they report no problem from it in production.

Watch: unavailable versus timeout errors (unavailable = rejected before writing; timeout = unknown), hint backlog, repair age, read-repair rate, digest mismatches, p99 per consistency level.

Deeper: the Dynamo paper (2007), "Probabilistically Bounded Staleness" (Bailis 2012), Flexible Paxos (2016).
