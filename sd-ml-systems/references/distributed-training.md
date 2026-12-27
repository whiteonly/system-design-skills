# Training at scale and ML platforms

For an application engineer: decide whether you need it, pick the strategy, size it, and recognise what went wrong. PyTorch API names below were checked against its FSDP tutorial in December 2026; re-check for your version.

Contents: Do you need it · Memory first · Precision · Data parallelism · Large batches · Sharding and model parallelism · Fine-tuning on a budget · Data larger than memory · Boosted trees and classical ML at scale · Operating long jobs · What the cluster is made of · ML platforms · Failures

## Do you need it

Work down this list and stop at the first that works:

1. Smaller or pretrained model, fewer epochs, a representative sample of data.
2. Fix the input pipeline. A GPU below about 80% utilisation is usually waiting for data.
3. Mixed precision and compilation.
4. A bigger single GPU.
5. One machine with several GPUs.
6. Several machines. Now network, scheduling and fault recovery are your problem.

Estimate time first: steps = examples × epochs / global batch; time = steps × seconds per step. For 10M examples, 3 epochs, batch 512: 58,594 steps; at 0.25 s each, 4.1 hours. That needs no cluster.

## Memory first

Training memory = parameters + gradients + optimiser state + activations.

With Adam and full-precision master weights: 4 + 4 + 4 + 4 = 16 bytes per parameter. A 7B model needs 112 GB before activations. Inference at 16-bit needs 14 GB. This gap is why "it runs" and "it trains" differ.

Activations scale with batch × sequence length × width × layers and often dominate for small models or large images.

| Lever | Saves | Costs |
|---|---|---|
| Smaller micro-batch with gradient accumulation | Activations | Same compute, more steps per update; batch norm still sees the small batch |
| Activation (gradient) checkpointing | Most activations | Recomputes forward passes, commonly 20-35% more time; see below |
| Mixed precision | About half of activations | See below |
| LoRA and similar | Gradients and optimiser state | Some capacity |
| Sharding (FSDP, ZeRO) | Parameters, gradients, optimiser by device count | Communication |
| CPU offload | Large | Slow |

**How checkpointing trades.** Keep only some activations from the forward pass and recompute the rest when the backward pass needs them. For n equal layers, keeping one in every √n leaves about 2√n activations alive at the peak and costs at most one extra forward pass. With 64 layers: 8 stored plus 8 being rebuilt, 16 instead of 64. Keeping nothing uses constant memory but recomputes about n²/2 layers, so don't push it that far. Place checkpoints where a single tensor connects two parts of the graph (block boundaries), and prefer to store the outputs of costly operations and recompute the cheap ones.

Reported: the authors of an early [checkpointing package](https://github.com/cybertronai/gradient-checkpointing) fitted feed-forward models over 10× larger for about 20% more compute time. A [2018 survey](https://arxiv.org/pdf/1802.09941.pdf) cites recurrent nets over 1,000 steps using 95% less memory for 33% more time.

**Source correction.** Checkpointing is described in the source as for the rare case when one sample doesn't fit. Today it is a routine option for transformer training and built into the frameworks (`torch.utils.checkpoint`). The linked package rewrites TensorFlow 1 graphs, so read it for the idea and don't install it.

## Precision

| Format | Range | Use |
|---|---|---|
| fp32 | Wide | Master weights, sensitive reductions |
| fp16 | Narrow, overflows above 65,504 | Older GPUs; needs loss scaling |
| bf16 | Same exponent range as fp32, 7 mantissa bits | Default for training on current accelerators; no loss scaling |
| fp8 | Very narrow, scaled | Recent hardware, with library support |
| int8, int4 | | Inference and quantised fine-tuning |

```python
for step, (x, y) in enumerate(loader):
    with torch.autocast("cuda", dtype=torch.bfloat16):
        loss = loss_fn(model(x), y) / accum_steps
    loss.backward()
    if (step + 1) % accum_steps == 0:
        torch.nn.utils.clip_grad_norm_(model.parameters(), 1.0)
        optimizer.step()
        optimizer.zero_grad(set_to_none=True)
```

**What stays in fp32, and why.** A small update added to a large weight rounds away in 16 bits, so updates accumulate in an fp32 master copy ([Micikevicius et al., 2017](https://arxiv.org/abs/1710.03740); abstract read). Sums inside matrix products also accumulate in fp32. Google's [bf16 advice](https://cloud.google.com/blog/products/ai-machine-learning/bfloat16-the-secret-to-high-performance-on-cloud-tpus) (2019) adds: cast logits to fp32 before the softmax loss, and run a full-fp32 baseline now and then, so a quality problem can be pinned on precision or ruled out.

**fp16 loss scaling.** Small gradients become zero in fp16. Multiply the loss by a factor, then divide the gradients by it before clipping and the update. Dynamic scaling raises the factor while all is well; on an overflow it skips that step and lowers it. A scale that keeps falling means a real numerical bug, not a tuning matter.

**Expect less than the headline.**

| Claim | End-to-end result |
|---|---|
| Up to 12× peak arithmetic rate: new GPU in fp16 against the previous generation in fp32 | 1.5-3× against fp32 on the *same* GPU ([NVIDIA, 2018](https://devblogs.nvidia.com/mixed-precision-nlp-speech-openseq2seq/)) |
| bf16 multipliers about 8× smaller than fp32 ones | 4-47% faster on Google's reference TPU models, geometric mean 13.9% (2019, same post as above) |

The rest of the step is input, memory traffic and fp32 work. Measure examples per second on your own model.

**Source correction.** Mixed precision does not halve total training memory. The 2017 paper's "nearly 2×" holds when activations dominate. Master weights and optimiser state normally stay in fp32, so a large model with Adam and a small batch saves much less.

## Data parallelism

Each device holds a full copy, takes a slice of the batch, computes gradients, and all devices average them.

**Synchronous** with all-reduce is the standard. In a ring, each of N devices sends 2(N−1)/N × gradient size. For 1B parameters in fp32 (4 GB) on 8 devices: 1.75 × 4 = 7 GB each. At 100 Gb/s (12.5 GB/s) that is 0.56 s per step; on in-machine links of several hundred GB/s it is tens of milliseconds. Compare with compute time per step to see whether the network is the limit.

**Which all-reduce.** Libraries choose for you; know the shapes so you can read a profile. P devices, m bytes, latency L per message, G seconds per byte ([Ben-Nun and Hoefler, 2018](https://arxiv.org/pdf/1802.09941.pdf)):

| Algorithm | Time | Good for |
|---|---|---|
| Tree (reduce, then broadcast) | 2 log₂P × (L + mG) | Simple; also the shape of one parameter server |
| Butterfly | log₂P × (L + mG) | Small messages |
| Ring | 2(P − 1) × (L + mG/P) | Large messages, modest P |
| Reduce-scatter then all-gather | 2L log₂P + 2mG(P − 1)/P | Large messages, many devices |

The ring moves little data but pays latency 2(P − 1) times, so many small tensors on many devices are slow. That is why frameworks fuse gradients into buckets.

**Asynchronous** updates (parameter servers) avoid waiting for stragglers but apply stale gradients. A bounded form lets workers run ahead only a fixed number of steps before a forced sync. Servers also make it easy to lose or add workers. They survive mainly for huge sparse embedding tables in recommenders, where different workers touch different rows.

**Source correction.** The 2018 survey reports synchronous training in use up to about 32-50 nodes and looser schemes beyond. That limit belonged to its time. Large models are now trained synchronously on thousands of accelerators.

**Gradient compression** (fewer bits, or only the largest values) pays only when a profile shows the network is the limit, for example over Ethernet. Always keep the part you dropped and add it to the next step's gradient (error feedback), otherwise the model drifts. The survey's best reported speed-ups, 20× and more, come from slow networks or models with little compute per parameter. Don't expect them on fast links.

**Stragglers**: a synchronous step runs at the pace of the slowest device. Look for uneven sequence lengths (bucket by length), slow storage on one host, thermal throttling, or a failing link.

Efficiency: speed-up = 1 / (s + (1 − s)/N). If 5% of the step is not parallel, 16 devices give 9.1× and 128 give 17.4×.

**Source correction.** The advice to give the master worker a smaller batch applies to the old single-process `DataParallel`. `DistributedDataParallel` and FSDP use one process per device with all-reduce, so load is even. Don't use `DataParallel`.

```python
# torchrun --nproc_per_node=8 train.py
dist.init_process_group("nccl")
local_rank = int(os.environ["LOCAL_RANK"])
torch.cuda.set_device(local_rank)
model = DDP(model.cuda(), device_ids=[local_rank])
sampler = DistributedSampler(dataset, shuffle=True, drop_last=True)
# call sampler.set_epoch(epoch) each epoch, or every epoch has the same order
```

[Horovod](https://eng.uber.com/horovod/) popularised ring all-reduce for this pattern; native framework support has since replaced it in most new projects. NVIDIA's 2018 post above shows where the pattern matters: the older parameter-server style was sometimes faster at 2-4 GPUs and clearly slower at 8-16. A scaling test on two devices proves little about sixteen.

## Large batches

128 devices at 128 each give a global batch of 16,384. An epoch of 100,000 steps becomes 782. Fewer updates means each must do more.

- Scale the learning rate linearly with batch for SGD (square root is common for Adam), with warm-up over the first few hundred to thousand steps.
- Past a critical batch size, extra examples per step mostly repeat information. Time stops falling while cost rises.
- Layer-wise rates (LARS, LAMB) push this further for vision and BERT-type pretraining. See the evidence below.
- Compare runs at equal examples seen and at equal wall time. They answer different questions.
- Use synchronised batch norm, or group or layer norm, when the per-device batch is small. When it is large, normalising over local groups of about 32 avoids a synchronisation at every layer.

**Grow the global batch with the devices, or more devices can be slower.** In You, Gitman and Ginsburg's [2017 report](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2017/EECS-2017-156.pdf), AlexNet with batch 512 took 5 h 22 min on 4 GPUs and 6 h 10 min on 8. With batch 4,096 the 8 GPUs took 2 h 19 min.

**Then check accuracy, because linear scaling breaks at a point that depends on the model.** Top-1 accuracy from the same report:

| Model | Batch | Linear scaling and warm-up | With LARS |
|---|---|---|---|
| ResNet-50 | 256 → 8K | 0.730 → 0.727 | |
| ResNet-50 | 32K | | 0.726 |
| AlexNet with batch norm | 512 → 4K → 8K | 0.588 → 0.531 → 0.448 | 0.584 at 4K, 0.583 at 8K |

The cause: the ratio of weight size to gradient size ran from about 6 to over 1,300 between layers, so one global rate that suits most layers blows up some. LARS sets each layer's step in proportion to ‖w‖ / ‖g‖. Read the 32K row carefully: batches of 8K and up did not fit, so gradients of 256 examples were computed in turn and averaged. It shows that accuracy can hold, not that training ran faster. The 0.730 baseline is also low for ResNet-50 because no data augmentation was used.

## Sharding and model parallelism

| Strategy | Splits | Choose when |
|---|---|---|
| Fully sharded data parallel (FSDP, ZeRO-3) | Parameters, gradients and optimiser state across data-parallel ranks | The model doesn't fit but one layer does. First choice |
| Tensor parallel | Matrices within a layer | Very wide layers; needs fast in-node links |
| Pipeline parallel | Consecutive layers into stages | Crossing nodes; needs micro-batches, has idle bubbles of (stages − 1) / (micro-batches + stages − 1) |
| Sequence or context parallel | Long sequences | Very long context |
| Expert parallel | Experts in mixture models | Mixture-of-experts |

Combining them is routine in large-model frameworks, but few application teams need more than FSDP.

The reason to combine is that layers differ. Convolutions have few weights and much compute, so splitting the batch is cheap; dense layers have many weights, so splitting the layer moves less. The 2018 survey reports AlexNet at 6.25× on 8 GPUs with that mix, against 2.2× on 4 GPUs for the best single scheme. The same thinking today puts tensor parallelism inside a machine and data parallelism across machines.

```python
from torch.distributed.fsdp import fully_shard, MixedPrecisionPolicy

mp = MixedPrecisionPolicy(param_dtype=torch.bfloat16, reduce_dtype=torch.float32)
for layer in model.layers:
    fully_shard(layer, mp_policy=mp)
fully_shard(model, mp_policy=mp)
optimizer = torch.optim.AdamW(model.parameters(), lr=1e-4)   # create after sharding
```

## Fine-tuning on a budget

- **LoRA**: freeze the base, train low-rank updates. Rank r on a d×d matrix trains 2dr values: d = 4,096, r = 16 gives 131,072 against 16.8M, or 0.8%.
- **QLoRA**: 4-bit frozen base plus LoRA. A 7B base takes about 3.5-4 GB, so it fits one consumer GPU.
- A few hundred to a few thousand excellent examples beat a large noisy set. Mask the prompt out of the loss. Use the exact chat template used in serving.
- Many adapters can share one base at serving time, which suits per-customer variants.
- Decide first whether to fine-tune at all: see [LLM applications](llm-applications.md).
- Data, memory table, base model choice, preference tuning, reinforcement learning and release gate: [fine-tuning LLMs](fine-tuning-llms.md).

## Data larger than memory

Stream shards from object storage to local disk cache, shuffle shard order per epoch, keep a shuffle buffer, decode in parallel workers, prefetch to the device. Compute mean and variance in one streaming pass (Welford) over training data. Precompute expensive deterministic steps such as tokenising; keep random augmentation online.

Throughput check: 8 GPUs × 1,000 images/s × 110 KB = 880 MB/s of sustained reads, plus decoding CPU. This often costs more thought than the model.

## Boosted trees and classical ML at scale

Histogram-based boosting trains tens of millions of rows on one machine with enough RAM; GPU versions extend that. Distribute only when data truly exceeds one box. Options: sample negatives, reduce bins, out-of-core mode, Spark or Dask integration. C-J Lin's [slides](https://www.csie.ntu.edu.tw/~cjlin/talks/bigdata-bilbao.pdf) discuss distributed ML more broadly.

Yelp's ad click model is a concrete case ([2018](https://engineeringblog.yelp.com/2018/01/building-a-distributed-ml-pipeline-part1.html)): hundreds of millions of rows and thousands of features. One large machine needed almost two days for a *tenth* of the data. Distributed XGBoost on 50 machines (36 cores and 60 GB each, 5 workers per machine) trained in under 3 hours at a third of the cost. What mattered:

- Adding machines helps until network delay dominates, so plot time per tree against worker count and stop at the bend.
- On YARN, use the scheduler calculator that counts CPU as well as memory (`DominantResourceCalculator`); the default counts memory only and wastes cores.
- Split finding: the "approx" method beat "hist" on accuracy for their data. That is a 2018 result with old versions; test again, since "hist" is the common default now.
- `max_delta_step` limits step size when positives are rare.
- Checkpoints and automatic retries, because a job on 50 machines will lose one.

Before copying, try one modern machine or GPU with `hist` and downsampled negatives.

## Operating long jobs

- **Checkpoints**: model, optimiser, scheduler, sampler position, RNG state. Interval by Young's rule ≈ √(2 × save time × mean time between failures). Save 2 min, failure every 24 h (1,440 min): √5,760 ≈ 76 min.
- Write to a temporary path then rename or commit, keep the last few, and test restore before you need it.
- Preemptible capacity suits checkpointed training. Handle the termination signal by saving.
- Watch: loss, gradient norm, learning rate, examples/s, data-wait fraction, device utilisation and memory, communication time, validation at intervals.
- Schedule all workers of a job together (gang scheduling), otherwise two half-started jobs deadlock the cluster.
- Kill rules: divergence, no improvement, budget reached.

## What the cluster is made of

You may never build one, but its limits explain your quotas, prices and slow jobs. The hardware facts come from [an overview of AI data centres](https://newsletter.systemdesign.one/p/what-is-ai-infrastructure) (2026); the design advice and sums are mine.

**Power, cooling, floor space** come first. A dense GPU rack draws 80-120 kW. Air struggles to carry that heat away, so coolant runs through plates on the chips. A site's power supply, not its budget, often caps the number of GPUs. When a region has no capacity, reserve early or design for several regions.

**Links, fastest first**

| Link | Joins | Put here |
|---|---|---|
| NVLink | GPUs in one server or rack unit | Tensor parallel |
| InfiniBand, or RDMA over Ethernet (RoCE) | Servers | Data and pipeline parallel |
| Ordinary Ethernet | Everything else | Data loading, control |

RDMA lets a network card write straight into another machine's memory without the operating system, and GPUDirect does so into GPU memory. If a job falls back to plain TCP, it still runs, only much slower. Check which transport is in use before blaming the model.

**Storage tiers**: NVMe in the node for the active shards and fresh checkpoints, a parallel file system (Lustre, GPFS) shared by the nodes, object storage for raw data and old checkpoints. An idle GPU costs the same as a busy one, so copy data up a tier *before* the job gets its GPUs.

**Why more GPUs stop helping.** With a fraction s that can't be parallelised, speed-up is at most 1 / (s + (1 − s)/N). At s = 1% and 1,024 GPUs that is 91×, or 9% efficiency. Keeping the batch per GPU fixed, so the work grows with N, eases this limit until learning suffers from the large batch. Communication that *grows* with N is a second cost on top, which Amdahl's law doesn't contain.

**Source corrections.** The overview calls GPU memory "usually tens of gigabytes"; current data-centre parts are at about 80 GB and well above. It compares a rack with 40 homes at full load; an average US home draws about 1.2 kW over the year, so 100 kW is nearer 80 homes on average. Use kilowatts. "At most two hops between servers" holds for one leaf-spine layer; very large clusters need a third tier, so placement matters.

## ML platforms

What platforms converge on: workflow orchestration, managed training on containers, experiment tracking, feature store, model registry, serving, monitoring. Build only when several teams repeat the same glue. Start with an orchestrator, a tracker and a registry.

| Platform | What they built | Take from it |
|---|---|---|
| [Yelp, 2020](https://engineeringblog.yelp.com/2020/07/ML-platform-overview.html): hundreds of models, each team with its own infrastructure | A central team put thin wrappers over open source: MLflow for tracking, MLeap to serialise a whole Spark pipeline once and run it in a REST service, in Flink or inside Elasticsearch | Split the platform (notebooks, data jobs, training and serving) so that a team can move one part at a time. Offer one supported path that is correct by default |
| [Zalando, 2022](https://engineering.zalando.com/posts/2022/04/zalando-machine-learning-platform.html): over 100 product teams | Free choice for experiments (JupyterHub, Databricks, GPU cluster). Production is a pipeline written in a small Python library that generates AWS Step Functions; two reviewers; one portal with runs, metrics and model cards | Product teams own their models, a few central teams own the tools, and consultants embed for a while. Fits a company already on one cloud |
| [eBay PyKrylov, 2020](https://tech.ebayinc.com/engineering/pykrylov-accelerating-machine-learning-research-at-ebay/) | A client that ships an unmodified Python function to the cluster; image and GPU type are arguments, not YAML; tasks form graphs and parameter grids | Researchers adopt what leaves their code alone. A restarted worker keeps its network identity, so a distributed job can resume |

Two rules follow. Keep the experiment side loose and the production side strict. And test the platform itself with real models end to end: Yelp's parity bug is in [serving](serving.md).

More to read: [Michelangelo at Uber](https://eng.uber.com/scaling-michelangelo/), [Uber's AI infrastructure](https://www.uber.com/en-SG/blog/scaling-ai-ml-infrastructure-at-uber/), [Etsy](https://codeascraft.com/2021/12/21/redesigning-etsys-machine-learning-platform/), [Lyft's RL platform](https://eng.lyft.com/lyfts-reinforcement-learning-platform-670f77ff46ec). LyftLearn on Kubernetes is in [sources](sources.md).

Compare them on: who owns production after handover, notebook-to-production path, whether serving accepts any framework, and how features are shared. These decide adoption more than technology.

## Failures

| Symptom | Likely cause | Action |
|---|---|---|
| Hang with no error | Ranks took different code paths, or uneven batch counts | Collective timeout with debug logging; `drop_last` |
| No faster, or slower, with more devices | Global batch kept fixed; input or network limited | Grow the global batch; profile one step |
| Accuracy lower than single-device run | Rate not retuned, batch-norm statistics, sampler repeated | Warm-up and rescale, sync norm, `set_epoch` |
| Out of memory after hours | A long sequence, or stored tensors with graphs attached | Cap length, `.detach()` or `.item()` when logging |
| Loss scale keeps falling (fp16) | Real overflow in one layer | Find the layer and run it in fp32, or use bf16 |
| NaN on one rank | Bad sample or faulty hardware | Log sample ids; drain the node |
| Resumed run diverges | Optimiser, scheduler or sampler not restored | Save full state |
