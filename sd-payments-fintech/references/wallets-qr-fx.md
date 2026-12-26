# Stored-value wallets, QR payments and foreign exchange

Device wallets (Apple Pay, Google Pay) are in `card-payments.md`; blockchain wallets are in `blockchain-wallets.md`.

## Stored-value wallet design

A stored-value wallet (PayPal balance, Paytm, a gift balance) is an IOU: a liability in your ledger backed by money in a bank.

| Operation | Ledger | External movement |
|---|---|---|
| Top up | Debit PSP or bank receivable, credit wallet | Pay-in |
| Wallet to wallet | Debit A, credit B | None: instant and nearly free |
| Pay a merchant on the platform | Debit wallet, credit merchant payable | None until payout |
| Withdraw | Debit wallet, credit payout in transit | Pay-out |

- Bank model: each bank keeps its own accounts, so a transfer between banks is two ledger updates plus interbank settlement later. Within one provider it is a single transaction. That is why closed networks feel instant.
- **Safeguarding**: keep customer funds apart from company money and check daily that customer liabilities do not exceed safeguarded cash. Holding balances usually needs a licence (money transmitter, e-money) or a partner bank with accounts "for the benefit of" users. When a partner holds the cash, you still need your own per-user ledger that reconciles with theirs every day.
- Balance classes with different rules: cash, promotional (expires, cannot be withdrawn), pending. Use separate accounts and a fixed spending order.
- Top-ups by card or ACH can be reversed after the money is spent: hold periods, limits by verification tier, negative-balance handling.
- Double spend: conditional debit in the ledger, never read-then-write (`ledger.md`).
- Limits per day and month by KYC tier are counters updated in the same transaction as the debit.

## QR code payments

### Four combinations

| | Static code | Dynamic code |
|---|---|---|
| **Merchant-presented** (customer scans; pushes money) | Printed sticker with merchant ID; customer types the amount. Cheap, suits stalls. Risk: sticker swapped by a thief; merchant must check receipt | Generated per order with amount and reference. Best for tills; reconciles itself |
| **Consumer-presented** (merchant scans; pulls money) | Fixed account code. Unsafe for payment, as anyone with a photo could be charged; used for identity or low-risk closed loops at most | One-time token refreshed in under about a minute. Fast lanes, transit |

Many schemes follow the EMVCo merchant-presented format: tag-length-value text where tag `01` is `11` for static or `12` for dynamic, `53` currency (numeric), `54` amount, `58` country, `59` merchant name, `62` additional data such as bill number, and `63` a CRC-16 over everything before its value. A CRC detects misreading, not tampering: put a signature or a server-side reference in the code where authenticity matters.

### Scan-to-pay flow

Merchant side: till totals the basket -> asks its PSP for a code for order X and amount Y -> PSP stores a session `(code_id, merchant, order, amount, expires_at, status=open)` and returns a URL or payload -> till displays it. This should take under a second.

Customer side: app scans -> resolves the code with the PSP and shows merchant and amount *from the server* -> customer approves with PIN or biometrics -> wallet provider debits the customer -> PSP marks the session paid -> notifies the merchant.

**Source correction.** The described flow has the app tell the PSP that the user has paid. A client message must never be the proof: the wallet's *server* authorises the debit and confirms it to the PSP over an authenticated channel.

Design points:
- Mark paid with `UPDATE ... SET status='paid' WHERE code_id=$1 AND status='open' AND expires_at > now()`: two friends scanning one code must not both pay. Debit and marking must be tied by a hold: reserve funds, claim the code, then post; release if the claim fails.
- The till needs push plus polling fallback, and an explicit "check status" button. Fake payment screenshots are a common scam, so staff should rely on their own device (many Indian merchants use a speaker box).
- Expiry racing payment: define a grace rule, or refund automatically.
- Consumer codes: derive from a per-device secret and time, like TOTP, so they work offline; include a counter, accept once, restrict amount without a PIN.
- Watch URL payloads: a QR is an untrusted link. Apps should accept only known schemes and hosts.

Monitor: time from scan to merchant notification, sessions paid after expiry, duplicate claims, static-code merchants whose receipts suddenly stop (swapped sticker).

## Foreign exchange payments

The buyer pays USD 100 and the seller wants EUR. No dollar becomes a euro: the provider takes dollars into its USD account and pays from its EUR account, buying euros separately to refill. Payment and conversion are decoupled, which lets a provider net flows: if customers swap $1.0M to euros and the equivalent of $0.8M back, only $0.2M has to be bought.

Market layers: **retail** (customers, provider's own pools, bought in advance) -> **wholesale / interbank** (banks and FX providers trade aggregated flow) -> **top-tier dealers and venues** with deep liquidity. Each layer adds spread; aggregation is what buys a better price.

### FX in the ledger

Customer quote 0.8800, provider's own cost 0.8850:

| Step | Debit | Credit |
|---|---|---|
| Receive USD | Cash USD 100.00 | FX position USD 100.00 |
| Owe seller | FX position EUR 88.00 | Seller payable EUR 88.00 |
| Hedge: sell USD | FX position USD 100.00 | Cash USD 100.00 |
| Hedge: buy EUR | Cash EUR 88.50 | FX position EUR 88.50 |
| Take margin | FX position EUR 0.50 | FX revenue EUR 0.50 |

Each currency balances alone, and the position accounts show exposure at any moment. Never write one entry "USD 100 = EUR 88".

### Quotes and rates

- Store `quote_id, pair, side, rate, cost_rate, expires_at, amount cap`. Payment refers to the quote; the server recalculates the target amount.
- A locked quote is a **free option** given to the customer: they execute when the market has moved in their favour. Limit by short validity (30-60 s retail; longer costs more), size caps, market-move cancellation and widening at weekends.
- Rate as a decimal with stated base and quote currency. Inverting a rounded rate loses money: 1 / 0.88 = 1.13636..., so rounding to 1.14 changes $100 worth of euros (88 x 1.14 = 100.32) by 32 cents. Keep one direction as canonical.
- Rounding is per currency exponent; JPY has no decimals.
- Rate source down: stop quoting past a staleness limit rather than using yesterday's rate.

### Settlement and risk

- Spot trades generally settle T+2 (USD/CAD T+1); weekends and *both* countries' holidays apply. Paying sellers at once therefore needs prefunded balances.
- **Settlement risk**: you deliver one currency and the counterparty fails before delivering the other. CLS settles payment-versus-payment for eligible currencies.
- Hedge when the net position passes a threshold instead of per payment. Example: threshold $250k and daily volatility 0.6% means a one-standard-deviation day costs $1,500.
- Some currencies are restricted (INR, BRL, CNY onshore): local partners, purpose codes and documentation.
- Refund: at the original rate or today's? Promise the buyer their original currency amount, and book the difference as FX gain or loss.
- **Dynamic currency conversion** at the till charges in the buyer's home currency at the acquirer's rate: disclose it, let the buyer decline.

Monitor: net open position per currency versus limit, realised margin versus quoted, quote staleness and expiry rejects, prefunding forecast by currency, hedge failures.
