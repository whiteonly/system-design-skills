# Data, labels, leakage and feature stores

Contents: Questions to ask about data · Pipeline shape · Labels · Weak, active and synthetic labelling · Leakage · Splitting · Imbalance · Feature engineering · Feature stores · Feedback loops and logging · Monitoring and failures

General data platforms (lakes, warehouses, stream engines) belong to `sd-search-geo-bigdata`. This file covers what ML adds.

## Questions to ask about data

- What exists, at what grain, since when, with what consent? What is the unit of one example?
- How much is labelled, by whom, and how often do two labellers agree?
- How late does each source land, and how late does the label mature?
- What did the system in place at the time do to the data? Declined loans have no repayment label.
- Which values are missing, and does missingness carry meaning?
- Where may it be stored and processed (region, device only, retention limit)?
- Is one example small enough to load whole? If not (scans, video, genomes), design for tiles, clips and streaming shards.

**How much data?** Plot a learning curve: train on 10%, 30%, 100% and look at the slope. Still rising means buy data. Flat means better features, better labels or a bigger model. More data beats a cleverer algorithm when variance is the limit, not when the labels are wrong or the signal is absent.

For evaluation, size by the error bar. At precision about 0.9, a 95% interval of ±2 points needs n = 1.96² × 0.9 × 0.1 / 0.02² ≈ 864 predicted positives, per slice.

## Pipeline shape

```
events / tables ──> raw, immutable, partitioned by event time
      │
      ├─> validation (schema, volume, ranges, null rates) ──fail──> stop, alert
      ├─> feature jobs (versioned code) ──> offline store ──> point-in-time join ──> training set (snapshot id)
      │                                └──> online store ──> serving
      └─> label jobs (with maturity window) ─────────────────^
training set + code + config + seed ──> train ──> evaluate ──> registry ──> deploy
serving ──> prediction log (features used, score, version, action) ──> back to raw
```

Rules that save pain:

- **Immutable snapshots.** A training run records data snapshot, code commit, config and environment. Table formats with time travel (Iceberg, Delta, Hudi) make this cheap. Snapshots need expiry that respects deletion requests.
- **Validate before training, not after.** Stop on breach. A silently empty join produces a model that looks fine and predicts the prior.
- **Check that values are plausible, not only present.** Jane Street, storing about 2.3 TB of market data a day in [2017](https://blog.janestreet.com/real-world-machine-learning-part-1/), lists faults that pass a schema check: normal-looking prices while the market is closed, data for the wrong stock, feeds that freeze or arrive late. Test against a calendar, a second source, and "has this value stopped changing?". Data you failed to record is gone for good, so capture raw first and clean later.
- **Orchestrate as idempotent steps keyed by date**, so backfills reuse the same code. Lyft's [Flyte](https://eng.lyft.com/introducing-flyte-cloud-native-machine-learning-and-data-processing-platform-fb2bb3046a59) and [ML workflows at Twitter](https://blog.twitter.com/engineering/en_us/topics/insights/2018/ml-workflows.html) are entry points.
- **Large training sets**: columnar files for tables; sharded sequential archives (100 MB to 1 GB each) for media and text. Shuffle shard order globally and rows in a buffer. If the buffer is smaller than the correlation length of the file order, gradients are biased.
- **Normalisation statistics** come from the training split only and ship with the model.

A minimal data contract check:

```yaml
dataset: checkout_events
partition: event_date
checks:
  - row_count: {min_ratio_to_7d_median: 0.7, max_ratio_to_7d_median: 1.5}
  - null_rate: {column: merchant_id, max: 0.001}
  - accepted_values: {column: currency, set_ref: iso4217}
  - freshness: {max_lag_minutes: 90}
  - label_maturity: {column: chargeback_known_at, min_days_after_event: 60}
on_failure: block_training
```

## Labels

| Source | Strength | Trap |
|---|---|---|
| Natural outcome (paid back, delivered, clicked) | Free, scales, objective | Delayed, censored by your own action |
| User behaviour as proxy | Plentiful | Biased by position, exposure, design |
| Expert annotators | Quality on hard cases | Slow, costly |
| Crowd | Cheap volume | Needs gold questions and redundancy |
| Model-generated | Very cheap | Copies the teacher's errors; licence terms may restrict it |

**Guidelines are the product.** Write definitions with borderline examples, pilot with 100-200 items, measure agreement, fix the definition, repeat. Low agreement usually means an ambiguous task, not careless people.

**Agreement beyond chance.** Cohen's kappa = (p_o − p_e) / (1 − p_e). Two raters each mark 5% positive and agree 90% of the time: p_e = 0.05² + 0.95² = 0.905, so kappa = (0.90 − 0.905) / 0.095 ≈ −0.05. The 90% is worthless. Use Krippendorff's alpha for many raters or missing ratings.

**Resolving disagreement.** Majority vote for easy tasks; weight by rater accuracy (Dawid-Skene) when raters differ; adjudication by an expert for the evaluation set. For subjective tasks such as toxicity, keep the distribution of votes instead of forcing one answer.

**Redundancy budget.** Spend redundancy on evaluation data. For training data, more single-labelled items often beat fewer triple-labelled ones when raters are fairly accurate.

**Delayed labels.** Define maturity (for example 90 days for chargebacks). Options: train only on mature data (stale), use an early proxy plus a later correction, or model the delay. Never count immature examples as negatives without correction: the newest data then always looks safest.

## Weak, active and synthetic labelling

- **Weak supervision**: write heuristics that vote or abstain, estimate their accuracies from overlaps, train on probabilistic labels. Good for text with expert rules. Still needs a hand-labelled test set.
- **Distant supervision: turn a table you own into labels.** Yelp needed reviews with every dish name tagged. It fuzzy-matched the menus it already had against those restaurants' reviews, then trained a tagger that infers menus for restaurants without one ([2019](https://engineeringblog.yelp.com/2019/10/discovering-popular-dishes-with-deep-learning.html)). Expect noise in both directions: incomplete menus and creative wording create false negatives, and loose matching creates false positives ("New York" the city matching "New York Cheesecake"). The same noise sits in the validation set, so its metrics can't be trusted; judge the final output by hand. Check too that entities *with* the table resemble those without.
- **Hard negatives**: collect the confident mistakes, label them, retrain, repeat. Dropbox's "does this image contain a document?" classifier fired on blank walls, skylines and open water, which share smooth areas and horizontal lines with paper. Adding such cases raised precision clearly ([2018](https://dropbox.tech/machine-learning/using-machine-learning-to-index-text-from-billions-of-images)).
- **Synthetic defects**: when failures are rare but easy to describe, damage good examples on purpose. See eBay's interface tests in [vision](forecasting-vision-nlp.md).
- **Semi-supervised, self-training**: accept only high-confidence pseudo-labels, balance by class, re-check on gold data each round.
- **Transfer**: a pretrained encoder plus a small head is the default for text, images and audio; hundreds to thousands of labels often suffice.
- **Active learning**: send uncertain and diverse items to people. Uncertainty alone selects outliers and garbage. Keep a random sample too, since actively chosen data cannot estimate real-world accuracy.
- **LLM labelling**: prompt with the written guideline, sample multiple answers or judges, compare with a human gold set per class, then have people review disagreements. Don't evaluate a model with labels from the same model family.
- **Synthetic data**: useful for rare cases and privacy. Always test on real data only.
- **Programmatic data collection**: sometimes the interface is the labelling tool. The Chicisimo case (in [sources](sources.md)) is about framing taste and gathering data for it; Dropbox's OCR team built its own annotation platform.

## Leakage

Leakage is information in training that will not exist at prediction time. It is the most common cause of a result too good to be true.

| Type | Example | Detection and fix |
|---|---|---|
| Target leakage | `account_closed_reason` when predicting churn | Ask of every column: when is this written? |
| Temporal | A 30-day aggregate computed as of today, joined to last year's event | Point-in-time join |
| Late updates | A row overwritten after the event | Change history with `known_at`, not only `event_at` |
| Group | Same patient, user or near-duplicate image in train and test | Grouped split, near-duplicate removal |
| Preprocessing | Scaling, imputing, feature selection or oversampling before the split | Fit inside each fold |
| Selection | Test set consulted repeatedly | Locked final test set, count the looks |
| Collection artefact | Positive X-rays come from one hospital's scanner | Hold out by source, inspect saliency |
| Contamination (LLM) | Benchmark questions in pretraining text | Private, fresh evaluation items |

Quick tests: train a single-feature model per column and investigate any that is suspiciously strong; retrain without the top feature; compare a random split with a time split (a large gap means leakage or drift); shuffle labels, where performance must fall to chance.

**A worked case.** A 2016 [CERN talk](https://cdn.oreillystatic.com/en/assets/1/event/144/Atom%20smashing%20using%20machine%20learning%20at%20CERN%20Presentation.pdf) called a dataset popular when it had more than 10 accesses and more than 5 users. Access and user counts were also among the inputs, and a random forest was almost never wrong. It had relearned the rule, not the future. The speaker says so: next week's number of accesses isn't known in advance. The fix is to build every input from weeks before the one being predicted. A near-perfect score is a reason to look for the label among the features.

**Two more from [LinkedIn's 2018 tutorial](https://cdn.oreillystatic.com/en/assets/1/event/269/Big%20data%20analytics%20and%20machine%20learning%20techniques%20to%20drive%20and%20grow%20business%20Presentation%201.pdf).** Splitting by row put one company in both training and test sets a month apart, so split by entity and by time. A sales representative's ID predicted churn too well, because one of them had been given accounts that were already lost.

Point-in-time join, the most important query in applied ML:

```sql
SELECT l.user_id, l.predict_at, l.label, f.txn_count_30d
FROM labels l
LEFT JOIN LATERAL (
  SELECT txn_count_30d
  FROM user_features f
  WHERE f.user_id = l.user_id
    AND f.available_at <= l.predict_at      -- when serving could have read it
    AND f.available_at >  l.predict_at - INTERVAL '7 days'
  ORDER BY f.available_at DESC
  LIMIT 1
) f ON TRUE;
```

Use `available_at` (when the value reached the online store), not `event_at`. A nightly job for Monday that finishes at 04:00 on Tuesday is invisible to Monday's requests.

## Splitting

- Time-based by default for anything that will predict the future: train, gap at least as long as the label window, validation, gap, test.
- Group by user, device or household when the same entity recurs and you must generalise to new ones.
- **Grouping doesn't replace a time split.** Skyscanner's fare model held out 10% of *flights*, so no flight's price series was on both sides ([2017](https://hackernoon.com/pricingnet-modelling-the-global-airline-industry-with-neural-networks-833844d20ea6)). That is a fair test of filling gaps between known flights. It is optimistic for next month's fares, because held-out flights share the same weeks, fuel prices and sales with training flights. The author rejected a time split as testing only last-minute prices, but that comes from sorting by days left; split on the *search date* and every lead time appears on both sides. If you need both properties, group and split by time.
- For recommenders, one global time cutoff. Leave-last-out per user leaks other users' future behaviour.
- Stratify rare classes, but keep the true prevalence in the test set.
- **Is train like test?** Train a classifier to tell them apart. AUC about 0.5 means similar; high AUC names the shifted features. Then collect matching data, reweight by density ratio, or drop features that merely encode time.

## Imbalance

In order of preference:

1. Use a proper loss, a suitable metric and a cost-based threshold. Often enough for boosted trees.
2. Downsample negatives to save compute, then correct the probabilities (formula in [framing](framing-and-metrics.md)).
3. Weight classes or use focal loss for dense detection.
4. Get more positives: targeted labelling, longer history, related labels.
5. SMOTE and similar interpolation rarely help strong learners and break calibration. Never apply before splitting.

A batch of 256 at 0.1% positives contains one positive 23% of the time (1 − 0.999^256 = 0.226), so deep models on rare events do need sampling or very large batches.

## Feature engineering

- **Counts and rates over windows** (1 h, 1 d, 30 d) are the workhorses for behaviour. Smooth rates: (clicks + a) / (views + a + b).
- **Decayed counters** replace fixed windows when recency should fade smoothly: `S(t) = Σ wᵢ e^(−λ(t − tᵢ))`, with wᵢ the event weight (an edit counts more than a view) and half-life ln 2 / λ. λ = 0 is a plain count; a large λ keeps only the last event. Don't re-read history: keep one number per pair and update it per event. The log form avoids overflow, a trick [Box](https://blog.box.com/blog/box-graph-how-we-built-spontaneous-social-network/) used for user-to-file affinity at 4 billion edge updates a day (about 46,000/s):

```python
import numpy as np
# state L = log(sum_i w_i * exp(lam * t_i)); start at -inf; t in days since a fixed epoch
def update(L, w, t, lam):
    return np.logaddexp(L, np.log(w) + lam * t)
def read(L, now, lam):
    return np.exp(L - lam * now)
```

  Ordering by L alone equals ordering by S, so a "top N" index needs no rewriting as time passes. Changing λ means recomputing from raw events.
- **High-cardinality categories**: hashing, target encoding (out-of-fold only), learned embeddings with a shared bucket for rare and unseen values. Skyscanner mapped more than 3,000 airports to 12 numbers each; one-hot inputs for origin and destination would have needed over 6,000.
- **Missing**: keep an indicator. "No history" and "lookup timed out" are different and must be coded differently.
- **Numeric**: log for heavy tails, quantile buckets for linear and neural models; trees need neither.
- **Time**: cyclical encoding or categories for hour and weekday; local time zone, not UTC.
- **Mixed types**: feed frozen text and image embeddings into the tabular model (late fusion) before attempting a joint network.
- **Prune.** Each feature is a dependency that can break. Drop those whose ablation shows no gain; correlated legacy features are the classic hidden debt.

## Feature stores

A feature store provides four things: one definition used offline and online, historical values with point-in-time joins, low-latency online reads, and a registry with owners. You need one when several models share features or when streaming features feed online models. With one batch model, a table and a shared library are enough.

| Feature kind | Computed | Freshness | Example |
|---|---|---|---|
| Batch | Scheduled job, copied to key-value store | Hours | 90-day spend |
| Streaming | Stream engine, written to both stores | Seconds | Transactions in last 5 minutes |
| On request | In the service | Immediate | Distance between user and shop |

**Sizing.** 50M users × 100 features × 8 bytes = 40 GB raw, so roughly 100 GB with keys and overhead, times replicas. The read rate usually dominates: 2,000 ranking requests/s × 500 candidates = 1M item rows/s. Fix this by caching item features in the ranker's memory, storing one packed row per entity, and fetching user features once per request.

**Latency.** One batched multi-get per entity type, in parallel, with a timeout around 10-20 ms and defaults on miss. Tail latency grows with fan-out: 20 parallel calls, each with 1% slow, give 1 − 0.99^20 = 18% slow requests.

**When remote reads can't keep up, move the features to the scorer.** LinkedIn's notification platform scored about 500,000 (content, recipient) pairs a second at peak in 2018 ([Concourse](https://engineering.linkedin.com/blog/2018/05/concourse--generating-personalized-content-notifications-in-near)). A network read takes from a few to hundreds of milliseconds, a local RocksDB read tens of microseconds. The recipe:

1. Partition candidates *and* feature streams by the same key (recipient) with the same partition count, so each host stores only its own share, a few GB out of several TB.
2. Fetch author and content features before the fan-out, where volume is low and remote calls are affordable. Fetch only recipient and pair features after it.
3. Refresh by difference: push changed rows daily and the whole set weekly, spread over days. A full push took almost a day.

The price is a slow restart while state rebuilds, repartitioning when you scale, and staleness of up to a day for batch features. Below roughly tens of thousands of reads a second (a rule of thumb, not LinkedIn's), a shared store is simpler.

**Skew sources**: two implementations of one feature, different default values, time zones, late batch pushes, streaming windows defined differently from batch ones, and the same one-hot columns in a different order. Against the last, keep one versioned feature-set definition (names, types, order) that both training and serving load, as Yelp does for [wait times](https://engineeringblog.yelp.com/2019/12/architecting-wait-time-estimations.html). The robust answer is to **log features at serving time and train on the log**. The cost: a new feature has no history until logged, so new features still need backfill through point-in-time joins.

Reading: [Lyft's feature serving](https://eng.lyft.com/ml-feature-serving-infrastructure-at-lyft-d30bf2d3c32a), [real-time predictions at DoorDash](https://www.infoq.com/presentations/doordash-real-time-predictions).

## Feedback loops and logging

The model chooses what is shown, what is shown becomes the data, and the data trains the next model. Without intervention, the system confirms its own beliefs.

The loop can also corrupt the *label*. Two published examples:

- **Quoted waits** (Yelp, 2019): a diner told 40 minutes arrives after 40 minutes. If the table was free at 25, the recorded wait is still about 40, and the over-estimate looks correct. Log when the table was *ready*, not only when the guest sat down.
- **Trading** (Jane Street, 2017): the next model may read the firm's own trades as proof that the market agrees. Mark your own actions in the data, then exclude or model them.

Ask of any label: would it have been different had the model said something else?

- Reserve a small exploration slice (often around 1% of traffic, set by cost) and log the probability with which each action was chosen. That propensity makes unbiased training and off-policy evaluation possible.
- For blocking systems, let a random sample of would-be blocks through when loss is bounded, or send them to review.
- Log per prediction: request id, timestamp, entity ids, features as served, score, threshold, action, model and feature versions, propensity, fallback flag. Join outcomes later by request id.
- Volume: 5,000 predictions/s × 1 KB = 5 MB/s = 432 GB a day before compression. Sample negatives if needed, and record the sampling rate.

## Monitoring and failures

Watch freshness per feature, null and default rate, online hit rate, offline-online mismatch on a sample, label arrival curve, and annotator agreement over time.

| Symptom | Cause | Fix |
|---|---|---|
| AUC 0.99 on first try | Leakage | The tests above |
| Good in backtest, poor from day one | Skew or `event_at` join | Replay logged requests through the offline path and diff |
| Slow decline of one feature | Upstream semantics changed | Contract, owner, alert on distribution |
| Newest cohort looks best | Immature labels | Maturity window |
| Model quality drops after a retrain | Bad partition ingested | Validation gate, roll back to the previous snapshot |
| New users get odd results | Missing coded as zero | Explicit indicator, cold-start path |
