# Serverless architecture

## What it is

Serverless means the provider owns capacity, patching and scaling, and you pay by use. It covers **functions** (Lambda, Cloud Functions, Azure Functions), **serverless containers** (Cloud Run, Fargate, Azure Container Apps) and **managed services** (queues, object storage, DynamoDB). It is a deployment and operations choice, separate from modularity: a well-structured app may run on it, and a distributed monolith may too. What stays yours is the design: events, retries, limits, cold starts and cost ([lesson, 2026](https://algomaster.io/learn/system-design/serverless-architecture); only its introduction is public).

## Decision

| Condition | Lean |
|---|---|
| Event glue, webhooks, file processing, cron | Functions |
| Spiky or mostly idle HTTP | Functions or scale-to-zero containers |
| Steady high throughput | Containers |
| Long connections, large in-memory state, GPUs | Containers or VMs |
| Strict p99 < ~50 ms | Containers, or provisioned capacity |
| Small team, no operations staff | Serverless wherever the limits allow |
| Portability is a hard requirement | Containers; keep the handler thin |

## Mechanism

An execution environment (on Lambda, a Firecracker microVM) is created on demand, runs init code, then handles **one request at a time** by default, is frozen between requests and eventually discarded.

- **Cold start** = provision + download + runtime start + your init. Often 100-500 ms for small interpreted functions, and seconds for heavy JVM apps or large ML imports. It occurs on scale-out and after idleness, so it shows in the tail, not the average.
- Reuse: globals survive between invocations. Create SDK clients and connections outside the handler; never keep per-user data there.
- Background work after the response may be frozen. Finish it or enqueue it.

## Limits on AWS Lambda

From the AWS quota page, read in December 2026; recheck, as these change (the timeout was 15 minutes for years):

| Item | Value |
|---|---|
| Timeout | 30 minutes; up to 90 for certain asynchronous uses on Lambda Managed Instances |
| Memory | 128 MB to 10,240 MB; 1,769 MB equals one vCPU |
| Payload | 6 MB each way synchronous, 1 MB asynchronous, 200 MB streamed response |
| Concurrency | 1,000 per region by default (new accounts can be lower), can be raised |
| Scale rate | 1,000 environments per 10 s per function |
| Synchronous rate | 10 requests/s per environment |
| Package | 250 MB unzipped, or 10 GB container image |
| `/tmp` | 512 MB to 10,240 MB |

For big payloads, pass an object-storage reference (claim check).

## Sizing and cost

`concurrency = rps × duration`. 400 rps × 0.25 s = 100 environments. If a dependency slows to 3 s, it becomes 1,200, over the default quota: a slow dependency becomes throttling of *every* function in the account. Set reserved concurrency on critical functions and caps on greedy ones.

The 10 rps rule: for a 20 ms function, 100 environments could theoretically do 5,000 rps, but the quota is 10 × concurrency = 1,000 rps.

Cost comparison (illustrative x86 us-east-1 list prices as recalled: $0.20 per million requests, $0.0000166667 per GB-s; check current):

- 512 MB, 100 ms: 0.05 GB-s × 0.0000166667 = $0.000000833, plus $0.0000002 = $1.03 per million.
- 100 rps for 30 days = 259.2 M requests ≈ $268 per month.
- Three always-on 1 vCPU/2 GB Fargate tasks at about $0.0494/h each: 3 × 720 × 0.0494 ≈ $107.
- Break-even ≈ 107 / 1.033 = 104 M requests a month ≈ 40 rps average, provided three tasks handle that load.

Below that functions are cheaper; above, containers. Gateway, NAT, log ingestion and tracing can exceed compute, so model them. People cost can dominate both.

Memory tuning: CPU scales with memory, so doubling memory on a CPU-bound function may halve duration at equal cost. Measure across sizes (AWS Lambda Power Tuning).

## Design rules

1. **Thin handler, plain core.** Parse event → call use case → map the result. Portable and testable.
2. **One deployable per bounded capability**, not one function per endpoint by reflex. A "Lambdalith" with a router has fewer cold starts and simpler deploys; separate functions fit when permissions, memory or scaling differ.
3. **Never chain functions synchronously**: you pay for the waiting caller and multiply failures. Use a queue, events or a workflow.
4. **Idempotent by default**: asynchronous sources retry.
5. **Workflow engine for multi-step processes.** Step Functions suits cross-service graphs; Lambda durable functions checkpoint steps in ordinary code, replay after interruption, and run up to one year (AWS docs, December 2026). Replay requires deterministic code outside steps. See [collaboration.md](collaboration.md).
6. **Least privilege per function.**
7. **Databases**: each environment holds its own connection. 1,000 environments = 1,000 connections, beyond a typical Postgres setting. Use a proxy/pooler, a data API, or a store designed for it, and cap concurrency.

```yaml
Resources:
  Worker:
    Type: AWS::Serverless::Function
    Properties:
      Handler: app.handler
      Runtime: python3.13
      MemorySize: 1024
      Timeout: 30
      ReservedConcurrentExecutions: 50
      Events:
        Jobs:
          Type: SQS
          Properties:
            Queue: !GetAtt Jobs.Arn
            BatchSize: 10
            FunctionResponseTypes: [ReportBatchItemFailures]
            ScalingConfig: { MaximumConcurrency: 50 }
  Jobs:
    Type: AWS::SQS::Queue
    Properties:
      VisibilityTimeout: 180            # AWS advises at least 6x the function timeout
      RedrivePolicy: { deadLetterTargetArn: !GetAtt Dlq.Arn, maxReceiveCount: 5 }
  Dlq: { Type: AWS::SQS::Queue }
```

```python
def handler(event, _ctx):
    failed = []
    for r in event["Records"]:
        try: process(json.loads(r["body"]), key=r["messageId"])
        except Exception:
            log.exception("job failed"); failed.append({"itemIdentifier": r["messageId"]})
    return {"batchItemFailures": failed}
```
Without partial batch responses, one bad message makes all ten retry. A business key is a better idempotency key than `messageId` if the producer itself may send twice.

## Reducing cold starts

In order: shrink the package and lazy-load; move init out of the request path; raise memory; snapshot restore (SnapStart, for supported runtimes: regenerate random seeds and connections after restore); provisioned concurrency for known peaks (you pay for idle, so recheck the economics); minimum instances on Cloud Run. Pinging to stay warm covers one environment only and fails on scale-out.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Throttling across unrelated functions | Shared regional concurrency | Reserved concurrency, separate accounts |
| Runaway bill | Loop: function writes to the bucket that triggers it | Separate output prefix or bucket, recursion detection, budget alarms, max concurrency |
| "Too many connections" | One connection per environment | Pooler, caps |
| Duplicate side effects | At-least-once retry | Idempotency store with a conditional write |
| Messages processed twice in parallel | Visibility timeout < processing time | Raise it, extend during work |
| Async events vanish | Retries exhausted, no destination | DLQ or on-failure destination with alarm |
| Hard to debug | Fragmented flow | Trace propagation through queue attributes, correlation ID |

Monitor: concurrent executions vs quota, throttles, init duration share, p99 duration vs timeout, iterator or queue age, DLQ depth, cost per business transaction.

Go deeper: Agache et al., "Firecracker" (NSDI 2020); Jonas et al., "A Berkeley View on Serverless Computing" (2019); Wang et al., "Peeking Behind the Curtains of Serverless Platforms" (ATC 2018). Practical contrast: BBC's [nanoservices](https://medium.com/bbc-design-engineering/powering-bbc-online-with-nanoservices-727840ba015b). Current limits: AWS [Lambda quotas](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html).
