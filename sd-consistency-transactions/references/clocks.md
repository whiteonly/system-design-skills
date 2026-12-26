# Clocks, time and leap seconds

Contents: Two kinds of clock · How far apart clocks are · Time scales · Leap seconds and smearing · Logical and hybrid clocks · TrueTime and commit wait · Rules and failure cases

## Two kinds of clock

- **Wall clock** (`CLOCK_REALTIME`, `Date.now()`): tells the date; can jump either way when NTP or an operator steps it.
- **Monotonic clock** (`CLOCK_MONOTONIC`, `System.nanoTime()`, Go's `time.Since`): only moves forward; meaningful only within one boot of one machine.

Measure durations, timeouts and lease lifetimes with the monotonic clock. Use the wall clock to show time to people and to stamp records, not to decide order between machines. `CLOCK_MONOTONIC` on Linux stops during suspend; use `CLOCK_BOOTTIME` when suspended time must count, for example for leases on laptops or migrated VMs.

## How far apart clocks are

Quartz drifts by tens of ppm. At 50 ppm a free-running clock moves 0.00005 × 86,400 = 4.3 s per day; at 200 ppm, 17.3 s per day.

NTP estimates offset from four timestamps (client send t0, server receive t1, server send t2, client receive t3):

```
offset = ((t1 - t0) + (t2 - t3)) / 2
delay  = (t3 - t0) - (t2 - t1)
error  <= delay / 2        # reached when the path is fully asymmetric
```

Rough expectations: public internet NTP, milliseconds to tens of ms; a good data centre, under a millisecond; PTP with hardware timestamps, microseconds or better. A VM pause or a dead daemon breaks all of these, so alert on the measured offset (`chronyc tracking`: last offset, root dispersion).

## Time scales

| Scale | Leap seconds | Relation to UTC (Dec 2026) |
|---|---|---|
| TAI | No | UTC + 37 s |
| GPS time | No | UTC + 18 s |
| UTC | Yes | Civil reference |
| GMT | Loosely used as UTC; also a time zone | – |
| Unix time | Pretends each day has 86,400 s | Seconds since 1970-01-01, leap seconds not counted |
| TrueTime | Google API that returns an interval | Smeared, with bounded uncertainty |

Storing: use UTC instants for things that happened. For future local events (a 09:00 meeting) store local time plus the IANA zone, because the zone's rules can change.

## Leap seconds and smearing

UTC adds a second when Earth's rotation lags, giving 23:59:60. Unix time cannot represent it, so a naive clock repeats a second and time appears to run backwards. Consequences seen in practice: negative durations, the 2012 Linux timer bug that spun CPUs, and Cloudflare's DNS fault at the start of 2017 from a computed negative time difference.

**Smearing** hides the step by running clocks slightly slow. A linear 24-hour smear, noon to noon UTC, changes the rate by 1/86,400 ≈ 11.6 ppm. Midway, a smeared clock is 0.5 s from an unsmeared one, so **never mix smeared and unsmeared time sources** in one fleet.

Why large companies want them gone: they are irregular, announced only about six months ahead, and exercise rarely tested code everywhere at once. A *negative* leap second has never been tried.

Status, checked December 2026: the last one was at the end of 2016, and IERS Bulletin C 72 says none at the end of December 2026. In 2022 the CGPM resolved to raise the permitted UT1–UTC difference by 2035, which would in effect end the practice. Check the current Bulletin C before relying on this. Background: [why large companies avoid leap seconds](https://github.com/ByteByteGoHq/system-design-101/blob/main/data/guides/do-you-know-why-meta-google-and-amazon-all-stop-using-leap-seconds.md).

## Logical and hybrid clocks

**Lamport**: on a local event `L += 1`; on receive `L = max(L, received) + 1`. If a happened before b then L(a) < L(b); the reverse does not hold.

**Vector clocks** also detect concurrency, at O(participants) size. See `conflict-resolution-crdts.md`.

**Hybrid logical clocks (HLC)** combine physical time l with a counter c. They stay close to wall time, fit in 64 bits, and respect causality:

```
send:    l' = l;  l = max(l', pt);         c = c+1 if l == l' else 0
receive: l' = l;  l = max(l', m.l, pt)
         c = max(c, m.c)+1 if l == l' == m.l
             c+1            if l == l'
             m.c+1          if l == m.l
             0              otherwise
```

Reject messages whose `m.l` is ahead of local time by more than the allowed offset, or one bad clock drags the whole cluster forward. CockroachDB and YugabyteDB use HLCs. CockroachDB assumes a maximum offset (500 ms default in many versions; check yours). When a read meets a value inside its uncertainty window it may have to move its timestamp forward and restart, and a node that sees excessive offset shuts itself down.

## TrueTime and commit wait

`TT.now()` returns `[earliest, latest]`, guaranteed to contain true time. Spanner picks commit timestamp `s ≥ TT.now().latest`, then waits until `TT.now().earliest > s` before releasing locks. Any transaction that starts afterwards therefore gets a larger timestamp, which gives external consistency across the world.

With uncertainty ε = 4 ms the wait is about 2ε = 8 ms, overlapped with Paxos replication. For writes to one hot row that alone caps throughput near 1 / 0.008 = 125 per second. Less uncertainty means more throughput, which is why the hardware clocks matter.

Without a tight bound, the alternatives are uncertainty restarts (CockroachDB) or one central timestamp service (Percolator, TiDB), which costs a round trip and is a component to keep highly available.

## Rules and failure cases

| Symptom | Cause | Fix |
|---|---|---|
| Negative or huge latency | Wall clock used for durations | Monotonic clock |
| Updates lost on one node | LWW with a slow clock | CAS or HLC; alert on offset |
| Tokens rejected as "not yet valid" | Skew between issuer and verifier | Small leeway (30–60 s), fix sync |
| Two lease holders | Holder paused, or clock-rate difference | Fencing tokens, `distributed-locks.md` |
| Cron ran twice or not at all | DST change or clock step | Schedule in UTC; key runs by scheduled time |
| Event order differs across services | Sorting by timestamp | Per-entity sequence number |

Lease rule: the holder counts from **before** it sent the request, the grantor from when it granted, and the holder stops early by a margin for rate drift. With a 10 s lease, 200 ppm of relative drift is only 2 ms. Process pauses are the real danger, and no margin covers them.

Deeper: Lamport 1978; Kulkarni et al. 2014 (HLC); Corbett et al. 2012 (Spanner); RFC 5905 (NTP); IERS Bulletin C.
