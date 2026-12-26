# Authorization and permission systems

## Anatomy of an authorization decision

Every check is `allowed?(subject, action, resource, context)`. If your code cannot name the *resource instance*, it is checking a feature flag, not access.

| Component | Job | Example |
|---|---|---|
| PEP, enforcement point | Blocks or allows | Middleware, repository layer |
| PDP, decision point | Evaluates | Library, OPA sidecar, OpenFGA |
| PAP, administration point | Where policy is edited | Git repo, admin console |
| PIP, information point | Supplies facts | User directory, resource table |

Two levels of check: *function level* ("may call refund") at the gateway or route, and *object level* ("may refund order 77") in the service that owns the order. Doing only the first is the classic hole.

## Permission models

| Model | Decision based on | Fits | Breaks down when |
|---|---|---|---|
| **ACL** | List of (principal, rights) on each object | Files, buckets, small sharing | Many objects and people: no overview, stale entries |
| **DAC** | The owner grants at their discretion, usually through ACLs. Unix file modes | Collaboration, file systems | Owner over-shares, or malware runs as the owner |
| **MAC** | System-wide labels (clearance, classification) that owners cannot override. SELinux, AppArmor | Defence, OS confinement | Flexible business rules |
| **RBAC** | Roles assigned to users | Most business software | Role explosion |
| **ABAC** | Attributes of subject, action, resource, environment | Regional, monetary, time or device rules | Hard to answer "who can see this?" |
| **ReBAC** | Graph of relationships (owner of folder that contains doc) | Sharing, nesting, orgs | Overkill for flat apps; needs a tuple store |
| **PBAC** | Policies as managed artefacts; usually ABAC in practice | Many services, central governance | Teams treat it as a silver bullet |

They layer: tenant isolation (hard boundary), then RBAC (coarse), then ABAC conditions or ReBAC relations (fine), then explicit denies.

> Source correction: one source calls ABAC uncommon. Cloud IAM conditions, Kubernetes admission policies and zero-trust access products are all attribute based, so it is now routine. DAC grants come from the object's owner, which may be a user, not just an owner group.

### RBAC done well

```sql
role(id, tenant_id NULL, name)                 -- NULL = built-in
permission(id, name)                           -- 'invoice.refund'
role_permission(role_id, permission_id)
role_binding(tenant_id, principal_type, principal_id, role_id,
             scope_type, scope_id, expires_at, granted_by)
```

- Code checks **permissions**, never role names. `if can("invoice.refund")` survives a new role; `if role == "manager"` does not.
- Bindings carry a *scope* (tenant, project) and an optional expiry.
- Role explosion sign: names like `editor-emea-readonly-temp`. The extra words are attributes or relations; move them out of roles.
- Constraints worth having: mutual exclusion (create vendor / approve payment), maximum number of owners, nobody can grant what they lack.

- **Do not copy the organisation chart.** Reorganisations then force a redesign of access. Start from existing policies ("payroll administrators may read attendance reports") and turn each into subject, action, object and condition. This is the best advice in [Cerbos's modelling guide](https://cerbos.dev/blog/designing-an-authorization-model-for-an-enterprise) (vendor article, undated).
- **Role inheritance** (a parent role includes its children) removes duplicated grants. Store it in a parent-child table so that a role can have several parents, reject cycles, and compute the flattened set when a role changes rather than on every request.

> Source correction: that guide builds a hierarchy in which a higher rank always holds the union of the rights below. That breaks separation of duties: a finance director would be able both to create and to approve a payment. Inherit along *tasks*, keep conflicting permissions in roles that exclude each other, and let seniority carry approval rights rather than everything. The guide also advises ABAC only for organisations with plenty of time and money. One or two conditions (tenant, amount, region) on top of roles are cheap; it is a full attribute model that is costly.

Not opened: [Athenz at Yahoo](https://yahooeng.tumblr.com/post/160481899076/open-sourcing-athenz-fine-grained-role-based), an open-source fine-grained RBAC system.

### ABAC example (Cedar)

```cedar
permit (principal in Role::"approver", action == Action::"approve", resource is Expense)
when {
  resource.tenant == principal.tenant &&
  resource.region == principal.region &&
  resource.amount <= principal.approvalLimit
};
forbid (principal, action == Action::"approve", resource is Expense)
when { resource.submitter == principal };
```

`forbid` beats `permit`, and no match means deny. AWS IAM works by the same rule: explicit deny, then allow, else implicit deny.

### ReBAC example (Zanzibar style)

Facts are tuples `object#relation@subject`. A schema says how relations derive:

```
model
  schema 1.1
type user
type group
  relations
    define member: [user, group#member]
type folder
  relations
    define viewer: [user, group#member]
type doc
  relations
    define parent: [folder]
    define owner: [user]
    define viewer: [user, group#member] or owner or viewer from parent
```

Tuples: `folder:plans#viewer@group:eng#member`, `doc:7#parent@folder:plans`, `group:eng#member@user:ana`. Check `ana viewer doc:7`: walk doc -> parent folder -> group -> member: allowed. One tuple change moves access for thousands of documents.

## Where to put the decision

| Placement | Latency | Good | Bad |
|---|---|---|---|
| Inline code | ns | Obvious, transactional with data | Scattered, unauditable |
| Shared library, one module | µs | Best start for one codebase | One language |
| Database row-level security | in query | Backstop for tenant isolation | Hard to debug; pool must set context per transaction |
| Policy engine embedded or sidecar (OPA, Cedar, Cerbos) | sub-ms to few ms | Policies in git, tested, consistent | Must feed it data |
| Central service (Zanzibar, OpenFGA, SpiceDB) | 2 to 10 ms typical in-region | Cross-service relations, reverse queries | Critical dependency, dual writes |

The usual pattern for microservices: **central policy authoring, local evaluation**. Bundles are pushed to each service; request facts come from the caller's token and the service's own database.

Do not put fine-grained permissions in the token: they go stale and grow. A scope such as `read:document` also cannot say *which* document. Put identity, tenant and coarse roles there.

**When to pull authorization out of the services.** [Aserto](https://www.aserto.com/blog/5-laws-cloud-native-authorization) (2022, a vendor) lists the signs: each service defines permissions its own way, checks are scattered `if` statements nobody can review as a whole, and after an account is compromised no one can say what it was allowed to do. Its answer has five parts: decisions from a shared service that runs next to each application; a check at the moment of access; rules on single objects; policy kept in version control; and one central stream of decision logs.

The last part is the one most teams skip. Log each decision with subject, action, object, result, policy version and the service that asked. Then "what did this stolen identity touch?" is one query. Volume can exceed the request rate, since one request makes several checks: at 10,000 checks/s and 300 bytes that is 3 MB/s, or 259 GB a day. Keep all denies and all sensitive actions, and sample routine reads if you must.

It does not transfer to one codebase with a few roles: a shared module gives the same consistency without another component in every request path.

## Tenant isolation

Cross-tenant leakage is normally the worst authorization failure. Use two independent layers:

```sql
ALTER TABLE invoice ENABLE ROW LEVEL SECURITY;
ALTER TABLE invoice FORCE ROW LEVEL SECURITY;    -- applies to the table owner too
CREATE POLICY tenant ON invoice
  USING (tenant_id = current_setting('app.tenant_id')::uuid);
-- per transaction, safe with transaction pooling:
SELECT set_config('app.tenant_id', $1, true);
```

Plus a repository layer that cannot build a query without a tenant. Superusers and `BYPASSRLS` roles skip the policy, so the app must not connect as one. Take the tenant from the session, never from a request field. Remember the other paths: cache keys, search indexes, object-store prefixes, exports, background jobs, logs, vector stores.

Return 404 rather than 403 for objects in another tenant so existence is not revealed.

## Listing and searching

"Show every document I can see" is harder than a single check.

| Approach | When |
|---|---|
| Push the rule into the query (join on membership) | Rules live in the same database. Prefer it |
| Ask the engine for allowed IDs, then `WHERE id IN` | Up to some thousands of results |
| Fetch then filter with batch check | Most results are allowed; fix paging by over-fetching |
| Index allowed principals with each document | Search engines. Group *IDs*, not expanded users, to limit re-indexing |

Never return a total count or facet from unfiltered results; it leaks.

## Zanzibar-style systems in depth

Google's Zanzibar paper (2019) describes a global service holding trillions of tuples, serving millions of checks per second with p95 under 10 ms. Ideas to reuse:

- **The "new enemy" problem**: remove Bob from a folder, then add a secret document. If the check reads an old snapshot of the ACL, Bob sees it. Order of *causally related* changes must hold.
- **Zookies** (called ZedTokens in SpiceDB): a consistency token returned on write, stored with the content, and passed on check to mean "at least as fresh as this".
- **Default to slightly stale snapshots** (seconds) so that caches and replicas answer; request freshness only where required.
- **Hot spots**: popular groups and parents need request coalescing, distributed cache, and a precomputed flattened index for deeply nested groups (Leopard in the paper).
- **Depth and fan-out** drive latency. Cap nesting (for example 10), and hedge slow requests.

**Dual writes**: the app row and the tuple live in two stores. A crash between them orphans access. Write tuples through a transactional outbox, or a workflow with retries; order writes so that failure denies (grant after creating content, revoke before exposing). Reconcile nightly.

Sizing sketch: 2,000 requests/s x 5 checks = 10,000 checks/s. With an 80% cache hit rate, 2,000/s reach the store. A listing page of 50 rows needs one batch call, not 50.

## Caching and consistency of decisions

Cache time equals revocation delay. Write it down per class: 60 s for reading, zero for money movement and admin. Key must include tenant, subject, action, resource and policy version. Prefer event invalidation with a TTL as safety net. Cache denies briefly or users who were just granted access complain.

**When the PDP is down**: fail closed by default. Consider serving last-known decisions for a bounded period for reads. Whatever you pick, test it, since teams usually discover the behaviour in an outage.

## Cloud IAM and least privilege

- Separate accounts or projects by environment and blast radius; identity policies inside; organisation guardrails above (deny leaving approved regions, deny disabling audit logs).
- Workload roles, no static keys. Humans get short-lived roles through SSO.
- Start from observed use: generate the policy from access logs over a representative period, then remove unused rights continuously. [Aardvark and Repokid at Netflix](https://medium.com/netflix-techblog/introducing-aardvark-and-repokid-53b081bf3a7e) automate this for AWS. Watch for annual jobs whose permissions look unused.
- Watch privilege-escalation rights: passing roles, editing policies, creating keys, updating function code. "Can change what runs as admin" equals admin.
- Confused deputy: a third party assuming your role must present an external ID that is unique per customer; service principals need source account or ARN conditions.

```json
{ "Effect": "Allow",
  "Action": ["s3:GetObject"],
  "Resource": "arn:aws:s3:::invoices-prod/${aws:PrincipalTag/tenant}/*",
  "Condition": { "Bool": { "aws:SecureTransport": "true" } } }
```

## Administration, delegation and support access

- **Grants are sensitive actions**: log who, what, scope, why, until when. Notify owners.
- **Access review**: quarterly for privileged roles; show last-used date, default to removal.
- **Expiry of unused access**: nobody asks to have rights removed, so make it automatic. [Yelp](https://engineeringblog.yelp.com/2018/11/ttl-as-a-service.html) (2018) collects "user X used privilege Y" from the logs of many systems, reduces them to one row per user, privilege and day, and each day lists the pairs with no use in the last X days. The list becomes tickets, or a file that the access system reads and revokes from. It needs only logs and a revoke path, so it also covers bought products. Conditions for success:
  - Restoring access must be quick (hours) and audited. That is what lets you use a short limit such as 90 days.
  - Handle rare but valid use: quarterly jobs get a longer limit or an exception; emergency rights move to break glass.
  - New grants have no history. Start the clock at the grant date, and compare with the team: a right that 95% hold is normal, one that 1% hold deserves a question.
  - A system whose usage logs stop looks "unused". Check that logs arrive before revoking in bulk, and cap removals per day.
- **Just-in-time**: request, approve, expire in hours. Better than standing admin.
- **Impersonation by support**: separate permission, customer consent or ticket, read-only by default, visible banner, token holds both actor and subject, cannot change credentials.
- **Break glass**: exists, is tested, pages someone when used.

## Testing and migrating policy

- Table-driven tests: (subject, action, resource, expected), including one cross-tenant deny for every endpoint. Generate from the route list so a new route without a declared policy fails the build.
- **Shadow mode**: run the new engine beside the old, log differences, fix, enforce per route.
- Record policy version and matched rule with each decision: "why was I denied?" should take one query.

## Authorization failure modes and monitoring

| Symptom | Cause | Fix |
|---|---|---|
| User sees another customer's record by altering an ID | No object check | Enforce in the data layer, add tests, search logs for exposure |
| Removed user still has access | Cache TTL, long token, nested group elsewhere | Invalidate on change; explain-path tool |
| p99 jumps on list pages | One check per row | Batch, push into the query |
| New role needs code deploy | Role names in code | Check permissions |
| Nobody dares remove rights | No usage data | Record last use per permission |
| Everything 403 after deploy | Bad policy bundle | Signed, versioned bundles, canary, instant rollback |
| Access granted but not visible | Replica lag | Consistency token or read your write |

Monitor: deny rate by route and policy version, PDP latency and errors, cross-tenant denies (near zero from the honest UI, so spikes suggest probing), unused privileges, standing admins, age of the tuple outbox.
