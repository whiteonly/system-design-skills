# Framing the problem and choosing metrics

Contents: Research and production want different things · Questions to settle first · Turning a product goal into a prediction · When not to use ML · Metric layers · Metrics by task · Thresholds from costs · Base rates · Calibration · Assumptions worth checking · Failure modes

## Research and production want different things

| | Research | Production |
|---|---|---|
| Objective | Best score on a fixed benchmark | A business outcome under latency, cost and staffing limits |
| Data | Frozen, usually clean | Shifting, partly missing, shaped by your own system |
| Compute focus | Training throughput | Inference latency and cost per prediction, plus retraining frequency |
| Complexity | Free if the score rises | Paid for daily in on-call, debugging, retraining |
| Fairness, explanation, rollback | Optional | Often the reason a launch is blocked |

Consequences for design:

- An offline gain must be priced. A large ensemble that adds 0.3% AUC but triples p99 is usually a loss. Distilling the ensemble into one model often keeps most of the gain.
- "One point of accuracy doesn't matter" is only true at low stakes. Going from 95% to 96% removes a fifth of all errors (5% to 4%). At 100M decisions a day that is 1M fewer mistakes; for a movie suggestion nobody notices. Argue in errors and their cost, not in accuracy points.
- Leaderboards reward selection luck. With many entrants scored on one test set, the winner's margin is partly noise. The same happens inside a team that evaluates 200 configurations on one validation set.
- Compute headlines are not a guide to what you need. Start from a pretrained model or gradient-boosted trees, not from a training run.

**Source correction.** The source quotes compute for the largest runs doubling about every 3.5 months. That fitted 2012-2018. Later estimates for frontier language models are slower, around six months per doubling (recalled from Epoch AI; check for a current figure). Its claim that big models are impractical as products has also aged: hosted and distilled large models are now a normal product component, while training one yourself still isn't.

## Questions to settle first

Ask only those whose answer changes the design.

1. **Decision.** What action changes because of the prediction, who or what takes it, and what happens today without it?
2. **Goal and guardrails.** Which business metric should move, and which must not get worse? A feed optimised for engagement, for ad revenue or for limiting misinformation is three different systems.
3. **Moment of prediction.** When exactly is it needed, and what is known at that instant? This fixes the features, the latency and the leakage risk.
   Example: a ride request stamped `2024-12-25 08:47 UTC`. [A 2026 field guide to ML systems](https://newsletter.systemdesign.one/p/machine-learning-system-design-interview) derives weekday, morning rush, holiday and weather from it. Two traps hide there. Rush hour needs the *local* time of the pickup point, not UTC. And weather isn't in the timestamp: it is a join, and must use what was known at that moment, not the weather recorded later.
4. **Cost of each error.** False positive against false negative, in money or harm. Is there a human fallback?
5. **Volume and latency.** Predictions per second, items scored per request, p99 budget, freshness.
6. **Labels.** Do they exist, how late do they arrive, who produces them, and does the system's own action hide them?
7. **Personalisation.** Global, segment or per user? Default to one global model with user features and embeddings. Per-user models multiply training, storage and monitoring; justify them (on-device keyboards are a fair case).
8. **Constraints.** Regulation, privacy, explanation duties, team size, launch date, what infrastructure exists.

## Turning a product goal into a prediction

Write this sentence before any modelling: *at time T, for entity E, using data known before T, predict Y over horizon H, so that action A is chosen by rule R.*

| Vague goal | Weak framing | Better framing |
|---|---|---|
| Suggest the next app | Multi-class over every installed app: fixed label set, retrain for each new app | Score (user, context, app) pairs with a binary or ranking loss; new apps are scored from their features |
| Reduce churn | Predict who will churn | Predict who changes behaviour if contacted (uplift); contacting certain leavers or certain stayers wastes the offer |
| Better feed | Predict clicks | Predict several outcomes (click, long dwell, reply, hide, report) and combine with explicit weights |
| Catch fraud | Fraud yes or no | P(chargeback within 90 days) × amount against friction cost, with allow / challenge / review / block |
| Delivery time | Predict the mean | Predict a high quantile, because lateness costs more than earliness |
| "Buy now or wait?" advice | Two-class label, almost always "buy" if prices mostly rise | Predict the price at each number of days left, so the user sees what a delay costs ([Skyscanner](forecasting-vision-nlp.md)) |
| Retry a failed card payment | Fixed rule, every four days | Rank the possible time slots by chance of success (below) |

**Try another framing before tuning the model.** Booking.com reports that some of its largest gains came from changing the set-up, for example learning a preference from review text instead of clicks, and that the first framing to come to mind is often not the best.

**When the decision is "when", rank time slots.** Dropbox replaced about ten hand-made billing retry policies this way ([2021](https://dropbox.tech/machine-learning/optimizing-payments-with-machine-learning)). An 8-day window was cut into 192 one-hour slots, and a gradient-boosted ranker ordered them using failure type, payment type and account usage. Two lessons carry over. First, a model for only the first retry, with the old rules behind it, proved the idea cheaply. Second, one model per attempt would have meant five models for five retries, so they moved to a single model asked again after each failure. At publication the first was live and the second still in an A/B test with positive early results; no size of gain is given. The logged outcomes come from the slots the old policy chose, so a copy of this needs some randomised timing, and card-network retry limits still apply.

Framings convert. Regression can be bucketed into classes (easier with skewed targets, and gives a distribution), ranking can be pointwise, pairwise or listwise, and clusters can become weak labels. Choose the form that matches the decision rule.

**Proxy labels.** The thing you want (satisfaction, trust, harm) is rarely logged. List how each proxy fails: clicks reward bait, watch time rewards length, reports reward brigading. Then add a counter-metric for each failure. "Did the viewer enjoy the film?" could mean finished it, rated it, or watched something similar next. Each trains a different recommender, so write down which one you chose and why.

**Decompose.** Split the task into parts that need learning and parts that do not. Eligibility, stock, licensing and policy belong in rules or queries. Learning belongs where the rule is unknown and data shows it.

## When not to use ML

Use a rule, query or lookup when the mapping is known, when there is no feedback to learn from, when one wrong answer is unacceptable and unreviewable, or when a heuristic already reaches the needed quality. A common sequence: ship the heuristic, log inputs and outcomes, use the logs as training data, keep the heuristic as baseline and fallback. The opposite sign also exists: when a rule set grows to the point where nobody can predict its interactions, a model is simpler to maintain.

Zinkevich's [Rules of ML](http://martin.zinkevich.org/rules_of_ml/rules_of_ml.pdf) remains the best short treatment of this ordering.

### A good first project: predict which work is wasted

Look for expensive work done for everyone and used by few: pre-rendering, cache warming, precomputed recommendations, eager indexing. A wrong "skip" costs a delay, not a harmed user, and the label arrives by itself.

Dropbox [Cannes](https://dropbox.tech/machine-learning/cannes--how-ml-saves-us--1-7m-a-year-on-document-previews) (2021) is the model case. Every previewable file used to get its preview built in advance.

- **Prediction**: will this preview be viewed in the next 60 days? Boosted trees on file extension, account type and 30 days of account activity. Accuracy just above 70%, which was enough.
- **Value**: about 40% of pre-builds rejected on held-out data. An estimated $1.7M a year of cost was replaced by $9,000 a year of ML infrastructure, at nearly 500M requests a day.
- **Guardrail**: agreed with the owning team before tuning. In a 1% A/B test the cache hit rate fell by a couple of points, while median and tail preview latency held.
- **Afterwards**: 3% of traffic stays without the model, so drift and savings remain visible.

Do the sum first: `saving = volume × share skipped × unit cost − missed items × cost of doing it late − running cost`. The case doesn't transfer when a miss is slow enough to lose the user, or when the work is cheap already.

## Metric layers

Keep four layers separate and write down how each links to the next.

1. **Loss**: differentiable, optimised in training (cross-entropy, pinball).
2. **Offline metric**: compares models on held-out data (PR-AUC, NDCG).
3. **Online metric**: moves within an experiment (conversion, chargeback rate), plus guardrails (latency, complaints, hides).
4. **Business outcome**: slow (retention, profit).

Booking.com reviewed about 150 customer-facing models and found that a better model score did not reliably produce a better business result ([summary of the 2019 paper](https://blog.acolyer.org/2019/10/07/150-successful-machine-learning-models/)). It offers four explanations, each with its own check:

| Explanation | Check |
|---|---|
| Value saturation: nothing more to gain on this surface | Plot business gain per launch; a flat tail says move elsewhere |
| Segment saturation: old and new model mostly agree, so few users see a difference | Measure the disagreement rate before testing, and analyse only those cases |
| Proxy over-optimised: clicks rise, bookings don't | Track proxy and goal side by side |
| Uncanny valley (explained there only by a picture): roughly, predictions that feel too knowing | User research, complaint and opt-out rates |

Add two from general practice: the new model cannibalises another surface, or its latency eats the gain. The latency effect is real: in Booking's test with artificial delay, about 30% more latency cost about 0.5% of conversion. Treat that ratio as theirs and measure your own.

Track offline delta against online delta over many launches. If the sign disagrees often, fix the offline metric before building another model.

## Metrics by task

| Task | Primary | Watch out for |
|---|---|---|
| Balanced classification | Log loss, ROC-AUC, accuracy | AUC ignores calibration and the operating point |
| Rare positives | PR-AUC, recall at fixed precision or at fixed review capacity | PR-AUC depends on prevalence: never compare across sets with different base rates |
| Probabilities used in arithmetic | Log loss, Brier, calibration error | A good ranker can be badly calibrated |
| Regression | MAE (median), RMSE (mean), pinball (quantile) | MAPE blows up near zero and favours under-prediction |
| Ranking | NDCG@k, MRR (one right answer), recall@k (retrieval stage) | Logged clicks carry position bias |
| Detection, segmentation | mAP over IoU thresholds, Dice or mIoU | Report small objects separately |
| Speech, OCR | Word and character error rate | A single wrong digit matters more than the average suggests |
| Clustering | Downstream task gain, human pair judgements | Silhouette rewards the shape of the algorithm |
| Generation | Task success, rubric scores, human or judge preference | BLEU and ROUGE correlate weakly with quality on open-ended output |

Always slice: by segment, language, device, new against returning, and by traffic value. An average improves while the segment that matters gets worse.

## Thresholds from costs

With calibrated probability p, false-positive cost C_FP and false-negative cost C_FN (correct decisions cost zero), act when

`p > C_FP / (C_FP + C_FN)`

A wrongly blocked order costs 5, a missed fraud costs 100: threshold = 5/105 = 0.048. A default of 0.5 would be far too timid. When cost depends on the item, use expected value per item: block when p × loss > (1 − p) × friction. When reviewers can handle N cases a day, take the top N by expected saving; the threshold then moves with volume.

**Source correction.** The source says a medical screening system must have no false negatives. No useful classifier guarantees that; the only way is to flag everyone. State a target sensitivity with a confidence interval, the resulting false-positive load, and the follow-up test. Zero misses in 300 positives still allows a true miss rate up to about 1% (rule of three: 3/300).

## Base rates

One million transactions, 0.1% fraud, a model with 90% recall and a 1% false-positive rate:

- fraud 1,000, caught 900
- legitimate 999,000, wrongly flagged 9,990
- precision = 900 / 10,890 = 8.3%

Accuracy is 98.99%, worse than the 99.9% from never flagging. Do this sum early: it shows whether you need a cheaper second-stage check, not a better headline metric.

**A first result that looks too good** is a finding, not a success. The field guide linked under question 3 says to suspect leakage above 95% on a first try, and imbalance too above 99%. Fixed limits mislead, though: with 1 positive in 10,000, "never" scores 99.99%. Compare with that trivial baseline and with what a person achieves. Then drop the strongest feature and ask when its value became known. Its example is a late-delivery model fed with "complaint filed", which exists only because the delivery was late.

## Calibration

Needed when scores from different models are compared, multiplied by money, or thresholded on cost.

- Check with a reliability plot per slice and expected calibration error; report bin counts.
- Fix after training on a separate split: Platt scaling (small data), isotonic (thousands of points or more), temperature scaling (one parameter, neural classifiers).
- If you keep only a fraction w of negatives in training, correct the output: `p = q / (q + (1 − q) / w)`. With w = 0.01 and q = 0.5, p = 0.5 / 50.5 = 0.0099.
- Class weights and focal loss distort calibration in the same way. Recalibrate or avoid them.
- Recalibrate more often than you retrain. Base rates move faster than relationships.

## Assumptions worth checking

| Assumption | Breaks when | Response |
|---|---|---|
| Y is predictable from X | The signal isn't recorded | Estimate a ceiling with human agreement or a flexible model; get new data |
| Independent, identically distributed rows | Many rows per user, time trends | Grouped and time-based splits |
| Similar inputs give similar outputs | Adversaries, discrete codes, thresholds | Trees, rules, adversarial tests |
| Linear boundary | Interactions | Crosses, trees, networks |
| Feature independence given class (naive Bayes) | Correlated words | Ranking may survive, probabilities won't |
| Normal errors | Money, latency, counts | Transform, or use a quantile or count loss |
| Tractable posterior (some generative models) | Rich latent structure | Variational or sampling approximations |

**Source correction.** The source attributes the independence assumption to neural networks. It belongs to empirical risk minimisation, so it applies equally to trees and linear models.

## Failure modes

| Symptom | Likely cause | Fix |
|---|---|---|
| Offline up, online flat | Proxy label, position bias, saturated surface, serving skew | Check skew first (see [monitoring](monitoring-and-retraining.md)), then the metric link |
| Metric good, users complain | Average hides a slice | Sliced evaluation as a launch gate |
| Model is right, nobody acts on it | No decision attached | Return to the framing sentence |
| Endless debate on model choice | No agreed error cost | Get the owner to price one false positive and one false negative |
| Goal moves mid-project | Several goals in one score | Separate predictions, combined by owned, documented weights |
