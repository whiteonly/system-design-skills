# Subscriptions and billing

## Subscription management model

Keep five concepts apart. Merging them is the root of most billing rewrites.

| Concept | Question | Notes |
|---|---|---|
| Catalogue (product, plan, price) | What can be bought? | Prices are immutable and versioned; new price = new row |
| Subscription | What did this customer agree to? | Points to price version, anchor, period, status |
| Entitlement | What may they use now? | Product code asks this, never the plan name |
| Invoice | What is owed for this period? | Immutable after finalisation; correct with credit notes |
| Payment | How was it collected? | One invoice, many attempts: `payment-correctness.md` |

```sql
CREATE TABLE subscription (
  id uuid PRIMARY KEY, customer_id bigint NOT NULL, price_id bigint NOT NULL,
  status text NOT NULL, -- trialing|active|past_due|paused|canceled
  anchor_day smallint NOT NULL CHECK (anchor_day BETWEEN 1 AND 31),
  timezone text NOT NULL,
  period_start timestamptz NOT NULL, period_end timestamptz NOT NULL,
  cancel_at_period_end boolean NOT NULL DEFAULT false, version int NOT NULL DEFAULT 0
);
CREATE TABLE invoice (
  id uuid PRIMARY KEY, subscription_id uuid NOT NULL REFERENCES subscription,
  period_start timestamptz NOT NULL, status text NOT NULL, -- draft|open|paid|void|uncollectible
  total_minor bigint NOT NULL, currency char(3) NOT NULL,
  UNIQUE (subscription_id, period_start)      -- a renewal can never bill twice
);
```

That last constraint is what makes the scheduler safe to rerun.

**Rules platform for many plans.** When plans vary by country, partner, bundle, device and experiment, `if plan == ...` spreads through every service. Move offer eligibility and plan behaviour into versioned data evaluated by a rules component: given attributes, return allowed SKUs and capabilities. Netflix wrote about [a rule-based platform for membership SKUs](https://netflixtechblog.com/building-a-rule-based-platform-to-manage-netflix-membership-skus-at-scale-e3c0f82aa7bc). Requirements for any such system: dry-run against the existing population, diff of affected customers, explanation of why a rule fired, effective dates, rollback. Below a few dozen plans a table is enough.

## Renewal scheduling

- Store the original anchor day. Someone who joins on 31 January renews 28/29 February, then **31** March. Computing from the previous date sticks at 28.
- Compute periods in the customer's or contract's timezone, store UTC.
- Pick due rows with `FOR UPDATE SKIP LOCKED`, create the invoice, advance the period in the same transaction, then charge asynchronously.
- Finalise with a short delay (about an hour) for usage to arrive.

Sizing: 10 M monthly subscribers = 333,333 renewals/day if evenly spread; over a 4-hour window, 333,333 / 14,400 = 23/s. If everyone bills on the 1st, the same window needs 10,000,000 / 14,400 = 694/s, which strains PSP limits and issuers. Use sign-up anniversaries or spread within the day. Large bursts from one merchant also get worse approval.

After an outage, catch up at a limited rate, and do not raise several periods' charges at once without notice to customers.

## Proration

Upgrade from $30 to $60 on day 15 of a 30-day period: credit unused 30 x 15/30 = $15, charge remaining 60 x 15/30 = $30, net $15 now. Decide explicitly:

- Second or day precision (day is easier to explain).
- Charge now, or add to next invoice. Upgrades now, downgrades at period end is the usual low-abuse choice.
- Whether switching interval (monthly to annual) resets the anchor.
- Credits as customer balance, not cash refund.
- Tax follows each line; discounts prorate too.

Always offer a preview endpoint using the same code path, and pass the preview's timestamp into the commit so that amounts agree.

## Failed payments and dunning

Renewal fails for expired cards, insufficient funds and issuer risk rules; much of it is recoverable, called involuntary churn.

1. Before: account updater, network tokens, expiry reminders, backup method.
2. Classify the decline. Hard: stop and ask for a new card. Soft: retry on a spread schedule such as days 1, 3, 5, 7, 14, moved toward likely paydays, within network retry limits.
3. Status `past_due` with a grace period; keep access for low marginal cost products.
4. Message with a one-click update link, through several channels.
5. End: cancel, downgrade or mark uncollectible. Never retry for ever.

Idempotency key = `invoice_id + attempt_number`, where the attempt row is written first. A key built from the run date double-charges after midnight. When a customer updates a card, retry the open invoice at once, taking the same lock as the scheduler.

Customer cancels while a retry is scheduled: void open invoices per policy, and check status inside the charging transaction.

## Usage-based billing

```
events (idempotent id, customer, meter, qty, event_time) -> dedupe -> durable log -> aggregate per period
   -> rating (price version, tiers, commitments) -> invoice lines        raw events kept for audit
```

- Usage events are money: at-least-once with a stable event ID, never fire-and-forget telemetry. Retain dedupe keys through the billing period plus lateness.
- Late events: watermark, then either bill next period as an adjustment or reopen the draft. State it in the contract.
- **Graduated** versus **volume** tiers. 1,500 units with first 1,000 at $0.10, then $0.08: graduated = 100 + 40 = $140; volume = 1,500 x 0.08 = $120. Volume pricing can make more usage cheaper: 1,000 units cost $100, but 1,001 cost $80.08.
- Prepaid credits: burn down with a hold for long jobs, ordered by expiry. Real-time limits use an approximate counter; the invoice uses the exact aggregation.
- Keep raw events and rating version so any invoice line can be recalculated and explained.
- Reconcile product-side usage with metered usage daily; missing events are lost revenue that no one reports.

## Entitlements and provider sync

Drive access from your own entitlement table, updated from subscription events, cached near the product with a short expiry. If billing is down, keep serving the last known entitlement: do not lock out paying customers. With an external billing provider, treat its webhooks as hints and resync by periodic listing.

App stores (Apple, Google) own the subscription for in-app purchases: verify their server notifications, map to the same entitlement, and prevent a customer subscribing by both web and store.

## Accounting and tax

- Cash is not revenue. A $120 annual plan paid today: debit cash 120, credit **deferred revenue** 120, then recognise $10 a month (ASC 606 / IFRS 15).
- Invoices need gap-free numbering in some countries: assign at finalisation, transactionally.
- Compute tax at invoice time with location evidence stored; rates change, so keep the rate used.
- Finalised invoices are corrected through credit notes.

## Build or buy billing

Buy (Stripe Billing, Chargebee, Zuora, or open source such as Lago or Kill Bill) while your pricing fits it. Build the entitlement layer and event capture yourself in every case, as they couple to your product. Build the rating engine when pricing is a differentiator, or percentage fees at your volume exceed a team's cost.

**Example of the split.** [Grammarly](https://www.grammarly.com/blog/engineering/billing-and-payments-platform/) (undated post, over 30 million daily users) built the layer around the money and bought the rest. In-house: packaging, billing models, prices and promotions with eligibility, payment method screens, routing and retries over several PSPs and orchestrators, and self-service tools so other teams can configure offers. Bought: tax, accounting and invoicing compliance. Useful points for a similar design:
- Local payment methods and local acquiring can require your own legal entity in a country, so expansion is a legal project as much as an integration.
- Optimistic locking guards concurrent changes to one subscription; an outbox, idempotent consumers and a dead-letter queue guard the messages.
- Every internal product calls billing, so rate-limit per calling service: one faulty caller must not stop payments for all.
- Alerts come in two kinds: technical (a PSP is unreachable) and business (authorisation rate moved unusually). The second catches failures that raise no error.

The post lists patterns and gives no volumes, incidents or results, so it supports the shape and not a sizing.

## Billing monitoring

Renewals due versus invoiced (should reach 0 by day end); renewal approval at first attempt and after dunning; recovered revenue; invoices stuck in draft or open; usage lag and late-event share; invoice total anomalies against the customer's own history before sending; active subscribers without entitlement and the reverse; upcoming mass renewal days.

| Failure | Cause | Prevention |
|---|---|---|
| Billed twice after rerun | No unique period key | Constraint above |
| Price change hit old customers | Mutable price row | Versioned prices, explicit migration |
| Cancelled user charged | Cached status in the scheduler | Recheck under lock |
| 100x invoice | Unit mismatch in meter | Bounds check, hold outliers for review |
| Bills drift earlier | Adding 30 days instead of a month | Anchor-based calendar arithmetic |
