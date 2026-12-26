# Relevance, query understanding and autocomplete

Covers making results good and proving it, plus typeahead and spelling. Model training belongs to sd-ml-systems. This file covers the search side of that contract.

## Measure before tuning

**Judged set.** Sample 200 to 1,000 real queries stratified by head, torso and tail. Grade the top results 0 to 3, by experts, crowd raters, or an LLM checked against human labels on a subset. Without this, each fix silently breaks other queries.

| Metric | Answers | Use when |
|---|---|---|
| Recall@k | Did retrieval find the relevant docs? | Tuning candidate generation (k = 100 to 1,000) |
| Precision@k | How clean is the first screen? | Filters, legal, e-commerce |
| MRR | How high is the first good answer? | Navigational or question search |
| NDCG@10 | Is the graded ordering right? | Default ranking metric |

`DCG = Σ (2^grade − 1) / log2(position + 1)`, and NDCG divides by the DCG of the ideal order. Grades `[3,0,2,1]` give 8.93 against an ideal 9.39, so NDCG = 0.95.

**Online metrics**: click-through at top positions, reformulation rate, abandonment, zero-result rate, time to a long click, conversion per search. Watch **zero-result rate** and **reformulation rate** first: they point at recall failures directly.

**Interleaving** mixes two rankers in one result list and credits clicks to each. It needs far fewer sessions than an A/B test to detect a ranking preference, but does not measure revenue or long-term effects. Use it to screen, then confirm with an A/B test ([experimentation](experimentation-platforms.md)).

**Click bias.** Users click what is on top. Raw clicks as labels teach the model to copy the old ranker. Correct with inverse propensity weighting, or a little randomisation in lower positions.

## Relevance tuning order

Work cheap to costly, and stop when the metric target is met.

1. **Fix matching**: analyzers, identifier fields, missing documents. Most "bad ranking" reports are recall bugs.
2. **Structure the query**: exact title above phrase above all terms above some terms. Set `minimum_should_match` such as `2<75%`.
3. **Field weights**: title 3 to 5, tags 2, body 1 as a starting point, then tune against the judged set.
4. **Static signals**: popularity, quality, freshness, availability. Combine with saturation, not raw values.
5. **Synonyms and spelling** mined from logs.
6. **Hybrid retrieval** for vocabulary mismatch.
7. **Learning to rank**, then a cross-encoder on the top 50 to 200.
8. **Personalisation** last. It hides base ranking bugs and lowers cache hit rate.

Combining signals safely:

```
final = bm25 · (1 + w1 · pop/(pop + c1)) · exp(−ln2 · age_days / half_life)
```

`pop/(pop+c)` saturates, so a viral item cannot bury exact matches. Set `c` near the median popularity. Adding a raw count to BM25 (`bm25 + views`) lets views erase relevance entirely.

Filters (price, tenant, in stock) go in filter context: no scoring, cacheable. Hard rules (hide banned items) are filters, never low scores.

## Query understanding

`"cheap nike runing shoes size 10 under $80"` becomes:

| Step | Output |
|---|---|
| Normalise | Lowercase, Unicode NFKC, trim |
| Spell-correct | `runing` → `running` |
| Entity and attribute tagging | brand=Nike, category=running shoes, size=10, price<80 |
| Intent and category classification | Product search, footwear 0.97 |
| Relax or expand | sneakers, trainers at lower weight |
| Structured query | Filters on size and price, boost on brand and category, text on what is left |

Rules and dictionaries built from catalogue data handle the head. A sequence tagger or a small LLM handles the tail; cache its results by normalised query, because query distributions are Zipfian. Treat inferred filters as boosts unless confidence is high: a wrong hard filter produces zero results.

**Relaxation ladder on few results**: drop optional terms, then widen filters and tell the user, then semantic neighbours, then popular items labelled as suggestions.

TripAdvisor describes its approach in [query understanding](https://www.tripadvisor.com/engineering/query-understanding-at-tripadvisor/).

## Spelling correction

Choose `argmax P(intended) · P(typed | intended)`: a language model over your own query log times an error model.

- Candidates: edit distance 1 or 2 through a Levenshtein automaton over the term dictionary, or **SymSpell** (precompute deletions, then hash lookups; fast with more memory).
- About 80% of typing errors are one edit away, the classic finding by Damerau. Allow distance 1 for 3 to 5 letters and 2 above that; Elasticsearch `fuzziness: AUTO` does this.
- Mine corrections from sessions: query A, no click, then query B within seconds and a click.
- Learn from your own corpus. A general dictionary "corrects" brand names. Never correct a term that has healthy results.
- UI: auto-apply only at high confidence and with "search instead for...". Otherwise "did you mean".

**Case: Canva, 2019** ([post](https://product.canva.com/building-a-data-driven-autocorrection-system/)). Listing every possible typo is hopeless: replacements alone give an 11-letter word 11 × 25 = 275 variants. Canva mined real ones from its logs:

1. Within a session, form all ordered pairs of an earlier and a later query.
2. Keep a pair if the edit distance is 1 to 3 and the later query converts better (conversions ÷ searches).
3. Drop pairs seen only once in a month.

Two months of logs gave about 32,000 corrections for one locale, including seasonal terms, with no manual list. Users rejected 0.1 to 1% of corrections. The plan was to use rejections to turn a correction into a suggestion, then remove it. The known weak spot is a valid word "corrected" to a more popular one, such as `cat` → `cot`, so also require that the original query has poor results. It needs enough traffic: small sites should start from a dictionary plus their catalogue terms.

## Autocomplete

**Requirements**: p99 server time below roughly 50 ms so the total feels instant (about 100 ms), prefix matching, ranking by popularity, fresh trends, safe suggestions.

**Load**: 10 M daily users × 5 searches × 4 requests per search (after debounce) = 200 M requests a day ≈ 2,300/s average, perhaps 7,000/s at a 3× peak. Client debounce (100 to 200 ms), cancelling stale requests, and prefix caching remove most of it.

| Approach | Strength | Weakness | Pick when |
|---|---|---|---|
| Trie with top k cached at each node | O(prefix length) reads | Memory; updates touch every ancestor | Suggestions are popular queries |
| FST (Lucene completion suggester) | Very compact, in memory | Rebuilt per segment; prefix only; limited filtering | Moderate set, few filters |
| Edge n-grams in the main index | Filters, mid-word matches, full scoring | Larger index, slower | Suggesting entities with permissions or stock |
| Key-value `prefix → top k` | Simple, cacheable at the CDN | Precompute; storage grows with prefixes | Huge read rate, global list |
| `ZRANGEBYLEX` in Redis | Trivial | No ranking by popularity | Prototype |

**Reference design (popular queries)**

```
query log → stream → hourly counts with time decay → filter (blocklist, min users, PII)
         → builder: top 10 per prefix up to length ~20 → versioned snapshot to object store
servers: load snapshot in memory, atomic swap; small real-time trending overlay merged at read
client: debounce, local cache, drop out-of-order responses
```

- **Decay**: `score = Σ count_hour · 2^(−age_h / half_life)`. Use a half-life of days for evergreen products and hours for news.
- **Partition** by prefix hash, not first letter: `s` is far hotter than `x`. Often the whole snapshot fits on each server, so replicate instead of sharding.
- **Privacy**: only suggest queries typed by at least N distinct users, or someone's private text appears to strangers. Strip emails, phones and IDs.
- **Abuse**: bots can push phrases. Count distinct users, not requests, and keep a fast manual kill list outside the snapshot build.
- **Ranking**: popularity prior, then personal recent searches, location and session context, then diversity (not ten variants of one query).
- **Metrics**: acceptance rate, mean reciprocal rank of the accepted suggestion, characters saved, zero-result rate after acceptance.

Traveloka's two-part [autocomplete series](https://medium.com/traveloka-engineering/high-quality-autocomplete-search-part-2-d5b15bb0dadf) is a practical case.

## Learning to rank, from the search side

- **Feature logging**: log features at serving time with the query. Recomputing them later leaks future data and causes training-serving skew.
- **Models**: LambdaMART on 50 to 500 features is a strong, cheap baseline. Cross-encoders add quality at roughly tens of milliseconds for 50 to 100 candidates on a GPU.
- **Placement**: first pass per shard (linear or BM25), rescore top N per shard with trees, then a global rerank in a separate service with a hard deadline that falls back to first-pass order.
- **Guardrail**: test that exact-match navigational queries still return the target at position 1.

**Case: Slack, 2017** ([post](https://slack.engineering/search-at-slack-431f8c80619e)). In workplace search each user has a private corpus and queries rarely repeat, so click statistics per query do not exist. Slack learned from *pairs within one search* instead: a clicked message against its neighbours just above and below.

- **Position bias**: each position got about 30% more clicks than the next, and the first models simply relearned the old order. They oversampled clicks from lower positions and paired in both directions. They call this imperfect, since the message below may never have been seen.
- **Two stages**: Solr sorts by a few cheap features, then the application reranks with all of them. The model was an SVM.
- **Strongest signals**: message age, Lucene score, the searcher's closeness to the author and channel, then pins, stars and reactions.
- **Result**: 9% more searches with a click, and 27% more clicks at position 1 among those. This was only for the Relevant mode, used about 17% of the time. They then showed three relevant hits above the default recent list, so users need not choose a mode.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| One fix breaks others | No regression set | Run NDCG in CI over the judged set |
| Popular junk always on top | Unbounded popularity boost | Saturate, cap |
| New items never appear | Click features favour old items | Exploration slots, freshness prior |
| Results are off-topic but many | OR semantics | Raise `minimum_should_match` |
| Suggestion leads to zero results | Suggestions not checked against the index | Validate during the build |
| Suggestion flicker while typing | Late response overwrites a newer one | Sequence number per request |

## Level 5 pointers

Joachims on interleaving and unbiased learning to rank; Burges on LambdaMART; Kernighan, Church and Gale on noisy-channel spelling; tools such as `ranx`, `pytrec_eval`, Quepid; open problems in LLM judges' agreement with users and in generative query rewriting under tight latency.
