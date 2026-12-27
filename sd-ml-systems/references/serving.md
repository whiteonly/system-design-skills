# Serving models: batch, online, streaming, edge

Contents: Choosing a mode · Online architecture · Capacity · Batching on accelerators · Making models faster · Vector search · Edge · Low confidence and fallback · Release and rollback · Cost · Monitoring and failures

LLM serving, multi-GPU inference and token cost are in [LLM internals](llm-internals.md).

## Choosing a mode

| Mode | Fits when | Cost |
|---|---|---|
| **Batch precompute** to a key-value store | Inputs known ahead, keys enumerable, hours-old is fine | Computes predictions nobody reads; no reaction to the session |
| **Online request** | Input known only now, or freshness changes the answer | Latency budget, idle capacity |
| **Streaming** | React to events, not to requests (fraud alerts, notifications) | State and ordering |
| **Edge** | Privacy, offline, very low latency, or zero marginal server cost | Small models, slow updates, weak visibility |
| **Hybrid** | Heavy part precomputed, light part online | Two paths to keep consistent |

Hybrid is the common end state: item embeddings and candidates offline, user state streaming, final ranking online.

Is precompute cheaper? 50M users nightly at 2,000 predictions/s per machine takes 25,000 s, about 7 machine-hours. If only 5M users arrive, online scoring needs 5M × visits. Precompute wins for expensive models and high repeat visits; online wins for sparse visits or huge key spaces.

**Embedding the model**: in-process library (lowest latency, coupled releases and language), sidecar, or separate service (independent scaling, GPUs, one extra hop). Small trees in-process are often sub-millisecond, so a network hop would dominate.

## Online architecture

```
request -> gateway -> prediction service
              1. validate, assign experiment arm
              2. fetch features in parallel (timeout, defaults)
              3. transform (same code or graph as training)
              4. score (local model or model server, batched)
              5. calibrate, apply threshold and business rules
              6. respond; log asynchronously
           fallback: cached score -> simple model -> static rule
```

Budget for 100 ms p99: network and gateway 15, features 25, model 35, rules 5, margin 20. Set a deadline at each step from what remains, not a fixed value.

Package the transform with the model (one exported graph, or one versioned artefact with both). A model id must pin weights, preprocessing, feature list, threshold and calibration.

**Prove the packages agree.** Moving a model between runtimes breaks it in small ways. At [Yelp (2020)](https://engineeringblog.yelp.com/2020/07/ML-platform-overview.html) a gradient-boosted model received 64-bit floats although the library works in 32-bit. The tiny difference fell on an encoded category, next to split points, and about 35% of rows got near-random predictions. Nothing crashed. Libraries also disagree on whether zero means "missing" in sparse input. Test for it:

- Run real production models on real rows through *every* runtime you support and require equal output, not just a small average error.
- Compare per row and report the share that differ. A mean hides a third of rows going wrong.
- Fix the number type, the missing-value marker and the category encoding in the model's contract.

```yaml
model: fraud-score
version: 2026-12-20.3
artifact: s3://models/fraud-score/2026-12-20.3/
features: [txn_count_5m@2, amount_zscore@4, device_age_days@1]
threshold: {block: 0.92, review: 0.35}
calibration: isotonic_v7
fallback: fraud-rules@118
slo: {p99_ms: 40, availability: 99.95}
training_snapshot: checkout_labels@8842
```

## Capacity

Concurrency = rate × latency (Little's law). 3,000 requests/s at 20 ms needs 60 in flight. With 8 worker threads per CPU host at 60% target use: 60 / (8 × 0.6) = 12.5, so 13 hosts plus zone-failure headroom.

Accelerator: a batch of 32 takes 12 ms, so the ceiling is 2,667/s. Target 60%: 1,600/s. For 3,000/s: 2 devices, 3 with one spare.

Scale on concurrency or queue depth, not on GPU utilisation: utilisation reports that a kernel was running, not how full the device is. Model load time (minutes for large weights) makes reactive scaling late, so keep warm spares, cache weights on the node, and scale on forecast.

## Batching on accelerators

Dynamic batching waits up to `max_wait` for up to `max_batch`:

- Low traffic: adds up to `max_wait` to every request.
- High traffic: batches fill at once, throughput rises.
- Rule: `max_wait` at about 10-20% of the latency budget; pick `max_batch` at the knee of the measured throughput curve.
- Bucket by length so short inputs aren't padded to the longest one.
- Drop requests whose deadline has passed before they reach the device. Otherwise overload fills the queue with work nobody is waiting for.

## Making models faster

Profile first: preprocessing or feature fetch is often larger than the model.

| Technique | Typical effect | Caution |
|---|---|---|
| Score fewer items | Linear | Check recall of the earlier stage |
| Graph export and compile (ONNX Runtime, TensorRT, `torch.compile`) | Often 1.5-3× | Operator gaps; verify output parity |
| fp16 or bf16 | About 2× less memory | |
| int8 post-training quantisation | 4× smaller than fp32, faster on CPU | Calibrate on real data; check slices |
| Quantisation-aware training | Recovers lost accuracy | Extra training |
| Distillation | 2-10× smaller | Needs unlabelled traffic and a teacher |
| Structured pruning | Moderate | Unstructured sparsity seldom speeds up GPUs |
| Caching results | Hit rate | Key must include model version and every input that matters |
| Early exit, cascades | Large when most inputs are easy | Calibrated confidence needed |

Cascade arithmetic: a 2 ms model settles 90%, a 50 ms model handles the rest: mean = 2 + 0.1 × 50 = 7 ms. The p99 is still 52 ms.

**Check thread settings before buying machines.** Dropbox ran one single-threaded sandbox per core for text recognition, but TensorFlow inside each used all cores by default. The context switching ate the machine; turning multi-threading off gave about 3 times the throughput ([2018](https://dropbox.tech/machine-learning/using-machine-learning-to-index-text-from-billions-of-images)). Next came the number of pre-started workers per core, vector instructions (AVX2), ahead-of-time compilation (XLA), and only then a smaller model. Work in that order, from configuration inwards, on replayed real traffic with each sub-service measured alone. Rule: processes × threads per process ≤ cores.

**Keep the model out of the business service.** Dropbox first loaded its billing model inside the payments platform. Dependencies bloated the service and a prediction took about two minutes on average. A shared prediction service brought 99% of requests under 300 ms and let the two teams release separately ([2021](https://dropbox.tech/machine-learning/optimizing-payments-with-machine-learning)).

## Vector search

Used by retrieval in search, recommendation and RAG. Engine internals belong to `sd-search-geo-bigdata`; the ML decisions are here.

100M vectors × 768 dimensions:

| Representation | Size |
|---|---|
| float32 | 307 GB |
| int8 | 77 GB |
| Product quantisation, 64 bytes plus 8-byte id | 7.2 GB |
| HNSW links at M = 32 (about 64 neighbours × 4 bytes) | +25.6 GB |

| Index | Choose for |
|---|---|
| Exact | Under about 100,000 vectors, very selective filters, or ground truth for measuring recall |
| HNSW | Low latency, high recall, fits in RAM; deletes and rebuilds are awkward |
| IVF with PQ | Very large, memory-limited; rerank top results with full vectors |
| Disk-based graph | Billions on SSD, slightly more latency |

- Report recall@k against exact search at your p99, not latency alone.
- Tune: HNSW `ef_search`, IVF `nprobe`. Higher gives better recall and more time.
- **Filters**: filtering after search returns too few results when the filter is selective; use filtered search or partition by the common filter.
- **Embedding model upgrades**: vectors from different models aren't comparable. Re-embed everything into a new index, run both, switch the query encoder and index together.
- Match metric to training: cosine needs normalised vectors for inner-product indexes.

**How compression works, with Flickr's numbers** ([2017](https://code.flickr.net/2017/03/07/introducing-similarity-search-at-flickr/)). One billion vectors of 256 floats take 1 TB. Product quantisation cuts each vector into 8 pieces and replaces each piece by the number of its nearest of 256 centroids: 8 bytes per vector, so 8 GB. Distances become 8 table look-ups. The same trick makes the coarse index cheap: instead of comparing a query with 1M cluster centres, cluster the two halves separately with 1,000 centres each. That still gives 1M cells for 2,000 half-length comparisons, 1,000 times less work. Pieces are treated as independent, so rotate the data first to spread variance evenly (OPQ); Flickr's choice, LOPQ, fits one rotation per coarse cell.

**HNSW or ScaNN: eBay's measurements** ([2023](https://tech.ebayinc.com/engineering/ebays-blazingly-fast-billion-scale-vector-similarity-engine/)), on its own listings:

| | HNSW | ScaNN (partitions plus quantisation) |
|---|---|---|
| Build time | Slower | Usually faster |
| Long vectors | Better trade-off | |
| Large k | Search slows, quality holds | Rescoring at full precision becomes the bottleneck |
| Constant updates | Recall falls unless the index is maintained regularly | Loses less recall; set the maximum size in advance to avoid costly reallocation |
| Memory | Similar on both; grows linearly with rows and dimensions; 8-bit uses far less than 32-bit | |

Serving shape: index built in shards by batch workers, copied to shared storage, loaded in the background and swapped in memory without downtime; a stream adds, changes and removes listings within seconds; a gateway asks every shard and merges. The shard-map service is off the request path, so search continues on the old map if it fails. Reported latency is under 25 ms at p95 for the engine in general, and 12 ms at p95 for the 1.7-billion-listing index with k = 200.

Filtering with selective conditions: see "Nearest neighbours under filters" in [recommendation](recommendation-and-ranking.md).

## Edge

| Server | Device |
|---|---|
| Large models, instant updates, full logging | Private, offline, no round trip |
| Network delay, server cost, data leaves the device | Battery, heat, memory, app size, thousands of hardware variants |

Design points:

- Budget: model size (tens of MB is comfortable for an app), RAM, sustained rather than peak speed since phones throttle, wake-ups per hour.
- Convert to Core ML, LiteRT (formerly TensorFlow Lite) or ONNX Runtime Mobile; int8 by default; test on the slowest supported device.
- Ship weights separately from the app, signed, with staged rollout, kill switch and a bundled fallback. Expect old versions to live for months.
- Telemetry: opt-in, aggregated, no raw inputs. Federated learning and secure aggregation train without collecting raw data but are costly to operate; see [privacy](responsible-ml.md).
- Assume weights will be extracted. Don't put secrets or sole abuse defences there.
- Split designs work well: a small always-on model gates a bigger one on device or server, as in wake words.

## Low confidence and fallback

- Confidence is only usable if calibrated. Deep models are often overconfident on unfamiliar input, so add a distance or density check for out-of-distribution data.
- Choices when unsure: abstain, ask for more input, show several options, send to a person, use a safer default. Pick by the cost of a wrong answer.
- Plot coverage against accuracy: "at 80% automation the error rate is 1%; at 95% it is 4%". It lets the business choose the threshold.
- Size the human queue: 100,000 items a day, 5% uncertain, 2 minutes each = 10,000 minutes = 167 hours, about 28 people at 6 productive hours.
- Every dependency failure needs a decided answer: fail open (recommendations: show popular) or fail closed (large payment: review).

## Release and rollback

Registry stages with automated gates; shadow; canary by user hash; compare score distribution, latency and errors before widening. Keep the previous version loaded or quickly loadable. Roll back model, features and threshold as one unit. When a model's score scale changes, every downstream threshold breaks, so publish calibrated scores or version the score.

## Cost

Cost per 1,000 predictions = hourly machine price / (predictions per hour / 1,000) / utilisation. Utilisation is usually the largest lever: a GPU at 10% use costs ten times its benchmark. Share devices between models, move batch work to off-peak hours, use CPUs for small models.

## Monitoring and failures

Watch request rate, p50/p95/p99 by stage, batch size, queue wait, timeouts, fallback rate, default-feature rate, score histogram, device memory. Drift and quality are in [monitoring](monitoring-and-retraining.md).

| Symptom | Cause | Fix |
|---|---|---|
| p99 spikes, p50 fine | Fan-out, garbage collection, large batch wait | Hedge or cap feature calls, bound queue |
| Latency climbs until collapse | Unbounded queue under overload | Deadlines, shedding, fallback model |
| New host slow for minutes | Cold weights, JIT compile | Warm-up requests before readiness |
| Scores differ from notebook | Preprocessing, float width, missing-value marker or library version | Per-row parity test in CI, on real rows |
| Low GPU use, high latency | CPU preprocessing or no batching | Move decoding, enable batching |
