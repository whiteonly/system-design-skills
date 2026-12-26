# Real-user monitoring, synthetics, crashes and profiling

## Real-user monitoring

RUM measures on the user's device, so it includes DNS, TLS, CDN, slow networks, third-party scripts and rendering. The server sees little or none of this.

Pipeline: small script or SDK -> batched beacons -> collection endpoint -> validate, sample, enrich (country, device class) -> stream aggregation and raw store -> dashboards by percentile.

**Core Web Vitals** (web.dev; assessed at the 75th percentile, separately for mobile and desktop):

| Metric | Measures | Good | Poor |
|---|---|---|---|
| LCP | Loading: largest content painted | <= 2.5 s | > 4.0 s |
| INP | Responsiveness across interactions | <= 200 ms | > 500 ms |
| CLS | Unexpected layout shift | <= 0.1 | > 0.25 |

INP replaced First Input Delay in March 2024. Also useful: TTFB, FCP, long animation frames, JavaScript error rate, failed API calls and business step completion.

Implementation points:
- Send on `visibilitychange` to hidden with `navigator.sendBeacon` or `fetch(..., {keepalive: true})`. `unload` is unreliable, particularly on mobile. Beacon payloads are limited to about 64 KiB.
- LCP, CLS and INP can change until the page is hidden or left. Use the `web-vitals` library instead of writing your own observers.
- Cross-origin resources hide timing detail unless they send `Timing-Allow-Origin`.
- Single-page apps: route changes are not page loads. Record soft navigations yourself.
- Join to the backend with `traceparent` on API calls (allow it in CORS) or with the `Server-Timing` response header.
- Sampling: decide per session, not per event, or funnels break. Keep all sessions with errors if volume allows.
- Upload source maps privately and match them by release.

```js
import {onLCP, onINP, onCLS} from 'web-vitals';
const q = [];
const add = m => q.push({n: m.name, v: m.value, id: m.id, route: window.__routeTemplate, rel: window.__release});
onLCP(add); onINP(add); onCLS(add);
addEventListener('visibilitychange', () => {
  if (document.visibilityState === 'hidden' && q.length)
    navigator.sendBeacon('/rum', JSON.stringify(q.splice(0)));
});
```

A metric can be reported more than once per page, so keep the last value per `id` on the server.

Sizing: 5M page views a day x 3 KB = 15 GB/day, 58 beacons/s on average, perhaps 5x at peak. The endpoint is public, so rate-limit it, cap the size, validate against a schema and expect forged or bot data.

Reading the data: compare by device class, country, connection and release. **Survivor bias**: users on very slow pages leave before the beacon, so making pages faster in poor regions can *raise* p75 by bringing those users back. Look at volume with latency.

Privacy: consent where required, no form values or full URLs with tokens, truncated IP. Session replay must mask text and inputs by default.

Not opened: [Real User Monitoring at Dailymotion](https://medium.com/dailymotion/real-user-monitoring-1948375f8be5).

## Mobile and client crashes

- Track crash-free sessions and users by release, ANR (Android) and hangs (iOS), cold start time.
- Crashes are normally reported on the *next* launch, so a crash at start-up can go unreported: write the report synchronously and send it early.
- Symbolicate with dSYM or ProGuard/R8 mapping files uploaded by CI.
- Roll out in stages and halt automatically on a drop in crash-free rate. You cannot roll back an installed app, so ship remote flags.
- Clients buffer offline: use event time and expect data days late.

## Synthetic monitoring

Scripted requests from outside, at a fixed rate.

| | Synthetic | RUM |
|---|---|---|
| Works with no traffic | Yes | No |
| Represents real users | No | Yes |
| Noise | Low, controlled | High |
| Best for | Availability, certificate, DNS, critical journey, low-traffic SLO | Real performance, release impact |

- Probe from at least three locations outside your own network and page when two or more agree. A single vantage point reports its own network trouble.
- Check content, not just status 200. Even so, a probe tests one case: SoundCloud notes that its test track can play while the track everyone wants does not. It uses probes to score long-term availability, and real traffic for paging ([undated page](https://developers.soundcloud.com/blog/alerting-on-slos)).
- Tag probe traffic so it stays out of business metrics, and use test accounts and idempotent clean-up.
- Detection: with a 1-minute interval and 3 consecutive failures, expect 2-3 minutes. A 0.1% partial failure will rarely be caught: 1,440 probes a day would meet 1.4 failures on average.
- Alert on certificate expiry at 21 and 7 days, or relative to lifetime for short-lived certificates.

Prometheus uses `blackbox_exporter`; browser journeys use Playwright-based runners.

## Continuous profiling

Answers "which function costs the CPU, memory or waiting time", in production, all the time, comparable between releases.

**Mechanism**: interrupt at a fixed frequency (99 or 100 Hz per core), record the stack, aggregate identical stacks. A function in 30% of the samples uses about 30% of the CPU. At 99 Hz on one busy core, 10 s gives 990 samples; a 1% function has about 10 samples with an error near +/-3 (square root of 10), so profile longer or merge hosts for small effects. 99 rather than 100 avoids lockstep with periodic timers.

Overhead: 100 samples/s x 10 microseconds per unwind = 1 ms per second, or 0.1% of a core. Allocation and lock profiling can cost far more; keep them sampled.

| Profile | Finds |
|---|---|
| CPU | Hot code, serialisation, regex, GC share |
| Allocation | GC pressure |
| Heap in use | Leaks: compare two points in time |
| Off-CPU / wall clock | Lock, I/O and sleep time that CPU profiles cannot see |
| Lock / mutex | Contention |

Tools: Go `pprof`, Java Flight Recorder and async-profiler, `py-spy`, Linux `perf`, eBPF agents that need no code change, Pyroscope or Parca for storage.

Traps:
- **Missing frame pointers** give broken stacks. Compile with `-fno-omit-frame-pointer` or use a DWARF-based unwinder; several Linux distributions now build packages with frame pointers.
- **Safepoint bias**: older JVM profilers sample only at safepoints and blame the wrong method. async-profiler and JFR avoid most of it.
- **Containers**: missing symbols and restricted `perf_event_open`.
- **Flame graph reading**: width is share of samples; the x order is not time. Look for wide plateaus at the top, and use a differential graph between versions.
- `pprof` endpoints must not be public: they leak code structure and can be used to exhaust the server.

Cost case: a service on 400 cores spends 12% on JSON encoding. A 2x faster encoder saves 6%, or 24 cores. Even a free encoder saves only 12%, so check the share before optimising.

Link to traces by putting the span ID in profile labels, which shows CPU for one endpoint. OpenTelemetry's profiles signal is still early; check status before depending on it.

## Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| RUM volume falls after a release | Script blocked, consent change, JavaScript error before load | Compare beacons with server page views; load the SDK first |
| RUM worse, synthetic flat | Real device or region mix, third-party tag | Slice by device and origin |
| Synthetic fails from one place | Vantage network | Quorum |
| Error count explodes from one browser | Extension or bot | Filter by stack origin, cap per session |
| Profile shows idle but requests are slow | Off-CPU time | Wall-clock profile or trace |

## What to monitor

Beacons received against page views served, beacon rejection rate, p75 by release, crash-free rate by release, probe success by location, profile upload success and profiler CPU share.
