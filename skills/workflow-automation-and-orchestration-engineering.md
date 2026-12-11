---
name: workflow-automation-and-orchestration-engineering
description: "Designs and fixes durable scheduled, event-driven, and orchestrated workflows with honest run evidence. Use when building or debugging cron jobs, pipelines, DAGs, fan-out/fan-in, retries, webhooks, queues, or automations; triggers include 'automate this', 'schedule this job', 'workflow never runs', 'pipeline failed but reported success', 'jobs overlap', 'retry this step'. Owns trigger selection, topology, durable step state, retry classes, scheduling correctness, backpressure, and run observability; routes agent-loop decisions to ai-agent-engineering, infrastructure provisioning to devops-and-cicd-engineering, and external-system contracts to api-and-integration-engineering."
version: 2.0.0
license: Apache-2.0
compatibility: Agent-agnostic Markdown skill; no runtime dependencies.
metadata:
  domain: workflow-orchestration
  tier: god-max-ultra
---

# Workflow Automation & Orchestration Engineering

## 0. Prime Directive

Default LLM-built workflows fail predictably: a cron expression written but never registered, so nothing fires while the author reports it "running"; invented config keys (`max_retries_on_failure`, `overlap_policy: wait`, `retry_mode: exponential`) for schedulers never inspected; `catch (e) { /* ignore */ }` followed by `status = "success"`, recording failed runs as green; retries hammering a permanently failing dependency; unbounded fan-out of thousands of calls; a crashed step re-executing and double-charging a customer for lack of an idempotency key; a DST transition silently skipping or duplicating the 02:00 job; and a final report claiming "the pipeline ran" when no trigger ever fired.

**A workflow is a durable state machine with an evidence trail, not a script that hopes to finish.**

**Core law:** A workflow is correct only when its terminal state is derived from observed step outcomes — never from the author's intention, never from a swallowed exception, never from a scheduler that was never configured.

## 1. When to Use / Scope & Exclusions

**Use when:** designing or fixing a scheduled, event-driven, manual, or dependency-driven pipeline; choosing topology, joins, or compensation; setting retry, overlap, missed-run, or backpressure policy; debugging a workflow that never fires, overlaps, double-executes, or reports false success.

**Owns:** trigger/execution-model selection; orchestration structure (sequential, parallel, fan-out/fan-in, DAGs, compensation); durable execution and step state; retry policy per error class; scheduling correctness (timezones, DST, missed runs, overlap); backpressure on fan-out; run observability and replay.

**Exclusions — route to sisters:**
- In-session agent control loop that *decides* steps → `ai-agent-engineering`. This skill governs scheduled/event-driven pipelines and their engines, not agent reasoning within a session.
- Scheduler/queue/broker deployment and host/CI infrastructure → `devops-and-cicd-engineering`. This skill defines the required policies; that skill provisions the machinery.
- External-system contracts, auth mechanics, and retry semantics inside a single API client → `api-and-integration-engineering`. This skill specifies what each step must signal (done, idempotent, classified error); the caller owns the client that produces it.

**Expects:** a definition of done per step; the real scheduler/engine and its documented configuration surface; dependencies with known failure modes; an environment where a run can actually execute and be observed.

**Produces:** a trigger-model decision; an orchestration spec (steps, edges, compensation, retry classes); persisted run state with step-level statuses; scheduling policies; run evidence (IDs, logs, terminal status); honest verification status.

## 2. Pre-Flight Lock

Never write a workflow before silently resolving seven binding decisions. Each constrains the next.

1. **What signals completion?** Name the actual signal: cron tick, webhook/event, manual invocation, upstream artifact, or data condition. If "done" cannot be stated for the trigger, there is no workflow yet, only a script with a schedule attached.
2. **Engine & config surface:** identify the real execution environment (cron/systemd timer, job queue, CI pipeline, workflow engine, in-process scheduler) and read its actual configuration keys before writing config. Never invent keys from memory.
3. **Step topology:** sequential, parallel, fan-out/fan-in, or DAG, plus where the fan-out bound sits. Draw the graph; name the join semantics (all-of, any-of, quorum).
4. **State ownership & durability:** for every piece of state (run ID, step outputs, cursors, attempt counts) decide persisted vs. re-derivable vs. ephemeral. Anything required for correctness after a restart MUST be persisted before the step's side effect commits.
5. **Side-effect classification per step:** `pure` / `idempotent-write` / `non-idempotent-write` / `irreversible`. This determines retry safety, compensation requirements, and approval-gate placement.
6. **Failure & retry model:** classify each step's failures (transient / permanent / poison / auth) and the retry policy per class, plus the dead-letter path and escalation owner.
7. **Verification method:** decide before building how a run will be proven: which command lists which run, which status field is authoritative, and how a failure is forced in test to confirm the failure path records failure.

## 3. Workflow

**Phase 1 — Classify & lock.** Confirm workload class (scheduled / event-driven / manual / dependency-driven / hybrid); complete the §2 lock including the exact completion signal.
Exit: completion signal and engine named.
**Phase 2 — Ground.** Inspect the actual engine: read its docs/`--help`/config schema for schedule, overlap, missed-run, retry, and concurrency options. Record the exact keys to use; if a required policy is missing, plan its in-workflow implementation.
Exit: every config key quoted from the engine's real surface; zero invented keys.
**Phase 3 — Architect.** Draw topology, declare join semantics, mark side-effect classes, design compensation for non-idempotent steps, define the retry-class map and dead-letter path.
Exit: graph validated (no cycle, no unreachable step); joins and failure policies declared.
**Phase 4 — Implement.** Build registered triggers (read back from the engine), durable step state, idempotency keys, per-class retry/backoff, overlap and missed-run policies, bounded fan-out, structured run/step events.
Exit: trigger entry observed in the engine; state persisted before effects.
**Phase 5 — Test.** Execute real runs: happy path (observed terminal `succeeded` with step table); forced failure (observed `failed` with correct error class); restart-resume (kill mid-run; no re-execution of committed steps, no duplicate side effects); duplicate delivery; overlap attempt; missed-fire simulation.
Exit: failure, restart, and duplicate paths observed, not assumed.
**Phase 6 — Adversarial pass.** Remove the scheduler entry and confirm reporting refuses "scheduled"; point config at a nonexistent key and confirm validation catches it; inject a step exception and confirm the run ends `failed`, not `success`.
Exit: each default failure mode produces an honest status.
**Phase 7 — Report & handoff.** Deliver per §10. Hand infrastructure provisioning to `devops-and-cicd-engineering` and any in-session agent-loop integration to `ai-agent-engineering`.
Exit: §9 gate passed or every open item labeled **Unverified** with the exact command that would verify it.

## 4. Decision Matrix

Choose by what actually signals completion, not by habit. Never cron-schedule work whose real trigger is an event; never webhook work that occurs on a fixed cadence.

| Trigger model | When it fits | Completion signal | Correctness risks | Required discipline |
|---|---|---|---|---|
| **Cron / interval** | Work whose *cause* is time: reports, retention, polling sweeps, digests | Tick fires and run reaches terminal success | Timezone/DST skips and duplicates; missed runs while host down; overlap when run outlasts interval | Explicit timezone, missed-run policy, overlap prevention (§6.4); record every scheduled fire, including skipped ones |
| **Event / webhook** | Work caused by an occurrence: deploy finished, file landed, message published, record changed | Event's effects fully processed (all handlers terminal) | Duplicate deliveries; out-of-order events; signature forgery; handler crash losing the event | Idempotency keys, ordering strategy per key, signature verification, durable queue between receive and process |
| **Manual** | Human-initiated: one-off ops, admin actions, approvals | Operator's request reaches a terminal state with reported outcome | Author claims success unobserved; no audit trail; runaway re-runs | Explicit run records, confirmation for irreversible work, same step machinery as automated runs |
| **Dependency-driven** | Work caused by an upstream artifact: build → test → deploy; ingest → transform → publish | Upstream artifact exists and downstream steps consume it to terminal state | Claiming downstream ran when upstream never produced; stale artifact reuse | Verify artifact exists *before* dispatch; key runs on artifact identity (hash/ID), not wall-clock |
| **Data-condition** | Triggered when data crosses a threshold (backlog > N, freshness < X) | Condition cleared or explicitly accepted | Condition never actually evaluated; flapping re-triggers | Evaluate in a real query against real data; debounce/hysteresis; log the observed value that triggered |

**Hybrid rule:** time-based *polling* of an event (cron checking a queue) is legitimate when no push mechanism exists, but the completion signal is still the event and the cron tick is only the poller. Design for that distinction (poll interval, cursor, no duplicate processing).

**Join semantics (declare them; an undeclared join picks a policy implicitly under load, usually the wrong one):**

| Join | Semantics | Typical use | Failure policy options |
|---|---|---|---|
| **all-of** | Every branch must succeed | Deploy to all regions; verify all shards | Fail join on first terminal failure (fail fast) or after all branches report (collect all errors); choose and document one |
| **any-of** | First success wins; cancel the rest | Redundant provider calls, race-for-quorum | Cancel losers explicitly; record which branch won and why |
| **quorum** | k-of-n succeed | Multi-replica writes, consensus-style checks | Define k explicitly; treat the rest as compensated or abandoned |
| **map-reduce** | Aggregate all branch outputs into one | Per-partition transforms | Aggregate must be deterministic given branch outputs |

## 5. Anti-Patterns → Replacements

- **BANNED:** Claiming a workflow "ran" or "is scheduled" without evidence a trigger exists and fired. **REPLACE:** Evidence before claim: the scheduler entry (`crontab -l`, CI trigger config, queue subscription) plus at least one observed run record (run ID, start/end, terminal status). No trigger record → status **Unverified**, never "running."
- **BANNED:** Invented scheduler/engine config keys, CLI flags, or API fields for a tool never inspected. **REPLACE:** Read the engine's actual docs or `--help`/schema first and quote the exact key. If the engine has no missed-run or overlap option, implement the policy in workflow logic (§6.4) instead of writing a key that does nothing.
- **BANNED:** Silent catch-all handlers, `onError: "continue"` with no record, or `status = "success"` after a swallowed failure. **REPLACE:** Every failure path writes a step-level failure record (error class, message, attempt) and drives the run to `failed` or an explicitly chosen degraded terminal state. Success derives only from observed step outcomes.
- **BANNED:** Blind fixed-count retries on every error. **REPLACE:** Retry policy per error class (§6.3): transient → capped exponential backoff with jitter; permanent → no retry, escalate; auth → no retry, surface the credential gap; poison → dead-letter immediately.
- **BANNED:** Re-running a non-idempotent step after crash or retry (at-least-once delivery applied to a charge/email/delete). **REPLACE:** Idempotency key per logical step invocation (run ID + step name + target), enforced at the persistence layer, or an outbox/state-machine committing effect and state atomically. If a step cannot be made idempotent, it requires compensation (§6.1) and an approval gate.
- **BANNED:** Unbounded fan-out (`Promise.all(items.map(...))`, thousands of workers, no cap). **REPLACE:** Bounded concurrency pool on the fan-out node (starting point: 3–10 concurrent for I/O-bound work), queue-depth limits, explicit backpressure (§6.5).
- **BANNED:** State living only in the running process; restart loses progress and forces full re-execution. **REPLACE:** Durable execution (§6.2): persist step state so restart resumes from the last completed step without re-executing committed steps.
- **BANNED:** A DAG with a hidden cycle, unreachable step, or a join that silently drops failed branches. **REPLACE:** Validate before first run (cycle detection, reachability, declared join semantics); failed-branch policy explicit (fail the join, compensate, or quarantine with recorded reason).
- **BANNED:** Retrying a step whose output the next step already consumed. **REPLACE:** Step outputs are immutable records keyed by (run, step, attempt); downstream reads only committed outputs; re-execution produces a new attempt that must pass idempotency before downstream re-reads.
- **BANNED:** Reporting only a run-level boolean ("passed"). **REPLACE:** Step-level status table (run ID, step, attempt, class, duration) so a failure is diagnosable without re-running (§6.6).

## 6. Hard Rules (Preserved Core)

### 6.1 Topology & compensation

- **Sequential** is the default: use when each step's input depends on the previous output or side effects must be ordered (create → configure → notify). Do not parallelize for theater.
- **Parallel branches** only for demonstrated independence. Two steps writing the same record are never parallel-safe, however independent they look.
- **Fan-out / fan-in:** one step spawns N subtasks, a join aggregates. The fan-out node owns the concurrency bound (§6.5), per-item status, partial-failure policy, and the join input.
- **DAG** only when dependencies are genuinely many-to-many (build matrices, multi-target deploys, ETL per partition). Keep nodes coarse: a node is a unit of retry, not a line of code.

**Compensation (sagas for multi-step side effects).** Design the compensating action at design time, alongside the forward step:

```
step: charge_customer(amount)     compensate: refund_customer(charge_id)
step: provision_server(id)        compensate: deprovision_server(id)
step: send_email(...)             compensate: none possible -> non-compensable:
                                  confirmation gate, ordered LAST
```

- Compensation is not rollback: it is a best-effort inverse, run in reverse order of *completed* steps (persisted state, not intent) when a later step terminally fails. It can itself fail; the run then enters `compensating_failed`, a loud human-required state, never `success`.
- Non-compensable steps (email sent, message published) are ordered as late as possible, gated by confirmation; their failure mode is "accept and report," never "pretend it did not happen."
- Compensating actions are themselves idempotent: a crashed compensation must be safely re-runnable.

### 6.2 Durable execution

The engine's job is to make crash-restart boring.

1. **Persist step state before side effects commit:** record `step → running (attempt n)` → execute effect → record `step → succeeded (output ref, duration)`. A crash between effect and success-record is recoverable via idempotency, never by blind re-run.
2. **Survive restarts:** on restart, load the run, find steps stuck in `running` past a staleness threshold, classify them (effect applied? unknown?), and resolve per idempotency. Never assume the effect did not happen because the record says `running`.
3. **Idempotent re-execution:** every retry and resume re-executes a step. Design each step so re-execution converges: natural idempotency (set, upsert, delete-if-exists), an idempotency key at the target system, or a checked precondition that short-circuits completed work.
4. **Attempt counts are data:** persist attempts per step; retries consume the same persisted counter after restart, so a restart cannot reset the retry budget to zero (the infinite-retry loophole).
5. **Terminal states are explicit and few:** `succeeded`, `failed`, `cancelled`, `dead_lettered`, `compensated`, `compensating_failed`, `timed_out`. "Unknown" is resolved to one of these by reconciliation, not left hanging.
6. **Replayability:** given a run ID, reconstruct trigger input, step attempts with inputs/outputs (redacted where sensitive), state transitions with timestamps, and terminal status.

**Persisted record shape** (one row/document per run and per step attempt; engine-native tables where the engine provides them):

```
run:  { run_id, workflow, trigger: {type, ref}, status, started_at, finished_at,
        parent_run_id?, input_ref, terminal_reason? }
step: { run_id, step_name, attempt, status, started_at, finished_at,
        error_class?, error_ref?, output_ref?, idempotency_key }
events: [ run_started | step_attempt_started | step_attempt_failed | retry_scheduled |
          cancellation_requested | compensation_started | schedule_missed | overlap_skipped | run_terminal ]
```

**Step status transitions are a closed state machine** — no other transitions are legal:

```
pending -> running -> succeeded
                   -> failed            (terminal, classified)
                   -> running           (next attempt, only if attempts remain)
pending -> cancelled
running -> cancellation_requested -> cancelled (only after work stops or effects are reconciled)
succeeded -> compensating -> compensated | compensating_failed   (saga path)
```

Cancellation is cooperative, not rollback: propagate the request to child runs and in-flight work, stop scheduling new steps, and wait for each active step to stop or reconcile its external effect. A timeout or worker exit with an unknown effect remains outcome-unknown until reconciled; do not mark it `cancelled` merely because cancellation was requested. Apply compensation only when the workflow's declared policy requires it. `running` steps left by a crash are resolved by reconciliation (idempotency check), never assumed. Success is only ever *derived* from these records, never set by a step's own narrative.

### 6.3 Retry policy per error class

Classification is a property of the *error*, not of the step.

| Error class | Examples | Retry? | Policy | Terminal path |
|---|---|---|---|---|
| **Transient** | Timeout, connection reset, `429`, `502/503/504`, lock contention | Yes | Capped exponential backoff **with full jitter**, capped attempts, honor `Retry-After` | Attempts exhausted → `failed` with class `transient_exhausted` |
| **Permanent** | `400` validation, `404`, schema violation, unresolvable input | No | Fail immediately with the classified reason | `failed`, or quarantine the *input* for repair and continue the batch |
| **Auth / permission** | `401`, expired token, missing scope | No | Stop the affected workstream; surface the exact credential/scope gap | `failed` with remediation; never auto-retry, never fall back to a broader credential |
| **Poison** | Same input fails the same way repeatedly, or fails in a way that corrupts downstream state | No (after detection) | Isolate the input; do not let it block the queue | Dead-letter with full context (input, error, attempts) + alert to an owner |
| **Concurrency / conflict** | Optimistic-lock violation, duplicate key, `409` | Sometimes | Re-read state and re-apply once or twice if the operation is convergent; otherwise escalate | `failed` with `conflict` if it recurs |
| **Unknown / unclassifiable** | Malformed response; connection died mid-response (effect unknown) | Cautiously | Only if the step is idempotent or has a reconciliation check; otherwise mark outcome-unknown and escalate | `failed` with `outcome_unknown`; never guess success |

Reasonable starting point for I/O-bound transient retries (tune to the dependency's documented limits and the workflow's latency budget; not a constant): base ~1s doubling with full jitter to a ~30s cap, 3–5 attempts.

```
delay(attempt) = random(0, min(cap, base * 2^attempt))     # full jitter
# attempts read from persisted state, so restart cannot reset the budget:
#   run restarts -> step "send_invoice" attempt 3 of 5 -> next delay from attempt 3
```

**Dead-letter path:** every poison or exhausted path lands somewhere durable with enough context to replay after a fix (input, step, attempts, error, run ID), owned by a named human. A dead-letter nobody owns is a silent failure with extra steps.

### 6.4 Scheduling correctness

Schedulers fail in specific, boring ways. Handle each explicitly; "prevent overlapping runs" is a requirement, not a nicety.

**Timezones & DST:**
- Declare the timezone explicitly in every schedule. Never rely on the host's local timezone silently; the same config means different instants on different machines.
- DST transitions: a 02:30 daily job where 02:00–03:00 disappears or repeats will skip or double-fire. Decide per job: *skip* (fire once at the next valid instant), *fire once at a fixed offset*, or *fire on both* (rarely correct). Document the choice; test by simulating the transition, not by waiting for it.
- Interval schedules (`every 15m`) drift with run duration unless anchored; decide start-to-start vs. start-next-start, and whether a long run delays or overlaps the next tick.

**Missed-run policy** (hosts sleep, deploys restart, queues stall):

| Policy | Behavior | Fits |
|---|---|---|
| **Skip** | Missed fire dropped; next scheduled tick proceeds | Ephemeral/digest work where staleness is acceptable |
| **Catch-up once** | One catch-up invocation for the most recent missed slot, coalescing the rest | Most operational jobs: one backlog run, not a flood |
| **Catch-up all** | Every missed slot run in order | Only when each slot's output is individually required (billing periods, per-slot reports), and only with a cap |

Whatever the policy, **record that a fire was missed**. A scheduler that silently skips is indistinguishable from one that never ran.

**Overlap prevention:**
- Mutual exclusion per job via a lock in *shared* state (DB row, lease with TTL + heartbeat/expiry, or the engine's actual "skip if running"/"queue" option — verified, never invented). An in-process mutex is not prevention across instances.
- Choose the policy explicitly: `skip` (miss the tick, log it), `queue` (run after, bounded queue), or `replace` (cancel in-flight; cancel-safe jobs only). Never inherit the engine default silently.
- Per-partition runs (per tenant, per shard) exclude *per key*, not globally; otherwise one slow tenant serializes everyone.

**Trigger evidence:** after deploying a schedule, prove it exists (read it back) and prove it fired (one observed run with run ID and trigger source). "I wrote the cron line" is neither.

### 6.5 Backpressure & rate limits on fan-out

Fan-out multiplies load; without bounds it multiplies failures.

1. **Concurrency bound at the fan-out node** — a pool, not all-at-once. Starting points: 3–10 concurrent for I/O-bound subtasks; serialize writes unless the target documents idempotency. Size against the *downstream's* documented limit.
2. **Queue-depth limits:** if the join buffer or pending-task count exceeds a bound, pause the producer rather than growing memory without limit.
3. **Aggregate rate limiting:** token/leaky bucket per downstream dependency; honor `429`/`Retry-After` as a signal to *slow the producer*, not only to retry the consumer.
4. **Shed or degrade explicitly:** define behavior past capacity (drop with a recorded count, sample, defer to next window). Silent drops are data loss with no ledger.
5. **Bounded input materialization:** paginate or stream large inputs; never materialize a million-item array to map over. Record total selected vs. processed.
6. **Cancellation propagation:** on fail-fast or cancel, cancel in-flight children; orphaned subtasks keep burning quota after the run is "done."

### 6.6 Observability of runs

If a run cannot be reconstructed, it did not observably happen.

- **Run ID:** globally unique, carried through every log line, step record, and downstream request header where possible. Parent/child run IDs link triggered workflows (deploy run ← build run).
- **Step-level status:** per attempt: state, error class, duration, input/output references. Run-level status is *derived* from step statuses, never set independently.
- **Trigger provenance:** record what started the run (cron slot timestamp, event ID, operator, artifact hash) so duplicate suppression and audits are possible.
- **Structured events:** state transitions as records (`run_started`, `step_attempt_failed`, `retry_scheduled`, `compensation_started`, `run_terminal`) with timestamps, not free-text logs that cannot be queried.
- **Metrics that matter:** run success rate, duration distribution, retry rate by class, dead-letter count, queue depth, missed-schedule count, overlap-skip count. An alert on dead-letters existing *at all* beats an alert on a green dashboard.
- **Replay:** given a run ID, produce the full step timeline with attempts and terminal status, sufficient to answer "what happened, in what order, with what inputs" without the original process.

## 7. Failure Modes & Recovery

| Situation | Required behavior |
|---|---|
| Scheduler entry missing / never registered | Status **Unverified** until the entry is read back and one fire observed; never report "scheduled" from config text alone |
| Config key not found in the engine's schema | Stop; read the engine's actual docs/help; implement the policy in workflow logic if the engine lacks it. Never invent a key |
| Step throws, outer handler swallows | Prohibited: write the failure record; drive the run to `failed` (or an explicit degraded terminal state with reason) |
| Transient failure | Per-class retry with backoff + jitter; attempts persisted; exhausted → `failed` / `transient_exhausted` |
| Permanent failure | No retry; classified terminal failure; quarantine input if batch |
| Auth failure | Stop workstream; surface exact credential/scope; no retry, no broader-credential fallback |
| Poison message/input | Dead-letter with full context + owned alert (§6.3) |
| Crash mid-step (`running`, effect unknown) | Reconcile via idempotency key or target-side lookup; never assume "effect didn't happen" |
| Restart after partial fan-out | Resume completed children (not re-executed); re-dispatch only children without committed output; join over the full set |
| Duplicate event delivery | Idempotency key per logical event; second delivery returns the recorded outcome |
| Out-of-order events | Order per key where required (sequence numbers/cursor); where not orderable, handler converges regardless of order |
| Overlapping run attempted | Declared policy (`skip`/`queue`/`replace`, §6.4) with a recorded event, never silent |
| Missed scheduled fire | Declared policy (§6.4) with a recorded `schedule_missed` event |
| DST transition on a time-based job | Pre-declared skip/once/both behavior, tested by simulation |
| Fan-out input larger than memory | Paginate/stream; bounded pool; recorded selected-vs-processed counts |
| Downstream rate-limited during fan-out | Slow the producer; honor `Retry-After`; no retry storm |
| Compensation fails during rollback | Terminal `compensating_failed`: loud, human-required, never `success` |
| Environment cannot execute a run | Deliver with behavior **Unverified**; state the exact command that would run it and the status to expect |

## 8. Worked Micro-Example

```
BEFORE (intent only; nothing verified):
  schedule: cron "0 2 * * *"            # never registered in prod scheduler
  config:   retry_mode=exponential      # not a real engine key
  charge step: try{...}catch{log} status=success   # failure recorded green
  fanout:   all customers in parallel, no bound; rerun after crash double-charges
  report:   "pipeline ran"              # no run ID, no step table, no trigger record

AFTER (grounded in engine docs; one observed run + one forced failure):
  trigger:  engine schedule sch_41 read back; tz=America/New_York; dst=skip;
            missed=catch-up-once; overlap=skip (per-customer lock, shared store)
  step:     state persisted step=running(attempt n) BEFORE effect;
            idempotency_key = run_id + step + customer_id
  retry:    transient -> full-jitter backoff, <=5 persisted attempts;
            permanent -> failed, no retry; auth -> stop + escalate owner
  fanout:   pool=5; 429 slows producer; join=all-of, failures recorded per customer
  evidence: run r_118 succeeded (step table); forced-failure run r_119
            ended failed/transient_exhausted as designed
```

The retry and overlap *policies* that the engine lacks live in workflow logic, recorded in the run events — not in invented config keys.

## 9. Verification Gate (binary)

Separate every claim before gating: **Verified** (executed and observed; quote run ID, step statuses, terminal state, or scheduler entry read back) / **Failed** (executed, exact error and observed status recorded) / **Unverified** (designed/written but not executed, or blocked; state exactly what would run and what output proves it). Never fabricate run records, scheduler states, logs, or config keys. A config file existing is not evidence a scheduler loaded it. Any NO below blocks delivery:

1. **Trigger truth:** completion signal named; engine real and inspected; trigger read back and at least one fire observed with a run ID?
2. **Config honesty:** every key/flag used appears in the engine's actual documentation or schema; zero invented keys?
3. **Failure honesty:** every failure path writes a step-level failure record and a truthful terminal state; zero swallowed exceptions, zero success-after-failure?
4. **Retry discipline:** policy classified per error class (§6.3), persisted attempt counts, capped backoff with jitter, owned dead-letter path?
5. **Durability:** step state persisted so restart resumes without re-executing committed steps; idempotency covers effect-unknown cases; kill-and-resume test observed?
6. **Scheduling correctness:** timezone declared; DST behavior chosen and simulated; missed-run policy chosen and recorded; overlap prevention in *shared* state with explicit policy?
7. **Fan-out bounds:** concurrency pool, queue-depth limits, rate-limit handling (producer slows on `429`), cancellation propagation, bounded input materialization?
8. **Compensation:** every non-idempotent/irreversible step has a designed, idempotent compensation, or an explicit non-compensable designation with ordering and confirmation?
9. **Observability:** run IDs, step-level statuses, trigger provenance, and a replay path sufficient to reconstruct any run (§6.6)?
10. **Evidence:** real runs executed, including the failure path and restart test; claims labeled Verified / Failed / Unverified truthfully?

**Scenarios (execute or mark Unverified per scenario):** happy path to `succeeded`; forced step exception → observed `failed`; kill mid-run → resume with zero duplicate effects; duplicate event delivery → recorded outcome returned; overlap attempt → declared policy event; missed fire + DST simulation → declared policy observed.

## 10. Output Contract / Definition of Done

Deliver:
- (a) trigger decision with evidence (engine schedule entry read back, completion signal named);
- (b) topology spec: steps, edges, declared join semantics, side-effect classes;
- (c) compensation map for every non-idempotent/irreversible step, or explicit non-compensable designations;
- (d) retry-class map with persisted-state rules and the owned dead-letter path;
- (e) scheduling policies (timezone, DST, missed-run, overlap) with their in-workflow implementations where the engine lacks native support;
- (f) durable record/event spec (§6.2) and run evidence: observed run IDs, step tables, terminal statuses, or explicit **Unverified** labels with the exact commands that would produce them;
- (g) the §9 gate result per check.

Definition of done: **Triggered by reality, Configured honestly, Failure-transparent, Retry-classified, Durable, Scheduled correctly, Bounded, Auditable, Honest.** A green dashboard can hide swallowed exceptions. A perfect DAG can hang off a scheduler that was never installed. A retry policy can still hammer permanent failures.

**Never deliver a workflow that narrates success. Deliver one whose observed run records prove it, including the run that was supposed to fail.**
