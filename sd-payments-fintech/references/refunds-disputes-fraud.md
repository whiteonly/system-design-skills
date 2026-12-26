# Refunds, disputes and fraud controls

## Refund design

A refund is a new payment in the opposite direction with its own state: `requested -> submitted -> succeeded | failed`. "Succeeded" at the PSP can later become failed (closed account), so keep listening.

- **Void before capture, refund after.** Voids are quicker and usually free.
- Guard in the database: `refunded + pending_refunds + new <= captured`, checked under the payment row's lock. Two support agents clicking together is the usual race.
- Caller supplies a refund request ID with a unique index. "Same amount" is no duplicate test: two items at one price are legitimate.
- Refund to the original instrument. Refunding a card payment by bank transfer enables laundering, and a later chargeback pays the customer twice.
- Funding: refunds come from your PSP balance. If sales fall, refunds may fail for lack of balance, so monitor and top up.
- Block or flag refunds while a dispute is open.
- FX refunds: decide whether the customer gets the same original-currency amount (usual) and who absorbs the rate change.
- Marketplace: reverse commission and tax in proportion, with rounding so that partial refunds sum to the whole.

## Dispute lifecycle

`fraud alert / inquiry -> chargeback (funds pulled + fee) -> accept or represent with evidence -> won | lost -> pre-arbitration / arbitration`

Cardholders commonly have around 120 days, longer for undelivered services; response windows are days to weeks, and PSPs shorten them. Store the PSP's `evidence_due_by` and alert well ahead: missing it is an automatic loss.

| Reason family | Evidence that matters |
|---|---|
| Fraud / not recognised | 3DS result, device and IP history, earlier undisputed orders on the same device/account |
| Not received | Carrier proof of delivery to the verified address, access logs for digital goods |
| Not as described | Listing at purchase time, messages, return policy accepted |
| Cancelled recurring | Terms, consent timestamp, reminder, cancellation log, usage after |
| Duplicate / amount | Two separate orders, receipts |

Collect this at checkout time; it cannot be rebuilt after three months. Fight only when `P(win) x amount > handling cost`: $40 at a 25% win chance is worth $10.

Prevention is worth more: clear statement descriptor, easy cancellation, quick refunds, pre-dispute alert services that let you refund before a chargeback is counted. Ledger entries for disputes: `ledger.md`.

**Network monitoring.** Visa's VAMP combines reported fraud and disputes over settled card-not-present sales. Visa's [fact sheet](https://corporate.visa.com/content/dam/VCOM/corporate/visa-perspectives/security-and-trust/documents/visa-acquirer-monitoring-program-fact-sheet-2025.pdf) (checked December 2026) sets the merchant "excessive" line at 1.5% in the US, Canada, EU and Asia-Pacific from 1 April 2026, with at least 1,500 fraud and dispute cases a month; acquirers have lower limits, so yours may act sooner. One payment can count twice (fraud report and dispute). Example: 300 fraud reports + 500 disputes over 40,000 sales = 800 / 40,000 = 2.0%, over the ratio, but under the count floor. Thresholds change; check them.

## Fraud types and controls

| Attack | Signature | Control |
|---|---|---|
| Card testing | Bursts of small authorisations, many BINs or sequential numbers, high declines | Bot protection, velocity per IP/device/BIN, block before the PSP call, no guest endpoint that reveals decline reasons |
| Stolen card | New account, mismatched country, resaleable goods, rushed delivery | Scoring, 3DS, manual review, delayed shipping |
| Account takeover | New device + changed email/bank + payout | Step-up, cooling-off, notify old contact |
| Friendly fraud | Genuine buyer disputes | Evidence, descriptors, block repeat abusers |
| Refund/promo abuse | Many accounts sharing device, address or card | Entity graph, per-identity limits |
| Merchant fraud | Sudden volume, own cards, no deliveries | KYB, reserves, delayed payout, category checks |
| Authorised push scam | Victim sends willingly | Payee name check, warnings, delay for first large payee |
| Money laundering | Structuring, rapid pass-through | Transaction monitoring, reports as law requires |

## Fraud engine architecture

```
payment -> feature fetch (online store, p99 < 20 ms) -> rules -> model -> decision -> approve | 3DS | review | block
                       ^                                              |
      stream counters (events) <---- outcomes, disputes, labels <-----+
```

- Decision budget 50-150 ms. Set a deadline and a per-segment default when it expires.
- **Rules** respond in minutes and explain themselves; **models** generalise. Use both. Run new rules in shadow, then on a small share, each with an owner and an expiry date.
- Velocity counters: sliding counts by card fingerprint, device, IP, email over 1 minute, 1 hour, 1 day. Increment *before* the decision, counting attempts and not only approvals, or a parallel burst sees zeros.
- Labels arrive weeks late and only for approved payments. Let a small random share of would-be blocks through (within a loss budget) to measure false positives.
- Log features and version with each decision; retraining from later-computed features leaks the future.
- Money limits are a hard backstop independent of the model.

### Choosing the threshold

Block when expected fraud loss exceeds expected lost margin. For a $100 order with $20 margin, and fraud costing $80 goods + $15 fee = $95: block if `p x 95 > (1 - p) x 20`, i.e. p > 20 / 115 = 17.4%. A digital product with $90 margin and the same $15 fee on $10 cost gives p > 90 / (90 + 25) = 78%, except that the dispute-ratio limit then becomes the binding constraint. Between approve and block, use 3DS or review; challenge costs some abandonment but shifts liability.

False declines typically cost more than teams believe since nobody complains: sample them.

## Risk monitoring

Fraud and dispute rate by *sale month* (cohort) not by arrival month; approval, challenge, review and block share by segment; decline rate per BIN per minute (card testing alarm); feature-store freshness; decision timeouts and what defaulted; refund rate per agent; refunds failed; time left on open dispute evidence; VAMP-style ratio projected to month end.

Common failures: blocking by country alone; a rule disabled during an incident and never restored; a review queue bigger than its staff, so orders age out; scoring at checkout but not at payout, bank-detail change or gift-card redemption.
