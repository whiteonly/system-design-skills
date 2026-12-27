---
name: sd-ml-systems
description: "Design, review and debug ML, LLM and AI agent systems: framing, metrics, labels, leakage, features, training, serving, drift. Covers recommendation, ranking, fraud, forecasting, moderation, vision, RAG, agents, MCP, prompts, context, evals, guardrails, fine-tuning, inference, AI coding tools. Use for 'suggest items to users', 'great offline but fails live', 'chatbot over our docs', 'my agent loops or forgets', 'cut our LLM bill', or ML design interviews. For search engines and data platforms use sd-search-geo-bigdata; for interview method, sd-interview."
---

# ML system design

A model is a small part of an ML system. Most failures come from the wrong target, leaked or skewed data, and missing feedback. Spend effort in that order.

## How to work a problem here

1. **State the decision.** Complete: *at time T, for entity E, using data known before T, predict Y over horizon H, so that action A follows rule R.* If you can't, ask. No model choice makes up for a missing decision.
2. **Price the errors.** Cost of a false positive, cost of a false negative, whether a person can catch them. This gives metric, threshold and automation level.
3. **Ask if ML is needed.** Name the rule or heuristic that gets part of the way. It becomes baseline and fallback.
4. **Find the labels.** Who makes them, how late, and does the system's own action hide them? Often this changes the framing.
5. **Do three sums**: base rate (what precision is possible), volume (predictions/s, items per request), and sample size for the test. They remove many designs early.
6. **Fix prediction time and freshness**, then choose batch, online, streaming or edge.
7. **Baseline, then the simplest adequate model.** Split by time. Add complexity only when it beats seed noise.
8. **Plan the path to users**: replay, shadow, canary, A/B, holdback, rollback.
9. **Close the loop**: log features as served, action, propensity and outcome; monitor; decide when to retrain.
10. **Check harm**: slices, privacy, abuse, appeal.

Give a recommendation with its conditions. State assumed numbers as assumptions. For a review of an existing system, start at steps 4, 6 and 9, where defects hide.

**When something is already broken**, find out which class it is before proposing changes:

| Report | Check first |
|---|---|
| Great offline, bad live from day one | Leakage, or training-serving skew: replay logged requests offline and diff features, then diff scores per row |
| Was good, declined slowly | Drift or stale model: quality by matured cohort |
| Changed suddenly | Upstream schema, feature default rate, new app version, automatic retrain |
| Offline gain, no online gain | Added latency, position bias, wrong proxy, underpowered test |
| LLM gives wrong answers | Was the right passage retrieved, and is it correct? Test stages separately |
| Model won't learn | Overfit one small batch; how it fails names the bug |
| Adding GPUs didn't help | Global batch kept fixed, or input-limited: profile one step |

## Decision guide

### Approach

| Situation | Recommend | Flips when |
|---|---|---|
| Tabular prediction | Gradient-boosted trees | Huge id spaces, sequences or multi-task: deep model with embeddings |
| Text or image classification | Pretrained encoder plus head; LLM to test and label | Low volume: keep the LLM. No labels: LLM first |
| Rank from millions | Retrieve, rank, re-rank | Under a few thousand items: rank all |
| Similarity | Embeddings with ANN | Under about 100,000 vectors: exact search |
| Forecasting | Seasonal naive, then global trees with quantiles | Few long series: classical statistics |
| Adversaries | Rules + model + review + graph | |
| Unseen classes possible | Abstain with a distance or energy score | |
| Regulated decision | Interpretable or constrained model, reason codes | Counsel accepts another explanation route |

### Serving

| Condition | Mode |
|---|---|
| Inputs known ahead, hours-old fine, high revisit rate | Batch into a key-value store |
| Answer depends on this request or session | Online |
| Must react to an event | Streaming |
| Private, offline, or per-keystroke latency | Edge |
| Heavy model but fresh context | Hybrid: precompute the heavy side |

### LLM applications

| Need | Use |
|---|---|
| Better format or behaviour | Prompt, schema, examples; then fine-tune |
| Private, fresh or citable facts | Retrieval; long context if the corpus is small and stable |
| Exact numbers | SQL or code tool |
| Known steps | Fixed workflow |
| Unknown steps, checkable result, reversible actions | Agent with limits |
| Irreversible or outward action | Human approval, whatever the model |
| Strict access rights | Filter in the search and in tools, never in the prompt |

Never let one agent combine private data, untrusted content and an outbound channel without a person or a hard control between them.

### Metric and test

- Rare positives: PR-AUC and precision at capacity, never accuracy.
- Scores multiplied by money or compared across models: calibrate.
- Act when p > C_FP / (C_FP + C_FN).
- Under- and over-prediction cost differently: predict the quantile Cu / (Cu + Co).
- Marketplace, pricing, dispatch or social graph: switchback or cluster test, not a plain user split.
- Sample per arm ≈ 16σ²/δ². If traffic can't reach it, use interleaving, CUPED or a bolder change.

### Build effort

| Component | Add it when |
|---|---|
| Feature store | Several models share features, or streaming features feed online models |
| ML platform | A third team repeats the same glue |
| Distributed training | One larger GPU with mixed precision still takes too long |
| Online learning | Patterns live for hours or less, and freshness was measured to matter |
| Vector database | The existing database's vector index fails on size, filters or latency |
| Multi-agent | Separate contexts or permissions are truly needed |

## Reference map

| Read | When |
|---|---|
| [framing-and-metrics.md](references/framing-and-metrics.md) | Starting any design; choosing metric, threshold, calibration; production against research |
| [data-and-features.md](references/data-and-features.md) | Labels, leakage, splits, imbalance, point-in-time joins, feature stores, prediction logs |
| [modelling-debugging-tuning.md](references/modelling-debugging-tuning.md) | Picking a model, baseline, fine-tuning an encoder, a model that won't learn, what to fix next, tests, hyperparameters, explanations |
| [distributed-training.md](references/distributed-training.md) | Memory limits, precision, multi-GPU, large batches, FSDP, LoRA, long jobs, ML platforms |
| [evaluation-and-experiments.md](references/evaluation-and-experiments.md) | Offline tests, confidence intervals, A/B, interleaving, off-policy, interference |
| [serving.md](references/serving.md) | Batch, online, edge; capacity, batching, quantisation, vector index, fallback |
| [monitoring-and-retraining.md](references/monitoring-and-retraining.md) | Skew, drift, alerts, retrain policy, online learning, incidents |
| [responsible-ml.md](references/responsible-ml.md) | Fairness, privacy, attacks, misuse, regulation, model cards |
| [recommendation-and-ranking.md](references/recommendation-and-ranking.md) | Feeds, two-tower, ranking, search relevance, ads, cold start |
| [fraud-and-moderation.md](references/fraud-and-moderation.md) | Fraud, fake accounts, content safety, review queues |
| [forecasting-vision-nlp.md](references/forecasting-vision-nlp.md) | Demand, arrival times, pricing, images, OCR, text, speech, clustering |
| [llm-internals.md](references/llm-internals.md) | How LLMs are trained and served, AI timeline, DeepSeek, KV cache, GPU sizing, self-host or API |
| [llm-applications.md](references/llm-applications.md) | Start here for any LLM feature: overview of RAG, agents, tools, evaluation, cost, prompt injection, open stack |
| [rag-and-vector-search.md](references/rag-and-vector-search.md) | Building or fixing document Q&A in depth: parsing, chunking, what embeddings miss, agentic RAG, HNSW, pgvector or vector database, GraphRAG |
| [prompt-and-context-engineering.md](references/prompt-and-context-engineering.md) | Writing or repairing a prompt, examples, sampling, structured output, what to put in the context window, compaction in long sessions |
| [ai-agents.md](references/ai-agents.md) | Workflow or agent, loop patterns, stopping, limits, one agent or many, hand-overs, A2A |
| [agent-memory-and-operations.md](references/agent-memory-and-operations.md) | Agent forgets, restarts from zero or acts twice; state, memory, durable runs, approvals, events, tracing, replay |
| [mcp-and-tool-integration.md](references/mcp-and-tool-integration.md) | MCP or CLI, designing and securing an MCP server, ChatGPT apps, embedding your own chat assistant |
| [ai-coding-tools.md](references/ai-coding-tools.md) | Working with coding agents: workflow, specs, rules files, permissions, token cost, subagents; building a code assistant |
| [llm-evaluation-and-guardrails.md](references/llm-evaluation-and-guardrails.md) | Test sets, LLM judges and how to validate them, RAG and agent metrics, release gates, guardrails and false blocks |
| [fine-tuning-llms.md](references/fine-tuning-llms.md) | Whether to fine-tune, data, memory, LoRA and QLoRA, preference tuning, reinforcement learning, small models, routing |
| [exercises.md](references/exercises.md) | Worked outlines for 27 classic questions; read only the one needed |
| [case-studies.md](references/case-studies.md) | What companies published, by theme |
| [sources.md](references/sources.md) | All links; search it, don't read it whole |

Typical sets: *design a feed* → framing, recommendation, serving. *Chat over documents* → LLM applications, RAG, LLM evaluation, then LLM internals if self-hosting. *Build an agent* → LLM applications, agents, agent memory and operations, MCP. *Payment fraud* → fraud, data, monitoring. *Interview question* → the matching exercise, then its topic file.

## Going deeper

| Level | Where |
|---|---|
| 1 Concept | This file; opening of each reference |
| 2 Mechanism | Formulas and worked numbers in the references: calibration, two-tower loss, KV cache, all-reduce |
| 3 Implementation | Code, SQL and config blocks in data, modelling, training, serving, LLM files; then official docs for the user's version |
| 4 Production | The failure table that ends each topic file, plus monitoring |
| 5 Papers, source, open problems | See below |

For level 5, open primary sources and don't rely on memory:

- **Practice**: Rules of ML; "Hidden Technical Debt in ML Systems"; "The ML Test Score".
- **Ranking**: papers on two-stage video recommendation, sampling-bias-corrected retrieval, DCN-V2, MMoE, ESMM, unbiased learning to rank, SASRec.
- **Experiments**: Kohavi, Tang and Xu's book; CUPED; switchback designs; doubly robust estimators.
- **Training and serving**: ZeRO, PyTorch FSDP, LoRA, Orca (continuous batching), PagedAttention, speculative decoding. Source code: vLLM's scheduler, XGBoost's histogram code, FAISS indexes.
- **LLMs**: Transformer, InstructGPT, DPO, DeepSeek-V3 and R1 reports, "Lost in the Middle".
- **Open problems**: reliable defence against prompt injection, long-horizon agent evaluation, unlearning, offline metrics that predict online results, calibrated uncertainty for generated text.

Then say plainly which facts you verified (with link and date) and which you recall. Model names, limits, prices, library defaults and legal dates change fast: always check them. If the user names a stack, read that version's docs before writing config.

To push a design further, take one component and ask: what is its p99, what happens at 10× load, what if its input is missing, stale or hostile, how would we notice, and how do we undo it?

## Common mistakes

- Choosing a model before the decision and the error costs.
- Random split on time-ordered or grouped data.
- Joining features by event time instead of when they became available.
- Treating unlabelled recent rows as negatives.
- Using downsampled or reweighted scores as probabilities.
- Learning only from what the current model let through, with no exploration.
- Scoring "users who will churn" when the action needs "users we can change".
- Improving the ranker when retrieval lost the item.
- Declaring a win from one seed, one slice, or a peeked test.
- Tuning the new model and leaving the baseline at defaults.
- Regularising a model that still underfits.
- Alerting on p-values of drift at large volume.
- Retraining automatically without a comparison against the live model.
- Upgrading an embedding model without re-embedding the index.
- Calling an LLM system "tested" after ten hand-tried prompts.
- Trusting an LLM judge that was never compared with people.
- Defending against prompt injection with more prompt text.
- Fine-tuning to add facts.
- Reporting averages when one group or language fails.
- Leaving no owner, fallback or retirement date for a model.

## Related skills

- `sd-search-geo-bigdata`: search engines, vector database internals, streams, lakes and warehouses.
- `sd-interview`: running the interview itself, estimation, timing.
- `sd-observability`: metrics, tracing and alerts in general.
- `sd-reliability`: timeouts, shedding, degradation around a model service.
- `sd-caching`, `sd-data-scaling`, `sd-messaging-events`: online stores, sharding, event pipelines.
- `sd-security-identity`: access control for tools and data.
- `sd-payments-fintech`: payment flow around fraud decisions.
- `sd-case-studies`: whole-product designs that contain an ML part.
- `system-design`: router when the topic is unclear.
