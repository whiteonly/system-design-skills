# Infrastructure as code, GitOps and configuration management

## Three layers often confused

| Layer | Changes | Tools | Model |
|---|---|---|---|
| **Provisioning**: networks, databases, clusters, IAM | Weekly | Terraform/OpenTofu, CloudFormation/CDK, Pulumi, Bicep, Crossplane | Declarative, desired vs recorded state |
| **Host configuration**: packages, files, services on a machine | Rarely, ideally at image build | Ansible, Chef, Puppet, Salt; Packer to bake | Convergent agents or push over SSH |
| **Application/runtime configuration**: limits, endpoints, flags | Many times a day | Env, files, config service, flag service | Versioned data, dynamic push |

> **Source correction.** Chef and Puppet are often listed next to Terraform as IaC. They are configuration *management*: they converge existing machines. Terraform and CloudFormation *create* resources. Ansible can do both but keeps no state. Traditional configuration management is itself code-driven and declarative, not inherently manual. The real shift is from *mutating* servers to *replacing* them with images, which shrinks the middle layer.

## Infrastructure as code landscape

| Tool | State kept in | Language | Choose when |
|---|---|---|---|
| Terraform | Your backend | HCL | Multi-cloud, largest provider set. BSL licence since 1.6 (2023) |
| OpenTofu | Your backend, with native state encryption | HCL | Want an open-source licence |
| CloudFormation / CDK | AWS | YAML / TypeScript, Python... | AWS only; managed state and rollback |
| Pulumi | Service or backend | General languages | Teams want loops, types and tests |
| Bicep | Azure | DSL | Azure only |
| Crossplane | Kubernetes API | YAML + compositions | Platform team offering self-service through Kubernetes |
| Ansible | None | YAML | Hosts, network devices, bootstrap |

Containers, orchestration, provisioning and GitOps are complementary layers: image is the app as code, manifests are the deployment as code, Terraform is the platform as code, GitOps is how the last two get applied.

## How Terraform works

```
config (.tf) --\
                >-- build dependency graph -- refresh real state via provider APIs -- diff -- PLAN -- APPLY -- write STATE
state file  ---/
```

Three parts share the work ([deep dive, November 2026](https://newsletter.systemdesign.one/p/how-terraform-works-internally), free part only). **Core** reads configuration and state, builds the graph and decides. **Providers** are separate processes that Core calls over gRPC; they know the schemas and the cloud API. The **backend** stores state and, if it can, locks it. So an error with an HTTP status usually comes from the provider or the cloud, a cycle or type error from Core, and a lock or access error before any plan from the backend. A remote backend moves only the *state*; commands still run where you type them, with your credentials, unless remote execution is set up too.

1. **init**: download providers and modules, configure the backend. Commit `.terraform.lock.hcl`.
2. **plan**: read real resources, compare three things (config, recorded state, reality), print create, update, replace, destroy.
3. **apply**: walk the graph in parallel (10 by default), updating state after each resource. **There is no transaction**: a failure half-way leaves a partial result; fix and re-apply.

State maps `aws_db_instance.main` to a real ID and holds attributes. It is needed because config alone cannot say which real objects it owns.

> **Source correction.** State is Terraform's record, not the truth: reality is the cloud, and intent is the code. And do **not** put state in Git. It contains secrets in plain text and has no locking. Use a remote backend with versioning, encryption, locking and tight access.

```hcl
terraform {
  required_version = "~> 1.11"
  backend "s3" {
    bucket       = "acme-tfstate-prod"
    key          = "network/terraform.tfstate"
    region       = "eu-west-1"
    encrypt      = true
    use_lockfile = true        # native S3 locking; DynamoDB locking is deprecated
  }
}

resource "aws_db_instance" "main" {
  # ...
  deletion_protection = true
  lifecycle { prevent_destroy = true }
}

moved {                         # refactor without destroy/create
  from = aws_s3_bucket.logs
  to   = module.logging.aws_s3_bucket.this
}
```

### Dependencies
- **References create order.** `vpc_id = aws_vpc.main.id` is enough; files are only for readers, since all `.tf` files in a directory are one configuration. A pasted ID breaks the link silently: it works until the VPC is replaced.
- **`depends_on` is for effects that no reference shows**: an instance whose start-up script needs a policy attachment. Put it on the narrowest resource. On a whole module it makes everything inside wait and delays its data sources until apply, so plans fill with "known after apply".
- **A cycle is an error.** The usual one: two security groups that name each other in inline rules. Create both groups empty, then add the rules as separate resources.
- **Destroy runs in reverse.** `create_before_destroy` turns the order round for replacements and needs names that can exist twice (`name_prefix`).
- `terraform graph` prints the graph when the order surprises you.

**Deleting a block deletes the object.** The state still knows it, so the next plan proposes destroy. To stop managing something without deleting it, use a `removed` block with `lifecycle { destroy = false }` (Terraform 1.7 or later) or `terraform state rm`. Data sources are the opposite case: they only read, so removing one changes nothing in the cloud.

> **Source correction.** The deep dive says that Terraform hides sensitive values in command output. It hides only what a provider or you marked `sensitive`. A password placed in an ordinary argument, such as a start-up script, appears in the plan and in CI logs. Saved plan files hold values in readable form too, so treat them like state.

### Structure
- **Split state by blast radius and rate of change**: network, data, cluster, each service; each per environment. A plan over 1,000 resources is slow (rate-limited refresh) and frightening.
- Separate directories (or stacks) per environment over CLI workspaces for prod/non-prod: different credentials and backends.
- Share values between states through published outputs in a parameter store, not `terraform_remote_state`, which grants read of the entire state.
- Modules: small, versioned, with opinionated defaults. A module exposing every provider argument adds nothing.
- `for_each` with stable keys, not `count` with a list: removing item 0 from a list renumbers and recreates the rest.

### Pipeline
PR: `fmt`, `validate`, lint, policy (OPA/Conftest, Checkov), `plan -out`, plan shown to reviewers. Merge: apply **that saved plan**. Read-only role for plan, write role only for apply on main. Alert on any `destroy` or `replace` of a stateful type. Note that `plan` executes provider and data-source code, so an untrusted PR can run code with the plan role.

### Failure modes
| Symptom | Cause | Fix |
|---|---|---|
| Plan wants to replace a database | Immutable attribute changed, or a rename | Stop. `moved` block; check "forces replacement" |
| Perpetual diff | Another actor edits, or API normalises values | One owner; `ignore_changes` narrowly |
| Lock held by a dead run | Crashed job | Confirm it is dead, then `force-unlock` |
| Drift | Console fixes during incidents | Nightly `plan -detailed-exitcode` (2 = changes); import or revert; reduce write access |
| State lost or corrupted | No versioning | Restore the bucket version; otherwise `import` blocks |
| `known after apply` in `for_each` | Key depends on a new resource | Use static keys |
| Secrets in state | Generated passwords | Let the cloud manage them (RDS-managed secret); ephemeral values and write-only arguments in recent versions |

CDK for Terraform was discontinued by HashiCorp in late 2025 (recalled; verify): do not start on it.

## GitOps

Git holds the desired state; an agent **inside** the cluster pulls and reconciles it continuously (Argo CD, Flux). Gains: CI needs no cluster credentials, drift is corrected, history is audit, rollback is `git revert`, a cluster can be rebuilt from Git.

### How Argo CD does it
The four OpenGitOps principles are: declarative, versioned and immutable, pulled automatically, continuously reconciled ([deep dive, October 2026](https://newsletter.systemdesign.one/p/how-argocd-works-gitops-kubernetes), free part only). The last one is what a pipeline cannot offer: it knows nothing about the cluster after its job ends.

| Component | Job | If it fails |
|---|---|---|
| Application controller | Compares rendered manifests with live objects, syncs | Nothing is deployed or corrected; workloads keep running |
| Repo server | Clones Git, renders Helm, Kustomize, Jsonnet | Status "Unknown", no syncs. Heavy charts need CPU and memory here |
| API server | UI, CLI, login, permissions | No UI; reconciliation goes on |
| Redis | Cache of manifests and cluster state | Slower; it is rebuilt |
| Notifications controller | Alerts on failed sync or bad health | Silence, so monitor the metrics too |

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata: { name: checkout-prod, namespace: argocd }
spec:
  project: shop                    # limits repos, clusters, namespaces and kinds
  source: { repoURL: https://git.example.test/shop/deploy.git, path: envs/prod/checkout, targetRevision: main }
  destination: { server: https://kubernetes.default.svc, namespace: checkout }
  syncPolicy:
    automated: { selfHeal: true, prune: false }
    syncOptions: [ServerSideApply=true, RespectIgnoreDifferences=true]   # without the second, a sync still resets replicas
  ignoreDifferences:
  - { group: apps, kind: Deployment, jsonPointers: [/spec/replicas] }   # owned by the HPA
```

Three switches that are often taken for one: **automated** applies new commits; **selfHeal** also reverts manual changes in the cluster; **prune** deletes what was removed from Git. With `automated` alone, a `kubectl edit` is reported and stays. During an incident, turn off automation for that one application, or your fix is undone within seconds; commit the fix, then turn it on again.

### Push or pull: what really gets safer
With push, CI holds cluster credentials next to every third-party action and build script, so a hostile dependency can use them. With pull, CI needs only the right to change Git, and the agent's rights stay in the cluster.

> **Source correction.** The deep dive concludes that a compromised pipeline can then do little, as it only changes desired state. With automatic sync, desired state *is* production: whoever can write to the environment repo can deploy any image within minutes. The gain is real only with these additions:
> - CI opens a pull request, or may change only the image digest; protected branch, required review, no force push. Git history is evidence only while nobody can rewrite it, and author names prove nothing without signed commits.
> - Admission checks the image signature, so a digest that your pipeline did not build is refused.
> - An `AppProject` per team limits namespaces and forbids cluster-wide kinds.
> - Argo CD is now the prize. If one instance manages many clusters, it stores credentials for all. Use single sign-on, no shared admin account, no public UI, and separate instances for production.

Practical design:
- App repo builds the image; a bot updates the digest in an **environment repo**. Keep them separate so CI does not trigger itself.
- One directory per environment, promoted by PR. Not one branch per environment; branches drift and merge badly.
- Render Helm or Kustomize in CI and commit or diff the output, so reviewers see real changes.
- Secrets as references (External Secrets) or encrypted (SOPS).
- Tell the agent to ignore fields owned by others (`replicas` under an HPA).
- Prune with care: a deleted file deletes the resource. Protect namespaces and volumes.
- Git revert does not undo a database migration or restore data.

Weak spots: promotion order across environments, and visibility ("did my commit reach prod?"). Both need tooling on top.

## Configuration management

### Where a value should live
| Kind | Example | Place |
|---|---|---|
| Constant | Retry algorithm | Code |
| Per environment | DB host | Env var or file, deployed with the app |
| Operational tunable | Rate limit, pool size, log level | Dynamic config service |
| Behaviour switch | New checkout | Feature flag service |
| Secret | API key | Secret manager; short-lived credentials if possible |
| Infrastructure | Instance type | IaC |

### Static
Load at start, validate against a schema, **fail fast** on error, log the effective non-secret values. The rollout then acts as the canary for config.

### Dynamic
Mechanism: source of truth (Git) to a validating pipeline to a distribution store (etcd, ZooKeeper, Consul, S3) to a node agent that caches on disk to the app through watch or poll. Pull with jitter is simple and scales; push is quick. 10,000 hosts polling every 30 s is 333 requests a second; with ETags most are 304s.

**Config changes cause outages at least as often as code**, because they often skip the safeguards code gets. So:
1. Version, review and schema-validate; semantic checks too ("limit must be > 0").
2. Roll out in stages with the same health gates as a binary. A global instant push is a global instant outage.
3. Keep the last-known-good copy on local disk; start from it if the service is down. The config service must not be a hard start-up dependency.
4. Reject an invalid update and keep running on the old one, with an alert.
5. Swap atomically: read one immutable snapshot per request, never half-updated values.
6. Record who, what, when, and expose the active version as a metric so dashboards can overlay it.

**A small working version: Flickr ([2016](https://code.flickr.net/2016/03/24/configuration-management-for-distributed-systems-using-github-and-cfg4j/)).** YAML in Git, one directory per environment with identical structure, and pull requests as the editor. A pipeline validates at the PR and again after merge, runs the service against the config branch with functional tests, then writes to Consul, reaching 20% of production hosts at a time. A library in each service re-reads about every 30 s, caches in memory, and falls back to defaults. The code must read settings through a live object: values injected once at start never change.

Two weak points to fix if you copy it. The cache is in memory, so a restart during an outage finds nothing; add a disk copy. And its emergency route edits Consul directly, which skips all checks and leaves Git out of date, so the next pipeline run undoes the fix. Make the fast route a Git commit with fewer stages, or require the commit afterwards.

Facebook's "Holistic Configuration Management" (SOSP 2015) is the key paper. More practice reports (not opened for this file): [Twitter](https://blog.twitter.com/engineering/en_us/topics/infrastructure/2018/dynamic-configuration-at-twitter.html), [Mixpanel](https://medium.com/mixpaneleng/dynamic-configuration-at-mixpanel-94bfcf97d6b8), [GoDaddy for Node.js](https://sg.godaddy.com/engineering/2019/03/06/dynamic-configuration-for-nodejs/), and personal config at fleet scale, [Booking.com dotfiles](https://medium.com/booking-com-infrastructure/dotfiles-distribution-dedb69c66a75).

### Internal tools as code
The same pattern suits any admin console with an API. Yelp had over 40 Jira administrators and hundreds of orphaned workflows and screens by 2017. It replaced click access with one YAML file per project, validated by pre-commit hooks, reviewed, and applied by Ansible through Jira's API ([2019](https://engineeringblog.yelp.com/2019/04/Scaling-Jira-Server-Administration-For-The-Enterprise.html)). Gains: every project standard, an audit trail, fewer administrators, self-service for engineers. Good next candidates: DNS, alert rules, repository settings, SaaS roles.

### Drift between environments
Generate environments from one base plus small overlays, and diff staging against prod on a schedule. When someone says "it works in staging", compare the *effective* config first.

## Going deeper
- Terraform internals docs ("Resource graph", "Refresh") and `TF_LOG=DEBUG`; provider protocol.
- OpenGitOps principles; Argo CD's `gitops-engine`.
- Growth story: [Adyen's infrastructure and workflow](https://medium.com/adyen/from-0-100-billion-scaling-infrastructure-and-workflow-at-adyen-7b63b690dfb6).
- Open problems: state-free IaC, policy that understands cost and blast radius, safe automated drift repair.
