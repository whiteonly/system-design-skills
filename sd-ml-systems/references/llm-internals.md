# LLM internals: how they came about, how they are trained, how they are served

Vendor details change monthly. Look up models, limits and prices in current docs; don't quote them from here.

Contents: Timeline · Model families · How a chat model is trained · What happens to a prompt · Tokens, context and streaming · DeepSeek as a case · Inference mechanics · Attention memory: two different tricks · Memory and capacity sizing · One model across several GPUs · Choosing an engine · Serving settings · Host yourself or call an API · Cost model for a chat product · Failures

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

## Model families

[A 2026 primer on generative systems](https://newsletter.systemdesign.one/p/generative-ai-system-design) splits generators by how they produce output. The split decides the shape of the service:

| | Autoregressive (chat, code) | Diffusion (most image and video) |
|---|---|---|
| Generates | One token after another | Whole picture at once, refined from noise in about 20-50 steps |
| Time grows with | Output length | Steps, resolution, length of clip |
| User sees | Text streaming | Progress bar; 10-60 s for an image, minutes for video |
| Serve as | Open stream | Job with queue, status, result in object storage |
| Batch by | Tokens, changing every step | Same size and step count |
| Limit abuse by | Tokens | Jobs and pixels |

The primer puts one image at roughly 10-100 times the compute of a typical chat reply, so meter the two separately. Speech and music use either method or both.

A text prompt can steer a picture because models such as CLIP place text and images in one shared vector space. The same property gives you image search by text.

**Language model shapes**: encoder only (understanding), encoder-decoder such as T5 (translation, rewriting), decoder only (chat), and mixture-of-experts, which is a way to build the layers of any of these. Mixtral 8x7B has 46.7B parameters and uses about 12.9B per token.

**Source corrections** to the primer. Experts aren't subject specialists, with one for Python and another for French history. The choice is made per token and per layer, and studies of open models mostly find patterns of syntax and token type. And a reply of 1,000 tokens costs ten times one of 100 only for the *output* part; with a long prompt the totals are much closer.

**Proprietary, open-weight, open-source.** Open weights can be downloaded and tuned, but data and training code usually stay private. Fully open models publish those too. Check the licence, since many open-weight ones restrict use.

## How a chat model is trained

1. **Pretraining**: predict the next token over a huge filtered corpus. Gives knowledge and pattern completion. Nearly all the compute. The filter removes duplicates (one news story sits on hundreds of sites, and repeats are memorised), personal data, and low-quality or harmful text; some of the last may be kept, labelled, so the model can learn to refuse it.
2. **Supervised fine-tuning**: examples of instructions and good responses. Gives format and helpfulness.
3. **Preference tuning**: people or models compare answers. Either train a reward model and optimise against it (PPO), or optimise the preferences directly (DPO and relatives, simpler).
4. **Reinforcement learning on checkable tasks**: maths, code and tool use where a program verifies the outcome. Produces long reasoning.
5. **Safety training and evaluation**, then distillation into smaller models.

**Source corrections.** A pretrained model *can* answer questions if prompted with examples; it's unreliable, not incapable. The reward model scores overall preference, not just relevance, and optimising it doesn't guarantee accuracy: over-optimisation gives flattering, wordy answers. PPO was the method of the 2022 systems and is now one option among several.

Tuning a model yourself, from LoRA to reinforcement learning: [fine-tuning](fine-tuning-llms.md).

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

## Tokens, context and streaming

This follows one request the way [a 2026 walk-through of inference](https://newsletter.systemdesign.one/p/how-llm-inference-works) does, with the design consequences added.

**Tokens.** Byte pair encoding starts from small units and keeps merging the most frequent neighbours, so common words become one token and rare ones several. Consequences:

- Count with the model's own tokenizer. "Four characters per token" is an English average; code, tables and many other languages use more tokens.
- Changing model changes the count, and with it cost, limits and chunk sizes.
- Models see tokens, not letters, so spelling, counting characters and long numbers are weak spots. Use code for them.

**Context window.** System text, tool definitions, history, documents and usually the output all share it. The model remembers no earlier turns by itself: the application (or a stateful API) sends them again, and something must decide what to drop or summarise. Reserve the output's share before filling the rest.

**Streaming** doesn't make generation faster; it moves the first visible word forward.

| | Server-sent events | WebSocket |
|---|---|---|
| Direction | Server to client, over plain HTTP | Both |
| Fits | Chat replies | Live voice, interrupting while audio plays |
| Watch | Proxies that buffer; idle time-outs | Long-lived connections, own reconnect logic |

- Group tokens into chunks of about 30-50 ms. One message per token costs more in overhead than it adds in smoothness.
- When the client disconnects, cancel generation. Otherwise the GPU, and your bill, run on for nobody.
- Send an explicit end event with finish reason and usage, so that a cut connection isn't mistaken for a finished answer.
- Status 200 has already been sent when an error occurs mid-stream. Define an error event.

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
- **Continuous batching** adds and removes requests at every step instead of waiting for the slowest in a batch. Take four requests that need 20, 100, 50 and 200 tokens ([example](https://newsletter.systemdesign.one/p/how-to-optimize-llm-inference), 2026). A static batch holds 4 slots for 200 steps, so 800 slot-steps for 370 tokens: 46% used. The idea comes from the Orca system. A newcomer still needs prefill and cache space before it can join.
- **Admission** checks more than a free slot. A running request's cache grows with each token, so letting in everything that fits *now* leads to preemption later. Schedule by arrival, or by priority with ageing so that low priority isn't starved.
- **Prefix caching** reuses the KV of identical leading text. Put stable content first (system rules, tools, examples), variable content last. A timestamp at the top ruins it.
- **Chunked prefill** mixes slices of long prompts with ongoing decodes so one long prompt doesn't stall everyone. **Disaggregated** serving puts prefill and decode on different machines at large scale.
- **Speculative decoding**: a cheap drafter proposes several tokens, the large model verifies them in one pass. Same output distribution when done exactly; helps most at low load and with predictable text.
- **Quantisation**: 8-bit is usually near-lossless, 4-bit often acceptable. Evaluate on your task, especially maths, code and minor languages.
- **Constrained decoding** masks tokens that would break a grammar or schema. Guarantees form, not truth.

## Attention memory: two different tricks

The names are alike and often confused. The optimisation article linked above separates them well:

| | PagedAttention | FlashAttention |
|---|---|---|
| Problem | Where the KV cache is stored | How attention is computed |
| Without it | Reserve one contiguous area for the longest possible answer. A reply that may take 1,000 tokens and stops at 100 wastes 90% | Write the full score matrix to GPU memory and read it back: 2,000 tokens give 4 million scores per head |
| Idea | Fixed-size blocks plus a table, like virtual memory. Allocate as the answer grows; two requests can point to the same prefix blocks | Work in tiles that fit the fast on-chip memory; never store the full matrix |
| Gain | More sequences at once. The vLLM paper (2023) reported 2-4× throughput at similar latency against the servers of that time | Faster, and extra memory grows linearly with length |
| Doesn't change | Size of the cache per token | The result (it is exact), or the quadratic arithmetic |

Both are standard in today's engines, so you rarely choose them. Knowing them helps to read the symptoms: preemption is a cache-space problem, slow prefill on long prompts is a compute problem. To shrink the cache itself, choose a model with fewer KV heads, or cut context.

Shared prefixes have a side effect: a faster first token can reveal that someone else sent the same text. Separate the cache by tenant if prompts are confidential.

## Memory and capacity sizing

KV bytes per token = 2 × layers × KV heads × head size × bytes per value.

Example of an 8B-class model: 32 layers, 8 KV heads, head size 128, 16-bit: 2 × 32 × 8 × 128 × 2 = 131,072 bytes = 128 KiB per token. A full 8,192-token sequence takes 1 GiB.

On an 80 GB device: 16 GB for weights and 4 GB working memory leave 60 GB = 55.9 GiB, so about 55 sequences of full 8K length at once. Shorter ones fit more.

From traffic to devices: 20 requests/s at 6.4 s each means 128 concurrent (Little's law). If a measured device sustains 40 concurrent within the ITL target, you need 3.2, so 4, plus one for failure. Always measure with your own prompt and output lengths; published token rates assume theirs.

## One model across several GPUs

First ask which problem you have ([source](https://newsletter.systemdesign.one/p/how-llm-inference-works-at-scale), 2026). If the model doesn't *fit*, split it. If it fits and requests *queue*, run more copies. Splitting a model that fits adds communication and is worth it only for lower latency per token.

70B parameters at 2 bytes are 140 GB. Two 80 GB cards hold 160 GB, which leaves 20 GB for cache and working memory, so few users. Plan four cards, or 8-bit weights (70 GB) on two.

| Split | Each GPU holds | Good for | Price |
|---|---|---|---|
| Tensor parallel | A slice of every layer | Latency and memory inside one machine | Exchange at every layer: needs NVLink-class links |
| Pipeline parallel | A run of layers, such as 20 of 80 | Crossing machines | One token still passes all stages in turn, so no latency gain; idle stages unless several batches are in flight |
| Expert parallel | Some of the experts | Large mixture-of-experts models | Uneven load: a popular expert queues while other cards wait |

Common pattern: tensor parallel inside the machine, pipeline between machines, copies on top. A mixture-of-experts model computes like a small model and occupies memory like a large one, because an expert that is idle now may be chosen for the next token. Watch load per expert GPU, not only the average.

A copy that spans several GPUs fails as a whole when one of them fails. Count spare capacity in whole copies.

## Choosing an engine

| Engine | Choose for | Note |
|---|---|---|
| vLLM | General default, wide model support | Paged cache, continuous batching |
| SGLang | Many calls sharing beginnings: agents, few-shot, structured output | Prefix tree (RadixAttention) finds shared text automatically |
| TensorRT-LLM | Top speed on NVIDIA hardware for a stable model | More build and tuning work |
| llama.cpp | Laptops, CPUs, Apple hardware, edge | Quantised models; not aimed at large multi-user load |
| Text Generation Inference | Existing installations only | In maintenance mode; Hugging Face points new users to vLLM or SGLang (same source, December 2026) |

Benchmark two of them with your own lengths, arrival pattern and latency limits. Differences between engines shift with each release and are often smaller than the effect of settings.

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

## Cost model for a chat product

[A 2026 article on scaling to a million users](https://newsletter.systemdesign.one/p/llm-inference-cost-optimization) works through an example that is easy to adapt. Its prices are a snapshot: $2.50 and $15 per million input and output tokens for the large model, $0.75 and $4.50 for the small one.

Load: 100,000 conversations a day × 8 requests, each with 1,024 fixed + 400 variable input tokens and 300 output. Over 30 days: 24M requests, 34.2B tokens in, 7.2B out.

| Step | Monthly | Notes |
|---|---|---|
| Large model only | $193,440 | $0.064 per conversation. Input 85,440, output 108,000 |
| 70% to the small model | $98,654 | Small model costs 30% of the large, so × (0.3 + 0.7 × 0.3) = 0.51 |
| + 30% served from a semantic cache | $69,058 | × 0.7 |
| + prefix cache on the fixed part, reads at 10% of price | about $49,300 | My sum, assuming that every request hits |

The article arrives at about $48,000 with further prompt trimming. (It gives $98,635 for the second step; the stated prices yield 98,654.)

What the table teaches:

- **Output is now 78% of the bill** (38,556 of 49,317). The next saving is shorter answers and less hidden reasoning, not shorter prompts.
- **Set reasoning effort explicitly.** Hidden reasoning is billed as output, and a new model's default can raise the bill while the visible answer stays the same.
- **Don't trim a prompt below the provider's cache minimum.** The article gives 1,024 tokens for OpenAI. A 900-token prefix at full price costs far more than 1,024 at a tenth. Cache *writes* may cost extra (about 1.25-2× at Anthropic, by its account), so caching something used once loses money.
- **200 more prompt tokens** at 1M requests a day are 6B tokens a month: $15,000 at the large model's price, before caching.
- **Divide by success.** At 90% success, $0.0645 per conversation is $0.072 per solved one.

**Test the assumptions before copying them**

- *400 tokens for history and message* is too low for eight turns unless history is cut. With 50-token questions and 300-token answers, the variable part averages 50 + 3.5 × 350 = 1,275 tokens per request, which raises total input by 61%.
- *30% semantic hits* suits public questions. In a chat, only the first turn is likely to match an earlier one; later turns depend on context. If just first turns hit, the ceiling is 1 in 8, or 12.5%.
- A semantic cache key needs tenant, permission scope, and prompt, model and index versions. Never replay an answer to a request that performs an action. Measure *false* hits by sampling.

**When to leave the API.** The article's own estimate has the two about equal at 100,000 conversations a day ($48,000 against $49,560) and self-hosting 38% cheaper at a million. It warns that lower measured throughput wipes out the gain. So optimise the API bill first, benchmark throughput with your model, and only then compare. Four limits can force the change earlier: margin per conversation, latency targets, provider rate limits, data location.

For work without a deadline, batch interfaces cost less (50% off at OpenAI within 24 hours, by the same source).

## Failures

| Symptom | Cause | Fix |
|---|---|---|
| TTFT spikes for all | One very long prompt, or queueing | Chunked prefill, length classes, admission control |
| Throughput falls as load rises | KV preemption | Fewer sequences, shorter context |
| Prefix hits near zero | Dynamic text first, random tool order | Stable ordering |
| Same model, worse answers self-hosted | Wrong chat template, over-quantised | Compare token ids; test at higher precision |
| Different output at temperature 0 | Batch-dependent numerics, version change | Don't rely on exact match; pin versions |
| Costs jump | Long hidden reasoning, retries, loops | Token budgets per task and alerts |
| GPUs busy after users left | Disconnect not passed on | Cancel generation when the stream closes |
| Text arrives in one lump | Proxy or compression buffers the stream | Turn off buffering for that route |
| One expert GPU saturated, others idle | Skewed expert choice | Replicate hot experts, balance placement |
