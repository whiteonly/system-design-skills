# Stock exchange and matching engine design

Contents: requirements, components, order life, sequencer and determinism, matching engine, order types, low-latency techniques, thread hand-off and ring buffers, market data, high availability, risk and settlement, broker side, sizing, failure modes, monitoring, going deeper.

System design only, not trading advice.

## Exchange requirements

Functional: place, cancel, replace orders; match by price then time; publish market data; report executions; pre-trade risk. Non-functional: **fairness** (same rules and same view for all), **determinism** (same input, same output), low and *stable* latency (p99.9 matters more than the mean), no lost or invented trades, availability during trading hours.

Clarify first: a real exchange (microseconds, members connect directly), a crypto venue (24x7, custody and balances inside, usually milliseconds), or a broker (no matching: routes orders to venues). They are different systems.

One three-part newsletter series on exchange design mixes them: a gateway with wallets and retail WebSockets is a crypto venue, while FIX, ITCH and co-location belong to an equity exchange. Its public parts are used below: [part 1](https://newsletter.systemdesign.one/p/stock-exchange-system-design), [part 2](https://newsletter.systemdesign.one/p/disruptor-pattern), [part 3](https://newsletter.systemdesign.one/p/system-design-stock-exchange) (November-December 2025).

## Exchange components

```
members -> gateway (session, auth, validate, throttle, normalise)
        -> order manager / risk (positions, limits, reserved funds)
        -> SEQUENCER (total order, durable, replicated)
        -> matching engine (per symbol group) -> SEQUENCER (executions)
              |-> execution reports -> order manager -> gateway -> members
              |-> market data publisher -> feeds, candles
              |-> drop copy, surveillance, clearing, reporting
```

### Order life on the critical path

1. Client sends an order to its broker, the broker to the exchange gateway (FIX, or a binary protocol such as OUCH).
2. Gateway authenticates, checks format, tick size and message rate, maps symbol text to an integer.
3. Order manager applies risk: price collar, maximum size, position and credit limits. Where the venue holds funds (crypto) it also reserves them; on an equity exchange, cash checks belong to the broker and clearing member.
4. Sequencer stamps and persists the event.
5. Matching engine applies it and emits executions, one for each side of a trade, also sequenced.
6. Reports return along the same path.

Everything else (candles, reporting, surveillance, clearing files) reads the event stream off the critical path.

## Sequencer and deterministic replay

The sequencer turns concurrent input into one numbered log. The engine is then a pure function `state(n) = apply(state(n-1), event n)`. Benefits: recovery by replay, hot standby running the same log, exact reproduction of any incident, gap detection by consumers.

Determinism rules: no wall clock in the engine (time arrives *inside* events), no random numbers, no iteration over unordered maps, integer prices in ticks, no floating point, single thread, configuration changes and timers also arrive as events, same binary version on replay or versioned behaviour switches.

**One sequence per book, not per message type.** Part 1 gives new orders, cancels and trades separate queues, each with its own numbers. For *input* that breaks the design: with "sell 100" as number 57 in one stream and "cancel" as number 12 in another, nothing says which came first, and two replays can disagree on whether a trade happened. Everything that changes a book (new, cancel, replace, halt, timer) needs one order. Separate numbering is fine for independent *outputs*, such as public trades and private reports, if each output also carries the input sequence that caused it.

A sequence number is not itself an exactly-once guarantee, as the article puts it. It lets a receiver notice gaps and drop repeats; the receiver has to do so and remember its position durably.

Snapshot book state every N events with its sequence number. Recovery = snapshot + tail. At 1 M events/s of replay speed, 300 M events of a full day would take 300 s, so snapshot at least every 10 M events (about 10 s).

## Matching engine

Price-time priority: best price first, earliest first at the same price. (Some futures products use pro-rata.) A trade happens at the **resting** order's price.

Order book structure per symbol:

| Structure | Best price | Insert | Cancel | Note |
|---|---|---|---|---|
| Balanced tree of levels + linked list per level + order ID map | O(1) with cached best | O(log P) new level, else O(1) | O(1) | Good default |
| Array indexed by tick around the mid + intrusive list | O(1), scan or bitmap for the next level | O(1) | O(1) | Fastest; needs a bounded range and re-centring |
| Heap | O(1) | O(log n) | Poor without lazy deletion | Interview answer only |

Most orders are cancelled rather than filled: part 1 of the series gives a message mix of about 50% new orders, 40% cancels and only 2% executions. So optimise cancel: map order ID -> node, doubly linked list, unlink in O(1). Pre-allocate orders in a pool.

```python
from collections import OrderedDict

class Book:
    """Price-time priority. Prices are integer ticks. Illustrative, single symbol."""
    def __init__(self):
        self.side = {"B": {}, "S": {}}   # price -> OrderedDict(order_id -> qty)
        self.where = {}                  # order_id -> (side, price)

    def _best(self, side):
        levels = self.side[side]
        return None if not levels else (max(levels) if side == "B" else min(levels))
        # production: sorted levels with a cached best, not a scan

    def submit(self, oid, side, qty, price=None, tif="GTC"):
        """price None = market. Returns [(maker_id, price, qty)], unfilled_qty."""
        opp = "S" if side == "B" else "B"
        ok = lambda p: price is None or (p <= price if side == "B" else p >= price)
        if tif == "FOK":
            avail = sum(sum(l.values()) for p, l in self.side[opp].items() if ok(p))
            if avail < qty:
                return [], qty
        fills = []
        while qty:
            p = self._best(opp)
            if p is None or not ok(p):
                break
            level = self.side[opp][p]
            maker, mqty = next(iter(level.items()))      # oldest at this price
            n = min(qty, mqty)
            fills.append((maker, p, n)); qty -= n
            if n == mqty:
                del level[maker]; del self.where[maker]
                if not level: del self.side[opp][p]
            else:
                level[maker] = mqty - n                  # keeps its place in the queue
        if qty and price is not None and tif == "GTC":
            self.side[side].setdefault(price, OrderedDict())[oid] = qty
            self.where[oid] = (side, price)
        return fills, qty

    def cancel(self, oid):
        if oid not in self.where: return False           # already filled or unknown
        side, price = self.where.pop(oid)
        level = self.side[side][price]; del level[oid]
        if not level: del self.side[side][price]
        return True
```

Example: asks 100 at 101 (order A), 50 at 101 (B, later), 200 at 102 (C). A buy for 180 limit 102 fills A 100 @ 101, B 50 @ 101, C 30 @ 102.

Rules to settle early: cancel racing a fill (whichever is sequenced first wins, and the client must handle "too late to cancel"); a replace that raises size or changes price loses time priority, while a size reduction normally keeps it; self-trade prevention (cancel newest, oldest or both); minimum quantity and lot size.

**Auctions.** Opening and closing prices come from a call auction: gather orders, then choose the price that maximises matched volume, breaking ties by least imbalance and then nearness to a reference price.

## Order types and time in force

| Type | Behaviour | Engine impact |
|---|---|---|
| Market | Take the best available now | Never rests; needs a price collar |
| Limit | This price or better | Rests if not filled |
| Stop (stop-loss) | Dormant until triggered, then becomes a market order | Trigger book keyed by stop price |
| Stop-limit | Becomes a limit order when triggered | May not fill in a fast move |
| Trailing stop | Stop follows the best price by an offset | Recalculate per price update; usually held by the broker |
| Iceberg | Shows only a part | Each refill goes to the back of the queue |
| Post-only | Cancelled or repriced if it would take | Maker fees |
| Pegged | Follows best bid/offer | Repricing cost |

Time in force: day, GTC, IOC (fill what you can, cancel the rest), FOK (all or nothing now), at-open, at-close.

### Stop-loss order execution

Holder of 100 shares bought around $50 sets a sell stop at $45. When the trigger condition is met the system submits a market sell, and the holder gets whatever the best bids pay: perhaps 44.90, and if the stock opens at 38 after bad news, about 38. **The stop price is a trigger, not a guaranteed price.** A stop-limit (stop 45, limit 44) bounds the price but may leave the position unsold.

Implementation: keep sell stops in a structure sorted by stop price, so the highest triggers first. On each trade at price p, trigger all sell stops with stop >= p and all buy stops with stop <= p, enqueuing the resulting orders in sequence. Triggered orders cause trades that trigger more stops: process them iteratively through the queue, not recursively, and rely on volatility halts to stop cascades.

Where it lives: many equity venues no longer accept native stops, so brokers watch market data and submit at trigger. Then design for: which price triggers (last trade, bid/ask, or mark price), protection from a single erroneous print, once-only submission (state `armed -> triggering -> submitted` with a deterministic client order ID), failover of the watcher, and position checks so that a manual sale plus a stop does not sell twice (one-cancels-other). Index stops by symbol and price; do not scan all stops for each tick.

## Low-latency techniques

Principle: total latency = number of steps x time per step, so remove steps first and then speed up what remains.

Remove from the path: extra network hops, disk waits, database access, text parsing, logging, allocation, locks, containers' network layers.

- **One machine** for gateway-side risk, order management and matching, communicating by shared memory (a ring buffer in a memory-mapped file) instead of a network. Tens to hundreds of nanoseconds per hop, compared with tens of microseconds through a kernel network stack.
- **Single-threaded loops pinned to isolated cores**, busy-polling. Single writer means no locks. Partition symbols among engines to scale; a symbol never spans two.
- **Kernel-bypass networking** (DPDK, Solarflare/Onload, ef_vi) and FPGA for feed handling or risk.
- Cache-friendly, fixed-size binary messages (e.g. SBE); pre-allocated pools; cache-line padding to prevent false sharing.
- In Java or similar: no allocation on the path, warmed-up code, or a pauseless collector. C++ and Rust avoid the question.
- Machine: disable frequency scaling and deep sleep states, `isolcpus`/`nohz_full`, IRQ affinity away from hot cores, huge pages, NUMA-local memory.

Illustrative one-box budget: NIC receive 1 us, decode and validate 1, risk 1, sequence and replicate to a peer over a fast link 5, match 1, encode and send 1: 10 us in total. Replication dominates, so its design matters more than the matching algorithm.

**Source clarification.** "No disk" does not mean "no durability". A memory-backed ring disappears with the machine. Before acknowledging, either replicate to one or more peers' memory in independent failure domains, or write to persistent memory/NVMe; write the log to disk asynchronously behind that. A single giant server with neither will lose acknowledged orders.

### Passing events between threads

| Hand-off | What goes wrong on the hot path |
|---|---|
| Mutex around shared state | Waiting threads are descheduled, so the tail grows with contention. Part 2 estimates 10x slower with one lock and up to 100x with many threads |
| Compare-and-swap on a hot counter | Retries burn CPU when many threads write the same word |
| Bounded blocking queue | Producers and consumers fight over head, tail and size, often on the same 64-byte cache line; it is nearly always full or empty |
| Kafka, RabbitMQ | Serialisation, buffering and network: milliseconds. Right for reporting and surveillance *behind* the sequencer |
| Ring buffer with one writer per field (Disruptor) | Little contention, but it occupies cores and its size is fixed |

How the **Disruptor** pattern works: a pre-allocated circular array whose size is a power of two, and a counter per producer and consumer, each alone on its cache line. A producer claims the next slot, fills it and publishes by advancing its sequence. Each consumer reads up to the published number and advances only its own. Every consumer sees *every* event, so journal, replication and matching read the same slot without copies, and a consumer that is behind catches up in a batch. The 6 million events/s in part 2's title refers to designs of this kind on one machine, not to a distributed system.

```
input ring:  receive -> [ journal | replicate | decode ]  -> match -> output ring -> reports, market data
                          run in parallel                     waits for all three
```

**Source corrections to part 3.** (1) It calls the steps independent and says that consumers never block each other. The matching step must wait for journal, replica and decode, or it acts on orders that a crash would lose. The slowest *gating* consumer also stops the producer once the ring is full. (2) It lets a slow client's backpressure fill the ring. That would make one client slow down everyone; give each session its own bounded output buffer and disconnect or conflate when it fills. (3) "Lock-free" holds strictly for a single producer; several producers claim slots with an atomic instruction.

**Backpressure**: consumers that fall behind must not stall the ring. Critical consumers gate the producer; non-critical ones are allowed to be lapped and recover from the log.

## Protocols and gateway

| Protocol | Use | Note |
|---|---|---|
| FIX tag=value | Orders from institutions and brokers | Text, self-describing, universal, slower to parse |
| FAST | Compressed binary FIX for market data | Saves bandwidth, costs decoding; newer feeds prefer fixed layouts (SBE) |
| OUCH, ITCH | Nasdaq-style binary order entry and full-depth feed | Fixed fields, no text parsing |
| REST, WebSocket | Retail users to a broker or crypto venue | Not for co-located members |

Gateway duties: session and per-client sequence check, authentication, validation, throttling, translation to the internal format, and shielding the engine from malformed traffic.

**Gateway fairness.** When members could choose among many gateways of uneven speed, some flooded the slower ones or raced for the fastest (part 3). The answer is one entry point per market segment and client class, so that arrival there fixes the order. This conflicts with "many gateways behind a load balancer", which part 3 also proposes. For a retail API scale out freely. For a fairness-sensitive venue use one active gateway per segment with a standby.

**Source correction**: part 3 allows one outstanding order per client to keep order strict. Real members hold thousands of open orders. What you need is one ordered session per client, with messages applied in session sequence.

### Balances on the order path (crypto venue or broker)

Two orders of one user must not both spend the same balance. Part 3 recommends row locks in a SQL database.

| Approach | Correct? | Use |
|---|---|---|
| Read, compute, write in application code | No | Never |
| `UPDATE account SET available = available - :x, held = held + :x WHERE user_id = :u AND available >= :x` | Yes; zero rows means insufficient funds | Broker or modest venue: thousands of orders/s, milliseconds |
| Single-writer risk thread per user partition, in memory, fed by the sequenced log | Yes | High rate; database is updated afterwards from the same log |

**Source correction**: it also says a `ConcurrentHashMap` cannot protect read-modify-write. Separate `get` and `put` calls indeed do not; `compute` and `merge` are atomic for one key. They still give no durability and no atomic change across two accounts. A database call inside the microsecond path of an exchange defeats the ring buffer around it, so the two halves of part 3 belong to different venues.

## Market data

- **L1** best bid/offer and last trade; **L2** quantity per price level; **L3** every order.
- Distribute by UDP multicast with sequence numbers, on two redundant feeds (A/B). Receivers arbitrate, detect gaps, request retransmission or rebuild from a snapshot channel. TCP per subscriber would serve someone first and let slow clients create pressure.
- Slow retail clients: conflate, i.e. send the latest state every 100-250 ms and drop intermediate ones.
- Candles: aggregate by event time in a ring buffer of windows; correct on trade bust.
- Snapshot joining: buffer live updates, fetch a snapshot at sequence S, discard updates <= S, apply the rest.

Fairness: publish private execution reports and public data under defined rules, equalise cable lengths in colocation, randomise or rotate gateway order where needed. Timestamp with PTP hardware clocks (regulation demands fine-grained synchronisation in several markets).

## High availability

Primary and hot standby consume the same sequenced log; the standby computes everything but suppresses output. On failover it knows the last sequence applied; clients resynchronise by session sequence numbers.

- Fence the old primary (lease or epoch number stamped on output). Two engines matching the same symbol is worse than an outage.
- Duplicate output around failover is handled by deterministic execution IDs, which consumers deduplicate.
- Failure detection trades false failovers against outage length; many venues prefer a halt with manual confirmation to an ambiguous automatic switch.
- A deterministic bug crashes the standby at the same event. Keep the ability to skip or halt one symbol, and shadow-run new releases against production logs.
- Remote site: asynchronous replication within tens of microseconds to milliseconds of lag; state the loss window honestly.

Consensus (Raft) in the sequencer provides automatic failover at the price of a quorum round trip, which is fine for crypto and internal venues.

## Risk controls, clearing and settlement

Pre-trade: fat-finger price and size limits, credit, order rate, kill switch per member and per symbol; US broker-dealers with market access must have such controls. Market-wide: volatility bands and circuit breakers.

Post-trade: trade -> clearing house becomes counterparty to both sides (novation), nets positions, takes margin -> securities and cash exchange **T+1** in the US since May 2024 (EU move scheduled for October 2027). Match execution reports against clearing records daily: same reconciliation patterns as `reconciliation.md`.

Funds reservation (broker or crypto): a limit buy reserves `price x qty + max fee`; a market buy reserves at the collar price; release the difference on fill. Example: buy 10 at limit 100, reserve 1,000; fills at 98 cost 980; release 20.

## Broker or retail platform design

Not latency-critical in microseconds; correctness across an external venue is the challenge. Order state machine (`new -> pending_new -> accepted -> partially_filled -> filled | canceled | rejected`, plus `pending_cancel`), FIX session recovery with sequence resets, client order IDs as idempotency keys, buying-power ledger with holds, positions derived from executions, end-of-day comparison with the clearing firm, corporate actions, and a quote fan-out tier sized for market-open bursts. Wealthsimple's [trading platform article](https://medium.com/@Wealthsimple/engineering-at-wealthsimple-reinventing-our-trading-platform-for-scale-17e332241b6c) covers a real retail rebuild.

## Exchange sizing

100 M orders/day over a 6.5-hour session (23,400 s): average 4,274/s; with a 5x peak 21,368/s. A single-threaded engine that takes 1 us per event handles up to 1,000,000/s, so compute is not the limit. Microbursts are: 1,000 messages in 1 ms on one symbol queue for 1 ms at 1 us each, a hundred times the usual latency. Size for bursts, not seconds.

Log volume: 3 events per order x 100 bytes x 100 M = 30 GB/day. Hot book: 1 M resting orders x 128 bytes = 128 MB, which exceeds L2 cache, so layout matters.

## Exchange failure modes

| Symptom | Cause | Fix |
|---|---|---|
| p50 fine, p99.9 awful | GC, page faults, interrupts, frequency scaling, queueing | Measure per stage with hardware timestamps, isolate cores |
| Standby state differs | Non-determinism (map order, clock, float) | Hash state every N events and compare |
| Consumers rebuild wrong book | Missed gap in the sequence | Gap detection, forced snapshot |
| Member floods the gateway | Runaway algorithm | Per-session throttle, cancel-on-disconnect |
| Crossed book published | Sides published from different states | Publish at event boundaries |
| Trades at absurd prices | Market orders in an empty book | Collars, volatility halts, bust policy |
| Test harness reports good latency, users disagree | Coordinated omission | Send at a fixed rate and measure from intended send time |

## Exchange monitoring

Latency per hop at p50/p99/p99.9/max from wire timestamps; ring-buffer occupancy; sequence gaps and retransmits; primary-standby lag and state hash match; orders and cancels per member; reject rate by reason; book crossed or locked checks; trades versus clearing totals. Export metrics from counters in shared memory read by another process, never by logging on the hot thread.

## Going deeper on exchanges

LMAX Disruptor paper and Martin Fowler's LMAX article (single-writer, event-sourced core); Aeron and its cluster source; Nasdaq ITCH/OUCH and MoldUDP64 specifications; FIX protocol; Simple Binary Encoding. Research questions: frequent batch auctions against continuous matching, FPGA matching, speed bumps, fairness in cloud-hosted exchanges.
