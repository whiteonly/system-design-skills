# Elasticsearch: design, sizing and operation

Applies largely to OpenSearch, which forked from Elasticsearch 7.10; newer features and defaults differ. Facts marked † were checked against Elastic's docs in December 2026. Check others against your version.

## Contents
- What it is good for
- Learning path
- Architecture
- Write path / Read path
- Mapping design
- Sizing
- ELK and time-based data
- Tuning checklist
- Aggregations
- Zero-downtime changes
- Operations runbook
- Security and multi-tenancy
- Alternatives

## What Elasticsearch is good for

| Use | Fit | Watch for |
|---|---|---|
| Full-text product, document and site search | Excellent | Keep the system of record elsewhere |
| Log and event search | Excellent | Cost per GB; consider ClickHouse or Loki when full-text is rare |
| Real-time dashboards and metrics | Good to a point | Column stores aggregate cheaper at scale |
| Geo filters combined with text | Good | Not a routing or GIS engine |
| Security analytics (SIEM) | Good | Retention, detection rule load |
| Anomaly detection with built-in ML | Fair | Paid tier; needs ML nodes |
| Autocomplete and spelling | Good | See [relevance and autocomplete](relevance-and-autocomplete.md) |
| Vector and hybrid search | Good | RAM sizing |
| Primary transactional store | Poor | No multi-document transactions, no joins worth relying on, reads after write lag by refresh |

## Learning path

1. Inverted index, analysis, BM25 ([the index file](inverted-index-and-bm25.md)).
2. Mappings: `text` against `keyword`, multi-fields, doc values.
3. Query DSL: query against filter context, `bool`, then ES|QL for analytics.
4. Shards, replicas, refresh, translog, merging.
5. Bulk indexing, aliases, data streams, lifecycle policies.
6. Sizing with a one-shard benchmark, then failure drills.
7. Reading `profile`, hot threads, circuit breakers, allocation explain.

## Architecture

An **index** is a set of **shards**. Each shard is a Lucene index made of segments. **Primaries** take writes; **replicas** copy them for availability and read throughput. A **node** has roles: master-eligible, data (hot, warm, cold, frozen), ingest, coordinating, ML. Production runs **three dedicated master-eligible nodes in three zones**: quorum is 2, so one loss is survivable. Two master-eligible nodes give no fault tolerance.

Searching an index means searching every segment of every shard and merging the results. So one index with two shards costs about the same as two indexes with one shard each. Use that freely: an index per day or month limits searches to a period, and dropping an old index is cheap while deleting documents is not. For "search my messages", route by user so that one shard answers.

An update is a delete mark plus a new document, so it costs more than an insert, and rapidly changing counters do not belong here. Adding documents can even shrink an index, when it triggers a merge that discards deleted ones ([Elastic, 2013](https://www.elastic.co/blog/found-elasticsearch-from-the-bottom-up)).

> Source correction: that 2013 article is still right about segments, but dated in details. Shard counts can now be changed by split or shrink into a new index; the optimize API is `_forcemerge`; index warmers were removed; numeric ranges use BKD trees, not terms of several precisions. It also calls routing round-robin, but routing is a hash of the ID.

Shard for a document: `hash(_routing) % number_of_routing_shards / routing_factor`, with `_routing` defaulting to `_id`. That is why the primary count is fixed at creation†. To change it, use split, shrink or reindex. Defaults are 1 primary and 1 replica†.

### Write path

1. A coordinating node hashes and forwards to the primary.
2. The primary validates, indexes into its buffer, appends to the translog.
3. It forwards to in-sync replicas in parallel and waits for them.
4. Translogs are fsynced per request by default (`index.translog.durability: request`), then the client gets an ack.
5. Refresh (1 s by default†, and paused on shards idle for 30 s†) makes it searchable.

`GET /idx/_doc/id` is real time; search is not. To show users their own write, prefer `refresh=wait_for` on that single request, or read from the primary database. `refresh=true` on every write creates tiny segments and is a classic outage cause.

Concurrency: use `if_seq_no` and `if_primary_term`, or `version_type=external` with a source version so late events cannot overwrite newer data.

### Read path

**Query phase**: every relevant shard returns top (from + size) IDs and scores. **Fetch phase**: load `_source` for the winners. Deep paging costs shards × (from + size), so `from + size` is capped at 10,000†. Use `search_after` with a point-in-time for deep or consistent paging.

`wait_for_active_shards` defaults to 1, which is only a pre-check. Under a partition with a lagging replica removed from the in-sync set, a write acked by the primary alone can be lost if that primary's disk dies. Treat the index as rebuildable.

## Mapping design

```json
PUT products-v3
{ "settings": { "number_of_shards": 3, "number_of_replicas": 1,
    "refresh_interval": "5s" },
  "mappings": { "dynamic": "strict", "properties": {
    "id":        { "type": "keyword" },
    "title":     { "type": "text", "fields": { "raw": { "type": "keyword" } } },
    "price":     { "type": "scaled_float", "scaling_factor": 100 },
    "location":  { "type": "geo_point" },
    "updated":   { "type": "date" },
    "attrs":     { "type": "flattened" },
    "debugBlob": { "type": "object", "enabled": false } } } }
```

- **Use `dynamic: strict` or `false`** for anything fed by users. A map with user-chosen keys causes **mapping explosion**: cluster state grows and the master struggles. Default limit is 1,000 fields per index. Use `flattened` or key/value pairs.
- **IDs are `keyword`, not numbers**, unless ranged. Term lookups on keyword are faster.
- **Relations**: denormalise first. `nested` stores each child as a hidden doc and rewrites them all on any change. `join` (parent-child) is slower at query time but lets children update alone. Application-side joins are fine for small sets.
- **Never aggregate on `text`** (fielddata in heap). Use the keyword sub-field.
- Disable what you do not use: `index: false`, `doc_values: false`, `norms: false`.

## Sizing

Method: load real data into **one shard on the target hardware**, run real queries, and grow it until p95 breaks the target. That size is your maximum shard size. Then:

```
primaries = ceil(total primary data with growth / target shard size)
data nodes = max( disk need, RAM:data ratio need, CPU for peak QPS, replicas+1 )
```

Rules of thumb: shards of 10 to 50 GB† and below 200 M documents†, with a hard Lucene limit of 2,147,483,519 docs including deleted†. At most 1,000 non-frozen shards per node by default†. Master heap of 1 GB per 3,000 indices†. JVM heap at most half of RAM and under the compressed-pointer limit (about 26 to 31 GB). The rest feeds the page cache.

**Worked example: logs.** 1 TB raw a day, 30 days, 1 replica. Measure the index-to-raw ratio; assume 0.6 here.
- Primary per day: 0.6 TB. With replica 1.2 TB, over 30 days 36 TB.
- Keep disks below 80%: 45 TB of raw disk.
- At 40 GB shards: 600/40 = 15 primaries a day, 30 with replicas, 900 total. Fine.
- Hot tier: 3 days = 3.6 TB. At a 1:30 RAM-to-data ratio that is 120 GB, two 64 GB nodes at the least; use 3 or more for zone spread and ingest CPU.
- Average ingest: 10^12 / 86,400 = 11.6 MB/s raw, perhaps 35 MB/s at 3× peak. Check against measured per-node throughput.

**Worked example: product search.** 20 M products × 3 KB = 60 GB primary. Two or three primaries, and replicas set by query load rather than data. If one node sustains 400 QPS at target latency and peak is 2,000, you need 5 nodes of capacity plus one spare.

**Shards or replicas for speed?** Every query touches every shard, so on a *fixed* set of nodes extra shards add overhead, while copies on spare nodes add QPS. Splitting helps when one query does heavy work per document and each shard gets its own node:

- **eBay, 2018** ([tuning notes](https://www.ebayinc.com/stories/blogs/tech/elasticsearch-performance-tuning-practice-at-ebay/)): 100 M documents, about 150 GB, 100 client threads, every shard alone on a node. Throughput rose up to 11 shards (about 14 GB each), then fell. Throughput also grew almost in line with replicas, again only with a free node per copy. The authors advise choosing fewer shards than the measured best, because the best costs so many nodes.
- **Yelp, 2017** ([core search move](https://engineeringblog.yelp.com/2017/06/moving-yelps-core-business-search-to-elasticsearch.html)): scoring with many features was the bottleneck, so more shards cut the documents scored per shard. The gain had a limit, found by reindexing and measuring.
- **Vinted, 2017** ([sharding post](http://engineering.vinted.com/2017/06/05/sharding-out-elasticsearch/)): 46 indexes, 397 M documents. One 20 M document index had 3 shards × 10 copies = 30 on 16 data nodes, so most nodes held two and two held one. They moved to 5 shards × 3 copies = 15 on 15 nodes, exactly one each, and settled on 2.5 to 3 M documents per shard for their data. After redoing all indexes, queries over 500 ms fell from 7 M to under 200,000 a week, CPU from 30-50% to 15-20%, and storage by 20%. A reindex also purges deleted documents, so shard count may not explain all of the gain.

For a hot search index, pick counts so that `shards × (1 + replicas)` is a multiple of the data nodes. That is what keeps load even. This rule does not suit log indexes, where size and age decide.

> **Source corrections.** eBay's advice to keep the default of 5 shards is out of date: the default is 1. Its `cutoff_frequency` tip refers to an option later removed (recalled). Vinted suggests that indexes larger than the 32 GB heap cause more garbage collection. Index size need not fit in heap; segments live in the OS page cache.

**Oversharding** is the usual mistake: 1 GB daily indexes with 5 shards each for 3 years is 5,475 primaries holding about 1.1 TB. Roll over on size instead.

## ELK and time-based data

```
apps → agent (Elastic Agent, Beats, Fluent Bit, OTel) → Kafka → Logstash or ingest pipeline
     → data stream (hot → warm → cold → frozen → delete) → Kibana
```

- **Kafka in the middle** absorbs spikes, lets you replay after a mapping mistake, and isolates apps from cluster trouble.
- **Data streams plus lifecycle**: append-only backing indexes, roll over at about 50 GB primary shard or 1 day, whichever first. Expire by dropping whole indexes. `delete_by_query` for retention is expensive.
- **Why time-based indexes**: queries for the last hour skip old indexes, tiers map to cheaper hardware, and deletion is instant. A deleted document only gets a mark and stays on disk until its segment merges. The other gain is that no sizing decision is final: the next period can use another shard count or a shorter period ([Elastic's 2.x guide](https://www.elastic.co/guide/en/elasticsearch/guide/current/time-based.html)). That guide moves a write alias and a "last three months" read alias by hand each month. Data streams with lifecycle policies now do this for you.
- **LogsDB mode** sorts by host and time and synthesises `_source` to cut storage. It applies to `logs-*-*` streams when enabled†.
- **Searchable snapshots** (frozen tier) keep data in object storage with a local cache; slow but cheap.
- **Schema**: agree on field names early (Elastic Common Schema, OpenTelemetry conventions). Two teams sending `status` as int and string cause mapping conflicts and dropped events. Send failures to a dead-letter or failure store and alert on it.
- **Parsing at the edge**: structured JSON or Protobuf from the app beats grok regexes. Trivago published a [Protobuf codec for Logstash](https://tech.trivago.com/2016/01/19/logstash_protobuf_codec/).

**Many clusters, not one.** Large users split by team and purpose. eBay's platform team ran 60+ clusters on 2,000+ nodes in 2018, taking 18 billion documents and 3.5 billion searches a day ([eBay](https://www.ebayinc.com/stories/blogs/tech/elasticsearch-performance-tuning-practice-at-ebay/)). A 2016 [vendor round-up](https://logz.io/blog/15-tech-companies-chose-elk-stack/) reports 100+ ELK clusters at LinkedIn, fed through Kafka, and nearly 800 nodes in 15+ clusters at Netflix.

Not opened: [Robinhood on ELK](https://robinhood.engineering/taming-elk-4e1349f077c3). Only the summary page read: [Uber's 2018 talk](https://www.infoq.com/presentations/uber-elasticsearch-clusters?utm_source=presentations_about_Case_Study&utm_medium=link&utm_campaign=Case_Study), about a three-person team, federation, caching, recovery, and a change from Lambda to Kappa.

## Tuning checklist

Confirm each item with a load test on your own data and queries. Most of the advice follows [eBay's notes](https://www.ebayinc.com/stories/blogs/tech/elasticsearch-performance-tuning-practice-at-ebay/) (2018).

**Lay out indexes by the commonest filter**

| Filter in most queries | Layout |
|---|---|
| Few values (region, language) | One index per value; drop the filter, and name several indexes for the rare cross-value query |
| Very many values (buyer, tenant) | Custom routing, so that one shard answers. Watch for skew. Keep the filter: other keys share the shard |
| Time range | Index per period, or a data stream |

**Write speed**: bulk requests from several workers, longer refresh interval, fewer replicas during a load. Let Elasticsearch create IDs when you can, because that skips the lookup for an existing version. If you need your own, use IDs with a sequential pattern (zero-padded counters, time-based UUIDs). Random UUIDv4 compresses badly and slows Lucene.

**Read speed**
- Yes/no conditions go in filter context: no scoring, and the result can be cached.
- A longer refresh interval helps reads too. There are fewer segments, and caches survive until data changes.
- The request cache is keyed by the JSON body: keep key order stable, use `size: 0`, and round dates.
- Compute at index time what a script would compute per hit. To find numbers starting with `1234`, index a prefix field.
- Sort by `_doc` when order does not matter.
- Check that caches work: compare `hit_count` and `miss_count` for `query_cache` and `request_cache` in `_stats`. In eBay's own sample output, the primaries' request cache shows 541 hits against 514,098 misses, so it did almost nothing.

> **Source correction.** eBay says routing lets you remove the filter on the routing key. Do not: one shard holds many keys, so results would include other buyers' orders.

**Custom ranking inside the engine.** Yelp (2017) moved its main business search from its own Lucene service because each ranking release took hours: instances had to fetch tens of GB and warm up. In Elasticsearch, a thin plugin loads the ranking code as a separate jar from S3 through its own class loader, so a release takes minutes without a node restart. Ranking code sees only two interfaces, a document and a scorer, and does not depend on the engine. Large lookup data moved from heap to doc values, and a binary search over the serialised bytes avoided creating objects per hit ([Yelp](https://engineeringblog.yelp.com/2017/06/moving-yelps-core-business-search-to-elasticsearch.html)). Where a managed service does not allow custom plugins, use a separate ranking service.

## Aggregations

An aggregation runs over the documents that match the query, so facet counts always fit the current search ([Elastic](https://www.elastic.co/guide/en/elasticsearch/guide/current/aggregations.html)). That old guide presents them as a replacement for precomputed rollups. This holds at moderate volume; at billions of rows per view, pre-aggregate or use a column store.

- **`terms` is approximate across shards.** Each shard returns its local top `shard_size` (default size × 1.5 + 10), and an item ranked just below that everywhere can be missed. Check `doc_count_error_upper_bound`; raise `shard_size`, route by the key, or use `composite` for exact full paging.
- **`cardinality`** uses HyperLogLog++ and is approximate above `precision_threshold`.
- **Percentiles** use t-digest: accurate at the tails, approximate in the middle.
- **Bucket explosion**: nested `terms` of 1,000 × 1,000 × 24 hours is 24 M buckets. `search.max_buckets` (65,536 default) stops it. Reduce, pre-aggregate with transforms, or downsample.
- Cached only for `size: 0` requests on unchanged shards; round `now` to the minute so the cache can hit.

## Zero-downtime changes

Mappings of existing fields cannot change in place. Always query through an **alias**.

1. Create `products-v4` with replicas 0 and `refresh_interval: -1`.
2. Dual-write live changes to v3 and v4 using external versions.
3. Backfill from the **source of record** (better than `_reindex`, which copies old mistakes).
4. Restore replicas and refresh, optionally force-merge if now read-only.
5. Compare counts, sampled docs and NDCG; shadow production queries to warm caches.
6. Swap the alias in one atomic `_aliases` call. Keep v3 for rollback, still receiving writes.

## Operations runbook

| Symptom | Check | Usual fix |
|---|---|---|
| Red cluster | `_cluster/allocation/explain` | Restore the node, or a snapshot. A primary is missing |
| Yellow cluster | Same | Replica cannot be placed: too few nodes, disk watermark, awareness rule |
| Index is read-only | Disk above 95% flood stage | Add disk or delete indexes; block clears after recovery in recent versions |
| 429 `es_rejected_execution` | `_cat/thread_pool/write,search` | Back off with jitter; bigger batches, fewer clients; add nodes. Longer queues only hide it |
| Circuit breaker exceptions | `_nodes/stats/breaker` | Find the aggregation or huge bulk; do not raise the limit first |
| Long GC pauses | Heap after old GC above 75% | Fewer shards and fields, no fielddata, smaller aggregations |
| One hot node | Shards and traffic per node | Spread the index with `total_shards_per_node`; fix routing skew |
| p99 climbs during ingest | Merge and refresh metrics | Longer refresh interval, separate hot nodes, throttle backfills |
| Slow after restart | Page cache cold | Rolling restart, wait for green, warm up |
| Master unstable | Pending tasks, cluster state size | Dedicated masters, cut shard count and mappings |

**Bulk indexing**: 5 to 15 MB per request, several concurrent clients, raise until 429s appear, then step back. Inspect each item: a bulk call returns HTTP 200 with individual failures inside.

**Rolling restart**: set allocation to primaries only, flush, restart one node, wait for green, continue. Upgrade masters last. Shards cannot move from a newer node to an older one, so plan rollback as restore from snapshot.

**Snapshots** to object storage are the only backup. Copying data directories does not work. Test restores.

**Monitor**: status and unassigned shards, heap after GC, search and index latency from *client side*, thread-pool rejections, segment count, merge time, disk by tier, refresh lag, and end-to-end indexing lag from source commit to searchable.

**Draining a node** before maintenance: add its name to `cluster.routing.allocation.exclude._name`, wait until it holds no shards, work on it, then remove the name. The setting is one comma-separated string, so a careless write erases nodes that a colleague is draining. Read it first, and note the old value of any setting you change, such as `indices.recovery.max_bytes_per_sec`. GitHub wrapped these steps in [Vulcanizer](https://github.blog/2019-03-05-vulcanizer-a-library-for-operating-elasticsearch/) (2019), a Go library used from chat commands, since client libraries cover indexing and queries rather than operator tasks. Its health command also reminds the reader that green only means all shards are allocated, not that the cluster is well. The examples use `transient` settings; prefer `persistent` in current versions (recalled).

Tinder wrote about [custom plugins](https://medium.com/tinder-engineering/how-we-improved-our-performance-using-elasticsearch-plugins-part-2-b051da2ee85b); they can move work next to the data, but tie you to exact versions and can crash the node.

## Security and multi-tenancy

- Never expose port 9200 publicly; open clusters have been wiped for ransom repeatedly. Enable TLS, authentication, per-app keys.
- Put a service in front. Letting clients send raw DSL allows expensive queries and data leaks.
- Tenancy: **shared index with a tenant filter and routing** for many small tenants, **index per tenant** for up to hundreds of big ones, **cluster per tenant** for strict isolation. Mixed is normal: pool small tenants and move whales out. An index per tenant at 50,000 tenants fails on shard count.
- Custom routing sends a tenant's queries to one shard but creates hot shards for whales; `index.routing_partition_size` spreads them.

## Alternatives

| Need | Consider |
|---|---|
| Up to a few million docs, already on Postgres | Postgres full-text plus `pg_trgm`: no sync pipeline |
| Hosted, typo-tolerant site search | Algolia, Typesense, Meilisearch |
| Aggregations over billions of events | ClickHouse, Pinot, Druid ([real-time analytics](real-time-analytics.md)) |
| Logs searched rarely, cost first | Loki, Quickwit, object storage with an index |
| Heavy custom ranking and tensors | Vespa |
| Extreme custom needs | Own engine on Lucene or Tantivy, as [DoorDash](https://careersatdoordash.com/blog/introducing-doordashs-in-house-search-engine/) describes for its in-house engine |

Licensing: Elasticsearch left Apache 2.0 in 2021 (SSPL or Elastic License) and added AGPLv3 as an option in 2024. OpenSearch is Apache 2.0. Check the terms if you offer it as a service.
