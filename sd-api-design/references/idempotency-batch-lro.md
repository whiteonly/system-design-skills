# Idempotency keys, batch and long-running operations

## Why idempotency is an API feature

A timeout tells the client nothing: the request may never have arrived, may be running, or may have committed with the response lost. The only useful client action is to retry, so the server must make retrying safe.

Ways to get there, best first:
1. **Naturally idempotent operations**: PUT to a client-chosen ID, absolute values instead of increments, state transitions that accept "already done".
2. **Business key with a unique constraint**: one invoice per `(order_id, period)`.
3. **Idempotency key**: the client sends a unique value per *intent*, and the server replays the first outcome.

## Idempotency key contract

```http
POST /payments
Idempotency-Key: "7f8c1c1e-3a53-4d0e-9a4e-0f6f3f1c2b11"
```

The header is still an IETF draft (`draft-ietf-httpapi-idempotency-key-header`, revision 09, November 2026), though widely used. The draft recommends:

| Case | Response |
|---|---|
| Key required but missing | 400 |
| Same key, different payload | 422 |
| Same key, first request still running | 409 |
| Same key, first request finished | the stored response |

Decisions you must document:
- **Scope**: unique per (tenant, operation, key). Never global: another tenant's response would leak.
- **Retention**: longer than any client's retry horizon. 24 hours is common for interactive clients; queue-based callers may retry for days.
- **Who generates**: the client, once per user intent, persisted before the first send. A new key on each retry defeats everything; a key per day blocks legitimate repeats.
- **What is stored**: results of requests that started executing. Do not store 401, 429 or validation rejections that had no effect, so a corrected retry can go through. For 5xx, replay it only if you know the effects are final.

## Implementation

```sql
CREATE TABLE idempotency (
  tenant_id text, operation text, key text,
  request_hash bytea NOT NULL,
  state text NOT NULL,             -- in_progress | done
  locked_until timestamptz,
  status int, body jsonb,
  created_at timestamptz DEFAULT now(),
  PRIMARY KEY (tenant_id, operation, key)
);
```

**Effect in the same database** (the easy case): put the key row, the business write and the stored response in one transaction. `INSERT … ON CONFLICT DO NOTHING`; no row inserted means a duplicate, so read the stored one. A concurrent duplicate blocks on the unique index until the first commits or rolls back; use a lock timeout and answer 409.

**Effect outside the database** (payment provider, email): one transaction cannot cover both.
1. Tx 1: insert the key as `in_progress` with a lease and the parameters. Commit.
2. Call the provider, passing a key derived deterministically from yours, so a repeat is deduplicated downstream.
3. Tx 2: store result and response, state `done`.
4. A crash between 2 and 3 leaves an expired lease. The next retry or a sweeper resumes from step 2 with the *same* derived key, or queries the provider by that key.

If the provider has neither idempotency nor lookup, exactly-once effect is impossible; choose between possibly-twice and possibly-never, and reconcile. Multi-step flows need a recovery point per step (saga, sd-consistency-transactions).

Traps: check-then-insert races; a Redis `SET NX` that expires or is evicted before the retry; hashing raw JSON when clients reorder keys (canonicalise, or compare meaningful fields); replaying a body with secrets; a key store in one region when retries land in another.

Sizing: 200 writes/s × 86,400 s = 17.3 M rows per day; at about 1 KB each, 17 GB. Partition by day and drop partitions rather than deleting rows.

## Retry contract for clients

Retry on connection failure, 429, 502, 503, 504, and 409-in-progress; not on other 4xx. Exponential backoff with full jitter, honour `Retry-After`, cap attempts, and cap total retry volume (a budget near 10% of requests). Retry at **one** layer: three layers each making 3 attempts turn one call into 27. Algorithms: sd-reliability.

## Batch endpoints

Use batch to cut round trips or allow bulk database work. Convention: `POST /orders:batchCreate` or `/orders/batch`.

| Semantics | Response | Use when |
|---|---|---|
| Atomic | single 2xx or single 4xx | items share one database and an invariant |
| Partial | 200 or 207 with one result per item | independent items (default) |
| Async | 202 + operation | more than a few seconds of work |

```json
{"results":[
  {"index":0,"status":201,"id":"ord_1"},
  {"index":1,"status":422,"error":{"code":"insufficient_stock"}}
]}
```

- Echo a client reference per item, preserve order, and give each item its own idempotency key so a partial retry is safe.
- Cap count and bytes (e.g. 100 items, 1 MB), and charge rate limits per item, or batching bypasses them.
- Authorise each item, not only the envelope.
- One 500-item batch holds a connection and locks far longer than single calls; chunk internally.
- Under HTTP/2, parallel single calls are often good enough. Batch pays when the backend can also batch.

## Long-running operations

If p99 exceeds a few seconds, or nears any proxy timeout in the path, return an operation resource:

```http
POST /exports                        202 Accepted
                                     Location: /operations/op_9
                                     Retry-After: 5
GET /operations/op_9                 200 {"status":"running","progress":0.4,"created_at":"..."}
GET /operations/op_9                 200 {"status":"succeeded","result":{"url":"/exports/e_3"}}
POST /operations/op_9:cancel         202
```

- The status GET is 200 even when the operation failed; the failure is in the body as a normal problem object.
- States: `pending → running → succeeded | failed | cancelled`, terminal states final. Progress is advisory.
- Persist the operation and enqueue the work atomically (outbox); otherwise a crash leaves an operation nobody runs.
- Workers hold a lease with heartbeats; a sweeper requeues expired ones, so steps must be idempotent.
- Cancellation is a request, and may lose the race.
- Keep results for a documented time. Protect the result URL like the data itself.
- Tell the caller when it is done: polling with `Retry-After`, SSE for a UI, a webhook for a backend.
- Synchronous-if-fast: wait up to about 2 s, return 200 if done, else 202. `Prefer: respond-async, wait=2` (RFC 7240) lets clients ask.

Timeouts to line up: client > gateway > service > database statement, so the innermost gives up first and work stops. For example Amazon API Gateway REST APIs default to a 29 s integration timeout (raisable for Regional and private APIs, possibly at the cost of throttle quota; checked December 2026).

## Failure modes and monitoring

| Symptom | Cause | Fix |
|---|---|---|
| Double charge | new key per attempt, or key not passed downstream | persist the key with the intent; derive the provider key |
| Endless 409 | crashed holder, no lease | `locked_until` plus sweeper |
| Client gets another tenant's result | unscoped key | scope by tenant and operation |
| Operations stuck in `running` | dead worker | heartbeats, max runtime alarm |
| Poll storm | no `Retry-After`, fixed intervals | server-set interval, jitter |

Monitor: replay rate (a sudden rise means clients are timing out), 422 key-mismatch rate, in-progress age, operation queue delay and age of the oldest running operation, partial-failure ratio in batches.
