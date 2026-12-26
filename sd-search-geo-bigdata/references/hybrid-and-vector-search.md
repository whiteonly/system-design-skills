# Hybrid and vector search

## When vectors help, and when they do not

| Query type | Lexical (BM25) | Dense vectors |
|---|---|---|
| IDs, SKUs, error codes, names | Strong | Weak, returns look-alikes |
| Synonyms, paraphrase, questions | Weak | Strong |
| Other languages, images | Needs translation or tags | Strong with a suitable model |
| Rare domain jargon | Strong | Weak unless fine-tuned |
| "No match" detection | Natural | Always returns k neighbours, relevant or not |

Default for a general product: **hybrid retrieval plus rerank**. Start lexical only if queries are mostly identifiers. Vector only is rarely right for text, and often right for images.

## Retrieval families

- **Bi-encoder (dense)**: one vector per passage, compared by dot product or cosine. Fast through ANN.
- **Learned sparse (SPLADE, ELSER)**: the model outputs weighted vocabulary terms stored in an inverted index. Explainable and good with rare terms, but longer postings and slower queries than BM25.
- **Late interaction (ColBERT)**: one vector per token, MaxSim scoring. Better quality, much more storage. Often used only as a reranker.
- **Cross-encoder**: reads query and document together. Best quality, no index possible, so reranking only.

## ANN index choices

Exact search costs n × d. For 1 M vectors × 768 dimensions that is about 0.77 billion multiply-adds, tens of milliseconds with SIMD on several cores. Under about 10^5 vectors, or after a selective filter, exact search is simplest and has perfect recall.

| Index | Idea | Strength | Weakness |
|---|---|---|---|
| HNSW | Layered proximity graph, greedy descent | Best latency at high recall, incremental inserts | RAM; random access; costly merges; deletes degrade it |
| IVF-Flat / IVF-PQ | Cluster, probe `nprobe` lists, optionally compress | Compact, fast build, disk friendly | Recall drops as data drifts from centroids; retrain |
| DiskANN (Vamana) | Graph on SSD, compressed vectors in RAM | Billions on few machines | SSD IOPS, build time |
| ScaNN / SOAR | Anisotropic quantisation on partitions | High throughput | Fewer hosts offer it |

**HNSW knobs**: `m` (links per node, 16 is common), `ef_construction` (build effort), `ef_search` or `num_candidates` (query effort). Raise the search knob first: it needs no rebuild. Plot recall@10 against latency on your data by comparing with exact results on about 1,000 queries.

### Memory sizing

For 10 M vectors of 768 dimensions:

| Part | Formula | Size |
|---|---|---|
| float32 vectors | n × d × 4 | 30.7 GB |
| int8 | n × (d + 4) | 7.7 GB |
| 1 bit plus ~14 bytes of corrections | n × (d/8 + 14) | 1.1 GB |
| HNSW links, m = 16 | n × 4 × 2m | 1.3 GB |

With 1-bit quantisation the graph is as large as the vectors. Full-precision vectors stay on disk for rescoring: fetch 3× to 5× k by quantised distance, then rescore. Keep the graph and quantised vectors in page cache, or latency jumps by an order of magnitude.

**Elasticsearch defaults** (checked in the docs, December 2026): `dense_vector` allows up to 4,096 dimensions, `m` = 16, `ef_construction` = 100. Float vectors default to `int8_hnsw` in 9.0. From 9.1 the default is `bbq_hnsw` at 384 or more dimensions and `int8_hnsw` below. From 9.4 it is `bbq_disk` when the licence allows. Set `index_options` explicitly so an upgrade does not change recall for new indexes.

## Filtered vector search

The hardest practical part. "Nearest 10 for tenant 42 in stock":

- **Post-filter**: search, then drop. Returns too few when the filter is selective: a 1% filter leaves about 1 of 100 candidates.
- **Pre-filter with exact scan**: compute the allowed set and brute-force it. Best when it is small (below roughly 10^4 to 10^5).
- **Filtered graph traversal**: walk the graph but collect only allowed nodes. Good at moderate selectivity. At low selectivity it visits a large share of the graph, so engines switch to an exact scan.
- **Partition by the filter**: index or namespace per tenant. Best for isolation and speed with few large tenants.

Elasticsearch puts the filter inside the `knn` clause (applied during search). A filter placed in the outer query or `post_filter` acts afterwards.

## Fusing lexical and vector results

Raw scores have different scales, so do not add them unnormalised.

**Reciprocal Rank Fusion**: `score(d) = Σ 1 / (k + rank_i(d))`, with k = 60 common.
Doc A ranks 1st and 10th: 1/61 + 1/70 = 0.0307. Doc B ranks 2nd and 3rd: 1/62 + 1/63 = 0.0320. B wins because both retrievers agree. RRF needs no training and is a solid first choice.

**Normalised weighted sum**: min-max or z-score per retriever, then `α·dense + (1−α)·lexical`. Can beat RRF when α is tuned on judged data, but is sensitive to outliers and changes when either retriever changes.

**Learned**: feed both scores and ranks as features to the ranker. Best when you already have one.

```json
POST products/_search
{ "retriever": { "rrf": {
    "rank_window_size": 100, "rank_constant": 60,
    "retrievers": [
      { "standard": { "query": { "multi_match": {
          "query": "waterproof trail shoes", "fields": ["title^3","body"] } },
          "filter": { "term": { "in_stock": true } } } },
      { "knn": { "field": "emb", "query_vector_builder": { "text_embedding": {
          "model_id": "my-e5", "model_text": "waterproof trail shoes" } },
          "k": 100, "num_candidates": 300,
          "filter": { "term": { "in_stock": true } } } } ] } } }
```

Repeat the filter in both branches. Forgetting one leaks filtered items, which is a security bug when the filter is a permission.

## Latency budget example (p95, 200 ms)

| Step | Budget |
|---|---|
| Query understanding | 10 ms |
| Embed the query (small model, cached) | 15 ms |
| BM25 and kNN in parallel | 40 ms |
| Fuse, fetch features | 15 ms |
| Cross-encoder on 50 candidates | 60 ms |
| Business rules, snippets | 20 ms |
| Margin | 40 ms |

On a deadline miss, skip the reranker first, then the vector branch. Never drop permission filters.

## Embedding operations

- **Chunking**: 200 to 500 tokens with slight overlap, split on structure. Store the parent ID and collapse to one hit per document.
- **Query and passage prefixes** (E5-style models) must match training. Omitting them costs recall silently.
- **Model change means a full re-embed.** Vectors from different models are not comparable. Store `embedding_model_version`, build a parallel field or index, backfill, evaluate, switch, delete. At 1,000 passages/s, 100 M passages take 10^5 s, about 28 hours.
- **Dimension reduction**: Matryoshka-trained models tolerate truncation. Others do not.
- **Cost driver** is usually RAM for the index, not model calls.

## Dedicated vector database or existing engine?

| Situation | Choose |
|---|---|
| Already on Postgres, under a few million vectors, need joins and transactions | `pgvector` |
| Need BM25, facets and vectors together | Elasticsearch, OpenSearch or Vespa |
| Vector-first, hundreds of millions or more, simple filters | Dedicated engine (Milvus, Qdrant, Pinecone and others) |
| Cold, huge, latency-tolerant | Index on object storage |
| Need custom multi-phase ranking on tensors | Vespa |

## Failure modes and monitoring

| Symptom | Cause | Fix |
|---|---|---|
| Recall decays over weeks | Deletes in HNSW, IVF drift | Merge or rebuild; schedule recall checks |
| p99 spike after restart or merge | Vectors not in page cache | Preload, warm-up queries |
| Exact product code not found | Dense only | Add lexical and an exact-match boost |
| Nonsense results for nonsense queries | kNN always returns k | Similarity floor calibrated per model, or reranker threshold |
| Fewer than k results | Post-filtering | Filter during search |
| Indexing slows sharply | Graph rebuilt on merges | Larger segments, bulk load then build, GPU build |

Monitor recall@k against exact search on a sampled query set, embedding latency, share of results contributed by each retriever, and page-cache hit rate.

## Level 5 pointers

Malkov and Yashunin (HNSW); Jégou et al. (product quantisation); Subramanya et al. (DiskANN); Gao and Long (RaBitQ, the basis of recent 1-bit methods); Khattab and Zaharia (ColBERT); Cormack et al. (RRF); ann-benchmarks and BEIR. Open problems: filtered ANN with guarantees, streaming updates without recall loss, theoretical limits of single-vector embeddings.
