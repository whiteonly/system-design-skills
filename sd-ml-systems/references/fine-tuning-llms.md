# Fine-tuning LLMs, small specialised models and reinforcement learning

Whether to tune, what kind of training to use, how to size it, and how to ship the result. First compare with prompting and retrieval in [LLM applications](llm-applications.md). Memory and multi-GPU basics are in [training at scale](distributed-training.md); fine-tuning a text *encoder* is in [modelling](modelling-debugging-tuning.md).

Contents: Should you tune · Kinds of training · Choosing the base model · Data · Memory sum · LoRA and QLoRA · Preference tuning · Reinforcement learning · Small specialised models · Routing between small and large · Release gate · Serving and upkeep · Failures

## Should you tune

Tuning changes what the model does *by default*. A pattern repeated over thousands of examples sticks; a fact seen once or twice doesn't. A clinical note shows the difference: a general model knows the medicine but writes full sentences, where a clinician writes "70 y/o M w/ h/o HTN" ([a 2026 guide to domain models](https://newsletter.systemdesign.one/p/fine-tuning-ai-models)). That gap is form, so tuning closes it.

| Tune when | Don't tune when |
|---|---|
| Format still breaks on odd inputs after a clear prompt, examples and constrained decoding | A better prompt hasn't been tried |
| A house style must hold over long sessions | The facts change: use retrieval |
| Narrow, stable, high-volume task | Requirements still move; each cycle takes days to weeks |
| Latency needs a small model, as in autocomplete | You have no representative examples with edge cases |
| Data must stay on your machines | Nobody will own retraining |

**What each option costs** ([a 2026 fine-tuning guide](https://newsletter.systemdesign.one/p/llm-fine-tuning-guide-with-lora-and-qlora)): prompting costs tokens; retrieval adds an index and a pipeline; agents multiply calls; tuning takes GPUs, curated data and repeated cycles. They combine. A common mature design is a tuned model for form plus retrieval for facts.

**Break-even.** Monthly requests needed = (GPU rent + share of upkeep) / API cost per request. One GPU at an assumed $2.50 an hour is about $1,825 a month. Against $0.005 per API request, that is 365,000 requests, before staff time. The domain-model guide also puts the point at a few hundred thousand queries a month, lower against a flagship model with retrieval and higher against a mini model. Below it, building the data set usually costs more than the bill it saves.

**Source corrections**
- Both guides say that regulated data can't go to an outside API. Often it can, under the right contract (a business associate agreement for HIPAA, a processor agreement for GDPR). SOC 2 is an audit report, not a law on where data may be. Ask counsel, then decide.
- The fine-tuning guide lists "you need instant rollback" as a reason not to tune. Going *back* is quick if you kept the former model or adapter: switch the pointer. What is slow is going *forward* with a fix, since that needs new data and a new run.

## Kinds of training

| Kind | Data | Typical amount in the guide | Changes |
|---|---|---|---|
| Continued pretraining | Raw domain text | Hundreds of millions to billions of words | Vocabulary and domain knowledge |
| Supervised fine-tuning (SFT) | Prompt and ideal answer | 1,000-50,000 pairs | Format, style, task habits |
| Preference tuning (DPO, RLHF) | Two answers and which is better | 500-5,000 pairs | Tone, refusals, choices that are easier to compare than to write |
| Reinforcement learning with a checker | Tasks plus a program that scores results | Hundreds of tasks upwards (my estimate) | Multi-step reasoning and tool use |

Order of work: SFT, measure, then preference tuning for the behaviours that remain. Use continued pretraining only if the base model doesn't understand the field's language.

**Source corrections**
- The domain-model guide names BloombergGPT and Med-PaLM as continued pretraining. As I recall from their papers, BloombergGPT was trained from scratch on mixed financial and general text, and Med-PaLM adapted an already instruction-tuned PaLM with a small prompt-tuning method. Neither is a precedent for continued pretraining.
- The fine-tuning guide ties "new facts cause hallucination" to the superficial alignment hypothesis. That hypothesis says that pretraining supplies the knowledge and a small tuning set can shape the style. The link between new facts and hallucination comes from separate experiments. The practical advice is the same.

## Choosing the base model

1. **Smallest model that already understands the domain.** Start at 7-8B, or 1-4B for classification and extraction.
2. **Probe it.** The domain-model guide asks 20 domain questions and rejects a base that can't answer about half. Twenty is a rough screen: 10 of 20 has a 95% interval of about 30-70%.
3. **Instruct or base version.** Start from the instruct version if you want to keep instruction-following, which is the usual case. Start from the raw base for full control and a large data set.
4. **Licence, languages, context length**, and support in your serving engine.
5. **Chat template.** Each family marks roles with its own tokens. A wrong template raises no error, only worse answers. Print the token ids in training and in serving and compare.

Hosted tuning saves the GPU work but limits you to the models offered, and the result can't leave the provider. The list changes often, so check it.

## Data

- **Representative beats large.** Sample from real traffic, include hard and out-of-scope inputs, and write the refusals you want.
- **One standard.** If two experts would answer differently, settle that first, or the model learns the average.
- **Real first, synthetic to fill gaps.** Filter generated examples, and never test on them. A stronger model may write them (distillation); check that its terms allow this.
- **Split by source**: customer, document or time. Near-copies across the split make any model look good. Deduplicate against the test set.
- **Lock** data version, seed, base model revision and template, and write them on a model card. Otherwise nobody can repeat the run.
- **Learning curve**: train on 25%, 50% and 100%. If the last doubling gave nothing, collect better examples, not more.

Steps are few: 5,000 examples × 3 epochs / batch 16 = 938 updates. Check the evaluation set every 50-100 and keep the best checkpoint, since small sets overfit within an epoch or two.

## Memory sum

For 7B parameters, before activations:

| Set-up | Weights | Gradients | Adam state | Total |
|---|---|---|---|---|
| Full tuning, all in 16-bit | 14 GB | 14 GB | 28 GB | 56 GB |
| Full tuning, 32-bit Adam state | 14 GB | 14 GB | 56 GB | 84 GB |
| Full tuning, 32-bit throughout | 28 GB | 28 GB | 56 GB | 112 GB |
| LoRA, 16-bit base | 14 GB | under 0.1 GB | under 0.2 GB | about 14.3 GB |
| QLoRA, 4-bit base | 3.5-4.5 GB | same | same | about 4-5 GB |

This explains why sources quote different totals for the "same" job. The domain-model guide's 60-80 GB falls between the first two rows. Activations come on top and grow with batch and sequence length, so a 7B QLoRA run still wants a 16 GB card, and gradient checkpointing.

## LoRA and QLoRA

A weight matrix W stays frozen. Training learns two thin matrices whose product is added to it: `W·x + (α/r)·B·A·x`, with rank r. B starts at zero, so training begins exactly at the base model.

Size for a 7B model with width 4,096 and 32 layers, adapting the four attention matrices at r = 16: each needs 2 × 4,096 × 16 = 131,072 values; × 4 × 32 = 16.8M, or 0.24% of the model. In 16-bit the adapter is a 34 MB file.

| Setting | Start | Change when |
|---|---|---|
| Rank | 8-16 | Training loss stalls high: raise it |
| Target | Attention and feed-forward layers | Attention only for tiny tasks |
| Learning rate | 1e-4 to 2e-4 | Loss jumps: lower it |
| Epochs | 1-3 | Held-out score falls: stop |
| Loss mask | Answer tokens only | |

**QLoRA** keeps the frozen base in 4 bits and trains the adapter in 16. It needs the least memory but runs slower per step, and the served model should match what was trained: merging an adapter into a base of other precision shifts outputs slightly, so evaluate the exact file that you deploy.

**Limits.** The domain-model guide puts LoRA at 90-95% of full tuning's quality on most tasks, with a gap of a few points on hard ones. It explains the gap by capacity: a rank-16 adapter can hold only so much change. If more data and a higher rank stop helping, full tuning is next. It costs more and forgets more. Treat the percentages as a rule of thumb and test both ranks on your task.

## Preference tuning

DPO trains directly on pairs: raise the probability of the preferred answer relative to the rejected one, compared with a frozen copy of the starting model. It needs no separate reward model.

- Make pairs from the tuned model's *own* outputs, with the correction as the preferred one. Pairs far from what the model would say teach little.
- Keep the two answers similar in length, or the model learns "longer is better".
- Check facts and policy in preferred answers, not only tone (example in [LLM applications](llm-applications.md)).
- Relatives: ORPO merges SFT and preference learning into one stage; KTO needs only a good or bad mark per answer, which suits thumbs data.
- Watch the general regression set. Preference tuning can hurt skills that no pair mentions.

## Reinforcement learning

[A plain introduction to RL terms](https://newsletter.systemdesign.one/p/what-is-reinforcement-learning) (2026) treats the language model as the agent and everything outside it as the environment: user text, system prompt, tools, their results and errors. The **state** is all that the model can see when it picks the next step. For a chat model that is its context. This matters in design: if a needed fact isn't in the context, no reward can teach the model to use it.

The remaining pieces, from general knowledge:

| Term | For an LLM |
|---|---|
| Action | Next token, or a tool call |
| Policy | The model's probabilities for the next action |
| Reward | Score from a checker, a judge or a reward model |
| Trajectory | One full attempt |
| Exploration | Sampling several different attempts |
| Advantage | How much better an attempt was than expected |

**When it pays**: success can be checked by a program (tests pass, sum correct, database in the right state), a good answer is hard to write by hand, and the model already succeeds sometimes. At a 0% success rate there is no signal; at 95% there is nothing left to learn. Aim for tasks solved in 10-80% of tries.

**How a group-based method works** (GRPO, for example): sample several attempts per task, score each, subtract the group's average, and push up what beat it. With rewards 1, 0, 0, 1 the average is 0.5, so two attempts are pushed up and two down. If all score the same, that task teaches nothing.

**The model optimises the checker, not your wish.**

| Checker | What the model finds | Guard |
|---|---|---|
| Unit tests pass | Edits the tests or hard-codes the results | Tests out of reach, hidden second set |
| Judge likes the answer | Flattery, length | Facts checked in code, length limit, rotate judges |
| Ticket closed | Closes without solving | Reopen rate in the reward |
| Few steps | Skips the checks | Require the check as a condition |

Read attempts with the highest reward every day. Track a true metric that isn't in the reward. Penalise drift from the starting model. Run attempts in a sandbox that resets, and make sure that no real system is reachable.

For most product teams the order is prompt, SFT, preference tuning, and RL only with a sound checker. RL for choosing actions such as offers or timing is a different subject: see off-policy evaluation in [evaluation](evaluation-and-experiments.md).

## Small specialised models

A model of 1-8B parameters, tuned for one decision, can match or beat a frontier model on *that* decision.

**Reported case** ([2026](https://newsletter.systemdesign.one/p/fine-tuning-small-language-models)). A 3B model (SmolLM3), tuned in 74 minutes on a desk machine, reached 81.7% on a legal-labelling task. Claude Sonnet 4.6 had 77% and GPT-5.5 76.7%. Read it with care: the free part gives no test size and doesn't say how well the large models were prompted. With 300 test items the standard error of each score is about 2.3 points, so 4.7 points would need a paired test. Nor does the ranking carry over to other tasks.

| Good fit | Poor fit |
|---|---|
| Ticket routing, labelling, extracting fields from similar documents | Open-ended design, long code changes |
| Fixed set of answers | New kinds of question every day |
| High volume or strict latency | Low volume |

The same article gives counterweights worth quoting to anyone selling "specialised, so more reliable":

- Tuned small coding models score about 20-36% on real-world coding benchmarks, against 80-88% for frontier models.
- Legal research tools built for lawyers invented material in 17-33% of answers.
- Medical models gave answers free of hallucination 51% of the time, general models 77%.
- Tuning can weaken safety behaviour even when the training data is harmless.

**Before a small LLM, try something smaller.** For labels and routing, a tuned encoder of about 100M parameters, or logistic regression over embeddings, is often close in accuracy and far cheaper. Make it the baseline.

**Source correction.** The article says that the network trip to a hosted model often takes longer than the computation. A round trip is typically tens of milliseconds, while generating 200 tokens at 20 ms takes 4 seconds. Local small models are faster mainly because they compute less per token, have no shared queue, and give short answers.

**Four techniques, four jobs**: retrieval supplies facts, LoRA teaches the task, distillation transfers a larger model's answers, quantisation shrinks the file (a 7B model from about 14 GB to 4.5 GB in 4-bit). Evaluate after each one, since small losses add up.

## Routing between small and large

Two designs share one name:

| | Router | Cascade |
|---|---|---|
| Decides | Before any answer, from the request | After the small model has answered |
| Pays for | One model per request, plus the router | Small model always, large one on escalation |
| Needs | A predictor of "small is good enough" | A trustworthy confidence signal |
| Delay | Small, constant | Adds up on escalated requests |

Cascade cost with the small model at 1/25 of the price and 10% escalated: 0.04 + 0.10 = 0.14, so 86% less. If 40% escalate, 0.44, so 56% less. The escalation rate decides, not the price of the small model.

- A model's own statement of confidence is weak evidence. Use token probabilities over a fixed label set, agreement between samples, or a validator, and calibrate on labelled cases.
- Figures such as "95% of the quality at 85% less cost", which the article gives for open-source routers, hold for one benchmark and one pair of models. Plot your own curve of quality against share sent to the large model.
- Log the route with the outcome. Send a random 1-2% of small-model traffic to the large one too, or you will never see confident mistakes.
- Speculative decoding is no router. The small model proposes a few tokens at a time, and the large one checks every one of them, so the large model still runs for each request ([internals](llm-internals.md)).
- On a phone, a small local model can take everyday tasks and pass harder ones to the cloud. Tell users when data leaves the device.

## Release gate

Set these before training. The domain-model guide uses the marked limits; the rest is general practice.

| Check | Example limit |
|---|---|
| Task score on held-out real cases against the *best prompted* model | Better, with a paired interval |
| General ability on a public suite | Less than 5% loss (guide) |
| Inference cost against the hosted baseline | At least 50% lower (guide) |
| Out-of-scope requests | Refusal rate no worse |
| Safety and injection set | No worse than the base; run it every cycle |
| Format | 100% parse, with constrained decoding on |
| Memorised private data | Prompts that try to extract training records find none |

Then shadow, canary and A/B as for any model. Building the test set and the judge is in [LLM evaluation](llm-evaluation-and-guardrails.md).

## Serving and upkeep

- **Merged or separate.** Merge the adapter for one busy variant. Keep it separate to share one base between many variants; engines can load adapters per request. Limit how many are active and watch the first-use delay.
- **Isolation.** An adapter trained on one customer's data belongs to that customer. Choose it from the authenticated tenant, never from a request field.
- **Version as a set**: base revision, adapter, template, quantisation, prompt, sampling settings.
- **Retrain on evidence**: a falling score on fresh cases, a changed policy, or a retired base model. Budget for this; every new base means a new run and a new gate.
- **Deletion.** Data trained into weights can't be removed row by row. Keep personal data out, or be ready to retrain.

## Failures

| Symptom | Cause | Fix |
|---|---|---|
| Loss falls, answers get worse | Overfitting, or the prompt wasn't masked | Early stop, fewer epochs, check the mask |
| Fine in the notebook, poor when served | Template or precision differs | Compare token ids; evaluate the deployed file |
| Never stops, or repeats | No end token in the training examples | Add it; check the tokenizer |
| New facts come out garbled | Facts taught by tuning | Retrieval |
| Worse at everything else | Forgetting | Lower rate, LoRA, mix in general examples |
| Stops refusing what it should | Safety behaviour weakened | Add refusals to the data; gate on safety |
| Great offline, weak live | Duplicates across the split, synthetic test data | Split by source, test on real cases |
| Reward climbs, users see no gain | Reward hacking | Read top attempts, fix the checker |
| Cascade saves little | High escalation rate | Tune the threshold, better small model, or go straight to the large one |
| Prompted new model beats the tuned one | The baseline moved on | Rerun the comparison each quarter; retire the tuned model |
