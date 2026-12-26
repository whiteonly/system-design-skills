# Experimentation platforms

A/B testing as a system: assignment, exposure logging, metrics, statistics, decisions.

## Architecture

```
config UI → experiment config (versioned) → SDKs evaluate locally
request → assign(unit, experiment) → variant → code path → exposure event ─┐
product events ────────────────────────────────────────────────────────────┤
                       lake → join exposures with metrics → stats engine → scorecard → decision log
```

It shares delivery with feature flags but adds randomisation, exposure logging and analysis. A percentage rollout without exposure logs is not an experiment.

## Assignment

```python
def bucket(unit_id, salt, n=10_000):
    return int(sha256(f"{salt}:{unit_id}".encode()).hexdigest()[:15], 16) % n

def variant(user, exp):
    if not exp.targeting(user): return None
    if bucket(user.id, exp.layer_salt) not in exp.layer_range: return None
    return exp.split(bucket(user.id, exp.salt))      # independent second hash
```

- **Deterministic hashing** means no storage, no network call, and the same answer in every service.
- **A distinct salt per experiment.** Reusing one makes the same users land in treatment everywhere, so effects carry over from one test to the next.
- **Two hashes**: one for traffic allocation, one for the split. With one, raising traffic from 10% to 20% can shift people between variants.
- **Layers**: experiments in one layer are mutually exclusive; different layers overlap with independent hashing. Overlap is the default because interactions are rare. Exclude only when two tests change the same element.
- **Unit**: user ID by default. Device or cookie before login (people clear cookies, inflating counts). Account for B2B. Session or request only for effects that do not persist.
- **Ramping**: 1% → 10% → 50%, watching guardrails. Adding users is safe; changing the *ratio* mid-test breaks simple pooling (Simpson's paradox). Restart instead.

**Reusing users without carry-over.** With exclusive experiments that start and stop at any time, free buckets hold people who just left another test. Giving them all to the next one carries old effects over. Spotify's answer (2020) is to rehash only the free users with a new salt, forming a tree of salts ([post](https://engineering.atspotify.com/2020/11/02/spotifys-new-experimentation-platform-part-2/)):

- Half the users are free and get 8 new buckets. Each now holds 1/16 of all users, so a test needing 25% takes 4 buckets, not 2. This *compensation factor* is 1 / 0.5 = 2.
- Space released by older tests cannot be used while a test on the new salt still runs, so fragmentation grows. Their rule is to start nothing new when the factor is above 5.
- Overlapping layers avoid the problem. Use this only where tests really must exclude each other.

**Quarterly holdback.** Spotify keeps a group out of all of a team's experiments for a quarter. Then one test gives half of that group everything that shipped, measuring the combined effect. After that the group is released and a new one is drawn.

**Exposure**: log when the user could *experience* the difference, not when assignment is computed. Logging everyone dilutes: if 10% reach the page, the measured average effect is a tenth of the real one. At equal variance that needs about 10 times more total traffic than analysing only the users who reached it. Use the same trigger condition in both arms.

## Metrics

- **One primary metric (OEC)** chosen beforehand, sensitive within weeks and tied to long-term value.
- **Guardrails**: latency, errors, crashes, unsubscribes, revenue. These can stop a launch. Test them for *non-inferiority* with a margin set beforehand: "not worse by more than 1%". A plain test with no significant result does not show that nothing was harmed. Success metrics get a superiority test with a minimum detectable effect ([Spotify, 2020](https://engineering.atspotify.com/2020/11/02/spotifys-new-experimentation-platform-part-2/)).
- **Diagnostics** explain but do not decide.
- **Ratio metrics** (clicks / views) with randomisation by user need the **delta method** or bootstrap, because views from one user are correlated. Treating each view as independent gives far too many false positives.
- Heavy tails (revenue): cap at the 99th or 99.9th percentile, defined in advance, and report uncapped too.
- Metric definitions live in one registry shared with BI.

## Sample size

For a proportion p and relative change r, two-sided 5% and 80% power:

`n per arm ≈ 16 · p(1 − p) / (p·r)²`

| Baseline | Relative lift to detect | Per arm |
|---|---|---|
| 5% | 5% | about 122,000 |
| 5% | 2% | about 760,000 |
| 5% | 1% | about 3.0 M |

Halving the detectable effect needs four times the sample. Run whole weeks (at least 1, usually 2) regardless of size, for weekday cycles.

**CUPED** reduces variance using each user's pre-experiment value: `Y' = Y − θ(X − mean(X))`, `θ = cov(X,Y)/var(X)`. Variance falls by ρ²; with ρ = 0.7 that is 49%, about half the time needed. It does little for new users, who have no history.

## Statistics that go wrong

| Trap | Effect | Remedy |
|---|---|---|
| **Peeking** and stopping at p < 0.05 | False positives far above 5%, over 20% with many looks | Fixed horizon, group sequential boundaries, or always-valid confidence sequences |
| **Many metrics** | 20 independent true nulls give 1 − 0.95^20 = 64% chance of a "win" | One primary; Holm or Benjamini-Hochberg for the rest. A quick rule from [LinkedIn's 2018 slides](https://cdn.oreillystatic.com/en/assets/1/event/269/Big%20data%20analytics%20and%20machine%20learning%20techniques%20to%20drive%20and%20grow%20business%20Presentation%201.pdf): 0.05 for metrics you expected to move, 0.001 for the others |
| **Low power** | A null is read as "no effect"; winners are exaggerated | Report the interval; pre-compute power |
| **Novelty and primacy** | Early spike or dip fades | Look by days since first exposure; run longer |
| **Segment hunting** | Always finds something | Pre-register; treat as hypotheses |
| **Winner's curse** | Sum of wins exceeds real growth | Holdout group for the quarter |

**Sample ratio mismatch (SRM)** is the most valuable check. Expected 50/50 and seen 50,500/49,500: χ² = 10.0, p = 0.0016, so something is broken. Small-looking, yet the result is not trustworthy. Causes: a variant crashes before logging, redirects lose users, bots, uneven triggers, caching. Do not analyse until explained. Alert at p < 0.001 or so, because the check runs on every experiment.

**Other automatic checks** ([Spotify, 2020](https://engineering.atspotify.com/2020/11/02/spotifys-new-experimentation-platform-part-2/)): a difference between the groups *before* exposure, more client crashes, and two non-exclusive tests changing the same configuration property. These checks run all the time, so they need sequential tests and a multiple-comparison correction too.

**A/A tests**: run many; p-values should be uniform. Fails mean wrong variance, or a broken pipeline.

**Bayesian or frequentist**: either is fine with a stated decision rule. Bayesian does not make peeking free if decisions must hold frequentist error rates.

## When a plain A/B test does not work

| Situation | Problem | Design |
|---|---|---|
| Marketplace, ride-hailing | Treated users take supply from controls | **Switchback**: alternate variants by region and time; budget split |
| Social features | Effects spread to friends | **Cluster** randomisation; low power, count clusters not users |
| Search and ranking | Low sensitivity | **Interleaving** first, then A/B |
| Pricing, one market | Few units | Geo experiments, synthetic control |
| Cannot randomise | Confounding | Difference-in-differences, regression discontinuity; weaker claims |
| Many arms, short life (headlines) | Regret matters | Multi-armed bandit; poor for unbiased estimates |

## Data pipeline

- Join: first exposure per user and variant, then metric events *after* that time.
- Scale: precompute user-day metrics once and join each experiment to them, instead of scanning raw events per experiment. Aggregate to (experiment, variant, day): n, Σx, Σx², Σxy is enough for means, variances and CUPED.
- Users exposed to both variants: exclude and report the share; over about 1% signals an identity problem.
- Daily scorecard, near-real-time guardrails for automatic shut-off.

## Platform health and governance

- Pre-launch checklist: hypothesis, primary metric, minimum effect, duration, owner, decision rule.
- Automatic stops for SRM and severe guardrail loss.
- **Rollouts use the same engine.** After a win, ramp gradually with guardrails under sequential testing, and give the team one daily verdict: continue, abort, or not enough data yet. Results appear during a test only if a sequential design was chosen; for fixed-horizon tests Spotify hides them until the end.
- Searchable history of results, including failures.
- Remove losing code; stale flags become incidents.
- Consider harm and consent: some tests (price, health, minors, emotional content) need review.

| Buy (Statsig, Eppo, LaunchDarkly, Optimizely, GrowthBook) | Build |
|---|---|
| Default. A warehouse-native option keeps data in place | Hundreds of tests at once, special designs, strict data rules |

**Monitor**: SRM rate, A/A false-positive rate, exposure loss, assignment latency (should be sub-millisecond in process), config propagation delay, share of tests reaching planned sample.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Users see both versions | Anonymous-to-login ID change, server and client salts differ | Identity stitching; assign once, pass along |
| Page flickers | Client-side assignment after render | Assign at server or edge |
| Everyone gets control | SDK timeout to defaults | Cached config; alert on default rate |
| Effects vanish after launch | Peeking, novelty | Sequential design; post-launch holdout |
| CDN serves one variant to all | Variant not in the cache key | Add it, or decide at the edge |

Not opened: Airbnb on [scaling its reporting framework](https://medium.com/airbnb-engineering/https-medium-com-jonathan-parks-scaling-erf-23fd17c91166).

## Level 5 pointers

Kohavi, Tang and Xu, *Trustworthy Online Controlled Experiments*; Deng et al. on CUPED and on the delta method; Johari et al. on always-valid inference; Tang et al. on overlapping layers at Google; Bojinov et al. on switchbacks. Open areas: interference at scale, long-term effects from short tests, heterogeneous effects.
