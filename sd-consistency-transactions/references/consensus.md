# Consensus: Paxos, Raft and running a quorum

Contents: What consensus gives you · Limits · Paxos · Raft · Subtle points · Linearizable reads · Membership changes · Sizing and tuning etcd · Failure modes · Variants · Offering consensus as a shared service

## What consensus gives you

Nodes agree on one value (safety: no two decide differently; the value was proposed) and eventually decide (liveness). Repeated for each slot of a log it yields **state machine replication**: the same commands in the same order on deterministic machines give the same state.

These problems are equivalent to it: linearizable compare-and-set, total order broadcast, leader election with safety, distributed locks, unique constraints, atomic commit that does not block.

Do not write your own. Use etcd, ZooKeeper, Consul or a database that embeds it. Keep the consensus store for *small, slow-changing coordination data* and let it protect a faster data path.

## Limits

- **FLP** (1985): with asynchronous messages and one possible crash, no deterministic algorithm always terminates. Real systems keep safety always and get liveness from timeouts and randomness when the network behaves.
- **2f+1 nodes** tolerate f crashes. Byzantine faults need 3f+1 and different protocols (PBFT, HotStuff, Tendermint).
- Every commit costs at least a majority round trip and a durable write.
- Consensus does not scale writes: more members make it slower. Scale by running many groups (one per shard).

**Byzantine agreement in short.** Needed when members may lie, not just stop: several organisations without a trusted operator. Inside one company, crash tolerance is normally enough. PBFT, recalled from the protocol rather than taken from the article below:
- n = 3f + 1 members, quorums of 2f + 1. Four members tolerate one liar, seven tolerate two.
- *Pre-prepare*: the primary proposes an order. *Prepare*: members tell each other what they received, so a primary that sent different proposals is caught. *Commit*: they confirm that a quorum prepared, so the order survives a change of primary.
- Prepare and commit are all-to-all, so messages grow with n². Groups stay small.
- The client accepts a result after f + 1 equal replies, because one of them must be honest.

> Source corrections, to a 2023 [overview of consensus](https://medium.com/@sourabhatta1819/consensus-in-distributed-system-ac79f8ba2b8c): its step list goes from the primary's broadcast straight to execution and leaves out the prepare and commit exchange, which is what makes the order safe. It asks for equal replies from two thirds of the nodes; f + 1 is enough. It lists Paxos and Raft beside PBFT without saying that they tolerate crashes only. And it calls crashes easy, since a dead node can be ignored. A dead node looks the same as a slow one, which is why FLP applies and why quorums are needed.

## Paxos

Single decree, with proposers and acceptors:

1. **Prepare(n)**: a proposer picks a unique number n. An acceptor that has not promised higher replies with a promise to ignore lower numbers, plus the highest-numbered proposal it already accepted, if any.
2. **Accept(n, v)**: with a majority of promises, the proposer must use the value of the highest-numbered accepted proposal reported, or its own if none. Acceptors accept unless they have promised a higher number.
3. A value accepted by a majority is chosen.

Why it is safe: any later majority intersects the one that chose v, so a later proposer learns v and is forced to repeat it.

Example: A1 and A2 accepted (1, X), so X is chosen. Proposer Q prepares 2 with A2 and A3. A2 reports (1, X), so Q proposes (2, X). Q cannot install Y.

Two proposers can outbid each other forever (duelling proposers); randomised backoff or a stable leader fixes it. **Multi-Paxos** keeps one leader and skips phase 1 for later slots, so the steady state is one round trip.

**Points that confuse people**, worked through in [Understanding consensus](http://ifeanyi.co/posts/understanding-consensus/), which builds Paxos up from an auction by post with several auctioneers (good for teaching):
- *What fails without phase 1.* If acceptors simply take the highest number seen, one majority accepts (1, X) and later another accepts (2, Y). Both proposers believe they won. Phase 1 makes the second one learn X first.
- *Agreement is on the value, not on the proposer.* Several proposals may be chosen in one round, all carrying the same value. "Whose number won" has no meaning.
- *Prepare carries only the number.* The value is settled after the promises come back, because the proposer may have to give up its own.
- *The two majorities may differ.* Any majority can answer phase 2; overlap does the rest.
- *Refusals are optional.* Correctness allows an acceptor to stay silent, but then the proposer waits for a timeout. Real systems send a refusal with the higher number.
- *Someone must notice the choice.* Learners count acceptances, or the proposer announces it. An acceptor alone does not know that a value was chosen.

> **Source correction.** The article leaves out two conditions. Acceptors must write promises and acceptances to disk before replying; one that forgets after a restart can break agreement (the article assumes failed machines never return). And the impossibility result covers *deterministic* algorithms, which is why its random backoff helps.

## Raft

[Raft](https://raft.github.io/) solves the same problem as Multi-Paxos with a structure designed to be understood: strong leader, contiguous log.

**State.** Persistent before replying: `currentTerm`, `votedFor`, `log[]`. Volatile: `commitIndex`, `lastApplied`; on the leader, `nextIndex[]`, `matchIndex[]`.

**Election.** A follower that hears nothing for a randomised timeout increments its term, votes for itself and asks for votes. A node grants one vote per term, only to a candidate whose log is at least as up to date (higher last term, or same term and longer). A majority wins. Randomised timeouts make split votes rare.

**Replication.** `AppendEntries` carries the previous entry's index and term. A follower that does not match refuses, the leader backs up, and conflicting follower entries are overwritten. Once an entry is on a majority the leader advances `commitIndex` and applies it.

**Invariants.** One leader per term at most; logs with the same (index, term) are identical up to there; a committed entry appears in every later leader's log.

## Subtle points

- **Commit only entries from the current term by counting.** An old-term entry on a majority can still be overwritten. The leader commits an entry of its own term (a no-op at the start), which commits everything before it.
- **Forced writes are part of safety.** A node that votes or acks, then loses that on power failure, can cause two leaders in a term or lose committed data. Disks that lie about flush break Raft.
- **Pre-vote**: a node back from a partition asks whether it *could* win before raising its term, so it does not depose a healthy leader.
- **Check-quorum**: a leader that has not heard from a majority for an election timeout steps down.
- **Client retries**: a command may commit although the client saw a timeout. Attach client id and sequence number, and deduplicate inside the state machine.
- **Determinism**: no clocks, random numbers or map iteration order in `apply`. Let the leader choose values and log them.
- **Snapshots** truncate the log. A follower too far behind needs a full transfer, which can saturate the link and make it fall behind again.

## Linearizable reads

A leader may have been replaced without knowing it, so reading its memory is unsafe. Options:

| Method | Cost | Assumes |
|---|---|---|
| Put the read through the log | Full commit | Nothing |
| ReadIndex: note commitIndex, confirm leadership with one heartbeat round, wait for apply | 1 RTT, batched | Nothing |
| Lease read: serve locally while the lease holds | 0 RTT | Bounded clock-rate drift |
| Follower read via the leader's ReadIndex | 1 RTT | Nothing |
| Stale read | 0 RTT | Caller accepts old data |

etcd reads are linearizable by default; `--consistency=s` gives serializable, possibly stale ones. ZooKeeper reads are served by the connected server and may be stale; call `sync()` first for freshness.

## Membership changes

Switching every node's configuration at once can create two disjoint majorities. Use **joint consensus** (decisions need majorities of both old and new) or add/remove **one node at a time**, after the leader has committed an entry in its term.

Practice: replace a dead member by *removing* it first, then adding the new one as a **learner** (non-voting) that catches up before promotion. Adding first to a 3-node cluster with one dead makes 4 members needing 3, with exactly 3 alive and one of those empty.

## Sizing and tuning etcd

| Nodes | Majority | Tolerates |
|---|---|---|
| 3 | 2 | 1 |
| 5 | 3 | 2 |
| 7 | 4 | 3, with slower writes |

Use 3 normally and 5 when you want to survive a failure during maintenance. Spread across three zones.

Defaults (etcd 3.6 tuning guide): heartbeat 100 ms, election timeout 1000 ms. Set heartbeat near the member RTT (0.5–1.5×) and election timeout at least 10× the RTT; same values on all members. With 65 ms RTT, 100 ms and 1000 ms are fine.

Failover time ≈ election timeout + vote round + client discovery: about 1–3 s by default.

Rules of thumb: dedicated SSD; WAL fsync p99 under 10 ms; backend commit p99 under 25 ms; database quota 2 GB by default and 8 GB suggested maximum; values well under the 1.5 MB request limit; compact and defragment on schedule, one member at a time. Upper bound without batching: 1 ms RTT + 2 ms fsync gives about 333 sequential commits/s, while batching reaches thousands or more.

Metrics: `etcd_server_leader_changes_seen_total`, `etcd_disk_wal_fsync_duration_seconds`, `etcd_disk_backend_commit_duration_seconds`, `etcd_server_proposals_failed_total`, `etcd_server_proposals_pending`, `etcd_mvcc_db_total_size_in_bytes`.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Leader changes every few minutes | Slow disk, noisy neighbour, CPU starvation | Isolate the disk before raising timeouts |
| All writes fail with NOSPACE | etcd quota reached | Compact, defrag, clear the alarm; find the key churn |
| Majority lost for good | Too many in one failure domain | Restore a snapshot into a new cluster; acknowledged writes after it are lost |
| Leader healthy but useless | Gray failure: heartbeats fine, disk hung | Leader self-check that steps down |
| Thundering reconnects after failover | Every client re-watches at once | Jittered backoff, watch from a revision |
| Two leaders seen | The old one has not noticed yet | Expected; terms and fencing make it harmless |

## Variants

ZAB (ZooKeeper; primary-order broadcast) · Viewstamped Replication · **EPaxos** (leaderless, fast when commands do not conflict; subtle to implement) · **Flexible Paxos** (`quorums.md`) · **Multi-Raft** (one group per shard, with heartbeats coalesced) · KRaft (Kafka's own metadata quorum, replacing ZooKeeper) · witnesses (vote and log, no full data).

## Offering consensus as a shared service

Google's Chubby (paper 2006, read through [Adrian Colyer's 2015 summary](https://blog.acolyer.org/2015/02/13/the-chubby-lock-service-for-loosely-coupled-distributed-systems)) is the model for ZooKeeper and later stores: usually five replicas electing a master by Paxos, a small file-like tree, and tens of thousands of client processes per cell. What it teaches still applies to a shared etcd or ZooKeeper:

- **Why a service and not a library.** Locks are easy to add to existing programs, and a client makes progress even when only one of *its own* replicas is alive, because the majority lives in the service.
- **It will be used for something else.** Chubby's main use became naming. With DNS and a 60 s TTL, a job of 3,000 processes that all talk to each other needs 3,000 × 3,000 / 60 = 150,000 lookups/s. Cached entries that are invalidated on change need only the session's keep-alives.
- **Invalidate, do not push values.** A client that read a file once would otherwise receive its updates for ever.
- **Expect abuse by accident.** Clients looped on missing files and polled by reopening. Reviews and growing delays helped little; making the repeated call cheap worked better. Plan quotas per tenant.
- **Clients assume it never fails.** One system of hundreds of machines started recovery taking tens of minutes whenever Chubby elected a new master, turning a blip into an outage. Test every dependent with a forced leader change.
- **Failover code is the least exercised and had the most interesting bugs.** Chubby gives clients a grace period after losing the master, so sessions survive an election longer than their lease.

Also: [ZooKeeper at Twitter](https://blog.twitter.com/engineering/en_us/topics/infrastructure/2018/zookeeper-at-twitter.html) (not opened).

Deeper: Ongaro's Raft dissertation (2014) for membership, reads and compaction; Lamport 2001, "Paxos Made Simple"; Chandra 2007, "Paxos Made Live"; Howard & Mortier 2020 comparing Paxos and Raft; the `etcd-io/raft` source; the Raft TLA+ spec.
