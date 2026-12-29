---
name: sd-payments-fintech
description: "Design systems that move or record money: card and bank payments (ACH, SWIFT, UPI, instant), wallets, QR, FX, ledgers, PSP webhooks, reconciliation, refunds, disputes, fraud, PCI scope, subscription billing, stock exchanges, crypto custody. Use for customers charged twice, balances that do not add up, integrating Stripe or Adyen, paying sellers, storing cards, a payment stuck after a timeout, or matching orders. For sagas use sd-consistency-transactions; for generic idempotency and retries, sd-reliability. Not investment advice."
---

# Payments and fintech system design

Money systems differ from other systems in three ways: a duplicate or lost operation is a financial loss, part of the state lives at companies you do not control, and facts can change weeks later (returns, chargebacks). Correctness, evidence and reconciliation come before throughput. Give system design, not investment, legal or audit advice.

## How to work a problem here

1. **Draw where the money is.** For each step ask which bank account holds it, who owes whom, and who loses if the payment reverses. Most design errors are visible here before any box is drawn.
2. **Fix your role.** Merchant, marketplace, PSP, bank, wallet, broker or exchange? Who is merchant of record? Holding other people's money triggers licensing and safeguarding, so flag it for counsel early.
3. **Pin down the rail.** Push or pull, reversible for how long, how you learn the outcome, cut-offs, limits, countries, currencies. The rail dictates the state machine.
4. **Get numbers.** Payments/s at peak, average amount, share of volume on the largest account, acceptable delay to payout. Volume is usually modest: 1 M/day is about 12/s. One hot row or a slow PSP hurts first.
5. **Write the ledger entries** for success, partial refund, chargeback, failed payout. If they do not balance, the design is incomplete.
6. **Write the state machine including `unknown`.** Then walk a crash and a timeout through every external call.
7. **Give each hop a duplicate guard** and name the unique constraint that enforces it.
8. **Design reconciliation with the flow**, not after launch. State which report proves each account.
9. **Only then** discuss scale, second PSP, regions.
10. **Limit damage**: caps, approvals, holds, kill switch, especially on payouts.

If the user gives little context, assume a merchant or marketplace using a PSP with hosted fields and one relational database. State the assumption and proceed.

## Non-negotiables

- Integer minor units with currency; exponent looked up by currency.
- Append-only double-entry ledger; balances derived or updated in the same transaction.
- Commit the attempt *before* calling out; a timeout means `unknown`, never `failed`.
- Never send an unresolved attempt to another provider.
- Verify webhooks on raw bytes, store, return 2xx, process asynchronously, tolerate reordering.
- Browser redirects and client messages are not proof of payment.
- Never store CVV after authorisation; keep PANs out of your systems by default.
- Amounts are computed on the server.

## Decision guide

**How to accept cards**

| Situation | Choose | Flip when |
|---|---|---|
| Normal online business | One PSP, hosted fields or redirect | Approval, cost or outage risk at volume justifies a second PSP |
| First version, few products | Hosted checkout page, webhooks and ledger as usual | You need your own flow or saved cards |
| Tempted to process cards yourself | Interchange-plus pricing, local acquiring, second PSP first | Very large volume, or payments is the product |
| Need PSP portability | Network tokens or a third-party vault | You are the PSP: build a vault |
| Marketplace paying sellers | PSP's platform product (split + payouts + KYC) | Margins and scale justify your own licence and ledger-led payouts |
| Physical goods | Authorise at order, capture at shipment | Digital delivery: capture at once |

**Which way to move bank money**

| Need | Choose | Watch |
|---|---|---|
| Pull recurring, low cost | ACH / SEPA direct debit | Returns for weeks; hold funds |
| Pay out in seconds | Instant rail | Irrevocable; prefund weekends |
| Large value, final | RTGS wire | Approval controls |
| Cross-border | Local payout partner first, SWIFT where there is none | Fees deducted en route, screening delays |

**Where to keep balances**

| Situation | Choose |
|---|---|
| Up to thousands of postings/s | Relational DB, one posting function, conditional update |
| Hot account receiving credits | Asynchronous roll-up or batching; then sub-accounts |
| Hot account being debited with a floor | Serialise per account; reserve and post in batches |
| Beyond one primary | Shard by owner with in-transit accounts, or a purpose-built ledger database |
| Database, queues and batch jobs all at their limit, customers mostly independent | Clone the whole stack per customer group, with a small global routing layer |

**A call to a provider failed: may I retry?**

| What happened | Do |
|---|---|
| Never sent (connection refused) | Retry or fail over |
| Definitive soft decline | Retry later within scheme limits; other PSP only for technical declines |
| Hard decline | Stop |
| Timeout or 5xx after sending | Same key again within its retention, or query; block new attempts |
| Key may have expired | Look up by your reference first |

**Reconciliation speed**: daily batch always; add near-real-time comparison when payouts are irrevocable or loss per hour matters.

**Matching engine**: single-threaded, sequenced, deterministic. Microsecond techniques (shared memory, pinning, kernel bypass) only if members compete on latency; a crypto or internal venue does well with a replicated log and milliseconds.

**Blockchain**: only if several mutually distrustful parties must write shared state, or customers demand assets on chain. Otherwise use a ledger table.

## Reference map

| File | Read when |
|---|---|
| `references/architecture.md` | Designing a payment system end to end: actors, build or integrate, one model for all payment methods, pay-in, pay-out, data model, e-commerce flow, sizing with provider limits, degradation, flash sales, real systems (Nubank, Monzo, Razorpay), learning path |
| `references/card-payments.md` | Authorisation, capture, clearing, settlement, ISO 8583, declines, fees, 3-D Secure, stored cards, Apple Pay, Google Pay |
| `references/bank-rails.md` | ACH files and returns, wires, SWIFT and ISO 20022, FedNow/RTP/SEPA, UPI |
| `references/payment-correctness.md` | Double charges, idempotency, state machines, timeouts, webhooks, multi-PSP failover, testing |
| `references/ledger.md` | Double-entry schema, posting SQL, holds, worked entries, hotspot accounts, scaling |
| `references/reconciliation.md` | Matching records, breaks, cut-offs, suspense, batch or streaming |
| `references/refunds-disputes-fraud.md` | Refund races, chargebacks, evidence, fraud engine, thresholds, card testing |
| `references/pci-scope.md` | Handling card data, SAQ choice, tokenisation, vault design, leaks |
| `references/subscriptions-billing.md` | Plans, renewals, proration, dunning, usage metering, entitlements |
| `references/wallets-qr-fx.md` | Stored balances, QR and scan to pay, currency conversion, quotes, FX exposure |
| `references/blockchain-wallets.md` | Key custody, deposits, withdrawals, stablecoins, Web3 claims |
| `references/stock-exchange.md` | Matching engine, sequencer, order types, stop-loss, low latency, ring buffers, FIX/ITCH/OUCH, gateway fairness, market data, brokers |
| `references/sources.md` | All source links; search by company or topic |

A typical "design a payment system" needs `architecture.md`, `payment-correctness.md` and `ledger.md`; add the rail in question. Do not load everything.

## Going deeper

| Level | Where |
|---|---|
| 1 Concept | Decision guide here; first sections of each file |
| 2 Mechanism | Lifecycle and flow sections (`card-payments.md`, `bank-rails.md`, exchange "Order life") |
| 3 Implementation | Schema and posting SQL (`ledger.md`), attempt protocol and webhook code (`payment-correctness.md`), matching code (`stock-exchange.md`) |
| 4 Production | "Failure modes" and "monitoring" sections in every file |
| 5 Primary sources | Below |

At level 5, open sources rather than rely on memory: Visa and Mastercard core rules and interchange tables, Nacha rules, ISO 20022 message guides, EMVCo specifications, PCI SSC documents and FAQs, NPCI circulars, Swift docs, PSP docs, TigerBeetle and Aeron source, LMAX Disruptor paper, and the engineering posts in `references/sources.md`.

Fees, limits, deadlines and thresholds change often. Before a user relies on one, check the current official document. Say which facts you verified, with a link, and which are recalled. Open questions worth exploring: programmable or tokenised settlement money, cross-border linking of instant schemes, liability for push-payment scams, payments initiated by AI agents, fairness in cloud exchanges.

## Common mistakes

- Generating the idempotency key per click or per retry, so that it never matches.
- Assuming that a provider remembers keys for ever.
- Updating a wallet balance and a ledger in two steps.
- Treating PSP success as cash received, with no receivable account.
- One status column covering payment, refund and dispute.
- Applying webhooks in arrival order.
- Reading balances from a replica before a debit.
- Holding a database transaction open across a PSP call.
- Regenerating a bank file after an upload timeout.
- Counting only errors: approval-rate drops raise no exception.
- Sharding the ledger early while one hot merchant row is the actual limit.
- Using calendar-day equality in reconciliation, or widening tolerance until breaks vanish.
- Protecting checkout but not bank-detail changes and payouts.
- Believing that a PSP removes PCI duties entirely.
- Describing a stop price as a guaranteed sale price.
- Using "no disk" in an exchange design without replication.
- Numbering new orders and cancels in separate streams, which loses their relative order.
- Hard-coding how many days an authorisation lasts, or shipping on authorised as if captured.
- Letting webhook workers use up the PSP's API quota that checkout needs.
- Relying on autoscaling for a sale whose start time is known.
- Making a card approval wait for enrichment, notifications or the feed.
- Leaving the customer ID off ledger rows and events, which makes later sharding a rewrite.
- Replaying late payments by arrival order when fees or interest depend on business date.

## Related skills

- `sd-consistency-transactions`: sagas, isolation levels, outbox theory, distributed transactions.
- `sd-reliability`: generic idempotency, retries, circuit breakers, failover.
- `sd-security-identity`: authentication, encryption, key management, secrets.
- `sd-messaging-events`: queues and streams carrying payment events.
- `sd-databases`, `sd-data-scaling`: engine choice, partitioning, sharding.
- `sd-api-design`: public API and webhook contracts.
- `sd-observability`: alerting and SLOs.
- `sd-ml-systems`: training and serving fraud models.
- `sd-interview`, `sd-case-studies`: interview format, whole-company studies.
