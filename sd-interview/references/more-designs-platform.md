# More designs: platform and infrastructure

Designs: job scheduler, locking service, message queue (Kafka), load balancer, code deployment, online judge, authentication, metrics and logging.

These designs were written from general knowledge and the other `sd-*` skills. The source lists offer mostly videos for these problems, and none was watched. Every load figure is an assumption for practice; product facts from memory are marked *recalled*.

Contents: [Job scheduler](#design-a-distributed-job-scheduler) · [Locking service](#design-a-distributed-locking-service) · [Message queue](#design-a-distributed-message-queue-like-kafka) · [Load balancer](#design-a-load-balancer) · [Deployment](#design-a-code-deployment-system) · [Online judge](#design-an-online-code-editor-and-judge) · [Authentication](#design-an-authentication-system) · [Metrics and logs](#design-a-metrics-and-logging-platform)

Three questions run through all eight. What does a paused process do when it wakes up? What happens when everybody reconnects at once? Does the running system survive when its control part is down?

## Design a distributed job scheduler

**The hard part.** A run must be neither lost nor harmful when repeated, although schedulers and workers crash between any two steps. The second difficulty is second 0 of the minute, when everybody's jobs are due.

**Scope.** One-off and cron jobs, retries, timeouts, run history, cancel. Quality: start within 10 s of the due time; at-least-once launch with a stable run ID; one tenant cannot starve others. Out: dependency graphs between jobs (a workflow engine, `sd-cloud-devops`).

**Estimates.** 10M runs a day is 116/s: one relational primary is enough for the average. The burst decides: 50,000 jobs due in one minute average 833/s, but if all are due at second 0 and must start within 10 s, that is 5,000 starts/s. At 30 s a run, the average load holds 116 x 30 = 3,480 worker slots. With 5,000 slots, the burst of 50,000 takes ten rounds, 300 s. So "start within 10 s" is a promise about *worker capacity*, not about the scheduler: ask which jobs need it. History at 300 B a run is 3 GB a day.

**Data model.**

```
jobs(job_id PK, tenant, schedule, time_zone, payload_ref, next_run_at, shard, enabled,
     overlap_policy, late_policy, max_attempts, timeout_s)          INDEX (shard, next_run_at) WHERE enabled
runs(job_id, scheduled_at, state, ready_at, fence, lease_until)     PK (job_id, scheduled_at)
attempts(job_id, scheduled_at, fence, worker, started_at, ended_at, result, log_ref)
```

One row per *attempt*, apart from the run, keeps the evidence of the failed try.

**API.** `POST /v1/jobs` (idempotency key), `PATCH /v1/jobs/{id}`, `POST /v1/jobs/{id}/run`, `GET /v1/jobs/{id}/runs?cursor=`, `POST /v1/runs/{id}/cancel`.

**High-level design.**

```
API -> jobs table -> schedulers (each owns some shards) -> runs + outbox -> queue per class -> workers
                                                             ^-- reaper: expired leases      -> attempts, logs
```

**Deep dive 1: from due to queued.** In one transaction: select due rows of my shards (`next_run_at <= now()`, oldest first, `LIMIT 500 FOR UPDATE SKIP LOCKED`), insert the run with `ON CONFLICT DO NOTHING`, insert an outbox row, and move `next_run_at` forward. A crash repeats all of it or none. The `shard` column stops the current minute from being one hot range. A reference schema and the choice between skipping and repeating are in `sd-cloud-devops` (`scheduling-orchestration.md`).

> **Source correction.** The [AlgoMaster walkthrough](https://blog.algomaster.io/p/design-a-distributed-job-scheduler) (2024), whose separate execution table and segment column are used above, selects jobs whose next run time *equals* this minute. A scheduler that is down for that minute loses them. Use `<= now()`, and set a policy for very late runs: once, all, or skip. It also queues and updates the status in two steps, which needs the outbox. And it concludes from "millions of jobs" that transactions are unnecessary; 10M a day is 116/s, and the claim is exactly where a transaction pays.

**Deep dive 2: from queued to done.** The queue message is only a hint. The worker claims the row:

```sql
UPDATE runs SET state='RUNNING', fence=fence+1, lease_until=now()+interval '30 seconds'
WHERE job_id=:j AND scheduled_at=:t
  AND (state='QUEUED' OR (state='RUNNING' AND lease_until < now()))
RETURNING fence;                                     -- 0 rows: someone else has it, drop the message
-- renew and finish both say: ... WHERE fence=:mine AND state='RUNNING'
```

A missed heartbeat does not prove that the worker stopped, so two attempts may overlap. Pass `(job_id, scheduled_at)` to the job as its idempotency key, and the fence to any store that can check it. Long jobs save checkpoints.

**Deep dive 3: fairness and bursts.** Limits at three places: submissions per tenant, runs in progress per tenant, slots per worker. Use separate pools for short and long jobs, or ten 6-hour exports block a thousand 1-second ones. Add stable jitter where the owner permits.

**Failures.** Scheduler dies: its shards are leased, another takes them, and the late rows are still due. Queue lost: the reaper sends again runs that stay `QUEUED` too long. Poison job: attempts run out, state `DEAD`, tell the owner. Database down: nothing new starts; running jobs finish and report later. Watch: start delay p99, oldest due row, expired leases, and the *absence* of an expected success.

**Follow-ups.** Dependencies, sub-second timers (a timer wheel in memory over the next minutes), daylight-saving rules, running in the customer's own network (a pulling agent), a second region (one region owns each job).

## Design a distributed locking service

**The hard part.** A lock over a network is a lease, and its holder cannot be sure that it still holds it. The service must give out something that the protected resource can check.

**Scope.** Acquire with a time limit, renew, release, wait in order, watch for release; leader election on top. Quality: at most one current grant, each with a higher token than the last; correct before available; meant for *coarse* locks held for seconds to hours. First ask whether a lock is needed at all: a conditional write often is enough (table in `sd-consistency-transactions`, `distributed-locks.md`).

**Estimates.** 20,000 client processes, one session each, renewed every 5 s: 4,000 renewals/s. Acquire and release: 1,000 locks/s, 2,000 log writes/s. State: 100,000 locks x 200 B = 20 MB. So everything fits in the memory of each replica, the log is small, and the load comes from *sessions*. That is why locks hang on a session instead of having a timer each. One Raft group of five nodes does it; there is no reason to shard yet.

**Data model** (a replicated state machine, not tables).

```
sessions(session_id -> client, ttl, deadline)
locks(name -> holder session, token, mode)      waiters(name -> FIFO of sessions)
last_token : one counter, raised by each grant
```

**API.** `OpenSession(ttl)`, `KeepAlive(session)`, `Acquire(name, session, wait) -> {token}`, `Release(name, token)`, `Watch(name)`. A repeated `Acquire` by the same session returns the first grant.

**High-level design.** Clients talk to the leader through a library. The leader puts each command in the Raft log, and all replicas apply it in the same order.

```python
class LockTable:
    """Apply commands in log order. 'now' is stamped by the leader into the log entry."""
    def __init__(self):
        self.sessions, self.locks, self.queues, self.token = {}, {}, {}, 0

    def keepalive(self, sid, ttl, now):
        self.sessions[sid] = now + ttl

    def acquire(self, name, sid, now):
        self.expire(now)
        if sid not in self.sessions:
            raise KeyError("no such session")
        if name in self.locks:
            holder, token = self.locks[name]
            if holder == sid:
                return token                              # a retry gets the same answer
            queue = self.queues.setdefault(name, [])
            if sid not in queue:
                queue.append(sid)
            return None                                   # waits; will be notified
        self.token += 1
        self.locks[name] = (sid, self.token)
        return self.token

    def release(self, name, token):
        if self.locks.get(name, (None, None))[1] != token:
            return False                                  # late release from an old holder
        del self.locks[name]
        queue = self.queues.get(name, [])
        while queue:
            sid = queue.pop(0)
            if sid in self.sessions:
                self.token += 1
                self.locks[name] = (sid, self.token)
                break
        return True

    def expire(self, now):
        dead = [s for s, deadline in self.sessions.items() if deadline <= now]
        for sid in dead:
            del self.sessions[sid]
        for name, (sid, token) in list(self.locks.items()):
            if sid not in self.sessions:
                self.release(name, token)
```

In real use the leader also runs `expire` on a timer through the log; otherwise waiters would sit until the next request.

**Deep dive 1: who thinks the lease is over, and when.** The client counts from *before it sent* the renewal, on its monotonic clock, and gives up early. With a TTL of 10 s and a 1 s margin it stops work 9 s after sending. The server counts from when it handled the renewal, which is later. So a running client stops first, as long as the clocks tick at nearly the same speed. A new leader does not know the latest renewals exactly, so it gives every session a full new TTL. Locks then survive an election of 1-2 s; the price is that a dead holder may keep its lock for one extra TTL.

**Deep dive 2: fencing.** The rule above fails for a client that is *paused*, since it cannot stop itself. The growing token covers this case: the resource refuses a token lower than the highest one seen. A service without tokens is good for saving work, not for protecting data.

**Deep dive 3: herd.** 5,000 clients waiting for one lock must not all wake on release. The queue grants to one. For leader election, the others only need to *watch* the name.

**Failures.** Two of five nodes down: works. Three down: no grants, no renewals; holders stop when their leases end, so dependants need a plan for "no leader". Leader cut off from the majority: it cannot commit, so it cannot grant. Its *reads* must be confirmed with a quorum too, or it shows an old holder. Slow disk on the leader: renewals time out and many sessions expire together, so give the log its own disk and alert on fsync time. Watch: commit latency, session expiries/s, lock hold time, elections.

**Follow-ups.** Shared (read) locks, sharding by name prefix into several groups (each with its own counter), several regions (each commit pays a round trip between them; prefer one lock service per region). Real ones: ZooKeeper, etcd, Consul; Google's Chubby served coarse locks and small files (recalled).

## Design a distributed message queue like Kafka

**The hard part.** Keep an order and lose nothing acknowledged while writing gigabytes a second. The way out is to weaken the order (per partition only) and to make the broker's work trivial: append and copy bytes.

**Scope.** Publish to topics, consume in groups, replay by offset, keep for days. Quality: acknowledged means it survives the loss of one broker or one zone; order per key; p99 under 50 ms from produce to consume. Out: per-message delays, priorities and selective acknowledgement; if those are the need, build a task queue (`sd-messaging-events`).

**Estimates.** 1M messages/s of 1 KB: **1 GB/s in**. Three copies: 3 GB/s of disk writes. Four consumer groups: 4 GB/s to consumers plus 2 GB/s between brokers, 6 GB/s out. Three days: 259 TB, or 778 TB with three copies.

| Limit | Per broker (assumed) | Brokers needed |
|---|---|---|
| Disk writes | 200 MB/s | 15 |
| Disk space | 40 TB at 70% full = 28 TB | 28 |
| Network out | 1 GB/s | 6 |

Space decides, by almost a factor of two. That is the argument for tiered storage: move closed segments to object storage, and the cluster shrinks to what the write rate needs. Partitions: at 5 MB/s for the slowest consumer, 1 GB/s needs 200.

**Data model.** A partition is a sequence of segment files, each with a sparse index from offset to file position. Metadata, in a small consensus group: `topics`, `partitions(topic, p -> replicas, leader, epoch, in_sync)`. Group positions `(group, topic, p) -> offset` are kept in an internal topic.

**API.** `Produce(topic, partition, batch, acks, producer_id, seq)`, `Fetch(partition, offset, max_bytes, max_wait)`, `CommitOffset`, `JoinGroup`, `Heartbeat`. Consumers *pull*, so a slow one falls behind instead of being flooded.

**High-level design.**

```
producer (batch by partition, compress) -> leader of partition -> followers fetch -> committed offset moves
consumer group: one partition -> one member; fetch from its offset -> process -> commit offset
controller (consensus group): broker liveness, leader election, metadata pushed to brokers and clients
```

**Deep dives.** (Mechanisms in depth: `kafka-internals.md` in `sd-messaging-events`.)

- *Why it is fast.* Sequential appends, batches compressed by the producer and stored as they came, the page cache for recent reads, and copying from file to socket without passing through the process. TLS usually removes that last gain.
- *What an acknowledgement means.* Three replicas in three zones, `acks=all`, at least two in sync: an acknowledged record is on two brokers in two zones. Consumers see only records below the committed offset, or a leader change could take back something they have already read.
- *Leader change.* Only an in-sync replica may lead. Each leader has an *epoch*; a returning old leader cuts off what was never committed. Electing a replica that was behind restores service and loses data: a decision per topic.
- *Duplicates.* A producer retry repeats a batch, so the broker remembers the last sequence numbers of each producer. That removes duplicates in the *log*. A consumer that crashes after the effect and before the commit still repeats, so consumers must be idempotent.
- *Partition count.* It limits consumer parallelism, and raising it later moves keys to other partitions and breaks their order. Start with room for growth.
- *Skew.* One key with 30% of traffic is 300 MB/s in one partition. Split that key with a suffix and give up its order, or give it a topic of its own.

**Failures.** Broker dies: its leaderships move in seconds, and the others carry its load. Making new copies of its 28 TB takes 56,000 s, 15.6 h, if you hold the copying to 500 MB/s in total; a second loss in that window hurts, and smaller brokers or tiered storage shorten it. Consumer group down for an hour: 3.6 TB behind; reading at 1.5 GB/s against 1 GB/s arriving, it needs 2 h to catch up. Those old reads miss the page cache and slow everybody, so limit bandwidth per client. Disk full: the broker stops, so alert at 70%. Watch: under-replicated partitions, consumer lag in *seconds*, request p99, disk days left.

**Follow-ups.** Compacted topics, transactions across partitions, mirroring to another region (offsets differ there), schema registry, quotas per tenant.

## Design a load balancer

**The hard part.** The component that hides failures must not be one. All traffic crosses it, so each of its own changes (a deployment, a new configuration, a lost node) must pass almost unnoticed by millions of open connections.

**Scope.** One virtual address per service, TLS, routing by host and path, health checks, draining, limits. Quality: 99.99%; under 1-2 ms added; survives the loss of a zone. Ask: HTTP only, or any TCP? One region or several? Client traffic, or calls between services (then consider client-side balancing or a mesh)?

**Estimates.** Peak 1M requests/s, responses of 20 KB, 5M open connections.

| Resource | Total | One proxy (assumed) | Proxies |
|---|---|---|---|
| Requests with TLS | 1M/s | 40,000/s | 25 |
| Bytes out | 20 GB/s = 160 Gbit/s | 10 Gbit/s | 16 |
| Memory | 5M x 50 KB = 250 GB | 32 GB usable | 8 |

Requests decide: 25. With three zones and one lost, two zones must carry 25, so 13 in each, 39 in total. The number to fear is another one: if all 5M clients reconnect within a minute, that is 83,000 TLS handshakes/s, each costing far more CPU than a request.

**High-level design.** Two tiers, because one tier cannot be both simple enough to be nearly stateless and clever enough for HTTP:

```
DNS / anycast -> routers (ECMP) -> L4 balancers (packets, consistent hash) -> L7 proxies (TLS, HTTP routing) -> services
                                                                                   ^ config, endpoints, certificates
control plane: API -> store -> validate -> push in stages;   health checkers -> endpoint sets
```

The L4 tier sees only inbound packets when proxies answer directly to the client. With 1 KB requests that is 1 GB/s in, against 20 GB/s going out past it, so a few machines are enough.

**Data model** (control plane). `services(vip, port, protocol)`, `routes(host, path_prefix, pool, weight, timeout, retry)`, `pools(name, algorithm)`, `endpoints(pool, address, zone, weight, state)`, `config_versions(version, content, status)`. **API.** Create a service, change a route or weight, register an endpoint, drain an endpoint, roll back to a configuration version.

**Deep dives.**

- *Losing an L4 node.* The routers rehash, and packets of an open connection arrive at another balancer. If every balancer computes the same consistent hash (Maglev style), it picks the same proxy without shared state. A small local connection table covers the time when the pool itself changes. (`sd-traffic-management`, `consistent-hashing-and-subsetting.md`)
- *Choosing a backend.* Requests differ in cost, so round robin overloads the unlucky one. Take two at random and send to the one with fewer requests in progress; it needs no global view and works with 39 independent proxies.
- *Health.* Active probes find dead hosts; passive ejection finds hosts that answer probes and fail real requests. When most of a pool looks sick, suspect the checker: stop ejecting and spread over all (`health-draining-affinity.md`).
- *Retries multiply.* Three tries at each of three layers is 27 calls. Retry in one layer only, on idempotent requests, within a budget of about 10% extra load.
- *Changes without drops.* A new proxy process takes over the listening sockets while the old one finishes its connections for some minutes. For long-lived connections, ask clients to reconnect at random times. Never close all of them at once.
- *Configuration is the most dangerous input.* Validate, send to one proxy, then one zone, then the rest, with automatic return. Proxies keep serving with their last good configuration when the control plane is gone.

**Failures.** One proxy of 39 dies: about 128,000 clients reconnect. A zone dies: 26 proxies remain for the work of 25, which is the plan and leaves almost no spare room. Certificate expired: a total outage that looks like a network fault, so renew automatically and alert 21 days ahead. Backend slow rather than down: requests pile up, so limit those in progress per pool. Watch: added latency, 5xx made here against 5xx passed on, handshakes/s, endpoints ejected, configuration version per proxy.

**Follow-ups.** Several regions (DNS or anycast), DDoS filtering in front of the L7 tier, WebSocket, sticky sessions (avoid them; `sd-traffic-management` says how if you must), private pools per tenant.

## Design a code deployment system

**The hard part.** Two different ones: moving gigabytes to tens of thousands of machines quickly, and deciding automatically whether the new version is *good* before it is everywhere.

**Scope.** From a commit on the main branch: build, store an artifact, release in stages to servers in several regions, watch, roll back. Quality: a rollout as fast as its waiting stages allow; rollback under 5 min; a crash of this system leaves services running. Out: the content of tests, database migrations (rules in `sd-cloud-devops`, `deployment-strategies.md`).

**Estimates.** 5,000 builds a day of 10 min: 50,000 machine-minutes, 35 runners on average, about 105 when the day's work happens in 8 hours. Artifact 2 GB, fleet 50,000 machines in 10 regions: a full release moves 100 TB. From one store at 10 Gbit/s (1.25 GB/s) that takes 80,000 s, **22 hours**. So distribution needs its own design. Storage: 5,000 x 2 GB = 10 TB a day before removing repeated layers; keep unreleased builds for two weeks.

**Data model.**

```
builds(build_id, repo, commit, config_hash, state, runner, lease_until, log_ref)   UNIQUE (repo, commit, config_hash)
artifacts(digest PK, build_id, size, signature)                              -- never changed, only added
releases(release_id, service, digest, config_version)
deployments(id, service, env, release_id, previous_release_id, state, stage, version)
     UNIQUE (service, env) WHERE state IN ('RUNNING','PAUSED')               -- one at a time
targets(service, env, group, desired_release)      reports(host, actual_release, healthy, seen_at)
```

**API.** `POST /v1/deployments {service, env, release_id}` with an idempotency key; `POST /v1/deployments/{id}/pause | resume | rollback`; `GET /v1/deployments/{id}`; for hosts: `GET /v1/desired?host=` and `POST /v1/reports`.

**High-level design.**

```
merge -> build queue -> runners -> artifact store -> regional copies -> peers within the region
release -> rollout controller (state machine) -> desired state per group <- host agents pull, install, report
                    ^------- metrics comparison (new against old) -----------^
```

**Deep dives.**

- *Builds.* A queue in the database with leases, as in the job scheduler above. The unique key on commit makes a repeated webhook harmless. Build once, and promote the same digest through staging and production; rebuilding per environment means testing one thing and releasing another.
- *Distribution.* Copy once to each region, then let machines pass chunks to each other. If each complete copy serves one more, 5,000 machines in a region need 13 doublings (2^13 = 8,192), and at 1.6 s per 2 GB copy that is 21 s in theory; plan for a few minutes. Send only changed layers, and send *before* the release starts, so that switching takes seconds.
- *Pull, not push.* Agents compare desired with actual and converge. A host that was off during the release corrects itself when it returns; a push system must remember it.
- *Stages and judgement.* 1 host, 1%, 10%, one region, all, with waiting time between. Compare new and old hosts *over the same minutes*. Check that the canary can see anything: at 10,000 requests/s, 1% gives 60,000 requests in 10 min; at 0.1% errors 60 are expected, so 120 stands out clearly. At 10 requests/s the same canary sees 60 requests and expects 0.06 errors: it proves nothing. Small services need larger stages or synthetic traffic.
- *Rollback* is a new deployment of `previous_release_id`, still on the disk of each host. It works only if the old code can read what the new code wrote.
- *A paused controller may wake up.* Each step is a compare-and-set on `version`, so a second controller and a human pressing "pause" cannot both win.

**Failures.** Controller down: nothing changes and services run on. Artifact store down: new hosts cannot start, so keep regional copies, and never let autoscaling depend on one store. Bad release of the *agent*: it could cut you off from every host, so give it the slowest rollout of all. Metrics missing: treat as "not good", and stop. Watch: lead time, share rolled back, time per stage, hosts on an unexpected version.

**Security.** This system can run code anywhere, so it is one of the best targets in the company: sign artifacts in the build and verify on the host, short-lived credentials and a clean runner per build, approval recorded for production, no secrets in logs.

**Follow-ups.** Feature flags (release apart from deployment), monorepo builds with a shared cache, freeze windows, an emergency path (still through a canary, only shorter), mobile apps (no rollback; `mobile-system-design.md`).

## Design an online code editor and judge

**The hard part.** You run hostile code by design. Second: the same program should get the same verdict on a quiet Tuesday and during a contest.

**Scope.** As on LeetCode or Codeforces: edit in the browser, run on sample input, submit against hidden tests, verdict, contest leaderboard. Quality: "run" answers in about 3 s, a submission in 10 s, longer in a contest but with visible progress; submitted code reaches neither other users' data nor the network.

**Estimates.** 500,000 users a day x 10 submissions = 5M: 58/s. Compile plus tests hold a slot for 5 s: 290 slots on average. Contest: 1,000/s for the first minute needs 5,000 slots. With 2,000 slots you finish 400/s, so the queue grows by 600/s to 36,000, and needs 90 s to empty even if nothing more arrives. Decide aloud: pay for idle machines, pre-warm, or let people wait. Contests are announced, so pre-warm. Source at 2 KB: 10 GB a day.

**Data model.**

```
problems(id, statement, time_limit_ms, memory_mb, checker)   test_sets(problem_id, version, files_ref)
submissions(id, user_id, problem_id, contest_id, language, code_ref, state, verdict, cpu_ms, mem_kb,
            test_set_version, created_at)
drafts(user_id, problem_id, language, code, updated_at)
```

**API.** `POST /v1/runs {problem, language, code, stdin}`, `POST /v1/submissions` (idempotency key) -> 202 with an ID, `GET /v1/submissions/{id}` or server-sent events for progress, `PUT /v1/drafts/{problem}/{language}`.

**High-level design.**

```
browser editor -> API -> store + queue (run | contest | practice | rejudge) -> judge host -> sandbox per submission
                                                                   verdict -> database -> SSE, leaderboard
```

**Deep dives.**

- *Sandbox in layers*, because any single layer can have a hole: a microVM or user-space kernel (Firecracker, gVisor) instead of a plain container; no network; read-only root with a small temporary disk; a user without rights; a system-call filter; limits on memory, processes, open files and output bytes. A fork bomb meets the process limit, an endless `print` the output limit. Destroy the sandbox afterwards, since reuse can leak data between users. Judge hosts live in their own account with no credentials worth stealing.
- *Compilation is also hostile.* Compilers can be made to use gigabytes, or to read files through an include. Same sandbox, own limits.
- *Hidden tests.* The program must read the input, but never the expected output. Compare *outside* the sandbox, with a checker program where many answers are right.
- *Fair time.* Limit CPU time, with a wall-clock limit of perhaps 3 times that, since a sleeping program uses no CPU. Pin a core per run, and use one machine type for a contest. Run again when a result is within 10% of the limit. Give slower languages a factor.
- *Start-up.* Keep warm sandboxes with the language image loaded, or restore from a snapshot. Measure this: at 58/s, each second of start-up costs 58 slots.
- *Order of work.* Separate queues, so practice waits for contests and a rejudge of 100,000 old submissions waits for everybody. Stop at the first failing test in contest mode.
- *Rejudge.* Tests get fixed. `test_set_version` says which verdicts are stale, and the leaderboard is recomputed from submissions rather than patched.

**Failures.** Judge host dies: the lease ends and another host runs the submission; harmless, because a run changes nothing except its verdict. Judges overloaded: accept the code, delay the verdict, show the place in the queue. Broken tests: suspend the problem and rejudge. Unknown sandbox escape: replace hosts daily, and raise an alarm for any outbound connection from the judge network. Watch: wait time per queue, "internal error" verdicts, spread of repeated runs, sandbox kills by reason.

**Follow-ups.** Shared editing for interviews (`collaboration-and-files.md`), terminal sessions (hours, not seconds: a container platform with idle shutdown), plagiarism detection (compare token fingerprints in a batch after the contest), leaderboard (`games.md`).

## Design an authentication system

**The hard part.** Fast checks everywhere against immediate revocation. Whatever a service can verify alone, you cannot take back at once.

**Scope.** Sign up, sign in with password or passkey, second factor, sessions on several devices, sign out everywhere, recovery; other services verify the caller. Quality: 99.99%, since nothing works without it; sign-in under 500 ms; revocation within 15 min generally, at once for sensitive actions. Out: *authorization* rules. Say first that buying or using a proven identity product is the normal choice.

**Estimates.** 100M accounts, 20M sign-ins a day: 231/s, peak 2,300/s. Password hashing is slow on purpose: at 100 ms of CPU, 2,300/s needs 230 cores, and with 64 MiB each about 14 GiB of memory. Attackers do not pay for that: 50,000 guesses/s would need 5,000 cores, so limits must act *before* the hash. Checks: 500,000 API requests/s; a signature that services verify locally avoids that many central calls. Refresh: 5M active sessions every 15 min is 5,600/s, more than sign-ins.

**Data model.**

```
users(user_id PK, status, created_at)      identifiers(type, value_normalised, user_id, verified_at)  UNIQUE (type, value_normalised)
credentials(user_id, type, secret_hash or public_key, params, created_at)
sessions(session_id PK, user_id, device, created_at, last_seen, revoked_at, auth_level)
refresh_tokens(token_hash PK, session_id, expires_at, used_at)
security_events(user_id, type, ip, at)           -- append-only
```

**API.** `POST /v1/signup`, `/login`, `/login/mfa`, `/token/refresh`, `/logout`, `/logout-all`, `/recovery`; `GET /.well-known/jwks.json` for public keys.

**High-level design.**

```
client -> edge (rate limits, bot checks) -> auth service -> user store;  risk check;  MFA provider
        <- access token (signed, 10-15 min) + refresh token (random, stored as a hash)
API request -> gateway or service verifies the signature with cached public keys -> user_id, session_id, auth_level
```

**Deep dives.** (Details: `authentication.md` and `tokens.md` in `sd-security-identity`.)

- *Session or token?* One application with one database: a server-side session in a cookie is simpler and can be revoked at once. Many services: a short signed token plus a refresh token bound to the session. Do not choose JWT only "because it scales"; 500,000 session lookups/s in a partitioned cache are possible too.
- *Revocation.* Mark the session revoked: no more refreshes, so access ends within 15 min. For faster, publish revoked session IDs to services, which keep them only until the last token would expire. Money movement and password changes ask the auth service directly.
- *Refresh rotation.* Each refresh token works once:

```sql
UPDATE refresh_tokens SET used_at = now()
WHERE token_hash = :h AND used_at IS NULL AND expires_at > now() RETURNING session_id;
-- 0 rows and the token was used before: a stolen copy, or a lost response. Revoke the session,
-- except within about 10 s of the first use, when a new successor is issued.
```

  Without the short grace time, two browser tabs or a dropped answer sign honest users out. A thief can use those seconds too, so keep them few.
- *Guessing.* Credential stuffing tries passwords leaked elsewhere, often once per account, so a limit per account alone misses it. Limit per account, per address range, and globally by failure ratio; check new passwords against leaked lists. Locking accounts hard lets an attacker lock out others; slow down or ask for a second factor instead.
- *Do not reveal who has an account.* Same answer and similar time for "unknown user" (run a dummy hash) and "wrong password"; recovery always says "if the address exists, we sent a mail".
- *Recovery sets the real strength.* A passkey that an e-mail link can replace is as strong as that mailbox. Use single-use links valid for minutes, tell all devices, and delay sensitive changes afterwards.
- *Key rotation.* Publish the new public key, wait until caches have it, sign with it, and remove the old key after its last token has expired.

**Failures.** Auth service down: signed tokens go on working for up to 15 min, and new sign-ins fail, so run it in several zones with its own database. Key endpoint down: verifiers use cached keys. SMS provider down: a second provider, or another factor. Signing key stolen: every token is suspect, so rotate at once and rehearse it; keep the key in a KMS. Watch: success rate by method and country, failure ratio, refresh reuse, recoveries started, hash queue time.

**Follow-ups.** Single sign-on for companies, sign-in with another provider, tokens between services, account linking (never by an unverified e-mail), deletion.

## Design a metrics and logging platform

**The hard part.** Two opposite workloads. Metrics are few bytes with a huge index; logs are huge bytes that almost nobody reads. And the platform is needed most when everything else is failing.

**Scope.** Collect metrics and logs from 10,000 hosts; dashboards, search, alerts. Quality: alert within 1 min; logs searchable in 30 s; recent queries in a few seconds; never slow down the application. Traces join by ID; a design for paging people is in `analytics-and-ops.md`.

**Estimates.**

| | Metrics | Logs |
|---|---|---|
| Rate | 1,000 series a host = 10M series; every 10 s: 1M samples/s | 100 lines/s a host x 300 B = 300 MB/s |
| Per day | 1.5 B a sample: 130 GB | 26 TB raw, 3.2 TB at 8x compression |
| Kept | 13 months with rollups | 30 days: 97 TB in object storage |
| Limit | Memory for active series | Bytes stored and scanned |

A full-text index with its documents is about as large as the raw data (assumed): 7 days in two copies would be 363 TB on fast disks. That one line decides for a small index on labels plus compressed chunks in object storage.

**Data model.** `series(series_id, tenant, metric, labels)`, `samples(series_id, time block -> compressed values)`; `log_chunks(tenant, stream labels, from, to -> object key)`, with lines as `{ts, level, service, trace_id, message, fields}`. **API.** Remote write in batches; `query_range(expr, from, to, step)`; `logs?selector=&filter=&from=&to=`, newest first with a cursor.

**High-level design.**

```
app -> local agent (batch, buffer on disk, scrub secrets) -> gateway (tenant limits)
   -> metrics: distributor -> ingesters (memory + WAL, 3 copies) -> object storage -> rollups
   -> logs:    durable log -> chunk writers -> object storage + label index
query front end (split by time, cache) -> both stores;     alert evaluators -> pager;     outside heartbeat check
```

**Deep dives.** (`sd-observability` has a worked metrics platform in `platform-design-cost.md` and log sizing in `logging.md`.)

- *Cardinality.* A series exists for each combination of label values. One developer adds `user_id` with 100,000 values to a metric that has 50 series, and 5M appear: half the platform's total again. Set limits per metric and tenant at the gateway, refuse *new* series only, and name the guilty label in the error. User IDs belong in logs and traces.
- *Searching logs without a full index.* One hour is 1.08 TB raw. With 100 readers at 1 GB/s each: 11 s. A service that writes 1% of the lines, chosen by label: 0.1 s of the same fleet. So a selector on labels and a time range are mandatory. For needles such as a request ID, add a Bloom filter per chunk.
- *Under pressure, what is dropped?* Decide in advance: debug logs first, then info logs by sampling, metrics last. Audit logs take a separate path that may not drop. The agent must drop rather than block the application. Count what was dropped, or the graph lies.
- *Alert path.* Evaluate on recent data in memory, in each region, on machines separate from dashboards, so that somebody's 90-day query cannot delay a page.
- *Joining the two.* Same label names in both, and a trace ID in logs and as an example on histogram buckets. It lets one click lead from a spike to its lines.

**Failures.** An incident multiplies error logs by 20: limits per tenant and the durable log absorb it; without them, the noisiest service blinds everybody. Ingester lost: two other copies and the WAL. Object storage down: recent data stays readable from ingesters. The platform's own region down: a heartbeat alert watched from *outside* notices the silence. Watch: ingest delay, dropped lines, active series per tenant, query p95, age of the last evaluated alert.

**Cost.** 26 TB a day is the bill. Before any tuning, ask who reads it: drop health-check lines, shorten retention per class, turn repeated lines into a counter. **Follow-ups.** Traces with tail sampling, anomaly detection, long retention for audit with write-once storage, charging teams for use.
