# Blockchain wallets and Web3

System design only: nothing here is advice about buying or holding assets. Protocol numbers change with upgrades, so check current docs.

## Bank wallets versus blockchain wallets

| | Bank or stored-value wallet | Blockchain wallet |
|---|---|---|
| Record of truth | The provider's private ledger | A replicated public ledger |
| Opening | Application and KYC, per institution | Generate a key pair; no permission |
| Authorising | Provider authenticates you | Digital signature; possession of the key is control |
| Transfer between providers | Messages, then settlement | One transaction on the shared ledger |
| Mistake or theft | Recall, dispute, court | No reversal; lost key = lost funds |
| Privacy | Provider sees all | Pseudonymous but public for ever |
| Cost | Often hidden | Explicit network fee, varies with demand |
| Throughput | High | Limited on base layers; rollups raise it |

A wallet app stores **keys**, not coins; balances live on chain. Banks' interest is in the shared-ledger properties: round-the-clock settlement, delivery-versus-payment in one atomic transaction, and tokenised cash. Card networks and payment companies mostly use stablecoins as a settlement or cross-border leg.

**Source corrections.** (1) A sender's balance falls by the amount *plus the network fee*, which the source's example omits. (2) Confirmation is not instant finality: an Ethereum block comes every 12 s but economic finality takes two epochs, 64 x 12 = 768 s, about 13 minutes; for Bitcoin many services wait for around 6 blocks, about an hour. (3) One address does not serve every chain, and bridges between chains have been major loss points. (4) Reconciliation stays necessary: a custodian must match its internal ledger to chain state.

## Custody choices

| Model | Who holds keys | Fit | Main risk |
|---|---|---|---|
| Self-custody | User | Purist or DeFi apps | Lost seed phrase, phishing signatures |
| Custodial | You | Exchanges, payment apps | You are the target; licensing |
| MPC (threshold signatures) | Key shares; the key is never assembled | Institutional custody, embedded wallets | Protocol and vendor complexity |
| Multisig / smart account | Several keys, on-chain policy | Treasury; passkey and recovery features | Contract bugs, higher fee |

Tiers for custodians: **hot** (online, automated, a small percentage sized to hours of withdrawals), **warm** (policy plus human approval), **cold** (offline, geographically split). If withdrawals average $2M/day with a 3x peak and refilling takes 6 hours, hot needs 2 x 3 x 6/24 = $1.5M, plus margin. That is also the loss if hot keys are stolen.

Hierarchical deterministic wallets (BIP-32/39/44) derive many addresses from a seed. Watch-only servers can derive deposit addresses from an extended *public* key without holding secrets. Never expose a non-hardened child private key together with that extended public key, since the parent key can then be computed.

## Deposit processing

```
node(s)/provider -> block follower -> match outputs/transfers to our addresses -> pending
   -> N confirmations or finalised -> ledger credit (idem key = chain:txhash:logIndex|vout) -> sweep to treasury
```

- Follow block by block with parent hash checks. On a **reorganisation** roll back to the common ancestor, undo pending credits, and replay.
- Credit after a risk-based threshold: bigger amounts wait for more confirmations; use the chain's `finalized` marker where it exists.
- Idempotency key must include the event index: one transaction can pay you many times.
- Token traps: use the canonical contract address and not the symbol; read decimals; ignore failed transactions; require actual transfer events; some tokens charge transfer fees so the amount received is lower.
- Run at least two independent data sources and compare block hashes: a lying or lagging node equals fake deposits.
- Destination tags/memos on some chains: missing tag -> suspense queue.
- Screen the source address before crediting for withdrawal.

## Withdrawal processing

1. Idempotent request; debit user to `withdrawal_in_transit` in the ledger.
2. Policy: limits, address allow-list and age, sanctions, human approval above a threshold.
3. **Assign a nonce** (account chains) or reserve inputs (UTXO chains) in the database, per sending address, with no gaps.
4. Sign; **store the signed transaction and hash before broadcasting**.
5. Broadcast to several nodes. On timeout rebroadcast the *same* bytes.
6. Follow to finality, then post to the ledger, including the fee.

The double-pay rule: never sign a fresh transaction with a *new* nonce because the first looks stuck. Replace it with the **same nonce** and higher fee (nodes commonly want at least 10% more); only one can ever be mined. For UTXO chains, reuse at least one input. A stuck low nonce blocks all later ones from that address, so monitor the oldest pending and use several hot addresses for parallelism.

Batching: one Bitcoin transaction can pay many recipients, sharing overhead; on account chains use a batch contract.

## Stablecoins and scaling layers

Accepting stablecoins: quote in fiat, fix token amount for a few minutes, unique address or reference per order, handle under- and over-payment, convert or hold (issuer, depeg and freeze risk). Refunds are new transactions to an address that the customer *confirms*, not necessarily the sender's: exchange withdrawals come from shared addresses.

Rollups execute off the base layer and post data or proofs to it. "Confirmed" there has stages: sequencer accepted (soft), posted to the base chain, finalised. Optimistic rollup withdrawals through the native bridge wait for a challenge period of about a week; validity rollups wait for a proof. Choose a crediting point per stage and amount.

## Web 1.0, 2.0 and 3.0

| | Users can | Typical money model |
|---|---|---|
| Web 1.0 (1990s to early 2000s) | Read published pages | Portals, early banners, direct sales |
| Web 2.0 | Read and write on platforms that hold the data | Advertising from behavioural data, subscriptions |
| Web 3.0 as proposed | Read, write and **own** assets and identities through keys | Fees, tokens, direct payment to creators |

Why the claim "no ads": if the user's wallet and content are not inside one company's database, no intermediary automatically has the profile to sell, and protocols can charge per use.

**Source correction.** This is an ideal, not a technical guarantee. Nothing prevents advertising in a decentralised app. Content on IPFS is addressed by hash; that gives integrity, not ownership, access control or persistence. Files vanish if no one pins them, and private data must be encrypted by the application. A token on chain proves control of a token, while rights to the content depend on law and contract. Most apps still rely on centralised front ends, RPC providers and indexers.

Use a chain when several parties who do not trust one operator must share writable state, or users must hold assets independently. If one company controls all writers, a relational ledger with an audit trail is faster, cheaper, private and reversible.

## Blockchain failure modes and monitoring

| Symptom | Cause | Response |
|---|---|---|
| All withdrawals stall | Nonce gap or low fee | Replace the oldest at higher fee; gap detector |
| Credited deposit disappears | Too few confirmations before a reorg | Raise threshold; negative-balance process |
| Ledger over chain balance | Missed fee posting, double credit | Per-asset proof: chain balances vs liabilities every few minutes |
| Hot wallet drained | Key or signing service compromised | Policy in a separate signer, rate caps, kill switch, small float |
| Signed a malicious approval | Blind signing | Transaction simulation and decoded display |

Watch: hot balance against forecast, oldest pending withdrawal, follower lag in blocks, source disagreement, fee spend, signer requests denied by policy, liabilities minus on-chain assets.
