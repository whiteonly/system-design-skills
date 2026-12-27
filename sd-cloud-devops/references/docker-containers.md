# Docker and container images

## Docker architecture and what happens on docker run

```
docker CLI --REST/socket--> dockerd --gRPC--> containerd --> containerd-shim --> runc --> your process
                              |                   |
                          BuildKit            image store <--HTTPS--> registry
```

- **CLI**: a REST client. **dockerd**: API, networks, volumes, builds. **containerd**: images, snapshots, lifecycle. **runc**: sets up namespaces and cgroups, execs the process, exits. **shim**: stays as the parent, so containers can outlive a daemon restart (enable `live-restore`).
- Kubernetes talks to containerd or CRI-O directly through CRI. Dockershim was removed in 1.24; images are unaffected because the format is the OCI standard.

`docker run -p 8080:80 nginx`, in order:
1. Resolve the reference: `docker.io/library/nginx:latest`.
2. Fetch the manifest (or index, then the manifest for this CPU architecture), then any layer digests missing locally.
3. Unpack layers into snapshots and add a thin writable layer on top.
4. Create a network namespace, a veth pair to the bridge, an IP address, and NAT rules for the published port.
5. Generate the OCI spec; runc applies namespaces, cgroups, capabilities and seccomp, pivots root, and execs the entrypoint as PID 1.

Published ports insert firewall rules ahead of the host's own chains, so `-p 5432:5432` can expose a database that `ufw` appears to block. Bind to `127.0.0.1:5432:5432` for local use.

Access to the Docker socket is root on the host. Never mount it into a workload container.

A remote daemon is possible, since the CLI only sends API calls. Use `docker context` over SSH; an API open on plain TCP gives root on that host to anyone who can reach it.

### What each namespace hides, and what goes wrong

| Namespace | Private to the container | Seen in practice |
|---|---|---|
| pid | Process numbers; the first process is PID 1 | PID 1 gets no default signal handling and must reap orphans: ignored SIGTERM, zombies |
| net | Interfaces, addresses, routes, ports | Many containers can each listen on port 80; `localhost` is the container, not the host |
| mnt | Mount table and root filesystem | A file "exists on the host" but not inside; bind mounts cross the border on purpose |
| uts | Host name | Logs show the container ID as host unless you set a name |
| ipc | Shared memory and semaphores | Programs that share memory must share this namespace; the default `/dev/shm` is only 64 MB, which breaks browsers and some databases |
| user | User and group numbers | Off by default in Docker, so UID 0 inside is UID 0 outside, though with fewer capabilities. Turned on, root maps to an unprivileged user, the basis of rootless containers |
| cgroup | View of the cgroup tree | Tools see their own limits as the root |
| time | Monotonic and boot clocks | Rare; checkpoint and restore. The wall clock is always shared |

The table extends a [deep dive from June 2026](https://newsletter.systemdesign.one/p/how-do-docker-containers-work) (free part only), which explains the first six. Namespaces control what a process *sees*; cgroups what it may *use*; capabilities and seccomp what it may *do*. All three are needed.

Debugging uses the same border. `lsns -p <pid>` lists a process's namespaces, and `nsenter -t <pid> -n ss -ltnp` runs the *host's* tools in the container's network, which helps with images that have no shell.

> **Source corrections.** (1) The deep dive counts six namespaces; Linux has eight, and current runtimes also use the cgroup one. (2) It says containers survive a daemon restart. The shim makes that possible, but stock Docker stops them unless `live-restore` is on. (3) One shim per container is the Docker case; under Kubernetes the containerd shim normally serves a whole pod.

## Core objects

| Object | What it really is | Trap |
|---|---|---|
| Dockerfile | Build recipe, compiled by BuildKit to a graph | Each `RUN` is a layer; deleting a file later does not shrink the image or remove a secret |
| Image | Manifest + config JSON + ordered layer blobs, all addressed by SHA-256 | Tags are mutable pointers; only digests are identity |
| Container | A process plus a writable layer | Writable layer dies with it and is slow for heavy writes |
| Registry | Content-addressed blob store with a tag index | Rate limits and outages; mirror base images |
| Volume | Host-managed directory outside overlayfs | Not backed up, not shared between hosts by itself |
| Network | bridge (default), user-defined bridge (adds DNS by name), host, none, overlay | The default bridge has no name resolution |
| Compose | Declarative multi-container app on one host | Fine for dev, CI and small single hosts. No rescheduling across machines |
| CLI | build, run, exec, logs, inspect, stats | `docker system df` and `prune` when disks fill |

Copy-on-write cost: the first write to a file from a lower layer copies the *whole file* up. Databases and anything appending to large files belong on a volume.

## Image build best practices

```dockerfile
# syntax=docker/dockerfile:1
FROM node:22-bookworm-slim@sha256:<digest> AS build
WORKDIR /src
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci
COPY . .
RUN npm run build && npm prune --omit=dev

FROM gcr.io/distroless/nodejs22-debian12:nonroot
WORKDIR /app
COPY --from=build /src/node_modules ./node_modules
COPY --from=build /src/dist ./dist
LABEL org.opencontainers.image.source="https://example.test/org/api" \
      org.opencontainers.image.revision="$GIT_SHA"
USER nonroot
EXPOSE 8080
CMD ["dist/server.js"]
```

(`$GIT_SHA` in a LABEL needs an `ARG GIT_SHA` in that stage; put it last, because it changes every build.)

The rules, with reasons:

1. **Trusted, maintained base** (official, vendor-verified, hardened or distroless). You inherit its CVEs and its patch cadence. Anyone can publish on Docker Hub, so check the badge, not the name: Official Images are the `library/` namespace, and Docker Hardened Images (`dhi.io`, free with an account) ship with an SBOM and provenance ([Docker docs](https://docs.docker.com/get-started/overview/), read December 2026).
2. **Pin.** `latest` is only a default tag name; it says nothing about recency. Use a specific tag for readability plus a digest for reproducibility, and a bot (Renovate, Dependabot) to move it.
3. **Multi-stage builds**, so compilers and dev dependencies never reach production.
4. **`.dockerignore`** for `.git`, `node_modules`, `.env`, build output. It keeps secrets out and stops irrelevant changes from busting the cache.
5. **Non-root user**, plus read-only root filesystem, dropped capabilities and `no-new-privileges` at run time.
6. **Configuration from outside the image.** One image runs everywhere.
7. **Order by change frequency**: OS packages, dependency manifests, dependency install, then source.
8. **OCI labels** for source and revision, so an incident responder can get from container to commit.
9. **Scan and sign**: scan in CI *and* re-scan the registry, because CVEs appear after the build. Generate an SBOM, sign (cosign), verify at admission.
10. **Exec-form CMD** (`["app"]`, not `app`). Shell form makes `sh` PID 1; it does not forward SIGTERM, so every stop waits out the grace period and is then killed.
11. **One concern per container**, and an init (`--init`, tini) if the app spawns children it does not reap.

> **Source correction.** "Use environment variables" is right for ordinary config and wrong for secrets. Environment variables show up in `docker inspect`, crash dumps, `/proc/<pid>/environ` and child processes. Pass build secrets with `RUN --mount=type=secret`, never `ARG`/`ENV` (both persist in image history), and run-time secrets as mounted files or fetched by workload identity.

### Choosing a base
| Base | Good for | Cost |
|---|---|---|
| Debian/Ubuntu slim | Default; glibc, familiar tooling | Tens of MB, more packages to patch |
| Alpine | Small static or musl-friendly apps | musl differences: DNS edge cases, Python wheels may need compiling, allocator slower under threads |
| Distroless / Chainguard-style | Production runtimes | No shell; debug with ephemeral containers |
| scratch | Static Go/Rust | Add CA certificates, tzdata, passwd entry yourself |

## Build cache and image size arithmetic

Cache is a chain: a layer is reused only when its instruction, its inputs and every ancestor match. So one early change invalidates everything below it.

Worked example: dependency install 180 s, compile 40 s. If source is copied before install, each commit costs 220 s. With manifests copied first, commits that do not touch dependencies cost 40 s. At 50 commits a day with 5 dependency changes: 50 x 220 = 11,000 s versus 5 x 220 + 45 x 40 = 2,900 s, about 74% less.

CI runners are often ephemeral, so local cache is empty. Use a registry cache (`--cache-to type=registry,mode=max`) or a persistent builder; `mode=max` also exports intermediate stages.

Why size matters operationally: a 1.5 GB image pulled at an effective 100 MB/s adds about 15 s, plus unpacking, to every cold node, at the moment you are scaling because of load. Remedies in order: shrink it; share base layers; pre-pull or bake into node images; lazy-loading snapshotters (SOCI, stargz).

Multi-arch: publish an index with amd64 and arm64. Build natively per architecture; emulation through QEMU is several times slower for compilation.

## Resource limits at run time

- **Memory**: exceeding `memory.max` triggers the OOM killer, exit code **137** (128 + 9). The page cache counts towards the cgroup but is reclaimable, so watch *working set*, not raw usage. Reclaimable is not free, though: near the limit, the process itself may stop to free pages, because the kernel's background reclaimer reacts to pressure on the *host*, not the container. Meta traced multi-second ZooKeeper stalls to this after moving from bare metal ([2020](https://engineering.fb.com/developer-tools/zookeeper-twine/)). The sign is rare latency spikes with normal CPU, high `memory.pressure` in the container and a calm host. Give file-heavy services headroom for cache, not just for heap. Meta patched its kernel; check whether yours does background reclaim per cgroup before relying on it.
- **CPU**: quota per 100 ms period. A 0.5 CPU limit gives 50 ms of CPU time per period. Four busy threads burn that in 12.5 ms and then stall for 87.5 ms. Average CPU looks low while p99 is terrible. Check `nr_throttled` and `throttled_usec` in `cpu.stat`.
- **Runtimes must know their limits**: JVM (container-aware since 10/8u191; set `-XX:MaxRAMPercentage`), Go (`GOMAXPROCS` respects the cgroup CPU limit from Go 1.25, `automaxprocs` earlier; set `GOMEMLIMIT`), Node (`--max-old-space-size`). A runtime that sees 64 host cores creates 64 GC threads inside a 1-CPU quota.
- **Disk**: default `json-file` logs have no rotation. Set `max-size` and `max-file`, or the disk fills.

## What belongs in the container and what on the host

Shopify's test ([2014](https://shopifyengineering.myshopify.com/blogs/engineering/docker-at-shopify-how-we-built-containers-that-power-over-100-000-online-shops)): imagine 100 small containers on the host, and ask whether you want 100 copies of a given helper. Log shipping, metrics collection and system monitoring failed the test and moved to one shared agent per host, with its address passed in through the environment. On Kubernetes that is a DaemonSet.

From the same migration of the application behind 100,000+ shops:
- Do slow start-up work at build time. Moving asset compilation there cut minutes from each deploy.
- Verify each program's signal handling. The Resque worker used SIGQUIT for a graceful stop and SIGTERM for an immediate one, the opposite of what a container stop needs.
- Every host pulls a new image at once. Put a caching proxy in front of several registry replicas.

## Failure modes

| Symptom | Likely cause | Check / fix |
|---|---|---|
| Exit 137 | OOM kill, or SIGKILL after grace period | `docker inspect -f '{{.State.OOMKilled}}'`; raise limit, find leak, or handle SIGTERM |
| Exit 143 | SIGTERM, normal stop | None unless unexpected |
| Exit 126 / 127 | Not executable / not found | Missing binary, CRLF shebang, musl vs glibc loader |
| `exec format error` | Wrong CPU architecture | `docker manifest inspect`; build multi-arch |
| Stop always takes 10 s | PID 1 ignores SIGTERM | Exec-form command or init |
| Works on host, refused in container | App binds 127.0.0.1 | Bind 0.0.0.0 |
| `no space left` | Layers, build cache, logs, inodes | `docker system df -v`, `df -i` |
| Intermittent DNS failure | conntrack races, resolver limits | Node-local DNS cache; see [kubernetes-operations.md](kubernetes-operations.md) |
| Clock or certificate errors on scratch image | No CA bundle or tzdata | Copy them from the build stage |

Monitor per container: CPU throttled ratio, working set vs limit, restarts, OOM events, disk used by writable layers, image age and critical CVE count.

## Going deeper
- The OCI image, runtime and distribution specs. All three are short. (The old "Docker architecture" [docs link](https://docs.docker.com/get-started/overview/#docker-architecture) now opens a beginner page on what a container is, with nothing on dockerd or containerd.)
- containerd and runc source; `runc spec` prints the config that defines a container.
- `docker buildx build --progress=plain` and `docker history --no-trunc` show what the cache and layers really did.
- Open problems: reproducible builds, lazy image loading, rootless and user namespaces, confidential containers.
