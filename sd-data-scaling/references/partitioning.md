# Partitioning and sharding

> Cases given with a year were read from the linked post in December 2026. Product limits, defaults and other company details are recalled; check current docs before relying on a figure.

Contents: [Vocabulary](#vocabulary) · [When to shard](#when-to-shard) · [Vertical and horizontal](#vertical-and-horizontal-partitioning) · [Schemes](#sharding-schemes) · [Shard key](#choosing-the-shard-key) · [Counts](#how-many-shards) · [Single-server partitions](#partitioning-inside-one-server) · [Hot shards](#hot-shards) · [Failure modes](#failure-modes)

## Vocabulary

- **Partitioning**: splitting a table by any rule. Partitions may all sit in one server.
- **Sharding**: horizontal partitioning across independent servers. No shared buffer pool, no cheap join, no local transaction across shards.
- **Logical shard** (bucket, slot, vnode, tablet): the unit of placement. **Physical shard**: a server group (leader plus followers) that holds many logical ones.
- **Shard key**: the column or columns whose value decides the location.

## When to shard

Good reasons: write rate beyond one leader, data so large that vacuum, backup, restore or DDL do not finish in their window, connection count, data that must stay in a jurisdiction, or limiting how many customers one failure touches.

Maintenance usually breaks before disk space does. At Notion ([2021](https://www.notion.so/blog/sharding-postgres-at-notion)) the trigger was `VACUUM` stalling on the Postgres monolith, with transaction ID wraparound behind it: Postgres stops accepting writes to protect old rows. At Figma ([2024](https://www.figma.com/blog/how-figmas-databases-team-lived-to-tell-the-scale/)) it was tables of several terabytes and billions of rows hurting vacuum, plus write tables heading for the IOPS ceiling of RDS. Both had already bought the biggest sensible machine; Figma had also split by function, which cannot help once a single table is the problem. So track, per table, size, vacuum duration, age of the oldest transaction ID and write IOPS, and convert each into months left.

Poor reasons: slow queries (index them), read volume (cache, replicas), "we will be big", or cheap hardware. Many small nodes cost engineering time on every later feature. Sharding very early has a second cost that Notion points out: the key freezes the product model. A company that shards by user and then turns to teams has to fight its own layout.

Sharding does not raise availability by itself. If each shard is up 99.95% of the time, 32 shards are *all* up 0.9995^32 ≈ 98.4% of the time. You get smaller and more frequent failures, so each shard still needs replication and the app must handle one being away.

## Vertical and horizontal partitioning

| | Vertical | Horizontal |
|---|---|---|
| Splits | Columns, or whole tables by function | Rows |
| Each part has | Same rows, fewer columns | Same columns, fewer rows |
| Solves | Wide rows, cold blobs evicting hot data | Row count and write volume |
| Limit | Number of sensible groups | None in principle |

Vertical example: `users(id, name, email, status)` hot, `user_profile(user_id, bio, avatar, preferences)` cold. If rows shrink from 2 KB to 200 bytes, about 10 times as many hot rows fit in the same memory. The price is a join, or a second read, for full profiles. Splitting whole tables onto separate servers is in [federation.md](federation.md).

## Sharding schemes

| Scheme | Rule | Strong at | Weak at |
|---|---|---|---|
| Range | Ordered intervals `[low, high)` | Range scans, easy split of one range | Sequential keys hit the last range |
| Hash | `hash(key)` into buckets | Even spread of many keys | No ordered scan across keys |
| List | Explicit values, e.g. country | Residency, isolation | Lopsided sizes; unknown values need a default |
| Directory | Lookup table key → shard | Any placement, move one tenant | Lookup dependency; must be cached and highly available |
| Composite | First one rule, then another | Tenant plus time; hash plus range | More to reason about |
| Geographic | List or cell by place | Locality | Density varies hugely |

### Range
Used by Bigtable, HBase, Spanner, CockroachDB, TiKV. They split a range when it grows or heats and move it automatically, which removes the old complaint about hand-made boundaries. Never lead the key with a timestamp or counter: every insert then lands on one node. Lead with an entity, or prefix with `hash(key) % 16` and accept 16 parallel scans to read in order.

Sharding users by the first letter of the surname, a common textbook example, is a poor choice: letters differ greatly in frequency, there are only 26 of them, and names change.

### Hash
Use a stable, well-mixed function (xxHash, Murmur3, a truncated cryptographic hash), specified byte for byte. Do not use a language's built-in `hash()`: Python randomizes it per process for strings, and others change between versions.

Never `hash(key) % servers`. Growing 10 to 11 servers would move about 91% of keys, and 4 to 5 about 80% ([sharding lesson, 2026](https://algomaster.io/learn/system-design/sharding)). Doubling is the exception: from 4 to 8, half the keys move, and shard *i* splits only into *i* and *i + 4*. That is why doubling by promoting a follower works ([resharding.md](resharding.md)). It also forces you to buy capacity in steps of two. Use one of:
- **Fixed logical buckets (virtual buckets)**: `bucket = hash(key) % 1024`, and a small table maps bucket → server. Growing moves whole buckets. Redis Cluster does this with 16,384 slots. This is the best default for databases.
- **Consistent hashing** for peer-to-peer stores and caches: [consistent-hashing.md](consistent-hashing.md).
- **Hash ranges**: split the 64-bit hash space into intervals that can be halved (Vitess, DynamoDB).

### Directory
One row per tenant, or per bucket. Size check: 10 million tenants × 40 bytes = 400 MB, which every router can cache. Version the entries, push invalidations, and have shards reject requests for keys they do not own so a stale cache produces a retry, not a wrong write.

Practical pattern for SaaS: hash by default, with directory **overrides** for the few big tenants.

A second hybrid is a **directory of ranges**. Twilio ([2014](https://www.twilio.com/engineering/2014/06/26/how-we-replaced-our-data-pipeline-with-zero-downtime)) sharded MySQL by account and rejected pure consistent hashing because large accounts would land unevenly. Its map lists key ranges, not keys, so it stays small, and one huge account can be given a range of size one on its own shard.

### Composite
- `(tenant_id, created_at)`: hash on tenant for placement, sort by time inside. Cassandra states it directly: `PRIMARY KEY ((tenant_id, day), created_at)`, with the day bounding partition size.
- `(tenant_id, hash(user_id) % 8)`: splits a tenant too big for a shard. Reads for the tenant then hit 8 places.

Geographic sharding by cell (S2, H3, geohash) needs cells grouped by load rather than area. See Tinder's [geosharded recommendations](https://medium.com/tinder-engineering/geosharded-recommendations-part-3-consistency-2d2cb2f0594b) and `sd-search-geo-bigdata`.

## Choosing the shard key

Score each candidate against the real query list:

1. **Routability**: what share of query volume has this column in its filter? Aim above 95%. Every other query goes to all shards.
2. **Transaction locality**: do rows that change together share it?
3. **Cardinality**: many times more values than shards. `status` or `country` alone fails.
4. **Skew**: what fraction is the largest value today, and in 2 years?
5. **Time pattern**: is new traffic concentrated on new values?
6. **Immutability**: changing the key means moving the row between servers.
7. **Presence everywhere**: can every child table carry it? Denormalize `tenant_id` into all of them before you shard.

| Domain | Usual key | Watch for |
|---|---|---|
| B2B SaaS | Tenant / workspace | A tenant bigger than a shard |
| Consumer app | User ID | Relations between two users: store both directions |
| Chat | Conversation (+ time bucket) | Inbox by user needs a second table |
| Orders marketplace | Buyer, plus a copy by seller | Copy kept by CDC, slightly stale |
| Ledger | Account | Transfers touch two shards: saga or 2PC |
| Time series | Series ID + time bucket | Dashboards that read all series |

Measure candidates before deciding:
```sql
SELECT tenant_id, count(*) AS n, round(100.0*count(*)/sum(count(*)) OVER (), 2) AS pct
FROM orders GROUP BY 1 ORDER BY n DESC LIMIT 20;
```
Do the same for write rate from sampled logs. Bytes and heat often have different top tenants.

If two access paths matter equally, no key serves both. Store the data twice, each keyed for one path, or keep a lookup table from the second identifier to the key.

**One key or several?** Prefer one key for the whole product when a natural owner exists. Notion sharded every table reachable from `block` by foreign keys, all by workspace, so that deleting a block and updating its comments stays one transaction. Figma found no single column that fitted, and adding one meant backfilling every table. It chose a handful (user, file, organization) and grouped tables with the same key into co-located sets, inside which joins and full transactions work as long as they stay on one key value. Pick the second way only if few transactions cross the sets.

**Shard whole databases, or only the big tables?** Quora ([2023 retelling](https://newsletter.systemdesign.one/p/mysql-sharding) of a 2020 post; tens of terabytes, about 100,000 queries/s) first moved whole tables to other leaders, then split fewer than ten large tables, because schema changes and moves on them had become hard. It split per table rather than creating identical databases, for one reason: secondary indexes were used everywhere, and an index that lives inside a shard turns each lookup by another column into a query to all shards. Splitting only the big tables confines that cost to queries on those tables. Other choices that follow from the workload:
- **Range, not hash**, since range queries were the most common.
- **Its own layer instead of Vitess**: few tables, no database-level joins, and table-to-server metadata in ZooKeeper already existed. With many tables or teams the balance tips the other way.
- **As few shards per table as size allows.** This does not contradict the advice below on many logical shards: it applies where queries lack the key, because each one visits *every* logical shard of the table.

The price of per-table splitting is that related rows are no longer on the same server, so joins and transactions between them move into the application. If a natural owner key exists, co-location by that key is better.

**Ordered IDs as shard keys.** Figma's keys were auto-increment or time-prefixed IDs, which by range would pile onto one shard. Rather than rewrite IDs, it routes on `hash(key)` and gives up efficient range scans over the key.

## How many shards

Worked example: 20 TB, 60,000 writes/s at peak. A node is comfortable at 2 TB and 8,000 writes/s.
- By storage: 20 / 2 = 10. By writes: 60,000 / 8,000 = 7.5, so 8. Storage decides: 10.
- Expecting 2x growth: 20 physical shards, each with 2 followers = 60 servers.
- Logical shards: 960 → 48 per node, and it divides evenly by 20, 24, 30, 32, 40, 48 and 60. A number with many divisors gives more growth steps than a power of two, which only allows doubling to stay even.

Too few logical shards: a single one becomes bigger than you can move. Too many: overhead in files, connections, metadata and scatter queries. Tens per node is a sound range for a self-managed relational system. Lighter units allow more: Facebook's Shard Manager aims at hundreds of shards per application server (2020, linked below), trading balance quality against management overhead.

Notion's sizing ([2021](https://www.notion.so/blog/sharding-postgres-at-notion)) is a good model to copy. Limits first: at most 500 GB per table and 10 TB per physical database, at least 60,000 IOPS in total, two years of growth. Result: 480 logical shards, each a Postgres schema, on 32 databases (15 each). 480 divides evenly by 32, 40 and 48, so growth can go in small steps; 512 would force a jump from 32 to 64. They used separate tables per schema instead of native partitioning, so that the application is the only place that decides where a workspace lives.

## Partitioning inside one server

Often enough on its own, and useful preparation.
```sql
CREATE TABLE events (tenant_id bigint, created_at timestamptz NOT NULL, id uuid, body jsonb,
                     PRIMARY KEY (tenant_id, id, created_at))   -- must include the partition column
PARTITION BY RANGE (created_at);
CREATE TABLE events_2026_12 PARTITION OF events
  FOR VALUES FROM ('2026-12-01') TO ('2027-01-01');             -- upper bound excluded
ALTER TABLE events DETACH PARTITION events_2025_12 CONCURRENTLY; -- then archive and drop
```
Gains: dropping a month takes moments, where deleting 100 million rows takes hours and leaves bloat; vacuum works on smaller pieces; the current index stays in memory. Conditions: queries must filter on the partition column or every partition is probed, and uniqueness holds only with that column included. Create future partitions automatically and alert when fewer than two exist, since a missing one fails inserts at midnight. Keep to hundreds of partitions, not tens of thousands.

**Granularity.** Let the most common time window touch a handful of partitions. For "the last 7 days", daily partitions mean about 7 and hourly ones about 168, with almost no gain in rows skipped ([2026 lesson on partitioning](https://algomaster.io/learn/system-design/database-partitioning)). Then check the total: two years are 730 daily partitions, 104 weekly or 24 monthly. If window and total disagree, choose the coarser size and let an index do the rest.

Three details that cause trouble in Postgres:
- **Default partition.** It stops inserts from failing when a partition is missing. But creating the missing one then has to scan the default under a lock, and fails if matching rows are already there. `DETACH ... CONCURRENTLY` is not allowed while a default exists. Prefer creating partitions early; if you keep a default, alert on its first row.
- **Time zone.** Bounds on a `timestamptz` column are read in the time zone of the session that runs the DDL. Write `'2026-12-01 00:00+00'`, or a job run from a laptop makes gaps or overlaps.
- **Locks.** `DETACH` without `CONCURRENTLY` takes an exclusive lock on the parent table, and while it waits behind a long query, everything after it waits too. Set `lock_timeout`.

> Source correction: the lesson retires old logs with the plain, blocking `DETACH`. It also says that a closed partition needs only one backup. That holds for per-table dumps; a physical base backup copies every partition each time.

## Hot shards

First tell them apart, because the fixes differ:

| Type | Test | Fix |
|---|---|---|
| **Skewed placement**: several warm buckets on one node | Heat spread over many keys | Move buckets |
| **Hot tenant** | One tenant, many keys below it | Dedicated shard, or sub-shard the tenant |
| **Hot key** | One key | Salt, aggregate, cache, or limit; moving cannot help |
| **Hot tail** | Newest range | Hash prefix, or change the key |

**Salting a write-hot key** (a counter, a celebrity's events): write to `key#0..key#k-1` at random; read all k and combine. Choose k = ceil(peak writes ÷ limit per partition). At 25,000 writes/s with a safe 1,000 per partition, k = 25, and each read costs 25 lookups, so cache the sum. Keep k in the directory per key; salting every key wastes reads.

**Read-hot key**: replicate it, not split it. A short local cache (1 s) on 200 app servers turns any request rate into at most about 200 reads/s. Merge concurrent misses into one.

**Large fan-out writes** (celebrity posts): change the model to fan-out on read for the top accounts.

**Noisy tenant**: per-tenant quotas at the router, queue isolation, then move. Moving copies data off a machine that is already struggling, so throttle and copy from a follower.

**Case: adaptive limits in the pooler.** Cloudflare ([retold in January 2024](https://newsletter.systemdesign.one/p/postgresql-scalability)) keeps service metadata of many tenants on 15 Postgres clusters, over a hundred servers with replicas. One global throttle value does not fit tenants with different workloads, and throttling by hand is too slow. Two mechanisms sit in PgBouncer, before a query reaches the database, because afterwards it is hard to contain:
- **A pool limit per tenant that finds its own size**, after the TCP Vegas idea: sample the tenant's transaction round-trip time, grow its pool while latency stays flat, stop when it rises.
- **A queue ordered by past cost**, at peak only: tenants with expensive queries wait longer and most others get faster. Off-peak it is disabled, so nobody waits for no reason.

It also absorbs the connection burst of a redeployed application. The limits: latency is a proxy signal, so a lock wait or slow disk shrinks the pool of a tenant that did nothing wrong. Set a floor per tenant and always alert on a pool held at the floor. Simple static pools are enough until tenants number in the dozens.

> Source correction: the article's title sets 55 million HTTP requests/s beside 15 clusters. Its own text says Postgres holds *metadata* for services, so that rate is not a database rate. Do not size a cluster from it.

DynamoDB limits to remember (check current docs): 3,000 read units and 1,000 write units per partition. It splits for heat automatically, but cannot split one item, and a sequentially rising sort key defeats it.

Detection: per-shard p99 and CPU as max ÷ median (alert above 2), top keys sampled at the router with a heavy-hitter sketch, and lock waits.

**Time index on a hash-partitioned store.** Uber's ledger index ([2024](https://www.uber.com/en-IN/blog/how-ledgerstore-supports-trillions-of-indexes)) must read "everything between 10:00 and 10:10" while writes cluster at now. On DynamoDB, even a one-second partition would meet the 1,000 write units limit at 1,000 trips/s. They wrote to a buffer table spread over M hash buckets, then moved entries in batches to a permanent table partitioned by 10-minute slots: write-friendly first, read-friendly later. It worked, but a buffer table not created in time stopped writes and caused incidents. On their own store, where the shard count is fixed, one table keyed by the full timestamp was enough: writes scatter by hash, and a read scans the time prefix on every shard and merges. That design is bounded only because the shard count never grows; on a store that keeps adding partitions, the fan-out grows too.

### Placement as a platform
Services with in-memory state have the same problem. Facebook's [Shard Manager](https://engineering.fb.com/production-engineering/scaling-services-with-shard-manager/) (2020: tens of millions of shards, hundreds of thousands of servers, hundreds of applications) is worth copying in parts even at small scale:
- **Two calls** cover most services: `add_shard(id)` and `drop_shard(id)`. A move is drop on the old server, wait, then add on the new. That guarantees at most one primary, at the price of a short gap; user-facing services need a handover protocol instead.
- **Replica count per shard** goes up and down with load per replica, which helps read-hot shards that moving cannot.
- **Rebuild is delayed and rate limited** after a failure. Copying at once for a server that is only rebooting, or for a whole failed rack, overloads the survivors.
- **Planned maintenance is negotiated**: a restart waits if it would take the last healthy replica, or break a majority.
- **The control plane is off the request path.** Clients get the map from service discovery, so if the scheduler is down, traffic continues on the old placement.

67% of its applications by count, but only 17% by servers, had a single primary and kept their state elsewhere. That simple model is the usual starting point.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| One shard at 100%, others idle | Hot key or tenant | Table above |
| Latency of everything rises when one shard slows | Shared pool or threads wait on it | Pool and timeout per shard; partial results |
| Rows "vanish" | Written with a stale map | Ownership check on the shard, map version in the request |
| Uneven disk | Big tenants, or shards added without moving data | Size-aware balancer |
| Schema differs per shard | DDL failed half-way | Expand/contract migrations, per-shard version table, resumable runner |
| Restored shard disagrees with others | Backups taken at different moments | Accept and reconcile, or coordinated restore points |

Case studies: sharding at [Pinterest](https://medium.com/@Pinterest_Engineering/sharding-pinterest-how-we-scaled-our-mysql-fleet-3f341e96ca6f), [Quora](https://www.quora.com/q/quoraengineering/MySQL-sharding-at-Quora) and [Uber Schemaless](https://eng.uber.com/schemaless-rewrite/); introduction in [How Sharding Works](https://medium.com/@jeeyoungk/how-sharding-works-b4dec46b3f6).

**Source corrections.** Hash *collisions* are not a concern in shard placement, since many keys sharing a bucket is the point; uniformity is. And horizontal partitioning is not tied to value ranges: hash, list and directory rules are equally horizontal. HighScalability's [2009 introduction](http://highscalability.com/blog/2009/8/6/an-unorthodox-approach-to-database-design-the-coming-of-the.html), built on Flickr's design (groups of 500,000 users per shard, a lookup service so users can be moved, shards kept near 50% load so a node can be serviced), presents sharding as a replacement for replication. It replaces replicas as a *write* remedy only; each shard still needs its own copies, as the same article says a few lines earlier.
