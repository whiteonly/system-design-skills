# Choosing a database

Contents: What a DBMS provides · The models · SQL vs NoSQL · Selection procedure · Sizing · PostgreSQL as the default · Relational engines compared · Open-source landscape · Managed cloud equivalents · Serverless · Polyglot persistence · Changing databases · Failure modes · Cases

## What a DBMS provides

A database is the data plus its structure; the DBMS is the software that owns it. Judge products by what they do at each layer, because marketing categories blur:

| Layer | Question to ask |
|---|---|
| Data model and schema | Enforced on write, optional, or left to readers? |
| Query language and planner | Can it answer a question nobody planned for? |
| Access methods | Which secondary indexes, and are they consistent with the base data? |
| Transactions | Scope: one key, one partition, or anything? Which isolation level by default? |
| Storage engine | In-place B-tree, LSM, column files, memory? |
| Distribution | Who picks the shard, who handles failover? |
| Administration | Backup, point-in-time restore, online schema change, upgrades, access control, audit |

Recurring difficulties at scale, and where each lands: data volume (engine, retention, tiering), demand spikes (pooling, replicas, serverless), security (sd-security-identity), operating effort (managed service), growth limits (sd-data-scaling), and residency or sovereignty, which can overrule everything else because it fixes the region and sometimes the vendor.

## The models

| Model | Shape | Strength | Weakness |
|---|---|---|---|
| Flat | One table or file | Trivial | Redundancy, no relationships |
| Hierarchical | Tree, one parent per record | Fast parent-to-child access; survives in IMS, LDAP, XML/JSON documents | Many-to-many needs duplication |
| Network | Records linked in a graph, traversed by code | Many-to-many | Program depends on the physical path; the problem Codd set out to remove in 1970 |
| Relational | Sets of rows, joined by value | Declarative queries independent of storage | Impedance mismatch with nested objects; sharding is extra work |
| Star / snowflake | Relational specialised for analysis | Simple aggregate queries | Not for transactions; see [olap-columnar.md](olap-columnar.md) |
| Key-value | Map from key to opaque value | Predictable cost per operation | Only the key is queryable |
| Document | Key to nested value the engine understands | One read returns the aggregate | Cross-document relationships |
| Wide-column | Partition key, then sorted rows with sparse columns | Huge write volume, range reads within a partition | One table per query |
| Graph | Nodes and edges, both with properties | Variable-depth traversal | Hard to partition |
| Time-series | (series, timestamp) to value | Compression, windows, expiry | Updates, high cardinality |

Document databases repeat the hierarchical trade-off, and graph databases repeat the network one with a declarative language on top. That history predicts where each will hurt.

A newer survey ([September 2026](https://newsletter.systemdesign.one/p/types-of-databases-and-when-to-use-them), free part only) counts sixteen types by adding geospatial, vector, search, in-memory, distributed SQL, embedded, columnar, lakehouse, object storage and ledger. Those labels mix three different things, so ask which one is meant:

- **A data model**: the rows of the table above.
- **An index or access method**: geospatial, vector and text search. Often an extension of a store you already run.
- **An architecture or guarantee**: in-memory, embedded, distributed SQL, columnar and lakehouse say where and how the data is kept; ledger says that history cannot be rewritten. Most can carry several models.

> Source corrections: the survey says that in a graph database depth stops mattering. Following one edge is cheap, but the number of edges followed still multiplies with each hop: at 100 neighbours per node, three hops touch up to a million. It also warns that adding a column can lock a large table during the change; for a nullable column, or one with a constant default, current PostgreSQL and MySQL only change metadata, and the danger is the [lock queue](connections-migrations.md#schema-changes-without-downtime).

> Source correction: a [2015 history of SQL and NoSQL](https://blog.grio.com/2015/11/sql-nosql-a-brief-history.html) says wide-column stores keep each column in its own file. That describes a columnar warehouse. Cassandra, HBase and Bigtable store rows sorted by key, separated at most by column *family*; see [wide-column.md](wide-column.md).

## SQL vs NoSQL

"NoSQL" is a group of unrelated designs that gave up something relational to gain something else. Compare the properties, not the labels.

| Axis | Typical relational | Typical NoSQL | What is true now |
|---|---|---|---|
| Schema | Enforced on write, changed by migration | Enforced by readers | Postgres `jsonb` is flexible; MongoDB has schema validation |
| Query | Joins, aggregates, ad hoc | By key or per-collection | The real divider: do you know the queries in advance? |
| Scale-out | Add-on (Vitess, Citus) or built in (CockroachDB, Spanner, TiDB, YugabyteDB) | Built in | Cost is cross-shard work, whichever label is used |
| Transactions | Any rows | Often one item or partition | MongoDB (4.0+) and DynamoDB (2018+) have multi-item transactions with size and cost limits |
| Consistency | Strong on the primary | Often tunable or eventual | Read replicas make SQL eventually consistent too |

BASE (basically available, soft state, eventually consistent) describes a preference for availability. It is not a property of every NoSQL product: HBase and Bigtable are strongly consistent per row. See sd-consistency-transactions.

**Reasons that justify leaving SQL**
- Sustained writes beyond one primary, where the data partitions cleanly by one key.
- Predictable single-digit-millisecond access by key at any size, with few patterns.
- Always writable in several regions, with conflicts that are tolerable or mergeable.
- Data whose natural unit is one large nested aggregate read and written whole.

**Reasons that do not**
- "JSON payloads", "it is faster", "joins are slow". Indexed joins returning a page of results take around a millisecond or less when cached.
- "Schema changes are hard". They are manageable: [connections-migrations.md](connections-migrations.md).
- "We do not know the schema yet". It moves fast for a few months and then settles. A Salesforce team that chose MongoDB for this reason later found the benefit smaller than expected ([case below](#cases)).
- "We would only have to start writing the new field". That is half the change, although a 2026 [SQL and NoSQL comparison](https://algomaster.io/learn/system-design/sql-vs-nosql) lists it as the whole of it. Every reader must also handle the documents written before, or somebody backfills them.
- "We will have to denormalize one day, so start now". A widely copied [scalability tutorial](https://web.archive.org/web/20220602114024/https://www.lecloud.net/post/7994751381/scalability-for-dummies-part-2-database) says to drop joins from day one because migrating a large dataset late is painful. The pain is real; the conclusion is not, since most systems never outgrow one primary, and the same tutorial admits you will need a cache on either path. Buy the option cheaply instead: a tenant or owner ID in every key, and data access behind one interface.

**One company, two right answers.** The comparison linked above sets payments beside chat. Payments tie several rows together and attract reports nobody planned: relational. Chat has one dominant query (the newest messages of a conversation), a high append rate and rows that hardly change: wide-column. Turn that into a test. Is the main query fixed, is the data mostly appended, and does one key split it cleanly? Three yeses make a key-designed store reasonable once the rate demands it. One no is a reason to stay with SQL.

> Source correction: its chat table uses conversation and send time as the whole primary key. That loses messages and lets partitions grow for ever; the repair is in [wide-column.md](wide-column.md), under the message table.

Good fits often quoted for NoSQL are clickstream ingest, leaderboards, carts and sessions, hot lookup tables. Each also runs well on Postgres or Redis at moderate volume, so let the rate decide.

> Source correction: some of the source texts say every SQL row must have a value for each column, and that NoSQL stores in general lack ACID. Columns can be nullable, and several NoSQL stores now support ACID transactions across items.
>
> The often-cited [SitePoint comparison](https://www.sitepoint.com/sql-vs-nosql-differences/) (2015, page updated 2024) still states that document stores have no join and no multi-document transaction. MongoDB gained `$lookup` in 3.2 and multi-document transactions in 4.0. Its better advice has lasted: requirements should pick the database, not the language or a stack acronym, and skipping design because the store allows it only postpones the problem.

## Selection procedure

Ask in this order and stop at the first firm answer.

1. **Is this the system of record or a derived copy?** Derived copies (search, cache, analytics) can use a specialised store because they can be rebuilt.
2. **Do you scan and aggregate, or look up and update?** Mostly scans: OLAP. Mixed: OLTP store plus replica, CDC, or an HTAP system.
3. **Do invariants cross entities?** Yes: relational, or distributed SQL if too big.
4. **Is the access pattern list short, closed and keyed?** Yes and very high rate: KV or wide-column.
5. **Is traversal depth unbounded?** Yes: graph.
6. **Is the key effectively (thing, time) with expiry?** Time-series.
7. **Is the lookup by content?** Text relevance: search engine. Similarity: vector index. Location: geospatial index, usually PostGIS first.
8. **What does the team already run well?** This breaks ties, and it should beat a small technical advantage.

iQIYI publishes such trees for its own fleet, which mixes MySQL, TiDB, Redis, Couchbase, TiKV, a graph store and Hive/Impala ([guide](https://github.com/ByteByteGoHq/system-design-101/blob/main/data/guides/iqiyi-database-selection-trees.md)). The useful idea is to write *one* tree for your organisation and support only its leaves, so that teams choose among a few well-run stores. Note that TokuDB, which appears there, has since been abandoned; MyRocks fills the same role.

Score finalists against: fit to each access pattern, invariants, p99 at expected size, recovery point and time, cost at 1× and 10×, operating skill, exit cost. Then run a benchmark with your own row shapes, skew and data larger than RAM. Uniform keys on cached data flatter every product.

eBay's 2017 practice has the same shape ([MongoDB's report](https://www.mongodb.com/blog/post/ebay-building-mission-critical-multi-data-center-applications-with-mongodb), a vendor source): five approved databases, and a DBA team that compares the non-relational ones on availability, consistency, durability, recoverability, scalability and performance.

**Aggregate test.** Key-value, document and wide-column stores all store *aggregates*: a unit read, written and placed on a machine as one. They suit work that stays inside one aggregate, and make questions across aggregates awkward. If you cannot name the aggregate, or different features need different ones, choose relational. [Sadalage's 2014 overview](https://www.thoughtworks.com/insights/blog/nosql-databases-overview) explains this, and also advises hiding storage behind a service so that it can be replaced.

> Source correction: the same overview lists DynamoDB both as key-value and as column-family. It is a key-value and document store. Its remark that relational databases were not built for clusters predates today's distributed SQL.

## Sizing

Worked example: 200 M orders, 400 B average row, three indexes at about 30 B an entry.

- Heap: 200 M × 400 B = 80 GB. Indexes: 200 M × 3 × 30 B = 18 GB. Total 98 GB; plan for about 130 GB with bloat and free space.
- Hot set: if 5% of orders get most traffic, 4 GB of heap plus the upper index levels. A 64 GB server is comfortable.
- Rate: 200 M orders over a year is 6.3/s on average. At a 20× peak, 127/s. One small primary is enough.

Rough single-node limits for planning (measure your own): tens of thousands of simple indexed reads per second per server when cached, thousands to low tens of thousands of small durable transactions per second. Operational pain (restore time, vacuum, index builds, migrations) usually arrives at a few TB per node, before throughput runs out.

Restore time matters: 5 TB at 250 MB/s is 20,000 s, or 5.6 hours. If that breaks your recovery objective, size matters more than speed.

## PostgreSQL as the default

One engine with extensions covers many needs, which removes synchronisation between stores.

| Need | In Postgres | Moves out when |
|---|---|---|
| Documents | `jsonb` + GIN | Large documents updated in small ways constantly (whole value rewritten) |
| Queue | `FOR UPDATE SKIP LOCKED` | Thousands of jobs/s, fan-out, replay |
| Full-text | `tsvector`, `pg_trgm`, or BM25 extensions such as ParadeDB | Relevance tuning, facets, large corpora |
| Vectors | pgvector (HNSW, IVFFlat) | Index no longer fits RAM, or heavy filtered search |
| Time-series | Native partitions, BRIN, TimescaleDB | Metrics with millions of active series |
| Geospatial | PostGIS | Rarely; it is a leading implementation |
| Analytics | Replica, column-store extensions, DuckDB-based extensions | Scans over billions of rows with concurrency |
| Scale-out | Citus, partitioning | See sd-data-scaling |
| Other sources | Foreign data wrappers | Joins that cannot be pushed down |
| Graph | Recursive CTE, Apache AGE | Deep traversals as the core workload |

The price: these workloads share one buffer pool, WAL and vacuum. A job queue's churn hurts the orders table. Extensions are also not all available on managed services, and extension projects come and go, so check maintenance status.

> Source corrections: PostgreSQL is a row store, not an HTAP architecture; heavy analytics needs an extension or a second engine. PipelineDB is discontinued. DuckDB is an independent engine, not a Postgres derivative, and CockroachDB is a separate implementation that speaks the Postgres protocol. EdgeDB (renamed Gel) is a graph-relational layer on Postgres, not a graph-traversal database.

## Relational engines compared

| | PostgreSQL | MySQL (InnoDB) |
|---|---|---|
| Table layout | Heap; all indexes point to tuple location | Clustered on primary key; secondary indexes hold the PK |
| Update | New tuple version, vacuum later | In place, old version in undo log |
| Consequence | Updates may touch every index unless HOT applies | Wide or random PK inflates everything |
| Connections | One process each; needs a pooler | One thread each; tolerates more |
| Default isolation | Read committed | Repeatable read |
| Strength | Types, extensions, planner, transactional DDL | Mature sharding tools (Vitess), replication options, simple reads |

SQLite is right for embedded, edge and single-writer applications. MariaDB diverged from MySQL; do not assume they are interchangeable. Aurora keeps the MySQL/Postgres front end and replaces storage with a replicated log-structured service.

### Uber's 2016 case, and what has changed

[Uber's article](https://www.uber.com/en-NL/blog/postgres-to-mysql-migration/) (July 2016) is the best-known argument built on the layout difference. It is contested. It reports experience with Postgres 9.2, already several releases old at the time, and the destination was mostly Schemaless, Uber's own sharding layer on MySQL, rather than MySQL used as a general relational database. The right-hand column is recalled general knowledge, not from the article; verify it for your version.

| Claim in the article | Counterpoint (recalled) |
|---|---|
| Every index points at the physical row, so changing one indexed field on a table with 12 indexes writes to all 12 | Holds when an indexed column changes or the page is full. Otherwise a HOT update (since 8.3, not mentioned in the article) writes no index. Version 14 also cleans up duplicate entries caused by updates before splitting pages. InnoDB pays on reads: a secondary lookup descends two trees, which the article concedes |
| Those physical writes all go into the WAL, flooding a cross-country link and the archive | Still physical and still larger than a row-level log. `wal_compression` and, from version 10, built-in logical replication reduce it |
| Replicas pause replay or cancel queries when a long read conflicts | Still a real trade-off. `hot_standby_feedback` stops the cancellations and moves the cost to the primary as bloat |
| A 9.2 replication bug left some replicas returning both old and new versions of a row | Fixed long ago, as the article says. Logical replication fails differently: skipped or repeated changes make replicas drift quietly |
| Major upgrades took many hours, so they stayed on 9.2 | `pg_upgrade --link` takes minutes, and logical replication now allows an upgrade with seconds of downtime |
| Trouble past a few hundred active connections, against about 10,000 on MySQL | Still one process per connection; version 14 made many idle connections cheaper. A pooler remains the answer, and Uber used one successfully |
| The biggest replicas had 768 GB of RAM but only about 25 GB inside Postgres, so reads paid for system calls | Partly configuration. `pread` replaced seek-plus-read in later versions |

What survives: a table with many indexes, constant updates to indexed columns, and replicas across a slow link is a poor fit for Postgres. Measure before deciding: the HOT ratio (`n_tup_hot_upd / n_tup_upd`), WAL bytes per transaction, and replay lag. Dropping unused indexes and lowering `fillfactor` is far cheaper than changing engines. Markus Winand's reply, "On Uber's Choice of Databases", argues that the workload was key-value access, where most relational features go unused (recalled, not opened).

## Open-source landscape

Widely deployed: MySQL, PostgreSQL, MariaDB, SQLite (relational); CockroachDB (distributed SQL); Redis (in-memory structures); MongoDB, Couchbase (document); Cassandra (wide-column); Neo4j (graph).

Check the licence, not the reputation. MongoDB (SSPL), CockroachDB and Couchbase (source-available terms) restrict offering the product as a service or need a paid licence in some cases. Redis left BSD in 2024, prompting the Valkey fork, then added AGPL as an option in 2025. Verify the current terms.

## Managed cloud equivalents

| Category | AWS | Google Cloud | Azure | Open or self-run |
|---|---|---|---|---|
| Relational | RDS, Aurora | Cloud SQL, AlloyDB | Azure SQL, Database for PostgreSQL/MySQL | PostgreSQL, MySQL |
| Distributed SQL | Aurora DSQL | Spanner | Cosmos DB for PostgreSQL (check status) | CockroachDB, YugabyteDB, TiDB |
| Key-value | DynamoDB | Bigtable, Firestore | Cosmos DB | ScyllaDB, FoundationDB |
| In-memory | ElastiCache, MemoryDB | Memorystore | Managed Redis | Redis, Valkey, Memcached |
| Document | DocumentDB | Firestore | Cosmos DB | MongoDB, Couchbase |
| Wide-column | Keyspaces | Bigtable | Managed Cassandra | Cassandra, HBase |
| Graph | Neptune | Spanner Graph | Cosmos DB Gremlin | Neo4j, JanusGraph |
| Time-series | Timestream (check availability) | Bigtable, BigQuery | Data Explorer | InfluxDB, TimescaleDB |
| Warehouse | Redshift | BigQuery | Fabric / Synapse | ClickHouse, Trino, Druid |

"Compatible" means API-compatible for a subset. DocumentDB is not MongoDB and Keyspaces is not Cassandra: test your features, drivers and error handling. Product line-ups change yearly; confirm before recommending.

## Serverless

The common mechanism is separation of compute from storage: pages or log live in a shared replicated service, so compute can grow, shrink or stop without moving data. Two billing shapes exist: capacity that autoscales (Aurora Serverless v2, Neon, Azure SQL serverless) and pure per-request (DynamoDB on-demand).

Use it for spiky, intermittent or unknown load and for many small tenant databases. Prefer provisioned for steady load: if serverless capacity costs *k* times provisioned per unit, it wins only when average utilisation is below 1/*k*. At *k* = 2 the break-even is 50%.

Watch for: resume delay from zero (seconds, not milliseconds), a cold buffer cache after scaling, `max_connections` tied to the capacity range, and no hard cost ceiling unless you set a maximum. An open pool or a health-check query can keep an instance from ever pausing.

> Source correction: Aurora Serverless does not scale by spreading load over more databases in milliseconds. Version 2 resizes an instance's capacity in place, in fractions of a capacity unit; growth speed depends on current size. Replicas are separate.

## Polyglot persistence

Each added store brings a synchronisation path, a backup scheme, an upgrade cycle, an access model and an on-call skill. Rules that keep it sane:

- One owner of truth per fact. Everything else is derived and rebuildable.
- Feed derived stores from a log (CDC or outbox), never by writing twice from the application. Two writes can half-fail and reorder.
- Measure lag, and have a tested rebuild procedure with a known duration.

**A shop, store by store.** This [2026 tour of database types](https://algomaster.io/learn/system-design/database-types) splits an online shop into orders, sessions, search and metrics, and advises starting with one relational database. What it leaves open is when each split is due and what a loss costs:

| Store beside PostgreSQL | Derived? | Add it when | If it is lost |
|---|---|---|---|
| Redis for sessions | No | Session lookups are among the top statements by total time | Users sign in again. Carts are different: a lost cart is a lost sale, so keep them in the database or accept that risk in writing |
| Search engine | Yes | Ranking, typo tolerance or facets are product requirements | Rebuild from the catalogue; know how long that takes |
| Vector index | Yes | The index no longer fits in memory beside the orders | Re-embedding costs money and hours, so keep the vectors in cheap storage |
| Time-series store | No | Metric writes compete with orders for log and cache | Dashboards lose history; no order is affected |

## Changing databases

1. Put data access behind an interface; log real queries.
2. Backfill a snapshot, then stream changes from its log position.
3. Shadow-read both, compare, and drive mismatches to zero.
4. Move reads by percentage, then writes, keeping reverse replication so you can go back.
5. Keep the old store for one full business cycle.

The mechanics are in [connections-migrations.md](connections-migrations.md#moving-data-between-systems).

## Failure modes

| Symptom | Likely cause | Response |
|---|---|---|
| Every new feature needs a new table or index in the KV store | Access patterns were not closed | Move that domain to SQL, keep KV for the hot path |
| Consistency bugs between two stores | Dual writes | Outbox/CDC and reconciliation |
| Cost grows faster than traffic | Per-request pricing with large items, scans or extra indexes | Item size and index audit |
| Cluster of 3 nodes holding 50 GB | Chosen for imagined scale | Consolidate |
| Nobody can upgrade it | No operating skill | Managed service or supported store |

## Cases

**Salesforce (Twin Prime team): MongoDB to Redshift.** [Undated page](https://engineering.salesforce.com/sql-or-nosql-9eaf1d92545b). They stored JSON-like event logs as they arrived and assumed one store could serve debugging, dashboards and archive. Group-by queries slowed as data grew, and a home-made layer of daily and monthly summaries satisfied nobody. Only then did they benchmark: 100 million four-column rows, grouped and averaged, target under one second. MongoDB took over 100 s, Elasticsearch was about 20× faster and still too slow, and a columnar SQL store met it. Three lessons: benchmark *your* query before choosing, not after; a workload that aggregates needs a column store whichever label it carries; and standard SQL is an exit strategy, because their tools did not need rewriting for the final move. It does not show MongoDB is bad at document lookups; that was never the bottleneck.

**Wix: MySQL as a key-value store.** [Undated page](https://www.wix.engineering/post/scaling-to-100m-mysql-is-a-better-nosql). It resolves a URL to a site: about 100 M rows in a 10 GB routes table and 100 M in a 200 GB sites table, active in three data centres, 1.0-1.5 ms average reads. Unqueried fields are folded into one text column, and one round trip does a unique-index lookup plus a primary-key lookup. The stated load is around 200,000 requests a *minute*, or 3,300/s, which is comfortable for one server. So it proves that keyed reads are cheap in MySQL, not that MySQL outruns a dedicated store. Its modelling rules are assessed in [relational-modelling.md](relational-modelling.md#denormalization).

**Twitch: Postgres at the centre, other stores at the edge.** [October 2016](https://blog.twitch.tv/en/2016/10/11/how-twitch-uses-postgresql-c34aa9e56f58). About 125 OLTP database hosts, roughly 94% of them Postgres; the original central cluster averaged over 300,000 transactions/s in aggregate, reads spread over replicas. Redis, DynamoDB (heavy writes), S3 and Redshift each had one stated job. How they protected that cluster is in [connections-migrations.md](connections-migrations.md#isolating-clients-from-each-other).

Taken together, no engine wins. The teams that did well matched the store to the query shape and kept the number of stores small.

Not opened, so read before quoting: [MySQL at Pinterest](https://medium.com/@Pinterest_Engineering/learn-to-stop-using-shiny-new-things-and-love-mysql-3e1613c2ce14), [HBase to MyRocks at Quora](https://quoraengineering.quora.com/Migration-from-HBase-to-MyRocks-at-Quora), and the [NoSQL survey and decision guidance](https://medium.baqend.com/nosql-databases-a-survey-and-decision-guidance-ea7823a822d).
