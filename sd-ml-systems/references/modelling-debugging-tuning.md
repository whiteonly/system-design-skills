# Baselines, model selection, debugging and tuning

Contents: Baselines · Choosing a model family · Simple first, then ablate · Fine-tuning a pretrained encoder · Training problems · Debugging procedure · What to fix next · Testing ML code · Reproducibility · Hyperparameter tuning · Interpretability

## Baselines

Have all of these before arguing for a complex model:

| Baseline | Tells you |
|---|---|
| Random or majority class | The floor, and whether the metric is misleading |
| Simple rule (most popular, last value, seasonal naive) | Whether ML is worth it |
| Linear or logistic on a few features | Whether the data carries signal |
| Current production system | What you must beat |
| Human performance | A target, or the label noise ceiling |

If "open the app used most often" is right 70% of the time, a model at 72% has to justify its infrastructure. Report improvement over the strongest simple baseline, never over random.

## Choosing a model family

| Data and task | Start with | Move on when |
|---|---|---|
| Tabular, up to tens of millions of rows | Gradient-boosted trees (XGBoost, LightGBM, CatBoost) | Many high-cardinality ids, sequences, multi-task needs: deep model with embeddings |
| Small tabular | Regularised linear, trees; tabular foundation models are worth a trial | |
| Must be auditable by coefficient | Logistic, monotonic boosted trees, additive models | |
| Text classification, extraction | Embeddings plus linear head, or an LLM prompt to test feasibility | Volume or latency makes the LLM costly: fine-tune a small encoder |
| Images | Pretrained CNN or ViT, frozen, plus head | Enough labels to fine-tune |
| Open-ended text generation | Hosted or open-weight LLM with prompting | See [LLM applications](llm-applications.md) |
| Time series, many related | Seasonal naive, then global boosted trees on lags | Deep or pretrained forecasters if they win a backtest |
| Similarity, retrieval | Pretrained embeddings plus nearest neighbour | Fine-tune with in-domain pairs |
| Clustering | K-means, HDBSCAN on embeddings | |

First sort the problem: supervised or not, what the output is (class, number, ranking, set, sequence), and whether you need to generate or only to predict. The labels are not exclusive.

**Source corrections.**
- The source suggests nearest neighbours as the early choice for fraud. It is slow to serve over large history, sensitive to scaling and weak with mixed features. Boosted trees are the usual starting point; similarity search is useful as a feature or for linking rings.
- It also says deep learning needs a large dataset you may not have. Pretrained encoders and LLM prompting changed that: for text, image and audio, a deep model is often the *lowest-data* option. The advice still holds for tabular behaviour data.
- Adding a class need not mean rebuilding the system. Options: extend the output layer and fine-tune with replay of old data; use an embedding plus nearest prototype, so a class is a few examples; or keep a hierarchy and retrain one node. Re-evaluate old classes each time because of forgetting.

## Simple first, then ablate

Add one component at a time and keep it only if the gain exceeds seed noise. After the system works, remove components one by one. Things that commonly fail the test: extra losses copied from a paper, an ensemble member, half the features.

**An ablation holds only for the budget it was run at.** In the [BERT paper](https://arxiv.org/pdf/1810.04805.pdf) (2018) removing the next-sentence objective *hurt*: 88.4 to 84.9 on QNLI, 84.4 to 83.9 on MNLI. RoBERTa (2019, recalled) trained longer on more data and did as well or better without it. Repeat an ablation after a large change in data or training length.

Cloning a state-of-the-art repository and swapping in your data makes failures hard to localise. If you do clone, first reproduce the published number on their data, then change one thing.

## Fine-tuning a pretrained encoder

Defaults from the BERT paper that still make a sound first grid: learning rate 5e-5, 3e-5 or 2e-5; batch 16 or 32; 2 to 4 epochs. That is 18 runs, few enough to try all of them.

- **Small data is noisy.** The large model was sometimes unstable on small tasks, so they ran several restarts and picked by validation score. With 100,000 labels or more, results depended far less on these settings.
- **Frozen features first.** Concatenating the last four layers and training a small tagger on top gave 96.1 F1 on name tagging, against 96.4 fully fine-tuned. You compute embeddings once, then each experiment is cheap. Fine-tune when that last gap is worth it.
- **Unanswerable inputs**: score "no answer" as one more option, and tune its threshold on validation data.
- **Sequence length is a cost lever**, since attention grows with its square. BERT pretrained at 128 tokens for 90% of the steps and used 512 only for the last 10%.

## Training problems

| Symptom | Check first | Then |
|---|---|---|
| Loss flat from step 0 | Learning rate, frozen parameters, wrong labels, gradient not flowing | Dead ReLUs: lower rate, better init, GELU or leaky variant |
| Loss becomes NaN | Rate too high, log or division by zero, fp16 overflow | Gradient clipping, bf16, find the first bad layer |
| Loss oscillates | Rate too high, batch too small, unshuffled data | Warm-up, larger batch, shuffle |
| Train good, validation bad | Overfit or split mismatch | More data, augmentation, weight decay, early stopping, smaller model |
| Both bad | Underfit | Bigger model, longer training, better features, less regularisation |
| Validation better than train | Dropout active only in training, easier validation set, leakage | Evaluate train in eval mode |
| Sudden spikes | Bad examples | Log the highest-loss batch and look at it |
| Loss at start wrong | Init or loss bug | For C balanced classes expect ln C (10 classes: 2.303) |

## Debugging procedure

Most ML bugs do not crash. They cost accuracy silently. Work in this order:

1. **Look at the exact tensors entering the model**, decoded back to image or text, with labels. This finds more bugs than anything else.
2. **Check the initial loss** against theory.
3. **Overfit one small batch** (2-32 examples) with regularisation and augmentation off. The loss should approach zero. If not, the bug is in the model, loss or labels, and no amount of data will help. Read the failure with the table below.
4. **Feed zeros instead of inputs.** Real data must do better, or the inputs aren't being used.
5. **Beat the simple baseline** on a small slice of real data.
6. **Scale up** data, then the model, then regularise.
7. **Error analysis**: read 100 mistakes, tag the causes, count, fix the largest bucket. Many turn out to be label errors.

| One-batch loss | Suspect |
|---|---|
| Rises | Flipped sign in the loss, rate too high, softmax over the wrong axis |
| Explodes or NaN | exp, log or division somewhere; rate too high |
| Oscillates | Labels shuffled apart from inputs; rate too high |
| Settles above zero | Rate too low, gradient not reaching a layer, regularisation still on, wrong input to the loss |

Habits that make failures visible, from Tobin's [guide](http://josh-tobin.com/assets/pdf/troubleshooting-deep-neural-networks-01-19.pdf) (2019) and Karpathy's [recipe](http://karpathy.github.io/2019/04/25/recipe/) (2019):

- **Start small**: about 10,000 examples, a plain architecture, Adam at 3e-4, normalised inputs, no regularisation, under 200 new lines of code.
- **Set the last bias from the data.** For a regression with mean 50, start at 50. For 1 positive to 10 negatives, start at the logit of 1/11 (−2.3). Otherwise the first steps only learn the average, and the curve hides real progress.
- **Turn learning-rate decay off at first.** A schedule copied from another project counts in epochs of *its* dataset and can drive your rate to zero early.
- **Watch predictions on one fixed batch** as training runs. Jitter shows an unstable rate early.
- **Evaluate on the whole validation set**, not a smoothed average over batches.
- **Write the slow, specific version first**, then vectorise and assert equal output.
- **Label some examples yourself, twice.** Your disagreement with yourself estimates the noise ceiling.
- **Add one input signal at a time**, each with an expected gain.

Bugs worth checking by name:

- Evaluating in training mode, so dropout is active and batch-norm statistics shift: call `model.eval()` for evaluation and `model.train()` when training resumes. Also use `torch.inference_mode()`.
- Softmax applied before a loss that already includes it.
- Wrong axis in softmax, reshape used where transpose was needed, silent broadcasting of `(N,)` against `(N,1)`.
- Forgetting to zero gradients, or not dividing the loss when accumulating.
- Shuffling inputs without labels; padding tokens included in the loss.
- Flipping an image but not its box or left/right label; clipping the loss where the gradient was meant; an off-by-one that shows a sequence model its own answer; pretrained weights fed with a different mean and scale.
- Preprocessing that differs between training and serving (resize filter, channel order, tokenizer version, chat template).

**Source correction.** Karpathy's 2019 advice to stay with supervised pretraining for vision has aged. Self-supervised and image-text pretraining now give strong vision encoders, so a frozen one is a normal starting point.

## What to fix next

Split the error into gaps and work on the largest. Following Tobin's guide:

| Gap | Measured as | Work on it with |
|---|---|---|
| Underfitting | Train error − target | Bigger model first, then less regularisation, error analysis, other architecture, tuning, features |
| Overfitting | Validation − train | More data first, then normalisation, augmentation, weight decay, tuning |
| Distribution shift | Validation from live data − validation from training data | Look at errors found only in the live set; collect or synthesise those |
| Worn-out validation set | Test − validation | Collect a new validation set |

If training data differs from live data you need **two validation sets**, one from each. With only one you can't tell overfitting from shift.

The guide's invented pedestrian detector shows the use. Target 1%, train 20%, validation 27%, test 28%. The 19-point underfitting gap comes first, so a regulariser would be wasted work. A bigger model and rate tuning bring train to 0.8% but validation only to 12%. *Now* data, weight decay and augmentation pay.

For the shift row, tag errors by cause in both validation sets. If night scenes cost 0.1% in one and 1% in the other, night images are the next purchase.

The two authors differ on early stopping: Karpathy often prefers a larger model stopped early, Tobin lists early stopping as not recommended. Try it, but don't let it hide an overfitting gap you could close with data.

**Last few points**, once all else is done: averaging about five models gives roughly 2 points of accuracy and little beyond that (Karpathy). Distil the ensemble if you can't afford to serve it.

Uber's [Manifold](https://eng.uber.com/manifold/) is a tool for visual, model-agnostic error slicing.

## Testing ML code

| Test | Asserts |
|---|---|
| Shape and dtype | Output `(batch, classes)`, finite values |
| One step changes parameters | Every trainable tensor moves; frozen ones don't |
| Overfit fixture | Loss < 0.01 on 8 examples within N steps |
| No cross-batch leakage | Changing example 3 doesn't alter output for example 0 (catches wrong axis) |
| Causality | Changing token t does not alter logits before t |
| Feature parity | Offline and online paths give equal values on golden inputs |
| Behavioural | Invariance (name swap leaves sentiment unchanged), direction (more debt, higher risk) |
| Regression set | Known past failures stay fixed |
| Export parity | Exported or quantised model within tolerance of the original |

```python
def test_no_cross_batch_leakage(model, x):
    model.eval()
    x = x.clone().requires_grad_(True)
    model(x)[0].sum().backward()
    assert x.grad[0].abs().sum() > 0
    assert x.grad[1:].abs().sum() == 0
```

## Reproducibility

Seed Python, NumPy, the framework and data-loader workers, and record the environment. **Source correction:** a seed alone doesn't guarantee identical runs. GPU kernels, parallel reductions and library versions vary; deterministic modes exist and cost speed. More importantly, one seed measures one draw. Compare models across 3-5 seeds and report the spread. If two variants differ by less than the seed standard deviation, you have learned nothing yet. Melis et al. (below) reran one *fixed* seed and saw almost as much spread as from changing it, because the order of floating-point sums on the GPU varies.

Minimum run record: data snapshot id, commit, config, environment image, seed, metrics by slice, artefact hash. Any experiment tracker does this.

## Hyperparameter tuning

**Give baselines the same tuning budget as your method.** [Melis, Dyer and Blunsom](https://arxiv.org/pdf/1707.05589.pdf) (2017) tuned a plain LSTM and two newer cells with the same tuner and equal parameter counts. On Penn Treebank the 24M LSTM reached perplexity 58.3, against 62.2 and 59.7 for the newer cells (lower is better), whose own papers had claimed the lead. The gap on a second dataset was larger, a hint that the cell found by architecture search was fitted to the dataset it was searched on.

What to copy from their method:

- **Measure the noise, then set the bar.** Noise was about 0.4-0.5 points; they called only differences of 1.0 or more robust.
- **Expect the winner to fall back.** The best of many trials beat the average of its own reruns by about one standard deviation. That is selection luck. Report the rerun mean.
- **Budget honestly.** Good settings took up to about 1,500 trials. If you can afford 50, say that the ranking is provisional.

**Source correction.** The paper puts a grid of 5 values over 6 settings at nearly 8,000 trials. It is 5⁶ = 15,625 (6⁵ is 7,776), so its case against grids is stronger than stated.

**What to tune first**

| Model | Order |
|---|---|
| Boosted trees | Fix the learning rate at 0.03-0.1 and use early stopping for tree count; then leaves or depth, minimum child samples, row and column sampling, L2 |
| Neural network | Learning rate and schedule, batch size (as large as fits, then retune the rate), weight decay, dropout, width and depth |
| LLM fine-tune | Data quality, learning rate, epochs (1-3), LoRA rank |

**Methods**

| Method | Use when |
|---|---|
| Manual | Learning what matters, first dozen runs. Fine as exploration, unreproducible as a method |
| Grid | One or two parameters only |
| Random (log scale for rates) | Default start: 60 random trials have a 95% chance of one landing in the best 5% of the space (1 − 0.95^60 = 0.954) |
| Bayesian (TPE, Gaussian process) | Expensive runs, under about 20 parameters, moderate parallelism |
| Hyperband, ASHA | Many parallel workers and early scores that predict final ones |
| Population-based | Long runs that need changing schedules |

```python
import optuna

def objective(trial):
    lr = trial.suggest_float("lr", 1e-5, 1e-2, log=True)
    wd = trial.suggest_float("weight_decay", 1e-6, 1e-1, log=True)
    model = build(lr=lr, weight_decay=wd)
    for epoch in range(20):
        train_one_epoch(model)
        score = validate(model)
        trial.report(score, epoch)
        if trial.should_prune():
            raise optuna.TrialPruned()
    return score

study = optuna.create_study(
    direction="maximize",
    pruner=optuna.pruners.SuccessiveHalvingPruner(),
)
study.optimize(objective, n_trials=60)
```

Cautions: score on validation, never on test. With hundreds of trials you overfit validation, so confirm the top few on fresh data with several seeds. Go from coarse to fine: a wide random pass, then a narrower one around the best region. Look at parameter importance; usually two or three matter, with learning rate first. If the best value sits on a range edge, widen the range. Pruning penalises slow starters such as low rates with warm-up.

**Tuning a model that retrains on a schedule**: separate the two loops. Spotify's [user forecasts](https://engineering.atspotify.com/2022/06/how-we-built-infrastructure-to-run-user-forecasts-at-spotify/) (2022) refresh weekly but run the heavy search at the weekend, in parallel, which cut months on one machine to hours. Only the best few configurations are scored again on a final holdout.

Neural architecture search is the same idea over structure. It pays for edge models with hard latency limits ([Mercari's use for prohibited items](https://tech.mercari.com/entry/2019/04/26/163000)); elsewhere, take an existing efficient architecture.

## Interpretability

Ask who needs the explanation:

| Audience | Need | Tool |
|---|---|---|
| Developer | Find bugs and leakage | Permutation importance, SHAP, slice errors |
| Affected person | Actionable reason | Reason codes from a constrained model, counterfactuals ("approved if debt under X") |
| Regulator | Process and consistency | Documentation, inherently interpretable model, monotonic constraints |
| Reviewer on shift | Speed up the decision | Top evidence, similar past cases |

Limits: SHAP and LIME describe the model, not causes in the world. Correlated features split credit arbitrarily. Attention weights are not explanations. An LLM's stated reasoning is not a faithful trace of its computation.

The accuracy cost of interpretability is often small on tabular data. Measure it before accepting a black box for a regulated decision. Lyft's move from logistic regression to deeper fraud models is described in the source as exactly this trade ([post](https://eng.lyft.com/from-shallow-to-deep-learning-in-fraud-9dafcbcef743)).
