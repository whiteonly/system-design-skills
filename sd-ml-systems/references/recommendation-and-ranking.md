# Recommendation, search ranking and ads

Contents: The funnel · Candidate generation · Two-tower training · Ranking · Sequence and foundation models · Re-ranking · Case: job recommendations at Indeed · Notifications · Cold start · Bias and feedback · Search ranking · Ads · Limits of data-driven recommendation · Evaluation · Sizing · Failures

## The funnel

Scoring every item with a good model is impossible, so stages trade precision for reach.

| Stage | Items in → out | Budget | Optimise |
|---|---|---|---|
| Candidate generation, several sources in parallel | 100M → 1,000 | 20-30 ms | Recall |
| Light ranking (optional) | 1,000 → 300 | 5-10 ms | Agreement with the heavy ranker |
| Heavy ranking | 300 → 50 | 30-60 ms | Calibrated outcomes |
| Re-ranking and policy | 50 → 20 | 5-10 ms | Whole-page value |

Improve the stage that limits you. Measure each: of the items eventually liked, how many did retrieval return? If recall@1000 is 40%, a better ranker cannot help with the other 60%.

## Candidate generation

| Source | Strength | Weakness |
|---|---|---|
| Popular, trending by region | Robust, handles new users | Not personal |
| Item-to-item co-occurrence | Cheap, strong, explainable | Popularity bias, no new items |
| Matrix factorisation | Good with dense feedback | Cold start |
| Two-tower embeddings with ANN | Scales, uses features, handles new items | Only a dot product between sides |
| Graph (friends of friends, random walks) | Social and follow graphs | Rich-get-richer |
| Content similarity | New items | Narrow |
| Recency, subscriptions, "continue" | High intent | |

Blend with quotas per source, deduplicate, log which source supplied each item. Remove seen, blocked and ineligible items here, but enforce eligibility again at the end.

Item co-occurrence needs normalisation: `count(a,b) / (count(a) × count(b))^0.5`, plus a shrinkage constant for rare pairs. Otherwise everything is similar to the best-seller.

**Finding similar users without comparing all pairs: MinHash.** Hash every item a user clicked and keep the minimum. Two users get the same minimum with probability equal to their Jaccard overlap J (shared items / all items). Repeat with many hash functions, group users by equal value, and recommend what the group clicked. The work grows with the number of clicks, not with users squared.

Combine b keys, each made of r hashes: P(two users meet) = 1 − (1 − Jʳ)ᵇ.

| J | b = 20, r = 1 | b = 20, r = 2 |
|---|---|---|
| 0.1 | 88% | 18% |
| 0.5 | about 100% | 99.7% |

With r = 1 nearly everyone meets, so raise r until weak overlaps drop out, or rank by how many keys match.

**Relations nobody declared.** Box derives "who works with whom" from file activity: each user is a vector of time-decayed interactions with files, and collaborator strength is the cosine between two vectors ([Box Graph](https://blog.box.com/blog/box-graph-how-we-built-spontaneous-social-network/)). It suggests files from your top collaborators. One event changes a user's similarity to everyone, so only a chosen subset of pairs is updated, which is a good approximation because most pairs are near zero. The counter maths is in [data](data-and-features.md). Filter by permission before showing: even a file title can leak.

**Nearest neighbours under filters.** Real requests carry conditions (country, category, in stock). Searching first and filtering after can return too few items, or none. eBay's engine ([2023](https://tech.ebayinc.com/engineering/ebays-blazingly-fast-billion-scale-vector-similarity-engine/)) checks conditions while walking its HNSW graph. Strict filters then make the walk almost exhaustive, so it caps the number of steps and switches to brute force when few items qualify; that combination kept latency acceptable in its ads test. For scale: 1.7 billion listings, 200 neighbours in 12 ms at p95 for its largest index, new listings findable within seconds. Index choice and memory are in [serving](serving.md).

## Two-tower training

User tower and item tower each output a vector; score = dot product / temperature. Item vectors are computed offline and indexed; the user vector is computed per request.

- **Loss**: softmax over in-batch items as negatives.
- **Sampling correction**: popular items appear as negatives more often, so subtract `log Q(item)` from the logit, Q being the item's sampling probability.
- **Negatives**: in-batch gives popularity-weighted ones; mix in uniform random items so the model learns to reject the tail; add some hard negatives, not too many, since some are unlabelled positives.
- **Consistency**: user encoder and item index must come from the same model version. Release them together. Spotify ran a dedicated coordinator so that vectors from one training snapshot appeared everywhere at once, in batch and real-time paths alike ([2016](https://labs.spotify.com/2016/08/07/commodity-music-ml-services/)).
- **Share vectors, not finished lists.** The same post describes one team owning a separate service per feature, each with its own on-call load. They merged three by serving user vectors and turning them into recommendations as the last step. Vectors combine; lists don't. For this, computing a user vector must be separate from training, so it can run over a lifetime of plays in batch or over the last few in a stream. It also lets a "dislike" in one feature reach the others.
- **Freshness**: embed new items on publish and insert into a small fresh index, merged later.

```python
def in_batch_softmax(user, item, log_q, temperature=0.07):
    # user, item: (B, d), L2-normalised; log_q: (B,)
    logits = user @ item.T / temperature - log_q[None, :]
    labels = torch.arange(user.size(0), device=user.device)
    return F.cross_entropy(logits, labels)
```

Mask in-batch items the user also interacted with, or they become false negatives.

## Ranking

- **Model**: boosted trees first. Move to deep models with learned id embeddings and explicit feature crosses (DLRM, DCN families) when ids and scale justify it.
- **Features**: user (long- and short-term), item (quality, age, smoothed rates), user × item (past affinity with author, category), context (time, device, slot). Cross features usually matter most.
- **Multi-task**: predict click, long dwell, purchase, share, hide, report with a shared base. If tasks conflict, use separate expert mixtures (MMoE).
- **Combination**: `score = Σ w_k × p_k`, with negative weights for hides and reports. The weights are product policy; tune by experiment and version them.
- **Conversion after click** is trained only on clicked items yet applied to all. Model click × conversion jointly over all impressions (ESMM).
- **Calibration** is required for combining probabilities and for ads.
- **Loss for ranking**: pointwise (calibrated, simple), pairwise, listwise such as LambdaMART (best for NDCG, not calibrated).

Embedding tables dominate memory: 500M ids × 64 × 4 bytes = 128 GB. Hash rare ids, share, lower dimension by frequency, or shard.

## Sequence and foundation models

Transformers over the user's recent events (SASRec and later work) replace many hand-built counters. Newer directions, moving fast so check current papers: large behaviour models pretrained on event streams and used as feature providers; generative retrieval that emits item codes ("semantic IDs"); LLMs to write item descriptions, understand queries, and explain or converse. LLMs are usually too slow and too weak on collaborative signal to rank everything directly, so use them offline or on the last few items.

## Re-ranking

Items interact on a page. Apply: deduplication, diversity (maximal marginal relevance `λ·rel(i) − (1−λ)·max sim(i, chosen)` or determinantal methods), caps per author, freshness boosts, exploration slots, ad placement, policy and age rules. Keep this layer small and declarative, or it becomes a second hidden ranker that fights the first.

**A veto service for obvious mismatches.** One absurd suggestion costs more trust than a mediocre one. Indeed runs a shared filter that answers ALLOW or VETO for a (user, job) pair ([2019](https://engineering.indeedblog.com/blog/2019/09/jobs-filter/)):

- Plain rules for certain cases: missing licence, large pay cut, wrong area.
- A model trained to predict *negative* reactions (a wide-and-deep network) for the rest. A low click score mostly means "not exciting"; a high dislike score means "wrong". They are different targets.
- One rule library, used by the live service and by an offline replay tool, so a new rule is tested on history before release.

Indeed reports over 20% better match quality on similar-job suggestions, by an internal metric it doesn't define. The model keeps the rule list from growing without end. Track the veto rate by user group, since a silent filter can hide opportunities unfairly.

## Case: job recommendations at Indeed

The [2016 account](http://engineering.indeedblog.com/blog/2016/04/building-a-large-scale-machine-learning-pipeline-for-job-recommendations/) shows a recommender growing through its bottlenecks. Its share of clicks on the site rose from 3% in early 2014 to 14%.

| Problem | Change | Lesson |
|---|---|---|
| Comparing all users took 18 hours, once a day | MinHash groups | Approximate similarity is enough |
| New users and jobs waited a day | Daily batch model plus today's clicks in memory | Slow model + fast delta |
| 50 GB model file took hours to copy across continents | Small segments, merged on arrival like a log-structured store | Fresher results alone gave 30% more clicks in an A/B test |
| One experiment per quarter | Ship parts and combine at request time | See [evaluation](evaluation-and-experiments.md) |

Jobs differ from films. A posting lasts about 30 days and hires about one person, so showing it to everyone floods an employer and disappoints applicants. Homes, second-hand goods and dates behave the same way: cap exposure per item, and rank by the chance of a completed match.

**Source correction.** The article puts all-pairs comparison for 50M users at 15 × 10¹⁵. The square of 50M is 2.5 × 10¹⁵, or 1.25 × 10¹⁵ distinct pairs. It is out of reach either way.

## Notifications

A notification is a recommendation that interrupts, so the main decision is whether to send anything. A message from a person always goes; content must earn its place.

`score = P(useful visit) × value − P(annoyed: dismiss, mute, disable) × cost`, and send only above a threshold, within a per-user budget. Long-term disabling is the cost that short tests miss, so keep a holdback.

LinkedIn [Concourse](https://engineering.linkedin.com/blog/2018/05/concourse--generating-personalized-content-notifications-in-near) (2018) covers the volume side: one post from someone with millions of followers makes millions of candidates.

- The batch version ran a few times a day and arrived 6 to 10 hours late, often after the conversation had ended. Streaming replaced it.
- Order: gather author and content features → fan out to followers → merge duplicate reasons per recipient → score with recipient and pair features → pass on.
- Partition by author before the fan-out and by *recipient* after it. The second spreads a celebrity's burst over all hosts and keeps each person's features local ([how](data-and-features.md)).
- Scoring is separate from sending: a gatekeeper across all channels decides timing and frequency, because no single producer can see the total a person receives.

## Cold start

- **New user**: region and device popularity, referrer, one short onboarding question, then fast adaptation from session events. Rate of learning in the first ten interactions matters more than the first guess.
- **New item**: content embeddings, creator history, guaranteed small exposure (for example until 100-1,000 impressions), Thompson sampling on click rate with a prior from similar items.
- **New market**: a pooled model with country features beats training from nothing.

## Bias and feedback

- **Position bias**: top slots get clicks for being on top. Add position as a training feature and fix it at serving, or weight clicks by 1 / P(examined at position), estimated from small random swaps.
- **Selection bias**: no data on unshown items. Exploration plus propensity logging.
- **Popularity loop**: correct in sampling, cap exposure, measure catalogue coverage.
- **Clickbait**: use dwell, returns and negative feedback, not clicks alone.
- **Filter bubble**: monitor diversity per user over weeks; reserve slots outside known interests.

## Search ranking

Search adds a query, so relevance is a constraint: a loved but irrelevant item is an error.

1. **Understand**: spelling, language, segmentation, intent, entity and attribute tagging ("red shoes under 50").
2. **Retrieve**: lexical (BM25) and vector in parallel, plus structured filters; fuse with reciprocal rank fusion `Σ 1/(60 + rank)`.
3. **Rank**: relevance, quality, personal and business features; cross-encoder on the top 50 or so.
4. **Judge**: human or LLM-assisted relevance grades for a fixed query set (head, torso, tail), plus corrected click data.

Head queries can be cached and curated; the tail needs semantic matching. Marketplaces must also rank for the chance that the *supplier* accepts. The engine itself (inverted index, shards) belongs to `sd-search-geo-bigdata`.

**What a learned retriever adds, and doesn't.** A classic text pipeline is a chain (split words, stem, synonyms, spelling), rebuilt per language, where one bad step ruins the rest. Zalando's experiment ([2018](https://engineering.zalando.com/posts/2018/02/search-deep-neural-network.html)) trained query and product encoders directly on query-to-product interactions. Reading queries character by character absorbs typos; a language marker in front separates German "rot" (red) from the English word; products are encoded from picture and attributes, so the text language matters less. Mixed-language and misspelt queries worked in hand-picked examples, with no metric reported, some irrelevant items near the top, and about 2 seconds per query for 300,000 products by brute force on four CPU cores. The author's own advice is to combine both kinds of system. Today take a multilingual pretrained encoder and an ANN index, and keep the lexical side for brands, sizes and article numbers.

Examples: [Etsy personalised search](https://codeascraft.com/2020/10/29/bringing-personalized-search-to-etsy/), [Booking.com ranking platform](https://medium.com/booking-com-development/the-engineering-behind-booking-coms-ranking-platform-a-system-overview-2fb222003ca6), [Quora answers](https://quoraengineering.quora.com/A-Machine-Learning-Approach-to-Ranking-Answers-on-Quora), and Airbnb Experiences in [sources](sources.md), which the source describes as a staged build around boosted trees.

## Ads

Rank by expected value: `bid per click × P(click) × quality`, or for conversion bids `bid × P(click) × P(conversion | click)`. Probabilities become money, so calibration is a launch gate: 10% over-prediction means 10% over-charging in some formats and a distorted auction.

- **Pacing**: spread the budget over the day with a multiplier controlled by actual against planned spend.
- **Auction**: second-price or first-price with bid shading; reserve prices.
- **Delayed conversions**: model the delay, or fresh data teaches that recent clicks never convert.
- **Fresh models**: new ads arrive constantly, so frequent or continuous updates pay off.
- **Privacy limits** on cross-site identifiers push towards context, first-party data and aggregated measurement.
- Interference: experiments need budget splitting.
- **Model size is a latency choice.** Yelp moved click prediction from logistic regression to boosted trees and got 4% better cross-entropy offline, with a significant rise in online clicks ([2018](https://engineeringblog.yelp.com/2018/01/building-a-distributed-ml-pipeline-part1.html)). It stops adding trees by weighing accuracy against the time to score them on each request, not by validation loss alone.

See [Etsy's bidding system](https://codeascraft.com/2021/03/23/how-we-built-a-context-specific-bidding-system-for-etsy-ads/) and Twitter's [SplitNet](https://blog.twitter.com/engineering/en_us/topics/infrastructure/2019/splitnet-architecture-for-ad-candidate-ranking.html).

## Limits of data-driven recommendation

It learns what people did under past choices, not what they would value. It favours the already popular, struggles where data is thin, invites manipulation, can amplify extreme content because it holds attention, and may reveal sensitive interests. Counter with explicit user controls ("not interested" that visibly works), editorial and policy input, surveys as a slow truth signal, and long-run holdbacks.

## Evaluation

Offline: recall@k per retrieval stage, NDCG@k and per-head calibration for ranking, coverage and novelty for the system. Split by one global time. Avoid measuring against a small set of sampled negatives: it can reverse the order of models. Online: engagement *and* satisfaction, hides, creator-side metrics, retention holdback. Interleave to screen rankers.

## Sizing

20M daily users × 10 feed loads = 200M a day = 2,315/s average, about 7,000/s at 3× peak. With 300 items ranked: 2.1M item scores/s. At 100,000 item scores/s per CPU host running trees (measure your own): 21 hosts at full load, about 35 at 60%. Item vectors: 100M × 128 × 4 = 51 GB per replica, about 13 GB as int8.

## Failures

| Symptom | Cause | Fix |
|---|---|---|
| Everyone sees the same items | Popularity bias, missing user features (defaults) | Check default rate, then the log Q correction |
| New items never surface | No exploration, index lag | Fresh index, reserved impressions |
| Clicks up, retention down | Proxy reward | Reweight towards satisfaction, holdback |
| Relevance collapse after release | User tower and index versions differ | Atomic version switch |
| Seen items repeat | Late history stream | Session-level filter in the request path |
| One creator floods the feed | No caps | Per-author limits |

Further public cases: [Lyft recommendations](https://eng.lyft.com/the-recommendation-system-at-lyft-67bc9dcc1793), [Etsy serving platform](https://www.etsy.com/sg-en/codeascraft/building-a-platform-for-serving-recommendations-at-etsy), [Instagram core modeling](https://instagram-engineering.com/core-modeling-at-instagram-a51e0158aa48), [BBC](https://medium.com/bbc-design-engineering/developing-personalised-recommender-systems-at-the-bbc-e26c5e0c4216), [Netflix deep learning talk](https://bit.ly/2XXLEDV).

**Source correction.** The source says recommendations *generate* over $1B a year for Netflix. The published claim (Gomez-Uribe and Hunt, 2015, recalled) is that personalisation and recommendation together *save* more than $1B a year, mainly through lower cancellation.
