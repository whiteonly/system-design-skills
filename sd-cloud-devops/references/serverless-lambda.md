# Serverless functions and AWS Lambda internals

Limits marked * were read from AWS docs in December 2026. Several differ from figures widely quoted from earlier years, so check before relying on either.

## Execution model

One classic Lambda execution environment handles **one invocation at a time**. More simultaneous requests need more environments.

`concurrency = requests per second x average duration (s)`

500 rps x 0.2 s = 100 environments. An environment also serves at most 10 synchronous requests per second*, so for very short functions the cap matters: 20,000 rps at 5 ms needs 100 by the formula, but 20,000 / 10 = **2,000** of the account's concurrency.

Lifecycle:
1. **Init**: get an environment, download code, start extensions, start runtime, run module-level code. 10 s limit* (longer with provisioned concurrency or SnapStart).
2. **Invoke**: run the handler. Then the environment is **frozen**: background threads stop and resume at some later invocation, or never.
3. **Shutdown**: after idling, or every few hours regardless*.

Consequences: put clients and connections in module scope for reuse; never keep per-request state there; finish async work before returning; `/tmp` may survive between invocations; there is no reliable shutdown hook without an extension.

## How an invocation travels

```
Sync:   caller -> front end (auth, quotas) -> assignment service: which environment? 
                         warm: use it
                         cold: placement service picks a worker host -> create microVM -> init
                       -> worker runs handler -> response
Async:  caller -> front end -> internal queue, 202 returned -> pollers -> sync path -> retry / DLQ / destination
Stream/queue: event source mapping pollers read SQS, Kinesis, Kafka... -> batch -> sync path
```

- **Front end**: stateless invoke service across AZs.
- **Assignment service**: knows which environments exist and which are busy. It is written in Rust, partitioned, with a leader and followers per partition, and its state goes to an external replicated journal, so a failed node does not orphan warm environments. It replaced the older **Worker Manager**, which kept that state in memory.
- **Placement service**: chooses hosts, packing workloads that do not peak together.
- **Worker**: bare-metal host running thousands of microVMs from many accounts.

> **Source correction.** Older explanations still name the Worker Manager; the assignment service has taken that role. An Application Load Balancer invokes Lambda *synchronously*; asynchronous invocation comes from the `Event` invocation type, used by services such as S3 and SNS.

Scale for orientation: a [walk-through from 2024](https://newsletter.systemdesign.one/p/how-does-aws-lambda-work) gives over 10 trillion requests a month (10^13 / 2.59 million s = about 3.9 million a second on average) and 99% of requests served by an environment that already exists. The design lesson it draws is general: the table of "who runs what" is written by one leader to an external log and read by followers. If that table lived only in the leader's memory, its loss would leave thousands of healthy, paid-for environments that nobody can find, and new ones would be started beside them. Worker hosts are *leased* for a period, so forgotten ones return by themselves.

> **Source correction.** The same text describes restoring a microVM snapshot as what happens on every cold start, with 90% less delay. For your function that applies only if **SnapStart** is enabled (below). Otherwise init runs in full.

### Firecracker
A minimal VMM on KVM, in Rust, about 50,000 lines, with only a handful of emulated devices (virtio net and block, serial, minimal keyboard controller). From the paper (NSDI 2020): boot to application code in as little as 125 ms, under 5 MB of memory overhead per microVM, up to 150 microVMs created per second per host. A *jailer* wraps each VMM in its own cgroup, namespaces and seccomp filter as a second barrier. That gives VM-grade isolation at near-container density, so tenants can share a host.

### Code and image loading
Container images can be 10 GB*, yet starts stay quick because the platform does not download images. As described in "On-demand Container Loading in AWS Lambda" (USENIX ATC 2023):
- The image is flattened into a block device and split into fixed 512 KB **chunks**, fetched lazily on first read. Most images need only a small part to start.
- **Deduplication** across customers, since most images share base layers.
- **Convergent encryption** makes that possible without sharing secrets: the chunk's key derives from its own content, so equal plaintext yields equal ciphertext. A rotating salt limits how widely one chunk is shared, hence the blast radius.
- Tiers: on-worker cache, AZ-level cache with erasure coding to cut tail latency, then S3.

> **Source correction.** Convergent encryption is sometimes explained as adding data to a chunk to get a "more robust hash". The point is that the *key is derived from the content*; the added salt deliberately *reduces* deduplication scope.

## Cold starts

AWS states they are typically under 1% of invocations and last from under 100 ms to over 1 s*. They cluster at the worst times: scale-out, deploys, low-traffic functions, synchronous chains (each hop may be cold).

With init 800 ms and 0.5% cold, the *mean* rises 4 ms, but p99.5 and above are 800 ms worse. Judge by percentile.

| Fix, cheapest first | Effect |
|---|---|
| Ship less code; bundle, tree-shake; lazy import | Often halves init |
| More memory: CPU scales with it, 1 vCPU at 1,769 MB* | Faster init and run; can cost the same |
| Keep out of heavy frameworks, or compile ahead of time | Large for JVM and .NET |
| **SnapStart** | Restores a snapshot taken after init |
| **Provisioned concurrency** | Pre-initialised environments, paid by the hour; autoscale on a schedule |
| Container service instead | Removes the issue |

**SnapStart***: Java 11+, Python 3.12+, .NET 8+, on published versions only. Not with provisioned concurrency, EFS or more than 512 MB of ephemeral storage. No extra charge for Java managed runtimes; caching and restore fees for others. Snapshot risks: anything created during init is *cloned* into every environment. Regenerate random seeds, unique IDs and credentials, and re-check connections, in an after-restore hook.

VPC attachment no longer adds many seconds: shared interfaces are created at configuration time (since 2019). It does need a NAT or endpoints for outbound access.

Billing: init time is charged for on-demand functions; managed-runtime ZIP functions used to get it free until 2025.

## Limits that shape designs

| Limit | Value* | Design effect |
|---|---|---|
| Timeout | **30 min** (long quoted as 15); durable functions wait up to a year in total | Longer: containers or durable steps |
| Memory | 128 MB - 10,240 MB | |
| Sync payload | 6 MB request and response; streamed response up to 200 MB | Pass S3 presigned URLs |
| Async payload | 1 MB | Claim-check pattern |
| Concurrency | 1,000 per region by default, new accounts less | Shared by *all* functions |
| Scale-up rate | 1,000 environments per 10 s, per function | A jump from 0 to 5,000 needs 50 s |
| Package | 250 MB unzipped; image 10 GB | |
| `/tmp` | 512 MB - 10 GB | |
| Env vars | 4 KB total | |
| File descriptors | 1,024 | |

AWS docs also now list *Managed Instances* (concurrent invocations on EC2 in your account), *MicroVMs* and *Web Functions* with different limits. If one of these would change your recommendation, open its docs first.

## Concurrency control

- **Reserved concurrency** is a guarantee *and* a cap. Give it to critical functions so a runaway one cannot starve them, and to functions in front of a database to protect it.
- **Provisioned concurrency** is about latency, not limits.
- Throttled: sync gets 429; async is retried for up to 6 hours; SQS messages return to the queue and count towards `maxReceiveCount`, so throttling can fill a dead-letter queue. Use the event source's *maximum concurrency* setting rather than reserved concurrency for SQS.

**Database connections**: 1,000 environments are 1,000 connections, while a PostgreSQL instance may be comfortable with a few hundred. Use RDS Proxy or PgBouncer in transaction mode, an HTTP data API, DynamoDB, or cap concurrency.

## Event sources and reliability

| Source | Semantics | Must do |
|---|---|---|
| Async (S3, SNS, EventBridge) | At least once, 2 retries by default | Idempotent; failure destination or DLQ |
| SQS | At least once, batches | Partial batch responses; visibility timeout at least 6x the function timeout |
| Kinesis, DynamoDB streams | Ordered per shard; a bad record **blocks the shard** | Bisect on error, max age, failure destination |
| API Gateway, ALB, function URL | Caller waits | Timeouts shorter than the caller's |

```python
import os, json, boto3
from botocore.config import Config
table = boto3.resource("dynamodb", config=Config(connect_timeout=1, read_timeout=2,
        retries={"max_attempts": 2, "mode": "standard"})).Table(os.environ["TABLE"])   # reused when warm

def handler(event, context):
    failures = []
    for r in event["Records"]:
        try:
            process(json.loads(r["body"]), idempotency_key=r["messageId"])
        except Exception:
            log.exception("failed", extra={"id": r["messageId"]})
            failures.append({"itemIdentifier": r["messageId"]})
    return {"batchItemFailures": failures}      # needs ReportBatchItemFailures enabled
```
`messageId` changes if the *producer* sends twice; use a business key when that matters.

**Recursion**: a function that writes to the bucket that triggers it is the classic five-figure bill. AWS detects some loops, not all. Use separate buckets, a prefix filter, a concurrency cap and a billing alarm.

## Cost and when to leave

Recalled us-east-1 x86 prices (verify): $0.20 per million requests, $0.0000166667 per GB-second.

512 MB for 100 ms: 0.05 GB-s = $0.000000833 + $0.0000002 = $1.03 per million.
- 10 million a month: about $10. No server competes.
- 1,000 rps steady = 2,628 million a month: about $2,716.

The same 1,000 rps in containers at 10 ms CPU per request needs 10 vCPU; at 60% utilisation 17 vCPU and say 34 GB. On Fargate (about $0.0405 per vCPU-hour, $0.0044 per GB-hour): 17 x 730 x 0.0405 + 34 x 730 x 0.0044 = $503 + $109 = $612. The gap exists because the function pays for 90 ms of *waiting*. Break-even here is about 612 / 1.03 = 594 million requests a month, 226 rps sustained. Add engineering time before deciding.

Move off when traffic is steady and high, work is IO-wait heavy, connections are long-lived, or a hard p99 is needed. Stay when it is bursty, sparse, event-driven, or the team is small.

## Design guidance
- One function per bounded task; not one per line of a flowchart. Orchestrate multi-step flows with Step Functions or durable functions, never by functions calling functions synchronously (you pay twice for waiting, and failures compound).
- Deploy through versions and weighted aliases for canaries.
- One least-privilege role per function.
- Tune memory by measurement (Lambda Power Tuning).

Monitor: `ConcurrentExecutions` against limits, `Throttles`, `Errors`, p99 `Duration`, `InitDuration` share, `IteratorAge` for streams, `AsyncEventAge`, DLQ depth.

Azure Functions and Cloud Run functions run several requests per instance: thread safety matters there and concurrency arithmetic divides by that number. Cloudflare Workers use isolates: near-zero cold start, tighter limits.

## Going deeper
- Papers: Firecracker (NSDI 2020); On-demand Container Loading (ATC 2023); "Serverless in the Wild" (Azure traces, ATC 2020) for keep-alive policy; "Serverless Computing: One Step Forward, Two Steps Back" (CIDR 2019) for limits.
- Marc Brooker's blog; re:Invent "A closer look at AWS Lambda" sessions.
- Run Firecracker locally from its repo with the quick start; read `docs/design.md`.
