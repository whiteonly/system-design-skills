# Sagas, TCC and the transactional outbox

Contents: Saga structure · Choreography vs orchestration · Missing isolation and countermeasures · A durable orchestrator · Compensation rules · TCC · Transactional outbox · Relay options and ordering · Operating it

## Saga structure

A saga is a chain of local transactions T1…Tn, each committed on its own, with compensations C1…Cn-1 that semantically undo them. The idea comes from [Garcia-Molina and Salem's paper](https://www.cs.cornell.edu/andru/cs711/2002fa/reading/sagas.pdf) on long-lived transactions. It provides atomicity *eventually* and durability, but **no isolation**.

Sort the steps into three kinds, then order them this way:

1. **Compensatable**: can be undone (reserve stock, create a pending order).
2. **Pivot**: the point of no return (capture payment).
3. **Retriable**: must eventually succeed (send receipt, start shipping).

If a step after the pivot can fail for business reasons, the order is wrong: move that check before the pivot.

| Step | Action | Compensation |
|---|---|---|
| 1 | Create order `PENDING` | Mark `REJECTED` |
| 2 | Reserve stock with 15 min expiry | Release |
| 3 | Authorise card | Void |
| 4 | **Capture (pivot)** | none; later refund is a new process |
| 5 | Confirm order, ship | retry forever, then a person |

### Case: Halo, one result over 32 partitions

[Halo's player statistics (2024 article)](https://newsletter.systemdesign.one/p/saga-design-pattern) (public part). One SQL database no longer held the game's data, so it moved to a partitioned NoSQL store. A game has up to 32 players, each stored in a different partition, and all should see the same result. So one finished match became up to 32 writes with no shared transaction, and a failed partition left some players without their points. They chose a saga; the free part stops before showing how.

What to take from it: **the partition key decided that a saga was needed.** Before building one, look for a layout in which the event is a single write. Store the match once under its own id as the truth, then update each player's totals from it with idempotent, retried steps. For additive statistics nothing needs undoing, so the saga only ever moves forward. Keep compensation for steps that can be *refused*.

## Choreography vs orchestration

| | Choreography | Orchestration |
|---|---|---|
| Control | Each service reacts to events | One component issues commands and holds state |
| Good for | 2–3 steps, stable flow | 4+ steps, branches, timeouts, money |
| Seeing status | Reconstruct from many logs | Query one row |
| Changing order | Edit several services | Edit one |
| Risk | Event cycles, hidden coupling | Business logic drifting into the orchestrator |

Default to orchestration once there are timeouts or more than three participants. Keep domain decisions in the services and only sequencing in the orchestrator.

Common complaints and answers: hard to debug (put a saga id on every message and trace), cyclic dependencies (orchestrate), hard to test (contract-test each participant, test the state machine alone with fakes and injected failures at every step).

> **Source correction.** One source says that missing isolation between participants causes durability problems. Each local commit is durable. What missing isolation causes is anomalies: other work reads or overwrites intermediate state.

## Missing isolation and countermeasures

| Problem | Example | Countermeasure |
|---|---|---|
| Dirty read | Loyalty points granted for an order later rejected | Semantic lock: `PENDING` status that readers respect |
| Lost update | Cancel overwrites a concurrent approval | Reread and compare version before writing |
| Fuzzy read | Price changes between steps | Snapshot the price into the saga |
| Order dependence | Debit before credit | Commutative operations: append ledger entries |
| Costly risk | Large withdrawals | Choose by value: strict path above a limit |

With semantic locks, decide what a second request does when it meets `PENDING`: fail fast (simplest), queue, or wait with a timeout.

## A durable orchestrator

The state change and the next command must commit together, so the orchestrator needs an outbox as well. For a worked case, see the Merpay payment orchestrator in `sd-architecture-microservices`, `collaboration.md`.

```sql
CREATE TABLE saga (
  id uuid PRIMARY KEY, kind text NOT NULL, step int NOT NULL,
  status text NOT NULL CHECK (status IN ('running','compensating','done','failed','stuck')),
  data jsonb NOT NULL, version int NOT NULL DEFAULT 0, wake_at timestamptz);

BEGIN;                                    -- handling the reply to step 2
UPDATE saga SET step = 3, version = version + 1, wake_at = now() + interval '30 s'
 WHERE id = :id AND version = :seen AND step = 2;      -- 0 rows: duplicate, stop
INSERT INTO outbox(aggregate_id, type, payload) VALUES (:id, 'AuthoriseCard', :p);
COMMIT;
```

A timer scans `wake_at` to resend or give up. **A timeout means unknown**: the card may have been authorised. Query the participant by idempotency key, or send a compensation that is safe for work that never happened.

Workflow engines (Temporal, AWS Step Functions, Camunda and similar) supply the state, timers and retries. Use one for more than a couple of sagas. In replay-based engines, workflow code must be deterministic and versioned.

## Compensation rules

- Idempotent and retried until done. A compensation cannot be allowed to "fail"; it ends in a manual queue with an alert.
- **Tolerate arriving first.** Cancel may overtake its request. Record a tombstone for that id so the late request is refused.
- Semantic, not physical: do not restore old values, since others may have written since. Add the reverse entry.
- Run in reverse order unless steps are independent.
- Some acts cannot be undone (email, physical shipment). Put them after the pivot.

## TCC

Try–Confirm–Cancel: each participant offers *try* (reserve with expiry), *confirm*, *cancel*. If every try succeeds, confirm all, otherwise cancel all. It hides intermediate state better than a saga, since reserved is not sold, but every participant must implement three idempotent operations. Two hazards: a cancel for a try that never arrived must succeed as a no-op, and a try arriving after its cancel must be refused. Confirm must not fail for business reasons.

## Transactional outbox

The **dual-write problem**: commit to the database and then publish, and a crash between them loses the event. Publish first, and a rollback leaves a false event. No ordering of the two fixes it.

The [outbox pattern](https://microservices.io/patterns/data/transactional-outbox.html): write the event to a table in the *same transaction* as the state change, and let a relay publish it afterwards.

```sql
CREATE TABLE outbox (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  event_id uuid NOT NULL DEFAULT gen_random_uuid() UNIQUE,
  aggregate_id text NOT NULL, type text NOT NULL, payload jsonb NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now(), sent_at timestamptz);
CREATE INDEX outbox_unsent ON outbox (id) WHERE sent_at IS NULL;
```

Three points from that pattern description (read in December 2026) that are often missed:
- **Document and key-value stores** without multi-item transactions can hold the outbox *inside* the changed item, as a list of pending events that the relay clears. One item write is atomic, so the guarantee is the same.
- **Order must hold across instances.** If T1 then T2 change one aggregate on different servers, E1 must be published before E2. The table alone does not ensure this; see the next section.
- **Its weak spot is people.** Nothing forces a developer to add the insert, and a forgotten event is silent. Put both writes behind one repository method, or raise events from the aggregate and store them in a commit hook. Raw table CDC avoids the problem but exposes your columns.

Do not reach for 2PC between database and broker instead: many brokers do not support it, and it makes every commit depend on both being up.

The relay may publish and crash before recording it, so delivery is **at least once**. Consumers deduplicate on `event_id`, storing it in the same transaction as their effect (the *inbox* pattern). Delivery semantics belong to sd-messaging-events.

## Relay options and ordering

| | Polling | Log-based CDC (e.g. Debezium) |
|---|---|---|
| Delay | Poll interval, 50 ms–1 s | Tens to hundreds of ms |
| Database load | Queries and updates | Low; reads the log |
| Order | Needs care | Commit order |
| Operations | A loop in your app | Connector, slots, offsets |
| Trap | Id gaps | An idle slot retains WAL until the disk fills |

**The id-gap bug.** Identity values are assigned before commit. T1 takes id 10, T2 takes 11 and commits first. A relay that remembers "last id = 11" skips 10 forever. Fixes: select by `sent_at IS NULL` instead of a high-water mark; or read only rows whose transaction is older than every active one, by storing `pg_current_xact_id()` and comparing with `pg_snapshot_xmin(pg_current_snapshot())`; or use CDC.

**Per-entity order**: use `aggregate_id` as the message key, and do not let parallel pollers with `SKIP LOCKED` take events of the same aggregate. Hash aggregates to pollers, or run one active poller. Put a version in the payload so consumers can spot reordering.

**Sizing**: 2,000 events/s at 1 KB with 24 h retention is 172.8 million rows, about 173 GB. Partition by hour or day and drop partitions; mass `DELETE` causes bloat. With CDC you can delete the row right after inserting it, since the log still carries it. For PostgreSQL slots set `max_slot_wal_keep_size` and alert on retained WAL, accepting that an invalidated slot needs a resync.

Alternatives: event sourcing (the log *is* the state), `LISTEN/NOTIFY` as a wake-up hint only, or the broker's own database integration.

## Operating it

Monitor: age of the oldest unsent row (the key signal), relay throughput, slot lag, sagas by status, age of the oldest running saga against its expected duration, compensation rate, manual queue size.

| Symptom | Cause | Fix |
|---|---|---|
| Stock never returns | Compensation lost | Expiring reservations plus a reconciliation job |
| Double charge | Retry with a new key | Key derived from saga id and step |
| Sagas stuck in `running` | Reply lost, no timer | `wake_at` on every wait |
| One bad event blocks the relay | Poison message, strict order | Park that aggregate only, alert |
| Deploy breaks running sagas | Steps renumbered | Version the definition; finish old ones on old code |

Reconcile daily between participants (orders paid versus captures). It catches bugs in the saga itself.
