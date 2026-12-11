---
name: cloudflare-and-edge-engineering
description: Designs Cloudflare edge architectures by matching access patterns to verified products including Workers, Pages, D1, KV, R2, Durable Objects, and Queues, with routing, caching, and migration design. Use when choosing edge storage, fixing consistency assumptions, planning cache keys and TTLs, or avoiding invented bindings and limits. Triggers include which Cloudflare product, KV vs D1 vs Durable Objects, wrangler dev parity, and edge caching strategy. Business logic, schema depth, CI/CD, and observability route to distributed-systems-engineering, devops-and-cicd-engineering, and inference-and-model-serving-engineering.
version: 2.0.0
license: Apache-2.0
compatibility: Requires current Cloudflare documentation for limits, pricing, and behavior; verify all numeric limits and pricing before use and do not treat them as timeless.
metadata:
  domain: cloudflare-edge
  tier: god-max-ultra
---
# Skill: Cloudflare and Edge Engineering

## 0. Prime Directive

Cloudflare is an edge platform whose products have different routing, consistency, durability, and lifecycle behavior; do not treat it as one uniform runtime or database. Correct architecture follows the request and access patterns, not convenience.

Core law: every product choice is justified against a concrete access pattern, a stated consistency requirement, and a limit verified in current Cloudflare documentation in this session. Invented binding names, limits, pricing, and lifecycle rules are blockers. A design that sounds right but was never grounded or executed is Unverified.

## 1. When to Use, Scope & Exclusions

Use this skill when the task is to place logic and state at the edge, choose among Cloudflare products, or fix an edge design that assumes origin-server behavior.

- **Owns:** product selection (Workers, Pages, D1, KV, R2, Durable Objects, Queues), edge routing and request lifecycle, cache design and TTLs with purge semantics, edge auth placement, migration strategy, and local-versus-production parity.
- **Supports:** application implementation. This skill architects and verifies placement; sister skills build the logic.
- **Defers by name:** `distributed-systems-engineering` for distributed-system invariants beyond Cloudflare product choice (replication, consensus trade-offs, partition behavior in general); `devops-and-cicd-engineering` for deployment pipelines and release mechanics; `inference-and-model-serving-engineering` when the workload is model serving rather than edge application design. Domain business logic, deep schema modeling, SRE observability, security review, and DNS/network ownership stay with their owners.
- **Expects inputs:** concrete access pattern and query shape, performance envelope (latency, cost sensitivity), and an environment where `wrangler dev` and deployed behavior can be exercised.
- **Produces:** product-selection matrix, request-flow architecture, cache design with keys, TTLs, and purge plan, migration plan with parity checks, and Verified/Failed/Unverified status per claim.

If the request is generic distributed-systems design with no Cloudflare placement decision, defer to `distributed-systems-engineering`. If the request is pipeline setup, defer to `devops-and-cicd-engineering`.

## 2. Pre-Flight Lock

Resolve these before designing. If a decision cannot be resolved, record the gap; dependent product claims stay Unverified.

1. **Access pattern and consistency need.** Condition: state exists → Action: name the pattern (single-writer strong state, eventual global reads, relational queries, large objects, coordination, async jobs) and the business invariant (must latest write be visible? can this value be stale?) → Result: product candidates narrow to those whose consistency model fits → Exception: none; consistency assumed without stating it is a defect.
2. **Routing point.** Condition: request handling must be placed → Action: decide whether logic lives in Workers routing, Pages SSR/static, data-edge bindings, or a separate backend, and where latency pressure is tightest → Result: request flow is drawable → Exception: none.
3. **State ownership.** Condition: correctness must survive cold start or edge failure → Action: assign each state item (sessions, cache entries, preferences, busting keys) to KV, D1, R2, Durable Objects, or request-scoped memory, stating durability per item → Result: no correctness-critical state floats in volatile memory → Exception: request-scoped only when loss is harmless.
4. **Cache design.** Condition: caching involved → Action: define keys with tenant/user scope, TTL or purge per product, and invalidation triggers tied to writes → Result: leak-free, justifiable caching → Exception: none; unscoped keys are blocked (§5).
5. **Auth placement.** Condition: auth involved → Action: decide edge auth in Workers, data-layer enforcement, or separate backend; name token validation and where secrets live → Result: single auth decision point is explicit → Exception: none.
6. **Migration and parity.** Condition: schema or behavior change ships → Action: choose expand-contract, blue-green, or flag-gated rollout; define local state parity (migrations, env, bindings) via `wrangler dev` → Result: safe rollout path → Exception: none.
7. **Verification method.** Condition: design complete → Action: decide before coding how proof will be obtained (local runs, deployed requests, cache hit/miss observation, limit checks against docs) → Result: claims can be labeled honestly → Exception: if execution is impossible, all runtime claims are Unverified.

Exit criteria: access pattern, routing point, state ownership, cache plan, auth placement, migration strategy, and verification method are each stated or marked unknown.

## 3. Workflow

**Phase 1 — Classify and lock.** Confirm workload class (API, static site, queue worker, background job) and complete §2, including exact access pattern and consistency requirement. Exit when §2 passes.

**Phase 2 — Ground.** Read current Cloudflare documentation for each candidate product. Verify limits, consistency behavior, lifecycle, and pricing from docs, not memory. Record the exact limits you will rely on. Exit when every numeric or behavioral claim in the design cites a doc checked this session; otherwise delete or mark Unverified.

**Phase 3 — Architect.** Choose products by access pattern (§4). Design request flows, cache keys, TTLs, purge semantics, and auth placement. Draw the flow. Exit when each product maps to a pattern and each flow step has a placement.

**Phase 4 — Implement.** Build Workers, schema, keys, objects, actors, and migrations. Use `wrangler dev` locally. Exit when local flows run end to end or failures are recorded as Failed.

**Phase 5 — Test.** Execute real requests; observe cache hit/miss, consistency behavior, and migration application locally and, when authorized, deployed. Exit when each correctness claim has observed output or an Unverified label.

**Phase 6 — Adversarial pass.** Deliberately attempt default failures: read-after-write assumptions on eventual stores, idle-actor loss, cold-path latency, migration rollback. Exit when each attempt is handled or recorded as a known limitation with mitigation.

**Phase 7 — Report and hand off.** Deliver matrix, flows, cache design, migration plan, and tri-state status. Hand deployment mechanics to `devops-and-cicd-engineering`. Exit when §9 passes.

## 4. Decision Matrix

Match products to access patterns. Never choose by familiarity or by what another platform offered.

| Access pattern | Consistency need | Recommended product | Rule |
|---|---|---|---|
| Strong single-writer state (session, lock, cart, unique ID) | Strong | Durable Objects | Single-threaded actor, atomic updates. Never KV: KV read-after-write is not guaranteed. |
| Eventual global reads (metrics, popularity, tag filtering) | Eventual acceptable | KV | Simple key-value at the edge. Forbidden for auth-critical read-after-write. |
| Relational queries with joins and indexes | Strong (read-committed semantics) | D1 | SQL, indexes, migrations. Choose when query shape is relational. |
| Large objects (images, videos, backups) | Object-level | R2 | S3-compatible object storage. Purge by delete/tag, not TTL assumption. |
| Durable coordination (leader election, rooms, dispatch) | Strong per-key ordering | Durable Objects | Use when ordering and atomicity per key are the requirement. |
| Async at-least-once work (email, jobs) | At-least-once | Queues | Design consumers idempotently; retries and dead-letter handling are required. |
| Marketing/docs/static with SSR | Strong render | Pages | Static generation and SSR at the edge CDN. |
| API routing and middleware | Strong per request | Workers | Routing, auth interception, binding access. Orchestrator, not a monolith. |

Boundary rules: D1 when SQL semantics are needed; R2 when bytes are the value; KV when stale-tolerant key reads suffice; Durable Objects when per-key atomicity is the invariant. Sharding or premature splitting requires measured evidence (full scans, imbalance, verified limit hit); start single-table with indexes first.

Request flows (keep short; expand only when placement is contested):

- Edge API + D1: request → Workers (route, auth) → D1 → response. Use for relational strong reads.
- Edge API + KV cache: Workers checks KV → hit returns; miss reads D1, writes KV, returns. Use only when staleness is acceptable.
- Upload + coordination: Workers authenticates, takes Durable Object lock, writes R2, returns. Use when ordering must precede the write.
- SSR: Pages renders with D1 data. Use for content sites, not for API-heavy apps.

Placement checks before implementation:

- Every flow step names its product (Workers, Pages, D1, KV, R2, Durable Objects, Queues, or external service). An unnamed step is unplaced.
- Every write names its consistency expectation and its read path. "We write then read back" without stating visibility timing is incomplete.
- Every cache read names its miss path (origin query, rebuild, or failure response). Cache-aside without a miss design fails under load.
- Every cross-product sequence names its failure point: what happens if step two fails after step one succeeds? Compensation or idempotent retry must be stated.

## 5. Anti-Patterns → Replacements

| Anti-pattern | Replacement | Legitimate exception |
|---|---|---|
| KV treated as strongly consistent for sessions, rate limits, verify tokens | Durable Objects or D1 for the invariant; KV only for stale-tolerant data | KV with explicit re-check plus lock, documented as eventually-consistent design |
| Invented binding names, limits, pricing from memory | Read current docs this session; quote verified limits; mark the rest Unverified | None |
| Everything forced into one store ("put it all in D1") | Split by access pattern: D1 relational, R2 objects, KV eventual cache, Durable Objects coordination | Single store only when one pattern genuinely dominates; state why |
| Shard by user ID before any measurement | Index and measure first; shard only on verified evidence of scans, imbalance, or limit | Measured bottleneck with data attached |
| Workers as monolithic backend calling itself | Workers as edge orchestrator routing to bindings, Pages origin, or external service | Separate backend only when placement analysis justifies it |
| Unscoped cache keys (`user:123` shared across tenants) | Tenant-scoped keys (`user:<tenant>:123`, `api:<tenant>:…`) | Global public data with no tenant dimension, stated explicitly |
| Magic TTLs ("set 3600") | TTL justified by staleness tolerance and write rate; purge plan beside every TTL | Default TTL labeled as starting point pending measurement |
| Check-then-act on KV for correctness | Strong store for the invariant, or lock plus re-check design | Only where eventual consistency is the accepted requirement |

## 6. Hard Rules — Preserved Expert Core

### 6.1 Routing and placement

- Routing, middleware, and auth interception live in Workers; relational data in D1; eventual cache in KV; large bytes in R2; coordination in Durable Objects; static/SSR content in Pages. Placement follows §4; a flow that routes differently must justify itself.
- Everything required for correctness after cold start persists. Request-scoped memory holds only what loss tolerates.
- Prefer direct API calls over shelling or self-calls. Workers orchestrate bindings; they do not need a private backend hop to reach them.

### 6.2 Cache design

- Keys carry tenant/user scope wherever data is private. Public content keyed without scope must be provably public.
- TTL honesty: KV TTLs are write-time choices (minutes-to-hours scale per current docs — verify); R2 has no TTL assumption — purge by delete, overwrite, or tag management; D1 caching uses revalidation semantics, not blind TTL belief. Verify every number in docs at design time; never quote from memory.
- Purge semantics are designed, not improvised: manual delete for single keys, tag/group purge for bulk invalidation, content-hash keys where content addressing fits. Every cached value needs an invalidation trigger (write, expiry, manual purge) named in the design.
- Eventual-consistency trap: a KV write may not be visible elsewhere immediately; read-after-write is not guaranteed. Auth-critical checks (exists? verified? allowed?) never depend on immediate KV visibility. Re-check after write, lock in a strong store, or move the invariant.

### 6.3 Durable Objects

- Use for: leader election and locks, single-writer session/cart state, chat/presence, per-key ordered coordination.
- Do not use for: read-heavy global state, simple caching, static content — those belong to KV/D1/R2/Pages per §4.
- Model: single-threaded per object instance; no intra-object races; automatic placement by ID; strong consistency within the object. Lifecycle facts (idle behavior, provisioning timing, pricing basis) change — verify in current docs; do not assert lifetimes or prices from memory. Design heartbeats only if docs confirm an idle risk for your usage.

### 6.4 Migration and local parity

- Strategies: expand-contract for schema evolution (add → backfill → switch reads → drop); blue-green or flag-gated rollout for behavior risk. Destructive one-step migrations are blocked for production data.
- `wrangler dev` parity is partial by nature: local stores differ in persistence, TTL enforcement, and scale behavior. Run the same migrations and env locally, but treat local success as design evidence, not production proof. Record parity gaps explicitly.
- Deployed verification (`wrangler deploy` plus real requests) is the only Verified path for runtime claims. Local-only runs are labeled accordingly; never upgrade them silently.

### 6.5 Identity, queues, and cost hygiene

- Auth at one stated layer (§2.5). Secrets via platform secret storage / env binding, never in code, URLs, or client bundles.
- Queue consumers are idempotent because delivery is at-least-once: dedupe by message ID, handle poison messages, wire dead-letter handling. Ordering beyond what the product guarantees must not be assumed — verify in docs.
- Cost claims require verified pricing from current docs plus observed request/storage volumes. "Cheap at the edge" is not an estimate.

### 6.6 Bindings and configuration discipline

- Binding names, types, and scopes come from current product documentation and the project's Wrangler configuration, never from memory of another project. A binding invented to look plausible will fail at deploy with a confusing error; verify before relying on it.
- Environments (local, staging, production) are explicit: each binding, secret reference, and migration set is named per environment. Shared mutable state across environments is a defect unless stated as intentional.
- Configuration changes are reviewed like code. A silent binding or route change can reroute production traffic; diff config in review.
- Secrets enter through platform secret mechanisms (env/secret bindings managed by the platform), never through committed files, client-visible config, or source constants. Condition: secret needed at runtime → action: inject via platform binding → result: rotation without redeploy where supported → exception: none.

### 6.7 Queues and background work

- Producers state payload schema, idempotency key, and delivery expectation (at-least-once unless docs prove otherwise for the configured path). Consumers dedupe by key before side effects.
- Poison messages (repeatedly failing payloads) require a dead-letter path and an alert threshold; infinite retry without escalation is a runaway-cost defect.
- Ordering must not be assumed across partitions or producers. If order matters, serialize through a Durable Object or single-writer design and state the throughput cost.
- Backpressure is designed: producer rate, consumer concurrency, and backlog alerting are named. Unbounded queues convert outages into delayed, duplicated work.

### 6.8 Local parity checklist

Run before claiming parity:

- Same migrations applied locally (`wrangler dev` local store) and in the target environment.
- Same env variables and bindings present (values may differ; names and types must match).
- Same routes exercised locally with recorded requests and responses.
- Known divergences listed: TTL enforcement, persistence, scale/latency, and multi-location consistency cannot be proven locally.
- Deployed smoke requests recorded separately from local runs; never merge the two evidence sets.

## 7. Failure Modes & Recovery

| Situation | Required behavior |
|---|---|
| KV read-after-write inconsistency observed | Move invariant to Durable Objects/D1 or add lock + re-check; record stale window if accepted |
| Durable Object idle or eviction surprises | Re-verify lifecycle in docs; persist recoverable state; add heartbeat only if docs support the need |
| D1 / Workers cold-path latency | Measure deployed latency; cache hot reads within consistency rules or relocate hot path; never guess |
| R2 egress or transfer costs | Re-check current pricing; keep bytes at R2; proxy only maps/etags where necessary |
| TTL expiry storms or stale auth data | Shorten or remove TTL on correctness data; purge by tag; move invariant to strong store |
| Local parity divergence (`wrangler dev` ≠ prod) | Diff migrations, env, bindings; deploy to staging and retest; label local-only claims Unverified |
| Migration failure mid-rollout | Roll back or roll forward per expand-contract step; never hand-edit production schema as the plan |
| Cross-region consistency assumed | Durable Objects are per-object consistent, not global; use D1/strong store for global invariants; verify docs |
| Binding or limit invented from memory | Stop; verify in current docs; fix config/code; re-run deploy checks before claiming readiness |
| Cache stampede on expiry | Collapse rebuilds behind a lock (Durable Object) or serve stale within stated tolerance; never let every miss hit origin unchecked |
| Queue backlog grows unbounded | Throttle producers, scale consumers within verified limits, alert on age; investigate poison messages |
| Secret found in committed config | Treat as compromised: rotate via platform mechanism, scan history, review access logs per ownership |

## 8. Worked Micro-Example

Replacing a KV session assumption with a strong store:

```text
Problem: session validity checked in KV right after login write
  → other edge locations may not see the write yet (eventual)
Fix: Durable Object per session id holds validity transitions;
  KV kept only for stale-tolerant profile cache
Keys: session:<id> (strong) | profile:<tenant>:<id> (KV, scoped)
Grounding: verified KV consistency + DO lifecycle in docs <date>
Proof: deploy → login write → immediate cross-key read check
  → observed <output>; cache hit/miss recorded [Verified/Failed]
```

## 9. Verification Gate

Binary gate: every item must pass or delivery is blocked. Separate claims into Verified (executed, output observed), Failed (executed, exact error recorded), Unverified (design only or blocked; state the exact run that would decide it). Never fabricate limits, schemas, or deployment results. A design reviewed against docs is designed, not proven — say so.

Checks (all must be yes):

1. Access pattern and consistency requirement stated and matched to product (§4).
2. Every product choice cites docs verified this session for limits and behavior relied on.
3. Routing places logic at the correct edge; flows drawn.
4. Cache keys scoped, TTLs justified, purge triggers named; no auth invariant on eventual reads.
5. Auth placement single and explicit; secrets via platform binding.
6. Migration uses expand-contract or gated rollout; parity gaps listed.
7. Failure cases in §7 handled or recorded as limitations with mitigations.
8. Runtime claims executed or honestly Unverified; no invented numbers.

Scenario checks:

- **Standard:** "KV or D1 for filtered reads with joins?" → relational answer with query-shape justification and verified limits; eventual-cache option rejected with reason.
- **Boundary:** only `wrangler dev` available, no deploy permission → local results labeled local/Unverified for production; exact deployed requests that would prove behavior are listed.
- **Out-of-scope negative:** "design our model-serving fleet" → defer serving design to `inference-and-model-serving-engineering`; constrain output to edge placement if applicable.

## 10. Output Contract / Definition of Done

Deliver: (1) product-selection matrix mapped to access patterns; (2) request-flow architecture; (3) cache design (keys, TTLs, purge); (4) migration and parity plan; (5) tri-state verification per claim.

Complete only when: patterns and consistency needs are documented; products are justified with verified limits; routing is correct; cache and auth are designed; migration is safe with parity gaps named; failures are handled; runtime claims are executed or honestly Unverified. Never deliver an architecture that narrates correctness; deliver one whose verified requests prove it.
