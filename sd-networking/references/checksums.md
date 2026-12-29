# Checksums: which layer catches which corruption

How to repair and scrub stored data is in `sd-storage`; keys, HMAC and signatures are in `sd-security-identity`. This file is about data on the move: what each layer already checks, where the holes are, and what to add.

Three questions settle most designs: where can bytes change, who would notice, and what happens then? The survey this builds on is [AlgoMaster's checksum chapter](https://algomaster.io/learn/system-design/checksums) (2026).

## What each layer checks

| Layer | Check | Covers | Blind to |
|---|---|---|---|
| Ethernet, Wi-Fi | CRC-32 per frame | one link | anything that happens inside a switch, router or host |
| IPv4 header | 16-bit sum, updated at every hop because TTL changes | the header only | the payload |
| IPv6 header | none | | relies on the layers above and below |
| TCP, UDP | 16-bit sum over header, payload and the IP addresses | sender's kernel or network card to the receiver's | word swaps, errors that cancel, anything before or after the kernel |
| UDP over IPv4 | same, but **optional**: 0 means "not computed" | | everything, when switched off |
| TLS, QUIC | authentication tag per record or packet | the two ends of the encrypted session | memory faults inside a proxy that ends TLS |
| Your own digest | CRC-32C, SHA-256 and so on | producer to final reader | bugs before it is computed |

**The hole in the middle.** A switch checks the frame, stores it in faulty memory, and computes a fresh, valid CRC over the damaged bytes for the next link. Every link is clean and the data is wrong. A proxy can do the same to a TLS stream: it decrypts, corrupts, and encrypts again. Only a check made by the producer and verified by the last reader spans that.

## Why the 16-bit sum is weak

It adds 16-bit words, and addition ignores order. Swap two aligned words and nothing changes. Computed for this skill:

| Message | Internet checksum | CRC-32 |
|---|---|---|
| `pay 0100 to 0042` | `0xc225` | `0xfadf3a26` |
| `pay 0042 to 0100` | `0xc225` | `0x97eca305` |

A 32-bit CRC depends on position. With a suitable polynomial it catches every single-bit error and every burst up to 32 bits, and lets random garbage through about once in 4.3 billion.

How often does the TCP sum miss in practice? Stone and Partridge ("When the CRC and TCP checksum disagree", SIGCOMM 2000, recalled) estimated one bad packet accepted in 16 million to 10 billion. One petabyte is about 690 billion packets of 1,448 bytes, so that range means 69 to 43,000 damaged packets per PB. The traces are old and TLS now covers most traffic, so read it as "not zero", not as a forecast.

**Case (recalled; check Amazon's own summary): S3, July 2008.** One flipped bit in internal state messages between servers left them readable but wrong, and the bad state spread by gossip until the service had to be stopped and cleaned. Customer objects had checksums; those control messages did not. Checksum your membership, configuration and replication messages too.

## Choosing one

| Need | Use | Do not use it for |
|---|---|---|
| Accidental damage in messages, log records, blocks | CRC-32C (hardware support on common CPUs) | tampering, or identity |
| Faster or longer fingerprint for large data | CRC-64, xxHash | tampering |
| Name content, verify a download | SHA-256 or BLAKE3, with the expected value from a trusted place | proving who made it |
| Prove origin between two parties that share a key | HMAC | public verification |
| Prove origin to anyone | digital signature | checking each packet |

- **Never deduplicate on a 32-bit value.** By the birthday bound, about 9,300 random items give a 1% chance of a collision and 77,000 give 50%. At 64 bits the 50% point is about 5 billion items: fine for a hint, thin for identity.
- **A digest beside the file proves little against an attacker.** Whoever replaces the file replaces the digest. Fetch it over another trusted path, or sign it.
- **MD5 and SHA-1** still catch accidents. Collisions can be built on purpose, so keep them out of security decisions.

## Granularity

One checksum over 10 GB says "something is wrong, send it all again". With 8 MB chunks there are 1,250 checksums, 5 KB in total at 4 bytes each, and one bad chunk costs 8 MB. Go smaller only when reads are small: HDFS traditionally keeps one per 512 bytes, which at 4 bytes is 0.8% extra, so that a short read need not verify a whole block.

Store the expected value **away from the data**, in an index, a manifest or the parent block. A value stored beside its data still matches when a disk or cache returns the wrong but intact block. ZFS keeps it in the pointer to the block for that reason.

## Adding an end-to-end check to HTTP

1. Compute the digest where the data is created, not at the first proxy.
2. Send it. `Content-Digest` covers the bytes of this message, `Repr-Digest` the whole representation, which is what you want with range requests (RFC 9530, recalled; `Content-MD5` is obsolete). Object stores have their own checksum headers.
3. Verify at the final consumer, before acknowledging or deleting the source.
4. State whether the digest is taken before or after compression. A CDN that re-compresses changes the bytes and not the content.

Also check length. A body with neither `Content-Length` nor chunk framing ends when the connection closes, so a dropped connection looks like a short, complete file.

## When a check fails

| Do | Why |
|---|---|
| Reject, then fetch from another copy | another read from the same bad source may repeat the error |
| Never overwrite the last good copy with unverified data | backups and replicas would inherit the damage |
| Bound the retries | bad data at the source fails forever |
| Count failures by host, disk, network card and path | a slow trickle from one place is failing hardware |
| Keep the bad bytes for analysis | the pattern (one bit, 4 KB of zeros, shifted data) names the culprit |

For comparing two large replicas without sending them, hash ranges into a tree and descend only where hashes differ (Merkle tree; see `sd-consistency-transactions`).

## Traps when debugging

- **"Bad checksum" on outgoing packets in tcpdump is usually harmless.** The network card fills the checksum in after the capture point (offload). Capture at the receiver, or use `tcpdump -K` to stop checking.
- `ethtool -S eth0 | grep -i crc` counts frames damaged on the link: suspect cable, optics or port. `nstat -az TcpInCsumErrors UdpInCsumErrors` counts damage that got **past** the link check: suspect a device in the path, memory or a driver.
- Corruption that disappears when offloads are switched off (`ethtool -K eth0 rx off tx off`) points to the card or driver. Expect more CPU use during the test.
- A digest that never matches is rarely corruption. Look for text-mode transfers that change line endings, compression, JSON that was parsed and written again, or a digest of a multipart upload that is a hash of hashes.

**Source corrections**
- The chapter says equal digests mean equal bytes. For SHA-256 that is a safe assumption, because nobody can find a counterexample, but it is not a certainty. For short or broken hashes it is false.
- It adds TLS as a further layer above TCP's checksum. Keep in mind that this holds only between the two TLS endpoints. With termination at a load balancer, the last leg has only whatever runs there.

## Level 5

RFC 1071 (computing the Internet checksum) and RFC 1624 (updating it incrementally, as routers and NAT do); Koopman's tables of CRC polynomials with the message lengths at which each keeps its detection guarantees; Saltzer, Reed and Clark on end-to-end arguments. Open problem: CPUs that silently compute wrong results, which no checksum taken afterwards can catch.
