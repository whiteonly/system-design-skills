# Conflict resolution and CRDTs

Contents: Detecting concurrency · Choosing a resolution policy · Last writer wins, honestly · CRDTs · Invariants that merging cannot keep · Operating it

## Detecting concurrency

Two updates conflict when neither had seen the other. Wall clocks cannot tell you that; causal metadata can.

- **Version vector**: a counter per replica. `a ≤ b` if every entry of a is ≤ b's. If neither dominates, the updates are concurrent.
  - `{A:2,B:1}` vs `{A:2,B:2}`: the second supersedes.
  - `{A:3,B:1}` vs `{A:2,B:2}`: concurrent; keep both (siblings) or merge.
- **Size**: index by replica, not client, or the vector grows without bound. **Dotted version vectors** avoid the false siblings that per-server vectors create when many clients write through one server.
- **Lamport clock**: gives a total order consistent with causality, but cannot tell you whether two events were concurrent. See `clocks.md`.
- **Single-item CAS** (`version = 7`): turns a conflict into a rejected write. If one authority owns the item, this is simplest and needs no merge.

## Choosing a resolution policy

| Policy | Use when | Cost |
|---|---|---|
| Avoid: route all writes for a key to one home | Users have a natural home region | Re-homing must be fenced |
| Reject (CAS / 409) | A human or caller can retry | Needs one authority reachable |
| Last writer wins | Whole value is replaced; losing an update is acceptable | Silent loss |
| Field-level merge | Edits touch different fields | Cross-field invariants can break |
| CRDT | Data is a counter, set, map or text | Metadata, tombstones, limited invariants |
| Keep siblings, app merges | Domain has a real merge rule | Every reader must handle siblings |
| Ask the user | Documents, rare conflicts | UX work |

Prefer them in that order until one fits. Most multi-region designs need only home-region routing plus CAS.

If you keep siblings, put one merge function per data type in the service that owns the data, not in each client, and test it like any other business rule ([Fritz, 2014](https://blog.andyet.com/2014/10/01/right-database)). Its result may be one sibling, a union, or a new object. Amazon's cart is the known example: during a partition both sides take writes, and the cart application helps merge them after healing ([Vogels, 2008](https://www.allthingsdistributed.com/2008/12/eventually_consistent.html)).

## Last writer wins, honestly

LWW converges because it takes a maximum over (timestamp, tiebreaker). It is deterministic, and it discards acknowledged writes.

- With 200 ms of skew, a node that is behind loses every race it enters in that window, even when its write really came later.
- LWW on a whole document turns two edits of *different* fields into a lost update. Per-field LWW narrows this.
- A client clock set to 2035 pins a value for years. Reject timestamps too far ahead of server time.
- Hybrid logical clocks remove the case where a causally later write loses; concurrent writes still lose one.

Good for: presence, last seen, cached profile copies, immutable values under unique keys. Bad for: balances, sets, counters, anything audited.

## CRDTs

A state-based CRDT is a join semilattice: `merge` is commutative, associative and idempotent, and updates only move upward. Replicas that received the same updates are then in the same state, whatever the order or duplication. That property is **strong eventual consistency**. Op-based CRDTs send operations and need causal, exactly-once *effect* delivery. Delta CRDTs ship small state fragments and keep idempotence.

| Type | State | Merge | Note |
|---|---|---|---|
| G-Counter | count per replica | per-replica max; value = sum | Only grows |
| PN-Counter | two G-Counters | merge each | Can go negative |
| LWW-Register | (value, ts, replica) | max | Same losses as LWW |
| MV-Register | values + vectors | keep non-dominated | App resolves |
| OR-Set | elements with unique add tags | union; remove deletes only observed tags | Concurrent add beats remove |
| RGA / YATA / Fugue-style | sequence with ids | order by ids | Text; watch interleaving |

```python
class PNCounter:
    def __init__(self, me): self.me, self.p, self.n = me, {}, {}
    def add(self, k):
        side = self.p if k >= 0 else self.n
        side[self.me] = side.get(self.me, 0) + abs(k)
    def value(self): return sum(self.p.values()) - sum(self.n.values())
    def merge(self, o):
        for mine, theirs in ((self.p, o.p), (self.n, o.n)):
            for r, v in theirs.items(): mine[r] = max(mine.get(r, 0), v)
```

Example: A holds `{A:5,B:2}`, B holds `{A:3,B:4}`. Merge gives `{A:5,B:4}` = 9. Summing the two views (7 + 7 = 14) would double count, and so does treating "increment" messages as retryable without ids.

A replica restored from an old backup must take a **new replica id**. Reusing the old one reissues counts that others have already seen, and `max` swallows them.

In products: Redis Enterprise Active-Active, Riak data types, Automerge and Yjs. Cassandra counters are *not* idempotent: a retried timed-out increment can count twice.

## Invariants that merging cannot keep

Convergence is not correctness. Two replicas each remove 60 from a balance of 100, both valid locally; the merge converges to −20.

- **Safe without coordination** (invariant-confluent): grow-only sets, unique ids made from replica-prefixed values, counters with no bound, foreign-key inserts without deletes.
- **Needs coordination**: uniqueness of a chosen value, bounds such as `balance >= 0`, exactly one leader, gapless sequence numbers.
- **Escrow / bounded counter**: split the slack into per-replica rights. Each spends its own rights locally and transfers rights when low.
- **Accept and compensate**: overbook, then apologise. Valid when the business already has that process.

The CALM theorem states the boundary: a program has a consistent coordination-free implementation if and only if it is monotonic.

## Operating it

- **Tombstones** accumulate. Collect them only once every replica is known to have seen them; a device offline for a year blocks that. Set a maximum offline age, then force a full resync.
- **Sibling explosion**: writes without the read context create endless siblings. Alert on siblings per key and object size.
- **Merge bugs** replicate everywhere. Property-test commutativity, associativity and idempotence with random op sequences.
- **Schema changes**: old and new versions must merge identically, so version the merge function.
- Monitor conflict rate per type, merge latency, metadata-to-data ratio, tombstone count, and a cross-replica checksum of quiesced keys.

Deeper: Shapiro et al. 2011 (CRDTs), "Coordination Avoidance in Database Systems" (Bailis 2014), Hellerstein & Alvaro on CALM, and [Life Beyond Distributed Transactions](https://queue.acm.org/detail.cfm?id=3025012) for designing around entities that are updated independently.
