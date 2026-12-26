# Twelve-factor services and container runtime design

The [twelve-factor app](https://12factor.net/) came out of Heroku around 2011. It describes the contract between an app and a platform that may start, stop, copy and move it at any time. Kubernetes, managed container platforms and functions all assume most of it.

## The 12 factors, with current practice

| # | Factor | Real requirement | Practice now | Usual violation |
|---|---|---|---|---|
| 1 | Codebase | One app ↔ one tracked codebase, many deploys | Monorepo is fine if each app builds and releases alone | Forked branch per customer or environment |
| 2 | Dependencies | Declared *and isolated* | Lockfile, pinned base image by digest, SBOM | Relying on a tool that happens to be in the image |
| 3 | Config | What differs between deploys stays outside the build | Env vars for plain config; secrets from a manager or mounted files | `config.prod.json` in the image; secrets in env dumped by crash reports |
| 4 | Backing services | Attached resources, swappable by config | URL plus credentials injected | Special-casing "local" storage |
| 5 | Build, release, run | Release = build + config, immutable, numbered | Same image digest promoted through environments | Rebuilding per environment; patching live containers |
| 6 | Processes | Stateless, share nothing | State in stores; disk and memory are only a cache | Sticky sessions, uploads on local disk |
| 7 | Port binding | App is self-contained and exports its service on a port | Embedded server | Needing an externally configured app server |
| 8 | Concurrency | Scale out by process type | Web, worker and scheduler as separate deployments | One process type doing all |
| 9 | Disposability | Fast start, graceful stop, crash-safe | SIGTERM handling, idempotent jobs | 90 s start-up makes autoscaling useless |
| 10 | Dev/prod parity | Small gaps in time, people and tools | Same engines through containers or Testcontainers | SQLite in dev, Postgres in prod |
| 11 | Logs | Event stream to stdout; the platform routes it | Structured JSON with trace ID | App rotates its own files |
| 12 | Admin processes | One-off tasks run in the *same release and environment* | Job from the same image | Laptop script against production |

Source corrections: a source reduces factor 6 to not relying on a specific computer (the point is share-nothing state), attaches data storage to factor 7 (which is only about exporting a port), and says that admin tasks run apart from the app. They run as separate *processes*, but with the same code, config and release, precisely to avoid skew.

## Factors usually added

API contract first; telemetry (metrics and traces, not merely logs); authentication and authorization at every service; explicit resource limits; health endpoints; supply-chain integrity.

## Where the original is too strict or dated

- **Env vars for secrets**: visible to child processes and in diagnostics, and fixed until restart. Prefer mounted files or a secrets API with rotation.
- **Runtime-tunable config** (flags, limits) needs a dynamic source. Changes there are deployments: version, validate, stage.
- **Stateless only**: databases, stream processors and game servers are legitimately stateful. They need stable identity, ordered rollout and recovery, not this list.

## Implementation: configuration

Parse and validate everything at start-up, and fail fast with all errors at once:

```python
class Settings(BaseSettings):                 # pydantic-settings
    database_url: PostgresDsn
    pricing_url: AnyHttpUrl
    pricing_timeout_ms: int = Field(300, ge=10, le=5000)
    pool_size: int = Field(10, ge=1, le=50)
settings = Settings()                         # raises before the port opens
log.info("config", extra=settings.model_dump(exclude={"database_url"}))
```
A bad value then stops the rollout at its first pod instead of failing at 3 a.m. on a rare path.

## Implementation: shutdown

```go
srv := &http.Server{Addr: ":8080", Handler: h, ReadHeaderTimeout: 5 * time.Second}
go func() {
    if err := srv.ListenAndServe(); err != http.ErrServerClosed { log.Fatal(err) }
}()

ctx, stop := signal.NotifyContext(context.Background(), syscall.SIGTERM, os.Interrupt)
defer stop()
<-ctx.Done()
ready.Store(false)                       // /ready now fails
time.Sleep(5 * time.Second)              // let load balancers notice
sctx, cancel := context.WithTimeout(context.Background(), 25*time.Second)
defer cancel()
_ = srv.Shutdown(sctx)                   // finish in-flight requests
worker.StopFetching(); worker.Wait(sctx) // unfinished jobs return to the queue
db.Close()
```
5 + 25 = 30 s equals Kubernetes' default grace period, so set `terminationGracePeriodSeconds: 40` for margin, and allow for any preStop sleep.

**PID 1 trap**: with a shell-form `CMD`, `sh` receives SIGTERM and may not forward it; the app dies by SIGKILL after the grace period. Use exec form (`CMD ["/app"]`) or an init such as tini.

## Process and resource sizing

- Memory limit: heap plus threads, native buffers and page cache. For a JVM, a heap at ~60-75% of the limit is a starting point. Exceeding the limit is an OOM kill, exit code 137.
- CPU: quota is enforced per 100 ms period. A limit of 1 CPU with 8 busy threads uses the quota in 12.5 ms, then all threads wait 87.5 ms: p99 spikes at low average use. Set runtime parallelism from the quota, or omit CPU limits and rely on requests, if tenancy permits.
- Start-up: scale-out lag = metric delay + scheduling + image pull + start + readiness. Example: 30 + 5 + 20 + 25 + 10 = 90 s. If traffic can double within 90 s, run at ≤50% utilisation.

## Image

```dockerfile
FROM golang:1.25 AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -trimpath -o /app ./cmd/api

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=build /app /app
USER nonroot
ENTRYPOINT ["/app"]
```
Pin tags by digest in production and use a currently supported Go release.

## Schema changes and releases

Two versions run at once in each rolling deploy, so each migration must work with old and new code. Rename a column in five releases: add new; write both; backfill; read new; drop old. Run migrations as a separate job before rollout, not at app start, where N replicas race and a long lock blocks readiness.

## Failure modes

| Symptom | Violated | Fix |
|---|---|---|
| Users logged out at each deploy | 6 | External session store or signed tokens |
| 502s during rollouts | 9 | Readiness, sleep, drain |
| Works in staging only | 5, 10 | Promote one digest, same engine versions |
| Cron runs N times | 8 | Platform scheduler or a lease |
| Lost logs after crash | 11 | stdout, no in-app buffering |
| Jobs lost on scale-in | 9 | Acknowledge after completion, idempotent handlers |
| DB overload when scaling out | 4, 8 | Pool budget = max connections / max replicas |

Monitor: start-up time, SIGKILL terminations, restart reasons, CPU throttling, config version per instance, image digest skew between environments.

## Case: containerising an existing application (Shopify, 2014)

Shopify moved the Rails application behind 100,000+ shops into containers ([article](https://shopifyengineering.myshopify.com/blogs/engineering/docker-at-shopify-how-we-built-containers-that-power-over-100-000-online-shops)). The Docker details have aged; the order of work and the traps have not.

- **Change one thing.** Use the operating system version that production already runs. Do not combine containers with an OS upgrade.
- **Make start-up instant.** Asset compilation moved from deploy to image build and cut minutes per deploy. The app also read table definitions from the database at boot, which was slow and multiplied connections across many small containers, so that moved to build time as well. (Baked-in schema data must match the live schema: see the release rules above.)
- **One image, several roles.** A file in the repository maps role names (`web`, `resque`) to commands, so web and workers scale apart from the same build. That is factor 8.
- **Check what each program does on SIGTERM.** Their job runner Resque treated SIGTERM as an emergency stop and SIGQUIT as the graceful one, until configured otherwise. A container stop would have dropped jobs.
- **PID 1 surprises.** A program whose parent is process 1 may conclude that it was daemonised and misbehave. They put a small shim between init and the application.
- **Trace the image to its source**: tag with the commit SHA and also write it to a file inside.
- **Deploys are a thundering herd on the registry.** All hosts pull the same image together. A caching proxy before several registry copies and 10 Gbps links solved it.

They kept logs in container files and had to delay deletion until these were indexed. Write to stdout instead.

Container adoption cases: [Netflix](https://medium.com/netflix-techblog/the-evolution-of-container-usage-at-netflix-3abfc096781b), [Pinterest](https://medium.com/@Pinterest_Engineering/containerization-at-pinterest-92295347f2f3), [Shopify](https://shopifyengineering.myshopify.com/blogs/engineering/docker-at-shopify-how-we-built-containers-that-power-over-100-000-online-shops) (above), [Treehouse](https://medium.com/treehouse-engineering/lessons-learned-running-docker-in-production-5dce99ece770), and stateful containers at Uber in [Dockerizing MySQL](https://eng.uber.com/dockerizing-mysql/) (page not found in December 2026). Only Shopify was read for this file. Running Kubernetes: sd-cloud-devops.
