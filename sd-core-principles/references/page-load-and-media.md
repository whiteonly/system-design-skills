# Page load, images and video

## What users feel

Core Web Vitals, judged at the 75th percentile of real visits, mobile and desktop separately (checked at web.dev, December 2026):

| Metric | Good | Measures | Usual culprit |
|---|---|---|---|
| LCP | ≤ 2.5 s | Main content visible | Slow server, late-discovered hero image, render-blocking CSS/JS |
| INP | ≤ 200 ms | Response to interactions | Long JavaScript tasks, large re-renders |
| CLS | ≤ 0.1 | Layout stability | Images without size, late ads, font swap |

INP replaced FID in March 2024. TTFB is not a core metric but is part of LCP; aim for ≤ 0.8 s at p75.

**Field data decides, lab data explains.** Collect real-user metrics with the `web-vitals` library, split by device class, country, connection and page type. A developer laptop on office fibre represents almost nobody.

**Making the business case.** Google's [why speed matters](https://developers.google.com/web/fundamentals/performance/why-performance-matters/) (read December 2026) collects published results: the BBC lost a further 10% of users per extra second of load; Vodafone sold 8% more after improving LCP by 31%; redBus gained 7% in sales from INP work; Rakuten 24 reports 53% more revenue per visitor and 33% higher conversion. These are selected success stories, some without a controlled test. Use them to justify an experiment, then run your own A/B test, or slow a small share of traffic slightly to measure sensitivity.

## Where load time goes

`LCP = TTFB + resource discovery delay + resource download + render delay`

Example at 150 ms round trip on a new connection: DNS 150 (if not cached) + TCP 150 + TLS 1.3 150 + request 150 + server 200 = 800 ms before the first byte. Then the 14.6 KB initial window: 100 KB of critical bytes needs 3 round trips from the server, so ~300 ms beyond the first flight. Network distance and round-trip count dominate, not megabits.

## Fixes by phase

| Phase | Do |
|---|---|
| Connect | CDN with edge TLS, HTTP/2 or 3, few origins, `preconnect` for one or two critical ones |
| First byte | Cache HTML at the edge where possible; stream the head early; `103 Early Hints`; fix slow queries |
| Discover | Hero image in HTML (not CSS or JS), `fetchpriority="high"`, never lazy-load it |
| Download | Compress ([compression.md](compression.md)), split code per route, drop unused libraries |
| Render | Inline small critical CSS, `defer` scripts, move third parties out of the critical path |
| Interact | Break tasks over 50 ms, yield (`scheduler.yield` where supported), workers, less hydration |
| Repeat visits | Hashed filenames with `Cache-Control: public, max-age=31536000, immutable`; HTML `no-cache`; back/forward cache |

```html
<link rel="preconnect" href="https://img.example-cdn.com">
<img src="https://img.example-cdn.com/hero-800.avif" width="800" height="450"
     srcset="https://img.example-cdn.com/hero-400.avif 400w,
             https://img.example-cdn.com/hero-800.avif 800w,
             https://img.example-cdn.com/hero-1600.avif 1600w"
     sizes="(max-width: 800px) 100vw, 800px" fetchpriority="high" alt="Kitchen display">
<script src="/app.3f9c.js" defer></script>
```

**Discovery delay in a real page.** [Zillow's homepage (2015)](https://www.zillow.com/engineering/improving-homepage-performance/) measured one thing users notice, the moment the hero image finished, and cut it by 67% against a 25% goal. The old page loaded the image from JavaScript, after the document was complete. They moved its URL out of script and out of the CSS file into the HTML, then added a hidden `<img>` for the same file, because browsers rank image tags above background images. That last trick alone cut the time until the image was requested by 85%. Recompressing images halved image bytes. Tabs below the fold load after the main content, once per distinct content. Today a visible `<img fetchpriority="high">`, or `<link rel="preload" as="image">` when it must be a CSS background, does this without a hidden tag.

JavaScript is the costliest byte: 200 KB of image is decoded off the main thread, while 200 KB of compressed script expands to maybe 700 KB that must be parsed, compiled and run on a slow phone CPU.

## Rendering strategy

| Strategy | Strong | Weak | Fits |
|---|---|---|---|
| Static generation | Fast TTFB, trivially cached | Rebuild on change | Docs, marketing |
| Incremental/stale regeneration | Same, with freshness window | Stale first hit | Catalogues |
| Server-side rendering | Content early, crawlable | Server CPU per view, hydration cost | Personalised content pages |
| Streaming SSR | Slow parts do not block the shell | Error handling after headers are sent | Mixed fast and slow data |
| Client-side rendering | Cheap servers, app-like | Late content, weak on slow devices | Logged-in tools |
| Islands / server components | Little JS shipped | Framework constraints | Mostly static with some interaction |

SSR sizing: rendering is CPU work. At 30 ms per render, one core gives ~33 pages/s; 1,000 pages/s at 60% utilisation needs 50 cores. In Node it blocks the event loop, so cache rendered fragments, run one process per core, and fall back to client rendering under overload.

### Rendering page parts in parallel

When one page needs many independent data sets, render sections as separate internal requests and join the HTML. [Yelp's pagelets (2017)](https://engineeringblog.yelp.com/2017/07/generating-web-pages-in-parallel-with-pagelets.html) do this: each section is its own HTTP endpoint, the main worker fires all of them early, does its own work, then waits. Server time on business pages fell at p50, p75 and p99 in every data centre shown. The cost was about 20% more CPU than rendering inline.

What they learned in production:
- **Fan-out to localhost overloads you.** One request became up to 10, all needing free workers on the same host. First they added a check for free workers, with inline rendering otherwise. Then they sent pagelet calls through the load balancer like any request, which allowed smaller containers and a large saving.
- **Version skew.** Once calls leave the host, a deploy mixes versions. Send the version in a header, reject mismatches, and let the caller render inline.
- **Failure policy.** They retry a failed section inline and otherwise return an error page, as they do not want broken or half-indexed pages. If a section is optional, dropping it is usually better.
- Set a timeout per section, keep a global off switch, and ramp by percentage.

Choose this when sections are independent and the time goes to waiting or CPU spread over them. If the waiting is only I/O, async calls in one process give most of the gain without the CPU overhead. Streaming SSR improves the first byte too, which pagelets do not, since the main worker waits for all parts.

Not opened: [SSR vs CSR at Walmart](https://medium.com/walmartlabs/the-benefits-of-server-side-rendering-over-client-side-rendering-5d07ff2cefe8), [SSR at Wix](https://www.youtube.com/watch?v=f9xI2jR71Ms), [Expedia's process](https://medium.com/expedia-engineering/go-fast-or-go-home-the-process-of-optimizing-for-client-performance-57bb497402e), [BBC World Service](https://medium.com/bbc-design-engineering/bbc-world-service-web-performance-26b08f7abfcc).

## Images

1. **Right size** first. A 3000 px photo shown at 400 px carries (3000/400)² ≈ 56x the pixels needed.
2. **Right format**: AVIF (smallest, slow to encode), WebP (wide support), JPEG fallback, SVG for icons, PNG for lossless. Negotiate by `Accept` header or `<picture>`. If by header, normalise it in the cache key.
3. **Right quality**: choose per image by a perceptual target (SSIM, butteraugli) instead of a fixed number.
4. **Lazy-load** below the fold, always reserve dimensions, use a small blurred or colour placeholder.

Service design: store the original once, generate variants on demand at the edge or on upload, cache for a year under a versioned URL. Restrict sizes to an allowlist (say 8 widths) or sign the parameters; otherwise anyone can request unlimited variants and burn CPU. On-demand suits long-tail libraries; eager suits content everyone views at once.

Sizing: 1 million uploads/day × 8 variants × 50 ms = 400,000 CPU-seconds = 4.6 cores on average, ~15-25 at peak. Affordable. Storage of variants often exceeds that cost, so expire cold ones.

**Tile very large images.** For anything the user pans or zooms (maps, panoramas, scans), store a pyramid of resolutions cut into fixed tiles and fetch only what the viewport needs. [Facebook 360 photos (2017)](https://code.facebook.com/posts/129055711052260/optimizing-360-photos-at-scale/), over 70 million uploads in about a year, convert each photo to a cube map, store several resolutions and split each into 512×512 tiles. The client works out resolution and tiles for the current view, shows a lower resolution until the sharp tiles arrive, and repeats as the user moves. They report photos of hundreds of megapixels with no perceived slowdown. Costs are many small objects and more requests, so skip it for photos shown whole. (Most of the article is about a neural network that levels tilted photos.)

Lossless savings also exist for formats already compressed: [Dropbox (2017)](https://dropbox.tech/infrastructure/deploying-brotli-for-static-content) recompressed stored JPEGs with Lepton for 22% less, and `pngquant` (lossy, 8-bit palette) took its sprites to about 25% of their size. Always re-encode from the original, not from a JPEG.

Cases: [Etsy image size](https://codeascraft.com/2017/05/30/reducing-image-file-size-at-etsy/), [Pinterest GIFs](https://medium.com/@Pinterest_Engineering/improving-gif-performance-on-pinterest-8dad74bf92f1). For GIF, serve a muted looping MP4/WebM; it is usually many times smaller.

## Video

**Delivery**: split into 2-6 s segments at several bitrates (HLS or DASH, commonly with CMAF fragments). The player picks per segment from measured throughput and buffer level.

| Parameter | Lower | Higher |
|---|---|---|
| Segment length | Faster start and switching, lower live delay | Better compression, fewer requests |
| Start-up bitrate | Quick first frame | Better first impression, stall risk |
| Buffer target | Less wasted data | Fewer stalls |

**Startup**: fewer round trips to manifest and first segment, preconnect, preload metadata or the first segment when autoplay is likely, poster image, low first rendition, keyframe at segment start. For plain MP4 put the `moov` atom first (`ffmpeg -movflags +faststart`) or the player must fetch the end of the file before playing.

**Encoding**: fixed bitrate ladders waste bits on simple content. Per-title, then per-shot encoding allocates by complexity. Newer codecs cost more encode CPU and give roughly 30-50% savings per generation at equal quality (H.264 → HEVC/VP9 → AV1), so apply AV1 to titles with enough views to repay it: `views × bytes saved × egress price > encode cost`. Hardware encoders are much faster per stream at some loss in efficiency; good for live and large volumes.

```bash
ffmpeg -i in.mp4 -c:v libx264 -preset slow -crf 21 -maxrate 5M -bufsize 10M \
  -g 120 -keyint_min 120 -sc_threshold 0 -c:a aac -b:a 128k \
  -f hls -hls_time 4 -hls_playlist_type vod out_1080.m3u8     # 30 fps: keyframe each 4 s
```

**Measure**: time to first frame, rebuffer ratio (stall time ÷ watch time, aim under ~0.5-1%), average bitrate, start failures, by ISP and device. Quality alone is a bad target; stalls make people leave.

Cases: [Netflix shot-based encodes](https://medium.com/netflix-techblog/optimized-shot-based-encodes-now-streaming-4b9464204830), [YouTube efficient quality](https://youtube-eng.googleblog.com/2018/04/making-high-quality-video-efficient.html), [Dailymotion loading time](https://medium.com/dailymotion/reducing-video-loading-time-fa9c997a2294) and [hardware transcoding](https://medium.com/dailymotion-engineering/hardware-assisted-video-transcoding-at-dailymotion-66cd2db448ae), [Pinterest playback](https://medium.com/@Pinterest_Engineering/optimizing-video-playback-performance-caf55ce310d1). A full streaming platform design is in `sd-case-studies`.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Lab score great, field poor | Slow devices, distant users, third-party tags | Segment field data, audit tags |
| LCP image lazy-loaded | Blanket lazy loading | Exempt the first screen |
| Old JS with new HTML, blank page | Deploy removed old hashed files | Keep previous assets for days |
| Image service CPU exhausted | Unbounded variant parameters | Allowlist or signed URLs |
| INP degrades each release | Bundle growth, hydration | Budget in CI, islands |
| Origin overload on purge | Mass expiry of variants | Stagger, origin shield, request coalescing |

Monitor: p75 vitals by page type, JS bytes per route, CDN hit rate by content type, origin egress, variant count, encode queue age, rebuffer ratio.

## Level 5

Grigorik, *High Performance Browser Networking* (free online); W3C specs for LCP and Event Timing; Mao et al., "Neural Adaptive Video Streaming with Pensieve"; Huang et al., "A Buffer-Based Approach to Rate Adaptation".
