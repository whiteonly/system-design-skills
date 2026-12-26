# Search platform architecture

Everything around the engine: keeping the index in sync, permissions, federation, scaling, and how large companies split the problem.

## Reference architecture

```
system of record ─CDC/outbox→ log (Kafka) → indexer (enrich, validate) → engine cluster A
        │                                        │                      → engine cluster B
        └── nightly snapshot → batch builder ────┘ (full rebuild, backfill)
client → search API → query understanding → retrieve (lexical, vector) → rank → hydrate → blend
                              └── log query, features, impressions, clicks → judgments, training
```

## Keeping the index in sync

| Method | Lag | Risk |
|---|---|---|
| App writes DB then index | Low | **Dual-write bug**: a crash between the two diverges them forever |
| Transactional outbox, then a relay | Seconds | Extra table; correct |
| CDC from the DB log (Debezium and similar) | Seconds | Row-level events need reassembly into documents |
| Polling `updated_at` | Minutes | Misses hard deletes and same-timestamp rows |
| Periodic full rebuild | Hours | Simple and self-healing; no freshness |

Choose **outbox or CDC for freshness plus a periodic full rebuild or reconciliation for correctness**. Delivery semantics and Kafka belong to sd-messaging-events.

Indexer rules:

1. **Send IDs, then re-read.** On an event, load the current entity and write the whole document. This tolerates duplicates and reordering. The cost is extra read load on the source.
2. **External version** on each write so an older event never wins.
3. **Tombstones**: deletes must flow as events. Keep the version of deleted docs long enough to reject late updates (Elasticsearch `index.gc_deletes` defaults to 60 s, so a longer replay can resurrect a document).
4. **Fan-out changes**: renaming a brand touches 1 M products. Route to a low-priority queue, or keep the brand name out of the document and join at hydrate time.
5. **Two lanes**: real-time and bulk, with separate quotas, so a backfill does not delay a price change.
6. **Poison documents** go to a dead-letter queue after a few tries, with an alert on rate.

**Reconciliation**: compare per-bucket counts and checksums (`hash(id) % 1024 → count, sum(version)`) between source and index, then repair differing buckets. Run daily.

**Freshness SLO**: write a synthetic document each minute, poll until searchable, alert on p99.

**Case: Yelp order search, 2018** ([post](https://engineeringblog.yelp.com/2018/06/fast-order-search.html)). Order history needed a join of four MySQL tables and took seconds for some users, over tens of millions of orders. They copied orders into Elasticsearch as one document each:

- **One table as the trigger.** One order change touches many tables, each with its own Kafka topic. Indexing every topic separately would expose orders that never existed in MySQL. Every change also writes a row to the `Order` table, so only that stream is watched. Rows in a transient state are skipped; for final ones the full order is read back from MySQL. The limits: more reads on the source, and a change that never touches the main table is missed.
- **An intermediate topic of finished documents**, compacted and never expired. Rebuilding the index from it takes hours instead of days, because the slow joins are already done.
- **Idempotent upserts** by document ID. Each document stores its Kafka partition and offset, so on restart the writer asks the index for the highest offset and steps back by one bulk size. No separate checkpoint is needed.
- **Arrays of objects as `nested`**, otherwise "3 of pizza X" could match the quantity of another line.
- **Audit by binary search.** Read all keys between two offsets from the topic and sort them. Ask the index how many documents lie in that key range, and split the range only where the count is short. With few gaps this takes O(log n) queries. Then recheck the suspects without the upper offset limit, since they may just have been updated. It runs daily and finds missing documents, not wrong content.
- **Lag of 10 to 20 s**, handled in the client: the app sends the ID of its newest order, and the backend falls back to MySQL if the index does not have it yet.

More cases: Flipkart's [Sherlock](https://blog.flipkart.tech/sherlock-near-real-time-search-indexing-95519783859d) on near-real-time indexing, Coupang's [indexing platform evolution](https://medium.com/coupang-tech/the-evolution-of-search-discovery-indexing-platform-fa43e41305f9), Airbnb's [Nebula](https://medium.com/airbnb-engineering/nebula-as-a-storage-platform-to-build-airbnbs-search-backends-ecc577b05f06).

## Real-time plus historical index

Splitting by age is common: a small in-memory or fast tier takes writes, and a large immutable tier is built in batch.

- **Lambda-style**: batch index plus a delta overlay; query both, let the overlay win per ID, and periodically fold it in.
- **Time-partitioned**: search newest first and stop when enough results are found. Fits recency-ranked products. Twitter wrote about [indexing every tweet](https://blog.twitter.com/engineering/en_us/a/2014/building-a-complete-tweet-index.html) and later about [search stability](https://blog.twitter.com/engineering/en_us/topics/infrastructure/2022/stability-and-scalability-for-search). Slack offers a recency and a relevance mode ([ranking case](relevance-and-autocomplete.md)).
- **Batch-built, shipped segments**: Spark builds segments offline and servers swap them in. Serving nodes spend no CPU on indexing and every version can be rolled back.
- **Segment replication**: one node indexes, others copy segments. Saves replica CPU at the cost of lag and network.

**LinkedIn Galene, 2014** ([post](https://engineering.linkedin.com/search/did-you-mean-galene)). The older stack of add-ons around Lucene made a full rebuild so painful that index improvements were avoided, and one changed field meant rewriting the whole entity. Galene kept Lucene only for index primitives and used three layers, all in the same static-rank order:

| Layer | Built | Life |
|---|---|---|
| Base index | Offline on Hadoop, about weekly | Never modified, only replaced |
| Snapshot | Every few hours, on *indexer* machines that serve no queries, then shipped to searchers | Merges old snapshot and buffer |
| Live buffer | In memory, per field, not per entity | Reset after each snapshot |

One entity may be spread over the layers, and a posting list is read as the union of the three. The shared order keeps early termination possible, so costlier scorers fit the budget. For name typeahead over 300 M+ members it was over twice as fast on about a third of the hardware. This is worth copying only if rebuilds or ranking CPU really are your limit.

**Dropbox Nautilus, 2018** ([post](https://dropbox.tech/machine-learning/architecture-of-nautilus-the-new-dropbox-search-engine)). Hundreds of billions of items and 500 M+ users, on more than a thousand hosts. Content extraction writes to a document store with one column per extractor. An offline job builds the index from that store about every 3 days, and changes reach the live index through Kafka within seconds. Keeping extraction apart from indexing means a new annotator or index format can cover the whole corpus in days, and a bad build is rolled back. The target is 500 ms at p95, including permission checks and ranking.

## Permission-aware search

| Approach | Read cost | Update cost | Notes |
|---|---|---|---|
| **Index ACL tokens on each doc**, filter by the user's tokens | Low | High on group or folder change | Default. Expand user → groups at query time so membership changes are free |
| **Post-filter** through an authorisation service | High; may under-fill pages | None | Always correct. Good as a final check |
| **Index per tenant or user** | Lowest | Data duplication | Mail and personal files |

Best practice: early filter with tokens, then **verify the final page against the authority**, over-fetching a little. Pitfalls:

- Facet counts, autocomplete, total hits and spelling suggestions leak hidden documents. They must use the same filter.
- Nested folder moves can rewrite millions of docs. Store ancestor folder IDs, and grant tokens by folder.
- Revocation needs a tighter lag target than grants. Put a deny list in the query path for urgent cases.

**Dropbox does both checks** ([2018](https://dropbox.tech/machine-learning/architecture-of-nautilus-the-new-dropbox-search-engine)). Files belong to a *namespace*, roughly a folder with one set of members. Each query first asks the access service for the user's namespaces and searches only those. The orchestrator then checks every returned file again. Namespaces are also grouped into the sharding unit, so a query is limited to the partitions holding the user's folders. Because membership is resolved at query time, adding a member to a shared folder should need no document rewrite.

Not opened: [Box on scaling search](https://medium.com/box-tech-blog/scaling-box-search-using-lumos-22d9e0cb4175).

## Federated and universal search

One box over people, jobs, posts and products:

1. Classify intent, with probabilities per vertical.
2. Fan out to the likely verticals with a deadline each.
3. Normalise: per-vertical scores are not comparable. Map to a common scale such as predicted click probability.
4. Blend into blocks or a single list, with minimum quality and diversity rules.
5. Degrade gracefully: a slow vertical is left out, not waited for.

**Case: LinkedIn, 2018** ([federation post](https://engineering.linkedin.com/blog/2018/03/search-federation-architecture-at-linkedin)), about 700 million searches a day. Search and typeahead each had a federation service with similar logic written twice, and verticals shared code through inheritance and `if` branches. They merged both into one mid-tier where each of 40+ use cases is its own workflow built from shared parts.

- Moving typeahead's fan-out inside halved that tier's load, from 16,000 to 8,000 QPS. Consolidating search as well improved P90 latency by about 3%.
- Before any A/B test, a parity tool compared old and new results: 95% were identical, and the rest came from known upgrades of tagging and spelling.
- The price they name: in a single service, one bad vertical can block every release or slow all searches. Give each vertical its own deadline and concurrency limit.

Others, not opened: Pinterest's [universal search](https://medium.com/pinterest-engineering/building-a-universal-search-system-for-pinterest-e4cb03a898d4) and [Manas](https://medium.com/@Pinterest_Engineering/manas-a-high-performing-customized-search-system-cf189f6ca40f).

## Caching and performance

- **Result cache** by normalised query, filters, locale and page. Zipfian traffic makes short TTLs (30 to 300 s) worthwhile. Personalised results break it, so cache the candidate set and personalise after.
- **Result caching has a ceiling.** In a year of Yahoo UK queries, 44% occurred only once, and even an infinite result cache reached only a 50% hit rate. A cache of posting lists for single *terms* could reach 95% ([Baeza-Yates, about 2011](http://nwds.cs.washington.edu/files/nwds/pdf/Distributed-WR.pdf)). Lessons that carry over:
  - Do not let one-off queries push out good entries. On that log an ideal policy hit 32 to 41%, plain LRU 18 to 27%. Admit by past frequency or query length: misses averaged 3.2 words, all queries 2.4.
  - A fixed cache of the most popular queries still worked well after a week, since popularity changes slowly.
  - For posting lists, cache by *query frequency ÷ list length*, not by frequency alone.
  - A 30% hit rate lifts capacity by 1 / 0.7, about 1.4 times. Size the backend for a cold cache anyway.
- **Filter and posting caches** inside the engine: keep common filters identical in form so they hit.
- **Hydration**: keep only searchable fields and IDs in the index, and load price and stock from a cache or KV store. This gives fresh values and a small index. Re-check hard constraints after hydration, since index values may be stale.
- **Load shedding order**: skip rerank, then facets, then query expansion, then lower-tier shards.
- **Cost of a query** is dominated by matched docs and features, so cut candidates first. Document order inside the index matters too: see eBay's result under "Dynamic pruning" in [the index file](inverted-index-and-bm25.md).
- **Predict the tier or site.** With a small fast tier and a large slow one, asking them in turn is slow, and asking both always is costly. Predicting which queries need the second gave 29% faster answers for 20% more cost in one worked example ([same talk](http://nwds.cs.washington.edu/files/nwds/pdf/Distributed-WR.pdf)).

## Availability

- Two independent clusters fed from the same log, traffic split between them, each able to take all of it. This also gives safe upgrades and index experiments.
- Store index artefacts and the change log so that either cluster can be rebuilt. **Know your rebuild time**: 500 M docs at 50,000 docs/s take 10^4 s, about 2.8 hours. If that is over your recovery target, keep snapshots plus replay from the snapshot offset.
- **Shadow before switching.** Dropbox sent live queries to the old and new engine together, showed only the old results, and logged both for comparison ([2018](https://dropbox.tech/machine-learning/architecture-of-nautilus-the-new-dropbox-search-engine)).
- Degraded mode: serve popular cached queries, or category browse from the database.

## Build or buy checkpoints

| Signal | Move |
|---|---|
| Under ~1 M docs, simple queries | Database full-text |
| Relevance matters, team of 1 to 3 | Hosted search or managed Elasticsearch |
| Engine CPU is mostly custom ranking | Separate ranking service, or Vespa |
| Cost of replicas indexing the same docs dominates | Offline segments or segment replication |
| Thousands of nodes and dedicated team | Own engine on Lucene or Tantivy |

[Palantir on indexing telemetry logs with Lucene](https://medium.com/palantir/indexing-and-querying-telemetry-logs-with-lucene-234c5ce3e5f3) and [eBay's architecture paper](http://www.cs.otago.ac.nz/homepages/andrew/papers/2017-8.pdf) show two ends of this range.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Deleted item reappears | Late update after the tombstone expired; `_reindex` from an old index | Longer version retention; rebuild from source |
| Search shows old price | Lag, or price cached in the index | Hydrate price; alert on lag |
| Backfill slows live traffic | Shared queue and nodes | Lanes, quotas, build on another cluster |
| Index slowly drifts | Swallowed bulk item errors | Per-item handling and reconciliation |
| Relevance drops with no deploy | Upstream feed lost a field | Data contracts; monitor null rate per field |
