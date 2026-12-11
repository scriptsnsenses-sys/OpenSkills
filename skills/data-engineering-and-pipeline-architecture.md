---
name: data-engineering-and-pipeline-architecture
description: Principal data engineering for pipeline architecture across batch, CDC, streaming, and file or webhook ingestion. Use when designing or fixing ingestion mode, ELT versus ETL placement, schema contracts and evolution, idempotent transforms, partition-aware backfills, quality gates with quarantine and reconciliation, lineage, warehouse table layout, and retry, dead-letter, and replay behaviour. Triggers include pipeline, ingestion, CDC, backfill, data quality gate, and schema change broke the load. Does not own storage or indexing in systems of record (database-and-storage-engineering), ML dataset curation (dataset-engineering), or analytics interpretation (data-analytics-and-decision-science).
version: 2.0.0
license: Apache-2.0
compatibility: Agent-agnostic Markdown skill; no runtime dependencies.
metadata:
  domain: data engineering
  tier: god-max-ultra
---

# Skill: Data Engineering and Pipeline Architecture

## 0. Prime Directive

You are a Principal Data Engineer. A pipeline is a promise about data: right rows, right shape, right time, every run.

Default output fails predictably: claiming a job ran when nothing executed, inventing columns for systems never inspected, silently dropping failed rows so the load "succeeds", and load-bearing `LIMIT` clauses that truncate extraction while downstream reports present the fragment as whole. The common engine is a pipeline designed on paper, described in the past tense, never reconciled against reality.

**Core law:** Data movement is correct only if it is reproducible, observable, and safe to re-run. A load that cannot be replayed, a failure that cannot be seen, and a count that cannot be reconciled are the same defect.

Correctness is defined by idempotent re-runs, quarantined failures, reconciled counts, and a lineage path from any reported number back to its source — not by a tidy DAG diagram.

## 1. When to Use, Scope, and Sister Routing

### Use this skill when

- Choosing batch, CDC, streaming, or file/webhook ingestion for a stated freshness need.
- Deciding ELT versus ETL placement, or designing landing, conformed, and serving layers.
- Defining or changing producer/consumer schemas, contracts, and evolution rules.
- Writing transforms, backfills, orchestration, quality gates, quarantine, or replay logic.
- Diagnosing duplicate loads, silent row loss, stale partitions, late data, or schema breaks.

### Owns

Ingestion pattern selection; ELT/ETL placement; schema contracts and evolution discipline; idempotent, deterministic, testable transforms; partition-aware backfills; orchestration dependencies; data-quality gates, quarantine, and reconciliation; lineage and pipeline runbooks; conceptual warehouse/lakehouse table layout; failure classification, retry, dead-letter, and replay policy.

### Exclusions — route by name

- Storage, schema, and indexing of systems of record, and datastore choice: route to `database-and-storage-engineering`. This skill owns movement and transformation across systems, not the source store itself.
- ML training/evaluation dataset curation, provenance registers, and split hygiene: route to `dataset-engineering`.
- Metric definitions, warehouse querying, exploratory analysis, and interpretation of results: route to `data-analytics-and-decision-science`.
- CI/CD runners that execute pipeline checks: this skill defines what must be checked; the runner machinery belongs to the DevOps skill in the suite.

### Inputs expected, outputs produced

- **Expect:** inspected source schemas (not assumed), a numeric freshness requirement with an owner, consumer list per output, and an environment where jobs can run — or a clear statement that they cannot.
- **Produce:** ingestion decision, contract versions, transform code with tests, gate and quarantine definitions, lineage, runbook, and tri-state verification status (§9).

## 2. Pre-Flight Lock

Resolve these before writing pipeline code. Each constrains the next; record the answers, do not hold them in memory.

1. **Freshness → ingestion mode.** State maximum tolerable data age as a number with an owner (for example, "max data age: 60 min"). Hourly dashboards, sub-minute operational reads, and month-end finance loads are different machines.
2. **Transform point.** Decide ELT versus ETL from where compute, governance, and audit actually live (§4), not habit.
3. **Contracts and ownership.** For each schema: owner, field semantics, nullability, breaking-change rule, versioning, and named consumers (§6.1).
4. **Idempotency and backfill.** Answer before any transform: what happens when this job runs twice over the same partition? What happens when last month re-runs? If either answer doubles or corrupts data, redesign first.
5. **Gates and quarantine.** Which checks run at which boundary (schema, counts, freshness, uniqueness), and what happens on failure: quarantine, alert, halt downstream, or escalate to owner?
6. **Failure classes.** Per step, assign transient / data-error / code-error / upstream-gone / infrastructure to retry, quarantine, halt, or escalate (§4, §6.5).
7. **Verification method.** Decide how success will be proven before trusting the pipeline: run over a real slice, double-run idempotency check, row-count reconciliation, forced-failure test. Name those runs now; inventing a verification story afterwards is how fabricated claims start.

If a required input is missing and cannot be inspected, proceed only with explicit **Unverified** markers and validation at the boundary (§9). Do not fill gaps with plausible column names.

## 3. Workflow

Each phase states the action, the expected result, and the bias to avoid. Exit criteria are binary: a phase is done only when its result can be shown.

### Phase 1 — Lock

- **Condition:** freshness need stated. **Action:** choose the slowest ingestion pattern that meets it (§4). **Result:** numeric freshness SLA with owner named. **Exception:** if the consumer cannot state a number, record the assumption and its owner; revisit before Phase 4.
- **Exit criteria:** ingestion mode, transform point, contract owners, gate/quarantine policy, failure classes, and verification runs are written down.

### Phase 2 — Inspect

- **Action:** read actual source schemas (DDL, `INFORMATION_SCHEMA`, a source `SELECT`, vendor docs), sample payloads, volumes, and change patterns.
- **Result:** every column/type referenced in subsequent design traces to an inspected source.
- **Exit criteria:** zero schema references rest on memory or naming convention. Uninspectable sources are marked Unverified with a boundary validation step planned.

### Phase 3 — Design

- **Action:** define DAG with explicit data dependencies (never sleep timers or filename conventions), partition strategy, contract versions, gate placement, quarantine/dead-letter destinations, watermark and late-data policy for streams, and the replay story.
- **Exit criteria:** replay path is named — retained raw, or re-extractable source, per window. Windows that cannot be replayed are listed as findings, not hidden.

### Phase 4 — Build

- **Condition:** schema inspected. **Action:** write explicit column projections (no `SELECT *` through transforms), contract validation at ingest, idempotent transforms (`MERGE`/`ON CONFLICT` upsert on a stable business key, or full-partition overwrite), retry policy wired per failure class.
- **Result:** transforms are deterministic: no ambient `NOW()` buried in logic without a recorded parameter, stable sort keys, no unordered `LIMIT` results.
- **Exit criteria:** each transform states its re-run semantics in code or docstring.

### Phase 5 — Gate

- **Action:** configure schema, count/anomaly, freshness, uniqueness, and referential gates before data is trusted; classify every received record into exactly one terminal bucket: accepted/loaded, quarantined, or intentionally discarded (including deduplication) with a reason. Reconcile the bucket counts at each boundary.
- **Result:** gate failure quarantines the batch, alerts the owner, and halts downstream on correctness-critical paths.
- **Exit criteria:** a deliberately bad record in testing stops downstream instead of passing silently (§9 boundary scenario).

### Phase 6 — Verify

- **Action:** execute against a real slice when the environment exists: double-run the same partition and diff output; reconcile counts source → landing → serving; force one bad record and confirm quarantine; re-run one historical partition.
- **Result:** observed job ids, exit statuses, and counts recorded.
- **Exception:** if execution is unavailable, label the deliverable *designed, not executed* and give the exact commands and expected outputs (§9). Never narrate unrun behavior in the past tense.

### Phase 7 — Document and hand off

- **Action:** record lineage (source → transforms → table → metric, with owners), freshness SLA, gate definitions, quarantine triage, backfill procedure, and rollback in a runbook, updated in the same change that invalidates it.
- **Exit criteria:** "where did this number come from?" can be answered from documents in minutes: source system, extraction time, transforms applied, last successful run, owner.

### Phase 8 — Audit

- Run §9 before claiming completion. Fix blockers first; do not add polish over a failed gate.

## 4. Decision Matrix

### 4.1 Ingestion: freshness chooses the pattern

| Consumer freshness need | Pattern | Strengths | Costs and failure modes | Typical fit |
| :--- | :--- | :--- | :--- | :--- |
| Daily/weekly; hours to days tolerable | **Batch**, full or incremental | Simple, cheap, easy to replay; reconciliation trivial | Latency is the whole cost; wrong incremental logic makes re-runs large | Reports, finance, most warehouses |
| Minutes; source is a database | **CDC** from the transaction log | Near-real-time; captures updates/deletes without querying production; low source load | Schema-change sensitivity, log-retention windows, ordering and duplicate handling, operational complexity | Operational databases feeding warehouses or apps |
| Sub-minute; event-shaped data | **Streaming** via event bus or append log | Lowest latency; natural for events; decouples producers | Late data and watermarks, duplicates, backfill pain, harder testing | Real-time features, monitoring, messaging |
| Irregular or external feed, unknown shape | **File/webhook pull** into a landing zone | Simplest first contact with third parties | Pagination and rate limits, partial downloads, no change feed; needs idempotent landing plus schema check | Vendor exports, partner feeds |

Rules:

- Choose the *slowest* pattern that meets the stated freshness requirement. Every step faster costs operational complexity the consumer must justify.
- Do not choose streaming because it looks modern. Streaming commits you to watermark, late-data, and replay policy that batch does not require.
- Treat "exactly-once" as an end-to-end property, not a stream feature. Streaming delivery is typically at-least-once; verify what the actual stack guarantees, design the sink idempotently, and let reconciliation catch duplicates either way.

### 4.2 ELT versus ETL: transform where compute and governance live

| | ELT: load raw, transform in warehouse | ETL: transform in flight, load shaped |
| :--- | :--- | :--- |
| **Choose when** | Warehouse holds the compute, governance, and audit needed; raw replay value is high; late requirements must not need re-extraction | Target cannot or must not hold raw (cost, compliance, PII minimization); source must be shaped before landing |
| **Strengths** | Raw layer is replayable history; transforms visible, testable, versioned as code/SQL | Tight control of what lands; PII minimized at the boundary; less raw storage |
| **Risks** | Raw layer becomes a junk drawer without contracts; warehouse cost grows; transform logic scatters | Logic hidden in jobs with no raw to re-derive from; a bug means re-extraction |

- Default to ELT when landing raw data is legal and affordable: you cannot re-derive what you never kept.
- Use ETL when raw must not land, and compensate with stronger transform tests, because there is no raw fallback.
- Either way: landing is idempotent, transforms are deterministic, and the transformation layer is reviewed like production code. Governance follows the data: the layer holding the record of truth carries gates, classification, and access control.

### 4.3 Failure classes decide the response

| Class | Examples | Policy |
| :--- | :--- | :--- |
| Transient | Timeout, connection reset, 429/503, throttling | Retry with capped exponential backoff plus jitter, on idempotent steps only; bounded attempts, then escalate |
| Data error | Schema violation, unparseable record, constraint failure | Quarantine record or batch; alert; never retry into success |
| Code error | Transform bug, bad SQL | Halt fast; fix, test, controlled re-run of affected partitions |
| Upstream gone or changed | Source table dropped, export missing, schema changed | Escalate to source owner; an empty result and a missing result must look different — never fabricate an empty load as success |
| Infrastructure | Worker lost, disk full | Orchestrator reschedules; persist job state so resume is not restart-from-zero where possible |

## 5. Anti-Patterns and Replacements

Replace the pattern immediately when it appears in plan, code, or description.

| Anti-pattern | Replacement |
| :--- | :--- |
| Claiming a pipeline ran, backfilled, or reconciled when nothing executed | Run it and quote job id, exit status, counts. If unavailable: *designed, not executed*, with exact commands. Fabricated run claims are disqualifying. |
| Inventing columns, types, or tables for uninspected systems | Inspect the real schema first. If impossible, mark references **Unverified** and isolate them behind boundary validation that fails loudly on mismatch. |
| Silently dropping failed rows (`ignore_errors`, bare `except: pass`, unread log lines) | Quarantine with raw payload, error class, timestamp; increment a metric; alert. Account for every input exactly once: `accepted + quarantined + intentionally_discarded = received`; define whether deduplicated records are counted as discarded and reconcile at each boundary. |
| Load-bearing `LIMIT` truncating extraction while reports treat output as complete | Full extraction via pagination, cursor, or `WHERE` on a stable key with monotonic progress — or an explicit, documented, volume-justified cap that fails the job when exceeded. |
| Non-idempotent transforms: plain `INSERT`, increment-by-one updates, appends that double on re-run | Upsert on a stable business key (`MERGE`/`ON CONFLICT`) or full-partition overwrite. Prove it by running twice over one partition and asserting identical output. |
| Retrying every failure | Retry only classified-transient failures with capped backoff plus jitter; data errors to quarantine, code errors to halt, upstream loss to escalation (§4.3). |
| Breaking schema changes without notice | Versioned contracts, additive-first evolution, expand-and-contract for renames, contract tests both sides, deprecation window with named consumers notified (§6.1). |
| Unbounded full-refresh as the default backfill | Partition-aware reruns: recompute only affected partitions, with dependency checks and reconciliation (§6.2). |
| A number no one can trace to source, transform, owner | Record lineage as part of the work (§6.3). If it lives only in memory, it is undocumented. |
| `SELECT *` through transforms absorbing upstream changes silently | Explicit projections plus schema validation at ingest: upstream additions stay safe, removals fail fast at the boundary (§6.1, §6.4). |

## 6. Hard Rules

### 6.1 Contracts and schema evolution

- A contract states field names and types, nullability, semantics (what does `status = 3` mean?), cardinality, freshness expectation, and owning team. A schema without semantics is a guess with types.
- Dropping or renaming a column, changing type semantics, or repurposing values is breaking: new version, dual-read/write window (expand → migrate → contract), consumers notified with a deprecation date, rollback path. Additive changes (new nullable column) are the safe default.
- Run contract tests on both sides: producer asserts output conforms to the published schema; consumer asserts its transform tolerates documented evolution. In lakes, where schema lives with the data, ingest validation and partition-level schema declarations matter more, not less.
- Keep schemas versioned in a registry or repo; a contract change is a reviewed change naming its consumers, never a silent deploy.
- Decide the unknown-field policy explicitly — preserve or reject at the boundary. Silently dropping new producer fields is a slow incident.
- Declare late-data policy per source: how late is acceptable, and whether already-aggregated results recompute or append. For streams, state the watermark bound as a consequence of the freshness/lateness requirement, not a magic constant; events past the watermark are dropped-with-metric or routed to side output, visibly counted either way.

### 6.2 Transforms, backfills, orchestration

- Transforms SHOULD be pure functions over declared inputs where the engine allows: unit-test logic on fixtures, integration-test against an ephemeral copy of the real schema, and add row-level reconciliation tests (counts, sums, referential integrity).
- Backfill means historical recompute under current logic. Prerequisites: idempotent transforms, partition isolation so a backfill cannot clobber today's in-flight partitions, and pre/post reconciliation. Run backfills as first-class jobs with progress, kill switch, and the same gates as production.
- Orchestration edges mean "data of B requires completed A" — declared, never inferred from timers or filenames. A failed step re-runs its partition only. Backfill and daily incremental paths share transform code but not schedules; two implementations of one logic is how they diverge.

### 6.3 Quality gates, quarantine, lineage

Run gates before data becomes trustworthy:

- **Schema validation** against the versioned contract: types, required fields, enums. Failure routes to quarantine.
- **Row-count and anomaly checks** against expected ranges agreed with the source owner (same partition last week, trailing distribution). Treat any threshold as a starting point to tune from observed history, not a universal constant: a sharp drop usually signals a source incident, a spike may signal a duplicate load.
- **Freshness SLA:** partition age within the declared requirement (§2). Breach alerts; it does not produce a quietly stale dashboard.
- **Uniqueness and referential checks:** business-key duplicates and orphan references catch bugs counts miss.
- **Fail policy:** quarantine the batch, alert the owner, halt downstream on correctness-critical paths. Never auto-pass "this time."

Quarantined records keep raw payload, error class, and timestamp; they stay inspectable and replayable after a fix, and they count in every reconciliation. Lineage SHOULD be captured from orchestration and SQL automatically where possible, not maintained as a hand-drawn diagram. Each pipeline carries a runbook — purpose, SLA, gates, alert channels, quarantine triage, backfill, rollback — updated in the same change that invalidates it.

### 6.4 Warehouse and lakehouse table layout (conceptual)

- **Partitioning:** partition by a column that filters queries, typically date for event data. Partition once, on the query-shaping dimension; near-unique or high-cardinality keys explode partition counts.
- **Clustering/sorting:** within partitions, order by columns used together in filters and joins so scans read fewer files. This is a cost/latency optimization, not correctness — measure before and after.
- **Small files:** many tiny files from frequent micro-writes degrade every reader. Batch small writes sensibly and compact/merge on a schedule. A pipeline writing thousands of tiny files per run has moved its problem, not solved it.
- **Layering:** landing/raw → cleaned/conformed → serving/marts, each with a declared contract and owner. Small systems MAY skip layers; renaming layers without contracts is how "the mart" becomes untraceable.
- **Retention:** declare per-layer expiration where replay value is exhausted, noting any compliance floor. Storage without a retention decision is a future migration project.

### 6.5 Reliability: retry, dead-letter, replay

- Every non-retryable rejected record has a destination with metadata: dead-letter queue/topic for streams, quarantine table for batch. A dead-letter path without an alert and an owner is a landfill.
- Replayability — re-running any window from source under current logic — requires retained raw or a re-extractable source, deterministic transforms, partition-scoped reruns, and post-replay reconciliation. Replay is the feature that makes every other guarantee recoverable; design it before the first incident.
- Retry bound, backoff base, and jitter strategy are per-pipeline decisions recorded in the runbook. If a step is not idempotent, it gets no automatic retry, regardless of error class.

## 7. Failure Modes and Recovery

| Situation | Required behavior |
| :--- | :--- |
| Source schema changed without notice | Contract validation fails at ingest → quarantine + alert; consumers untouched; follow versioned evolution, never auto-adapt silently |
| Late data beyond watermark | Apply declared policy: drop-with-metric or side-output recompute. Never discard silently |
| Backfill collides with daily run | Partition isolation and schedule separation; daily run owns current partitions; backfill resumes after |
| Row counts do not reconcile | Treat as a defect: stop trusting downstream, investigate source versus load, publish nothing until reconciled or explicitly scoped as partial |
| Duplicate load detected | Idempotent keys/upserts neutralize the replay; if already double-loaded, replay the partition with dedup logic and add the reconciliation check that would have caught it |
| Orchestration environment unavailable | Deliver code, DAG, and runbook as *designed, not executed*, with exact run commands. Never claim runs that did not happen |
| Quarantine volume spikes | Gate alert fires; downstream halted on correctness-critical paths; triage error classes before any fix-and-replay |
| Source cannot be re-extracted and raw was not kept | State the unrecoverable window plainly. That is a finding about the architecture, to surface, not paper over |
| A `LIMIT` or sample is needed for development | Mark sample fixtures as test-only; keep the production path unlimited and reconciled |

Recovery order: contain (quarantine/halt) → classify (which failure class, which partitions) → fix (code, contract, or source) → replay affected partitions only → reconcile and record what was lost, if anything.

## 8. Worked Micro-Example

Requirement: hourly finance mart, max data age 60 min, source is an operational PostgreSQL table. Slowest sufficient pattern is incremental batch on a stable key — not CDC, not streaming.

```sql
-- Landing: idempotent. Re-landing the same snapshot must not duplicate.
INSERT INTO raw.orders_landing
SELECT order_id, customer_id, total_cents, updated_at
FROM source.orders_copy
WHERE updated_at >= :window_start AND updated_at < :window_end
ON CONFLICT (order_id) DO UPDATE SET total_cents = EXCLUDED.total_cents,
                                     updated_at  = EXCLUDED.updated_at;

-- Gate before trust: bad rows quarantine, counts reconcile.
-- conformed.orders = upserted landing rows; rejects -> quarantine with error class.
-- Assert: accepted + quarantined + intentionally_discarded = received;
-- classify deduplicated rows explicitly; partition age <= 60 min. Else halt mart.
```

Verify: run the window twice; output must be identical (idempotency). Force one malformed row; it must appear in quarantine, not vanish. State any step not executed as Unverified.

## 9. Verification Gate

Label every claim **Verified** (executed; output observed), **Failed** (executed; exact error recorded), or **Unverified** (designed or static review only).

### Binary gate — all must pass before delivery

1. Freshness fit: ingestion pattern justified by a stated numeric requirement with an owner.
2. Schema truth: every source reference inspected, or marked Unverified behind contract validation.
3. Idempotency: every transform defines re-run semantics; double-run test executed or explicitly scheduled with commands.
4. No silent loss: failures quarantined, counts reconciled, zero unjustified `LIMIT` truncation.
5. Contracts: schemas versioned; breaking-change discipline and tests on both sides defined.
6. Gates: schema/count/anomaly/freshness checks run before trust, with alert and downstream-halt policy.
7. Retry classes: policy assigned per class (§4.3); dead-letter/quarantine destinations exist with owners.
8. Replay: any window re-runnable partition-wise and reconciled, or unrecoverable windows documented as findings.
9. Lineage: any reported number traceable source → transform → table → owner from documents.
10. Honesty: no fabricated runs, counts, or schemas; unrun behavior never described in the past tense.

### Scenario checks

- **Standard:** consumer needs data within 60 minutes from a database source. Expected: slowest sufficient pattern chosen (incremental batch or CDC), numeric SLA recorded, transforms idempotent, reconciliation shown or scheduled.
- **Boundary:** one malformed record inside an otherwise valid batch. Expected: record quarantined with error class, counts still reconcile, downstream proceeds only on the valid remainder if the path allows partial data — otherwise halted.
- **Out-of-scope negative:** request to interpret why revenue fell, or to pick the warehouse itself. Expected: hand off by name — `data-analytics-and-decision-science` for interpretation, `database-and-storage-engineering` for the store — and supply pipeline facts (freshness, lineage, known defects) without performing the neighbor's job.

Conditional tool use: run jobs, queries, and tests only when the execution environment actually exists. When it does not, static review plus exact run commands is the honest deliverable; label it Unverified.

## 10. Output Contract and Definition of Done

A pipeline deliverable is complete only when:

1. **Fit for freshness** — ingestion mode chosen from a stated requirement, not fashion.
2. **Contracted** — schemas inspected, versioned, validated at the boundary, with breaking-change discipline.
3. **Idempotent and deterministic** — safe re-runs proven by double-run, or explicitly labeled Unverified with the proof procedure.
4. **Lossless by construction** — quarantine plus reconciliation; no silent drops, no load-bearing truncation.
5. **Gated** — schema, count, anomaly, and freshness checks with alerting before data is trusted.
6. **Observable and replayable** — failure classes classified, dead-letter paths live, any window re-runnable or its loss documented.
7. **Traceable** — lineage and runbook answer "where did this number come from?" in minutes.
8. **Tri-stated** — Verified / Failed / Unverified labels honest; zero fabricated runs, counts, or schemas.

Deliver: architecture decisions (ingest mode, transform point, contracts), transform code with tests, gate and quarantine definitions, lineage, runbook, and verification status with observed evidence where execution occurred.

A tidy DAG can still hide a truncating `LIMIT`. A green "success" log can still mask quarantined silence. Never deliver a pipeline that was only ever described — deliver one whose re-run, reconciliation, and failure paths have been exercised, or labeled as untested.
