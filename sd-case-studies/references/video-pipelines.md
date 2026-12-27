# Video processing pipelines

Tags: [V] opened and checked December 2026, [S] secondary, [R] recalled.

Contents: The pipeline, Sizing, Egnyte (a mid-size pipeline), YouTube, YouTube VCU, Netflix encoding, Netflix file placement, Disney+ launch day, GIPHY origin shield, Live video (Facebook, Hotstar, Justin.tv, choosing latency), Zoom video calls, Failure modes, Others

## The pipeline

```text
client ─resumable upload─► object store ─event─► orchestrator (durable workflow)
   probe → split at keyframes → encode chunks x renditions (parallel) → check quality
   → stitch and package (HLS/DASH, CMAF) → encrypt → publish manifest → CDN
   side branches: thumbnails, captions, moderation, copyright match
```

| Step | Decision | Default |
|---|---|---|
| Upload | Through the app or straight to storage | Pre-signed multipart upload direct to object storage; resume by part |
| Split | Chunk length | At scene cuts or fixed 2-10 s with closed GOPs, so chunks encode independently |
| Encode | Codecs and ladder | H.264 for reach; add HEVC, VP9 or AV1 where watch time pays for it |
| Package | Segment length | 4-6 s for on demand; 1-2 s or partial segments for low-latency live |
| Publish | When is it watchable? | As soon as one low rendition is ready; add higher ones later |
| Orchestrate | State | Durable workflow with idempotent steps; output path is a hash of input and settings |

**Why chunks**: a two-hour film encodes in the time of its slowest chunk plus overhead, a failed worker loses seconds of work, and spot instances become usable. The cost is a small quality loss at boundaries and rate control that must be coordinated.

**Example commands** (ffmpeg; check flags against your build):

```bash
# split without re-encoding; cuts land on existing keyframes
ffmpeg -i in.mp4 -c copy -map 0 -f segment -segment_time 6 -reset_timestamps 1 c_%05d.mp4

# one rendition with fixed 2 s keyframes at 30 fps, so all renditions align for switching
ffmpeg -i in.mp4 -vf scale=-2:720 -c:v libx264 -preset medium -crf 21 \
  -maxrate 3M -bufsize 6M -g 60 -keyint_min 60 -sc_threshold 0 \
  -c:a aac -b:a 128k -f hls -hls_time 6 -hls_playlist_type vod v720.m3u8
```

Renditions whose keyframes do not line up cause visible glitches on quality switches. This is the most common first bug.

## Sizing

**Storage per hour of video.** Assumed ladder 8 + 5 + 3 + 1.5 + 0.8 + 0.4 = 18.7 Mbps. 18.7 x 3,600 / 8 = 8,415 MB, about 8.4 GB per hour for one codec, plus the original.

**Encoding.** YouTube is widely quoted at 500+ hours uploaded per minute [S]. That is 500 x 60 = 30,000 minutes of video per minute, or 30,000 real-time streams at once *per rendition*. If software needs an assumed 4 core-seconds per video second for one 1080p rendition, that rendition alone needs 120,000 cores running constantly. This explains custom hardware there, and why it is irrelevant to someone ingesting 5 hours a day (5 x 3,600 x 4 = 72,000 core-seconds = 20 core-hours).

A measured check on that assumption: Egnyte's whole HLS job took 25-40% of play time on 4 CPUs in 2018 [V, below], so 1.0-1.6 CPU-seconds per video second for its set of renditions. At the other end, one nine-episode season of a Netflix series took 190,000 CPU-hours [V, 2017]. Cost depends on codec, preset and number of outputs far more than on duration, so benchmark your own settings.

**Egress usually dominates.** 100,000 viewing hours a day at 4 Mbps average = 1.8 GB per hour, 180 TB per day. At an illustrative $0.02/GB that is $3,600 a day. Encoding is paid once per title and egress per view, so better compression pays off on popular titles only.

**Break-even for an extra codec**: `views x hours x GB_per_hour x saving x price_per_GB > encode cost`. With 1.8 GB/h, 30% saving and $0.02/GB, each viewing hour saves about 1.1 cents. A $5 encode needs about 460 viewing hours. So encode everything in H.264 and re-encode in a better codec once a title proves popular.

## Egnyte: a pipeline at ordinary scale

Source: [Egnyte engineering, December 2018](https://www.egnyte.com/blog/post/transcoding-how-we-serve-videos-at-scale) [V]. Business file sharing, 20% of stored data is video. For most teams this is a better model than YouTube or Netflix.

**Measure first.** Two facts settled the design: most previews came at least a few hours after upload, so asynchronous transcoding was fine; and most streamed files were already MP4, which plays natively, so MOV files went first and MP4 fell back to the original until its HLS version was ready.

| Choice | Rejected | Reason |
|---|---|---|
| Transcode after upload or link sharing | On play | Large files are too slow without costly machines |
| FFmpeg in-house | Outside vendor | They computed 90% lower cost, plus compliance |
| Containers on Kubernetes | Serverless functions | Too early for long CPU-heavy jobs in 2018 |
| 4 CPUs per job, more jobs | GPUs, or more CPUs per job | GPUs were faster but dearer; extra CPUs gave less and less |
| Separate domain, network and servers for video | Sharing with the API | A viral file must not slow the main product |

**What needed care**

- **Queue leases**: jobs can run for hours, so the lease must be renewable or the message is delivered twice. They went back to an older client library because the newest could not extend it long enough.
- **Stuck jobs**: a running process is not progress. The health check fails if FFmpeg stops producing segments, or if messages wait but none arrive. A restart lets the lease lapse and another worker takes over.
- **Autoscaling on backlog**, with an alert when the maximum is reached. They call it the most important control on both cost and wait time.
- **Preemptible nodes** for savings, with some regular nodes as a floor.
- **Derived objects**: outputs were 20-50% of the source size, live and die with the source, and may be stored less carefully since they can be rebuilt.
- Video servers scale on open connections, not CPU.

**Does not transfer** when people expect to watch within seconds of upload; the team listed that as its next problem. Re-check the vendor and serverless verdicts, since both markets have moved.

## YouTube

Source: [High Scalability, notes on a talk video](http://highscalability.com/youtube-architecture) [V]. The page is undated; it covers 2005 to about 2007.

- About 100 million views a day by July 2006 with nine engineers and administrators listed; a later note says a billion (October 2009 [R]). 100 million / 86,400 = 1,157 views/s on average.
- **Popular against long tail**: popular videos go to a CDN and are served from memory. Videos with 1-20 views a day come from their own sites, where caching barely helps and random disk seeks dominate.
- **Thumbnails were harder than videos**: about four per video, small, many per page. They hit seek, directory-size and web server limits, and moved to Bigtable, which packs small objects together. On the way, a reverse proxy in front fell from 300 to 20 requests/s as load grew, and a rebooted machine needed 6-10 hours to warm its cache. Haystack solved the same problem at Facebook.
- **Database path**: one MySQL → replicas → replica lag, because replication was single-threaded → split important traffic (watch pages) from the rest → shard by user, which cut hardware by about 30% and removed lag.
- **Latency is not equal**: video needs bandwidth and could come from any data centre. Thumbnails, up to 60 on a page, needed a near one. Decide placement per object type.
- **Python was not the bottleneck**: web code mostly waited on other services. Pages took under 100 ms, with C extensions for encryption.
- **Buy, then build**: rented servers, then own space in 5-6 data centres, with a CDN for popular videos because building one would have been slow and costly.
- **More habits** ([newsletter retelling, 2023](https://newsletter.systemdesign.one/p/youtube-scalability) [S]): random jitter on the cache expiry of popular videos, so copies do not all expire together; a separate cluster for watch pages; view counts shown approximately and updated later; and people see their own comments at once while others may see them later.

> Source correction: that article offers the bloom filter as today's way to approximate such a counter. A bloom filter answers "have I seen this item?" and does not count views. Use batched or sharded counters for totals, and HyperLogLog for unique viewers.

- That sharding work became Vitess [R], later adopted by Slack. Talks: [scalability at YouTube, 2012](https://www.youtube.com/watch?v=w5WVu624fY8), [scaling the backend](https://www.youtube.com/watch?v=5yDO-tmIoXY&feature=youtu.be).

## YouTube: hardware encoding

Sources: guide [S]; [Warehouse-Scale Video Acceleration, ASPLOS 2021](https://research.google/pubs/warehouse-scale-video-acceleration-co-design-and-deployment-in-the-wild/) and [YouTube's post](https://blog.youtube/inside-youtube/new-era-video-infrastructure/) (search excerpts).

The Video Coding Unit is a custom chip for transcoding. Each has 10 encoder cores; a card carries two chips and a host holds 10 cards, so 20 chips [S]. Reported gain: 20-33x efficiency over a well-tuned software baseline [S].

Why it was worth it: enormous stable volume, one well-defined job, and a demanding codec (VP9 costs about five times H.264 to encode [S]) whose bandwidth saving was wanted for every upload.

Design ideas that transfer to GPUs or any shared accelerator [R]:

- Decode once and produce all renditions on the same device (multiple-output transcoding); moving raw frames costs more than encoding.
- Schedule by separate resource dimensions (decoder, encoder, memory), not "one job per device".
- Verify output. A faulty accelerator returns wrong frames quickly and attracts more work because it looks fast.
- Keep a software fallback.

For everyone else: use a managed transcoder, then cloud GPUs or media chips, and build only if transcoding is a top cost line.

## Netflix: encoding for quality

Posts listed: [High Quality Video Encoding at Scale](https://netflixtechblog.com/high-quality-video-encoding-at-scale-d159db052746) and [Optimized shot-based encodes](https://netflixtechblog.com/optimized-shot-based-encodes-now-streaming-4b9464204830) (page refused loading).

Netflix is the opposite of YouTube: a small catalogue, each title watched very often, and hours available before release. So it spends far more compute per minute.

| Step | Idea |
|---|---|
| Fixed ladder | Same bitrates for every title. Wastes bits on cartoons, starves grainy action |
| Per title | Encode many bitrate and resolution pairs; keep the convex hull of quality against bitrate |
| Per shot | Choose settings for each shot at equal quality slope, since a shot is visually uniform |

Reported: about 50% lower bitrate for 4K at equal quality against the earlier fixed ladder [S, press coverage of the 2020 post]. Smaller figures (28-38%) in other sources use other baselines, so never quote a saving without its baseline. Quality is judged with VMAF, a perceptual metric Netflix published [R]. Guard against tuning to the metric: keep human checks for dark scenes and film grain.

**Volume, 2015-2017** (second-hand overviews: [2015](http://highscalability.com/blog/2015/11/9/a-360-degree-view-of-the-entire-netflix-stack.html), [2017](http://highscalability.com/blog/2017/12/11/netflix-what-happens-when-you-press-play.html) [V]): up to 300,000 CPUs at a time, about 2,200 device types, over 70 programs in the pipeline. *Stranger Things* season 2 became 9,570 video, audio and text files. Sources are checked on arrival and rejected if damaged, chunks are checked after encoding, and the joined file is checked again. A title can go from source to CDN in as little as 30 minutes. The 2015 page gives both "over 50" and 120 encodes per title, so quote neither as fact.

**Transfers cheaply**: use capped constant-quality encoding (`-crf` with `-maxrate`), which gives easy content fewer bits by itself. That captures part of the per-title gain with no search.

## Netflix: placing files before anyone asks

Source: [High Scalability, December 2017](http://highscalability.com/blog/2017/12/11/netflix-what-happens-when-you-press-play.html) [V], second-hand.

- Open Connect runs thousands of servers at over 1,000 sites, inside internet providers or at exchanges. They are ordinary PC parts with FreeBSD and NGINX.
- Each night every server asks a service in AWS which files it should hold, based on what that place is predicted to watch tomorrow. It copies from a neighbour first, then a nearby site.
- Copies move off-peak. Popular titles go on more servers at the same site. A title opens to viewers only when enough servers hold it.
- Small servers hold part of the catalogue, large ones all of it, so a request missing locally still has a known home.

**Why this works**: a catalogue of thousands, known viewers, and a day's notice. User uploads have none of these, so YouTube-like sites need pull-through caches. Pre-loading still helps for scheduled releases, game patches and app updates.

## Disney+: launch day

Source: [newsletter retelling, April 2024](https://newsletter.systemdesign.one/p/disney-architecture) [S], drawing on a 2020 AWS talk. Launch in November 2019 [R]; the title says 11 million users on day one, while its own reference says 10 million subscribers.

The problem was a day-one load nobody could forecast, on a new system with no history.

- **Partition before launch.** DynamoDB adds partitions as traffic grows, but not instantly, and requests are throttled meanwhile. The tables were split in advance, with autoscaling for later growth.
- **Copies of hot items.** A popular title's metadata was stored under several partition keys, and each read picked one at random. This suits data that is read constantly and changed rarely, because every update must reach all copies.
- **A database as the cache.** They cached popular catalogue queries in DynamoDB although an in-memory cache is the usual tool. They could not size a cache cluster for an unknown load, and the team already ran DynamoDB. That is a deliberate trade of some latency for one less thing to scale.
- **Resume position** is a stream: the player sends progress to Kinesis, and the result goes to a table replicated between regions. Losing one update costs the viewer seconds.

**Transfer**: before a launch, ask each autoscaling component how long it takes to react, and set its starting size for the peak. Tables, load balancers and functions all have such a delay.

> Source correction: the article says replicated tables prevent an outdated watchlist after failover. Replication between regions was asynchronous, so a write made just before the failure can be missing or arrive late [R].

## GIPHY: a shield in front of the origin

Source: [newsletter retelling, October 2023](https://newsletter.systemdesign.one/p/cdn-explained) [S]. 10 billion GIFs a day to over 1 billion people through Fastly; files in S3, metadata in DynamoDB. 10 billion / 86,400 = 116,000/s on average, which agrees with the 100,000 requests/s quoted, so the peak must be higher.

Edge caches alone do not protect an origin from a new viral file: each of many edge sites misses separately. An **origin shield** is a second cache layer that all edges must ask first. With 100 edge sites, a new file costs the origin up to 100 fetches without a shield and about one with a single shield that merges misses.

It adds a hop on each edge miss and concentrates load on the shield, so place it near the origin. It helps most when many sites request the same new objects, and little when requests are unique.

## Live video

### Facebook Live, 2015-2016

Sources: [Facebook engineering, December 2015](https://engineering.fb.com/2015/12/03/ios/under-the-hood-broadcasting-live-video-to-millions/) [V]; [High Scalability, June 2016](http://highscalability.com/blog/2016/6/27/how-facebook-live-streams-to-800000-simultaneous-viewers.html) [V], notes on a [talk](https://www.youtube.com/watch?v=IO4teCbHvZw) by one of the same engineers.

Live reverses the caching problem: each segment is new and everyone wants it at the same second.

```text
phone ─RTMP─► live server (transcode) ─► origin cache ─► edge site: cache ─► proxy ─► player
```

- Over 98% of segments came from the edge in 2015. The remaining 1.8% was still too much. With an assumed 1 million viewers fetching a 3 s segment, demand is 333,000 requests/s and 1.8% is 6,000/s at one origin.
- **Fix 1: coalesce at the edge.** The first miss goes upstream; later requests for the same segment wait and are answered from cache. The origin cache does the same across edges. In nginx this is `proxy_cache_lock`.
- **Fix 2: cache in the proxy too.** Coalescing sends every viewer of one stream to one cache host, which becomes the hot spot. A small cache in each proxy means only one request per proxy reaches that host.
- **Fix 3: predict load per site.** Users go to the nearest site with room, but a spike can fill a site before its load report arrives. The measuring window was cut from 90 s to 3 s, and a curve fitted to recent intervals estimates load ahead, which also stops traffic swinging between sites. (The notes also give 30 s intervals, so the exact window is unclear.)
- **Delivery**: 3 s HLS segments in 2015 were reliable but slow. For small interactive broadcasts, RTMP push with about 64 ms chunks cut delay about 5x, to a 2-3 s target, but needed a custom proxy because it is not HTTP. The 2016 notes describe 1 s MPEG-DASH segments, about 15% smaller than HLS.
- **Upload is the weak link**: a phone may have 100-300 Kbps, while audio needs 64 and standard video 500. The phone measures bytes sent and lowers the video bitrate.
- **Test**: a worldwide load generator imitated viewers at 10 times production load, and exposed faults in the predictor.

- **Choosing the live server** ([newsletter retelling, May 2024](https://newsletter.systemdesign.one/p/live-streaming-architecture) [S]): consistent hashing on the stream ID. A broadcaster whose connection drops returns to the same server and its state, and if that server dies, the hash gives the next one. One edge server is said to handle 200,000 requests/s.

Peak in the title case: over 800,000 viewers on one stream in 2016. The 2018 Thai cave rescue reached 7.1 million at once [S, same retelling].

```nginx
proxy_cache_lock on;            # one request fills a missing key
proxy_cache_lock_timeout 3s;    # waiting requests go upstream after this
proxy_cache_use_stale updating error timeout;
```

### Hotstar, 2018-2019: planning for a cricket final

Source: [newsletter retelling, September 2023](https://newsletter.systemdesign.one/p/hotstar-scaling) [S], based on the company's posts. 25 million concurrent viewers, then a record; the company said the same methods would reach 50 million.

- **Autoscaling is too slow for a match.** A new server needed about 90 seconds to become healthy, and crowds can arrive faster than that. Capacity was estimated from past matches and started beforehand. If viewers join at an assumed 1 million a minute, 1.5 million arrive before the first new server helps.
- **Machines can run out.** AWS limits how many servers of one type are available, so the fleet mixed instance types. Autoscaling rules were their own script.
- **Ready images**: configuration tools that run at boot (Chef, Puppet) add delay, so containers carried everything needed.
- **Panic mode**: the server tells clients it is overloaded, clients back off exponentially, and side features such as recommendations are switched off so their servers can be reused. Subscription, metadata and streaming are kept. Users can also pass around a failed optional step.
- **Against herds**: jitter on client requests, client caching, and TTLs watched at *every* cache level. A long enough TTL also keeps pages working while an origin is down.

**Transfer**: rank features before the event, and give each optional one an off switch and a client that copes without it. Pre-warming needs a known start time; an unannounced spike has to be met by spare capacity and shedding.

The emoji stream from the same matches is in [messaging-realtime.md](messaging-realtime.md).

### Justin.tv, 2010

Source: [High Scalability, March 2010](http://highscalability.com/blog/2010/3/16/justintvs-live-video-broadcasting-architecture.html) [V], an interview with a founder. The company later became Twitch [R].

About 2,000 incoming streams at a time, 45 Gbps average, 110 Gbps daily peak, 500 Gbps largest spike, from about 200 servers of 1 Gbps each. So the fleet could send 200 Gbps, and the largest spike had to spill to a CDN.

- **Live cannot be oversubscribed.** A recorded video buffers through a short shortage; a live one stalls for everybody at once.
- **Smart controller, simple servers.** *Usher* assigns each viewer by server and site load, the servers already carrying the stream, and whether the viewer's provider peers with them. When viewers arrive fast, the stream is copied to more servers in a tree, in as little as three seconds. Any server can receive or send.
- **Cost drove the platform.** Their figures per customer from about 2007: CDN $0.135, AWS $0.0074, own data centre $0.0017. AWS also gave too little network throughput then. Sites were chosen for free peering with home internet providers, not for redundancy.
- **Recording stays off the live path**: video goes from memory to viewers, while the receiving server writes the archive.
- **Chat in rooms of 200** instead of one room of 100,000. This made chat both readable and easy to partition. Changing the product was cheaper than scaling it.
- **Maintenance** waits until a server's viewers leave, so rotations are slow.
- Their stated regret was building a video server they should have bought. The later rule: put your logic beside standard software, not inside it.

**Aged**: Flash and RTMP playback are gone, HTTP streaming won, and cloud prices and networks differ. The controller, the spill to a CDN and the peering logic remain valid.

### Choosing latency

**Latency by protocol** [R]: standard HLS/DASH 15-30 s; short segments 6-10 s; LL-HLS or low-latency DASH 2-5 s; WebRTC under 1 s but costlier per viewer. Pick the slowest that the product tolerates. An auction needs under a second; a concert does not.

**Lesson from Netflix, November 2024**: the Tyson-Paul fight peaked at 65 million concurrent streams by Netflix's count, and viewers reported buffering [S]. A CDN designed around files placed in advance is not proven for live, where nothing can be placed ahead.

## Zoom: video calls without server encoding

Source: [newsletter retelling, December 2023](https://newsletter.systemdesign.one/p/zoom-architecture) [S], based largely on Zoom's own marketing posts, so read it as a description of the approach and not as a measured comparison.

The server **routes and does not process**. Each participant's stream is forwarded separately, and the client decodes and arranges them. Mixing everyone into one picture on the server would need a decode and an encode per meeting layout.

| Design | Server cost | Client cost | Fits |
|---|---|---|---|
| Peer to peer | None for media | Uploads one copy per other person | 2 people; Zoom uses it there |
| Forwarding server | Bandwidth, little CPU | One upload, several decodes | Most group calls |
| Mixing server | Decode and encode | One stream down | Weak or old devices, dial-in, recording [R] |

- **Different receivers, one upload**: *scalable video coding* builds the stream in layers. The base layer gives a usable small picture, and each further layer adds detail. A phone takes the base, a large screen takes all. The alternative, *simulcast*, uploads several complete versions: simpler and widely supported, but it costs more upload [R].
- **Transport**: UDP first, because late video is useless; TCP and then HTTPS when a network blocks it.
- **The client decides**: it measures loss and delay and adapts what it sends.
- **Placement**: clients join the nearest data centre. Servers are grouped into meeting zones, each run by a controller.

**Sizing the forwarding server** (assumed 1 Mbps per video): 10 people who all see each other means 10 Mbps in and 10 x 9 = 90 Mbps out. At 100 people, 9,900 Mbps out. Output grows with the square of the meeting, so send only the streams visible on screen, and lower layers for small tiles.

> Source correction: the title's "300 million video calls a day" and its "users" are wrong. Zoom's April 2020 figure was 300 million daily meeting *participants*, and one person in three meetings counts three times [R].

## Failure modes

| Symptom | Likely cause | Fix |
|---|---|---|
| Video stuck in "processing" | One chunk failing repeatedly | Per-chunk retry limit; fall back to another encoder; publish the finished renditions |
| Jump or audio drift at intervals | Chunk boundaries or audio priming | Encode audio whole; closed GOPs; check timestamps |
| Encode queue grows after a viral event | Fixed workers | Scale on oldest job age; low rendition first |
| Edge fine, origin overloaded | Misses not merged, or cache keys include tokens | Coalesce; remove signatures from the key |
| Rebuffering for one ISP | Peering congestion | Multi-CDN steering on player metrics |
| Costs jump | Re-encoding on retry, or unlimited source length | Idempotent output names; limits on duration and size |
| Malicious upload crashes worker | Decoder bug | Sandbox decoding, no network, limits on time and memory |

**Monitor**: time from upload to first watchable rendition, encode speed relative to real time, failures per codec, startup time, rebuffer ratio, average delivered bitrate, edge and origin hit rate, cost per hour delivered.

## Others

| Link | Note |
|---|---|
| [Cinchcast, 2012](http://highscalability.com/blog/2012/7/16/cinchcast-architecture-producing-1500-hours-of-audio-every-d.html) | [V], by its CTO. Live audio: 1,500 hours a day, 50 million page views a month, about 100 servers and 10 engineers on .NET and SQL Server. Text search overloaded the database CPU and moved to Elasticsearch; the framework's session store deadlocked and moved to Redis. It says little about the audio path. Lesson: move the workload that does not fit out of the main database first |
| [GIPHY talk](https://vimeo.com/252367076) | Short loops; title only. Delivery is covered above |
| [MindGeek talk](https://www.youtube.com/watch?v=RlkCdM_f3p4) | Title: 200 million views a day |
| ESPN 2013: [web-scale-classics.md](web-scale-classics.md) | Caching for live events |
