# Task queues, the database as a queue, and workflow engines

## Task queue anatomy

A task queue runs named functions later and elsewhere. Parts: a client that enqueues, a broker or table, workers, a scheduler for delayed and periodic jobs, a result store, and a dashboard.

Task states: `pending -> running -> succeeded | failed`, with `failed -> pending` on retry and `dead` at the limit. The hard state is `running` when the worker has died. It is resolved by a **lease**: ownership with an expiry that a live worker extends.

**Fencing.** A worker paused by GC or a network fault may resume after its lease was given to another. Both now run. Protect the result with the attempt number: `UPDATE ... WHERE id = $1 AND attempt = $2`. The late worker updates zero rows.

| Tool | Language | Backed by | Note |
|---|---|---|---|
| Celery | Python | RabbitMQ, Redis, SQS | Many features, delicate defaults |
| Sidekiq | Ruby | Redis | Reliable fetch is a paid feature: check |
| BullMQ | Node | Redis | Delays, flows, rate limits |
| River, Oban, Solid Queue, pg-boss | Go, Elixir, Ruby, Node | SQL database | Enqueue in the same transaction as the data |
| Cloud Tasks | Any, HTTP | Google managed | Rate limits and scheduling per queue |
| Temporal, Step Functions | Many | Own store | Multi-step durable workflows |

**Celery settings that prevent the usual incidents**

```python
task_acks_late = True                 # ack after success, not on receipt
task_reject_on_worker_lost = True     # requeue if the process is killed
worker_prefetch_multiplier = 1        # do not hoard long tasks
task_time_limit = 300
task_soft_time_limit = 270
task_ignore_result = True             # unless you read results
broker_transport_options = {"visibility_timeout": 3600}   # Redis/SQS: above the longest task or ETA
```
- Late ack requires idempotent tasks.
- With `reject_on_worker_lost`, a task that kills its worker by running out of memory loops forever unless delivery is limited. Quorum queues limit it.
- With Redis, an ETA or countdown beyond the visibility timeout is delivered again, and may run several times.
- Run exactly one `beat` scheduler. Two double every periodic job.

## Designing tasks

- **Pass IDs, not objects.** The task reads current data when it runs. Pass a version if it must act on a specific one.
- **Enqueue after commit**, or the worker looks up a row that does not exist yet. Better, enqueue in the same transaction. Two more variants of this race come from [Zillow](https://www.zillow.com/engineering/debugging-production-event-logging/) (2018), where search results showed outdated rents: jobs queued in Rails `after_save`, which runs before the commit, read the old row; and jobs that read from a lagging replica indexed stale data even after the commit. The fixes were `after_commit` and reading from the primary. Passing the expected row version and retrying when the replica is behind works too.
- **Keep tasks short.** Split a large job into chunks with checkpoints, so a deploy or crash costs seconds of work. 1 million rows become 1,000 tasks of 1,000 rows.
- **Fan-out then fan-in**: keep a row per chunk or a counter decremented in the same transaction as the chunk's result. A plain counter goes wrong when a chunk is delivered twice.
- **Queues by latency class and duration**, not by feature. A 10-minute export must not sit ahead of a password reset. Reserve workers for the fast class.
- **Tenant fairness**: a FIFO queue lets one customer's 100,000 jobs block everybody. Use a queue per tenant with round robin, a concurrency cap per tenant, or fair queues on SQS.
- **Deploys**: on SIGTERM stop fetching, finish or hand back. Old and new code run together, so arguments need compatible changes: add a parameter with a default first, use it in the next release.
- **Uniqueness**: a job key with a unique index stops duplicates such as "recalculate cart 5".
- **Expiry**: give every task a deadline after which running it is pointless.

**Case: Meta's Async tier** ([2023](https://engineering.fb.com/2023/01/31/production-engineering/meta-asynchronous-computing/)): trillions of function runs a day, after fivefold growth in two years.
- *Problem*: one dispatcher pulled jobs from a MySQL-based priority queue (FOQS) and had absorbed rate limits, quotas, priorities and balancing. Data already sitting in streams or the warehouse had to be copied into the queue first.
- *Change*: a small reader per source ("tailer") pushes work by RPC to a source-neutral scheduler that owns limits and quotas. Latency and cross-region balance improved, and the copying stopped.
- *Price*: a push holds a connection on both sides for the whole run, and a transient error restarts the job. It works because most of their jobs end within seconds.
- *Rule they drew*: streams with RPC for high-volume short work; queues with leases for long work, per-item retry and arbitrary order, at the cost of lease state and an index. Retrying a stream needs a separate delay service: see `failure-handling.md`.

**Case: Dropbox's asynchronous platform** ([2025](https://dropbox.tech/infrastructure/infrastructure-messaging-system-model-async-platform-evolution)): over 400 use cases and more than 30 million tasks a minute, about 500,000 a second. In 2021 it was several overlapping systems on Kafka, Redis and SQS with different SLOs, and a delay scheduler already at its limit. They split the platform into five layers and replaced parts step by step, since moving 400 use cases to a new system at once was not realistic.

| Layer | Owns |
|---|---|
| Frontend | Publish API, schema validation, durability |
| Scheduler | Which events are due and in what order; delays; CDC reads |
| Flow control | Rate per subscriber, priority, retries, job state |
| Delivery | Filtering, routing to healthy hosts, concurrency |
| Execution | Running the handler, autoscaling, safe rollout |

Use the table as a checklist: each row needs an owner even in a small system. A handler that returns no status counts as a retriable failure, so handlers must be idempotent. They tracked two measures: time to launch a new use case, and weekly on-call hours.

Other large deployments: [Quora's Qmessage](https://quoraengineering.quora.com/Qmessage-Handling-Billions-of-Tasks-Per-Day), [Uber's Cherami](https://eng.uber.com/cherami/), [Medium's email digest](https://medium.engineering/scaling-email-infrastructure-for-medium-digest-254223c883b8).

**Bulk email as an example.** 2 million digests in a 2-hour window need 2,000,000 / 7,200 = 278 per second. At 200 ms each that is 56 concurrent sends, before headroom. The real limit is usually the mail provider's rate and sender reputation, so use a token bucket per provider and a dedup key per user and issue.

## Database as a queue

Often called an anti-pattern, after a [2012 post by Mike Hadlow](http://mikehadlow.blogspot.com/2012/04/database-as-queue-anti-pattern.html) about SQL Server. It has four objections: polling is either heavy or slow; one table must be good at inserts, updates and queries at once; finished rows pile up and deleting them is costly; and several applications end up coupled through one shared table.

The last has aged best, and it targets a specific design: a business table with a `status` column that several services poll and advance (`New`, `P2 Complete`, ...). Keep queue rows in their own table, owned by one service, and send commands or events to others. Source correction: the post says the quickest path through such a chain takes the sum of all polling intervals. That is the worst case; the average wait is half of each interval.

`SKIP LOCKED` (PostgreSQL 9.5+, MySQL 8.0+, Oracle; `READPAST` in SQL Server) removed the contention problem, so the honest answer now depends on scale.

**In its favour**: the enqueue is atomic with your business data, with no outbox needed; nothing new to operate; jobs can be inspected with SQL; one backup.

**Against it**: it adds load to your least scalable component; dead rows; no push; fan-out and replay are home-made.

| Situation | Choice |
|---|---|
| Up to around a thousand jobs/s, one team, one database | Database queue |
| Thousands per second on a well-tuned separate instance | Possible; measure; plan the exit |
| Many independent consumers, or replay | A broker |
| The primary is already the bottleneck | A broker |

A correct design for PostgreSQL:

```sql
CREATE TABLE jobs (
  id           bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  queue        text NOT NULL,
  payload      jsonb NOT NULL,
  state        text NOT NULL DEFAULT 'ready',       -- ready, running, dead
  run_at       timestamptz NOT NULL DEFAULT now(),
  attempt      int NOT NULL DEFAULT 0,
  locked_until timestamptz
);
CREATE INDEX jobs_ready   ON jobs (queue, run_at, id) WHERE state = 'ready';
CREATE INDEX jobs_running ON jobs (locked_until)      WHERE state = 'running';

-- claim a batch, short transaction
WITH next AS MATERIALIZED (        -- a plain subquery may be re-executed and exceed the limit
  SELECT id FROM jobs
  WHERE queue = $1 AND state = 'ready' AND run_at <= now()
  ORDER BY run_at, id
  LIMIT 20
  FOR UPDATE SKIP LOCKED)
UPDATE jobs j SET state = 'running', attempt = attempt + 1,
                  locked_until = now() + interval '60 seconds'
FROM next WHERE j.id = next.id
RETURNING j.*;

-- finish, fenced by attempt
DELETE FROM jobs WHERE id = $1 AND attempt = $2;

-- reaper, every few seconds
UPDATE jobs SET state = CASE WHEN attempt >= 10 THEN 'dead' ELSE 'ready' END,
                run_at = now() + interval '30 seconds', locked_until = NULL
WHERE state = 'running' AND locked_until < now();
```

**Lease or open transaction?** Holding the row lock for the whole job gives automatic release when a worker dies. It also keeps a transaction open, which stops vacuum from cleaning the entire database and occupies a connection. Use it only for jobs under about a second.

**What fails in production**

| Symptom | Cause | Remedy |
|---|---|---|
| Claim query slows from 1 ms to seconds, CPU rises | Dead rows at the front of the index, often held by a long transaction elsewhere, a replica with feedback, or a stuck replication slot | Find and end the old transaction; aggressive per-table autovacuum; partition by time and drop partitions |
| Idle load | Hundreds of workers polling | One poller per process with batches; adaptive interval; `LISTEN/NOTIFY` as a wake-up with polling as fallback |
| Commits serialise under load | `NOTIFY` takes a global lock at commit | Notify at most once per interval per queue |
| Connections exhausted | One per worker | Pooler; fewer pollers |
| Table grows | Finished jobs kept in place | Delete, or move to a partitioned history table |

`NOTIFY` is not stored: a disconnected listener misses it. Never treat it as the queue itself.

Broker vendors have softened too. [CloudAMQP's article](https://www.cloudamqp.com/blog/why-is-a-database-not-the-right-tool-for-a-queue-based-system.html) (2015, updated November 2026) accepts a database queue for a small number of jobs, such as a few hundred emails a day, and suggests a library like pg-boss or Procrastinate before a broker. Its case for a broker is several independent consumers, routing, volume, and not having to write crash recovery, retry and cleanup yourself. It also recommends using both: the database as the record, the broker for dispatch, joined by an outbox.

**Leaving it later.** Hide the queue behind an `enqueue` interface, turn the table into an outbox that a relay forwards to the broker, then move the workers. The transactional enqueue survives the migration.

## Workflow engines

When a job has several steps, waits for days, needs a human, or must compensate, chained queue messages become an unwritten state machine. A durable execution engine stores each step's result, and after a crash replays the code up to where it was.

- Workflow code must be deterministic: no clock, random or network calls outside activities.
- Activities run at least once, so they remain idempotent.
- Code changes affect running workflows: use the engine's versioning.
- History size is limited: for long loops, continue as a new run.

Use a plain queue for independent single-step jobs, an engine from about three dependent steps with timeouts, and a DAG scheduler such as Airflow or Dagster for data pipelines.

## Monitoring

Oldest ready job per queue, enqueue and completion rates, duration by task type (p50 and p99), attempts per success, lease expiries (crashed workers), dead jobs, and for a database queue the dead tuples and the age of the oldest transaction.
