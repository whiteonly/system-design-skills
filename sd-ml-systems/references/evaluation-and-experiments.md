# Evaluation: offline, shadow, online

Contents: The ladder to launch · Offline evaluation · Uncertainty · Interleaving and off-policy evaluation · A/B tests · When users interfere with each other · Launch decision · Failures

## The ladder to launch

Each rung costs more and tells you more. Do not skip the cheap ones.

1. **Offline** on time-split data, against the baseline and the live model, with slices.
2. **Behavioural tests and red-teaming**: invariances, known failures, abuse.
3. **Replay**: run logged production requests through the serving build. Checks parity, latency and crashes.
4. **Shadow** (dark launch): live traffic, output recorded but not used. Checks features, load and score distribution. Cannot measure user response. A strict use: Yelp's wait-time team requires the *same* candidate to give identical predictions offline and in the dark launch, which exposes feature mismatches within a few days ([2019](https://engineeringblog.yelp.com/2019/12/architecting-wait-time-estimations.html)). They still roll out slowly afterwards, because a quoted wait changes when diners arrive and no shadow run can show that.
5. **Canary**: 1-5% for hours. Catches breakage, not small effects.
6. **A/B test**: measures the effect.
7. **Holdback**: keep a few percent on the old experience for months to measure the long-term, cumulative effect.

## Offline evaluation

- Mirror production: same candidate set, same prevalence, features as available at serving time, same business rules after the model.
- **Backtest by rolling origin**: train to t, test on t..t+h, move forward, repeat. Report mean and spread over windows.
- **Rebuild eligibility as it was.** A backtest that recommends a file the user couldn't open that day, or an item that was sold out, scores a system that never existed. Box keeps a small cache of historical facts just to recompute past file permissions over backtest results, since storing full permission history was too large. It calls backtests directionally useful, not proof ([Box Graph](https://blog.box.com/blog/box-graph-how-we-built-spontaneous-social-network/)).
- **When full labels are unaffordable, measure precision directly.** Judging a proposed item is quick; listing everything that should have been found is not. Yelp's [popular dishes](https://engineeringblog.yelp.com/2019/10/discovering-popular-dishes-with-deep-learning.html) (2019) asked paid raters simple questions about each output, sampled by business category and review count, and watched *coverage* as a stand-in for recall. The false positives then fed blocklists and new training data. Say openly that coverage isn't recall.
- **Slices** decided before looking: segment, language, device, head and tail, new entities, protected groups where lawful. Require no important slice to fall by more than an agreed margin.
- **Compare with the live model on equal footing.** The test data was shaped by the live model, which favours it for ranking. Judge unexposed items or use exploration traffic.
- **Error overlap**: where do old and new disagree? Review 100 disagreements by hand; it is the quickest read on whether the change is real.
- **Test set decay**: refresh periodically, keep the old one for trend, count how often it has been consulted.

## Uncertainty

Never report a bare number. Use a paired bootstrap over the independent unit (user or query, not row):

```python
import numpy as np

def paired_bootstrap(metric_a, metric_b, n=2000, seed=0):
    """metric_a, metric_b: per-user (or per-query) metric arrays, same order."""
    d = np.asarray(metric_b) - np.asarray(metric_a)
    rng = np.random.default_rng(seed)
    means = np.array([rng.choice(d, d.size, replace=True).mean() for _ in range(n)])
    return d.mean(), np.percentile(means, [2.5, 97.5])
```

For set-level metrics such as AUC, resample users and recompute both metrics on the same sample. Remember two noise sources: test-set sampling and training seed. The bootstrap covers only the first.

## Interleaving and off-policy evaluation

**Interleaving** mixes two rankers' results in one list (team-draft) and credits clicks to the source. It detects preference with far fewer users than an A/B test, since each user is their own control. It says which ranker is preferred, not how much revenue changes. Use it to screen candidates.

**Off-policy evaluation** estimates a new policy from logs of an old one that acted randomly with known probabilities:

`V̂ = (1/n) Σ r_i × π_new(a_i|x_i) / π_old(a_i|x_i)`

Requirements: logged propensities and overlap (the old policy must sometimes take the new policy's actions). Variance explodes when propensities are small, so clip weights, self-normalise, or use a doubly robust estimator. Report effective sample size = (Σw)² / Σw². If it is a few percent of n, don't trust the answer.

## A/B tests

**Setup**: one hypothesis, one primary metric, guardrails, minimum effect worth shipping, unit of randomisation, duration. Decide before starting.

**Sample size** per arm for 80% power at 5% two-sided significance: `n ≈ 16 σ² / δ²`.
Conversion 5%, hoping to detect a 2% relative lift: δ = 0.001, σ² = 0.05 × 0.95 = 0.0475, n = 0.76 / 0.000001 = 760,000 users per arm. Halving the detectable effect quadruples this. Many model improvements are too small to detect on modest traffic, which argues for bigger bets, more sensitive metrics or interleaving.

**Variance reduction (CUPED)**: subtract the part explained by pre-experiment behaviour, `Y' = Y − θ(X − X̄)` with θ = cov(X,Y)/var(X). Variance falls by a factor (1 − ρ²). With ρ = 0.6, 36% fewer users.

**Who belongs in the test.** A model touches only some users, and including the rest buries the effect. Booking.com's designs, as [summarised in 2019](https://blog.acolyer.org/2019/10/07/150-successful-machine-learning-models/):

| Situation | Design |
|---|---|
| Model needs a feature some users lack | Randomise only within eligible users |
| Output changes the page only sometimes | Compute it in both arms; compare only cases where it would have changed something |
| Is a null result due to the model or its delay? | Add a third arm that never calls the model. Control (called, not shown) against this arm gives the latency cost |
| New model against current | Control runs the current model; analyse only the cases where the two disagree |

If the models disagree for 10% of users, a 2% lift there is 0.2% overall. Since sample size grows with 1/δ², the undiluted analysis needs about 100 times fewer analysed users, so about 10 times less traffic (assuming similar variance).

**Test speed is an architecture property.** Indeed averaged one recommender improvement tested per quarter while every variant needed its own full model file. They then shipped the parts (user-to-cluster, cluster-to-jobs, per-user exclusions) and combined them at request time, so a variant ships only the part it changes ([2016](http://engineering.indeedblog.com/blog/2016/04/building-a-large-scale-machine-learning-pipeline-for-job-recommendations/)). When you design serving, ask what must be copied to run one more arm.

**Traps**

| Trap | Guard |
|---|---|
| Peeking until significant | Fixed horizon, or sequential tests made for it |
| Sample ratio mismatch (50/50 arrives as 50.6/49.4) | Chi-square on counts first; if it fails, discard the result |
| Many metrics | One primary metric; correct the rest or treat as exploratory |
| Novelty or learning effects | Run whole weeks, plot effect by day, holdback |
| Unit mismatch (randomise by user, analyse by request) | Cluster-robust or delta method |
| Dilution | Analyse only users for whom the variants would have differed; log the counterfactual trigger |
| Hidden latency change | Report latency per arm; test the model with the delay equalised, or use the third arm above |
| Shared training data between arms | Arms learn from each other; split or accept a bias towards zero |

## When users interfere with each other

Standard tests assume one user's treatment doesn't change another's outcome. Marketplaces, social feeds, auctions and shared inventory violate that.

- **Switchback**: alternate variants by time block and region. Standard for dispatch and pricing. Blocks must be longer than the carry-over; analyse by block.
- **Cluster randomisation**: by city or community. Fewer units, so weaker power.
- **Budget-split** for ads: divide advertiser budgets as well as users.
- **Geo tests with synthetic control** when only a few regions exist.

Slow metrics: find an early surrogate validated on past experiments, and confirm with the holdback.

## Launch decision

Write one page: offline delta with interval, slices, online primary effect with interval, guardrails, latency and cost change, fairness check, rollback plan, owner, retrain schedule. Ship when the interval excludes harm at the level you care about, not merely when p < 0.05. "Flat but simpler or cheaper" is also a valid reason: run it as a non-inferiority test with a margin set in advance.

For generative systems see [LLM evaluation and guardrails](llm-evaluation-and-guardrails.md): test sets, judges, release gates.

## Failures

| Symptom | Cause | Fix |
|---|---|---|
| Offline win, online loss | Skew, latency, position bias, proxy metric | Replay parity, then equal-latency test, then metric review |
| Win disappears after launch | Novelty, or winner's curse from picking the best of many | Holdback, shrink estimates |
| Sum of launches far above the actual trend | Winner's curse plus interaction | Holdback as the source of truth |
| Test never significant | Underpowered | CUPED, triggered analysis, larger change |
| Arms differ before launch | Bad randomisation or logging | A/A test |
