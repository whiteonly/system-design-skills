# Inverted index, analysis and BM25

How a text search engine works inside. Lucene is the reference implementation because Elasticsearch, OpenSearch and Solr all sit on it.

## How a search engine works end to end

| Stage | Work | Typical design question |
|---|---|---|
| Acquire | Crawl the web, or consume changes from a system of record | Freshness, completeness, dedupe |
| Process | Parse, detect language, extract fields, enrich, compute static quality signals | Where enrichment runs; how a rule change is reprocessed |
| Index | Build the inverted index, column values, stored fields, vectors | Shards, segment merging, rebuild time |
| Understand the query | Normalise, spell-correct, segment, expand synonyms, detect intent and filters | Rewrite aggressiveness against precision |
| Retrieve | Cheaply find hundreds to thousands of candidates per shard | Recall, tail latency |
| Rank | Score candidates in stages, each costlier on fewer items | Quality against milliseconds |
| Blend and serve | Merge verticals, apply business rules, facets, snippets | Explainability, caching |

The funnel is the core idea. A web-scale query might match 10^7 documents, score 10^4 with BM25 plus static signals, rerank 10^2 with a heavy model, and show 10. Quality lost at retrieval cannot be recovered by ranking.

## The inverted index

A forward index maps document to terms. An inverted index maps each term to a **postings list**: the sorted IDs of documents containing it, optionally with term frequency, positions, offsets and payloads.

```
doc1: "red running shoes"     term      df  postings (doc:tf[positions])
doc2: "running a red light"   light     1   2:1[3]
doc3: "blue shoes"            red       2   1:1[0] 2:1[2]
                              running   2   1:1[1] 2:1[0]
                              shoes     2   1:1[2] 3:1[1]
```

- `red AND shoes` intersects sorted lists. Lead with the rarest term and skip through the others: cost is near (rarest list × number of terms), not the sum of all lists.
- `"red shoes"` as a phrase intersects first, then checks positions. That is several times the cost of the AND, so index bigrams (shingles) if phrase queries dominate.
- Positions are often the largest part of the index. Turn them off (`index_options: freqs` or `docs`) on fields that never need phrases.

### Physical structures in a Lucene segment

| Structure | Holds | Used for |
|---|---|---|
| Term dictionary: block tree plus FST index | Sorted terms in blocks; a finite state transducer over prefixes locates the block | Term, prefix and range lookup |
| Postings | Doc IDs delta-encoded in fixed-size blocks (128 for years; newer Lucene versions use larger ones), bit-packed for SIMD, with skip data and per-block score upper bounds | Matching and scoring |
| Norms | One byte per doc and field: lossy field length | BM25 length normalisation |
| Doc values | Column store, doc ID to value | Sorting, aggregations, scripts |
| Stored fields | Compressed row blocks (`_source`) | Returning hits |
| BKD tree | Points in blocks, split by dimension | Numeric, date and geo ranges |
| Vectors plus HNSW graph | Dense embeddings | kNN, see [hybrid and vector search](hybrid-and-vector-search.md) |
| Live docs | Bitmap of non-deleted docs | Hiding deletes |

> **Source correction.** One source says the term dictionary is built with an LSM tree. Not so: the dictionary is a block tree with an FST index. What resembles an LSM tree is the *segment lifecycle*: immutable files are flushed, then merged in the background. Unlike an LSM key-value store, Lucene does not resolve versions by key at read time. An update marks the old doc deleted and writes a new one.

### Segment lifecycle and its consequences

1. New docs go to an in-memory buffer (not searchable yet).
2. **Refresh** writes a segment and opens it for search. Cheap, no fsync. This is why search is *near* real time.
3. **Flush/commit** fsyncs segments. A write-ahead log (the Elasticsearch translog) covers the gap.
4. **Merge** rewrites several segments into one and drops deleted docs.

Consequences to design around:

- Every update is a full reindex of that document. A field that changes each second (view count) attached to a 50 KB document causes heavy write amplification. Keep fast-changing signals outside, or in updatable doc values where the engine supports them.
- Deleted docs still use disk and still count in document frequency until merged, so scores can shift slightly after merges.
- Small refresh interval means many small segments, more merging and slower queries.
- Immutable segments cache well in the OS page cache. This is why search nodes need free RAM beyond the heap.

## Analysis: turning text into terms

Pipeline: **char filters** (strip HTML, map characters) → **tokenizer** (split) → **token filters** (lowercase, fold accents, stem, synonyms, n-grams). Index-time and query-time analysis must produce compatible terms. A mismatch is the most common reason a document "obviously there" is not found.

| Choice | Gains | Costs |
|---|---|---|
| Light stemming (`light_english`, KStem) | Recall for plurals | Few false merges |
| Porter stemming | More recall | `universe` and `university` collapse together |
| Lemmatisation | Accurate forms | Slow, needs language models |
| Stop-word removal | Smaller index | Breaks "to be or not to be", "The Who". Block-max pruning makes common terms cheap, so usually keep them |
| Edge n-grams | Instant prefix match | Index grows several times; use a plain analyzer at query time |
| Trigrams | Substring and code search | Large postings; verify candidates against the text |
| Phonetic (Metaphone and similar) | Transliteration and names | Many false positives; score low. Flipkart's [Indian phonetics work](https://blog.flipkart.tech/adapting-search-to-indian-phonetics-cdbe65259686) is on this problem |
| ICU or dictionary segmentation (Kuromoji, Nori, IK) | Chinese, Japanese, Korean and Thai have no spaces | Dictionary upkeep; bigrams are the fallback |

**Multi-field pattern**: index the same value several ways, then weight them.

```json
"title": {
  "type": "text", "analyzer": "english",
  "fields": {
    "exact":  { "type": "text", "analyzer": "standard" },
    "prefix": { "type": "text", "analyzer": "edge_2_15", "search_analyzer": "standard" },
    "raw":    { "type": "keyword", "ignore_above": 256, "normalizer": "lower" }
  }
}
```

**Identifiers** (SKU `AB-1234/X`, emails, versions) need their own field and tokenizer. Standard tokenizers split them unpredictably.

**Multilingual**: one field per language (`title.en`, `title.de`) with detection at index time, or an index per language when corpora barely overlap. Mixing languages in one field distorts document frequency ("die" in German and English).

**Synonyms**: apply at query time (`synonym_graph`) so changes need no reindex. Expand one way when the relation is one way: `ipad => tablet` as a down-weighted expansion, never the reverse. Multi-word synonyms need the graph variant to keep phrase positions right.

**Turn every query into a prefix problem.** The term dictionary is sorted, so finding terms by prefix is logarithmic, while finding a substring means scanning all terms. The craft is choosing index terms so that the user's query becomes a prefix or exact lookup ([Brasetvik, 2013](https://www.elastic.co/blog/found-elasticsearch-from-the-bottom-up)):

| Need | Index this |
|---|---|
| Ends with "tastic" | The reversed term, searched by its reversed prefix |
| Contains "ours" | n-grams: `our`, `urs` |
| Part of a compound word (German, Norwegian) | The parts, by a decompounding filter |
| Near a point | Geohash or cell ID; a longer prefix is a smaller area |
| Sounds like "Smith" | Phonetic codes |

If a query type has no such transformation, expect it to be slow.

## BM25

For query q and document d:

```
score = Σ  IDF(t) · tf·(k1+1) / ( tf + k1·(1 − b + b·|d|/avgdl) )
IDF(t) = ln( 1 + (N − df + 0.5) / (df + 0.5) )
```

- `k1` (default 1.2) sets how fast repeated terms stop helping. `b` (default 0.75) sets how much long documents are penalised.
- Lucene drops the constant `(k1+1)` factor since version 8. Ranking is unchanged but absolute scores differ from the textbook.

Worked example, N = 1,000,000, avgdl = 100, textbook form:

| Term df | tf | Length | IDF | TF part | Score |
|---|---|---|---|---|---|
| 100 | 1 | 100 | 9.21 | 1.00 | 9.21 |
| 100 | 3 | 100 | 9.21 | 1.57 | 14.47 |
| 100 | 10 | 100 | 9.21 | 1.96 | 18.08 |
| 100 | 3 | 400 | 9.21 | 0.96 | 8.81 |
| 100,000 | 1 | 100 | 2.30 | 1.00 | 2.30 |

Read off: ten mentions are worth about twice one mention, not ten times. Being four times the average length cancels three mentions. A rare term outweighs a common one about 4:1.

**Tuning.** Titles and short fields: `b` near 0 to 0.3, because length says little. Long mixed documents: `b` 0.75 or above. Tune with a judged query set, not by eye.

**Multi-field scoring.** Adding BM25 per field rewards the same word appearing in title and body more than two different words matching. Use BM25F (`combined_fields` in Elasticsearch, which pools statistics across fields) or `cross_fields` for names and addresses, and `best_fields` (dis_max with a small `tie_breaker`) when fields compete.

**Scores are not comparable** across queries, indexes or shards with different statistics. Never set a global "minimum score 5" cut-off. On small or skewed shards, local IDF skews ranking; fix with fewer shards or a global-statistics pre-phase (`dfs_query_then_fetch`).

## Dynamic pruning: why top 10 is cheap

Scoring all matches of a common word would be slow. **MaxScore**, **WAND** and **Block-Max WAND** keep the current k-th best score θ and an upper bound per term (or per 128-doc block). Any block whose bounds sum to less than θ is skipped unread.

Pruning is lost when:
- the exact hit count is requested (`track_total_hits: true`); use a capped count, "10,000+";
- aggregations need every match, so run facets as a separate, cached or sampled request;
- you sort by a field with no index sort or BKD-based skipping;
- a script score has no upper bound, so use it only in a rescore phase over the top N;
- k is huge, as in deep paging.

**Sorting by category.** eBay (2018) gave items of one category neighbouring doc IDs and compared this with random IDs on 12 M items ([post](https://www.ebayinc.com/stories/blogs/tech/making-e-commerce-search-faster/)):

| Production-like queries | Random | By category |
|---|---|---|
| Mean latency | 22.43 ms | 16.4 ms (−27%) |
| p95 | 57 ms | 30.2 ms (−47%) |
| p99 | 375 ms | 224 ms (−40%) |
| Index size (unit not given) | 29.67 | 28.72 (−3.2%) |

Matches of a multi-word query cluster in a few categories, so more postings are skipped together and CPU caches hit more often. User queries limited to a category gained most (mean −55%), but unrestricted ones gained as well (−47%). The baseline was random; if you already index in a meaningful order, expect less. In Elasticsearch, use `index.sort.field` with a low-cardinality field, at some cost in indexing speed (recalled).

**Index sorting and tiering.** Order docs by static quality or recency and stop early once enough good hits are found. This works only if the static order agrees roughly with the final score. Web engines go further: a small tier 1 of high-quality documents answers most queries, and lower tiers are consulted only when it returns too little.

**Two orders for two kinds of query.** One posting list has one order, and queries want two. Google is described ([September 2024 overview](https://newsletter.systemdesign.one/p/search-engine-architecture)) as keeping both:

| Postings sorted by | Good for | Bad for |
|---|---|---|
| Rank of the word in the document | One-word queries: read the first k and stop. Asked first, answers most queries | Intersection: two lists in different orders cannot be merged in one pass |
| Document ID | Multi-word queries: walk the lists in step | Early stopping: the best document may be last |

The price is a second copy of the postings. Block-max pruning, above, gets much of both from document-ID order alone, which is why Lucene keeps one. Consider a separate ranked list only for a few very frequent single terms, as a cache of their top results.

The same overview is a compact picture of the remaining parts: a lexicon in memory maps words to IDs and helps correct spelling; a document server, partitioned by document ID like the index, supplies titles and snippets after ranking; near-duplicates are grouped and one canonical page is shown.

> Source correction: the overview mixes two eras. URLserver, lexicon and sorting a forward index into an inverted one come from the 1998 research paper; JavaScript rendering and language models are recent. Use it to learn the roles, not as today's architecture.

## Sharding: by document or by term

| | Document partitioned (nearly everyone) | Term partitioned |
|---|---|---|
| Query | Fan out to every shard, merge top k | Only shards owning the query terms |
| Write | One shard | Many shards per document |
| Failure | Lose a slice of results | Lose whole terms |
| Load | Even | Hot terms make hot shards |
| Weak point | Tail latency grows with fan-out | Long postings shipped over the network |

Fan-out tail: if each shard answers within its p99 99% of the time, a query touching 100 shards meets at least one slow shard with probability 1 − 0.99^100 ≈ 63%. Remedies: fewer, larger shards, routing by tenant, hedged requests, a deadline with partial results, replica selection by observed latency.

**Capacity example**, from a Yahoo Research talk of about 2011 on [distributed web search](http://nwds.cs.washington.edu/files/nwds/pdf/Distributed-WR.pdf). Data size sets the shards and load sets the copies: 20 billion pages are at least 100 TB of text, so an in-memory index needs about 10,000 machines. If one such cluster answers 1,000 queries/s, average load is 4,000/s, and peak plus spare is a factor of 3, you need 12 copies, or 120,000 machines. The machine figures are old; the method still holds.

The talk's next step is several regional sites. Each indexes documents its users want and forwards a query only if another site's best possible score could enter the local top results. In their simulation five sites cost less than one central site only with enough locality, helped by caching and by replicating popular documents. Without that, they cost up to 48% more.

## Failure modes

| Symptom | Likely cause | Fix |
|---|---|---|
| Document exists but no match | Analyzer mismatch; not refreshed; value over `ignore_above`; dropped by a mapping error | Run `_analyze` on both sides, then explain on the doc |
| Same query, different order on reload | Replicas hold different deleted docs, so different IDF; ties unbroken | Send a stable `preference`; add an ID tie-breaker |
| Slow only for common words | Pruning disabled | Drop exact totals; move facets out |
| Wildcard `*foo*` very slow | Whole term dictionary scanned | `wildcard` field type or trigrams |
| Index far larger than source | n-grams, multi-fields, positions, `_source` | Audit per-field disk usage |

## Level 5 pointers

- Robertson and Zaragoza on BM25 and beyond; Broder et al. on WAND; Ding and Suel on block-max indexes.
- Manning, Raghavan and Schütze, *Introduction to Information Retrieval* (free online).
- Lucene source: `BlockMaxConjunctionScorer`, `Lucene*PostingsFormat`, `BlockTreeTermsWriter`. Class names move between versions.
- Open areas: learned sparse retrieval on classic postings (SPLADE), learned index compression, SIMD-first posting formats.
