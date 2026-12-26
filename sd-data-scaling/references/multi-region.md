# Multi-region data

> Company details, product limits and defaults here are recalled unless marked as checked. Open the linked post or current docs before relying on a figure.

## Decide why

| Goal | Minimum design |
|---|---|
| Survive a region loss, minutes of loss accepted | Async follower in a second region, tested promotion |
| Survive a region loss with zero loss | Commit in 2 of 3 regions |
| Fast reads worldwide | Regional followers and caches |
| Fast writes worldwide | Home region per user, or active-active with merging |
| Data must stay in a country | Partition by jurisdiction |

If only availability is wanted, first check that three zones in one region do not already meet the target. Multi-region roughly doubles or triples cost and complicates each later feature.

## Latency arithmetic

Light in fibre covers about 200 km per ms, so a round trip costs 1 ms per 100 km of path, and real routes run 1.3-2 times the straight line. Rough round trips: between zones 0.5-2 ms; US East to US West 60-70 ms; US East to Western Europe 70-80 ms; US East to Singapore 210-240 ms. Measure your own.

- A **leader-based majority commit** costs the round trip to the *nearest* region that completes the quorum. With replicas in Virginia, Ohio (~12 ms) and Oregon, commits led from Virginia take about 12 ms, and still survive the loss of any one region.
- A transaction with 5 sequential statements from an app in Europe to a leader in Virginia pays 5 × 75 = 375 ms before commit. **Move the request to the leader's region**, rather than sending statements across the ocean: one crossing, 75 ms.
- A row updated under a cross-region lock can change at most 1000 / RTT times a second: about 13 at 75 ms.

## Topologies

| Topology | Write latency | Region loss | Conflicts | Suits |
|---|---|---|---|---|
| **Single write region + followers** | Local there, remote elsewhere | Promote; lose the lag | None | Default |
| **Home region per user/tenant** | Local for most | Fail over the homes affected | None while homes are exclusive | SaaS, social, residency |
| **Consensus across regions** | Quorum round trip | No loss, automatic | None | Money, inventory, control plane |
| **Active-active, async** | Local everywhere | Others go on; unshipped writes appear later | Yes | Carts, presence, counters, telemetry |

Most mature systems mix them by table: identity and balances by consensus or single region, user content by home region, sessions and counters active-active.

### Home region
- A **global directory** (`user_id → region`), small, read everywhere, strongly consistent on change. Cache it; the old region answers "moved".
- Edge routing sends requests to the home region by a claim in the token or a lookup.
- Cross-home interaction (a European user comments on an American's post): the object's home takes the write, and copies flow by CDC.
- Moving a user: freeze their writes, copy, verify, change the directory, unfreeze, delete the old copy. It is a one-tenant [reshard](resharding.md).
- Global uniqueness (email, handle) needs a global table; see uniqueness in [shard-routing-and-queries.md](shard-routing-and-queries.md).

### Active-active
Needs a rule per table for concurrent updates. LWW discards one side: two regions adding different items to a cart stored as a single value lose one of them. Store items as separate rows, use CRDT counters and sets, or avoid conflicts by homing. Never decrement stock or balance to a limit in two regions independently; allocate each region a quota instead (100 units: 40/40/20) and rebalance.

## Products (check current docs)

| Product | Model |
|---|---|
| Aurora Global Database, cloud cross-region replicas | One writer; storage-level or log-based async, usually about a second or less behind |
| DynamoDB global tables | Active-active, last writer wins; a strongly consistent multi-region mode also exists with limits |
| Spanner | Consensus per split, TrueTime for external consistency, regional leader placement |
| CockroachDB / YugabyteDB | Consensus per range; pin rows to regions |
| Cassandra | RF per datacenter, `LOCAL_QUORUM` |
| MongoDB zoned sharding | Ranges of the key pinned to regions |

CockroachDB example:
```sql
ALTER DATABASE app SET PRIMARY REGION "us-east1";
ALTER DATABASE app ADD REGION "europe-west1";
ALTER DATABASE app ADD REGION "us-west1";
ALTER DATABASE app SURVIVE REGION FAILURE;             -- needs 3+ regions; raises write latency
ALTER TABLE users SET LOCALITY REGIONAL BY ROW;        -- home region in crdb_region
ALTER TABLE currencies SET LOCALITY GLOBAL;            -- fast reads everywhere, slow writes
```
Two regions cannot form a safe majority: losing the one that holds more votes stops writes. Use three, the third possibly a small witness.

## Residency

- List what must stay: often the personal fields, not every table. Splitting identity from pseudonymous activity makes the problem smaller.
- Copies count: backups, logs, CDC topics, search, support tools, analytics exports and *replicas for survival*. Pinning rows to one region conflicts with surviving that region's loss, unless there are two regions in the jurisdiction.
- Block cross-border flows by policy and network, not by convention. Take legal advice on what the rules require.

## Regional failover

1. **Decide**: a person, with a written rule ("write errors over 50% for 5 minutes and no provider estimate"). Automation across regions tends to react to network cuts; see the example in [failover.md](failover.md).
2. **Fence** the old region: stop writes at the edge and revoke credentials, since it may come back in the middle.
3. **Record** the last replicated position. The difference is your loss; keep it for repair.
4. **Promote** data stores in dependency order: identity, configuration, core, then derived.
5. **Shift traffic**: DNS with a short TTL still leaves stragglers; anycast or a global load balancer is faster.
6. **Failing back** is a second migration: rebuild the old region as a follower, reconcile, plan a switchover. Do not hurry it.

**Capacity.** The survivors must take the load *now*, since on-demand capacity is scarce when everybody fails over. Two active regions: each at most 50% busy. Three: each at most 66%. Cold caches need extra room; consider pre-warming with mirrored reads.

**Hidden dependencies.** A "regional" stack that calls a login service, feature flags, container registry or DNS control plane in the dead region fails with it. Only a real evacuation exercise finds them all.

## Cost

Cross-region transfer is billed, and replication sends every write to each region. At 20 MB/s of log: 20 × 86,400 × 30 = 51.8 TB a month per extra region. At $0.02/GB (illustrative; check pricing) that is about $1,040 a month, usually less than the duplicate compute and storage. Compress the log and do not replicate derived data that can be rebuilt.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Users see old data after travelling | Routed to another region's follower | Home routing or position token |
| Updates vanish now and then | LWW with concurrent edits or skewed clocks | Home the record, merge by field, log discarded versions |
| All writes slow after enabling "survive region" | Quorum now spans regions | Bring regions closer; only critical tables |
| Lag to one region grows without end | Bandwidth × latency limit on a TCP stream | Larger windows, parallel streams, compression |
| Failover succeeded, nobody can log in | Identity in the lost region | Global tier for shared dependencies |
| Duplicate IDs after both regions wrote | Overlapping sequences | [unique-ids.md](unique-ids.md) |

For the TCP row: a 1 MB window at 75 ms carries at most 1 / 0.075 ≈ 13 MB/s, whatever the link speed.

## What to monitor

Lag per region pair in seconds and bytes; conflict and discarded-write count per table; share of requests served outside the home region; quorum latency; clock offset; spare capacity per region against the largest region's load; transfer cost; date of the last evacuation test. Uber's [Herb](https://eng.uber.com/herb-datacenter-replication/) is a further case of replication across datacenters.
