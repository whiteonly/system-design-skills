# Delivery semantics, ordering and deduplication

## Delivery semantics

There are three separate hops: producer to broker, storage in the broker, and broker to consumer's side effect. The end-to-end guarantee is the weakest of them.

The consumer's guarantee comes from one ordering decision:

| Order of operations | A crash in between gives | Name |
|---|---|---|
| Acknowledge, then process | Lost message | At most once |
| Process, then acknowledge | Repeated message | At least once |
| Process and acknowledge atomically | Neither | Effectively once |

**Why exactly-once delivery is impossible in general.** The sender cannot distinguish "message lost" from "acknowledgement lost". It must either resend (risk a duplicate) or not (risk a loss). What is achievable is an exactly-once *effect*: duplicates arrive, but the state changes once.

Choose by consequence:

- **At most once**: high-rate metrics, live positions, typing indicators. A later value replaces a lost one.
- **At least once with an idempotent consumer**: the default for almost everything, payments included.
- **Transactional (effectively once)**: stream processing where input, state and output are in one transactional system.

Source correction: two claims in the sources are misleading. FIFO queues do not deliver exactly once to your side effect; they remove duplicate *sends* in a window. AWS's own [pub/sub overview](https://aws.amazon.com/pub-sub-messaging/) presents FIFO with exactly-once delivery as the way to avoid duplicate processing, which holds only if the consumer never dies between its work and the delete. And exactly-once is not the answer when a third party lacks idempotency. In that case no broker setting helps: record the intent before calling, query the third party's state after a timeout, and reconcile.

## Getting an exactly-once effect

Ordered by preference:

1. **Naturally idempotent writes.** `SET status='paid'`, an upsert by business key, or writing a file to a deterministic path. Avoid `balance = balance + 10`.
2. **Dedup record in the same transaction** as the effect (an inbox table):

```sql
BEGIN;
INSERT INTO processed(consumer, message_id) VALUES ('billing', $1)
  ON CONFLICT DO NOTHING;
-- if 0 rows inserted: COMMIT and acknowledge, nothing else to do
UPDATE accounts SET balance = balance + $2 WHERE id = $3;
COMMIT;   -- then acknowledge the broker
```

3. **Offset stored with the data.** Write results and the source offset in one database transaction, and seek to that offset on start. No per-message table is needed.
4. **Version check.** `UPDATE ... WHERE version < $event_version` ignores duplicates and stale events together.
5. **Broker transactions**, for broker-to-broker work only.
6. **Two-phase sink**, as in Flink. See `batch-and-stream-processing.md`.

Checking Redis for the ID, doing the work, then setting the ID is *not* safe. A crash between the steps, or two consumers racing, breaks it. Setting the ID first loses the message if the work then fails. Use it only as a cheap filter in front of a safe method.

For external calls such as email or payment, pass a stable idempotency key derived from the message ID. If the provider has none, you must choose between possibly twice and possibly never, so say which. The theory, key design and response replay are in `sd-reliability`; a payment case is [Airbnb's](https://medium.com/airbnb-engineering/avoiding-double-payments-in-a-distributed-payments-system-2981f6b070bb).

## Where duplicates come from

| Source | Same broker message ID? | Handled by idempotent producer? |
|---|---|---|
| Client library retry | Yes | Yes |
| Application calls publish twice | No | No |
| Outbox relay restarts | No | No |
| Consumer dies before ack, or a rebalance | Yes | No |
| Visibility timeout shorter than processing | Yes | No |
| Dead-letter replay or offset reset | Depends | No |
| User double-click | No | No |

So deduplicate on an ID made by the *business operation* and carried in the payload. A broker message ID or offset catches only part of the table.

## Stream deduplication at scale

The question is how many keys to remember, and for how long. Keep the window longer than the longest retry path: broker retries, consumer outage and dead-letter replay. State what happens beyond it.

For 1 billion IDs in the window:

| Method | Memory | Error |
|---|---|---|
| 16-byte IDs, raw | 16 GB | None |
| Redis keys, about 100 B each with overhead | About 100 GB | None while keys are kept |
| Bloom filter at 0.01% false positives (19.2 bits per key) | 2.4 GB | 0.01% of *new* events wrongly dropped |
| RocksDB on local disk with Bloom filters | Small RAM, about 20-50 GB disk | None |

A Bloom filter has no false negatives, so "not seen" is certain and "seen" must be confirmed. The standard design is a Bloom filter in front of an exact store: most events are new and skip the disk. Plain Bloom filters cannot forget, so rotate one per time bucket.

Architecture:
- **Partition by dedup key**, so each key is checked by one worker with local state. A shared remote store adds a network round trip per event.
- Recover state from a changelog or by re-reading the output topic. The Segment case below does the second.
- Changing the partition count moves keys away from their state. Plan it as a migration.
- Alternatively, accept duplicates in the raw layer and remove them at read or merge time (`ROW_NUMBER() OVER (PARTITION BY event_id ORDER BY ingested_at) = 1`, or a merge by key). This is cheaper when consumers are analytic. See [Mixpanel](https://medium.com/mixpaneleng/petabyte-scale-data-deduplication-mixpanel-engineering-e808c70c99f8) and [Tapjoy](http://eng.tapjoy.com/blog-list/real-time-deduping-at-scale).

**Case: Segment** ([2017](https://segment.com/blog/exactly-once-delivery/)): 0.6% of events arrived again within four weeks. A typical cause is a mobile client that misses the response and resends. Input is partitioned by a message ID made on the client. Each worker keeps seen IDs in an embedded RocksDB: 60 billion keys in 1.5 TB, about 25 bytes each. Bloom filters answer most lookups for new IDs without a disk read. It replaced Memcached, where memory cost too much.
- *Crash safety*: the output topic is the truth. After a restart the worker re-reads the end of it and adds any IDs missing from RocksDB, which closes the gap between "published" and "remembered".
- *Eviction by size, not by time*: the disk cannot fill, but the window shrinks during a traffic spike. They page if it falls under 24 hours.
- *Does not transfer* when the sender creates a new ID per attempt: then nothing matches.

Do not confuse this with *storage* deduplication, which stores identical blocks or files once by content hash. [Mail.Ru's case](https://medium.com/@andrewsumin/efficient-storage-how-we-went-down-from-50-pb-to-32-pb-99f9c61bf6b4) is storage work; see `sd-storage`.

Monitor the duplicate rate per source. A jump usually reveals a retry bug upstream, and a fall to zero often means the dedup key is broken.

## Ordering

Global order needs one writer, one partition and one consumer, so its throughput is one thread. Almost no business rule needs it. Ask "order between which messages?" The answer is usually per entity: account, order, document.

**Requirements for per-key order, all necessary:**

1. The producer sends a key's events in the right order. Two service instances handling the same entity can publish in the opposite order to their commits.
2. Retries do not reorder: idempotent producer on.
3. A key always maps to the same partition: the partition count is fixed, and all producers use the same partitioner. Different client libraries may hash differently (librdkafka's default is CRC32 based, Java's is murmur2).
4. One consumer handles the key at a time, including inside a thread pool: route by `hash(key) % workers`.
5. Failed messages do not get overtaken by later ones for the same key.

Requirement 5 conflicts with retry topics. Options are listed in `failure-handling.md`.

**Better than relying on arrival order:** put a per-entity version in each event, and let consumers defend themselves:

- *Last write wins by version*: ignore anything older. Right for state-carrying events. The usual advice, that after version 5 a late version 4 can be dropped ([pub/sub lesson, 2026](https://algomaster.io/learn/system-design/pub-sub)), holds only there. If 4 says "address changed" and 5 says "item added", dropping 4 loses the address. For such partial events use the next option.
- *Gap detection*: got 7 after 5, so hold 7, fetch the current state, or wait briefly.
- *Commutative operations*: counters and sets do not care.

Do not order by wall-clock timestamps from several machines. Clock skew of milliseconds is normal.

**Per-key parallelism within a partition.** Track completion per offset and commit only the highest contiguous one. If offsets 10, 12 and 13 are done and 11 is running, commit through 10. After a crash 12 and 13 repeat, so consumers must still be idempotent. The Confluent Parallel Consumer library implements this.

| Need | Choice |
|---|---|
| No order, uneven work | Queue, or Kafka share group |
| Order per key, high rate | Kafka keyed partitions |
| Order per key, many consumers, managed | SQS FIFO with message groups; Pulsar `Key_Shared` |
| Non-parallel work per key plus priority | Specialised queue; see [Netflix Timestone](https://netflixtechblog.com/timestone-netflixs-high-throughput-low-latency-priority-queueing-system-with-built-in-support-1abf249ba95f) |

## Testing the guarantees

- Kill consumers at random between the side effect and the ack, then compare totals.
- Deliver every message twice in the staging environment.
- Shuffle events across keys and delay some within a key.
- Reconcile continuously in production: counts and sums per window between source and sink.
