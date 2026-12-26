# Compression

Compression trades CPU for bytes. It pays when the bytes are the constraint: slow links, paid egress, disk, cache memory. It hurts when CPU is the constraint or the data is already compressed.

## Will it help? Break-even

Without pipelining, compress if

`size/Vc + (size/r)/B + size/Vd < size/B`

(`Vc`, `Vd` = compress and decompress speed, `r` = ratio, `B` = bandwidth.)

1 MB, Vc 500 MB/s, Vd 1 GB/s, ratio 2.5:

| Link | Raw | Compressed | Verdict |
|---|---|---|---|
| 1 Gbps (125 MB/s) | 8 ms | 2 + 3.2 + 1 = 6.2 ms | Helps |
| 10 Gbps (1.25 GB/s) | 0.8 ms | 2 + 0.32 + 1 = 3.3 ms | Hurts latency |
| Mobile, 10 Mbps | 800 ms | 2 + 320 + 1 = 323 ms | Helps greatly |

With streaming, stages overlap and throughput is that of the slowest stage. Even when latency worsens inside a data centre, lower cross-zone fees or fewer cache nodes may justify it.

## Choosing an algorithm

Approximate, per core, on text-like data. Benchmark with your own payloads (`lzbench`, `zstd -b1 -e19 file`).

| Algorithm | Compress | Decompress | Ratio | Use |
|---|---|---|---|---|
| LZ4 | 500+ MB/s | several GB/s | ~2 | RPC, caches, logs, file systems, hot storage |
| Snappy | 400+ MB/s | 1+ GB/s | ~2 | Existing ecosystems |
| zstd 1-3 | 300-500 MB/s | ~1+ GB/s | ~2.8-3 | Best general default for storage and internal traffic |
| gzip 6 | 30-80 MB/s | 300-400 MB/s | ~3 | Compatibility |
| Brotli 4-5 | ~50-100 MB/s | ~400 MB/s | ~3.2 | Dynamic web text |
| Brotli 11 | ~0.5-1 MB/s | ~400 MB/s | ~3.7 | Static assets, at build time only |
| zstd 19+ | a few MB/s | ~1 GB/s | ~3.6 | Write once, read often |

Two facts to keep: decompression speed barely depends on level, and small messages compress badly since there is no history. A **trained dictionary** fixes the latter for many similar small records (JSON documents, protobuf rows): `zstd --train samples/* -o dict`. Version the dictionary ID with the data and never delete a dictionary still in use.

How strongly size and repetition matter: in [eBay's Java test on real shopping-cart JSON (2017)](https://www.ebayinc.com/stories/blogs/tech/how-ebays-shopping-cart-used-compression-techniques-to-solve-network-io-bottlenecks/) the same codecs ranged from almost nothing to over 60x.

| Original size | Snappy | LZ4 high mode | gzip |
|---|---|---|---|
| 687 B | 1.1x | 1.2x | 1.5x |
| 15 KB | 3.8x | 4.6x | 5.8x |
| 126 KB | 5.9x | 15x | 17x |
| 1.4 MB | 7.9x | 80x | 61x |

At 126 KB, compress plus decompress took 2.2 ms for LZ4 high and 4.8 ms for gzip. So the "~2" in the table above is for mixed text; repetitive JSON does far better. Do not reuse their timings: Snappy's first call shows 188 ms and LZ4 fast mode shows a flat ~16 ms to decompress anything, which look like library loading and buffer handling rather than codec speed. zstd was not tested.

## HTTP compression with Brotli and zstd

- Browsers send `Accept-Encoding`; the server replies with `Content-Encoding` and must add `Vary: Accept-Encoding`, or caches hand Brotli to clients that cannot read it.
- Browsers advertise Brotli only over HTTPS. Brotli includes a built-in dictionary of web text, which is why it does well on small HTML, CSS and JS.
- **Static**: precompress at build with Brotli 11 plus gzip 9. Expect 13-30% off gzip for text assets, by content (figures below). For the gzip fallback, zlib level 9 gains under 1% over level 6; libdeflate or Zopfli gain 3-10% and stay compatible.
- Set the Brotli window no larger than needed, `(1 << bits) - 16` ≥ file size. A bigger one only costs client memory.
- **Dynamic**: Brotli 4-5, zstd ~3 or gzip 5-6. Brotli 11 on dynamic responses is a classic mistake: 100 KB at 1 MB/s is 100 ms of CPU per request.
- `zstd` as a content coding is supported in recent Chrome and Firefox; check current tables for Safari. Always keep gzip as fallback.
- **Shared dictionaries** (`dcb`, `dcz`; compression dictionary transport) compress a new bundle against the version the browser already has, so a small code change ships as a small delta. Support varies, check MDN.
- Skip: JPEG, WebP, AVIF, MP4, WOFF2, zip, and bodies under ~1 KB (they already fit in one packet or few).
- Flushing: buffered compression delays streaming HTML and server-sent events. Flush at useful boundaries, accept a slightly lower ratio.

```nginx
gzip on;  gzip_comp_level 5;  gzip_min_length 1024;  gzip_vary on;
gzip_types text/css application/javascript application/json image/svg+xml;
gzip_static on;            # serve prebuilt .gz
# ngx_brotli module (third party, build or package separately)
brotli on;  brotli_comp_level 4;  brotli_static on;   # serve prebuilt .br
brotli_types text/css application/javascript application/json image/svg+xml;
```

Verify: `curl -s -o /dev/null -H 'Accept-Encoding: br' -w '%{size_download}\n' https://example.com/app.js` and compare with `gzip` and `identity`.

**Security**: BREACH-style attacks infer secrets when a response is compressed that contains both a secret and attacker-controlled input. Mask CSRF tokens per response, separate secrets from reflected input, or do not compress those responses. Limit decompressed size when accepting compressed uploads (zip bombs).

Rollout order: CDN or edge first, static assets, then HTML and JSON, watching origin CPU and field p75 load times.

### What Brotli gave in practice

| Company | Bytes | User-visible effect |
|---|---|---|
| [LinkedIn (2017)](https://engineering.linkedin.com/blog/2017/05/boosting-site-speed-using-brotli-compression), static JS and CSS | Level 11 is 30% below gzip 6 on one large JS file | 50/50 A/B test, p90 feed load: 2-3.6% faster in the US, 6-6.5% in India |
| [Dropbox (2017)](https://dropbox.tech/infrastructure/deploying-brotli-for-static-content), all static assets | 20% on average; JS 13-25%, CSS 20-30%, Cyrillic and Asian language packs up to 31% over gzip 9 | Only a minor change in p90 time to interactive; web tier CPU down ~15% from precompressing |
| [Yelp (2017)](https://engineeringblog.yelp.com/2017/07/progressive-enhancement-with-brotli.html), one asset | ~17% | About 80% of Android browser requests got Brotli |
| [Treebo (2020)](https://tech.treebo.com/a-tale-of-brotli-compression-bcb071d9780a) | ~25% | Lighthouse up 10-13 points (lab score; the text gives both numbers) |

So promise bytes, not speed. Dropbox names why little changed: returning users have the files cached, the CDN is near, and script execution dominates. LinkedIn says the same from the other side: on 3G about 80% of load time is download, on cable it is CPU. Gains concentrate on slow links and first visits.

Cost of level 11 in LinkedIn's benchmark of that file: 11.9 s to compress, against 0.17 s for gzip 6 and 0.19 s for Brotli 5. Decompression was slightly faster than gzip. That is fine once per build, impossible per request. Limit it to JS, CSS and SVG if build time hurts. For dynamic data Dropbox's early choice was level 5; LinkedIn's first tests gave 10-20% smaller than gzip at equal speed.

### Getting it through a CDN

Failure to plan for: the CDN rewrites `Accept-Encoding` to gzip-or-nothing, so the origin never sees `br`; or it ignores `Vary` and serves Brotli to a client that cannot read it. Test with repeated `curl` calls per encoding against a *cached* object.

| Approach | How | When |
|---|---|---|
| Normalise the header in the cache key | Reduce it to `br`, `gzip` or none before lookup | CDN lets you script or configure it. Never key on the raw header; it has a very long tail of values |
| Separate URL per encoding | The app reads `Accept-Encoding` and writes the `.br` asset URL into the HTML. LinkedIn did this to work across five CDNs, stripping and restoring `Content-Encoding` by path | Several CDNs, or poor `Vary` support. The HTML itself must then vary |
| Try `.br` on miss, fall back | Yelp rewrites the backend URL only on a cache miss, and restarts with the gzip file if `.br` is absent. The result is cached under the original key, so a missing `.br` costs one extra fetch, not one per request | Only some assets have a Brotli version |

Compress at build and verify by decompressing. With modern and legacy bundles, each file has six variants (raw, gzip and Brotli for both); Treebo compressed at run time behind the CDN instead, which spends CPU after each deployment.

Source corrections: these articles say Safari and most CDNs lack Brotli. Both have supported it for years (from memory; for example CloudFront through its cache policy), so try the built-in option first and use the workarounds only where it fails.

Not opened: [Booking.com](https://medium.com/booking-com-development/bookings-journey-with-brotli-978b249d34f3), [Akamai on Brotli's potential](https://blogs.akamai.com/2016/02/understanding-brotlis-potential.html).

## Compression in caches and RPC

Large cache values cause network saturation before memory runs out: 10,000 GET/s × 100 KB = 1 GB/s = 8 Gbps from one node. LZ4 at 2.5x brings it to 3.2 Gbps and stores 2.5x as many items. The clients pay the CPU, which scales horizontally; the cache node does not.

- Compress in the client, above a threshold (1-2 KB), and store a one-byte codec marker so formats can coexist and roll back.
- Compare first with storing less: drop fields, shorter keys, binary encoding. Compression over a compact encoding gains less.
- gRPC: enable per method; no gain for small messages.
- Kafka: set `compression.type` on the producer (`lz4` or `zstd`) with some `linger.ms`, as whole batches compress together. Keep the broker/topic setting at `producer` to avoid recompression.

### Case: replication traffic, and a rollout to copy

In late 2016 [eBay's cart service](https://www.ebayinc.com/stories/blogs/tech/how-ebays-shopping-cart-used-compression-techniques-to-solve-network-io-bottlenecks/) used MongoDB as a cache in front of Oracle. The oplog hit network limits, replicas fell behind, stale carts counted as misses, and every miss triggered an expensive recompute. Sharding the document meant rewriting business logic, and partial updates would still have touched most of the document. Only one service talked to the store, so client-side compression (LZ4 high mode) was the quick fix.

Result: oplog writes fell from about 150 to 11 GB/hour (93% less) and average document size from 32 to 5 KB (84% less), with hardly any change in client CPU. (Source correction: the article calls these drops of "1300%" and "600%"; a drop cannot exceed 100%.)

Rollout with separate read and write switches, each per host and by configuration:

| Step | Write mode | Read mode |
|---|---|---|
| 1. Ship the code switched off | plain | plain |
| 2. One host, then all | both fields | plain, then *verify*: read plain, decompress the other and compare |
| 3. One host, then all | both | compressed |
| 4. Finish | compressed only | compressed |

- Store codec name and both sizes beside the data. They make codec changes possible, detect corruption and give free statistics.
- Dual writing makes traffic *worse* before it gets better. Check that there is room for it.
- Never enter a state where a reader expects plain data that writers no longer produce.
- You lose server-side queries on the compressed field. Keep filter keys outside it.

Not opened: [DoorDash Redis compression](https://doordash.engineering/2019/01/02/speeding-up-redis-with-compression/).

## Compression at rest

Columnar formats win first through encoding (dictionary, run-length, delta, frame of reference), then a general codec. Sorting by a low-cardinality column can beat any change of codec. Larger blocks compress better but force more decompression per point read: 16 KB for random reads, 64 KB-1 MB for scans. LSM stores commonly use LZ4 in upper levels and zstd in the bottom one, where most data sits. Compress **before** encrypting; ciphertext does not compress.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Origin CPU jumps after enabling | High level on dynamic content, or double compression at app and proxy | One place compresses; lower level |
| Garbled pages for some clients | Missing `Vary`, or header without matching body | Fix the cache key and headers |
| Range requests or ETags break | On-the-fly encoding changes the bytes | Weak ETags; no ranges on encoded dynamic bodies |
| Memory spikes | Large windows × many streams | Smaller window, limit concurrency |
| Unreadable old records | Dictionary or codec removed | Marker byte, retain decoders |

Monitor: ratio by content type, CPU share in codec functions, share of responses by encoding, bytes egressed, decompression errors.

## Level 5

RFC 7932 (Brotli), RFC 8878 (zstd), RFC 9842 (compression dictionary transport); Collet's writing on finite state entropy; Duda, "Asymmetric numeral systems"; Abadi et al. on compression in column stores.
