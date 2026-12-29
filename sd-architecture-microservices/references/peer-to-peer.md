# Peer-to-peer architecture

Contents: what it is · when to use it · how peers find things · distributing a large file · storing data on peers · connecting through NAT · trust · hybrid designs · failure modes · monitoring.

Facts marked (recalled) come from general knowledge and were not checked against a source for this file. The formulas and worked numbers are computed here.

## What it is

Every node both asks and serves, so capacity arrives together with demand. In client-server, each new user only adds load. The usual [introduction (Spiceworks, 2023)](https://www.spiceworks.com/tech/networking/articles/what-is-peer-to-peer/) lists the gains as no central owner, shared resources and tolerance of single failures, and the costs as weak control, dependence on who is online, uneven performance and malicious peers.

Separate two questions that the word mixes:

| Question | Central | Peer |
|---|---|---|
| **Control**: who knows which node has what, who may join? | Tracker, directory, login service | Distributed hash table, gossip |
| **Data**: who sends the bytes? | Your servers or CDN | Other peers |

A common compromise keeps control central and makes only the data path peer-to-peer. Full decentralisation pays only if no single party may be in charge.

**Source corrections** to the introduction (the facts about these products are recalled):
- It gives SETI@home as an example. That project was client-server: a central server handed out work units and collected results, and the volunteers did not talk to each other.
- It says WhatsApp and Skype exchange messages without a central server. WhatsApp messages pass through its servers, which hold them for offline phones; only calls may go direct. Skype began with peer supernodes and later moved to hosted servers.
- It calls such networks inherently scalable. That is true for *bandwidth on popular content*. It is false for search by flooding, and for a blockchain, where every full node repeats all the work and extra nodes add no capacity.
- It counts privacy as a gain. Direct connections reveal your IP address to strangers. Encryption hides content, not who talks to whom.

## When to use it

| Situation | Recommend | Flips if |
|---|---|---|
| Ordinary product with accounts and shared data | Client-server | - |
| Same large file to very many machines at once | Peer distribution with a central tracker | A registry mirror or CDN already meets the time target |
| Calls between 2 people | Direct media with a relay as fallback | Recording, or more than 3-4 people: forwarding server |
| Local-first or offline collaboration | Direct sync with CRDTs, plus a server as an always-on peer | Strict permissions or global invariants |
| Cluster membership among your own servers | Gossip | Exclusive roles: consensus |
| Data that no single party may control | Open network with incentives | One organisation is trusted: use a database |
| Phones as the servers | Avoid | Battery, metered data and sleeping apps rule it out |

Test: *would the system still be useful if a third of the peers vanished this minute, and if some of the others lied?* If either answer is no, keep that function on servers.

## How peers find things

| Design | Lookup | State per node | Strength | Weakness |
|---|---|---|---|---|
| Central index (Napster, BitTorrent tracker) | 1 request | None | Simple, complete search | Legal and technical single point |
| Flooding (early Gnutella) | Many messages | A few neighbours | Fuzzy search, no structure to repair | Traffic; rare items are missed |
| Supernodes | Flood among few | Index on strong peers | Uses unequal hardware | Supernodes are targets |
| Distributed hash table (Chord, Kademlia) | O(log n) hops | O(log n) contacts | Finds any existing key | Exact key only; repair under churn; attacks on ids |
| Gossip | None; everyone learns | Whole list, or a sample | Very robust | Only for small state |

**Why flooding fails.** With 4 neighbours and a hop limit of 7, one query causes up to `4 × (3⁷ − 1) / 2` = 4,372 messages, and still sees only part of a big network.

### Distributed hash table, Kademlia style

1. Node ids and keys share one space, commonly 160 bits.
2. Distance is `a XOR b`. A key is stored on the k nodes nearest to it, with k around 20.
3. A node keeps up to k contacts for each distance range, so it knows its own neighbourhood well and far regions thinly.
4. Lookup: ask about 3 of the closest known nodes in parallel for nodes closer still, and repeat until nothing closer appears.

Each round normally at least halves the distance, so 1 million nodes need about log₂(10⁶) = 20 rounds at most and usually far fewer. At 100 ms per round that is up to 2 s, longer when contacts are dead and must time out. So a DHT suits finding peers once at the start of a transfer, and is a poor fit for a request path with a 100 ms budget. Inside one data centre every node can hold the full member list and reach the owner in one hop, which is what Dynamo-style stores do with consistent hashing (`sd-data-scaling`, `consistent-hashing.md`).

Values expire and must be republished, because the nodes near a key keep changing.

## Distributing a large file

Time to give a file of size F to N nodes, with server upload `u_s`, peer upload `u_p` and peer download `d`:

- Client-server: `max( N·F / u_s , F / d )`. Grows with N.
- Peer-to-peer, lower bound: `max( F / u_s , F / d , N·F / (u_s + N·u_p) )`. Flattens near `F / u_p`.

Worked: a 10 GB image (80 Gbit) to 1,000 hosts. The server has 10 Gbit/s; each host downloads at up to 10 Gbit/s and may upload at 1 Gbit/s.

| Design | Calculation | Time |
|---|---|---|
| One server | 1,000 × 80 / 10 | 8,000 s = 2.2 h |
| Ten servers | 1,000 × 80 / 100 | 800 s |
| Peers, bound | 80,000 / (10 + 1,000) | about 79 s |

Real swarms are slower than the bound. The gain needs many nodes wanting the *same* bytes at the *same* time; for 20 hosts or 20 different files, use servers.

What makes a swarm work, in BitTorrent's form (recalled):
- **Pieces with hashes.** Split the file, take the hash of each piece from a trusted source, and verify each piece before sharing it on. A liar can then waste bandwidth but not corrupt data.
- **Rarest piece first**, so that no piece disappears when the first holder leaves.
- **Tit for tat.** Upload mostly to those who upload to you, plus one random peer to discover better partners. This limits free riders.
- **Endgame.** Request the last pieces from several peers, or one slow peer holds up the finish.

Inside a company the incentive part is unnecessary, and three other things matter: prefer peers in the same rack or zone, cap upload so that the transfer does not hurt production traffic, and keep the origin as a fallback. Container image tools such as Dragonfly and Uber's Kraken follow this shape (recalled).

## Storing data on peers

Home machines are often offline, and that sets the price. If each is online with probability p, independently, k copies give `1 − (1−p)^k`:

| p | Copies for 99.9% |
|---|---|
| 0.9 | 3 |
| 0.5 | 10 |
| 0.3 | 20 |

(`k = ln(0.001) / ln(1 − p)`, rounded up.) Erasure coding needs less space but reads from more peers.

**Repair is the hidden cost.** A peer that holds 100 GB and leaves for good after 30 days forces 100 GB to be copied elsewhere: 8×10¹¹ bits / 2.6×10⁶ s ≈ 0.31 Mbit/s per peer, all the time, before serving a single read. Wait before repairing, since many departures are temporary. So peer storage fits stable, well-connected nodes and seldom fits phones and laptops.

Consistency: there is no leader, so content is best **immutable and named by its hash**. A small signed pointer (owner's key, version number) says which hash is current. Deletion can only be requested, never guaranteed, so do not put personal data there.

## Connecting through NAT

Most home and mobile devices cannot accept incoming connections. The sequence is: learn your public address (STUN), exchange candidates through a known server, try to punch a hole from both sides, and fall back to a relay (TURN). A share of sessions always needs the relay, so budget for it. Mechanics, proportions and relay sizing: `sd-networking`, `webrtc.md`. Two consequences for architecture:

- "Serverless" peer products still run bootstrap, signalling and relay servers.
- A mesh of n peers has `n(n−1)/2` connections: 10 peers 45, 100 peers 4,950. Above a few peers, give each a bounded set of neighbours.

## Trust

| Attack | How | Defence |
|---|---|---|
| Poisoned content | Peer serves false bytes | Hashes from a trusted, signed source |
| Sybil | One party creates thousands of ids | Make ids costly: accounts, certificates, stake, proof of work. An open network with free ids cannot stop it |
| Eclipse | Attacker fills a victim's contact list | Limits per address range, keep old contacts, several bootstrap sources |
| Free riding | Take without giving | Tit for tat, quotas, payment |
| Amplification | Small spoofed request, large answer to a victim | Verify the source address before answering at length |
| Leaks | Peer lists show who has or wants what | Private membership, relays; accept that it is not anonymous |

In a private network, mutual TLS with your own certificate authority removes most of this table.

## Hybrid designs that work

- **Central control, peer data**: login, permissions, search and the peer list on servers; bytes between peers.
- **Server as super-peer**: an ordinary peer that is always online, has every piece, and guarantees a minimum speed.
- **Peer-assisted CDN**: start playback from the CDN, take later segments from viewers nearby, and return to the CDN when the buffer runs low. Upload uses the viewer's connection, so ask, and offer an off switch.
- **Mesh VPN**: a coordination server distributes keys and addresses; traffic goes directly between machines, with a relay as the fallback.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| New nodes cannot join | Bootstrap nodes down or blocked | Several, in different networks; cache the last known peers |
| Transfer stops at 99% | Last piece only on a slow or departed peer | Rarest first, endgame, origin fallback |
| Lookups time out | Dead contacts after churn | Refresh contacts, prefer long-lived peers, query in parallel |
| Two separate networks | Partition or disjoint bootstrap lists | Common seeds, periodic re-contact |
| Old versions stay for ever | Peers never update | Version in the handshake; refuse below a minimum after a warning period |
| Office link saturated | Peers ignore topology | Locality-aware choice, upload cap |
| Cannot fix a bug quickly | No control over nodes | Signed updates, feature flags from a control service |

## What to monitor

Share of bytes from peers against origin; share of sessions that need a relay; connection success by network type; time to first peer; lookup hops and timeouts; copies per item, lowest first; peer session length; hash failures per peer; version spread. Peers report only what they want, so measure also from nodes you run yourself.

## Go deeper

Papers (titles recalled, open them before quoting): Maymounkov and Mazières, "Kademlia" (2002); Stoica et al., "Chord" (SIGCOMM 2001); Cohen, "Incentives Build Robustness in BitTorrent" (2003); Douceur, "The Sybil Attack" (2002); Blake and Rodrigues, "High Availability, Scalable Storage, Dynamic Peer Networks: Pick Two" (HotOS 2003). Gossip sizing is in `sd-reliability`, `failure-detection.md`; CRDTs are in `sd-consistency-transactions`.
