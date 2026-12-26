# LLM internals: how they came about, how they are trained, how they are served

Vendor details change monthly. Look up models, limits and prices in current docs; don't quote them from here.

Contents: Timeline · How a chat model is trained · What happens to a prompt · DeepSeek as a case · Inference mechanics · Memory and capacity sizing · Serving settings · Host yourself or call an API · Failures

## Timeline

| Period | What changed | Why it matters for design |
|---|---|---|
| 1950s-60s | Rules, symbolic systems, perceptron (1958) | Rules remain right for known logic |
| 1980s | Backpropagation popularised, statistical learning grows | Learning from examples |
| 1990s-2000s | SVMs, boosting, random forests, LSTM (1997), early CNNs | Still the best tools for tables |
| 2012 | Deep CNN wins ImageNet on GPUs | Data and compute scale |
| 2013-16 | Word vectors, GANs (2014), sequence-to-sequence with attention | Embeddings as a common currency |
| 2017 | Transformer | Parallel training over sequences |
| 2018-20 | BERT-type encoders, GPT-type decoders, scaling laws | Pretrain once, adapt many times |
| 2022 | Instruction tuning and human feedback reach the mass market as chat | Prompting replaces many small models |
| 2023-24 | Open weights, multimodal input, tool calling, retrieval, long context | LLM as a system component |
| 2024-26 | Reasoning models trained with reinforcement learning, agents, mixture-of-experts, small strong models | Test-time compute is a cost dial |

**Source corrections.** The source groups neural networks as a 1990s start with CNN, RNN and GAN as its three kinds. Neural networks go back to the 1950s, GANs date from 2014, and these are examples, not a full taxonomy. The transformer's gain came from removing step-by-step recurrence, so sequences train in parallel; at generation time output is still one token after another.

**Encoder or decoder?** [BERT](https://arxiv.org/pdf/1810.04805.pdf) (2018) hides 15% of the tokens and predicts them from both sides. A decoder predicts the next token from the left only. Reading both sides helps understanding: in BERT's own ablation, going left-to-right cut question-answering F1 from 87.9 to 77.8 (both without the next-sentence task). Decoders won for chat because they can generate, and size made up the gap. For high-volume classification, tagging, retrieval or reranking, a fine-tuned encoder is still far cheaper: BERT-Base has 110M parameters, against billions. Recipe in [modelling](modelling-debugging-tuning.md).

## How a chat model is trained

1. **Pretraining**: predict the next token over a huge filtered corpus. Gives knowledge and pattern completion. Nearly all the compute.
2. **Supervised fine-tuning**: examples of instructions and good responses. Gives format and helpfulness.
3. **Preference tuning**: people or models compare answers. Either train a reward model and optimise against it (PPO), or optimise the preferences directly (DPO and relatives, simpler).
4. **Reinforcement learning on checkable tasks**: maths, code and tool use where a program verifies the outcome. Produces long reasoning.
5. **Safety training and evaluation**, then distillation into smaller models.

**Source corrections.** A pretrained model *can* answer questions if prompted with examples; it's unreliable, not incapable. The reward model scores overall preference, not just relevance, and optimising it doesn't guarantee accuracy: over-optimisation gives flattering, wordy answers. PPO was the method of the 2022 systems and is now one option among several.

Consequences for builders: knowledge stops at a cutoff, rare facts are weak, fluent text says nothing about truth, and behaviour shifts between versions.

## What happens to a prompt

```
client -> gateway (auth, quota, budget)
 -> input checks (policy, injection signals, personal data)
 -> context builder (system rules, retrieved text, history, tools)
 -> router (which model, which settings)
 -> inference: queue -> prefill -> decode, streamed
 -> tool call? run it, append the result, loop
 -> output checks (schema, policy, citations)
 -> user; trace, tokens, cost, feedback logged
```

Checks before and after the model are common, as the source shows with moderation on both sides and a template reply on failure. In real systems the model itself is trained to decline too, and streaming complicates output checks: hold back a small window of tokens, or check in chunks and be able to retract.

## DeepSeek as a case

What the published record supports ([V3 report](https://arxiv.org/abs/2412.19437), checked December 2026):

- V3 is a mixture-of-experts model with 671B parameters and 37B active **per token**. It was pretrained on 14.8T tokens using 2.788M H800 GPU-hours.
- At an assumed 2 dollars per GPU-hour that is 5.576M dollars, the origin of the "about 6 million" headline. It is a rental-equivalent for the final V3 run and leaves out hardware ownership, staff, earlier research and failed runs.
- R1 is V3's base plus post-training with large-scale reinforcement learning on verifiable tasks. In 2025 its makers reported 294,000 dollars for that stage alone ([coverage](https://www.theregister.com/2025/09/19/deepseek_cost_train/)).

**Source corrections**
- The 6 million, 14.8T tokens and roughly 2,000 GPUs belong to V3, not to R1's own training.
- 37B is active per token, not per task. The chosen experts differ from token to token.
- GRPO was introduced in the same lab's earlier maths work, not with R1. It drops PPO's separate value network and scores each sampled answer against the average of its group.
- Most models are not "trained using supervised fine-tuning"; that is one late stage. R1 uses it too.
- "Open source" here means MIT-licensed weights. The training data was not released.
- Comparisons with a rival's GPU count and "85-90% cheaper" rest on unofficial figures or list prices at one date. The "52 languages" claim I could not verify. The app topped Apple's App Store; there is no "Apple Play Store".

**Design lessons that last**: sparse activation cuts compute but not memory, since all experts must be loaded; training cost and serving cost are separate; reasoning models trade tokens and delay for accuracy; open weights allow self-hosting and distillation.

## Inference mechanics

- **Prefill** reads the prompt in parallel. Limited by compute. Sets time to first token (TTFT).
- **Decode** emits one token per pass. Limited by memory bandwidth. Sets inter-token latency (ITL).
- Total ≈ TTFT + (output tokens − 1) × ITL. With 0.4 s and 20 ms, 300 tokens take 0.4 + 299 × 0.02 = 6.4 s. So shorter output is the strongest latency lever, and streaming the strongest perceived one.
- Decode speed ceiling for one stream ≈ memory bandwidth / bytes read per token. 16 GB of weights at 2 TB/s gives at most 125 tokens/s. Batching shares that read across requests.
- **KV cache** keeps attention keys and values so that earlier tokens aren't recomputed.
- **Continuous batching** adds and removes requests at every step instead of waiting for the slowest in a batch.
- **Prefix caching** reuses the KV of identical leading text. Put stable content first (system rules, tools, examples), variable content last. A timestamp at the top ruins it.
- **Chunked prefill** mixes slices of long prompts with ongoing decodes so one long prompt doesn't stall everyone. **Disaggregated** serving puts prefill and decode on different machines at large scale.
- **Speculative decoding**: a cheap drafter proposes several tokens, the large model verifies them in one pass. Same output distribution when done exactly; helps most at low load and with predictable text.
- **Quantisation**: 8-bit is usually near-lossless, 4-bit often acceptable. Evaluate on your task, especially maths, code and minor languages.
- **Constrained decoding** masks tokens that would break a grammar or schema. Guarantees form, not truth.

## Memory and capacity sizing

KV bytes per token = 2 × layers × KV heads × head size × bytes per value.

Example of an 8B-class model: 32 layers, 8 KV heads, head size 128, 16-bit: 2 × 32 × 8 × 128 × 2 = 131,072 bytes = 128 KiB per token. A full 8,192-token sequence takes 1 GiB.

On an 80 GB device: 16 GB for weights and 4 GB working memory leave 60 GB = 55.9 GiB, so about 55 sequences of full 8K length at once. Shorter ones fit more.

From traffic to devices: 20 requests/s at 6.4 s each means 128 concurrent (Little's law). If a measured device sustains 40 concurrent within the ITL target, you need 3.2, so 4, plus one for failure. Always measure with your own prompt and output lengths; published token rates assume theirs.

## Serving settings

For vLLM (checked against its docs in December 2026; names and defaults move):

```bash
vllm serve <model> \
  --max-model-len 16384 \
  --max-num-batched-tokens 8192 \
  --max-num-seqs 128 \
  --tensor-parallel-size 1 \
  --enable-prefix-caching
```

- Smaller `max-num-batched-tokens` (about 2,048) favours smooth ITL; larger favours TTFT and throughput.
- When KV space runs out, requests are preempted and recomputed. If the preemption counter climbs, lower `max-num-seqs`, shorten `max-model-len`, or add memory.
- Tensor parallel within a machine when the model doesn't fit; replicas for throughput when it does.
- Autoscale on waiting requests and KV use. Load balance by prefix affinity plus queue length, not round robin.
- Limit output tokens per request and per tenant, reject when the queue exceeds the deadline.

Watch: TTFT and ITL percentiles, queue time, running and waiting requests, KV use, preemptions, prefix hit rate, tokens/s in and out, finish reasons.

## Host yourself or call an API

| Prefer an API | Prefer self-hosting |
|---|---|
| Volume uncertain or spiky | Steady high volume keeps devices busy |
| Best quality needed | A small or tuned model is enough |
| Small team | Team can run GPUs on call |
| Contract terms satisfy privacy needs | Data must not leave, air gap |
| | Control over version, latency, custom decoding |

Break-even: API cost per month = tokens × price. Self-host = devices × hourly rate × 730 + people. At 20% utilisation self-hosted tokens cost five times the full-load figure. Put a thin interface in front so you can switch, but expect to re-tune prompts and re-run evaluations: models are not interchangeable.

## Failures

| Symptom | Cause | Fix |
|---|---|---|
| TTFT spikes for all | One very long prompt, or queueing | Chunked prefill, length classes, admission control |
| Throughput falls as load rises | KV preemption | Fewer sequences, shorter context |
| Prefix hits near zero | Dynamic text first, random tool order | Stable ordering |
| Same model, worse answers self-hosted | Wrong chat template, over-quantised | Compare token ids; test at higher precision |
| Different output at temperature 0 | Batch-dependent numerics, version change | Don't rely on exact match; pin versions |
| Costs jump | Long hidden reasoning, retries, loops | Token budgets per task and alerts |
