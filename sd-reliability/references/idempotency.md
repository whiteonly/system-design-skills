# Idempotency

## Concept

`f(f(x)) = f(x)`: doing it again leaves the system in the same state. It lets a caller resolve "timed out, no idea" by simply repeating. The *state* must be the same, not the response: a second DELETE may say 404.

After a timeout there are three possibilities: never arrived, done but the reply was lost, still running. The third is the one designs forget.

Idempotency makes retries *safe*, not free. Source correction: it does not entitle clients to retry aggressively; backoff and budgets still apply ([timeouts-and-retries.md](timeouts-and-retries.md)).

### HTTP methods

| Method | Safe | Idempotent | Watch out |
|---|---|---|---|
| GET, HEAD, OPTIONS | yes | yes | GET that triggers work breaks prefetchers |
| PUT | no | yes | full replacement; add `If-Match` against overwriting newer data |
| DELETE | no | yes | "delete the latest" is not |
| POST | no | no | needs a key |
| PATCH | no | not by definition | "set x = 5" is; "add 5" is not |

It is a contract, not magic: nothing stops a PUT handler from sending an email each time.

## Techniques, cheapest first

1. **Natural**: write absolute values. "status = shipped", not "next status".
2. **Client-chosen identity**: `PUT /orders/{uuid}`, with the primary key doing the deduplication.
3. **Business unique constraint**: one invoice per (subscription, period). Survives lost keys and clients that forget them; the best second line of defence.
4. **Version check**: `UPDATE ... WHERE id = ? AND version = 7`.
5. **Idempotency key** with a stored response: for POST and side effects.
6. **Dedup table** in the consumer: for messages.
7. **Reconciliation**: compare both sides later and repair. Needed for money regardless.

## Idempotency keys

### Protocol

Client: generate a UUID per *intent* (when the checkout page opens, not per HTTP attempt), persist it before sending, reuse it for all retries.

```
POST /payments
Idempotency-Key: "8f2c0e4e-7b0c-4c7e-9a43-2d2b7c1d9a10"
```

The header is an IETF draft ([version 09, November 2026](https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/)), which suggests 400 when a required key is missing, 422 for a key reused with another payload, and 409 while the first is still running.

### Storage

```sql
CREATE TABLE idempotency_keys (
  tenant_id     bigint      NOT NULL,
  key           text        NOT NULL,
  endpoint      text        NOT NULL,
  request_hash  bytea       NOT NULL,
  state         text        NOT NULL DEFAULT 'started',  -- started | done
  locked_until  timestamptz NOT NULL,
  resource_id   text,
  status_code   int,
  response_body jsonb,
  created_at    timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (tenant_id, key)
);
```

Scope by tenant, or one customer can collide with, or probe, another's keys.

### Case A: the effect is in the same database

One transaction holds everything. This is the easy, fully correct case.

```sql
BEGIN;
INSERT INTO idempotency_keys (tenant_id, key, endpoint, request_hash, locked_until)
VALUES (:t, :k, 'POST /orders', :hash, now())
ON CONFLICT DO NOTHING;
-- 1 row: do the work, then store the response and state = 'done' in this transaction
-- 0 rows: SELECT it, compare the hash, return the stored response
COMMIT;
```

In PostgreSQL a concurrent insert of the same key waits for the first transaction, so the second either sees the finished row or, after a rollback, does the work itself. Set `lock_timeout` and turn it into 409.

### Case B: the effect is outside

Calling a payment provider inside a database transaction is not atomic, and it holds a connection. Split into steps with recorded progress:

```
tx1: insert key 'started', create payment 'pending', lease = now + 60 s
     (key exists? done -> replay; lease alive -> 409; lease expired -> take over)
ext: call provider with a key DERIVED from ours (payment_id), so a repeat is safe there too
tx2: save the result, payment 'succeeded', key 'done' + response
```

Crash after `ext`, before `tx2`: the retry or a recovery job sees an expired lease and calls the provider again with the same derived key, and the provider returns the original result. If the provider has no keys, query by your reference first. If it has no query either, you must choose between possibly-twice and possibly-never; tell the product owner so.

Take over an expired lease with a conditional update, so only one wins:
```sql
UPDATE idempotency_keys SET locked_until = now() + interval '60 seconds'
 WHERE tenant_id = :t AND key = :k AND state = 'started' AND locked_until < now();
```

### Decisions

| Question | Recommendation |
|---|---|
| Fingerprint | hash method, path and canonical body; ignore trace headers and field order |
| Same key, other body | 422; never the old response silently |
| Retry arrives while the first runs | 409 with `Retry-After` by default. Hold the request briefly if the work normally ends well inside the client's timeout. 202 with a status URL for long jobs ([options, 2026](https://algomaster.io/learn/system-design/idempotency)) |
| Store failures? | store final ones (card declined). Do not store refusals before execution (429, validation, 503) |
| Unknown result (crash midway) | keep 'started', resolve by recovery, then store |
| Retention | longer than the longest retry: 24 h for interactive, 7+ days if clients queue offline or webhooks are redelivered |
| After expiry | the same key would run again; the business constraint catches it |
| Size | store the resource id and rebuild the response if bodies are large |
| Personal data in responses | encrypt or avoid; it is a copy you forgot about |

Storage: 100 writes/s × 86,400 × 1 KB = 8.6 GB a day. Partition by day and drop partitions rather than deleting rows.

### The Redis trap

`SET key 1 NX EX 86400` followed by the work in SQL looks right and is not:
- Crash after SET: the key exists, the work does not, and retries are told "done" for a day. Data loss.
- Eviction or failover loses the key: duplicate.
- The TTL ends while the work runs: two run at once.

Source correction: a [2024 article on Stripe's idempotent API](https://newsletter.systemdesign.one/p/idempotent-api) (public part) describes this layout: keys and responses in an in-memory store for 24 hours, written once the work has succeeded. Its author warns that it may differ from the real system, so do not copy it as "how Stripe does it". Writing the key only *after* the work leaves the opposite hole: a crash in between, or two requests arriving together, runs the charge twice. Claim the key first, then work.

What the article does show well is why the client cannot decide alone. "The server failed midway" and "the reply was lost" look the same from outside, yet one needs a repeat and the other must not have one. Only the server can tell them apart. Its client rule is also right: a changed payload is a new intent and needs a new key.

Use Redis as a fast lock in front, with the truth in the database where the effect lives.

**Do not forget the stuck key.** The 2026 lesson linked in the table above reserves a key as in progress, then completes it together with the business row. It has no rule for a crash between the two: the key then answers "in progress" for ever. Either put the reservation in the same transaction (case A) or give it a lease (`locked_until`, case B).

## Idempotent consumers

Brokers deliver at least once: the consumer can die between effect and acknowledgement.

```sql
BEGIN;
INSERT INTO processed (consumer, message_id) VALUES ('billing', :id) ON CONFLICT DO NOTHING;
-- 0 rows inserted: duplicate, so skip the next line, commit and ack
UPDATE accounts SET balance = balance - :amt WHERE id = :acct;
COMMIT;
-- only now ack
```

- Use a producer-assigned business event id, not the broker's delivery id or offset: a producer that resends gets a new one of those.
- Include the consumer name, as each has its own progress.
- For state-carrying events keep the last version per entity and ignore older ones. One row per entity, no growing table. This drops gaps, so do not use it with deltas.
- Bloom filters are unsafe alone: a false positive discards a genuine message. They may only say "definitely new".
- Built-in dedup has limits: SQS FIFO remembers ids for 5 minutes; Kafka's idempotent producer covers resends within a producer session, and its transactions cover Kafka-to-Kafka only.

**Exactly-once** delivery over an unreliable network cannot be guaranteed; exactly-once *effect* is achievable by at-least-once delivery plus deduplication at the effect. When a vendor says "exactly once", ask where the boundary is. Outbox and brokers: sd-messaging-events.

## Six places it is needed

| Place | Duplicate comes from | Design |
|---|---|---|
| REST API | client, proxy, mesh retries | keys; correct methods |
| Payments | timeout, webhook redelivery | key through to the provider; ledger with unique reference; reconciliation (sd-payments-fintech) |
| Orders and stock | double click, queue redelivery | cart id as order identity; reservation unique on (order, sku) |
| Database changes | rerun migrations, replayed batches | `IF NOT EXISTS`; upsert; batch id recorded with the load |
| User accounts | double submit | unique normalised email; a new reset token replaces the old and is single use |
| Messaging and jobs | redelivery, cron overlap | dedup table; job keyed by its scheduled time |

Infrastructure too: "create VM" APIs take client tokens, and declarative tools (Kubernetes, Terraform) are idempotent by comparing desired with actual state.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Duplicates under concurrency only | SELECT then INSERT | let the unique constraint decide |
| Duplicates with a correct server | client makes a new key per attempt | generate per intent; persist |
| Customer stuck with an old error | transient error stored | store final results only |
| 409 forever | process died, no lease | `locked_until` and recovery job |
| Email sent twice, row once | side effect outside the transaction | outbox, with a key per email |
| Second region repeats the work | key store not replicated | route a key to its home region |

Test it: send every request twice, at the same time, and again after a crash injected between each pair of steps. Few tests find more per line.

## What to monitor

Replay rate by client (a jump shows client or network trouble); 409 and 422 rates; age of the oldest 'started' key; recovery job actions; duplicates found by reconciliation (target 0, alert at 1); table size and age.
