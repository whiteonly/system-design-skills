# Shard routing and cross-shard queries

> Figma, Uber LedgerStore and Box were read from the linked posts in December 2026. Product limits, defaults and other company details are recalled; check current docs before relying on a figure.

## Where routing lives

| | Application library | Proxy / middleware | Database native |
|---|---|---|---|
| Examples | In-house mapper, ShardingSphere-JDBC, framework shards | Vitess VTGate, ShardingSphere-Proxy, custom | Citus, MongoDB, CockroachDB, Spanner, DynamoDB, Cassandra |
| Latency | None added | One hop | Internal hop if the wrong node is asked |
| Cross-shard SQL | You write it | Planner covers much, not all | Best |
| Resharding | You build it | Provided by mature ones | Provided |
| Main cost | Every service and script needs it; drift | Operate another tier | Migration, engine limits, price |

Rule: with an existing MySQL or Postgres estate and many services, choose a proxy or extension. A custom library suits a small number of well-understood queries. For a new system expected to need sharding, start on a native store if its query model fits.

**Limiting SQL on purpose is a valid strategy.** Figma ([2024](https://www.figma.com/blog/how-figmas-databases-team-lived-to-tell-the-scale/)) built a Go proxy between the application and PgBouncer: parse the SQL, find the logical shards, map them to physical databases, rewrite and run. To choose what to support, it ran the planner in shadow on live traffic for each candidate key, stored the plans, and picked a language covering the most common 90% of queries. Point and range queries are all allowed; a join only between tables of the same co-located group and on the shard key. The rest is rewritten by product teams, who got the list from the same shadow data. Atomic cross-shard transactions were left out, so the product must survive a write that succeeds on one shard only. Topology changes reach the proxies in under a second. [Square's Cash post](https://medium.com/square-corner-blog/sharding-cash-10280fa3ef3b) is another case (not opened).

You can use the method without the proxy: log queries, simulate a key, and count the share that would route to one shard before committing to it.

**What a full proxy tier contains: Vitess.** YouTube built it when sharding logic, stale-read handling and connection limits had all ended up in application code ([overview, May 2024](https://newsletter.systemdesign.one/p/vitess-mysql)). The parts are a useful checklist for any design of this kind:

| Part | Job | If it fails |
|---|---|---|
| VTGate, stateless proxy, many copies | Speaks the MySQL protocol, picks shards, pools connections, caps concurrent transactions | Others take over |
| VTTablet, sidecar at each MySQL | Protects its server: adds `LIMIT` to unbounded queries, lets identical concurrent reads share one result, runs backups | That one server is out |
| Topology store (etcd, ZooKeeper) | Schemas, sharding scheme, who is leader | VTGate continues on its cached copy; changes stop |
| vtctld, control server | Updates the topology | No admin actions, traffic unaffected |

The split to copy is protection *next to* each database and routing *in front of* all of them: a proxy alone cannot stop a client that bypasses it, and a sidecar alone cannot see other shards.

> Source corrections: the overview says Vitess supports MariaDB; that support has been removed (recalled, check the compatibility page). Its headline of 2.49 billion users says nothing about query rate, since video bytes and most reads never touch MySQL.

Routing rules to insist on:
- **The key travels explicitly** in the request context. A query without it is rejected unless marked as an allowed scatter query. This turns a silent performance bug into a failing test.
- **The map is versioned** and cached at each router. Shards check ownership and answer "moved", and the router refreshes and retries.
- **Map store outage does not stop traffic**: routers keep the last good copy on disk.

Minimal logic:
```python
def locate(key: bytes, m):                 # m: immutable, versioned map
    bucket = xxh64(key) % m.buckets        # fixed forever, e.g. 960
    return m.overrides.get(key) or m.owner[bucket]
```

## Scatter-gather and tail latency

A query without the key goes to all N shards and waits for the slowest. If each shard exceeds its p99 on 1% of calls, the chance that a scatter query is slow is `1 − 0.99^N`:

| N | 16 | 64 | 100 |
|---|---|---|---|
| Hits at least one p99 | 15% | 47% | 63% |

It also spends capacity: 100 scatter queries/s on 64 shards is 6,400 shard queries/s, and adding shards makes it worse, not better. Budget scatter queries to a few percent of volume. Mitigations: per-shard deadlines with partial results, hedged requests to a follower, a cap on concurrent fan-out, and moving the query to a search index or warehouse.

What multiplies is the cost *per shard*: a connection, a parse, an index descent, a wait. A count over all rows reads the same rows in total on 100 shards as on one, and finishes sooner. A lookup that finds one row does about 100 times the work. So first move selective lookups without the key to a global index, and leave rare full scans alone.

## Joins

In order of preference:
1. **Co-locate**: child tables carry the same shard key, so joins stay local.
2. **Reference tables**: small, rarely changed tables (countries, plans) copied to every shard.
3. **Denormalize**: store the few fields needed (`seller_name`) and refresh them by CDC.
4. **Application join**: fetch IDs, then batch by shard. Never one query per row.
5. **Distributed join in the engine** (broadcast the small side or repartition both): for analytics, not for request paths.

Citus:
```sql
SELECT create_distributed_table('users',  'tenant_id');
SELECT create_distributed_table('orders', 'tenant_id', colocate_with => 'users');
SELECT create_reference_table('plans');
SELECT * FROM orders o JOIN users u USING (tenant_id, user_id) WHERE tenant_id = 42; -- one shard
```

## Aggregation, sorting and pagination

| Query | Per shard | Combine |
|---|---|---|
| `COUNT`, `SUM`, `MIN`, `MAX` | Same | Sum / min / max |
| `AVG` | Sum and count | Total sum ÷ total count, never the mean of means |
| `COUNT(DISTINCT)` | HyperLogLog sketch | Merge sketches (approximate), or exact if the column is the shard key |
| Percentile | t-digest or histogram | Merge; percentiles cannot be averaged |
| `GROUP BY x ORDER BY count LIMIT 10` | More than 10 per shard | The local top 10 can miss a global one; over-fetch or use sketches |
| `ORDER BY t LIMIT 20` | Top 20 | k-way merge |

**Offset pagination breaks.** Page at offset 1,000, size 20, on 16 shards: each must return 1,020 rows, so 16,320 are merged to show 20. Use a cursor with a unique tie-breaker:
```sql
SELECT id, created_at FROM posts
WHERE (created_at, id) < ($1, $2) ORDER BY created_at DESC, id DESC LIMIT 20;
```
Now it is 16 × 20 = 320 rows on every page, however deep.

## Secondary indexes

| | Local (by document) | Global (by term) |
|---|---|---|
| Lives | Next to the rows on each shard | Own shards, keyed by the indexed value |
| Write | One shard, in the same transaction | Second shard: transaction or asynchronous |
| Read by indexed value | All shards | One index shard, then the row's shard |
| Seen in | Elasticsearch, Cassandra local indexes, sharded SQL | DynamoDB GSI (async), Spanner (transactional), Vitess lookup vindex |

Choose global for selective, frequent lookups (find a user by email). Choose local when the key is in the query anyway. An async global index can return a row that no longer matches, so re-check the predicate on the row. The index has its own hot spots: an index on `status` puts all `active` rows on one shard.

A global index saves work only if each indexed value leads to *few* shard keys. Quora ([same retelling as in partitioning.md](https://newsletter.systemdesign.one/p/mysql-sharding)) calls it a cross-shard index and names the bad case: a value whose rows sit under many shard keys costs the index lookup and then nearly the full scatter. Check the distribution first: `SELECT count(DISTINCT shard_key) ... GROUP BY indexed_column`.

**A strongly consistent global index without locks: write an intent.** Uber's LedgerStore ([2024](https://www.uber.com/en-IN/blog/how-ledgerstore-supports-trillions-of-indexes)), over 2 trillion index entries for an immutable ledger, works like this:
1. Write the index entry marked *intent*. If this fails, fail the whole insert.
2. Write the record.
3. Mark the entry committed, asynchronously, so the user does not wait.
4. A reader that finds an intent looks up the record: present, use it and commit the entry; absent, delete the entry. No recovery process is needed for correctness.

It is reserved for cases such as finding the card hold of a trip, where a missed entry could charge a customer twice. The price is one more serial write and lower availability, because every index of this kind must accept the write. Payment history, where seconds of delay are fine, uses indexes built in the background from materialized views. Decide per index, not per system. With concurrent readers, step 4 needs care: an intent whose record is *still being written* looks like an orphan. Delete only intents older than the longest possible insert (the post does not discuss this).

New indexes there go through one state machine: create, backfill from cold storage with a rate limit, validate, swap, retire. Validation compares order-independent checksums per time window, which reveals a single missing entry.

## Uniqueness, foreign keys and transactions

- A unique constraint works only within a shard unless it includes the shard key. For a globally unique email, make a table sharded *by email* and claim the row first:
  1. Insert `(email, user_id, state = pending)` into its shard; a duplicate fails here.
  2. Create the user on its own shard.
  3. Mark the claim active. A sweeper releases pending claims after some minutes, checking that the user really does not exist.
- Foreign keys: enforce inside a co-located group; check across shards with periodic reconciliation.
- Transactions: design so that over 95% are on one shard. For the rest: saga or outbox if intermediate states are acceptable, two-phase commit if not. 2PC blocks holding locks when the coordinator dies, so it needs a recoverable coordinator. See `sd-consistency-transactions`.
- There is no consistent snapshot across independent shards. A total computed over them mixes moments. Use an engine with global timestamps, or accept and label it.

## Connections

Direct connection counts explode: 200 app instances × pool of 10 × 32 shards = 64,000 connections, 2,000 on each shard. Each Postgres connection is a process, so put a pooler (PgBouncer, or the proxy) in front of every shard and size active connections near 2-4 × cores. Alternatively route requests so that an app instance serves only some shards (cells).

Give each shard its own pool, timeout and circuit breaker. With one shared worker pool, a single stuck shard absorbs all threads and takes down the traffic of healthy ones.

The same applies to bulk writers. Box's full rebuild of its Solr index ([undated post](https://blog.box.com/blog/solr-improving-performance-batch-indexing/)) used one bounded queue and one client pool per mapper. Whenever a shard paused to flush, its batches filled the queue and every shard waited. With 1% chance of a pause per interval, some shard out of N is paused 1 − 0.99^N of the time, so it got worse as shards were added; on 39 hosts the job crashed after three days. More workers only delayed the problem. A queue and workers **per shard** more than doubled throughput and brought the indexing of almost 50 billion documents under two days. Its limits: memory grows with mappers × shards, and mappers do not tell each other that a shard is slow. Past that point put a durable queue in between, with one consumer per shard.

## Operating many shards

- **DDL**: expand, backfill, contract, with code that works on both schemas, because shards will be on different versions for a while. Do a canary shard first, then limited parallelism.
- **Analytics**: do not run it on shards. Stream them into a warehouse with CDC.
- **Ad hoc access**: give engineers a tool that takes a tenant ID and opens the right shard, read-only.
- **Tests**: run CI with at least 2 shards. With 1, missing keys never show.

## What to monitor

Share of queries by shards touched (1, some, all) per query fingerprint; scatter rate per release; per-shard p99 and errors plus max ÷ median; "moved" retries and map version spread; connections per shard; pending uniqueness claims; schema version per shard; async index delay.

Search engines shard as well; see `sd-search-geo-bigdata`.
