---
name: sd-databases
description: "Choose, model and tune databases: SQL vs NoSQL, schemas, indexes, slow queries, storage engines, DynamoDB, Cassandra, MongoDB, graph, time-series and OLAP stores, pooling, migrations. Use for 'which database should I use', 'this query is slow', 'too many connections', 'how do I add this column without downtime' or partition key design. For replicas and sharding use sd-data-scaling; for isolation and locking, sd-consistency-transactions; for full-text search and warehouses, sd-search-geo-bigdata."
---

# Databases

Covers what a single database (or one table in a distributed one) does with your data: the model, the access paths, the engine underneath, and how to change it safely.

## How to work a problem here

1. **Write the access patterns before naming a product.** For each: the filter, sort, result size, rate (average and peak), latency target, and staleness allowed. A database choice made without this list is a guess. If the user has not given it, propose plausible patterns, label them as assumptions, and continue.
2. **Do the arithmetic.** Rows × row size × index overhead × retention, plus peak reads and writes per second. The main question is whether the *working set* fits in RAM and whether the *write rate* fits one primary. Most systems turn out to fit one well-run relational server.
3. **List the invariants.** Uniqueness, foreign keys, "balance never negative", changes that must commit together. Every invariant that spans items pushes toward a relational store; moving it into application code is a permanent cost.
4. **Ask how well the queries are known.** Unknown or changing queries favour SQL. Fixed, few, high-volume queries make a key-designed store viable.
5. **Pick the default, then try to break it.** Start from PostgreSQL or MySQL and name the measured limit that rules it out. "It might need to scale" is not a limit; "120k durable writes/s of 1 KB, growing 10 TB a month" is.
6. **Design keys and indexes from the access patterns**, then check each write against them: how many index entries, partitions and pages does one write touch?
7. **Plan the operations.** Migration path, backup and restore time, connection count, version upgrades, who is on call for it.

For a *performance* problem, go the other way round: find the top queries by total time, read the actual plan, compare estimated with actual rows, and only then change an index, the query, or the schema. Adding hardware, caches or shards first hides the cause.

## Decision guide

### Which store

| Dominant need | Start with | Switch when |
|---|---|---|
| Business entities, joins, invariants, evolving queries | PostgreSQL / MySQL | One primary cannot absorb writes after tuning: distributed SQL or sharding (sd-data-scaling) |
| Lookup by key at very high rate, few known patterns | DynamoDB; Redis if loss is tolerable | Patterns start multiplying, or ad hoc filters appear: back to SQL |
| Append-heavy, partitioned by entity, always-on across regions | Cassandra / ScyllaDB | Data is under about 1 TB or the team cannot run it: SQL or managed KV |
| Ordered key ranges, petabytes, strong per-row consistency | Bigtable / HBase | No Hadoop or GCP footprint: consider the row above |
| Self-contained nested aggregates, varied shape | MongoDB, or Postgres `jsonb` | Aggregates reference each other heavily: relational |
| Variable-depth traversal *is* the product | Neo4j / Neptune | Depth is fixed at 1-2 hops: an indexed edge table is simpler |
| Metrics: many series, time-window aggregates | Prometheus-family, InfluxDB, TimescaleDB | You need joins with business data: TimescaleDB; high cardinality events: ClickHouse |
| Scans and aggregates over billions of rows | ClickHouse, Druid, Redshift, BigQuery, DuckDB | Under ~100 GB and few users: Postgres replica or DuckDB |
| Text relevance, vectors at scale | Search engine beside the system of record | Small corpora: Postgres `tsvector` / pgvector |

Details, costs and edge conditions: [choosing-a-database.md](references/choosing-a-database.md).

### Which index

- Equality or range on a scalar: B-tree. Composite order: **equality columns, then sort columns, then other range columns.**
- Query touches a small constant slice (`status = 'pending'`): partial index.
- Many values per row (arrays, JSON, text): inverted (GIN).
- Huge append-only table in time order: BRIN or a sparse primary index.
- Query reads a few columns very often: covering index (`INCLUDE`).
- Predicate matches more than a few percent of the table: probably no index will help; reduce the work instead (summary table, column store).

### Which engine

B-tree for read-heavy and transactional work with predictable latency. LSM for sustained write rates, high compression, or data larger than RAM on flash. Budget LSM compaction as a permanent background load, not an occasional job.

### Normalize or not

Normalize the system of record to 3NF/BCNF. Denormalize one read path at a time, when you have a measured slow query *and* can say which mechanism repairs the copy when it drifts. In key-designed stores the choice is reversed: duplication is the starting point, and the same repair question still applies.

## Reference map

| File | Read it when |
|---|---|
| [choosing-a-database.md](references/choosing-a-database.md) | Selecting a store, SQL vs NoSQL, "just use Postgres", managed/serverless options, sizing, changing databases |
| [relational-modelling.md](references/relational-modelling.md) | Schema design, keys, normal forms, denormalization, materialized views, data types, CQRS-style derived data |
| [indexing.md](references/indexing.md) | Choosing, ordering, sizing or removing indexes; why an index is ignored |
| [query-tuning.md](references/query-tuning.md) | Slow SQL, reading EXPLAIN, joins, N+1, pagination, statistics |
| [storage-engines.md](references/storage-engines.md) | WAL, B-tree vs LSM, compaction, MVCC, vacuum, buffer pool, amplification |
| [key-value-dynamodb.md](references/key-value-dynamodb.md) | Key-value modelling, DynamoDB single-table design, capacity, hot keys |
| [wide-column.md](references/wide-column.md) | Cassandra/ScyllaDB partition design, tombstones, HBase and Bigtable row keys, fleet operations, migration |
| [document-multimodel.md](references/document-multimodel.md) | MongoDB modelling, embed vs reference, `jsonb`, multi-model stores |
| [graph.md](references/graph.md) | Relationship-heavy data, traversals, supernodes, social graph storage |
| [time-series.md](references/time-series.md) | Metrics, sensor and event data, cardinality, compression, retention |
| [olap-columnar.md](references/olap-columnar.md) | OLTP vs OLAP, star/snowflake schema, column stores, Druid, Redshift, Presto/Trino |
| [connections-migrations.md](references/connections-migrations.md) | Pool sizing, proxies, zero-downtime schema change, backfills, upgrades, replacing a primary, moving data, monitoring |
| [probabilistic-structures.md](references/probabilistic-structures.md) | Bloom, quotient and cuckoo filters, HyperLogLog, count-min, quantile sketches, Merkle trees |
| [sources.md](references/sources.md) | Links to papers, docs and company write-ups on all of the above |

Typical pairs: "slow query" needs query-tuning and indexing. "Design the DynamoDB table" needs key-value-dynamodb and, if the choice is still open, choosing-a-database. "Writes are slow or disk is full" needs storage-engines.

## Going deeper

Match the depth to the question, and offer the next level rather than dumping it.

1. **Concept**: the tables above and the opening of each reference file.
2. **Mechanism**: the "how it works" sections; [storage-engines.md](references/storage-engines.md) and [indexing.md](references/indexing.md) underlie nearly every other file.
3. **Implementation and configuration**: SQL, CQL, key layouts and settings in each file.
4. **Production behaviour and failure**: the failure tables (symptom, cause, fix) and monitoring lists.
5. **Papers, source and open problems**: open the originals. Good entry points are the LSM-tree, Bigtable, Dynamo, Cassandra, Gorilla and TAO papers (all in [sources.md](references/sources.md)), the DynamoDB USENIX ATC 2022 paper, the PostgreSQL source `src/backend/access/nbtree/README`, and the RocksDB wiki. Live questions: learned indexes, robust cardinality estimation, disaggregated storage, compaction policies that adapt to workload.

When going past these files, open a primary source and say plainly which statements you checked and which you are recalling. Limits, defaults and prices change by version: verify them in the vendor's current docs before the user commits money or a schema to them. Company cases that carry a year and details in these files come from reading the linked article; where a page gave no date, the text says so. Anything marked "by title only", "not opened" or "recalled", and links given without details, was not read: open it before describing its contents.

## Common mistakes

- **Choosing for a scale nobody has calculated.** 1,000 writes/s of 1 KB is about 86 GB of raw data a day but an easy *rate* for one server; often retention, not throughput, is the real problem.
- **Importing another company's reasons.** Uber left Postgres 9.2 for a sharded key-value layer on MySQL, while Twitch ran its OLTP on Postgres in the same year. Check version, workload and scale before citing either ([the contested claims, one by one](references/choosing-a-database.md#ubers-2016-case-and-what-has-changed)).
- **Reading "flexible schema" as "no schema".** The schema moves into every reader, including the ones handling documents written three years ago.
- **Confusing wide-column with columnar.** Cassandra stores rows grouped by partition and is poor at analytics; Redshift and ClickHouse store columns and are poor at point updates.
- **Treating DynamoDB as the Dynamo paper.** Different replication, consistency and API.
- **An index per column.** The planner rarely combines them well; one composite index in the right order usually beats three single ones, and every index taxes each write.
- **Raising `max_connections` to cure connection errors.** It turns queueing in the pool into contention in the database. Shrink the pools or add a proxy.
- **Running a "fast" ALTER without a lock timeout.** The change is instant, but waiting behind one long query blocks every query that arrives after it.
- **Testing on small data.** Plans flip with table size and statistics. Test on production-like volume and skew.
- **Forgetting long transactions.** One idle transaction stops cleanup of old row versions for the whole Postgres database, or grows InnoDB undo history.
- **Unbounded partitions or arrays.** Any partition key or embedded list without a stated maximum becomes an incident.
- **Counting a replica as a backup.** Replicas copy a bad `DELETE` in milliseconds.

**Version facts.** Statements such as "Postgres 13+" or "MySQL 8.0.13+" are recalled unless a link sits at the claim. Check the release notes for the version in use before relying on one.

## Related skills

- **sd-data-scaling**: replication, read replicas, failover, sharding, federation, consistent hashing, distributed SQL.
- **sd-consistency-transactions**: ACID/BASE, isolation levels, locking, CAP, distributed transactions.
- **sd-caching**: cache-aside, invalidation, Redis as a cache.
- **sd-search-geo-bigdata**: search engines, geospatial indexes, warehouses, batch and stream processing.
- **sd-storage**: disks, object and block storage, file systems.
- **sd-messaging-events**: CDC, outbox, event sourcing plumbing.
- **sd-architecture-microservices**: CQRS and database-per-service as architecture choices.
- **sd-observability**: running metrics systems, dashboards and alerts.
- **sd-interview** and **sd-case-studies**: full designs that use these choices.
