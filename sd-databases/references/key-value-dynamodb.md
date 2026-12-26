# Key-value stores and DynamoDB

Contents: The model · Families · Modelling with keys only · Redis as a data store · Read-only stores built in batch · Dynamo is not DynamoDB · What the Dynamo paper teaches · DynamoDB mechanics · Capacity arithmetic · Designing a table · Single-table or several · Secondary indexes · Hot keys · Transactions and conditions · Streams and TTL · Failure modes · Monitoring · Cases

## The model

`get(key)`, `put(key, value)`, `delete(key)`: a distributed map. The store never looks inside the value, so cost per operation is predictable and keys can be spread over machines by hash. The complexity removed from the database moves into the application: filtering, relationships, secondary lookups.

Two variants differ greatly in usefulness:
- **Hashed only** (Memcached, Bitcask): point access.
- **Ordered** (RocksDB, FoundationDB, TiKV, etcd): keys sorted lexicographically, so prefix and range scans work. Document, SQL and graph layers are built on these.

Key-value fits sessions, profiles, preferences and carts. It stops fitting when you must find records by their contents, relate them to each other, or change several keys as one operation ([Sadalage, 2014](https://www.thoughtworks.com/insights/blog/nosql-databases-overview) uses the same three tests). That article also points out that products under this label are not interchangeable: user preferences kept in Memcached vanish with a node and must be reloaded from a source, while in a durable store the problem becomes updating stale copies. Decide which of the two problems you want.

## Families

| Kind | Examples | Durability | Use |
|---|---|---|---|
| In-memory cache | Memcached | None | sd-caching |
| In-memory structures | Redis, Valkey | Configurable, asynchronous replication | Sessions, leaderboards, rate limits |
| Hybrid memory index + SSD | Aerospike | Yes | Low-latency profiles, ad tech |
| Partitioned durable | DynamoDB, ScyllaDB, Riak | Yes | System of record with known patterns |
| Ordered transactional | FoundationDB, TiKV, etcd | Yes | Foundations; etcd only for small metadata |
| Embedded | RocksDB, LMDB, HaloDB | Yes | Inside your process |
| Read-only, batch-built | Venice, Voldemort read-only, MPH | Rebuildable | Serving ML features and derived data |

## Modelling with keys only

- **Key design is the schema.** Use typed, delimited segments: `user:{id}:cart`. Fixed-width or zero-padded numbers keep lexicographic order correct (`"10" < "9"`).
- **Secondary lookup**: maintain an index entry yourself, `email:{e} → user_id`. The two writes need a transaction, or an order that fails safely: write the entity first, then the index, and treat missing entities as absent.
- **Relationships**: store child IDs in a sorted range (`order:{id}:item:{n}`), not in one growing value.
- **Concurrency**: version in the value plus compare-and-set. Read-modify-write without it loses updates.
- **Value size**: split fields updated at different rates; compress or move large blobs to object storage and keep the pointer.

## Redis as a data store

Commands run on one thread, so each command is atomic and one slow command delays everybody. `KEYS`, `SMEMBERS` on a huge set, or a long Lua script will stall the server; use `SCAN` and bounded ranges.

| Need | Structure |
|---|---|
| Leaderboard | Sorted set: `ZADD`, `ZREVRANGE`, `ZREVRANK`, all O(log n) plus output |
| Session | Hash with `EXPIRE` |
| Recent items | List with `LTRIM`, or a stream |
| Unique visitors | HyperLogLog (12 KB) |
| Queue with acknowledgement | Streams and consumer groups |

Sizing: small keys carry roughly 50-100 B of overhead, so 100 M entries with 100 B values need about 15-20 GB before replicas and fork headroom. Snapshots fork the process; copy-on-write can approach double memory during heavy writes. Replication is asynchronous, so an acknowledged write can be lost at failover, even with `WAIT` reducing the odds. Do not make it the only home of data you cannot recreate; MemoryDB and similar services exist for that purpose.

## Read-only stores built in batch

When data is derived by a job and consumers accept a refresh every few minutes to a day, give up online writes. The store becomes immutable files that are cheap to serve, easy to roll back, and rebuildable. Two shapes:

**Ship the whole table to every consumer.** Indeed's [MPH library](http://engineering.indeedblog.com/blog/2018/02/indeed-mph/) (2018) does this. Since all keys are known at build time, a *minimal perfect hash* maps n keys onto 0..n-1 with no collisions, so the table is full and a lookup needs one seek.
- The hash function costs about 2.2 bits per key: roughly 26 MB for 100 M keys.
- Files: serialized entries, an offset array, the hash function. With small entries the offsets can outweigh the data. Fixed-size entries need no offsets; regular ones compress to a few bits each.
- An unknown key still hashes to some slot. Store the key to check it, or store a k-bit signature and accept a false hit with probability 2^-k (16 bits: 1 in 65,536). When values are small, dropping the keys saves a large share of the space.
- Tables can refer to each other by the 4-byte hash position in place of a longer key.
- Limits: no range queries, no updates between builds, and the table must fit on each consumer. In their tests another immutable format with a 4 GB ceiling could not return 30% of the keys at 3 GB, so verify a build by reading every key back before publishing it.

**Serve it from a cluster.** LinkedIn's [Venice](https://engineering.linkedin.com/blog/2017/02/building-venice-with-apache-helix) (2017) is the successor to read-only Voldemort for derived data such as "people you may know" rankings. The post gives over 100 TB pushed per day and several hundred thousand queries per second.
- Batch output (Hadoop) and stream output (Samza) both go through Kafka. Storage nodes accept no online writes; they consume the topic into a local engine.
- Each version of a store has its own topic and its own partition count, computed from the size of the dataset.
- Because Kafka holds the input, a partition can be rebuilt even if every replica is lost.
- Rebalancing is deliberately delayed after a node disappears, since a short outage ends sooner than copying its partitions elsewhere would.

Choose the first shape while the compressed table fits comfortably in each process or on its local disk. It removes the network call and the shared cluster.

## Dynamo is not DynamoDB

| | Dynamo (2007 paper) | DynamoDB (service) |
|---|---|---|
| Replication | Leaderless, sloppy quorum, hinted handoff | Leader per partition, Multi-Paxos across three zones |
| Conflicts | Vector clocks, reconciled by the application | Single leader orders writes; last writer wins between regions in the default global tables |
| Consistency | Tunable R/W/N | Eventual or strongly consistent reads |
| Operation | Nodes you manage | Multi-tenant service |

Riak, Voldemort and Cassandra (partly) descend from [the paper](https://www.allthingsdistributed.com/2007/10/amazons_dynamo.html). For the service, read the USENIX ATC 2022 DynamoDB paper.

> Source correction: some lists cite the 2007 paper as DynamoDB's architecture. It is not. The page that publishes it says Dynamo was internal technology, not offered as a web service. Each Amazon service ran its own instance, in a trusted network, with no authentication.

## What the Dynamo paper teaches

Read in full ([HTML](https://www.allthingsdistributed.com/2007/10/amazons_dynamo.html); the [PDF](http://www.cs.ucsb.edu/~agrawal/fall2009/dynamo.pdf) is the same paper). All figures are from 2006-2007. They matter for anyone running Cassandra, Riak or a home-grown store.

**Start from the refusal you cannot afford.** An "add to cart" must never be rejected, so conflicts are resolved at read time, by the application. Merging two carts never loses an addition, but **deleted items can come back**. If a resurrected delete is unacceptable, this design is wrong for that data. Session data in the same system simply used last write wins.

**Three N/R/W profiles:**

| N, R, W | Behaviour | Used for |
|---|---|---|
| 3, 2, 2 | Balanced | The common setting |
| W = 1 | Accepts a write while any node lives; an acknowledged write may exist on one machine | Maximum write availability; most services chose a higher W for durability |
| R = 1, W = N | Fast reads; one dead replica affects writes | Product catalogue, promotions: many reads, few updates |

Raising W improves durability but *lowers* availability, so the two do not always move together.

**Conflicts come from concurrent writers more than from failures.** Over 24 hours, 99.94% of cart requests saw a single version, and growth in extra versions was traced mostly to automated clients. (The published breakdown does not add up to 100%, so quote only "well under 0.1%".) Look for bots before blaming the network.

**Set targets on the tail.** Contracts were written at p99.9, for example 300 ms at 500 requests/s, because averages hide customers with long histories. Measured p99.9 was about 200 ms, some ten times the mean. What reduced it:

| Change | p99.9 effect | Cost |
|---|---|---|
| Client library routes to the right node, no load balancer hop | Reads 68.9 → 30.4 ms, writes 68.5 → 30.4 ms | Library in every client; membership up to 10 s stale |
| Buffer writes in memory, flush later | 5× lower at peak with a buffer of only 1,000 objects | A crash loses buffered writes; one of the N replicas is asked for a durable write to limit this |
| Let the replica that answered the preceding read fastest coordinate the write | Less variance, better odds of reading your own write | Writes for a key no longer pass through one node |

**Separate partitioning from placement.** With random tokens, a new node made its peers scan their stores for the right keys; joining took almost a day in the busy season, and Merkle trees had to be rebuilt. Fixing the hash space into equal partitions and moving only *whole partitions* made each one a file to copy or archive, balanced load better, and shrank membership data by three orders of magnitude.

**Throttle background work by foreground latency.** Repair and handoff hurt live traffic until a controller gave them time slices according to recent foreground percentiles (for example, p99 database reads over 60 s against a 50 ms threshold). Use the same feedback for compaction, backfills and rebalancing.

**Know the ceiling.** Every node gossips the full routing table, which the authors considered fine for a couple of hundred nodes and not for tens of thousands. Permanent joins and removals were explicit operator actions, so a temporary outage never triggered rebalancing.

> Source corrections: the paper's text says client-side routing cut averages by 3-4 ms, but its table shows 2.1-2.4 ms (3.9 → 1.55 and 4.02 → 1.9). The [NoSQL patterns](http://horicky.blogspot.com/2009/11/nosql-patterns.html) post (2009) describes Paxos as a quorum form of two-phase commit and says `R + W > N` gives strict consistency. Paxos is a different protocol, and quorum overlap alone is not linearizable (sd-consistency-transactions).

The same 2009 post has a good distinction for replication design. **State transfer** sends the latest value: a lost message is repaired by any later one. **Operation transfer** sends the change: far less traffic, but it needs reliable, ordered delivery.

## DynamoDB mechanics

An item lives at a **partition key** (PK, hashed) and optional **sort key** (SK, ordered within the PK). All items sharing a PK form an item collection.

Limits to design around (stable for years; confirm in current docs):

| Limit | Value |
|---|---|
| Item size | 400 KB including attribute names |
| Per physical partition | 3,000 read units/s, 1,000 write units/s, about 10 GB |
| `Query` / `Scan` page | 1 MB before filtering |
| `BatchGetItem` / `BatchWriteItem` | 100 / 25 items, may partially succeed |
| Transaction | 100 items, 4 MB |
| GSIs / LSIs per table | 20 (default quota) / 5, LSIs only at creation |
| Collection size with an LSI | 10 GB |

`FilterExpression` runs *after* items are read and billed. If a query needs a filter that discards most of what it reads, the key design is wrong.

## Capacity arithmetic

- Read unit: one strongly consistent read/s up to 4 KB, or two eventually consistent. Write unit: one write/s up to 1 KB. Transactions cost double. Sizes round up per item (for `Query`, on the total).
- 10,000 writes/s of 2.5 KB: 3 units each, 30,000 WCU, at least 30 partitions busy evenly. A GSI projecting everything adds another 30,000.
- An update that changes a GSI key costs two index writes: delete and insert.
- Reading 50 items of 300 B by `Query` is 15 KB, so 4 read units strongly consistent, 2 eventually. Fifty separate `GetItem` calls cost 50 (or 25). Collections are cheaper as well as faster.
- Shrinking a 1.1 KB item below 1 KB halves its write cost. Attribute names count, so short names matter at volume.

**On-demand vs provisioned.** On-demand suits unpredictable or spiky load. Provisioned with auto scaling reacts over minutes, so sudden peaks throttle. Compare at your real utilisation with current prices.

## Designing a table

1. List every access pattern with rate and result size.
2. Choose the PK so load spreads (user, order, device, not status or date).
3. Use the SK for hierarchy and order; prefix it by entity type.
4. Cover the remaining patterns with GSIs, reusing one index for several entity types.

Example, a shop. Patterns: customer profile; customer's orders newest first; an order with its lines; open orders in a warehouse.

| Entity | PK | SK | GSI1PK | GSI1SK |
|---|---|---|---|---|
| Customer | `CUST#42` | `PROFILE` | | |
| Order | `CUST#42` | `ORDER#2026-12-01T10:22#9001` | `ORDER#9001` | `META` |
| Line | `ORDER#9001` | `LINE#001` | | |
| Open order (same Order item) | | | `WH#7#OPEN` in GSI2PK | `2026-12-01T10:22` |

- Orders for a customer: `PK = CUST#42 AND begins_with(SK, 'ORDER#')`, `ScanIndexForward = false`, `Limit 20`.
- Order by ID: GSI1. Lines: PK `ORDER#9001`.
- Open orders: GSI2 is **sparse**. Remove the attributes when the order ships and it leaves the index.
- One warehouse with thousands of open-order writes per second would need a suffix on GSI2PK (see Hot keys).

Immutable IDs belong in keys; anything mutable in a key forces delete and reinsert.

## Single-table or several

Single-table design pre-joins different entities under one PK so one `Query` returns them. It pays when you truly fetch them together at scale. It costs readability, analytics (export needs decoding), independent capacity settings, and per-entity streams and backups. Use one table per aggregate or service by default, and co-locate only entities that are read together. Never put several services in one table.

## Secondary indexes

| | GSI | LSI |
|---|---|---|
| Key | Any attributes | Same PK, other SK |
| Consistency | Eventual only | Strong available |
| Capacity | Own | Shared with table |
| Add later | Yes | No |
| Constraint | Not unique | 10 GB per collection |

A GSI that cannot keep up throttles writes to the *base* table. Give it at least the base's write capacity and a well-spread key. GSIs do not enforce uniqueness; use a marker item (`EMAIL#a@b.c`) in a transaction. Project only the attributes needed. Newer releases allow multi-attribute GSI keys, removing the need to concatenate strings; check availability.

## Hot keys

Limits are per partition, not per table, and one item can never exceed one partition's throughput. Adaptive capacity moves unused capacity to hot partitions and can isolate a hot item, within minutes, but not past 1,000 WCU.

- **Write sharding**: append `#0..#N-1`. For 8,000 WCU on one logical key use at least 8, better 12-16. Reads query all N and merge. Use a hash of the item ID if you must find items later, random if you only aggregate.
- **Read-hot**: cache in front (DAX or your own), or replicate the item under several keys.
- **Time as PK** (`2026-12-26`) sends all writes to one partition. Classic mistake.

Segment's [cost article](https://segment.com/blog/the-million-dollar-eng-problem/) is often cited on hot partitions and over-provisioned tables, but the link now leads to a general Twilio blog index, so nothing here is taken from it.

## Transactions and conditions

```python
table.update_item(
  Key={"PK": "SKU#77", "SK": "STOCK"},
  UpdateExpression="SET qty = qty - :n",
  ConditionExpression="qty >= :n",
  ExpressionAttributeValues={":n": 2})
```
A condition check plus write on one item is atomic; most "transaction" needs are met by this. `TransactWriteItems` covers up to 100 items with all-or-nothing semantics and an idempotency token (10 minutes). It uses optimistic concurrency: contending transactions are cancelled and must retry with jitter.

A plain increment is not idempotent. An SDK retry after a timeout can apply it twice, so pair it with an idempotency record or a version condition.

## Streams and TTL

Streams hold 24 hours of ordered per-item changes. Consumers must be idempotent and must alarm on iterator age: a consumer broken over a weekend loses data. Use Kinesis integration for longer retention. TTL deletion is free but late, typically within a few days, so filter on the expiry attribute at read time. TTL deletions appear in the stream, which allows archiving.

Mapbox (2015, over 100 M monthly users) was moving its primary database from a self-run CouchDB cluster to DynamoDB and [built on Streams from launch day](https://blog.mapbox.com/scaling-mapbox-infrastructure-with-dynamodb-streams-d53eabc5e972). A Lambda function replayed each change from the primary table onto replica tables in other regions, and map requests went to the nearest one. Stream events also kept every version of every item in S3, which covers bad writes that replication would copy faithfully. Their open-source tool also compares replicas with the primary. Today global tables replace the replication function; the versioned backup and the comparison job are still worth copying for any store you derive from a stream.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Throttling while table usage is at 20% | Hot partition | Contributor Insights; shard the key |
| Base writes throttle with spare capacity | GSI behind | Raise GSI capacity, fix its key |
| Latency grows with customer age | Unbounded collection read whole | `Limit`, pagination, archive |
| Sudden bill | `Scan` in a job, or large items rewritten for one field | Export to S3; split items |
| New feature needs a scan | Pattern not in the design | New GSI and backfill, or stream to a query store |
| Duplicate increments | Retry of non-idempotent update | Condition or idempotency key |

## Monitoring

Throttled requests by table *and* index, consumed vs provisioned, `SuccessfulRequestLatency` p99, `ReplicationLatency` for global tables, stream iterator age, item size distribution, top keys, conditional check failure rate, cost per access pattern.

## Cases

Read and used above: Dynamo at Amazon, Venice, MPH, Mapbox. By title only: [DynamoDB at Nike](https://medium.com/nikeengineering/becoming-a-nimble-giant-how-dynamo-db-serves-nike-at-scale-4cc375dbb18e), [Manhattan at Twitter](https://blog.twitter.com/engineering/en_us/a/2014/manhattan-our-real-time-multi-tenant-distributed-database-for-twitter-scale.html), [Sherpa at Yahoo](https://yahooeng.tumblr.com/post/120730204806/sherpa-scales-new-heights). A common outcome at that size is one multi-tenant internal KV platform rather than one cluster per team, which raises quotas and isolation as design topics. Talks: [DynamoDB design patterns](https://www.youtube.com/watch?v=HaEPXoXVf2k), [DynamoDB internals](https://www.youtube.com/watch?v=yvBR71D0nAQ).
