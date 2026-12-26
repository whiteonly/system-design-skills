# Fraud, abuse and content moderation

Both face adversaries, rare positives, delayed or disputed labels and a human review queue. Payment flows and ledgers belong to `sd-payments-fintech`.

Contents: Shared architecture · Fraud signals · Fraud labels · Fraud models · Decision policy · Fraud rings · Account and fake-user abuse · Content moderation pipeline · Moderation models · Human review · Measurement · Operating against adversaries · Failures

## Shared architecture

```
event -> cheap blocks (lists, velocity rules, hash match)
      -> features: request, history, device, graph, streaming counters
      -> model score (calibrated) + explanations
      -> policy engine: allow | add friction | review | block
      -> log everything -> outcomes, appeals, reviewer labels -> training
offline: ring detection, retroactive sweeps, rule mining
```

Keep the policy apart from the model. Analysts must change a threshold or a rule within minutes during an attack; a model takes hours or days. Rules cover the new and the known-certain, the model covers the broad middle.

## Fraud signals

| Family | Examples |
|---|---|
| Velocity | Attempts per card, device, IP, email in 1 min, 1 h, 1 day |
| Mismatch | Billing country against IP, time zone against locale |
| Novelty | First seen device, new address, age of account |
| Amount | z-score against own history and merchant norm |
| Behaviour | Typing and navigation speed, pasted card number |
| Graph | Accounts sharing a card, device or address; share of neighbours that are bad |
| Text | Disposable email domain, random-looking name |

Streaming counters need seconds of freshness: card testing makes hundreds of attempts in minutes. Use approximate sliding windows (bucketed counts per minute) keyed by entity.

## Fraud labels

- Chargebacks arrive weeks to months later and mix true fraud with "friendly fraud" and service disputes. Separate the reasons.
- Blocked transactions have no outcome. Release a small random sample under a loss cap, or infer from later behaviour and appeals.
- Manual reviewers' decisions are labels with their own errors; double-review a sample.
- Split by time, and group by card or account. A random split lets the same attack appear on both sides.

## Fraud models

1. Rules plus logistic regression with engineered features: quick, explainable.
2. Boosted trees: the usual production choice. Missing values and mixed types handled, millisecond scoring.
3. Sequence models over the account's events, and graph embeddings, usually added as features to step 2.
4. Anomaly detection (isolation forest, autoencoder): for discovery and queues, seldom good enough to block alone, since unusual is not the same as bad.

Lyft's write-up on the path from shallow to deeper models is linked in [modelling](modelling-debugging-tuning.md). Train with recent data weighted higher, and keep old attack types in the regression set because they return.

## Decision policy

Expected cost per action, p = probability of fraud, A = amount, m = margin rate, f = cost of annoying a good customer:

- allow: p × A
- block: (1 − p) × (m × A + f)
- review: fixed cost r, plus leftover error

A = 200, m = 10%, f = 10: allow costs 200p, block costs 30(1 − p). Break-even p = 30/230 = 13%. With r = 3, review beats allowing once 200p > 3, or p > 1.5%, and beats blocking until 30(1 − p) < 3, or p > 90% (assuming perfect review). Review capacity then trims this band from both sides.

Friction (one-time code, 3-D Secure, delay) sits between: it stops many attackers and loses some good users. Test its cost by experiment.

## Fraud rings

Individually normal accounts reveal themselves together. Build a graph (accounts, cards, devices, addresses, IPs), drop hub nodes such as public Wi-Fi, take connected components or community detection, score clusters by size, creation burst and shared rare attributes. Propagate risk with decay, never as proof alone: households share devices.

**Learn what counts as "similar".** Counting shared attributes treats a shared birth date like a shared bank account, though the first is easy to invent and the second is costly to obtain. Stripe trains the weight instead, to find merchants signing up repeatedly to defraud cardholders ([similarity clustering](https://stripe.com/blog/similarity-clustering)):

1. **Labels**: rings that analysts had already compiled by hand. Two accounts in the same ring make a positive pair, two from different rings a negative pair.
2. **Features on the pair**: same email domain, overlap in cards used, text similarity.
3. **Model**: XGBoost giving a similarity score, chosen for mixed tabular data, easy tuning and existing serving tools.
4. **Candidates**: all pairs are impossible (10M accounts make 5 × 10¹³). Take new accounts and pair them only with accounts sharing certain attributes.
5. **Cluster**: keep pairs above a threshold, then take connected components.
6. **Use**: analysts open clusters that contain a known bad account and judge the whole group at once.

It blocks hundreds of accounts a week with few false positives, by Stripe's account; no precision figure is given. The wider aim is economic: a bank account or ID used once is burnt, so every attempt costs the attacker new resources.

Watch two things when copying it. Connected components chain: A resembles B, B resembles C, and one weak link merges two groups, so cap cluster size or require several links before automatic action. And negatives drawn only between known rings teach "which ring", not "ring or honest"; add pairs of legitimate accounts that share a harmless attribute.

## Account and fake-user abuse

Layers: registration-time score, early behaviour, clusters, and reports. Bulk creation shows in patterned names, synchronised times and shared infrastructure. Rate-limit capability by trust, for example few messages for a new account, so late detection costs less.

LinkedIn's [funnel](https://engineering.linkedin.com/blog/2018/09/automated-fake-account-detection-at-linkedin) (2018) shows what each layer can know:

| Stage | Evidence | Action |
|---|---|---|
| Registration | One sign-up attempt, scored by a model | Low risk: in. Medium: a challenge. High: refused. One attack of 5M accounts was stopped in under a day |
| Cluster, soon after | Accounts grouped by shared attributes; the *cluster* is scored on how abnormal its distributions look | The label passes to every member, before any of them misbehaves |
| Activity | Known abuse patterns and anomalies | Catches single, hand-made fakes, but only after some behaviour |
| People | Member reports, investigators | Findings become features and labels |

Cluster features are the useful idea: 50 accounts with ordinary names are suspicious when all 50 share a pattern. Clusters also contain honest people (a class signing up from one school), so keep an appeal route when a label passes to members.

**Act at once or wait?** Immediate action limits harm but tells the attacker what failed. Block at once where the harm is direct; where it isn't, act on groups after an irregular delay so the triggering signal stays hidden.

## Content moderation pipeline

1. **Policy first.** Models enforce written categories with examples and severity. A vague policy gives inconsistent labels.
2. **Hash match** known illegal or removed media (perceptual hashes) before any model.
3. **Classify** per category: text, image, video, audio and their combination, since a harmless image with harmless text can be abusive together.
4. **Act by severity and confidence**: remove, limit reach, label, age-gate, queue, allow.
5. **Reactive path**: user reports, ranked by predicted severity × reach, with reporter reliability.
6. **Appeals** feed labels.
7. **Rescan** old content when the policy or model changes.

Timing: block before publishing for the most severe categories; for others publish and check within seconds, limiting spread until checked. Prioritise by predicted *views*: harm scales with exposure.

Video: sample frames (scene changes plus fixed interval), transcribe audio, read on-screen text, aggregate with max or attention, not mean, since one bad second counts. Live streams need rolling windows and fast escalation.

### Two stages: recall first, then precision

Yelp checks hundreds of thousands of photos a day, with bad ones rare ([2021](https://engineeringblog.yelp.com/2021/05/moderating-promotional-spam-and-inappropriate-content-in-photos-at-scale-at-yelp.html)). Stage 1 is cheap and tuned to miss little. Stage 2 is costly, tuned for precision, and sees only what stage 1 passes. A photo is flagged only if both agree, so false positives fall and the second model works on far less skewed data.

Worked example (assumed rates): 300,000 photos, 0.2% bad = 600. Stage 1 with 97% recall and 5% false positives passes 582 bad and 14,970 good, so bad rises from 0.2% to 3.7%. Stage 2 with 90% recall and 1% false positives leaves 524 bad and about 150 good: 78% precision at 87% recall. The recalls multiply, so what stage 1 misses is lost for good. Sample its rejects by hand.

| | Text-in-image adverts and scams | Inappropriate pictures |
|---|---|---|
| Stage 1 | Mostly heuristics: does it contain text or a logo? | Small ResNet trained on policy, plus a "contains people" model to raise recall |
| Stage 2 | Read the text, then regular expressions and a language model | Multi-label network, with thresholds adjusted by context |

**Context decides.** A lingerie photo belongs on a lingerie shop's page and not on a restaurant's. Pass the page category into the policy step rather than training one universal "bad" class.

**Around the models**: flagged items are hidden, then reviewed, then restored or kept hidden. Removed items feed a fuzzy matcher that discards repeats before any model runs. Closing a spammer's whole profile removes everything it posted, so catching one item is enough.

For video ([2024](https://engineeringblog.yelp.com/2024/03/moderating-inappropriate-video-content-at-yelp.html)) Yelp kept the same shape: match against removed videos, classify sampled frames with a model built on the photo one, combine the scores, hide and review. Checks run in parallel with video ingestion, and uploads from suspicious users are stopped earlier to save inference. How the scores are combined isn't stated.

## Moderation models

| Tool | Use |
|---|---|
| Small encoder per category | High volume, low latency |
| Embedding similarity to known bad items | Fast reaction to a new trend with few examples |
| Multimodal model | Meaning from image and text together |
| LLM with the policy in the prompt | New categories, explanations, hard cases, label production |

Cascade: hashes and small models on everything, LLM on the uncertain slice. LLM policies can be changed by editing text, which is powerful and needs the same versioning and regression tests as code. Test for language gaps, dialect bias, reclaimed terms, quotation, counter-speech and news. Attackers use misspelling, homoglyphs, text in images and coded words; normalise input and refresh vocabulary.

Legal duties exist for some categories (child sexual abuse material reporting, terrorist content deadlines, transparency reports). Route these to a specialist process, never to ad hoc handling.

Another example: [Etsy](https://www.etsy.com/codeascraft/machine-learning-in-content-moderation-at-etsy).

## Human review

- Size: 40,000 items a day × 45 s = 500 hours, about 84 reviewers at 6 productive hours, before peaks and double review.
- Order the queue by expected harm prevented per minute, with a maximum age so nothing starves.
- Quality: 5-10% double-reviewed, hidden gold items, calibration sessions, per-language staffing.
- Wellbeing: blur by default, greyscale, rotation, limits on severe material, support. This is a design requirement.
- Show the policy section and evidence; hide the model score on audit samples to avoid anchoring.

## Measurement

- **Prevalence**: share of *views* containing violations, from a random, view-weighted human sample. The honest headline number. At 0.1% prevalence, a sample of 10,000 views holds about 10 violations, a 95% interval of roughly 0.05% to 0.18%, so stratify by score to gain precision.
- Proactive rate: found before a report. Easy to inflate; never use alone.
- Precision from appeals is biased, since not everyone appeals. Sample.
- Fraud: loss in basis points of volume, false-decline rate, review rate, time to detect a new pattern.
- Always slice by language, region, customer age.

## Operating against adversaries

- Detection delay is the key number. Track the time from first event to first rule to first model update.
- Return vague errors and random delay to attackers; keep detailed reasons in the audit log and the lawful explanation route. An instant verdict is a free test bench: Yelp counts an unpredictable gap between upload and decision as a defence, weighed against spam waves that need fast removal.
- Yelp also avoided off-the-shelf moderation models, since attackers can practise on anything public. Secrecy buys time, not safety. A hosted model plus private rules, context and matching gets most of that benefit at lower cost.
- Keep a holdout of traffic with weaker controls where loss is affordable, to see what controls are worth.
- Expire rules: each needs an owner, measured precision and review date.
- Run red-team exercises. Attackers now use generative models for documents, voices and text at scale, so give less weight to "looks authentic" and more to history, device and graph.

## Failures

| Symptom | Cause | Fix |
|---|---|---|
| Fraud rate falls and complaints rise | Threshold too tight | False-decline sampling, price the friction |
| Model blind to a new attack | Labels late | Rules now, similarity search, quick labels |
| Precision falls slowly | Rule and model feedback, stale lists | Expiry, random release sample |
| Whole region blocked | Network-level feature dominating | Slice alert, cap on single signal |
| Review queue explodes | Score shift | Capacity-aware threshold, circuit breaker |
| Good content removed in one language | Weak language coverage | Per-language thresholds and labels |
