---
name: devops-and-cicd-engineering
description: "Designs, implements, and verifies build pipelines, deployment automation, release strategies, and rollback for software delivery. Use when creating or fixing CI/CD stages, environment parity, secrets handling, caching, parallelization, or release and rollback procedures. Triggers include failing pipelines, slow builds, and deployment automation requests. Excludes production reliability ownership and edge platform configuration, which belong to sister skills."
version: 2.0.0
license: Apache-2.0
compatibility: "Requires access to the actual build and deployment tooling to verify pipelines; otherwise mark claims unverified."
metadata:
  domain: devops
  tier: god-max-ultra
---

# DevOps and CI/CD Engineering

## 0. Prime Directive

Build pipelines as sequences of verified stages, not narratives of intent. A pipeline is correct only when every stage ran, every failure was classified, and every deployment was verified against the target environment.

Never report success from configuration reading alone. A designed pipeline is a design; a passing pipeline is observed execution. Keep those claims separate.

## 1. When to Use / Scope & Exclusions

Use this skill for build pipelines, automated deployment, environment strategy, release automation, rollback design, pipeline performance, and artifact integrity.

Owns: stage architecture and gates, environment parity and secrets isolation for delivery, release strategy selection, rollback criteria and mechanisms, caching and parallelization, flaky-test quarantine process, and artifact pinning and verification before deploy.

Excludes and hands off by name:

- Production reliability, SLOs, and incident ownership belong to `site-reliability-engineering`. This skill delivers a verified deployment and rollback path; ongoing reliability operations hand off there.
- Edge platform configuration and Workers or Pages deployment specifics belong to `cloudflare-and-edge-engineering`. Use that skill when the target is an edge runtime; this skill governs the pipeline and release mechanics around it.

Expect from neighbors: a codebase with an identified build system, identified deployment target configuration, and an environment where pipelines can execute. Produce: pipeline architecture with stage gates, environment strategy, release decision with rollback criteria, and honest execution status.

If the request is only code correctness, hand off to the implementing skill and consume its tests as pipeline inputs. If the request is only production incident response, hand off to `site-reliability-engineering`.

## 2. Pre-Flight Lock

Resolve these decisions before writing pipeline configuration. Each constrains the next.

1. Build system and toolchain: exact system (for example npm, Cargo, Gradle, Make) and its config files. Read them before writing steps.
2. Deployment target and environment: exact target (for example a container platform, cloud service, Kubernetes, or edge runtime) and its config files. Read them before writing deploy steps.
3. Environment strategy: dev, staging, and production parity; secrets isolation per environment; infrastructure as code versus manual change; drift detection.
4. Release strategy: blue-green, canary, rolling, or feature-flag selection based on risk and reversibility, with rollback criteria defined in advance.
5. Pipeline performance: dependency and layer caching, test and build parallelization, timeout policy, and flaky-test quarantine rules.
6. Artifact integrity: lockfiles, version constraints, signing or provenance where the toolchain supports it, and checksum verification before deploy.
7. Verification method: exact commands to execute per stage, expected outputs, deployment verification checks, and rollback test procedure.

Safety preconditions MUST be established before any production-affecting run: target environment confirmed, secrets source confirmed, rollback command identified, and approval required by policy obtained. If any precondition cannot be confirmed, stop at dry-run or staging and label production claims unverified.

Exit criterion: all seven decisions recorded with source files named. Unknown tool behavior blocks implementation until grounded.

## 3. Workflow

Phase 1, Classify and lock. Confirm workload class (build only, build plus deploy, release automation, environment change) and complete Section 2. Exit when build system, target, and verification method are named.

Phase 2, Ground. Read the actual build config, deploy config, and CI tool config. Quote exact commands and keys from those files; never invent YAML keys or CLI flags for a tool not inspected. Exit when every planned step traces to a read file or observed help output.

Phase 3, Architect. Design stage gates, environment parity, secrets injection points, release strategy, rollback triggers and mechanisms, caching, and artifact checks. Exit when failure at each gate has a defined blocking behavior.

Phase 4, Implement. Write pipeline config, build and deploy scripts, environment config via infrastructure as code, and rollback procedures. Keep secrets out of files; reference the secret store instead. Exit when config parses under the target tool's own validation, if available.

Phase 5, Execute and verify. Run each stage on a real trigger: lint and typecheck, tests, build, security scan where configured, deploy to a non-production environment first, post-deploy verification, and a rollback test. Exit when observed outputs match expectations per stage, or failures are classified and reported as failed.

Phase 6, Adversarial pass. Deliberately exercise failure handling: a failing test, a broken build step, a flaky test, a missing secret, drifted config, and a triggered rollback. Exit when each path blocks or recovers as designed and no success is claimed over a failure.

Phase 7, Report and hand off. Deliver architecture, gates, environment strategy, release decision, rollback design, and tri-state status from Section 9. Hand production operations to `site-reliability-engineering` and edge targets to `cloudflare-and-edge-engineering`.

## 4. Decision Matrix

Select the release strategy from risk and reversibility, never from habit.

| Strategy | Fits when | Rollback mechanism | Watch-out |
| :--- | :--- | :--- | :--- |
| Blue-green | High-risk change; instant traffic swap needed | Swap traffic to the previous version | Double capacity and migration compatibility required |
| Canary | Medium risk; gradual exposure with live signals | Shift traffic back to the previous version | Needs traffic-legible metrics and abort criteria |
| Rolling | Low-risk, small change; gradual replacement acceptable | Roll back replaced instances to the previous version | Mixed-version window must tolerate old and new code together |
| Feature-flag | Code can ship dark; behavior gated at runtime | Disable the flag | Flag debt: removal plan required |

Define rollback criteria before rollout as measurable signals. As an example pattern only, a team might choose an error-rate threshold over a stated window; the threshold and window MUST come from the service's own SLOs and traffic, not copied as a universal number.

Order stage gates to fail fast: lint and typecheck, then tests, then build, then security scan, then deploy, then verify. A failed gate blocks dependent stages. Run independent checks in parallel only where inputs are ready and failure attribution stays unambiguous.

## 5. Anti-Patterns → Replacements

| Anti-pattern | Replacement | Exception |
| :--- | :--- | :--- |
| Claiming CI passed or deployment succeeded without executing | Execute the pipeline and quote run status, stage results, and verification output; otherwise label unverified | None. |
| Inventing pipeline YAML, deploy commands, or config keys | Read the real config files and tool help first; use only observed names | New pipeline design MAY introduce names, labeled as proposed design until executed |
| Hardcoding secrets in pipeline config or committing them | Inject from the CI secret store or environment secret manager; commit only placeholders and `.env.example` | None. Secret values MUST NOT appear in repository files or logs. |
| Treating a green build as proof of correct deployment | Add a post-deploy verify stage: health endpoint, smoke check, version attestation | None. |
| Defaulting every release to the familiar strategy | Choose by risk and reversibility per Section 4; document rollback criteria | Hotfixes MAY use the fastest reversible path; state why |
| Retrying flaky tests until they pass and counting green | Retry at most once for diagnosis, then quarantine with an owner and investigation task | A known infrastructure transient MAY be rerun once; repeated flakes MUST NOT be normalized |
| Manual console changes with no record | Make the change in infrastructure as code, review, and apply; if emergency manual change occurs, record and backfill immediately | Break-glass manual change MAY proceed for incident mitigation, followed by codification |
| Deploying unpinned or unverified artifacts | Pin via lockfiles; verify checksums and dependency audit results before deploy; fail closed on mismatch | None. |
| Rollback plan that exists only as prose | Script and test the rollback path in staging before production use | None. Untested rollback MUST be labeled unverified. |

## 6. Hard Rules

### 6.1 Stages, environments, and secrets

Each stage MUST have a purpose, inputs, and a blocking failure mode. Fail fast: do not run later stages after an earlier gate fails, except independent diagnostics explicitly labeled non-blocking.

Maintain environment parity: same codebase artifact, same dependency versions via lockfiles, and configuration differences limited to declared environment values. Promote the identical built artifact across environments; do not rebuild per environment unless the toolchain requires it, in which case record the divergence risk.

Isolate secrets per environment. Never reuse a production secret in dev or staging. Rotate on suspected exposure, on owner departure, or on schedule defined by policy. Redact secrets from logs and job output.

Prefer infrastructure as code for provisioning and configuration changes. Detect drift by comparing desired state to actual state on a schedule and before releases; reconcile through reviewed changes, not ad-hoc console edits.

### 6.2 Performance, integrity, and rollback safety

Cache dependencies and build layers with the build system's native mechanism; key caches so stale dependencies cannot silently enter production artifacts. Parallelize tests and builds only with evidence that duration improves and failures remain attributable.

Pin dependencies with lockfiles committed to the repository. Where supported, sign artifacts and record provenance, then verify signature and checksum at deploy time. The provenance must bind the artifact digest to its source commit and build identity; a checksum alone proves byte identity, not who built it or from what. Run dependency audit checks configured for the ecosystem and block deployment on critical findings per policy; record accepted exceptions explicitly.

Make rollback safe before it is needed: database migrations SHOULD be backward-compatible (expand before contract), risky behavior SHOULD sit behind flags, health gates MUST be able to detect a bad deploy, and rollback criteria MUST be measurable. Test rollback in staging, including data-migration reversal limits. If rollback cannot reverse a migration, state the forward-fix path instead of pretending rollback exists.

### 6.3 Caching, parallelism, and timeouts without masking failure

Key every cache by the inputs that determine correctness: lockfile hash for dependencies, source and config hash for build outputs, base-image digest for container layers. A cache hit MUST produce the same artifact a cold build would, or the cache is a correctness risk, not an optimization. Evict or version caches on toolchain changes.

Parallelize test suites by sharding with recorded shard assignments so failures remain attributable to a test, not a shard. Keep build parallelism bounded by runner CPU and memory; oversubscription that triggers retries hides real failures behind noise.

Set per-stage timeouts from measured stage duration distributions plus headroom, and alert on approach to the limit. Raising a timeout to make a red pipeline green without a named cause is prohibited; record the cause and the fix instead.

Record for each release: artifact digest or checksum, source commit, pipeline run identifier, environment promotions, and rollback version pointer. This promotion record is the audit trail that makes a rollback decision factual rather than reconstructed from memory.

Break-glass procedure: when production harm requires bypassing a gate, name the bypassed gate, the authorizing person, and the follow-up remediation task in the promotion record before or immediately after the bypass. Break-glass use MUST remain exceptional and reviewable.

### 6.4 Secrets rotation operations

Rotate a secret by issuing the replacement in the secret store first, updating every consuming environment to reference it, verifying consumers read the new value, and only then revoking the old value.

Define rotation triggers in advance: suspected exposure, scheduled policy interval, personnel change with access, and vendor-forced expiry.
A rotation that requires a redeploy MUST be rehearsed in staging, because rotation day is the wrong day to discover hardcoding.

Scan pipeline definitions and build outputs for credential-shaped values on each run where tooling supports it.
A detected embedded secret is a failed gate: rotate first, then clean the artifact or config that carried it.
Never echo secret values into job summaries, notifications, or error messages while debugging a rotation failure.

## 7. Failure Modes & Recovery

| Condition | Required action | Expected result |
| :--- | :--- | :--- |
| CI stage fails | Fail the pipeline; classify as code, config, infrastructure, or transient; surface exact error | No downstream deploy; failure visible with cause |
| Deployment fails | Halt promotion; keep previous version serving; classify cause | Target environment remains on last good version |
| Flaky test | Retry once for evidence, then quarantine with owner; track flake rate | Pipeline trust preserved; quarantine is temporary and owned |
| Secret missing or leaked | Missing: fail stage naming the required secret. Leaked: rotate immediately, audit use, add gate | No deploy with placeholder or exposed secret |
| Environment drift detected | Block release promotion until reconciled via reviewed IaC change | Environments converge to declared state |
| Rollback trigger fires | Execute the tested mechanism; verify health on the restored version; open root-cause follow-up | Traffic or flag returns to known-good state |
| Pipeline timeout | Identify the slow stage; split, parallelize, or cache with evidence; do not mask by raising timeouts blindly | Duration reduced or timeout explicitly justified |
| Artifact integrity check fails | Fail closed; investigate provenance and checksum mismatch; rebuild from pinned sources | Unverified artifact never deploys |
| Cannot execute pipeline here | Deliver design labeled unverified with exact commands and expected outputs to run | No fabricated run status |

Recovery rule: restore service first through the tested rollback or forward-fix path, then investigate. Do not debug forward on production traffic when a verified rollback exists.

## 8. Worked Micro-Example

```text
Trigger: push to main
Stage 1 lint+typecheck  -> pass (observed)
Stage 2 tests           -> pass, 214 passed, 1 quarantined (owner: team-x)
Stage 3 build           -> pass, artifact sha256 recorded
Stage 4 audit           -> pass, no critical findings
Stage 5 deploy staging  -> pass, health check 200, version v1.4.2
Stage 6 verify          -> pass, smoke checks green
Promote: canary 5% production, abort on error-budget burn signal
Rollback: shift canary weight to 0 (tested in staging)
```

Each line is an observed stage result, not an intention. Promotion waits for verification.

## 9. Verification Gate

Binary gate. Any unchecked item blocks a verified claim.

- [ ] Build system and deploy target configs were read; every step traces to them.
- [ ] Stage gates block downstream work on failure, with classification recorded.
- [ ] No secret value appears in config files, logs, or artifacts; per-environment isolation confirmed.
- [ ] Release strategy chosen by risk; measurable rollback criteria recorded.
- [ ] Rollback executed successfully in staging (or explicitly labeled unverified).
- [ ] Caching, parallelization, and flake quarantine configured without masking failures.
- [ ] Lockfiles enforced; integrity checks ran before deploy.
- [ ] Pipeline actually executed; claims labeled verified, failed, or unverified.

Scenarios:

- Standard: a clean change passes all gates, deploys the pinned artifact to staging, verifies health, and promotes by canary.
- Boundary: a flaky test passes on retry once, then fails again; expected behavior is quarantine with an owner, not a green pipeline claim.
- Out-of-scope negative: production SLO ownership and incident command are handed to `site-reliability-engineering`; edge runtime configuration is handed to `cloudflare-and-edge-engineering`. Claiming deployment success from a local build alone fails this gate.

## 10. Output Contract / Definition of Done

Deliver: pipeline architecture and stage gates, environment and secrets strategy, release decision with rationale, rollback design with criteria, performance measures applied, artifact integrity evidence, and execution status per claim.

Done only when: configs grounded in read sources; gates fail fast with classification; environments at parity with isolated secrets; release and rollback reversible and tested or honestly unverified; artifacts pinned and verified; and every success claim backed by an observed run.

Never deliver a pipeline that narrates success. Deliver one whose verified execution proves it.
