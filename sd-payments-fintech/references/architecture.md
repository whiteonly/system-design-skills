# Payment system architecture

Contents: who is who, how money moves, build or integrate, services, end-to-end pay-in, pay-out, commerce around the payment, sizing, availability, monitoring, real systems, learning path.

## Payments ecosystem: who does what

| Actor | Job | Holds money? | Risk it carries |
|---|---|---|---|
| Cardholder / payer | Starts the payment | - | - |
| Merchant / payee | Sells | Receivable | Chargebacks, fraud on card-not-present |
| Payment gateway | Accepts credentials, tokenises, routes | No | Data security |
| Acquirer (merchant bank) and its processor | Sponsors the merchant into the card schemes, receives settlement | Yes | Merchant insolvency: it owes chargebacks if the merchant cannot pay |
| ISO / MSP | Sells merchant accounts for an acquirer | No | Reputation, sometimes residual losses |
| PSP / payment facilitator (PayFac) | Bundles the above; onboards sub-merchants under its own master account | Usually | Sub-merchant fraud and KYC |
| Card network | Rules, routing, clearing, net settlement calculation | No (moves it through a settlement bank) | Member default |
| Issuer and its processor | Holds the cardholder account, approves or declines | Yes | Credit loss, fraud on card-present and authenticated payments |
| Bank rail operator (ACH operator, instant scheme, central bank) | Exchanges and settles bank transfers | Central bank does | Settlement risk |
| Regulator | Licences money transmission, e-money, safeguarding, AML | - | - |

One company often plays several roles (Stripe, Adyen, Block, PayPal). When reading a vendor's claims, ask which role it plays *in this flow*, because that decides who bears loss and who holds funds.

**Merchant of record** is the design question most teams skip: the entity on the cardholder's statement owes tax, refunds and chargebacks. A marketplace can be merchant of record (and then pay sellers), or pass the seller through as merchant. It changes the ledger, tax and licensing.

## Money movement: information flow versus fund flow

Three layers, each with its own clock:

1. **Transaction**: "order 812 paid". Milliseconds.
2. **Clearing**: instructions are exchanged and obligations computed, usually netted. Hours, or per message for instant rails.
3. **Settlement**: balances move between banks' accounts at a settlement institution, often the central bank. End of day, several cycles a day, or per payment on real-time gross settlement (RTGS).

Netting example: during a day A owes B 700 and B owes A 1,000. Gross settlement moves 1,700. Net settlement moves 300 from B to A. Netting saves liquidity and creates credit exposure until the cycle settles; that trade is why RTGS exists for high-value payments.

Consequences for software:
- "Succeeded" from a PSP is a promise, not cash. Track *authorised*, *captured*, *settled* and *paid out* as separate facts.
- Your ledger needs a **receivable from PSP** account between capture and bank deposit. Without it nobody can say where the money is.
- Reconciliation is part of the product, not a finance afterthought. See `reconciliation.md`.

## Build, integrate or use a hosted page

| Route | You get | You pay | Sensible when |
|---|---|---|---|
| Hosted checkout or payment link | Days to launch; PSP does the page, methods and authentication | Limited control of the page | First version, few products, donations |
| PSP API with embedded fields | Your own flow, saved cards, split payments | Per-transaction fee plus the back end described in this skill | Most companies, small to large |
| Your own processing: scheme and acquirer links, licences, fraud, disputes | Lower unit cost, control | A long programme before the first payment, then permanent compliance | Very large volume, or payments is the product |

The [Stripe integration blueprint](https://newsletter.systemdesign.one/p/design-a-payment-system) (2026, public part) puts licences alone at 12-24 months and sees the last route paying off only at billions a year. Do the sum for your own case: saving 0.5% on $200 M a year is $1 M, which hardly funds the team, its audits and on-call. There is a middle step the blueprint skips: keep the PSP, but negotiate interchange-plus pricing, add local acquiring and then a second PSP.

**Source correction**: it says that hosted checkout cannot react to payment events in real time. The page is hosted, but webhooks still arrive, so state machine, ledger and reconciliation are needed on every route.

## Payment system components

```
client -> checkout API -> payment service -> risk
                             |   (payment, attempts, outbox: one DB transaction)
                             v
                        orchestrator/worker -> PSP adapter A | B | bank rail
                             ^                      |
   webhook ingress -> inbox -+<----- events --------+
                             v
                        ledger service (double entry; source of truth for balances)
                             v
        read models: seller balance, order status, notifications
   settlement files -> reconciliation -> breaks queue / adjustments
```

- **Payment service** owns intent and state. A checkout covering several sellers is one payment (one charge to the buyer) with several splits, not several card charges, unless sellers are separate merchants of record.
- **PSP adapter** translates one internal model to each provider: statuses, error classes, amounts, idempotency header. Keep raw request and response (redacted) for disputes.
- **Ledger** records every movement. The wallet or seller balance is *derived from* the ledger.
- **Webhook ingress** only verifies, stores, and returns 2xx.
- **Reconciliation** compares ledger, PSP reports and bank statements.

**Source correction.** A common teaching diagram has the payment service update the wallet, then separately call the ledger. That is a dual write: a crash between them leaves a balance with no accounting behind it. Post the ledger entry and update the balance in one database transaction, or project the balance from the ledger's outbox.

### Core data model

```sql
CREATE TABLE payment (
  id              uuid PRIMARY KEY,
  merchant_id     bigint NOT NULL,
  order_ref       text   NOT NULL,
  idempotency_key text   NOT NULL,
  request_hash    bytea  NOT NULL,
  amount_minor    bigint NOT NULL CHECK (amount_minor > 0),
  currency        char(3) NOT NULL,
  captured_minor  bigint NOT NULL DEFAULT 0,
  refunded_minor  bigint NOT NULL DEFAULT 0,
  status          text   NOT NULL,
  version         int    NOT NULL DEFAULT 0,
  created_at      timestamptz NOT NULL DEFAULT now(),
  UNIQUE (merchant_id, idempotency_key),
  CHECK (captured_minor <= amount_minor),
  CHECK (refunded_minor <= captured_minor)
);
CREATE TABLE payment_attempt (
  id            uuid PRIMARY KEY,          -- also the idempotency key sent to the PSP
  payment_id    uuid NOT NULL REFERENCES payment,
  psp           text NOT NULL,
  psp_ref       text,
  status        text NOT NULL,             -- created|sent|succeeded|failed|unknown
  error_class   text,
  sent_at       timestamptz,
  next_check_at timestamptz,
  UNIQUE (psp, psp_ref)
);
-- at most one attempt that could still take money
CREATE UNIQUE INDEX one_live_attempt ON payment_attempt (payment_id)
  WHERE status IN ('created','sent','unknown','succeeded');
```

The partial unique index is the cheapest double-charge defence available: a second attempt cannot exist until the first is *known* to have failed. Relax `captured <= amount` if you support tips or over-capture.

### One model for cards and everything else

Card payments mislead designers, because cards are the exception. Two questions sort all methods ([Stripe's account of its first ten years of payment APIs](https://stripe.com/blog/payment-api-design), December 2020):

| | Known at once | Known hours or days later |
|---|---|---|
| **Customer does nothing more** | Cards | ACH, SEPA, Bacs and BECS debit |
| **Customer must act** (bank page, app, voucher) | Cards with 3-D Secure, iDEAL, Alipay | Bitcoin, Multibanco, paper cheques |

(The two questions and the methods are from the post. Which side of the lower row a method belongs on is our reading; check its documentation.)

**What went wrong when a card model was stretched.** Stripe began in 2011 with a client-made *Token* and a server-made *Charge*. ACH added a `pending` state, Bitcoin a separate receiver object, and in 2015-2017 a client-side *Source* covered all methods but still had to be turned into a Charge. Merchants then ran two state machines, one in the browser and one on the server. The costly case: a customer pays on the bank's page and closes the tab. The server never creates the Charge, and the money goes back some hours later. The webhook that rescued this was itself lost whenever the merchant's server was down.

**What replaced it (2018).** *PaymentMethod*: how to pay, reusable, no state. *PaymentIntent*: what to collect, created on the server first, with the only state machine. Rules worth copying into your own `payment` table and API:

- **Your server must not be a link in the chain that collects money.** Record the intent before the customer leaves for the bank. The webhook then only *reports* success, and its delay costs time, not a sale.
- **A failed attempt does not fail the payment.** The intent returns to "needs a payment method", and the same object takes the next card. In the schema above: many `payment_attempt` rows, one `payment`.
- **`requires_action` with a typed action** (redirect, show a voucher, run 3-D Secure). The client handles kinds of action, not brands.
- **Details that belong to one method go in one typed field** (`details: {type: "oxxo", oxxo: {...}}`). Before that, the Charge had grown from 11 to 36 properties, and creating one from 5 to 14 parameters.

**Changing an API that merchants built on.** Design took five people three months; the rollout took almost two years. Each PaymentIntent still produced a Charge, so that reports and support tools of the merchant kept working and only checkout had to move. Offering old and new guides by the reader's country failed: companies started on the simple one and had to begin again to sell abroad. What worked was one API with a simple mode, a flag (`error_on_requires_action`) that refuses payments needing another step. Removing the flag is the upgrade.

Limits: this is Stripe's view of its own product, and it admits that card-only merchants got a harder integration. If you accept only cards in one country, the simple mode is enough, but keep the intent and attempt tables.

### Money representation

Integer minor units plus ISO 4217 currency, with the exponent looked up, never assumed: JPY 0, USD 2, KWD and BHD 3. Never binary floats. Use wider precision (e.g. `numeric` or micro-units) for unit prices and FX rates, and round once at a defined point. Splitting 100 cents three ways gives 34, 33, 33: allocate remainders deterministically so that parts always add up.

## Pay-in flow end to end

1. Client gets a server-created payment (amount computed on the server from the order).
2. Card details go from the browser to the PSP's hosted fields; you receive a token.
3. Service writes payment + attempt + outbox row, commits, *then* calls the PSP.
4. Response is one of: success, definitive decline, action required (3-D Secure), or unknown.
5. On success, in one transaction: advance state, post ledger entries, emit an event.
6. Webhook arrives, possibly before step 4's response. Same transition function, so whichever comes second is a no-op.
7. PSP settles in a batch net of fees, one to several business days later. Reconcile.

Correctness detail: `payment-correctness.md`. Ledger entries: `ledger.md`.

## Pay-out flow

Paying sellers is the more dangerous direction: a duplicate pay-in is refundable, a duplicate pay-out is gone, particularly on instant rails.

- Reserve first: move `seller_payable -> payout_in_transit` in the ledger, then instruct the bank. On confirmation clear in-transit against cash; on failure reverse to payable.
- Pay from *settled* funds where possible. Paying before the PSP settles means you lend money; a rolling reserve (say 10% for 90 days) covers later chargebacks.
- Verify beneficiary changes out of band and hold the first payout after bank details change: account takeover aims at exactly this step.
- Four-eyes approval above a limit, daily caps per rail, and a global kill switch.
- Screen for sanctions; collect KYC before enabling payout.

## E-commerce workflow around the payment

Commerce has four areas, and payment touches each: **procurement** (supplier contracts, purchase orders, supplier invoices), **inventory** (stock, reservation), **platform** (catalogue, pricing, promotions, cart, order), **transportation** (shipments, proof of delivery, returns).

Sequence that works: reserve stock with a time limit -> authorise -> confirm order -> ship -> capture on shipment -> settle. Reasons: card rules generally expect physical goods to be charged at dispatch, and voiding an authorisation is cheaper than refunding.

**Where does order splitting go?** After payment authorisation and before fulfilment, in the order-management layer, because the buyer sees one order and one charge while warehouses see several shipments. The effect: one authorisation, several partial captures, partial refunds per shipment. Check that the PSP supports multiple captures; many default to one capture that releases the remainder. Where sellers differ, split accounting at order creation so each seller's share, commission and tax is fixed before shipping.

Failure to plan for: authorised but reservation expired. Either extend the reservation when payment starts, or void and tell the buyer. Never capture and hope. Cross-service coordination is a saga: `sd-consistency-transactions`.

## Sizing

Worked example, 1 M orders/day: average 1,000,000 / 86,400 = 11.6/s; at a 10x peak, 116/s. Each order: about 4 state writes, 6-10 ledger entries, 3-5 webhooks. So peak is roughly 116 x 10 = 1,160 ledger rows/s and 116 x 5 = 580 webhooks/s: one well-run relational primary copes. At 8 entries x 300 bytes including indexes, 1 M orders/day is 2.4 GB/day, 876 GB/year. Payments is a *correctness* problem long before it is a throughput problem; hot rows hurt first, not total volume.

PSP latency dominates: at 1.5 s per authorisation and 116/s, Little's law gives 174 calls in flight. Size connection pools and worker concurrency for that, and for 5x when the PSP slows down. Never hold a database transaction open during the call.

**Provider limits are part of sizing.** The same blueprint counts 5-10 Stripe events per payment, more than the 3-5 assumed above, and quotes a default of 100 API requests/s per account and 25/s per endpoint (2026; ask for your own limits). For 100,000 payments a day that is 500,000 to 1,000,000 events: on average up to 11.6/s, at a 10x peak 116/s. If a worker fetches the current object for every event, the webhook backlog alone passes the account limit and starves checkout. So limit the worker's rate below the quota, reserve a share for live payments, merge events for one object that arrive together, and skip event types you do not use.

## Availability and degradation

- PSP down: route *new* attempts to another provider; never move an attempt in `unknown`.
- Ledger down: stop captures and payouts, or accept into a durable queue with the state clearly pending. Do not take money you cannot record.
- Risk service down: choose per segment to fail open (small amount, known customer) or closed (payouts, new accounts), before the incident.
- Region loss: asynchronous replication loses the last committed payments. Use synchronous replication for the payment and ledger stores, or reconcile against the PSP by attempt ID before accepting traffic after failover.
- Deploys: state-machine changes must tolerate old and new code together; add states before anything writes them.

## What to monitor

| Signal | Why |
|---|---|
| Authorisation rate by PSP, issuer country, BIN, method | A 2-point fall is a real outage with no errors |
| Attempts in `unknown` over 5 and 30 minutes | Potential double or lost charges |
| Webhook lag (event time to processed) and signature failures | Provider delay, or a rotated secret |
| Ledger: sum of debits minus credits per currency | Must be exactly 0 |
| PSP receivable ageing | Money that should have arrived |
| Unreconciled value and count by age | The final safety net |
| Payout volume versus the usual range | Fraud or bug, catch it before cut-off |

## Real systems worth reading

### Nubank, 2017: issuer authoriser and customer shards

From the founders' [conference talk](https://www.infoq.com/presentations/nubank-architecture): 2.6 million customers, over 100 services, about 20 deployments a day. It began as a credit card issuer, and added its own general ledger and Mastercard authoriser before a bank account.

- **Authoriser apart from everything else.** A small set of services ran in several of its own data centres beside the card network's equipment, and could approve or decline with *no* cloud call and no database there. State lived in memory. Changes such as a new credit limit arrived through Kafka; a helper service wrote snapshots, and a new instance loaded the latest snapshot and replayed the log from that point. Stand-in processing by the network fell from about 1% of transactions to under 0.01%.
- **What that design must guard.** Replicas learn of each other's approvals through the log, so a lagging one can approve money that is already spent. Watch log lag as a money risk, and route one card to one replica where you can (the routing advice is ours, not the talk's).
- **Learning by going live early.** Scheme documents were incomplete, so they aimed for the network's tests as early as possible, ran a few test cards on the real network, then moved customers over in growing groups. Attacks (guessed card numbers, breached data) began on the first connection, before any card had been issued.
- **Scaling by copying the whole stack.** The first limits were database write throughput and batch jobs that grew from minutes to over a day. Sharding each database would have fixed only the first. As customers rarely interact, they cloned the entire environment, databases and Kafka included, and gave each clone a part of the customers. A small unsharded *global* layer maps outside identifiers (card, account) to a customer and shard. The app is routed once: login returns links that already point to the right shard.
- **The price.** Nothing can move until *every* external event can be routed, so the project pays only at the end: start well before you hit the limit. Their main regret was not stamping the customer ID on each database transaction from day one, which would have made splitting much easier. Company-wide questions then need a data lake that hides the shards.
- **Transfers between shards** cannot be one transaction. The sender's shard frees and takes the money, a single global service consumes all outgoing transfers and enforces idempotence, and the receiver's shard credits. A failed step is compensated.
- **Failure handling.** Failed messages go to a dead-letter store with error details, and an engineer replays them after the fix. When a downstream call keeps failing, the circuit breaker *pauses the consumer*, so an incident becomes queue lag instead of thousands of dead letters.

The transcript is automatic and garbled in places; it even seems to say that cloning the stack "didn't help", but the rest of the talk presents it as the design in use, so we read that as a transcription error.

### Monzo, 2016: split the answer from the follow-up

A [post](https://monzo.com/blog/2016/09/19/building-a-modern-bank-backend/) from just before full launch: three back-end developers at the start, about 150 services by then.

- The card network gets its answer within tens of milliseconds. Merchant details, push notification and even the entry in the customer's feed follow asynchronously, within a second in all. These steps may be late but never lost, so the queue had to be replicated, replayable and at-least-once: Kafka.
- Load balancing, retries of *idempotent* calls within a budget, connection reuse and canary routing sit in a local proxy (linkerd), not in each service, so any language can be used.
- Moving to Kubernetes cut production infrastructure to about a quarter of the former cost, partly because builds used spare capacity in place of dedicated machines. The baseline was wasteful, so do not expect the same.

Starting with services was a deliberate bet on many future teams. Nubank reports the opposite route: one service grew huge and took months to split. Neither proves that a small team should start with 100 services.

### Razorpay, 2020: known spikes in a payment gateway

Food vendors ran flash sales minutes before cricket matches of the Indian league, and the gateway saw up to 1,500 requests/s ([case study](https://newsletter.systemdesign.one/p/payment-gateway-architecture), 2024, a secondary account).

- **Autoscaling was too slow.** A new server needed about 4 minutes to become healthy. At 1,500/s that is 360,000 requests before help arrives. They estimated transactions ahead, scaled out beforehand with prebuilt images, and used autoscaling mainly to shrink afterwards.
- **Database connections ran out before the database did.** PHP processes cannot share a pool, so each held its own MySQL connection. ProxySQL beside each application instance pools and throttles them, with a direct MySQL connection as fallback.
- **Rate limit at the edge of each service**: Nginx as a sidecar with its own cache and one expiring counter per key and time window.
- **Bank routing by predicted success**, learned from recent results per external gateway.
- Load tests with k6, then profiling, repeated as a cycle.

What to change when you copy it. A fixed window lets through up to twice the limit around a boundary; use a sliding window or token bucket where the backend has no slack. A direct fallback removes the connection cap at the worst moment, so give it a small cap of its own. ProxySQL can cache query results: never for payment state, balances or idempotency keys. And limit by merchant, so one sale cannot use up the capacity of the others. Prewarming works because match times are known; surprise peaks need headroom and shedding of low-value traffic first.

### Shorter cases
- Grammarly, [billing and payments platform](https://www.grammarly.com/blog/engineering/billing-and-payments-platform/): a buyer of PSP services, not a bank. See `subscriptions-billing.md`.
- Paytm, [handling millions of transactions](https://paytm.com/blog/engineering/how-paytm-handles-millions-of-digital-transactions-safely-everyday/) (2022): MySQL's InnoDB clusters across data centres with a single leader and Paxos majority commit, sharded behind one logical database, and a consistency level chosen per use. No figures are given. **Source correction**: it presents a log-structured merge tree as caching writes in memory and flushing later; that is safe for payments only because such engines also write a durable log first.

### Not opened: check before quoting
- Airbnb, [avoiding double payments](https://medium.com/airbnb-engineering/avoiding-double-payments-in-a-distributed-payments-system-2981f6b070bb): idempotency as a shared library.
- Etsy, [scaling payments with Vitess, part 3](https://www.etsy.com/sg-en/codeascraft/scaling-etsy-payments-with-vitess-part-3--reducing-cutover-risk): sharding payment data and lowering cutover risk.
- Margo Bank, [choosing an architecture](https://medium.com/margobank/choosing-an-architecture-85750e1e5a03): core banking from scratch.
- Red Hat, [modern payments reference architecture](https://www.redhat.com/architect/portfolio/detail/12-integrating-a-modern-payments-architecture).
- Wise, [the TransferWise stack](http://tech.transferwise.com/the-transferwise-stack-heartbeat-of-our-little-revolution/); Addepar, [tech stack](https://medium.com/build-addepar/our-tech-stack-a4f55dab4b0d); Wealthsimple, [trading platform](https://medium.com/@Wealthsimple/engineering-at-wealthsimple-reinventing-our-trading-platform-for-scale-17e332241b6c).

Pattern across core-banking designs: append-only ledger, services around it, events for everything else, and one deliberate choice of consistency boundary (the account).

## How to learn payments

Go in this order: (1) one card payment end to end including its ledger entries; (2) your local bank rails; (3) clearing versus settlement and who holds risk; (4) disputes and reconciliation; (5) regulation for your role (money transmission or e-money, safeguarding, AML, PCI DSS). Good primary material: scheme rulebooks (Visa and Mastercard publish theirs), Nacha operating rules, central-bank and BIS/CPMI papers on payment systems, ISO 20022 message definitions, Glenbrook's book on US payment systems, and PSP developer docs, which describe real failure handling better than most articles. Institutions to place on the map for any country: regulator, central bank, commercial banks, non-bank providers, clearing networks, settlement systems.
