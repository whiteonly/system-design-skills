# Monitoring, drift and retraining

Contents: What to watch · Skew against drift · Drift statistics · Quality without labels · Alerts · Retraining · Online learning · Incident playbook · Failures

## What to watch

ML services fail while returning HTTP 200. Four layers, from fastest signal to slowest:

| Layer | Signals | Delay |
|---|---|---|
| Service | Errors, latency, saturation, fallback rate | Seconds |
| Data | Null and default rate, freshness, range, category novelty, volume | Minutes |
| Predictions | Score distribution, share above threshold, calibration against recent base rate, disagreement with a reference model | Minutes to hours |
| Outcomes | Precision, recall, business metric, complaints, overrides by reviewers | Hours to months |

If you can build only three: feature default rate, score distribution by segment, and outcome quality on matured labels.

## Skew against drift

- **Training-serving skew**: the same event yields different features offline and online. A bug; present from day one; fix the code.
- **Covariate drift**: P(X) changes, the relationship holds. Often harmless; retrain or reweight if the new region was thinly covered.
- **Label shift**: P(Y) changes. Recalibrate, move thresholds.
- **Concept drift**: P(Y|X) changes, for example fraudsters adapt or prices move. Needs new labels and retraining.
- **Upstream change**: units, enums, a new app version. Looks like drift; is a contract breach.

Skew check: log served features, recompute them offline for a sample, compare equality rate per feature. Expect above 99.9% for batch features; streaming ones need a tolerance. Then compare *scores* the same way: equal features can still give different predictions if the serving library handles number types or missing values differently ([Yelp's case](serving.md)).

## Drift statistics

**Population stability index** over bins: `PSI = Σ (a_i − e_i) × ln(a_i / e_i)`.
Example with two bins, expected 0.8/0.2 and actual 0.7/0.3: (−0.1)(ln 0.875) + (0.1)(ln 1.5) = 0.0134 + 0.0405 = 0.054. The usual reading (below 0.1 stable, 0.1-0.25 look, above 0.25 act) is convention, not theory.

- Kolmogorov-Smirnov and chi-square p-values are useless at volume: with a million rows every trivial change is "significant". Alert on effect size.
- Embeddings and text: train a classifier to separate reference from current and use its AUC, or track distance between cluster shares.
- Reference window: compare with last week for sudden breaks and with training data for slow drift. Allow for weekday and season.
- Weight by importance. Drift in an unused feature is noise. Watching the score distribution catches most of what matters.

## Quality without labels

- Early proxies (first-week refunds for later chargebacks), checked for correlation with the final label.
- Daily random sample to human review, sized for the error bar you need. Add targeted samples, but keep them out of the unbiased estimate.
- Confidence-based estimates: if calibrated, mean predicted probability predicts accuracy. Fails exactly under concept drift.
- Canary slice: a stable golden set scored hourly catches serving regressions.
- Disagreement with a simple reference model: a rising rate marks change in one of them.
- Reviewer overrides and user corrections, normalised by exposure.
- **Read the shape of the score histogram.** For a two-class model, Booking.com looks for two smooth humps with a clear, stable low point between them. One hump, spikes or a jagged curve suggest weak features, a default value or a broken input, days or months before labels arrive ([summary, 2019](https://blog.acolyer.org/2019/10/07/150-successful-machine-learning-models/)). It is a smoke test: a well-calibrated model for rare events has one hump near zero and is fine.
- **Keep a small group without the model.** Dropbox leaves 3% of traffic outside its preview-saving model and compares latency and cache hits between groups, which separates model decay from changes in the rest of the system ([2021](https://dropbox.tech/machine-learning/cannes--how-ml-saves-us--1-7m-a-year-on-document-previews)).

Label maturity on charts: plot quality by cohort and age. Otherwise the latest days always look different.

## Alerts

Page on things needing action now: fallback rate, default rate jump, score share above threshold doubling, throughput collapse. Send drift to a ticket or daily review. Each alert names an owner, the likely causes and the first action. Per-feature drift alerts on 500 features at 1% false alarms give five false alarms per check, so aggregate.

```yaml
- alert: FeatureDefaultRateHigh
  expr: |
    sum by (feature) (rate(feature_default_total[10m]))
      / sum by (feature) (rate(feature_read_total[10m])) > 0.05
  for: 10m
  labels: {severity: page}
- alert: BlockShareShift
  expr: |
    abs(fraud:block_share:rate1h / fraud:block_share:rate1h offset 1w - 1) > 0.5
  for: 30m
  labels: {severity: page}
```

When a model sits inside another team's system, agree on three metric groups with an owner each. Dropbox's billing model is a good template ([2021](https://dropbox.tech/machine-learning/optimizing-payments-with-machine-learning)): business (share of renewals finally paid, success rate per attempt), model (share of customers who get a model answer instead of the fallback rule, error count, latency), infrastructure (feature freshness, service availability). Write a runbook whose first step answers "is it the model or something else?", and teach the host team to read the model's output.

General alerting design belongs to `sd-observability`.

## Retraining

**How often?** Measure it. Train on data up to month m, test on m+1, m+2, m+3. The decay curve gives the value of freshness. If quality falls 0.2% a week and a retrain costs a day of engineer time, monthly may be right; ranking and fraud often justify daily.

| Trigger | Fits |
|---|---|
| Schedule | Default. Predictable, exercises the pipeline |
| Quality drop | Labels arrive quickly |
| Drift | Weak on its own; needs a check that retraining helps |
| Event (new market, policy, catalogue) | Known breaks |

**Window**: all history (stable), sliding (fast change), or weighted decay. Test which wins on the backtest; include last year's season when relevant.

**A rolling example.** CERN's CMS experiment predicted which datasets would be popular, to decide what to copy to more sites ([slides, 2016](https://cdn.oreillystatic.com/en/assets/1/event/144/Atom%20smashing%20using%20machine%20learning%20at%20CERN%20Presentation.pdf)). Each week it added the new week, retrained and predicted the next. Copy the loop, but test it on weeks *after* training only. Their label came from access and user counts that were also inputs, so the near-perfect scores describe the past. The author says as much: next week's counts aren't known when you predict.

**Automated pipeline**: fresh snapshot → validate → train → compare with the live model on the *newest* mature data → slices, calibration, size, latency → shadow → canary → promote. The gate blocks if the candidate is worse by more than noise. Retraining must be able to produce "no change".

**From scratch or continue?** Warm-starting on new data is cheap but drifts, forgets and hides old bugs. Do a full retrain periodically and compare. Keep the same recipe so that a change in result is due to data.

**When retraining won't help**: broken feature, wrong metric, a new population with no labels, or adversaries who adapt within hours. Fix the pipeline, collect labels, or add rules.

## Online learning

Updating per event or mini-batch. Worth it when patterns live for minutes to hours (trending items, ad click rates, new fraud attacks). Costs: poisoning risk, order dependence, hard rollback. Safeguards: hold a frozen reference model, bound the update size, evaluate each example before learning from it (progressive validation), snapshot hourly, and stop learning when input checks fail. Bandits are the disciplined version for choosing among options: Thompson sampling or UCB on a small set of arms, with context when needed.

A middle route: a deep model retrained daily, with fresh streaming features and a small calibration layer updated hourly. This gives most of the benefit at a fraction of the risk.

## Incident playbook

1. Service or model? Check errors, latency, fallback rate.
2. What changed: model version, feature code, upstream schema, traffic mix, experiment, season?
3. Is it everywhere or one slice? A single app version or country points to data.
4. Contain: roll back the model, freeze retraining, raise the review share, or switch to rules.
5. Diagnose by diffing logged features between a good and bad day, ranked by importance × shift.
6. Repair data before retraining, or the bad period becomes training data. Mark the range as excluded.
7. Add the check that would have caught it.

## Failures

| Symptom | Cause | Fix |
|---|---|---|
| Quality falls right after an automatic retrain | Corrupt or immature data passed the gate | Tighter validation, compare with live model |
| Drift alarms ignored | Too many, no effect size | Score-level alerts, importance weighting |
| Model degrades yet accuracy looks steady | Labels only on what the model let through | Exploration or random review sample |
| Two models chase each other | One's output is another's input or label | Map dependencies, version scores, release together |
| Holiday spike judged as drift | Reference lacks season | Year-ago reference |
| Nobody knows who owns the old model | No registry owner or retirement rule | Owner and expiry per model |

Netflix has presented on making its algorithms reliable ([talk](https://bit.ly/2ONtXmp)); Zinkevich's rules on monitoring and staleness are still sound.
