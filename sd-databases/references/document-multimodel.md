# Document and multi-model stores

## The document model

A document store maps an ID to a nested value (BSON or JSON) that the engine can index and query inside. The unit is the **aggregate**: data read and changed together. One read returns it without joins, and one write updates it atomically.

This is a win when the aggregate boundary is stable and a loss when it is not. Test it by asking: "will anyone need the inner things without the outer one?" Order lines, rarely. Comments, soon. In an ordering system the order with its lines is one document, but customer and product stay separate, because each is used without the other ([MSDN, 2011](https://msdn.microsoft.com/en-us/magazine/hh547103.aspx) builds the same example from domain-driven design). References between documents are normal, not a modelling failure.

The cost shows up when someone asks across aggregates: "units sold per product per day" must open every order. Aggregate stores answer that with precomputed views. If such questions keep coming and keep changing, a store that ignores aggregates, that is a relational one, fits better ([Sadalage, 2014](https://www.thoughtworks.com/insights/blog/nosql-databases-overview)).

"Schemaless" means schema-on-read. Every reader must cope with every shape ever written, so enforce what you can:

```javascript
db.createCollection("orders", { validator: { $jsonSchema: {
  bsonType: "object", required: ["customerId", "status", "schemaVersion", "lines"],
  properties: { status: { enum: ["open","paid","shipped"] },
                lines: { bsonType: "array", maxItems: 500 } } } } })
```
Carry a `schemaVersion`, upgrade on read or by backfill, and remove old branches once a count shows none left.

> Source correction: one source recommends document stores for large immutable data. That describes object storage. Document stores suit moderately sized, evolving aggregates (MongoDB caps a document at 16 MB, and good ones are usually a few KB). The 2011 MSDN article advises a relational database whenever consistency matters most, citing CAP. That is dated: MongoDB with majority writes and reads from the primary is consistent, and multi-document transactions exist. Choose on data shape and queries instead.

## Embed or reference

| Embed when | Reference when |
|---|---|
| Child has no life of its own | Child is queried or shared independently |
| Bounded number of children | Unbounded or unknown |
| Read together nearly always | Read separately |
| Changed together | Changed at different rates |
| A snapshot is wanted (price at order time) | The current value is wanted |

Patterns between the extremes:

- **Extended reference**: store the ID plus the two or three fields always displayed.
- **Subset**: the latest 10 reviews embedded, the rest in their own collection.
- **Bucket**: group many small events per document (one sensor, one hour) to cut index entries and overhead.
- **Outlier**: flag the few documents that overflow and handle them separately.
- **Computed**: store totals; update with `$inc`.
- **Attribute**: `specs: [{k, v}]` with an index on `(specs.k, specs.v)` for many optional searchable fields.

Unbounded arrays are the classic failure. Each push rewrites a growing document: 100,000 comments × 200 B = 20 MB, past the limit, after months of slow writes.

## MongoDB in practice

**Engine**: WiredTiger, B-tree files with block compression, journal, MVCC, and a cache of about 50% of (RAM − 1 GB) by default. Updating one field still writes a new version of the whole document, so split hot counters from large bodies.

**Indexes** follow ESR as in [indexing.md](indexing.md#composite-order). Differences: indexing an array field creates one entry per element (multikey) and a compound index may include at most one array; partial and TTL indexes exist; `explain("executionStats")` should show `totalDocsExamined` near `nReturned`.

```javascript
db.orders.createIndex({ customerId: 1, status: 1, createdAt: -1 })
db.orders.find({ customerId: 42, status: "open" }).sort({ createdAt: -1 }).limit(20)
```

**Aggregation**: put `$match` and `$sort` first so they can use indexes, project early, and treat `$lookup` as a nested loop that needs an index on the foreign field. Frequent multi-stage `$lookup` pipelines are evidence for a relational store.

**Consistency**: write concern `majority` is the default from 5.0. `w: 1` can be rolled back at failover. Read concern `majority` avoids reading data that may roll back. Reading from secondaries is stale by the replication lag.

**Transactions**: replica sets from 4.0, sharded from 4.2, 60-second limit by default. They cost more than single-document writes; needing them constantly means the aggregate boundaries are off.

**Sharding**: the shard key decides everything: high cardinality, even frequency, non-monotonic (or hashed), and present in most queries. Resharding is possible from 5.0 but heavy. Queries without it go to all shards. See sd-data-scaling.

**Several datacenters.** eBay's pattern, [reported by MongoDB](https://www.mongodb.com/blog/post/ebay-building-mission-critical-multi-data-center-applications-with-mongodb) in 2017 (vendor source), is one replica set of 7 members over 3 datacenters. Election priorities keep the primary in the first site, and another site takes over only if the first is lost entirely. Majority write concern then makes a write survive a site. Check the arithmetic for your split: majority of 7 is 4, so 3 + 2 + 2 survives the loss of any site, while 4 + 2 + 1 does not. For the read-heavy product catalogue they grew the set to 50 members (MongoDB's maximum, of which 7 can vote; limits recalled, check current docs), and used a sharded cluster for write-heavy loads (recalled; check current docs).

**CouchDB** takes another direction: HTTP API, append-only copy-on-write B-tree, multi-master replication with revision trees, where conflicts are kept for the application. Useful for offline-first sync. Clustering came with [2.0 in 2016](https://blog.couchdb.org/2016/08/01/couchdb-2-0-architecture/), on the Dynamo model:
- The document ID alone decides the shard. Any node coordinates, asks all N copies (default 3) and answers after N/2 + 1. That usually gives a consistent view but does not promise one.
- `q` shards are set when the database is created: 8 by default then (2 in 3.x, from memory). Keep each under about 10 million documents.
- The `_changes` feed can **rewind** when a shard copy is replaced by another, so events repeat. Make consumers idempotent and treat `since` as an opaque string.

**Couchbase** is memory-first KV with SQL++ queries, indexes and cross-datacenter replication. At LinkedIn ([2017](https://engineering.linkedin.com/blog/2017/12/couchbase-ecosystem-at-linkedin)) it was mainly a *cache*, with some counters and a source of truth for internal tools: over 10 M queries/s and 200 clusters counting staging and corporate ones, from 3 to 72 nodes. The post credits the tooling around it: a client wrapper that reports latency and errors, a metrics daemon installed with every node, dashboards and alerts generated when a cluster is created, and one inventory view that flags clusters set up differently. Plan that before the tenth cluster of anything.

**Elasticsearch** holds documents but is a search index, not a system of record.

## Espresso: a document store built on MySQL

LinkedIn's [Espresso](https://engineering.linkedin.com/espresso/introducing-espresso-linkedins-hot-new-distributed-document-store) (2015: about 30 applications, hundreds of TB before replicas, millions of records/s at peak) is a useful blueprint, because it narrows the model until each guarantee is local to one partition:

| Decision | What it buys | What it costs |
|---|---|---|
| Key is a path: `/MailboxDB/Messages/{mailbox}/{message}`; the first part picks the partition | One mailbox is read and updated together | No transaction across mailboxes |
| Secondary indexes live beside the data and are updated synchronously with it | Never stale, unlike an asynchronous global index | A lookup without the partition key has to ask every partition |
| InnoDB as the storage engine, its binary log as the replication and change stream | Proven durability and recovery | Depends on MySQL operations |
| One leader per partition, placed by a cluster manager (Helix) | Read-after-write | A short pause in writes at failover; the router sends reads to followers meanwhile |
| Version = (leader generation, sequence) for each partition | Order survives failover: (1,4) is followed by (2,1) | Ordering only within a partition |
| Avro schemas with versions, evolved without downtime | New optional fields need no table change | Compatibility rules; schema deletion is disabled in production, as it drops the data |

Two operational ideas to copy. Restoring each periodic backup to produce the warehouse export proves that backups work. And a change stream has a limited buffer, so provide snapshot files from which a new or long-stopped consumer can start.

## JSON inside a relational database

Postgres `jsonb` or MySQL `JSON` handles a flexible tail beside typed columns:

```sql
CREATE TABLE product (
  id bigint PRIMARY KEY, sku text UNIQUE NOT NULL, price numeric(12,2) NOT NULL,
  attrs jsonb NOT NULL DEFAULT '{}');
CREATE INDEX ON product USING gin (attrs jsonb_path_ops);
CREATE INDEX ON product ((attrs->>'brand'));
SELECT id FROM product WHERE attrs @> '{"color":"red"}';
```
Limits: the planner has poor statistics inside JSON, any change rewrites the whole value (and its TOAST chunks above about 2 KB), and no foreign keys apply inside. Promote a key to a column once it is filtered, joined or constrained. MySQL has no direct index on JSON: use generated columns, or multi-valued indexes for arrays.

Choose a document database over this when the aggregate is the whole model, you want built-in sharding, or updates deep inside large documents dominate.

## Multi-model stores

One engine, several interfaces.

| Product | Core | Exposes | Know before choosing |
|---|---|---|---|
| Cosmos DB | Partitioned document store | SQL-like, MongoDB, Cassandra, Gremlin, Table APIs | The API is fixed per account; five consistency levels; cost in request units; 20 GB per logical partition |
| ArangoDB | RocksDB documents | Documents, graph, search via AQL | Good single-query mix; check licence terms |
| Couchbase | KV | Documents, search, analytics | Services scale separately |
| PostgreSQL + extensions | Row store | Relational, JSON, text, vector, geo | Usually the lowest-risk multi-model choice |
| Redis modules | Memory | JSON, search, time series, vectors | Memory cost |

The benefit is one transaction and one operational system across models. The cost is that each model is typically weaker than a specialist, and that the underlying storage still dictates performance: a graph API on a partitioned document store pays a network hop per traversal step. Ask which model is native.

Use multi-model when secondary needs are modest and consistency between them matters. Use separate stores when one model dominates at scale.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Writes slow as documents age | Growing arrays | Bucket or reference |
| Cache evicts constantly | Large documents fetched for a few fields | Subset pattern, covering index |
| Acknowledged writes vanished after failover | `w: 1` | `majority` |
| Collection scan after deploy | New filter without index | `notablescan` in test, profiler |
| Readers crash on old data | Undocumented shape variation | Validator, version field, backfill |
| One shard hot | Monotonic or low-cardinality shard key | Hashed or compound key; reshard |
| Orphaned references | No foreign keys | Periodic integrity check |

## Monitoring

Docs examined per returned, document size p99 and maximum, cache dirty and used percentage, eviction by application threads, replication lag and oplog window (must exceed your longest maintenance outage), connections, chunk balance, long-running operations.

## Cases

Read and used above: eBay, LinkedIn (Couchbase, Espresso), CouchDB 2.0. The [MongoDB at Baidu](https://www.mongodb.com/blog/post/mongodb-at-baidu-powering-100-apps-across-600-nodes-at-pb-scale) link now opens a general marketing page, so only its title is known (200+ billion documents over 160 shards). By title only: [migrating Mongo data at Addepar](https://medium.com/build-addepar/migrating-mountains-of-mongo-data-63e530539952), [Parse's infrastructure](https://medium.baqend.com/parse-is-gone-a-few-secrets-about-their-infrastructure-91b3ab2fcf71), [SimpleDB at Zendesk](https://medium.com/zendesk-engineering/resurrecting-amazon-simpledb-9404034ec506).

eBay in 2017 let teams pick from five approved databases, with the DBA team judging each choice on availability, consistency, durability, recoverability, scalability and performance, and ran over 3,000 non-relational instances. MongoDB became acceptable there as a system of record only once consistent point-in-time backups existed. That is a sound entry test for any store.
