# Compute models: VMs, containers, microVMs, serverless

## VMs versus containers

The difference that drives every other trade-off is **where the isolation boundary sits**.

| | VM | Container | MicroVM (Firecracker, Kata) | Isolate (V8) |
|---|---|---|---|---|
| Boundary | Virtual hardware, enforced by hypervisor + CPU (VT-x/AMD-V, EPT) | Kernel features on a shared kernel | Virtual hardware, tiny device model | Language runtime |
| Has its own kernel | Yes | No | Yes | No |
| Typical start | Tens of seconds to minutes (boot + config) | Tens to hundreds of ms once the image is local | ~125 ms or less to user code (Firecracker's design target) | Single-digit ms |
| Overhead per instance | Hundreds of MB for guest OS | Process overhead + image layers | A few MB of VMM memory plus guest kernel | A few MB |
| Attack surface | Hypervisor and emulated devices | The whole host syscall interface | Small VMM, few devices | Runtime + browser-style sandbox bugs |
| Run any OS/kernel | Yes | Same kernel family only | Linux guests | No, only supported languages/WASM |

**Why isolates.** Cloudflare's [2018 post](https://blog.cloudflare.com/cloud-computing-without-containers/) is the reference argument. It had to run many customers' small scripts in *every one* of 155 sites, so the cost per idle tenant decided the design. One process holds hundreds to thousands of isolates and pays for the JavaScript runtime once: about 3 MB per tenant against 35 MB for an empty Node function, 5 ms to start, and no operating-system context switch between tenants. The price: only JavaScript or what compiles to WebAssembly, no arbitrary binaries. Choose isolates for many small, mostly idle tenants close to users; not for heavy computation, native libraries or lift-and-shift. Tenants sharing a process also depend on the engine's sandbox and on defences against timing attacks, which is a weaker boundary than hardware virtualisation.

> **Source correction.** The post's comparison with Lambda is a competitor's view from 2018. As recalled (verify in the AWS docs), Lambda now bills by the millisecond, not in 100 ms steps, runs each function in a Firecracker microVM, and spreads a function over several zones, not one. See [serverless-lambda.md](serverless-lambda.md) for current cold starts and cost.

### Hypervisor mechanism
**Emulation is not virtualisation.** An emulator translates each instruction of a *different* processor and is many times slower. A hypervisor offers the *same* processor type, so nearly all guest instructions run directly on the hardware ([deep dive, May 2026](https://newsletter.systemdesign.one/p/virtualization-architecture), free part only). The difference returns in daily work: an amd64 image on an ARM laptop or CI runner is emulated, a native one is not.

- **Type 1** (ESXi, Hyper-V, Xen, KVM in practice) runs on hardware. **Type 2** (VirtualBox) runs as an application on a host OS.
- Guest code runs natively until it does something privileged; the CPU then traps to the hypervisor (a *VM exit*). Exits are what cost time, so modern designs avoid them: paravirtual drivers (virtio), SR-IOV (a NIC exposing virtual functions straight to the guest), and offload cards. AWS Nitro moves networking, storage and management to dedicated cards, leaving nearly the whole host for guests.

> **Source corrections to that deep dive.** (1) It says the guest kernel is moved to a lower privilege level. That was the software technique before VT-x and AMD-V. With them, the guest kernel runs at its usual level inside a separate *guest mode*, and only chosen operations exit. (2) It says that every request for CPU time, memory or IO goes through the hypervisor. If so, VMs would be slow: ordinary instructions and memory accesses do not leave the guest once the page tables are set up. (3) KVM is listed as running with no host system; it is a module that makes the Linux host itself the hypervisor, so the Type 1/Type 2 line says little about its speed. (4) One VM's crash does not affect others, but a *host* failure takes all of them, so spread replicas over hosts and zones.

- Memory translation is two-level (guest virtual to guest physical to host physical). TLB misses cost more, so large-memory databases benefit from huge pages.
- **vCPUs are scheduled, not owned.** A vCPU is a thread that the hypervisor places on a core, often on one of two hardware threads of that core. Hosts may promise more vCPUs than exist: 16 cores carrying 32 vCPUs is 2:1, fine until the guests are busy together. If all 32 want to run, each gets about half a core. Overcommit suits development machines and mostly idle services; avoid it for databases and latency targets. Memory overcommit is worse, because the fallback is swapping.
- **NUMA.** In a server with several sockets, memory attached to the other socket is slower. A VM that fits in one socket's cores *and* memory avoids this; a larger one should expose the layout to the guest so that its OS can place threads near their data. It matters for large databases and hardly for small services. Check with `numactl --hardware` and `numastat`.
- **Nested virtualisation** (a VM in a VM) serves labs, CI for hypervisor-based tools and local clusters. Each exit of the inner guest passes through both layers, so measure before production use.
- **Noisy-neighbour signal inside a VM**: CPU *steal* time. Sustained steal above a few percent means oversubscription or exhausted burst credits.

### Container mechanism
A container is an ordinary Linux process with restrictions. No "container object" exists in the kernel.

- **Namespaces** limit what it can see: pid, net, mnt, uts, ipc, user, cgroup, time.
- **cgroups** limit what it can use: `cpu.max` (hard quota), `cpu.weight` (relative share), `memory.max`, `io.max`, `pids.max`.
- **Capabilities, seccomp, AppArmor/SELinux** limit what it can do.
- **overlayfs** gives it a copy-on-write root filesystem.

Consequence: a kernel exploit in one container reaches every container on the node. Treat plain containers as a *packaging and resource* boundary, adequate between services you own, and not as a tenant boundary for untrusted code. For that use one VM per tenant, Kata/Firecracker, gVisor (user-space kernel, cheaper to adopt, slower syscalls) or separate node pools.

## Choosing

| Condition | Choose | Flips when |
|---|---|---|
| Spiky or low-duty traffic, event glue, small team | Functions | Sustained load, long-lived connections, heavy local state |
| Stateless HTTP service, no wish to run a cluster | Container PaaS (Cloud Run, Fargate/ECS, Container Apps) | You need daemonsets, operators, custom scheduling or many teams sharing one platform |
| Many services, several teams, need one deployment and policy model | Kubernetes (managed) | Fewer than about 5-10 services and no platform owner |
| Licensed software, kernel modules, non-Linux, lift-and-shift, special hardware | VMs with images + autoscaling group | The software gets containerised |
| Strict latency or IO, steady 24x7 load, very large single node | Bare metal or dedicated large VMs | Load becomes elastic |
| Running customers' code | MicroVMs or isolates | Never plain containers alone |

Kubernetes has a fixed cost: upgrades three times a year, add-on compatibility, on-call knowledge. A useful test is "who is paged when CoreDNS is slow?" If there is no answer, use a container PaaS. Remind made that choice in [2015](https://www.allthingsdistributed.com/2015/07/under-the-hood-of-the-amazon-ec2-container-service.html), with 24 million users but a small team: it passed over self-run Kubernetes and built a Heroku-like layer on managed ECS. (The source is Amazon's own blog.) Managed Kubernetes has since narrowed the gap, but not removed the add-on and upgrade work.

Density example: a 16 vCPU / 64 GB host running services that need 0.25 vCPU and 512 MB each. As VMs with a 1 GB guest OS, memory allows 64 / 1.5 = 42 services. As containers with 4 GB reserved for the system, memory allows 60 / 0.5 = 120, and CPU allows 16 / 0.25 = 64, so CPU becomes the limit at 64. Containers win on density until CPU, not memory, is what runs out.

## How the cloud got here

| Year | Step | What it abstracted away |
|---|---|---|
| ~2001 | x86 server virtualisation (VMware ESX) | The physical server |
| 2006 | AWS S3 and EC2: IaaS | Buying hardware |
| 2007-2009 | Heroku: PaaS | The operating system |
| 2010-2011 | OpenStack, Cloud Foundry | Same ideas, self-hosted |
| 2013 | Docker | Environment differences between machines |
| 2014 | Kubernetes open-sourced; Lambda announced | The machine as the unit of deployment; idle capacity |
| 2015 | CNCF founded | Vendor-specific orchestration |
| 2017 on | Managed Kubernetes, Fargate, Cloud Run | The nodes |

The pattern: each step moves the undifferentiated part to the provider and takes some control in exchange. When someone asks for "less lock-in" or "less ops", locate them on this ladder; they cannot have the maximum of both.

## What cloud native means

A working definition: the application **assumes its infrastructure is disposable and programmable**. It shows in four areas.

1. **Process**: small batches, trunk-based work, teams that run what they build.
2. **Architecture**: independently deployable units with explicit contracts. That may be microservices or a modular monolith; see `sd-architecture-microservices`.
3. **Packaging**: an immutable, versioned image, promoted unchanged between environments.
4. **Infrastructure**: declarative APIs, elasticity, managed services.

Testable properties (the useful parts of twelve-factor): config from the environment, logs to stdout, state in backing services, fast start and clean shutdown on SIGTERM, any instance replaceable at any time. The practical test is to kill a random instance at peak. If anyone needs to be told, it is not cloud native yet.

## Moving an existing system to cloud native

The areas to move are application definition, orchestration, runtime, provisioning, observability and serverless. Order matters, because each step makes the next one safe:

1. **Observe first.** Baseline latency, errors and cost, or you cannot tell whether migration helped.
2. **Provision as code.** Rebuild a non-production environment from the repo.
3. **Automate delivery** of the existing app as it is, VM images included.
4. **Make it disposable**: move sessions, uploads and local cron out of the instance.
5. **Containerise**, then orchestrate, stateless parts first. Databases go to a managed service, not into the cluster on day one.
6. **Extract or go serverless** only where there is a specific scaling or ownership reason. Use a strangler routing layer.

Migration choices per application (the "7 Rs"): retire, retain, rehost, relocate, repurchase, replatform, refactor. Most portfolios should have few refactors, since that is where the time goes.

Failure pattern: *lift and shift and stop*. Rehosted fleets keep peak sizing and lose the depreciated hardware, so the bill rises with no added agility.

## Cloud native anti-patterns

| Anti-pattern | Symptom | Fix |
|---|---|---|
| Mutable servers | "Works on 3 of 4 nodes", nobody dares rebuild | Immutable images; replace, do not patch; ban SSH changes |
| Distributed monolith | Services must release together | Fix contracts and data ownership, or merge them back |
| Shared database across services | One team's migration breaks another; connection exhaustion | One writer per schema, API or events for others |
| Hidden local state | Sessions lost on deploy; sticky sessions needed | External store, or explicit StatefulSet |
| Bloated images | Slow scale-out, long CVE lists | Multi-stage, minimal base; see [docker-containers.md](docker-containers.md) |
| Manual release | Large, rare, frightening deploys | Pipeline; see [ci-cd.md](ci-cd.md) |
| No cost owner | Surprise invoice | Tags, budgets, unit cost; see [cost.md](cost.md) |
| One of every managed service | Nobody can run or secure them all | A short approved list with an exception process |
| Unindexed or chatty queries | Bigger instances every quarter | Fix access patterns; see `sd-databases` |
| Assuming the network is reliable | Retry storms, thread exhaustion | Timeouts, budgets, breakers; see `sd-reliability` |

> **Source correction.** Lists of anti-patterns often include "monolith" outright. A single deployable is fine in the cloud if it is stateless, automated and horizontally scalable. The real anti-pattern is tight coupling that prevents independent scaling or release *when you need it*. Likewise state itself is unavoidable; *undeclared* state in replaceable compute is the problem.

## Going deeper
- Papers: Firecracker (NSDI 2020); "My VM is Lighter (and Safer) than your Container" (SOSP 2017); gVisor's security model docs.
- Kernel docs: `cgroup-v2.rst`, `namespaces(7)`, `capabilities(7)`.
- Try it: `unshare --pid --net --mount --fork bash`, then write limits under `/sys/fs/cgroup`. Building a container by hand in 20 lines settles most confusion.
