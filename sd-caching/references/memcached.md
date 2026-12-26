# Memcached, and Memcached against Redis

[Memcached](https://memcached.org/) is a multi-threaded, in-memory key to blob store, and nothing more: no persistence of data by default, no replication, no server-side clustering. Servers do not know about each other; clients (or a proxy) choose the node.

## Memcached or Redis

| | Memcached | Redis / Valkey |
|---|---|---|
| Values | Opaque bytes, plus `incr`/`decr`, append | Strings, hashes, lists, sets, sorted sets, streams and more |
| Threads | Multi-threaded execution (default 4) | One execution thread, optional I/O threads |
| Scale up | Add cores | Add shards |
| Item size | 1 MB default (`-I` raises it) | 512 MB string |
| Memory | Slab allocator: no external fragmentation, some waste per chunk | jemalloc: can fragment; richer per-key overhead |
| Eviction | Segmented LRU per slab class | Many policies, sampled |
| Persistence, replication, failover | No replication or failover; optional warm restart (`-e`) | RDB, AOF, replicas, Sentinel, Cluster |
| Scripting, transactions | None; `cas` for compare-and-set | Lua, functions, `MULTI` |
| Flash tier | extstore | Commercial or managed offerings |

**Choose Memcached** for a plain look-aside cache of small-to-medium blobs at a very high rate, on big multi-core machines, where a lost node is just misses.

**Choose Redis** if you need any of: data structures (sorted-set rankings, hash counters, bitmaps of flags, a sorted set of recent user actions for abuse checks), server-side atomic logic, replicas so that failover stays warm, persistence, or Pub/Sub. It is also the practical default if you already run it.

**Not a deciding factor:** raw latency. Both are dominated by the network at normal load.

Two Redis features that people miss after choosing Memcached: warm failover and listing or scanning keys.

## Memory: slabs

Memory is taken in 1 MB **pages**, each assigned to a **slab class** and cut into equal **chunks**. Chunk sizes grow by a factor (`-f`, default 1.25). An item occupies the smallest chunk that fits key + value + about 50 bytes of header.

- **Internal waste:** an item just over one class uses a chunk 1.25x bigger, so up to about 20% (0.25/1.25) is lost, less on average. If item sizes cluster, a smaller factor such as `-f 1.08` helps.
- **Slab calcification:** pages were given to the 200-byte class last month; today's items are 2 KB; the 2 KB class evicts while the other is full of idle data. Modern versions move pages automatically (`slab_reassign`, `slab_automove`, on by default in recent versions). Check with `stats slabs` and `stats items`.
- Items larger than the chunk limit are stored as linked chunks.

[Trivago cut memcached memory use by half](http://tech.trivago.com/2017/12/19/how-trivago-reduced-memcached-memory-usage-by-50/), per the title.

- **Eviction is per class, not global.** A new 128-byte item evicts a 128-byte item even when a 256-byte one is far older. An extreme case from [a 2011 walk-through](https://adayinthelifeof.nl/2011/02/06/memcache-internals/): fill the cache with small items, and the largest class is left with one page holding one 1 MB item, so each new large item evicts the last. Alarm on evictions per class, not only in total.
- `memcached -vv` prints the class table at start: chunk size and chunks per page. With 80 bytes as the first size and factor 1.25, classes run 80, 100, 128, 160, 200, 252 and so on, so a 105-byte item occupies 128 bytes.

> Source correction: that article says a page can never change class and that each class has one strict LRU by last access time. Both were true in 2011. Current versions move pages between classes and use the segmented LRU described below.

## Eviction and expiry

Each class has HOT, WARM and COLD queues, plus an optional TEMP for very short TTLs. New items enter HOT; items hit at least twice are kept in WARM; the rest fall to COLD and are evicted from its tail. A maintainer thread does the moving, so a `get` does not take the LRU lock. A crawler reclaims expired items in the background.

**TTL trap:** a value above 30 days (2,592,000 seconds) is read as an absolute Unix timestamp. Asking for 31 days as `2678400` means January 1970, and the item expires at once. Convert long TTLs to absolute time.

## Meta commands: leases built in

The meta protocol (`mg`, `ms`, `md`) gives stampede protection and stale serving without scripts ([docs](https://docs.memcached.org/protocols/meta/)):

```
mg user:42 v c t N30 R10     # value, CAS, remaining TTL;
                             # N30: on a miss create a 30 s placeholder and give one client the win
                             # R10: if under 10 s remain, one client wins an early refresh
```
Reply flags: `W` you won, go and load; `Z` somebody else already won, so wait or use what you have; `X` the item is stale.

```
ms user:42 512 T600 C98123   # store only if the CAS still matches: a late fill is refused
md user:42 I T30             # invalidate: keep serving as stale for 30 s, one client refreshes
```
`I` changes the CAS, so a loader that started before the invalidation cannot overwrite with old data. That is the lease from `patterns.md`. The older binary protocol is deprecated, so prefer text and meta.

## Sharding and failure

Clients hash keys with consistent hashing (ketama). All clients in all languages need the same algorithm, the same server order and names, and the same weights.

Never use `hash % servers`. Going from N to N + 1 servers moves N/(N + 1) of the keys: 80% for 4 → 5, and every moved key is a miss that reaches the database at the same moment. A ring moves about 1/(N + 1). Use 100-200 points per server.

On node failure, two options:
- **Rehash** its keys to the others: more load on survivors, stale data when it returns.
- **Fail fast** to a small standby *gutter* pool with short TTLs: safer at scale.

Meta's **mcrouter** adds pools, failover, replication to several pools, shadowing and warm-up routing. Memcached also ships its own proxy mode, configured in Lua; check the current docs for its status. AWS ElastiCache clients support auto-discovery.

Replication when needed: the client or proxy writes to two pools and reads from the nearer one, as in [Netflix's EVCache](https://medium.com/netflix-techblog/caching-for-a-global-netflix-7bcc457012f1), which is built on Memcached.

## Extstore (flash tier)

Keeps keys, metadata and a 12-byte pointer in RAM and moves values to flash. By default only items above 512 bytes are moved (`ext_item_size`).
```
memcached -m 65536 -t 8 -c 20000 -o ext_path=/nvme/ext:500G
```
Good for larger values where longer retention raises the hit rate. Poor for tiny values, since the RAM index dominates. Contents are lost on restart. Watch flash write volume. See [extstore docs](https://docs.memcached.org/features/flashstorage/).

## Configuration

| Flag | Default | Advice |
|---|---|---|
| `-m` | 64 MB | Always set. Item memory only: add room for the hash table and connection buffers |
| `-c` | 1024 | Raise; reaching it makes clients hang, seen as `listen_disabled_num` |
| `-t` | 4 | Up to the number of physical cores |
| `-I` | 1 MB | Avoid raising far; split instead |
| `-f` | 1.25 | Lower for uniform sizes |
| `-U` | 0 (UDP off since 1.5.6) | Keep off: open UDP was abused for huge reflection attacks in 2018 |
| `-l` | All interfaces | Bind to a private address. There is no authentication by default |

## Monitoring

`stats`: `get_hits`, `get_misses`, `evictions`, `curr_connections`, `listen_disabled_num`, `bytes` against `limit_maxbytes`, `cmd_touch`, `cas_badval`. `stats items` per class: `evicted_time` (idle seconds of the last victim: low means churn), `outofmemory`, `reclaimed`. `stats slabs`: page distribution.

For hot keys and traffic by key: `watch fetchers` for short periods, or passive packet capture. [Box's memsniff](https://blog.box.com/blog/introducing-memsniff-robust-memcache-traffic-analyzer/) reads `GET` *responses* off the wire and shows size, request rate and bandwidth per key, so the server does no extra work for it:
```
sudo memsniff -i eth0          # live; needs root
sudo memsniff -r eth0.pcap     # from a tcpdump file
```
Box reported it on a server handling about 350,000 requests/s: 4-5 cores used, 99.99% of packets handled, and 99.9% with the network card nearly saturated by a hot key. Budget those cores before you start it on a CPU-bound node. As announced it counted only `GET` hits over the text protocol; misses, binary protocol and Redis were roadmap items. It cannot read TLS traffic. Check that the project is still maintained.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Evictions with free memory | Slab imbalance | `slab_automove`, restart one node at a time, tune `-f` |
| Clients hang on connect | Connection limit | Raise `-c`, pool, proxy |
| `SERVER_ERROR object too large for cache` | Over the item limit, often ignored by clients | Compress, split, log it |
| Hit rate falls after adding a node | Modulo hashing | Consistent hashing |
| Multi-get slows as nodes grow | Fan-out to every node | Fewer, larger nodes; pools; replicate the hot pool |
| Random staleness | Clients disagree on the ring | One shared config source |

The multi-get "hole": splitting 100 keys over twice as many nodes doubles the packets for the same work, so if servers are CPU-bound on request handling, adding nodes gains little. *Replicate* the pool instead.

## Deeper

- "Scaling Memcache at Facebook" (NSDI 2013): leases, gutter, regional pools, cold cluster warm-up. The single most useful paper on this topic.
- MemC3 (NSDI 2013) on cuckoo hashing and CLOCK; Segcache (NSDI 2021) on grouping objects by TTL to remove expired data cheaply.
- Source: `items.c` (segmented LRU), `slabs.c`, `proto_text.c`.
