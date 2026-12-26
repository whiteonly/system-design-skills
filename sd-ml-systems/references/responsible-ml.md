# Fairness, privacy, security and misuse

Contents: Where bias enters · Measuring fairness · Reducing harm · Explanations and appeals · Privacy · Attacks on models · Misuse · Regulation · Documentation · Failures

This is engineering guidance, not legal advice. Have counsel confirm obligations.

## Where bias enters

| Stage | Example | Check |
|---|---|---|
| Framing | Predicting healthcare *cost* as a stand-in for *need* | Does the proxy mean the same for every group? |
| Sampling | Speech data mostly from one accent | Coverage table by group against the real population |
| Labels | Arrest used as a label for crime; raters' own views | Rater diversity, agreement by group |
| Features | Postcode standing in for ethnicity | Try predicting the protected attribute from the features |
| Aggregation | One threshold or model for unlike groups | Slice calibration |
| Deployment | Staff override the model for some people only | Audit actions, not only scores |
| Feedback | More checks where past checks were | Random audits |

Removing the protected attribute doesn't remove the bias, and it removes your ability to measure it. Plan a lawful, access-controlled way to audit.

## Measuring fairness

| Criterion | Requires equal | Suits |
|---|---|---|
| Demographic parity | Selection rate | Outreach, exposure |
| Equal opportunity | True-positive rate | Benefits: qualified people get the same chance |
| Equalised odds | True- and false-positive rates | Both errors harm |
| Calibration within groups | Meaning of a score | Risk scores used by people |
| Counterfactual | Decision when only the attribute changes | Text and generation tests |

**You cannot have them all.** When base rates differ and prediction is imperfect, calibration within groups and equal false-positive and false-negative rates cannot all hold (Kleinberg et al.; Chouldechova, 2016-17). So the choice is a policy decision. Get it made by an accountable owner and written down.

Selection-ratio screen: group A selected 45%, group B 30%, ratio 0.67. That is below the 0.8 rule of thumb used in US employment practice, so investigate. Add confidence intervals; small groups fluctuate.

Google's [fairness course module](https://developers.google.com/machine-learning/crash-course/fairness/video-lecture) is a gentle introduction. Its opening point is the one teams skip: audit the training data *and* the predictions by group before launch, since a good overall loss shows neither.

## Reducing harm

1. **Data**: collect more from the under-served group, fix label definitions. Usually the best lever.
2. **Training**: reweighting, constraints or penalties on the chosen gap, worst-group optimisation.
3. **After training**: per-group calibration. Different thresholds by group may be unlawful in some domains and places; ask counsel first.
4. **Process**: human review for contested cases, appeals, narrower use, or not launching.

Gate releases on group slices like any other regression test, and keep measuring in production.

## Explanations and appeals

Someone refused a loan deserves a specific, true and useful reason. Design backwards from that: constrained features, reason codes mapped to plain language, a stored record of inputs and model version, a route to correct wrong data, a person able to change the outcome. Tools and their limits are in [modelling](modelling-debugging-tuning.md).

Human review fails when reviewers just agree with the machine. Measure override rate, plant known-wrong cases, and show evidence before the score.

## Privacy

**First question: do you need the data?** Then collect less, keep it for less time, coarsen it (age band, city), restrict access, and separate identifiers.

| Technique | Protects against | Does not |
|---|---|---|
| Pseudonymisation | Casual exposure | Re-identification by joining other data; still personal data under GDPR |
| k-anonymity | Simple linkage | Homogeneous groups, high-dimensional data |
| Differential privacy | Learning about any one person from outputs, with a stated budget ε | Costs accuracy, hits small groups hardest |
| Local DP on device | The collector itself | Needs very large populations |
| Federated learning | Central raw data | Updates can leak; combine with secure aggregation and DP |
| Trusted execution, encryption in use | Operators and other tenants | Side channels, overhead |

DP training (DP-SGD): clip each example's gradient, add noise, account for the total ε. Smaller ε means stronger privacy. Budgets add up over repeated queries and retrains. Fine-tuning a publicly pretrained model privately loses far less accuracy than private training from scratch.

**Local DP, worked.** Apple's [learning with privacy at scale](https://machinelearning.apple.com/2017/12/06/learning-with-privacy-at-scale.html) (2017) counts popular emoji and web domains without seeing any one user's true value:

1. On the device, hash the value into a vector of m bits and flip each bit at random. Store only the noisy version.
2. Wait, then send a random sample under a daily cap, with no device id or timestamp.
3. The server drops the IP address, shuffles, and keeps each use case apart.
4. Sum over everyone and correct for the known flip rate. Release only counts above a threshold.

| Method | Sent per record | Flip probability | Setting reported |
|---|---|---|---|
| Whole noisy vector | m = 1,024 bits (128 bytes) | 1 / (e^(ε/2) + 1) = 11.9% | Emoji, ε = 4, 2,600 candidates |
| One bit, after a Hadamard transform | 1 bit plus indexes | 1 / (e^ε + 1) = 1.8% | Domains, ε = 4, m = 32,768, 250,000 candidates |

The one-bit form saves bandwidth and costs some accuracy. What to check before copying it:

- **ε here is per record.** Several records a day add up, so publish the daily and lifetime budget, not only the per-record one.
- It suits counts and histograms over millions of users. With thousands of users the noise swamps the answer.
- The stripping and shuffling in steps 2-3 depend on trusting the operator. Only step 1 is a guarantee by itself.

**Deletion.** Trace a person through raw data, features, training sets, logs, embeddings, backups and models. Practical answer: delete upstream, exclude from the next training run, retrain on a schedule short enough to state in policy. Machine unlearning is not mature enough to be the only plan.

**LLM products** add: prompts and traces hold personal data, third parties process it, and shared caches or retrieval can cross tenants. See guardrails in [LLM applications](llm-applications.md).

## Attacks on models

| Attack | Shape | Defence |
|---|---|---|
| Evasion | Input crafted to be misclassified | Several independent signals, adversarial training, rate limits, retrain on new attacks |
| Poisoning | Bad training data or labels | Provenance, per-source caps, outlier checks, delay before learning |
| Backdoor in downloaded weights | Hidden trigger, or code in the file | Trusted source, hash pinning, `safetensors` not pickle, scanning |
| Extraction | Copying through queries | Quotas, coarse outputs, detection |
| Membership inference, inversion | Learning who was in the data | Less overfitting, DP, hide raw scores |
| Prompt injection | Instructions inside content | Privilege separation; see LLM file |
| Gaming | Honest users adapt to the metric | Change metric mix, cap influence of any one signal |

Loading a pickle checkpoint can run arbitrary code. Treat model files like executables.

## Misuse

Ask before launch: who could turn this against someone, at what scale, and what does the system add beyond existing tools? The report on [malicious use of AI](https://img1.wsimg.com/blobby/go/3d82daa4-97fe-4096-9c6b-376b92c619de/downloads/MaliciousUseofAI.pdf) (2018, 26 authors) gives a useful set of questions:

- **What gets cheaper?** The report's central point is that attackers used to choose between many crude attempts and a few tailored ones. Automation removes that choice. Look for steps in your product where human effort was the only brake.
- **What becomes hard to trace?** Distance and anonymity lower the cost of trying.
- **What new weakness does the system itself add?** Copies of one model fail on the same input at the same moment. An AI defence is also a new target.
- **Does it answer an attacker's question?** A public detector that returns a verdict is a free test bench: they adjust until it passes.

| Control | Works because | Limit |
|---|---|---|
| Hosted access, not released weights | You can limit rates, set terms, watch for abuse and switch off | Models can be copied through queries; power concentrates in one provider |
| Red team before launch | Finds misuse you didn't imagine | Repeat after each capability change |
| A private route to report model weaknesses, with a fix window | Same practice as software security | Some model flaws have no quick patch |
| Risk review before publishing | Decides full, delayed or limited release | Must state its reasons, or it becomes an excuse for secrecy |
| Rate limits and identity on bulk actions | Restores the cost of scale | Harms people who need anonymity |
| Provenance marks on media | Supports real content | Absence proves nothing, and marks can be stripped |

**Source correction.** When written, the report knew of no documented AI-driven attacks in the wild and treated most cases as forecasts. Cloned voices, tailored phishing text and synthetic media are now ordinary fraud tools, so plan for them as present threats. Its longer-lasting judgement is that people are harder to defend than software: put checks in the *process*, such as calling back on a known number before a payment.

Some inferences are harmful even when accurate: health, sexuality, religion, political views, immigration status. Do not infer them because you can.

## Regulation

Checked by web search in December 2026; confirm against official text.

- **EU AI Act**: risk-based. The 2026 amendment moved obligations for stand-alone high-risk systems (Annex III, such as hiring and credit) from August 2026 to 2 December 2027, and those for AI inside regulated products to 2 August 2028. Prohibitions and general-purpose model duties started earlier. See the [Parliament's file](https://www.europarl.europa.eu/legislative-train/package-digital-package/file-digital-omnibus-on-ai).
- **GDPR**: lawful basis, minimisation, impact assessment, and Article 22 limits on solely automated decisions with significant effects.
- **US sector law**: adverse-action reasons in credit, employment discrimination, housing, health data; plus state laws.
- Copyright and licence terms cover training data and model weights too. "Open" weights often carry use limits.

Build once for all of them: risk classification at project start, data lineage, versioned evaluation, decision logs, human oversight, incident process.

## Documentation

A one-page model card: purpose, out-of-scope uses, data sources and period, metrics by slice, known failures, fairness criterion chosen and by whom, owner, retrain cadence, retirement date. A dataset sheet: origin, consent, collection method, gaps. Generate the numbers from the pipeline so that they stay true.

## Failures

| Symptom | Cause | Fix |
|---|---|---|
| Fair overall, complaints from one group | Intersections not checked (for example older women) | Two-way slices with intervals |
| Fairness fell after a retrain | Only average metric gated | Slice gate |
| "Anonymous" data re-identified | Rare combinations | Coarsen, aggregate, DP |
| Personal data in logs | Raw inputs logged for debugging | Redact at source, short retention |
| Model memorised a secret | Duplicated text in training | Deduplicate, scan for secrets, output filter |
