---
name: sd-data-scaling
description: "Design how data is copied and split across machines: replication, read replicas and lag, failover, partitioning, sharding, resharding, consistent hashing, unique IDs, change data capture, multi-region data. Use when a database is outgrowing one server, reads after a write look stale, one shard or tenant runs hot, a table is too big, IDs must be unique across servers, tables must sync to search or a warehouse, or data must live in several regions. For engine choice, indexes and query tuning use sd-databases; for isolation, consensus and sagas use sd-consistency-transactions."
---

# Data scaling

There are two basic moves. **Copy** the data (replication) to get read capacity, durability, availability and locality. **Split** the data (partitioning) to get write capacity, storage and smaller failure domains. Most mistakes come from using one to solve the other's problem.

## How to work a problem here

1. **Name the limit that is actually binding.** Read CPU, write throughput (WAL, locks, replica apply), working set over RAM, disk size, maintenance time (vacuum, backup, DDL), connections, latency to distant users, or blast radius. Ask for numbers: peak reads/s and writes/s, data size, growth per month, largest table, largest tenant. Each limit has a different cheapest fix.
2. **Write down what the business tolerates.** RPO (how much committed data may vanish), RTO (how long writes may stop), and how stale each *screen* may be. These choose the replication mode; the technology does not.
3. **List the top 5-10 queries and transactions by volume and by importance.** Which columns do they filter on? Which rows must change together? This list picks the shard key.
4. **Climb the ladder below and stop at the first rung that covers about 2 years of growth.** Do the arithmetic at each rung.
5. **If splitting, choose the key first, the scheme second, the product third.** Key choice is the hardest thing to change later.
6. **Design the bad day before the good one.** Leader dies mid-write, replica 10 minutes behind, one key takes 20% of traffic, a reshard must be undone, a region disappears.
7. **State the plan with numbers**: node count, headroom, expected lag, failover time, migration steps with a rollback for each.

## Decision guide

### Scaling ladder

| Rung | Helps | Move on when |
|---|---|---|
| 1. Fix queries and add the right indexes (`sd-databases`) | Reads, some writes | The top statements are already efficient |
| 2. Larger machine, faster disk, connection pooler | Everything, no code change | Largest sensible instance is above ~60-70% at peak, or restart and backup times hurt |
| 3. Cache, materialized views, denormalized read tables (`sd-caching`) | Repeated or expensive reads | Hit rate is low, or writes are the limit |
| 4. Read replicas | Read volume, isolating reports, failover | Writes are the limit: every replica repeats every write |
| 5. Partition tables inside one server; archive cold rows | Retention, vacuum, index size | The whole server, not a table, is the limit |
| 6. Split by function (federation), wide columns out | Writes, blast radius, team ownership | One domain or table alone exceeds a server |
| 7. Shard horizontally, or move to a natively distributed store | Writes and storage without a ceiling | Last rung |

Order is by reversibility. Conditions that justify skipping ahead: a known launch that is 10x today's load, a table whose DDL or vacuum already cannot finish, legal data residency, or a store that shards natively and fits the access pattern.

### Quick choices

| Question | Default | Flip when |
|---|---|---|
| Topology | Single leader | Writes needed in several regions during a partition: multi-leader or leaderless, plus a conflict rule |
| Commit mode | Semi-sync / quorum to 1 of 2 nearby replicas | Loss of the last second is fine: async. Zero loss including region loss: consensus across regions |
| Read after write | Pin the user to the leader briefly, or wait for a log position | Many devices or services: carry the position token |
| Shard key | The tenant, user or account that most queries filter on | One tenant exceeds a shard: composite key. Queries scan by time: composite with time second |
| Shard map | Hash into fixed logical shards, plus a small directory from logical to physical | Range scans dominate: range partitioning with automatic splits. Ephemeral cache nodes: ring, rendezvous or jump |
| Who routes | Existing proxy or extension (Vitess, Citus) or native database | Few queries, strong platform team: a library in the app |
| ID | UUIDv7, or 64-bit Snowflake if size matters | Public and must not leak time or volume: random ID next to the internal one |
| Feeding other systems | Log-based CDC, or outbox plus CDC for business events | One consumer, small table, minutes of delay fine: poll by `updated_at` |
| Regions | One write region, replicas elsewhere, tested failover | Users mostly touch their own data and write latency matters: home region per user |

### Numbers for a first estimate

- Read capacity of n replicas ≈ `n × (C − W)`, C = operations a node can do, W = replicated writes. Write capacity stays C however many replicas you add.
- Shards = max(data ÷ safe data per node, writes ÷ safe writes per node) × growth, then round up to a divisor of the logical shard count.
- A key with fraction f of traffic puts at least `f × N` times the average load on its shard. A 2% key on 100 shards is 2x average before anything else lands there.
- Going from N to N+1 nodes moves N/(N+1) of keys with modulo, about 1/(N+1) with consistent hashing.
- Async loss at failover ≈ write rate × lag. 5,000 writes/s × 0.4 s = 2,000 lost commits.
- Fibre costs about 1 ms of round trip per 100 km, before routing overhead.

## Reference map

| File | Read it when |
|---|---|
| [replication.md](references/replication.md) | Choosing leader-follower, multi-leader or leaderless; sync modes; log formats; quorums; replica count; conflicts |
| [replication-lag.md](references/replication-lag.md) | Stale reads, read-your-writes, read/write splitting, database middleware, measuring and reducing lag |
| [failover.md](references/failover.md) | Leader loss, split brain, fencing, Patroni-style automation, RPO/RTO, drills |
| [partitioning.md](references/partitioning.md) | Vertical vs horizontal, range/hash/list/directory/composite, shard key choice, shard count, hot shards |
| [shard-routing-and-queries.md](references/shard-routing-and-queries.md) | Where routing lives, scatter-gather, joins, pagination, secondary indexes, uniqueness, connections |
| [resharding.md](references/resharding.md) | First split of a live monolith, adding shards, online backfill, cutover, rollback, verification; Notion, Figma and Twilio compared |
| [consistent-hashing.md](references/consistent-hashing.md) | Rings, virtual nodes, rendezvous, jump, Maglev, bounded load, tested code |
| [federation.md](references/federation.md) | Splitting by function, and the other meaning: one query layer over many databases |
| [unique-ids.md](references/unique-ids.md) | UUID versions, Snowflake, segments, tickets, Redis, index locality, clock trouble |
| [change-data-capture.md](references/change-data-capture.md) | Log-based capture, Debezium, snapshots, outbox, ordering, slot growth, reconciliation |
| [multi-region.md](references/multi-region.md) | Region topologies, latency arithmetic, home regions, residency, regional failover |
| [sources.md](references/sources.md) | Finding company write-ups and papers; search it by name |

For a full design, read partitioning.md and replication.md first, then only what the problem touches.

## Going deeper

Answer at the level asked, then offer the next.

| Level | What it is | Where |
|---|---|---|
| 1 Concept | What it is, why, when not | This file; opening of each reference |
| 2 Mechanism | Logs, positions, ring walks, quorum arithmetic | Mechanism sections of each reference |
| 3 Implementation | SQL, config, code, sizing | Config and code blocks in each reference |
| 4 Production | Failure symptoms, monitoring, runbooks | Failure tables; resharding.md, failover.md |
| 5 Frontier | Papers, source, open problems | Below |

Level 5 starting points: *Dynamo* (SOSP 2007), *Spanner* (OSDI 2012), *Calvin* (SIGMOD 2012), *Aurora* (SIGMOD 2017), *Shard Manager* (SOSP 2021), the DBLog paper, Lamping and Veach on jump hash, Mirrokni et al. on bounded loads, Maglev (NSDI 2016). In source: Postgres `src/backend/replication`, Vitess `go/vt/vtgate/vindexes`, Cassandra `dht` and `locator` packages, Debezium connector modules. Open problems worth discussing: automatic key choice, moving hot shards without making them hotter, cheap serializable transactions across regions, provable CDC completeness.

When a question goes past these files, open primary sources (vendor docs for the exact version, the paper, or a link from sources.md). Then say which claims you verified and which you are recalling. Defaults and limits change by version, so check them before anyone puts them in a config.

## Common mistakes

- **Adding replicas for a write problem.** Replicas replay all writes; a write-bound leader gets nothing.
- **Trusting semi-sync as zero loss.** MySQL falls back to async after a timeout unless you configure otherwise.
- **Counting a replica as a backup.** `DROP TABLE` replicates in milliseconds. Keep point-in-time recovery.
- **Filling failover capacity with read traffic.** If the promoted replica also served reads, the survivors take both loads.
- **Reading `now() - last_replay_time` as lag.** It climbs on an idle leader. Use a heartbeat row plus byte lag.
- **Hashing straight to physical servers with `% N`.** Put logical shards between, from day one.
- **Picking the key by cardinality alone.** High cardinality with one dominant value is still a hot shard, and a perfectly even key that no query filters on turns everything into scatter-gather.
- **Thinking consistent hashing fixes hot keys.** It limits movement when nodes change; one hot key still maps to one owner.
- **Resharding when already full.** Backfill and dual running cost capacity. Start near 50-60%. Notion's main regret in 2021 was starting late: the strained database could no longer afford the simpler migration methods (resharding.md).
- **Watching only disk and CPU.** Vacuum time, transaction ID age and IOPS on the biggest table often run out first.
- **Dual writes from the application as the sync mechanism.** Two systems without one commit diverge. Use the log or an outbox.
- **Leaving a dead CDC consumer attached.** A Postgres slot keeps WAL until the leader's disk fills.
- **Active-active across regions without a conflict rule per table.** Last-writer-wins quietly deletes data.
- **Failover never rehearsed.** An untested runbook has an unknown RTO.

## Related skills

- `sd-databases`: engine choice, schema, indexes, SQL tuning. Come here once a single well-tuned node is not enough.
- `sd-consistency-transactions`: consistency models, CAP/PACELC, consensus, two-phase commit, sagas.
- `sd-caching`: often the cheaper answer to read load. `sd-storage`: disks, object storage, backups.
- `sd-messaging-events`: Kafka and consumers downstream of CDC. `sd-reliability`: redundancy and disaster recovery beyond data.
- `sd-traffic-management`: load balancers and region routing. `sd-search-geo-bigdata`: search shards, geo cells, warehouses.
- `sd-observability`, `sd-case-studies`, `sd-interview`; `system-design` routes when the topic is unclear.
