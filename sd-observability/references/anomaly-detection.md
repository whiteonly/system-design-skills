# Anomaly detection

## When to use it, and when not

Use it when the metric has no natural threshold: strong daily patterns, thousands of slices, or business metrics such as orders by country. Do not use it where an SLO or a hard limit exists; those are clearer and easier to trust.

An anomaly is not an incident. Something unusual can be a marketing campaign, and an incident can look normal (a slow leak). Default role: rank, annotate and explain during an incident, or open tickets. Paging is earned with measured precision.

## The false-positive arithmetic

This decides most designs.

- 10,000 series checked every minute with a 0.1% false-positive rate give 10 false alarms a minute, or 14,400 a day.
- A 3-sigma rule on perfectly normal data flags 0.27% of points: 27 a minute, 38,880 a day. Real metrics have heavier tails, so it is worse.
- Base rate: if 1 in 10,000 checks is a true anomaly, recall is 99% and the false-positive rate is 0.1%, then precision is 0.99 / (0.99 + 10) = 9%.

So: run on few, aggregated, user-relevant series; require persistence (for example 4 of 5 points); require a minimum effect size as well as significance; and group correlated anomalies before notifying. Consecutive points are correlated, so do not assume that persistence multiplies the probabilities; test it on history.

## Method ladder

Start at the top and move down only when a backtest shows gain.

| Method | Handles | Weakness |
|---|---|---|
| Static threshold | Hard limits | Seasonality |
| Rate of change | Sudden jumps | Daily ramps |
| Ratio to same time last week | Weekly pattern | Holidays, last week's incident in the baseline |
| Median of several weeks + MAD | Pattern and past outliers | Trend; needs weeks of history |
| EWMA control chart | Small sustained shifts | Seasonality unless removed first |
| Holt-Winters, STL + residual test | Trend and one season | Several seasons, changepoints |
| Prophet, SARIMA, gradient boosting with calendar features | Holidays, several seasons | Cost per series, retraining |
| Isolation forest | Multivariate points without labels | Ignores time order unless you build features |
| Autoencoder, LSTM, foundation models | Complex multivariate | Opaque, costly, often no better than seasonal baselines |

**Robust z-score**: z = 0.6745 x (x - median) / MAD, flag above about 3.5. Example: values 10, 11, 9, 10, 12, 10, 60. The median is 10; the absolute deviations 0, 1, 1, 0, 2, 0, 50 have a median of 1; z for 60 is 0.6745 x 50 = 33.7. With mean 17.4 and standard deviation 17.3, the same point has a z of only 2.45 and escapes a 3-sigma rule: the outlier inflated its own yardstick. If MAD is 0 (flat metric), set a floor.

**Counts**: small counts are roughly Poisson, with a standard deviation near the square root of the mean. At a mean of 4, zero events has probability e^-4 = 1.8%, so "dropped to zero" is ordinary there and alarming at a mean of 400.

### Seasonal baseline in PromQL

```yaml
# baseline: median of the same half hour in the past 3 weeks
- record: job:orders:rate30m
  expr: sum by (job) (rate(orders_total[30m]))
- record: job:orders:baseline
  expr: |
    quantile by (job) (0.5,
         label_replace(job:orders:rate30m offset 1w, "w", "1", "", "")
      or label_replace(job:orders:rate30m offset 2w, "w", "2", "", "")
      or label_replace(job:orders:rate30m offset 3w, "w", "3", "", ""))
- alert: OrdersFarBelowNormal
  expr: job:orders:rate30m < 0.5 * job:orders:baseline and job:orders:baseline > 0.2
  for: 10m
```

The baseline floor stops alerts at quiet hours. This needs more than three weeks of retention (the Prometheus default is 15 days) or a long-term store. Daylight-saving changes shift the pattern by an hour twice a year, and holidays need a calendar or a silence.

## Isolation forest

Idea: outliers are easier to separate. Build trees that split on a random feature at a random value; anomalies end up in short branches.

- Score s = 2^(-E[h(x)] / c(n)), where E[h] is the mean path length and c(n) = 2H(n-1) - 2(n-1)/n normalises it (H is the harmonic number). For the usual subsample n = 256, c is about 10.24. A mean path of 4 scores 2^(-0.39) = 0.76 (suspicious); a mean path of 10.24 scores exactly 0.5 (ordinary).
- The usual 100 trees and 256 samples come from the original paper. Small subsamples help: they reduce masking by clusters of anomalies.
- For time series, build features first: value, lag differences, ratio to the seasonal baseline, hour of week, rolling variance.
- Trees are cut at a height limit. A leaf that still holds M > 1 points gets c(M) added to its path length, otherwise crowded leaves would look as short, and so as suspicious, as real outliers ([LinkedIn, 2019](https://engineering.linkedin.com/blog/2019/isolation-forest)).
- If every score sits near 0.5, the sample has no distinct outliers. Do not force a top 1%.
- `contamination` in scikit-learn only sets the cut-off. It does not make the model better, and a wrong value guarantees a fixed alarm share. A [tutorial](https://towardsdatascience.com/outlier-detection-with-isolation-forest-3d190448d45e) (undated) shows the effect: trained on 2,000 clean points with the then default of 0.1, it calls 93% of fresh normal points normal and 96% of scattered outliers abnormal. That looks good, but 7% false alarms on clean data is far beyond what an alert can bear.
- Source correction: that tutorial gives 0.1 as the default. Newer scikit-learn uses `"auto"`, a fixed score threshold (recalled; check your version).
- Weak spots: many irrelevant features dilute splits, and local anomalies inside dense regions score low. The extended variant uses sloped cuts.

**When it earns its place.** LinkedIn's anti-abuse team published a Spark version (2019) for fake accounts, scraping and account takeover, not for server metrics. Its reasons are a good test for your case: few or unreliable labels, attackers who change behaviour so that old labels expire, very rare positives, and many changing surfaces that need cheap retraining. The post gives no precision figures. It works only while abuse looks different from normal use; an attacker who imitates normal traffic is an inlier.

Not opened: [ML for condition monitoring](https://towardsdatascience.com/machine-learning-for-anomaly-detection-and-condition-monitoring-d4614e7de770).

## Architecture

```
metrics store -> forecast job (hourly/daily, per series) -> bands stored as metrics
live stream   -> scorer: compare to band, persistence, severity -> dedupe/group -> alert or ticket
feedback (useful / not) -> threshold tuning, retraining, evaluation set
```

- **Precompute forecasts** in batch and make the online check a cheap comparison. It scales, and the band can be drawn on the dashboard, which helps engineers trust it.
- **Cold start**: until about two full seasons exist, use a peer baseline (similar service or region) or a static rule.
- **Contamination**: exclude incident windows from training, or the model learns outages as normal.
- **Deploys and changepoints**: reset or shorten the history after an intended level shift.
- **Late data**: the newest points are incomplete and look like drops. Score with a delay equal to p99 ingest lag.
- **Compute**: 100,000 series x 50 ms per fit = 5,000 s, about 83 minutes on one core. Parallelise, or fit only on aggregates.

### Case: the stages of a usable detector

LinkedIn's [ThirdEye](https://engineering.linkedin.com/blog/2019/06/smart-alerts-in-thirdeye--linkedins-real-time-monitoring-platfor) (2019) watches product, business and model metrics. The algorithm is one stage of eight; the others are what make the output bearable. Use the list as a checklist.

| Stage | What it does | Settings worth copying |
|---|---|---|
| Filter | Drops bots and irrelevant values | Fixed dimension values |
| Dimension exploration | Chooses slices from current data | Top k; minimum share of the total; minimum absolute value |
| Detection rules | Any rule may fire (OR) | Change against last week or the median of several weeks; fixed threshold; Holt-Winters; learned models |
| Anomaly filter | Removes true but unimportant hits | Minimum percent change, minimum absolute change, minimum duration, effect on the site total |
| Merger | Joins hits from consecutive runs | Maximum gap, maximum merged length |
| Grouper | Joins hits across metrics | Send only the most important |
| Suppression | Expected change in a holiday or deploy | Expect 30%, accept +/-10: silent from 20% to 40%, still fires outside |
| Notification | Separate schedule and routing | By dimension value: Android anomalies to the Android team |

- *Site-wide effect* is the filter to add first: a slice with 10% of traffic that moves by 5% changes the total by 0.5%.
- *Separate detection from notification.* One detection run can then feed a five-minute pager check and a daily summary.
- *Preview*: owners replay a rule over a past period before enabling it. The authors credit this with building trust.
- The post gives no precision or volume figures, so it supports the structure, not a claimed result.

Not opened: [Microsoft's talk](https://www.youtube.com/watch?v=12Xq9OLdQwQ&t=0s). Often listed here but unrelated to alerting: [FBLearner Flow](https://engineering.fb.com/2016/05/09/core-data/introducing-fblearner-flow-facebook-s-ai-backbone/), Facebook's general model-training platform (2016). It is worth copying only if you run many forecasting jobs: typed inputs checked at run time, steps run in parallel from their data dependencies, and every run searchable. See `sd-ml-systems`.

## Finding the slice that explains it

When a total moves, rank dimensions by how much of the change they account for.

1. For each value of each dimension compute its change against baseline and its share of the total change.
2. Prefer explanations that are small in traffic but large in the change. Example: errors up by 1,000/min; `region=eu` has 30% of traffic and 95% of the increase; `browser=chrome` has 65% of traffic and 66% of the increase. Region explains it; browser just follows traffic.
3. Recurse inside the winner, and correct for the number of slices tested.
4. Overlay changes: deploys, flags, config, dependency incidents. Many incidents follow a change, so this simple join is often stronger than a model.

Correlation between metrics shows candidates, not cause. In an outage hundreds of metrics move together; use the dependency graph, and which moved *first*, to order them.

## Evaluating

- Label past incidents (from tickets and postmortems), then replay. Report precision, recall, detection delay and alerts per week per team. Accuracy is meaningless here since nearly all points are normal.
- Score by event, not by point: catching one minute of a 40-minute incident counts as caught.
- Always compare with "ratio to same time last week below 0.5". If the model does not beat it, ship the simple rule.
- Beware public benchmarks with trivial or mislabelled anomalies.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Storm on public holidays | No calendar | Holiday features, wider bands, silences |
| Slow leak never flagged | Baseline adapts to it | Add a fixed limit or long-term trend rule |
| Fires after recovery | Return to normal looks like a jump from the new baseline | Freeze the baseline during incidents |
| Noisy for low-volume tenants | Relative noise too high | Aggregate or test counts with Poisson bounds |
| Nobody trusts it | No explanation | Show the band, contribution and recent changes |

## What to monitor

Scoring lag, share of series with a fresh forecast, alerts per day, and share marked useful.
