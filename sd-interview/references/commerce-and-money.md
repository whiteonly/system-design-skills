# Booking, commerce and money

Designs: seat booking (BookMyShow), hotel and home booking (Airbnb), rail tickets (IRCTC), e-commerce (Amazon), payment gateway (Stripe), subscriptions (Adobe), stock exchange, personal finance (Mint). For ledgers, card rails and compliance in depth use `sd-payments-fintech`.

Contents: [Seats](#design-a-seat-booking-system-like-bookmyshow) · [Hotels](#design-a-hotel-booking-system-like-airbnb-or-bookingcom) · [Rail](#design-a-rail-ticket-system-like-irctc) · [E-commerce](#design-an-e-commerce-app-like-amazon) · [Payments](#design-a-payment-gateway-like-stripe) · [Subscriptions](#design-a-subscription-system-like-adobes) · [Exchange](#design-a-stock-exchange) · [Mint](#design-a-personal-finance-service-like-mint)

Three rules hold for the whole family: the scarce thing (seat, stock, balance) has one owner and changes by conditional write; every request that moves value has an idempotency key; and what you believe is reconciled against an outside record.

## Design a seat booking system like BookMyShow

**Scope.** Browse shows, see the seat map, hold seats for some minutes, pay, get a ticket. Quality: a seat is never sold twice; fair and stable during a rush.

**Estimates.** Normal day: 1M bookings, 12/s, trivial. The rush sets the design: 1M people arrive for 20,000 seats in one minute, about 17k arrivals/s, and refreshing maps give 200k reads/s. At 4 seats an order, only 5,000 orders can succeed. So 99.5% of the crowd must be handled cheaply and politely.

**Data model.**

```
shows(show_id PK, venue_id, starts_at, sale_opens_at)
show_seats(show_id, seat_id, price_tier, status, hold_id, hold_expires, booking_id)  PK (show_id, seat_id)
bookings(booking_id PK, user_id, show_id, amount, state, payment_ref, idempotency_key UNIQUE)
```

**API.**

```
GET  /v1/shows/{id}/seats                         -> map with status (cached 1-2 s)
POST /v1/shows/{id}/holds {seat_ids[]}            -> 201 {hold_id, expires_at} | 409 {taken[]}
POST /v1/bookings {hold_id, payment}  Idempotency-Key  -> 201 | 402 | 410 hold expired
```

**High-level design.**

```
client -> edge (static pages) -> waiting room -> booking API -> SQL partitioned by show_id
                                                     |-> payment provider -> webhook -> confirm
seat changes -> stream -> seat map cache -> clients
```

**Deep dive 1: holding seats atomically.**

```sql
BEGIN;
UPDATE show_seats SET status='HELD', hold_id=:h, hold_expires=now() + interval '8 minutes'
WHERE show_id=:s AND seat_id = ANY(:seats)
  AND (status='FREE' OR (status='HELD' AND hold_expires < now()));
-- affected rows must equal the number of seats requested; otherwise ROLLBACK and answer 409
COMMIT;
```

The expiry test inside the condition means that correctness does not wait for a clean-up job; the job only makes the map look right. Two orders for overlapping sets can deadlock; sort seat IDs and select them `FOR UPDATE` in that order first, or retry on deadlock.

| Option | Verdict |
|---|---|
| Lock rows for the whole payment | No: minutes-long transactions exhaust connections |
| Optimistic, check only at payment | People pay and then lose the seat |
| Hold with expiry | Yes |
| Lock in Redis only | Fine as a filter; the database must still enforce, since a failover can lose the lock |

**Deep dive 2: paying near expiry.** Extend the hold when payment starts. If the provider confirms after the seat is gone, refund automatically and say so. Confirm with `UPDATE ... SET status='SOLD' WHERE hold_id=:h AND status='HELD'`, and check the count.

**Deep dive 3: the rush.** A waiting room gives each visitor a signed token with a random position at opening time (random, so faster networks do not win), and admits at the rate that the booking path can take, for example 500/s. Everything outside is static. Bots: account limits, proof of humanity at entry, one queue position per account.

**Bottlenecks.** One show is one hot partition: 20k rows with short transactions is fine at a few thousand/s, and the waiting room keeps it there. **Follow-ups.** "Best available" (choose on the server; add randomness, so all do not fight for the same row), dynamic pricing, resale, general admission (a counter instead of seats).

## Design a hotel booking system like Airbnb or Booking.com

Like seats, with two differences: the item is a *room type for a range of nights*, and search matters far more than booking.

**Scope.** Search by place, dates and guests; reserve; pay; cancel; owners edit rooms and prices. Quality: never more than the allowed number of rooms sold for any night; search under 500 ms; a booking confirmed in 2-3 s. Ask: pay now or at check-in, is overbooking wanted, one chain or a marketplace?

**Estimates.** From the [article](https://newsletter.systemdesign.one/p/airbnb-system-design) (2026): Booking Holdings reported over 1.1 billion room nights in 2024. At 2 nights a stay that is 550M bookings a year, 1.5M a day, **17/s**. About 17M visits a day with 5 backend reads each is 1,000 reads/s. For 4.3M rooms in 85,000 hotels with 10 room types and a calendar of 730 days: 620M inventory rows, 62 GB at 100 B. The lesson is that a world-size business is a small write load, and that the bookings and the inventory can stay in one database with ordinary transactions.

**Data model.**

```
room_types(hotel_id, room_type_id, name, capacity, amenities)
inventory(hotel_id, room_type_id, night, total, reserved, price)     PK (hotel_id, room_type_id, night)
reservations(reservation_id PK, user_id, hotel_id, room_type_id, check_in, check_out, rooms, state, amount, hold_expires)
```

Sell the *type* and give out the room number at check-in, as hotels do; that avoids fragmented calendars. For a private home, `total` is 1. Partition by `hotel_id` when you need to: every transaction stays inside one hotel.

**API.** `GET /v1/search?place=&check_in=&check_out=&guests=`; `POST /v1/reservations {reservation_id, ...}`, where the client creates the ID; `POST /v1/reservations/{id}/cancel`.

**High-level design.** Search service on its own index; reservation service with inventory in SQL; payment by provider and webhook; notifications from an outbox. The article keeps reservation and inventory in one database although the services are separate, and rejects a saga or two-phase commit at 17 writes/s.

**Deep dive 1: reserve a range of nights.** Check-out day is not a night. A stay of 10-13 May needs three rows:

```sql
BEGIN;
INSERT INTO reservations (...) VALUES (...) ON CONFLICT (reservation_id) DO NOTHING;
-- 0 rows: the same request again, so ROLLBACK and return the first result
UPDATE inventory SET reserved = reserved + 1
WHERE hotel_id = :h AND room_type_id = :t
  AND night >= :check_in AND night < :check_out
  AND reserved + 1 <= total;            -- overbooking: total * 1.05, floored
-- affected rows must equal the number of nights; otherwise ROLLBACK and answer 409
COMMIT;
```

The insert comes first, so that a retry for the last room finds its own reservation instead of "sold out". The failure to describe in the interview is check-then-act: two requests both read "1 left", both book, both cards are charged. Two overlapping stays can deadlock if they lock nights in different order; lock with `SELECT ... ORDER BY night FOR UPDATE` first, or retry. For homes, PostgreSQL can also refuse overlaps with an exclusion constraint on (`home_id`, date range).

Two different duplicates need two different defences: the client-made reservation ID stops one guest's double click; the condition on `reserved` stops two guests.

**Deep dive 2: search over dates.** "Free for all nights from A to B" is expensive to ask of 620M rows for each result. Filter by geography and static features in the search index, with a coarse availability bitmap per room type (one bit per night) updated from inventory changes. Check the 20 or so visible results against the real inventory for price and rooms. The index may be seconds old; the reservation is the only truth, so "just sold" must be a friendly answer that offers alternatives.

**Deep dive 3: payment.** Hold the nights with an expiry, authorise, then confirm, as in the seat design. If payment is due at check-in, store a payment token and define what happens when the card fails. Cancelling gives the nights back in the same transaction that changes the state, guarded by `state = 'CONFIRMED'`, so that cancelling twice frees them once.

**Deep dive 4: overbooking.** Hotels accept 5-10% too many bookings because some guests do not come (the article's figure). Make it a setting per hotel and never apply it to a home. Someone must then own the case where everybody arrives.

> Source note: the article goes from "500 GB or more with indexes" to needing sharding. One PostgreSQL server with a replica holds 500 GB and serves 17 writes/s with ease; what needs help is search. Its public part ends at the data model, so the schema, SQL and deep dives here are ours.

**Bottlenecks and failures.** One hotel on New Year's Eve (a hot row, still only a few writes a second), a search index that lags (more "just sold"), outside channels that sell the same rooms (a channel manager is the owner of the count, or keep a reserve). Watch: 409 rate at checkout, index lag, holds expired, payments without a reservation. **Follow-ups.** Dynamic prices (store the quoted price with an expiry), instalments, reviews, split stays, several rooms in one order.

## Design a rail ticket system like IRCTC

Like seats, but a seat is sold *per segment*: Delhi-Kanpur and Kanpur-Patna can be two passengers in one berth. Added are quotas, waiting lists, and a national rush at one fixed minute.

**Estimates.** 13,000 trains a day; an advance window of 60-120 days (check current rules); 1M+ bookings a day, with a large part in the first minutes after opening: 200k bookings in 5 minutes is 667/s, with 50-100 times as many searches.

**Data model.** `runs(train_no, date)`, `berths(run_id, coach, berth, class, quota)`, `occupancy(run_id, berth_id, segment_bitmap)`, `pnr(pnr, run_id, passengers, status)`, `waitlist(run_id, class, quota, position, from_seq, to_seq)`. **API.** Search with availability (cached and marked approximate), quote, book, cancel, PNR status.

**High-level design.** Search is separated from booking and served from a cache updated every few seconds. Each train run is owned by one partition that processes bookings one after the other; payment happens outside the critical section.

**Deep dives.**

- *Segment bitmap.* A route with 30 stops has 29 segments. A trip from stop 3 to 10 needs bits 3-9 free: `occupancy & mask = 0`, then `occupancy |= mask`. Availability for a trip is the count of such berths. Choose the berth whose free gap fits most tightly (best fit), which keeps long gaps for long journeys.
- *Waiting list.* A cancellation frees segments; walk the list in order and promote everyone who fits. Publish the final chart hours before departure.
- *Fairness.* CAPTCHA and account checks before opening, a short queue per run, and limits per user; tatkal-type quotas open at different minutes to spread the peak.
- *Serial per run.* 667/s spread over hundreds of runs is a few a second each, so in-memory serial processing with a write-ahead log is ample. The most wanted train may get 1,000 requests for 1,000 berths, done in seconds.

**Bottlenecks.** Payment banks failing under load (hold for a few minutes, then release), stale availability complaints, one national peak. **Follow-ups.** Connected journeys, refunds by rule, overbooking.

## Design an e-commerce app like Amazon

**Scope.** Browse and search, product page, cart, checkout, order tracking. Quality: browsing always up; never sell stock that does not exist beyond an agreed tolerance; an order is durable once confirmed.

**Estimates.** 100M daily users x 20 page views = 2 billion: 23k/s, peak 100k/s. Orders: 5M a day, 58/s, peak on a sale day 20x: 1,200/s. Catalogue: 500M items x 10 KB = 5 TB. Reads exceed orders by 400:1, so separate the paths.

**Data model.** `products` (document, by product ID), `offers(product_id, seller_id, price)`, `inventory(sku, warehouse_id, on_hand, reserved)`, `carts(user_id -> lines)`, `orders(order_id, user_id, state, address)`, `order_lines(order_id, sku, qty, unit_price_snapshot)`.

**API.** `GET /v1/products/{id}`, `GET /v1/search`, `PUT /v1/cart/items/{sku} {qty}`, `POST /v1/checkout` with an idempotency key, `GET /v1/orders/{id}`.

**High-level design.** Services by data ownership (catalogue, search, pricing, cart, inventory, order, payment, fulfilment) with an event log between them. The product page is assembled from several calls, each with a timeout and a fallback: reviews may be missing, the price may not.

**Deep dives.**

- *Inventory.* Reserve with a condition:

```sql
UPDATE inventory SET reserved = reserved + :q
WHERE sku = :sku AND warehouse_id = :w AND on_hand - reserved >= :q;     -- 0 rows: not available
```

  Reserve at checkout, not when adding to the cart, or abandoned carts lock stock. For a flash sale of one item, split its stock in 20 bucket rows to avoid one lock, or take requests through a queue.
- *Checkout saga.* Create the order (PENDING), reserve, authorise payment, confirm, capture at shipping. Compensate in reverse: release the stock, void the authorisation. Drive it with a workflow engine or an outbox plus state machine, so a crash resumes. (`sd-consistency-transactions`)
- *Cart.* Must accept writes even in a partition; merge guest and account carts by union, and take the larger quantity. A deleted item may reappear, which is the known cost of merging.
- *Price changes.* The client sends the total it displayed; answer 409 if it differs.
- *Search and listing.* Index by change events; check price and stock live for the visible items only.

**Bottlenecks and failures.** Sale-day peak (pre-scale, freeze deployments, turn off optional features), payment provider down (accept the order as pending where risk allows, or use a second provider), hot items. Watch: checkout success rate, reservation age, oversell count, search lag. **Follow-ups.** Recommendations, sellers' payouts, returns, multi-warehouse split. [Amazon architecture](http://highscalability.com/amazon-architecture).

## Design a payment gateway like Stripe

**Scope.** Merchants create a payment, the customer authenticates, the card network answers; refunds, webhooks, payouts. Quality: no double charge; every cent explained; 99.99% on the charge path; card data isolated for PCI DSS.

**Estimates.** 50M payments a day: 580/s, peak 3,000/s. Each writes about 10 rows: 30k row writes/s at peak, so partition by merchant. A network answer takes 0.5-3 s: at 3,000/s and 2 s that is 6,000 open calls, so use asynchronous I/O.

**Data model.**

```
payment_intents(id PK, merchant_id, amount_minor BIGINT, currency, state, version)
attempts(id, intent_id, provider, provider_ref, state, error)
idempotency(merchant_id, key, request_hash, response, state)  PK (merchant_id, key)
ledger_entries(txn_id, account_id, direction, amount_minor, currency)   -- append-only; sums to zero per txn
webhook_events(id, merchant_id, type, payload, next_attempt, attempts)
```

Money is an integer in minor units plus a currency. Never use floating point.

**API.** `POST /v1/payment_intents`, `POST /v1/payment_intents/{id}/confirm`, `POST /v1/refunds`, all with `Idempotency-Key`; signed webhooks for results.

**High-level design.**

```
merchant -> API -> payment service -> orchestrator (one payment may contain several orders)
             card fields -> vault (tokenises; separate network)      |-> risk check
                                                                     |-> connector -> acquirer/PSP -> network -> issuer
state change + outbox -> ledger -> balances;  -> webhooks;    settlement files -> reconciliation
```

**Deep dives.**

- *Idempotency.* Insert the key before doing work. Same key and same body: return the stored answer. Same key and other body: error. Still running: 409. Store the key and the state change in one transaction.
- *Unknown outcome.* The call to the network times out. It is neither success nor failure. Mark it `UNKNOWN`, query by your own reference, and never retry with a new reference. If it cannot be resolved, send a reversal and let reconciliation decide.
- *State machine.* `CREATED -> REQUIRES_ACTION -> PROCESSING -> AUTHORISED -> CAPTURED -> REFUNDED`, with `FAILED` and `CANCELLED`. Compare-and-set on `version`.
- *Ledger.* Double entry: a 100.00 sale with a 2.90 fee is debit receivable 100.00, credit merchant 97.10, credit fees 2.90. Balances are derived from entries. Corrections are new entries.
- *Reconciliation.* Each day, match your ledger with the provider's settlement file by reference, amount and date. Classify: missing here, missing there, amount differs. Age the exceptions and alert.
- *Webhooks.* At-least-once, signed with a timestamp, retried with backoff for days, no order promised. Receivers deduplicate on event ID and fetch the current state.

**Bottlenecks and failures.** An acquirer outage (route to another by success rate; circuit breaker), a very large merchant (own partition), hot platform accounts in the ledger (sum in batches or split into sub-accounts). Watch: authorisation rate by issuer and connector, unknown states by age, unreconciled amount, webhook lag. **Follow-ups.** 3-D Secure, multi-currency, disputes, payouts, fraud models.

**Case: person-to-person payments during a migration, Monzo (April 2018).** While customers moved from prepaid cards (balance at a processor, money at another bank) to its own current accounts, [Monzo](https://monzo.com/blog/2018/04/05/how-monzo-to-monzo-payments-work/) had to support payments in four directions. The service looks up both account types and chooses a route:

| From -> to | What moves |
|---|---|
| Same type | Two balance entries, in the processor or in Monzo's ledger; no money leaves |
| Current -> prepaid | A real bank transfer to the issuing bank, plus a credit by the processor's API |
| Prepaid -> current | Debit at the processor and credit in the ledger at once; the money follows in a weekly payout |

The third route is the lesson: *the user's view is instant and settlement is not*. In between, the company has paid out money that it has not received, so book it as a receivable and cap it. Payouts ran from a weekly file of tens of thousands of transfers, which the other bank checked against its own records. Each line needed four calls to other services; doing that for all lines on Friday would have been a load spike, so the details were looked up at payment time and cached. Monzo accepted this temporary complexity rather than let payments fail for people not yet moved, and could delete three of the four routes afterwards.

The request shown has `from`, `to` and an integer amount in pence. In your design take `from` from the signed-in session, and add an idempotency key.

## Design a subscription system like Adobe's

**Scope.** Plans, trials, upgrades with proration, renewal, failed-payment recovery, entitlements checked by products. **Estimates.** 30M subscribers, monthly: 1M renewals a day, 12/s if spread, but month ends and the first of the month bunch up. Entitlement checks: 30M x 10 a day = 3,500/s.

**Data model.** `plans(plan_id, version, price, interval)` immutable; `subscriptions(id, customer_id, plan_version, state, period_start, period_end, cancel_at_period_end)`; `invoices(id, subscription_id, period, state)` with a unique key on (subscription_id, period_start); `entitlements(customer_id, feature, valid_until)`.

**API.** Create, change plan with a proration preview, cancel, resume; `GET /v1/entitlements`.

**High-level design.** A scheduler finds subscriptions due and puts jobs on a queue; the billing worker makes the invoice and calls payments; events update entitlements; products read a cached, signed entitlement.

**Deep dives.**

- *Renew exactly once.* The unique key on (subscription, period) makes a repeated job harmless.
- *Proration.* Upgrade from 20 to 50 on day 10 of 30: 20 days remain, so credit 20 x 20/30 = 13.33, charge 50 x 20/30 = 33.33, and the net is 20.00. Fix rounding once, on the invoice line.
- *Dates.* A subscription started on 31 January renews on 28 or 29 February, then 31 March: keep the anchor day. Bill in the customer's time zone.
- *Failed payments.* Retry over 2-3 weeks at chosen times, notify, keep access during a grace period, then `PAST_DUE -> CANCELLED`. Card-updater services recover many failures.
- *Entitlements offline.* A desktop app holds a signed licence valid for some days, so an outage does not lock out paying customers.

**Bottlenecks.** Bunched renewals (spread over the day, start early), one job per subscription in a slow loop (partition). **Follow-ups.** Teams with seats, usage-based billing (idempotent metering events, aggregation), taxes by country, revenue recognition, price rises for old plan versions.

## Design a stock exchange

**Scope.** Accept limit and market orders, match by price then time, publish trades and quotes. Quality: deterministic, fair, no lost order, p99 under 1 ms inside; retail-grade crypto venues accept more. **Estimates.** 1 billion messages in 6.5 h (23,400 s): 43k/s average; peak 10x at the open: 430k/s, uneven over about 10,000 symbols. One core can match hundreds of thousands to millions of simple orders a second from memory, so scale by symbol and never put locks around a book.

**Data model.** In memory for each symbol: two sorted price levels, each with a FIFO queue; a hash from order ID to its node. Durable: the sequenced event log. **API.** Order entry by a binary protocol or FIX: `new`, `cancel`, `replace` with a client order ID; market data by multicast or WebSocket with sequence numbers.

**High-level design.**

```
gateways (auth, format) -> risk checks -> sequencer (one total order, replicated log) -> matching engine
                                                                   \-> hot replica engine (same input)
matching output -> trades, book updates -> market data publisher;  -> clearing and settlement
```

```python
import heapq
from collections import deque

class Book:
    """Limit orders, price-time priority. Prices are integer ticks."""
    def __init__(self):
        self.levels = {"B": {}, "S": {}}            # price -> deque of [order_id, qty]
        self.heaps = {"B": [], "S": []}             # bids are stored negated
        self.index = {}                             # order_id -> its [order_id, qty] entry

    def _best(self, side):
        heap, levels = self.heaps[side], self.levels[side]
        while heap:
            price = -heap[0] if side == "B" else heap[0]
            queue = levels[price]
            while queue and queue[0][1] == 0:       # filled or cancelled: drop it now
                queue.popleft()
            if queue:
                return price
            heapq.heappop(heap); del levels[price]
        return None

    def cancel(self, order_id):
        entry = self.index.pop(order_id, None)
        if entry is None:
            return False                            # unknown, filled or already cancelled
        entry[1] = 0                                # O(1); _best() removes it later
        return True

    def limit(self, order_id, side, price, qty):
        other, trades = ("S" if side == "B" else "B"), []
        while qty:
            best = self._best(other)
            if best is None or (best > price if side == "B" else best < price):
                break
            maker = self.levels[other][best][0]
            fill = min(qty, maker[1])
            trades.append((maker[0], order_id, best, fill))     # trades at the resting price
            qty -= fill; maker[1] -= fill
            if maker[1] == 0:
                del self.index[maker[0]]
        if qty:
            if price not in self.levels[side]:
                self.levels[side][price] = deque()
                heapq.heappush(self.heaps[side], -price if side == "B" else price)
            entry = self.index[order_id] = [order_id, qty]
            self.levels[side][price].append(entry)
        return trades
```

*Array instead of heap.* When prices are bounded, use an array with one slot per tick, plus pointers to the best bid and ask. A [small Go book](http://bhomnick.net/building-a-simple-limit-order-in-go/) does this: adding is O(1), cancelling sets the amount to zero through an ID index, and matching walks from the best price and skips empty slots. It handled 0.36 to 2.1 million actions a second on a 2015 Mac with random orders, slowest when prices were widely spread, because it then crosses many empty slots. That is memory only: no log, no network, no risk checks, so treat it as an upper limit. Real books see far more cancels than trades, so test with that mix.

> Source correction: in the printed fill loop, once the incoming order is filled the code still moves on to the next resting order. A resting order of 100 hit by 10 then loses its remaining 90. Stop as soon as the incoming quantity is zero, and drop a resting order only when its own quantity is zero. An invariant test catches this: quantity in = traded + cancelled + resting.

**Deep dives.** *Sequencer*: once every input has a number, the engine is a deterministic function, so a replica that replays the log has the same state, and recovery is snapshot plus replay. No wall clocks or random values inside. *Durability*: replicate the sequenced input before acknowledging. *Risk*: check balance or margin and reserve it before sequencing; add price collars and a kill switch. *Fairness*: equal paths for participants; market data goes out to all at once. *Low latency*: single thread per book, pre-allocated memory, core pinning, ring buffers between stages, kernel bypass at the extreme.

**Bottlenecks and failures.** A hot symbol cannot be split, so speed up the thread; slow data consumers get conflated updates or are dropped; on engine failure the replica takes over after proving it has the last sequence number; stop trading rather than guess. **Follow-ups.** Auctions, stop orders, self-trade prevention, circuit breakers, T+1 settlement. Source: [Jane Street talk](https://youtu.be/b1e4t2k2KJY).

## Design a personal finance service like Mint

**Scope.** Link bank accounts, import transactions daily, categorise, show monthly spending by category, budget alerts. Out: payments. Write-heavy, unlike most consumer products.

**Estimates.** 10M users, 30M linked accounts, 5 billion transactions a month: 1,930/s. At 50 B raw: 250 GB a month, 9 TB in 3 years (assume 3x with indexes). Reads: 500M a month, 193/s. Daily refresh only for users active in the last 30 days: with 3M active x 3 accounts = 9M jobs a day, 104/s; spread overnight.

**Data model.**

```
linked_accounts(id, user_id, institution_id, token_ref, last_cursor, status)
transactions(user_id, posted_date, txn_id, account_id, external_id, merchant_raw, merchant_id,
             amount_minor, currency, category_id, category_source)   UNIQUE (account_id, external_id)
monthly_spend(user_id, month, category_id, amount_minor)   PK (all three)
budgets(user_id, category_id, limit_minor)                 -- only overrides; defaults come from a template
merchant_category(merchant_id, category_id, confidence)
```

> Source corrections: a stored *hash* of the bank password, as in the source schema, cannot be used to log in to the bank. Use the bank's OAuth-based API or an aggregator, and keep a revocable token encrypted under a managed key. Storing usable bank passwords is the worst option. 32-bit row IDs also overflow in the first month at 5 billion rows.

**API.** `POST /v1/links` starts consent; `GET /v1/transactions?month=&cursor=`; `PATCH /v1/transactions/{id} {category_id}`; `GET /v1/spending?month=`; `PUT /v1/budgets/{category_id}`.

**High-level design.**

```
scheduler / webhook / manual refresh -> extraction queue (per institution) -> extractor -> raw files (object store)
   -> normalise + dedupe -> categorise -> transactions -> stream -> monthly_spend + budget check -> notification
```

**Deep dives.**

- *Institutions are the bottleneck.* Each has its own limits and outages: one queue and rate limit each, circuit breakers, and a cursor so that a retry resumes.
- *Duplicates.* A pending transaction becomes posted with another ID or amount. Match on account, amount, date near and merchant, then replace it.
- *Categorising.* User rule first, then merchant dictionary (50,000 sellers x about 255 B = 12.75 MB, held in memory), then a model on the raw text. Crowd votes for unknown sellers: count overrides per seller and take the most common one above a minimum number. Do not change past entries without telling the user.
- *Aggregates.* Update `monthly_spend` by the *difference* in the same transaction as a category change, or from a change stream. Rebuild from raw files by batch if logic changes.
- *Alerts.* On crossing 80% and 100%, once per budget per month: a unique key (user, category, month, threshold).

**Bottlenecks and failures.** 1,930 inserts/s average is within one strong primary, but data size and overnight peaks argue for partitioning by `user_id`, with all of a user's queries on one shard. Old months move to columnar storage. Watch: freshness per institution, link breakage rate, uncategorised share, duplicate rate. **Follow-ups.** Forecasts, recurring-bill detection, export and deletion rights, shared households.
