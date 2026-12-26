# Unique ID generation

> Company details, product limits and defaults here are recalled unless marked as checked. Open the linked post or current docs before relying on a figure.

## Requirements to settle first

Ask these in order; they eliminate most options:
1. **Where is it created?** One database, many shards, clients offline?
2. **Size and type**: must it fit a signed 64-bit integer? Does JavaScript touch it? Numbers above 2^53 − 1 lose precision there, so send 64-bit IDs as strings in JSON.
3. **Order**: none, roughly by time, or strict? Strict global order needs a single sequencer and is rarely a real need.
4. **Secrecy**: may outsiders learn creation time or volume, or guess neighbours?
5. **Rate**: peak per second per generator.
6. **Gaps**: acceptable? For legal invoice numbers they may not be: allocate those in the same transaction as the document, from a locked counter row, and accept serialization.

## Comparison

| Method | Bits | Coordination | Time ordered | Main risk |
|---|---|---|---|---|
| Database auto-increment / sequence | 64 | Every insert, one leader | Roughly | Bottleneck across shards; reveals volume |
| Increment with offset per server | 64 | At setup | No, across servers | Adding servers |
| Segment (hi/lo blocks) | 64 | Once per block | Roughly | Lost blocks leave gaps |
| Redis `INCR` | 64 | Every call or block | Yes, by issue | Duplicates after data loss |
| Snowflake | 64 | Worker ID only | By millisecond | Clock, duplicate worker ID |
| UUIDv4 | 128 | None | No | Index locality |
| UUIDv7 | 128 | None | By millisecond | Reveals creation time |
| ULID / KSUID | 128 / 160 | None | ms / s | Non-standard type |

Default: **UUIDv7**. Choose **Snowflake** when 8 bytes instead of 16 matters (billions of rows, many secondary indexes) or numeric IDs are required. Choose a **plain sequence** while there is one leader. It is the best option there, and needs no apology.

## UUID

- **v4**: 122 random bits. Collision probability for n IDs ≈ n² / 2^123. For a trillion (10^12): 10^24 / 1.06×10^37 ≈ 10^-13. Even odds need about 2.7×10^18. Real duplicates come from bad randomness (cloned VMs, forked processes, home-made generators), so use the OS source and keep the unique constraint.
- **v1**: time and node; leaks the MAC address in classic form and does not sort by bytes. Avoid.
- **v7** (RFC 9562, 2024): 48-bit Unix milliseconds, then version, variant and 74 bits of randomness or counter. Sorts by time as bytes and as text.
- **v5**: hash of a namespace and a name. Deterministic, good for idempotent imports.

Store as 16 bytes (`uuid`, `BINARY(16)`), not a 36-character string. In InnoDB the primary key is repeated in every secondary index: 1 billion rows with 5 secondary indexes, 36 rather than 16 bytes, is 20 × 6 × 10^9 = 120 GB extra before overhead.

Postgres 18 has `uuidv7()` built in; earlier versions need an extension or the application.

## Index locality

Random keys insert into random leaf pages. While the index fits in memory this hardly shows. Beyond it, each insert may read and dirty a different page, Postgres writes more full-page images to the WAL, and pages settle around 70% full instead of about 90%. Insert throughput can then drop several-fold. Time-ordered keys touch only the right edge and stay cached.

The reverse holds in **range-partitioned** distributed databases (Spanner, CockroachDB, HBase, TiDB): ordered keys send all inserts to the last range. There, use random IDs, a hash prefix or bit-reversed sequences. So: ordered IDs for a B-tree on one leader, scattered *leading* bytes for range sharding. With hash sharding the order does not affect placement, and still helps the local index.

## Snowflake

Layout, 64 bits: 1 sign bit (0) · 41 bits milliseconds since a custom epoch · 10 bits worker (sometimes 5 datacenter + 5 machine) · 12 bits sequence.
- 2^41 ms ≈ 69.7 years from the epoch. Choose your launch year.
- 1,024 workers × 4,096 per ms = about 4.1 million IDs/s per worker.

Tested example:
```python
import threading, time

class Snowflake:
    EPOCH_MS = 1_704_067_200_000            # 2024-01-01T00:00:00Z

    def __init__(self, worker, max_backstep_ms=50):
        if not 0 <= worker < 1024:
            raise ValueError("worker must fit in 10 bits")
        self.worker, self.max_back = worker, max_backstep_ms
        self.last, self.seq, self.lock = -1, 0, threading.Lock()

    def _now(self):
        return time.time_ns() // 1_000_000 - self.EPOCH_MS

    def next(self):
        with self.lock:
            now = self._now()
            if self.last - now > self.max_back:
                raise RuntimeError("clock stepped back; refuse and alert")
            now = max(now, self.last)       # small step: keep using the old ms
            if now == self.last:
                self.seq = (self.seq + 1) & 0xFFF
                if self.seq == 0:           # 4,096 used: wait for a new ms
                    while (now := self._now()) <= self.last:
                        time.sleep(0.0001)
            else:
                self.seq = 0
            self.last = now
            return now << 22 | self.worker << 12 | self.seq
```

**Clock steps back.** In-process protection (above) is lost on restart. Persist a high-water mark every few seconds and wait past it at start, run NTP in slew mode, and refuse to issue after a large step.

**Worker IDs.** Two processes with one ID silently produce duplicates. Options: Kubernetes StatefulSet ordinal; a lease in etcd, ZooKeeper or a database row, where the process stops issuing when it cannot renew and an ID is not reused until past the previous holder's last timestamp. Do not derive it from the low bits of an IP or a random number: with 1,024 values and 40 random workers, the chance of a clash is about 1 − e^(−40·39/2048) ≈ 53%.

**Low rate skew.** At under one ID per ms the sequence is always 0, so `id % 2^k` is badly uneven. Hash the ID before sharding, or start the sequence at a random value.

**Embedding the shard.** [Instagram](https://instagram-engineering.com/sharding-ids-at-instagram-1cf5a71e5a5c) used 41 bits of time, 13 of logical shard, 10 of sequence, generated inside Postgres. [Pinterest](https://medium.com/@Pinterest_Engineering/sharding-pinterest-how-we-scaled-our-mysql-fleet-3f341e96ca6f) put shard and type in the ID. Any ID then routes itself with no lookup. Embed the **logical** shard, never the physical, and accept that a row cannot change logical shard without a new ID.

## Database-backed schemes

**Offset per server.** With k servers, server i issues i, i+k, i+2k. Set k larger than you need, since changing it later is delicate. Two such "ticket servers", one odd and one even, give availability without order. The trick is also useful for a short time during a shard split, while the new leader still replicates from the old one: odd values on one, even on the other, and back to normal after the link is cut. Twilio did so with `auto_increment_increment = 2` and offsets 1 and 2 ([2014](https://www.twilio.com/engineering/2014/06/26/how-we-replaced-our-data-pipeline-with-zero-downtime)).

**Segment.** A server reserves a block and serves it from memory:
```sql
UPDATE id_segment SET max_id = max_id + step WHERE biz_tag = 'order' RETURNING max_id, step;
-- serve (max_id - step, max_id]
```
Size a block for about 10 minutes at peak: 5,000/s × 600 s = 3 million. Load the next block in the background when 10-20% of the current is used, so a database outage of several minutes goes unnoticed. A crash wastes the remainder, which is harmless in 64 bits. IDs from two servers interleave, so they are not in time order.

**Sequences.** Values are not returned on rollback, so gaps are normal. `CACHE 100` reduces contention and makes order looser. A 32-bit `serial` ends at 2,147,483,647: at 100 inserts/s that is 248 days. Use `bigint`, and alert at 50% on existing 32-bit columns.

## Redis

`INCRBY seq:order 1000` for a block is fast and simple. The danger is durability. With append-only `everysec`, a crash can lose about 1 s of increments, and asynchronous failover loses the unreplicated ones; Redis then **issues the same IDs again**. Fixes: after any restart or failover add a jump greater than the possible loss; keep the unique constraint; or keep the counter in the database and use the segment method.

## Public identifiers

Sequential IDs let outsiders estimate volume (create two accounts a week apart and subtract) and walk through records. Expose a random token of 128 bits, or an encrypted form of the internal ID. Hashids-like encodings only disguise. An unguessable ID is not access control: check authorization always (`sd-security-identity`).

Prefixes such as `ord_` prevent mixing types and help support staff. Use Crockford base32 or base58 for shorter text: 128 bits is 26 characters in base32, 22 in base58.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Rare duplicate key errors, two specific hosts | Same worker ID | Leases; log the worker on each ID |
| Duplicates after failover | Lost sequence or Redis state | Jump forward at promotion |
| IDs wrong only in the browser | Above 2^53 − 1 | Strings in JSON |
| Inserts slow as table grows, high read I/O | Random primary key | v7, or an internal bigint key |
| One range hot | Ordered key with range sharding | Scatter the prefix |
| Pagination misses rows | ID order is not commit order | Read up to a safe delay behind now, or use log positions |

The last one matters: a transaction holding an earlier ID can commit after a later one is visible, so "give me everything after ID X" loses rows. This applies to sequences, Snowflake and v7 alike.

## What to monitor

Clock offset per host, refused or waited generations, sequence exhaustion per ms, worker lease renewals and duplicates, segment blocks left in minutes, percentage of the type's range used, unique violations on ID columns.

**Source corrections.** UUIDs being unordered applies to v4, not v7. And auto-increment does not need a separate network call for the ID: it comes back with the insert (`RETURNING`), so its real limits are the single leader and disclosure.
