# Card payments

Contents: lifecycle, authorisation, capture, clearing and settlement, messages, declines and retries, fees, 3-D Secure, stored credentials and tokens, Apple Pay and Google Pay, failure modes, monitoring.

## Card payment lifecycle

| Stage | Meaning | Money moved? | Undo with |
|---|---|---|---|
| Authorise | Issuer approves and places a hold on available credit or balance | No | Reversal / void |
| Capture | Merchant says "collect this much" (up to the authorised amount, sometimes more) | No | Void before the batch is sent, otherwise refund |
| Clear | Final transaction record goes acquirer -> network -> issuer, with interchange computed | No | Refund / dispute |
| Settle | Net positions paid between issuer and acquirer | Yes | Refund (a new, opposite transaction) |
| Fund | Acquirer or PSP pays the merchant, net or gross of fees | Yes | - |

**Dual message** (typical credit): authorisation and clearing are separate. **Single message** (PIN debit, ATM): one request authorises and clears. Do not design a capture step into a method that lacks one.

### Authorisation flow

Terminal or gateway -> acquirer processor -> network -> issuer processor -> decision -> back the same way. Typically well under two seconds online. The issuer checks card status, CVV or cryptogram, available funds, velocity and fraud score. If the issuer is unreachable the network may answer for it (**stand-in processing**), so an approval can come from a party that never checked the balance. An issuer should track its stand-in rate as an availability metric: Nubank reported about 1% before running its own authoriser and under 0.01% after (2017, details in `architecture.md`).

Holds lapse. Validity depends on network, merchant category and whether the customer or merchant started it: from a few days to about a month. Store `authorization_expires_at` from the PSP and either capture before it or re-authorise. Capturing late may still work but risks a dispute and higher interchange. Do not hard-code a number of days: the [Stripe blueprint](https://newsletter.systemdesign.one/p/design-a-payment-system) alone gives 7 days in one place, 5-10 in another, and for Visa 10 for normal e-commerce and 31 for lodging. Read the deadline from the provider's response per payment, and let a job alert before it and mark the hold `expired` after it.

**Source correction**: the blueprint describes Stripe's `succeeded` as authorised *or* captured. With manual capture an authorised PaymentIntent is `requires_capture`; `succeeded` means captured. Treating them as one ships goods against a hold that can still lapse.

- **Incremental authorisation** raises the hold (hotels, car hire). Not all issuers or categories.
- **Partial approval**: a prepaid card approves 30 of 50. If you ignore the approved amount you ship underpaid goods.
- **Zero-amount verification** checks a card for storage. Prefer it to a 1.00 charge and refund.

### Capture, clearing and settlement flow

Merchants or PSPs batch captures to a daily cut-off. The network matches records, applies interchange, computes each member's *net* position, and instructs settlement through its settlement bank. Members do not pay each other transaction by transaction.

**Source correction.** The source shows issuers confirming the files and transferring money directly to acquirers. In practice the network debits and credits members' net amounts through a settlement bank, normally without per-file issuer approval; disagreements go through the dispute process after the money has moved.

## ISO 8583 essentials

Message type = version, class, function, origin. `0100/0110` authorisation request/response, `0200/0210` financial, `0220/0230` advice, `0400/0410` and `0420/0430` reversal, `0800/0810` network management (echo, sign-on, key exchange). A bitmap marks which fields are present.

| Field | Content | Use |
|---|---|---|
| 2 | PAN (or token) | Routing by BIN |
| 4, 49 | Amount, currency | |
| 7, 11 | Transmission time, trace number (STAN) | Matching a request to its response |
| 37 | Retrieval reference number | Support and dispute lookup |
| 38 | Approval code | Printed on receipts, needed for some captures |
| 39 | Response code | `00` approve, `05` do not honour, `51` insufficient funds, `54` expired, `91` issuer unavailable |
| 55 | EMV chip data | Cryptogram check |

Each network has its own dialect; use a library with a per-network spec. Unlike with HTTP, an issuer or processor connects *out* to the network's device over a few long-lived TCP connections and multiplexes requests on them. Expect gaps between the document and the wire (text encoding, for example), so make the parser declarative and easy to change during a test window. **Timeout rule:** if an authorisation request gets no answer, send a reversal (repeat the advice until acknowledged), because the issuer may have placed a hold. A late approval after you gave up must also trigger a reversal.

## Declines and retries

| Class | Examples | Action |
|---|---|---|
| Hard | Stolen, closed account, invalid number | Never retry; ask for another card |
| Soft, funds | Insufficient funds, limit | Retry later, spread over days |
| Soft, technical | Issuer unavailable, timeout with *confirmed* no-charge | Retry shortly, or other acquirer |
| Authentication needed | Soft decline requesting SCA | Repeat with 3-D Secure |
| Unknown | Your call timed out | Query, do not retry with a new key |

Networks charge fees for excessive reattempts and forbid retrying some codes; limits are per card over a rolling 30 days and change, so check the scheme's current rules. Honour the merchant advice code when present.

## How card fees work

Merchant discount = **interchange** (to the issuer) + **scheme fees** (to the network) + **acquirer/PSP markup**.

Illustrative US online credit sale of $100.00, rates invented for the arithmetic except the scheme-fee shape:

| Component | Rate | Amount |
|---|---|---|
| Interchange | 1.80% + $0.10 | $1.9000 |
| Scheme fees | 0.14% + $0.0195 | $0.1595 |
| Acquirer markup | 0.20% + $0.05 | $0.2500 |
| **Total** | | **$2.3095** |
| Merchant receives | | $97.6905, i.e. $97.69 |

The issuer sends 100.00 - 1.90 = $98.10 through the network. So the network earns the smallest slice per payment but takes no credit risk and applies it to enormous volume, plus cross-border, processing and value-added service fees. The issuer earns the largest slice because it funds the purchase before the cardholder repays, bears default and much of the fraud, and pays for rewards and servicing.

**Do networks charge the same interchange to all merchants?** No. It varies by region, card product (rewards, corporate), merchant category, entry mode, data supplied (tokens, level 2/3 data), and negotiated programmes for very large merchants. The EU caps consumer interchange at 0.2% debit and 0.3% credit; US regulated debit is capped at 21 cents + 5 bps plus an eligible 1-cent fraud adjustment (under litigation: check current status).

**Source correction.** The 0.11% assessment quoted in the source is old; third-party schedules now list about 0.14% for US Visa credit and 0.13% for debit, plus about $0.0195 per credit authorisation. Assessments are billed to the acquirer (and issuers pay their own fees), then passed on to merchants. Rates change most years, so model them as effective-dated data.

**Pricing model for a merchant.** Blended (2.9% + $0.30) is simple: $3.20 on $100, but 0.145 + 0.30 = $0.445 on $5, which is 8.9%. Interchange++ is transparent and cheaper at volume, but each payment's cost is known only at clearing, so accrue an estimate and true it up. Low tickets call for batching charges, wallets or bank rails.

**Source correction**: the [blueprint](https://newsletter.systemdesign.one/p/design-a-payment-system) splits a 2.9% + $0.30 fee on $100 into about $2.05 interchange, $0.16 scheme and $0.70 PSP markup. That adds up to $2.91, but the fee is $3.20. With the first two figures the PSP's share before its own costs is $0.99. Check that a fee model sums to what was charged before using it for pricing.

Cost levers, in rough order: correct merchant category, local acquiring for foreign cards, network tokens, level 2/3 data for corporate cards, capture within the time limit, debit routing where law permits a choice, least-cost PSP routing.

## 3-D Secure and SCA

3DS2 sends device and order data to the issuer, which returns **frictionless** approval or a **challenge**. Success yields a cryptogram and an ECI value to attach to the authorisation; fraud liability usually shifts to the issuer. It does not cover "goods not received" disputes.

In the EEA and UK, strong customer authentication is required for customer-initiated electronic payments unless exempt: low value (EEA under EUR 30 with cumulative counters), transaction risk analysis (up to EUR 100/250/500 for provider fraud rates at or under 13/6/1 basis points), trusted beneficiary, corporate. Merchant-initiated payments are outside scope if the mandate was authenticated. Requesting an exemption normally keeps liability with you, and the issuer may still refuse with a soft decline.

Design effect: authorisation is not one RPC. The state machine needs `requires_action` with an expiry, resumability after redirect, and tolerance for a customer who authenticates and closes the tab.

## Stored credentials and network tokens

- **PSP token**: works only at that PSP. Negotiate data portability before signing.
- **Your own vault token**: portable, but you operate a cardholder data environment.
- **Network token**: a substitute PAN from the scheme's token service, bound to a merchant or device, with a per-transaction cryptogram; it survives card reissue and tends to improve approval rate.

First storage needs customer consent and a customer-initiated flag; later charges are merchant-initiated and must carry the original **network transaction ID**. Losing it causes unexplained declines, so store it with the card and carry it over when changing PSP. Account updater services refresh expired cards.

## How Apple Pay and Google Pay work

| | Apple Pay | Google Pay |
|---|---|---|
| Add a card | Details are encrypted to Apple, which passes them on; the network's or issuer's token service creates a **Device Account Number** | Card may be saved to the Google account, and the network token service can create a device token |
| Where the device credential lives | Secure Element chip | On-device protected storage with limited-use keys (host card emulation) |
| Tap in store | Device number + one-time cryptogram over NFC, after biometric or passcode | Device token + one-time cryptogram over NFC |
| Online | Payment token encrypted to the merchant's (or PSP's) key | Encrypted payload containing either a token + cryptogram (`CRYPTOGRAM_3DS`) or a stored real card number (`PAN_ONLY`) |
| Extra step needed | Usually none | `PAN_ONLY` has no device authentication, so step up with 3-D Secure where SCA or risk needs it |

Integration: the client asks for a payment sheet, gets an encrypted blob, and posts it to your server, which forwards it to the PSP. Decrypting it yourself brings the resulting card data into PCI scope. If you do decrypt a Google Pay `ECv2` message, verify root key -> intermediate key -> message signature, then check the MAC and `messageExpiration`. Never accept the amount from the client-side sheet as the amount to charge.

### Why a phone can pay without internet

The secret was put on the phone when the card was added, so nothing has to be fetched at the tap ([Apple Pay walkthrough](https://newsletter.systemdesign.one/p/how-does-apple-pay-work), 2025, whose title gives 41 million transactions a day without a source in the text).

1. The terminal sends amount, date and a random number over NFC.
2. The Secure Enclave checks face, finger or passcode against data that stays on the device, and tells the Secure Element to go ahead.
3. The Secure Element computes a one-time cryptogram over the transaction with a key held only in that chip, plus a counter.
4. The **terminal** sends device number and cryptogram through acquirer and network. The token service checks the cryptogram, maps the device number to the real card and asks the issuer.

A copied device number is of little use: without the key there is no valid cryptogram for the next payment.

**Source corrections.** (1) The walkthrough says the device number never leaves the phone. It does: it travels to the terminal in place of the card number, and that is why the network can route it. What stays is the key. (2) The number is not an irreversible form of the card number but a substitute with a mapping kept by the token service. (3) It has the phone verify a response cryptogram before the reader trusts the network. In a contactless tap the phone has usually left the field before the online answer returns. (4) It keeps the station gate shut until payment is confirmed. Transit gates have roughly half a second, so operators such as London check the card or device offline, open, and charge an aggregated fare later; the rider's debt is handled by a deny list. Express transit modes also skip the biometric step. Points 3 and 4 are from general knowledge of EMV and transit schemes, not checked for this edit.

The transit case is a useful pattern: when the authoriser is too slow for the interaction, accept a small bounded loss, decide locally, and settle afterwards.

**Source correction.** The source says the shop's server sends a Google token to Google, which looks up the card and calls the bank. For current integrations Google returns the encrypted credential to the client, and the merchant or PSP decrypts it and authorises through the normal card network. Similarly an Apple Pay shop passes an encrypted token, not a bare device number, and the token service is generally the network's rather than the bank's own.

Operational notes: the DPAN differs from the plastic card's PAN, so per-card limits and refunds by card number break; match on the payment account reference (PAR) where supplied. A refund goes to the original transaction even if the phone is gone.

## Card failure modes

| Symptom | Likely cause | Fix |
|---|---|---|
| Customer sees two pending charges, one settles | Orphan authorisation after a timeout | Reverse on timeout; void on abandon |
| Capture rejected | Hold expired or already captured | Track expiry; capture idempotently per shipment ID |
| Approval rate falls for one country | Cross-border acquiring, missing 3DS data, issuer rule | Segment by BIN; local acquirer; send complete data |
| Recurring charges decline after PSP migration | Network transaction ID not carried over | Import it, or re-authenticate in session |
| Many tiny authorisations, high decline rate | Card testing | See `refunds-disputes-fraud.md` |
| Payout lower than expected | Fees, FX, refunds netted in | Reconcile at transaction level |

## Card metrics

Approval rate split by first attempt and after retries, customer- and merchant-initiated; 3DS challenge and abandonment rate; authorisation-to-capture ratio (uncaptured holds annoy customers and may cost fees); effective cost in basis points by product; p95 authorisation latency by acquirer; retries per card per 30 days; expiring authorisations in the next 24 hours.

Going deeper: EMVCo publishes the 3-D Secure, contactless and tokenisation specifications; Visa and Mastercard publish core rules and US interchange tables.
