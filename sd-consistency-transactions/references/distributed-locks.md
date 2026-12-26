# Distributed locks, leases, fencing and leader election

Contents: Decide what the lock is for · Do you need one? · Why a lease alone is unsafe · Fencing tokens · Implementations · Redlock · Leader election · Tuning leases · Failures and monitoring · Case links

## Decide what the lock is for

- **Efficiency**: avoid doing work twice. If it fails, you waste CPU or send a duplicate report. A single Redis key is fine.
- **Correctness**: if two holders act, data is corrupted. Then the *resource* must reject stale holders, and the lock is only an optimisation in front of that check.

This distinction comes from [Kleppmann's article](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html) and settles most arguments about lock products.

## Do you need one?

| Use often given for a lock | Usually better |
|---|---|
| Stock updates | `UPDATE ... WHERE qty >= 1`, or reservations |
| One worker per scheduled task | Unique row on (job, scheduled_time); `SKIP LOCKED` queue |
| User session edits | Version check on the session |
| Multi-service update | Saga; a lock gives neither atomicity nor rollback |
| Prevent duplicate expensive query | Request coalescing, or an efficiency lock |
| One active leader | Lease from a consensus store, plus fencing |
| Exclusive device or legacy file share | A real distributed lock; fence at a proxy if possible |
| Ordered work per key | Partitioned queue, one consumer per partition |

> **Source correction.** One source suggests distributed locks for inventory and for updating several databases. A lock does not make those updates atomic: the holder can crash halfway. Use the alternatives above.

## Why a lease alone is unsafe

A lock without expiry is stuck forever when its holder dies, so all practical ones are leases. That opens this sequence:

1. A gets the lease for 10 s and starts work.
2. A pauses for 15 s (GC, VM migration, page fault, slow network write).
3. The lease expires; B acquires it and writes.
4. A wakes, still believing it holds the lock, and overwrites B.

Checking "do I still hold it?" before writing does not help, since the pause can come after the check. Renewal threads do not help either: they pause too, or worse, keep renewing while the worker is stuck.

This has happened. HBase had exactly this bug; stop-the-world collections of several minutes have been recorded; and in a 2012 GitHub incident packets were held up for about 90 seconds, so a write can arrive long after its lease ended even if the process never paused (all cited in [Kleppmann, 2016](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)).

## Fencing tokens

The lock service returns a number that grows with each grant. Every write carries it, and the resource refuses numbers lower than the highest it has seen. The check and the write must be one atomic step.

```sql
UPDATE report SET body = :b, fence = :token WHERE id = :id AND fence <= :token;
-- 0 rows: a newer holder has written. Stop, do not retry.
```

If A writes before B does, A's write is accepted even though B holds the lock; that is harmless because it is ordered before B's. If B *reads* state before writing, B should first stamp its token on the resource, so that A is shut out from then on.

Token sources: etcd, the key's create revision; ZooKeeper, the znode's `czxid` or sequence number; Consul, `LockIndex` of the key with the session; SQL, a counter incremented at each acquisition. A random Redis value is **not** a fencing token, since it has no order.

Resources that can check: a SQL row, a conditional write in DynamoDB, object stores with conditional writes (as compare-and-set on ETag), Kafka's transactional producer epoch. Resources that cannot, such as a plain HTTP API: put a small proxy with the check in front, or make the operation idempotent.

## Implementations

**Redis, single instance (efficiency):**

```
SET lock:report:42 <random> NX PX 30000        # acquire
DELEX lock:report:42 IFEQ <random>             # release, Redis 8.4+
```

Before 8.4, release with a Lua script that compares and deletes. A plain `DEL` may remove someone else's lock, and so may `GET`, compare in the client, then `DEL`: the lock can expire and be granted again between the two calls.

Acquiring in pieces fails too, as GoSquared [explains](https://engineering.gosquared.com/distributed-locks-using-redis) (undated). `GET` then `SET` lets two clients in. `SETNX` then a separate expiry leaves an eternal lock after a crash between them. Wrapping `SETNX` and `PEXPIRE` in `MULTI` is worse than it looks: the expiry is applied even when the `SETNX` failed, so waiting clients keep extending a dead holder's lock and it never expires. The single `SET ... NX PX` (Redis 2.6.12 and later) has none of these faults; that article uses a Lua script only to support older versions. With replicas, failover can lose the key, because replication is asynchronous. Redis expiry uses the wall clock, so a clock jump matters.

**etcd (correctness, with fencing):**

```go
s, _ := concurrency.NewSession(cli, concurrency.WithTTL(10))
m := concurrency.NewMutex(s, "/locks/report/42")
if err := m.Lock(ctx); err != nil { return err }
token := m.Header().Revision      // grows on each acquisition; send with every write
defer m.Unlock(context.Background())
select { case <-s.Done(): cancelWork() /* lease lost */ case <-workDone: }
```

**ZooKeeper**: create an ephemeral sequential znode; the lowest number holds the lock; each waiter watches only its **predecessor**, which avoids waking everyone (the herd effect). On `Disconnected`, stop work at once; only `Expired` confirms the loss, and it arrives late.

**PostgreSQL**: `pg_try_advisory_xact_lock(key)` releases at transaction end. Session-level advisory locks break under transaction-mode poolers, because the next statement may use another connection. If the guarded data is in the same database, a row lock is simpler, and it is fully safe: losing the connection also aborts the write.

**DynamoDB / SQL lease row**:

```sql
UPDATE lease SET owner = :me, fence = fence + 1, expires = now() + interval '15 s'
WHERE name = 'compactor' AND (expires < now() OR owner = :me) RETURNING fence;
```

It uses the database's clock, not the client's. As written, a renewal also bumps the fence, so use the newest value.

## Redlock

Take the lock on a majority of N (usually 5) independent Redis nodes, with the same random value. Validity = TTL − elapsed − drift allowance. If there is no majority, or validity ≤ 0, release everywhere.

Example: TTL 10,000 ms, acquisition 40 ms, drift allowance 102 ms (1% + 2 ms, a common library choice): 9,858 ms remain.

The debate: Kleppmann objected that it depends on timing (pauses, clock jumps) and issues no fencing token; Antirez [replied](http://antirez.com/news/101) that bounded drift is a fair assumption. The current [Redis page](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/) itself advises fencing tokens and notes that expiry does not use a monotonic clock. A node that restarts without its data can also grant again; the remedies are fsync on every write, or keeping it out for one maximum TTL.

Two concrete failures from Kleppmann's article, with nodes A-E:

| Step | Clock jump | Paused client |
|---|---|---|
| 1 | Client 1 locks A, B, C; D and E are unreachable | Client 1 asks all five; all grant |
| 2 | C's clock jumps forward and its key expires | Client 1 stops for a long collection while the replies wait in its socket buffer |
| 3 | Client 2 locks C, D, E | The keys expire; client 2 locks all five |
| 4 | Both hold a majority | Client 1 wakes, reads the old replies, and believes it holds the lock |

Note on the second case: Redlock's validity check (elapsed time subtracted from the TTL) catches a pause *before* the check, which was part of Antirez's answer. A pause *after* the check is caught by nothing except fencing.

The principle: a sound algorithm may use timeouts for *liveness* (when to try again) but never for *safety* (who may write). With bad timing, Raft, Zab or Paxos get slow; Redlock gets wrong.

Position: for efficiency, one Redis is enough. For correctness, use a consensus store plus fencing. Redlock sits between them and is seldom the best choice.

## Leader election

Election is a long-lived lock with extra duties:

1. Acquire a lease and learn the term (token).
2. Load state and stamp the term on the resources.
3. Renew at about a third of the TTL. If renewal has not succeeded by the renew deadline, **stop work before the lease expires**, preferably by exiting the process.
4. On shutdown, finish or cancel work first, then release.

Kubernetes `client-go` uses a `Lease` object, with recommended defaults of 15 s lease, 10 s renew deadline and 2 s retry. Its documentation states that it does not guarantee a single active leader, so design controllers to be idempotent and rely on `resourceVersion` conflicts. Worst-case takeover after a crash is roughly 15–17 s.

Alternatives: consensus built into the system (Raft), or no leader at all by partitioning work. Avoid the bully algorithm and home-made heartbeat elections: they split in partitions.

[Chubby](https://blog.acolyer.org/2015/02/13/the-chubby-lock-service-for-loosely-coupled-distributed-systems) (2006 paper, 2015 summary) is the reference design. Its locks are **coarse-grained**: taken for a role such as primary, not per request, so load on the lock service does not follow client traffic and a short outage of it is bearable. They are **advisory**: holding lock F neither is required for reading file F nor stops others from doing so, which keeps debugging and administration possible. The paper itself (recalled; not in the summary) adds sequencers, which are fencing tokens, and a lock-delay for resources that cannot check them. Its authors also remark that programmers know locks from single machines and usually get them wrong across machines. Lessons on running such a service are in `consensus.md`.

## Tuning leases

- TTL trades recovery time against false expiry. Start at 10–30 s, and at least 3 renewal intervals plus the worst pause you have measured.
- Count validity from before the request was sent, on a monotonic clock that includes suspend.
- Do not lock at high rates: at 5 ms per acquisition, a serial critical section is limited to 200/s before any work.
- Granularity: lock `report:42`, not `reports`. For several locks, use a global order.
- Always bound the wait, with jittered backoff.
- **Decide what happens when the lock service is down**: skip (efficiency jobs) or stop (correctness). Write it down.

## Failures and monitoring

| Symptom | Cause | Fix |
|---|---|---|
| Job ran twice | Lease shorter than the work, or failover lost the key | Renew; make the job idempotent; fence |
| Job never runs | Lock without TTL, crashed holder | Always a lease; alert on lock age |
| Released another's lock | Unconditional delete | Compare and delete |
| Leader flaps | TTL close to pause or network jitter | Longer TTL, fix the pauses |
| Lock store overloaded | Fine-grained locks or herd of watchers | Coarser locks, predecessor watch |

Monitor: acquisition latency and failure rate, hold time against TTL (alert above 50%), renewals missed, leader changes per hour, **fencing rejections** (each is a corruption that was avoided), and time without a leader.

Test: `kill -STOP` the holder for longer than the TTL, then `kill -CONT`, and check that its late write is refused.

## Case links

**An efficiency lock done right: Chartio, 2018** ([post](https://chartio.com/blog/eliminating-duplicate-queries-using-distributed-locking/)). A dashboard with several charts on the same query sent that query several times to the customer's database, through different servers. Fix:
1. Key = hash of the SQL plus the dashboard id.
2. Take a Redis lock on the key, waiting up to 30 s.
3. **With or without the lock, look in the cache first.** If the result is there, return it.
4. Otherwise run the query, store the result, *then* release.

Cache hits rose from 14% to 22% of all queries, and about 90% of duplicates were answered from the cache. After 30 s without the lock the server runs the query anyway. That is the correct choice here, since the worst case is the old behaviour; for a correctness lock it would be a bug. Two things to change if you copy the code: it releases by `GET`, compare, `DEL` (see Implementations), and a query longer than the lock TTL or the wait still runs twice. Within one process, coalesce requests in memory before using Redis.

Not opened: [Distributed locking at Uber (video)](https://www.youtube.com/watch?v=MDuagr729aU), [ZooKeeper at Twitter](https://blog.twitter.com/engineering/en_us/topics/infrastructure/2018/zookeeper-at-twitter.html).
