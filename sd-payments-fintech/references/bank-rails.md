# Bank rails: ACH, wires, SWIFT, instant payments, UPI

Contents: choosing a rail, ACH, RTGS wires, SWIFT, SEPA and other regions, instant payment design, UPI, failure modes, monitoring.

Limits, windows and dates here were checked in December 2026 where marked (checked); verify all of them before committing a design.

## Choosing a bank rail

| Rail | Speed | Direction | Reversible? | Good for |
|---|---|---|---|---|
| ACH standard (US) | Next or second banking day | Credit and debit | Yes, returns | Payroll, bills, subscriptions |
| Same Day ACH | Same banking day, 3 windows | Both | Yes, returns | Late payroll, faster payouts |
| Fedwire / CHIPS | Minutes / intraday | Credit | Effectively no | High value |
| FedNow / RTP (US) | Seconds, 24x7 | Credit push + request for payment | No, request a return | Payouts, account funding |
| SEPA Credit Transfer / Instant | Next business day / 10 s | Credit | Recall only | Euro payments |
| SEPA Direct Debit | Days, pre-notified | Debit | Yes, long refund right | Euro subscriptions |
| UPI (India), Pix (Brazil), Faster Payments (UK) | Seconds, 24x7 | Credit, some with pull requests | Limited | Retail and P2P |
| SWIFT + correspondents | Minutes to days | Credit | Recall only | Cross-border |

The key split is **push versus pull**. A pull (debit) can bounce later, so *you* carry credit risk. A push is final quickly, so the *payer* carries fraud risk (authorised push payment scams).

## How ACH works

Parties: **Originator** (employer, biller) -> **ODFI** (its bank) -> **ACH operator** (Federal Reserve's FedACH or The Clearing House's EPN) -> **RDFI** (receiving bank) -> **Receiver**. A third-party sender such as a payroll provider can sit between originator and ODFI.

Payroll run, credit push:
1. Employee authorises deposit; employer funds the provider.
2. Provider builds a NACHA file and uploads it (commonly SFTP) before the ODFI's cut-off, which is earlier than the operator's.
3. ODFI checks exposure limits and forwards. Operator sorts by receiving bank and distributes.
4. Settlement happens across the banks' Federal Reserve accounts on the **effective date**.
5. RDFI posts, often making credits available by the morning of settlement day.

**Source corrections.** (1) Same Day ACH began in September 2016 for credits and 2017 for debits; March 2018 was the third phase, which set a receiving-bank funds-availability deadline. (2) Standard ACH is not always next-day: credits may be sent one or two banking days ahead, debits one, and no settlement occurs on weekends or Federal Reserve holidays.

Same Day ACH (checked): operator submission deadlines 10:30, 14:45 and 16:45 ET, settling about 13:00, 17:00 and 18:00 ET. Per-payment limit $1 million, rising to $10 million on 17 September 2027 ([Nacha](https://www.nacha.org/news/same-day-ach-payment-limit-increase-10-million)).

### NACHA file format

Fixed-width 94-character lines, blocked in tens (pad with lines of `9`):

| Type | Record | Watch for |
|---|---|---|
| 1 | File header | Immediate destination/origin, file ID modifier: two files a day need different modifiers |
| 5 | Batch header | SEC code, company ID, effective entry date |
| 6 | Entry detail | Transaction code (22 checking credit, 27 checking debit, 32/37 savings), routing, account, amount in cents, trace number |
| 7 | Addenda | Remittance text, return reasons |
| 8 | Batch control | Counts, totals, **entry hash** (sum of 8-digit routing prefixes, last 10 digits) |
| 9 | File control | Same across batches |

SEC codes: `PPD` consumer recurring, `CCD`/`CTX` corporate, `WEB` internet-authorised debit (account validation is required on first use), `TEL` phone, `IAT` international.

Generate files deterministically from a closed batch table, store the bytes and a hash, and upload with a state row `generated -> uploaded -> acknowledged`. A retry re-uploads the *same bytes*; it never regenerates. Regeneration after a timeout is the classic duplicated payroll.

### ACH returns and risk

There is no positive confirmation in ACH: silence means probably fine.

| Code | Meaning | Usual window |
|---|---|---|
| R01 | Insufficient funds | 2 banking days; may be re-presented up to twice |
| R02, R03, R04 | Closed, no account, bad number | 2 banking days; stop using the account |
| R07, R10 | Revoked, not authorised (consumer) | 60 calendar days from settlement |
| R08 | Stop payment | 2 banking days in most cases |
| R29 | Corporate customer not authorised | 2 banking days |
| C01... | Notification of change, not a return | Fix stored details promptly |

Nacha watches originators' debit return rates: 0.5% unauthorised, 3% administrative, 15% overall.

So: post the debit as *pending*, set a risk-based hold before funds become withdrawable, and model a return as a **new reversing ledger transaction** that can arrive weeks later when the balance is gone. That needs a negative-balance or receivable account. Reduce risk with account ownership checks, instant balance checks, and lower limits for new accounts.

## RTGS and high-value wires

Fedwire, T2 (euro) and CHAPS settle each payment individually in central-bank money: final on settlement, no netting, heavy liquidity use. CHIPS nets continuously in the US large-value market. Fedwire moved to ISO 20022 in July 2025. Finality means approval flow and beneficiary checks are the only defence.

## SWIFT messaging

SWIFT is a member-owned cooperative that carries **instructions between banks. It does not hold or move money.** Funds move across accounts that banks hold with each other: a **nostro** is "our account at your bank", a **vostro** is "your account at ours". With no direct relationship, a chain of correspondents forms, each deducting a fee and running its own sanctions screening. That, rather than network speed, causes the delays.

Example: a US company pays a UK supplier. Its bank sends a customer credit transfer to a correspondent that holds its GBP account; the correspondent credits the supplier's bank by local clearing. In the **serial** method the instruction hops bank by bank. In the **cover** method the instruction goes straight to the beneficiary's bank and a separate bank-to-bank transfer supplies the funds.

### Store-and-forward and acknowledgements

Classic FIN processing: the sender's **regional processor** validates syntax and hands the message to a **slice processor**, which stores it durably; only then does the sender receive ACK (accepted) or NAK (rejected). The receiving side gives the output copy a sequence number, delivers it, and waits for the receiver's positive or negative user acknowledgement (UAK/UNK), recording a delivery report that the sender can request.

Lessons that transfer to any payment messaging: store durably before acknowledging; separate input and output sequence numbers to expose gaps and duplicates; treat acknowledgement as *custody of the message*, never as *payment done*. An ACK does not mean the beneficiary was credited.

### Message formats

| Purpose | Legacy MT | ISO 20022 MX |
|---|---|---|
| Customer credit transfer | MT103 | pacs.008 |
| Bank-to-bank transfer, cover | MT202, MT202COV | pacs.009 (COV) |
| Status | gpi / MT199 | pacs.002 |
| Return | MT103/202 with return code | pacs.004 |
| Cancellation request | MTn92 | camt.056, answered by camt.029 |
| Statement | MT940/950 | camt.053 |
| Credit/debit notice | MT910/900 | camt.054 |
| Corporate initiation | MT101 | pain.001 |

The **UETR**, a UUID carried end to end, is the tracking ID: store it on every cross-border payment. Swift's coexistence period for cross-border FI-to-FI instructions ended 22 November 2025; MT instructions sent after that go through contingency conversion ([Swift FAQ](https://www.swift.com/standards/iso-20022/iso-20022-faqs/mt-iso-20022-conversion), checked). Fully unstructured addresses were scheduled to retire in November 2026: verify the present state. Converting MX to MT truncates data, so keep the original XML.

Charges: `OUR` sender pays all, `SHA` shared, `BEN` beneficiary pays. With SHA or BEN the amount received may be below the invoice, so match with tolerance and capture the fee.

Alternative to correspondents: hold local accounts in each country and pay out by domestic rails (the model used by Wise and similar companies). The transfer becomes two domestic payments plus treasury netting. It costs licences, prefunding and FX risk. See `wallets-qr-fx.md`.

## Instant payments

Common shape: 24x7, seconds, credit push, irrevocable, a hard timeout, and a central switch.

- US: RTP and FedNow, both with a $10 million network ceiling (checked; participating banks set lower limits, and many are receive-only).
- Euro: SCT Inst, funds within 10 seconds; under the Instant Payments Regulation euro-area providers have had to send and receive, and offer payee name verification, since October 2025.
- UK Faster Payments: mandatory reimbursement of many authorised-push scam victims since October 2024, with cost shared between sending and receiving firms.
- Brazil Pix: run by the central bank, alias keys and QR.

Design rules:
- Latency budget covers sanctions and fraud checks. For 10 s end to end, plan around 2 s for yours, precomputing whatever you can.
- **Timeout is not failure.** Reserve funds, send with a stable message ID, and on timeout query status until definitive. Reversing the reservation early is how one payment gets sent twice.
- As receiver, "accepted" commits you. Post to a real or suspense account; never accept, then find that the ledger refused.
- Prefund the settlement position: at weekends you cannot top up from closed markets. Weekend outflow example: 20,000 payouts x $150 = $3 million of liquidity on Friday night, plus margin.
- There is no maintenance window. Batch jobs that lock accounts at midnight must go.
- Business date and calendar date differ. Store both.

## How UPI works

UPI is NPCI's interoperability layer over Indian bank accounts: aliases, a switch, common messages and an API standard. Any certified app works with any participating bank.

Roles that differ from cards: **payer PSP** and **payee PSP** (banks sponsoring the apps, holding handles such as `name@bank`), **remitter bank** (payer's account), **beneficiary bank** (payee's account), and **NPCI** as switch.

Onboarding: app verifies the phone number and binds the device by SMS; the user creates a virtual payment address with the app's PSP bank; the app discovers accounts linked to that number through NPCI; the user sets a UPI PIN validated by the *issuing bank*. The PIN is captured in an NPCI component and encrypted, so neither app nor PSP can read it. Device binding + PIN = two factors.

Push payment:
1. Payer enters or scans the payee address; app validates and shows the name.
2. Payer PSP sends the pay request to NPCI.
3. NPCI asks the payee PSP to resolve the address to an account.
4. NPCI instructs the remitter bank to **debit**; the bank verifies the PIN.
5. NPCI instructs the beneficiary bank to **credit**.
6. NPCI returns the result to both PSPs, which notify the apps.

Interbank settlement is deferred: net positions settle in several cycles a day through the central bank, though users see money at once.

**Source corrections.** NPCI switches messages; the banks do the debit and credit. The source's 60% share is outdated: later reporting puts UPI well above that share of India's retail digital payment volume (more than 18.6 billion transactions in May 2025 alone); check NPCI's published statistics. UPI's per-transaction caps differ by category.

### The hard case: debit done, credit unknown

If step 5 times out the money has left the payer. The state is *deemed* or *pending*, not failed. Resolution is by status query, dispute interface and reconciliation, with automatic reversal deadlines set by the regulator. Apps must show "processing", block a blind retry, and explain when money returns.

NPCI cut several response limits from 16 June 2025 (roughly 30 s to 10 s for status and reversal, to 15 s for pay legs) and restricted repeated status checks after outages linked to API overload; reports differ on the exact spacing, so read the current circular. The general lesson: **status polling is a retry storm waiting to happen**. Use a minimum delay, a cap, jitter, and pushed notifications.

Related features to check for a design: AutoPay mandates, collect (pull) request restrictions, small offline-style wallet balances (UPI Lite), and credit lines on UPI. Consumer UPI from bank accounts has carried no merchant discount, which shapes the business model: apps earn elsewhere.

## Bank rail failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Everyone paid twice | File regenerated and re-sent after an SFTP timeout | Immutable file, control-total check with the bank |
| Payment dated wrong | Cut-off in local time, holiday calendar missing | Rail calendar service in the rail's timezone |
| Funds withdrawn, then debit returned | Released before the return window | Holds by risk tier, reserve |
| Beneficiary says not received, sender has ACK | ACK mistaken for credit | Track UETR/pacs.002; wait for confirmation |
| Payment stuck for days | Sanctions false positive at a correspondent | Send structured party data; case queue |
| Bank account changed by email, large loss | Invoice fraud | Call-back verification, payee name check, cooling-off |

## Bank rail monitoring

Files expected versus acknowledged by cut-off; control totals; return rate by code and originator; payments past the expected time per rail; prefunded balance against forecast hours; unknown-status count and age; share of payments held by screening and time to clear.
