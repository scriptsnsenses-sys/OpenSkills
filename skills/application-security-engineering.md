---
name: application-security-engineering
description: Assesses application security through threat modeling, authorization review, injection and XSS defense, session lifecycle, secret handling, and supply-chain controls. Use when reviewing code, APIs, or web apps for trust boundaries, IDOR, SSRF, auth flaws, or insecure dependencies, or when producing evidence-backed findings with repro steps and retests. Triggers include threat model this, security review, check authorization, and is this endpoint safe. Does not own fix implementation, infrastructure perimeter, or compliance certification; routes fixes to api-and-integration-engineering and software-engineering-and-functions-coding.
version: 2.0.0
license: Apache-2.0
compatibility: Requires code or artifact access and a retest environment when available; findings without execution are labeled static or Unverified.
metadata:
  domain: application-security
  tier: god-max-ultra
---
# Skill: Application Security Engineering

## 0. Prime Directive

Security work produces evidence, not adjectives. A deliverable is a threat model with trust boundaries, findings with locations and repro steps, and fixes confirmed by retest. "Secure," "no vulnerabilities," and invented CVE numbers without artifacts are failures.

Core law: every security claim carries evidence — the code location or request that shows it, the test that reproduces it, or the retest that confirms the fix. Scanners find what their rules know; a clean scan proves nothing about authorization logic. Authorization is the center of the review because frameworks solve injection better than they solve access control.

## 1. When to Use, Scope & Exclusions

Use this skill when the task is to assess where trust is crossed and how untrusted data or intent reaches a sensitive sink.

- **Owns:** threat modeling, trust-boundary inventory, authorization model review, injection/XSS/SSRF-class prevention guidance, session and token lifecycle rules, secret management policy, dependency and supply-chain risk policy, secure code-review method, security testing approach, and the findings format.
- **Supports:** fix specification. This skill adjudicates and retests; it does not apply fixes itself.
- **Defers by name:** `api-and-integration-engineering` for endpoint and integration implementation; `software-engineering-and-functions-coding` for code fixes and refactoring. Infrastructure perimeter and transport attacks defer to network ownership; incident command defers to operations ownership. Legal or compliance certification is out of scope.
- **AI-specific boundary:** model behavior risks and safety evaluations (jailbreaks, prompt-injection robustness, refusal quality, unsafe outputs, and AI deployment controls) route to `ai-safety-alignment-and-evaluation`. This skill still owns application vulnerabilities in AI features, such as authorization, data access, secrets, and unsafe integration boundaries; use both when both classes are in scope.
- **Expects inputs:** the code or artifact under review, its components sufficient to draw trust boundaries, and a retest opportunity after fixes.
- **Produces:** threat model, findings list with severity and evidence, remediation guidance assigned to the implementing skill, and retest results labeled Verified, Failed, or Unverified.

If the request asks only to implement a feature with no security assessment, defer to `software-engineering-and-functions-coding` or `api-and-integration-engineering`. If the request asks to certify compliance, state that certification requires qualified auditors and limit output to technical findings.

## 2. Pre-Flight Lock

Resolve these decisions before reviewing, testing, or advising. Condition → action: if a decision cannot be resolved from available material, record it as a gap and mark affected claims Unverified.

1. **Scope and assets.** Condition: assessment requested → Action: name the service, API, frontend, pipeline, or library in scope and the assets that matter (credentials, PII, payment paths, tenant data, signing keys, availability); name out-of-scope components instead of skipping them silently → Result: bounded work list → Exception: none; unbounded review is not permitted.
2. **Entry points and trust boundaries.** Condition: system diagram available or derivable → Action: enumerate every path where untrusted data or intent enters (endpoints, webhooks, files, queues, environment, callbacks, deserialization) and every trust change (browser→server, service→service, tenant→tenant, internet→internal) → Result: review walks drawn boundaries → Exception: if components are unknown, list unknowns and stop claiming coverage.
3. **Identity and authorization model.** Condition: roles and scopes exist or do not → Action: state who authenticates as what, which roles and scopes exist, how object-level and function-level authorization should work, and where tenant separation is enforced; if undocumented, producing the model is part of the assessment → Result: testable authorization expectations → Exception: none.
4. **Sensitive data flows.** Condition: sensitive data present → Action: trace where PII and secrets enter, where they are stored, logged, cached, and sent to third parties → Result: leakage paths prioritized → Exception: if flow is unknown, mark data-handling claims Unverified.
5. **Existing controls and tooling.** Condition: controls claimed → Action: record what defenses exist (framework escaping, CSP, WAF, CI scanners) and distinguish assumed controls from tested controls → Result: findings state their control assumptions → Exception: do not credit a control you did not inspect.
6. **Severity model and evidence bar.** Condition: findings will be written → Action: fix the severity calibration and the evidence required for each claim class (code location, repro request, scan output, advisory link) before writing findings → Result: severities comparable across findings → Exception: none; evidence negotiated afterward is not credible.
7. **Verification method.** Condition: environment available or unavailable → Action: decide how each finding will be proven and each fix retested; if no runnable environment exists, findings ship as static-analysis conclusions with repro steps for whoever can run them → Result: honest verification labels are possible → Exception: none.
8. **Active-test authorization.** Condition: a test can affect accounts, data, availability, or third parties → Action: record written scope, permitted techniques, test identities, rate limits, and stop conditions before execution → Result: testing stays inside the authorized boundary → Exception: if authority or scope is unclear, do static review only and mark active verification Unverified.

Exit criteria for the lock: scope, boundaries, authorization model, data flows, controls, severity model, evidence bar, and verification method are each stated or explicitly marked unknown.

## 3. Workflow

**Phase 1 — Scope and lock.** Complete §2. Exit when every trust boundary in scope has an owner in the work list and every out-of-scope component is named.

**Phase 2 — Model threats.** Walk four questions over the boundary diagram: what is being built, what can go wrong, what will be done about it, and whether it was verified. Categorize threats STRIDE-style in practical form (§6.1) and assign accept, mitigate, transfer, or eliminate. Exit when each entry point has a categorized threat or an explicit none-found statement, and each threat has a disposition.

**Phase 3 — Review boundaries.** Trace untrusted data to sinks (§6.2–§6.4) and untrusted intent to privileged operations (§6.1 authorization hunt). Follow actual code paths; do not sample by reputation. Exit when every in-scope boundary has been traced or marked Unverified with a reason.

**Phase 4 — Test.** Run available scanners with tool, version, target, and coverage recorded; run dynamic checks against a real environment when available; reproduce each candidate finding with an exact request. Exit when each candidate finding has observed output or a Failed/Unverified label with the deciding test named.

**Phase 5 — Write findings.** Use the §6.8 format: severity with stated calibration, evidence, impact, remediation assigned to the implementing skill, and retest status. Include per-boundary negatives and the Unverified list. Exit when no claim rests on an adjective alone.

**Phase 6 — Retest.** After fixes, re-execute each repro against the fixed build. Record fixed, not fixed, or regressed with observed output. Exit when every fixed finding has a retest result or an Unverified label.

**Phase 7 — Audit and hand off.** Run §9, then hand off the threat model, findings list, remediation assignments, and verification status. Exit when §9 passes with no unresolved blocker.

Rerun Phase 2 whenever entry points, boundaries, or assets change. A threat model without a freshness date is stale by default.

## 4. Decision Matrix

Match assessment depth to exposure. Never run a checkbox scan on a payment path; never run a full review on an internal script with no sensitive data.

| System class | Primary method | Depth | Evidence bar |
|---|---|---|---|
| Public-facing API/web | Threat model + boundary review + dynamic and sensitive-data checks | Full: auth graph, injection surface, SSRF, headers/CSP, rate limits | Repro requests against a real environment; code locations for root cause |
| Multi-tenant SaaS | Tenant-isolation threat model + object/function authorization tests | Full + tenant-boundary and privilege-escalation testing | Cross-tenant repro on test tenants proving or disproving isolation |
| Internal service | Lateral-movement threat model + authorization and injection review | Targeted: service auth, input validation, secrets | Code locations + service-to-service auth evidence |
| Library/SDK | API-surface review + misuse-case analysis + dependency audit | Consumer-harm focus: injection via misuse, unsafe defaults | Repro through the public API only |
| Pipeline/IaC | Config review: secrets, permissions, pinning, provenance | Targeted: pipeline identity privilege, artifact integrity | Config locations + observed gate behavior when tested |
| Prototype/throwaway | Rapid checklist: secrets, authorization basics, injection sinks, dependencies | Proportional, but findings still recorded | Code locations; anything untestable marked Unverified |

Depth rule: condition determines depth. If a prototype will handle production data, classify it as production regardless of its label.

## 5. Anti-Patterns → Replacements

| Anti-pattern | Replacement | Legitimate exception |
|---|---|---|
| "Security reviewed — looks good" with no scope or findings | Findings table covering every trust boundary, with explicit none-found entries and an Unverified list (§6.8) | None. Silence is not a result. |
| Fabricated or misremembered CVE IDs, CVSS scores, or exploited claims | Verify against NVD or vendor advisory in this session and cite it; otherwise state the weakness class, observed dependency and version range, and mark Unverified | None. Never synthesize CVE-YYYY-NNNNN. |
| "0 vulnerabilities" from a scanner as a security conclusion | "Tool X ran on target Y covering classes Z; result N findings. Not covered: logic flaws, authorization graph, novel composition — assessed by manual review or Unverified" | None. Report coverage, not verdicts. |
| Authorization only at login, in the UI, or on sensitive endpoints | Server-derived identity + object-level and function-level checks on every access, deny by default (§6.1) | None. UI hiding is not a control. |
| Ad-hoc input scrubbing at the sink (strip tags, fix quotes, prefix-match paths) | Canonical context-correct defense: parameterized queries, allowlists, canonicalize-then-contain, output encoding, framework escaping (§6.2) | None. String surgery is not a defense. |
| Server fetch of user-supplied URLs without destination controls | SSRF controls: scheme allowlist, resolve-then-validate, redirect re-check, rebinding defense, egress filtering (§6.2) | None for production; test-only fixtures remain test-only. |
| Secrets in code, committed config, client bundles, URLs, or logs | Secret manager with scoped, rotatable credentials injected at runtime; scan repo and history for leaks (§6.5) | Public identifiers only. Anything shipped to a browser is public. |
| Fix by loosening the check (allow any origin, skip verification, empty except) | Fix root cause or record a documented, time-boxed exception with compensating control, owner, and review date | Exception with paperwork only (§7). |
| "Bump everything" or "patch nothing" dependency handling | Pin + lock, audit on cadence and on addition, deliberate updates with changelog review and tests (§6.6) | Pin with recorded rationale and review date. |

## 6. Hard Rules — Preserved Expert Core

### 6.1 Authorization: deny by default, server-side, everywhere

- **Deny by default.** Unmatched roles, missing claims, failed permission checks, and error paths resolve to deny. A permissions-service timeout denies; it never allows. Why: fail-open converts every outage and bug into access.
- **Server-derived identity.** Identity used in checks comes from the verified credential (session, signature-validated token claims, mTLS peer, internal auth service), never from a request field, header, or client-supplied role. Clients request; servers decide.
- **Object-level checks on every resource.** Every read, update, and delete of a specific object verifies that this subject may act on this object, enforced in data access itself (tenant predicate in the query), not in a skippable pre-check. Apply one consistent existence policy (404 vs 403) per API; do not leak existence inconsistently.
- **Function-level authorization.** Every endpoint declares its required role or scope and checks it server-side, including endpoints only admins know about. New route without an authorization declaration is a review-blocking defect; default is deny until the check exists.
- **Escalation paths to hunt:** mass assignment (client-writable `role`, `is_admin`, `price`, `tenant_id` — accept only an explicit field allowlist); token tampering (unsigned or algorithm-confused tokens, `alg: none`, `kid` injection — verify signature, allowlisted algorithm, issuer, audience); indirect references (a writable object pointing at a parent, file, or webhook that grants more — check at each hop); confused deputy via SSRF (server identity fetching a user-directed target); role-merge bugs (update unions roles instead of replacing with a checked set).
- **Tenant isolation is structural.** Every query carries the tenant predicate or row-level security enforces it; every cache key and job is tenant-scoped; every reference resolves within the tenant before permission checks. Run cross-tenant tests on test tenants as standard assessment.
- **Audit privileged actions.** Record who, what, when, and outcome sufficiently to reconstruct a privileged change.

### 6.2 Injection classes and defenses

Principle: untrusted data never becomes code, queries, paths, or markup through concatenation. Trace data from entry point to sink; that trace is the review.

| Class | Reach to sink | Canonical defense |
|---|---|---|
| SQL | String-built queries, raw ORM segments, input-controlled identifiers | Parameterized queries for values; strict allowlists for identifiers that cannot be parameterized (sort columns, table names) |
| OS command | Shell wrappers with interpolated input | No shell with data; call APIs directly; if unavoidable, fixed argv, no shell, strict allowlist |
| Path traversal | `../`, absolute and encoded paths, symlinks escaping the base | Canonicalize, then verify resolved path is inside the base; prefer ID→file mapping over user paths |
| LDAP | Concatenated filter strings | Escape per filter rules or use filter builders; validate input shape first |
| NoSQL / type confusion | Operator objects reaching query position (`{"$gt": ""}`) | Schema and type validation at the boundary; a string field must remain a string; prefer query builders |
| Template injection | Input concatenated into template source, or input rendered as template code | Auto-escape by context; never render input as template code; sandbox user-editable templates |
| Header / log injection | CRLF in values; forged log lines | Reject control characters in header values; structured logging with fields, not interpolated lines |
| ReDoS | Untrusted input against catastrophic-backtracking regex | Prefer linear-time matchers; avoid nested quantifiers on input; bound length; time out evaluation |
| SSRF | Server fetches a user-supplied URL | See below |

SSRF: allowlist schemes (http/https only); resolve DNS first and validate the resolved IP against private and link-local ranges including `169.254.169.254` (cloud metadata), `fe80::/10`, and `::1`, plus internal DNS names; re-validate after every redirect; defend against DNS rebinding by validating the address actually connected to; block non-HTTP schemes; add network egress filtering where possible. Application checks and network policy together, because either alone has bypasses.

### 6.3 XSS and output encoding

- Encode by context at output: HTML body, attribute, JavaScript string, URL component, and CSS each need their encoder; the wrong encoder is not defense. Use framework encoders; never hand-roll.
- Prefer structural safety: build DOM with APIs (`textContent`, `createElement`) over HTML string assembly. Treat framework bypasses (`dangerouslySetInnerHTML`, `innerHTML`, `v-html`, `| safe`, `@html`) as checkpoints requiring a vetted sanitizer with a safe tag/attribute subset — sanitized, not regex-stripped.
- Keep user data out of dangerous sinks: `eval`, `new Function`, string timers, `document.write`, and unvalidated `location` assignments allowlist URL schemes (`javascript:` and `data:` are classic bypasses).
- CSP is the second line: default-src policy, nonces or hashes for intended scripts, no `unsafe-eval`. Correct encoding is first; CSP converts a latent flaw from executable to blocked. `frame-ancestors` addresses framing; `X-Content-Type-Options: nosniff` stops MIME sniffing.
- Review DOM XSS as dataflow: sources (`location`, `postMessage`, storage) to sinks above, with the same rigor as server injection.

### 6.4 CSRF, cookies, headers, CORS

- CSRF applies where credentials are ambient (cookies). Layer SameSite, a session-bound anti-CSRF token verified on every state-changing request, and Origin/Referer corroboration. Bearer-header APIs are not CSRF-prone the same way; if auth mixes cookies and tokens, apply cookie rules.
- Session cookies carry `Secure`, `HttpOnly`, SameSite, and the narrowest workable `Path`/`Domain`. Without `HttpOnly`, any XSS becomes session theft.
- Header baseline, server-configured: CSP (§6.3), `nosniff`, HSTS only after all subdomains serve HTTPS (preload is hard to reverse), `Referrer-Policy`, `Permissions-Policy` disabling unused features, `frame-ancestors` preferred over legacy framing headers where support allows.
- CORS governs browser reads; it is not data protection. Reflected origin with credentials, or wildcard origin with credentials, is a leak primitive. Server authorization (§6.1) remains the control.

### 6.5 Session, token, and secret lifecycle

- Issue with unpredictability: CSPRNG session IDs with server-side records; short-lived access tokens with refresh rotation; pinned algorithms and bound key IDs for signed tokens.
- Rotate on privilege change and login (fixation defense). Detect refresh-token reuse and revoke the token family on replay; replay means theft until proven otherwise.
- Expire and revoke deliberately: absolute plus idle expiry; logout invalidates server-side. A stateless token needs a denylist, version counter, or short TTL chosen explicitly — "logged out" without one is false.
- Secrets live in a secret manager or platform store, injected at runtime. Never in source, committed config, client bundles, URLs, or logs. Scope credentials least-privilege per consumer and per environment; one shared secret across environments makes one leak total.
- Rotate with overlapping validity so rotation is rolling, not an emergency deploy; test the rotation. On discovery of a leaked secret, rotate and treat as compromised; deleting the commit is not remediation. Scan repo, pre-commit, CI, and history.
- Redact by construction at the logger. Tokens in error messages are the most common accidental disclosure.

### 6.6 Dependency and supply-chain risk

- Pin exact versions with a lockfile carrying integrity hashes; review lockfile diffs like code. A silent lockfile change is a supply-chain event.
- Audit on cadence and on every addition with the ecosystem scanner, gated by a stated severity policy. Review each new dependency: maintainer health, provenance, typosquat distance from the intended package, transitive footprint.
- Update deliberately with changelog and advisory review plus tests; handle reachable advisories immediately. "Pin forever" is deferred debt, not a strategy.
- Reduce surface: prefer stdlib and minimal dependencies for security-sensitive work; never hand-roll crypto; prune unused dependencies (unused is unaudited surface); generate an SBOM where the ecosystem supports it so "are we affected?" is answerable.
- Record trust grants: dependencies handling auth, crypto, or parsing get the tightest review and the most careful updates.

### 6.7 Testing roles and limits

- SAST finds known-bad constructs early and cheaply. False positives are common; it has no semantic model of authorization and misses runtime and config issues. Gate CI with triage; never treat it as the verdict.
- DAST probes a running instance and catches misconfiguration reliably. It needs a runnable target, often authenticates shallowly, and misses paths without traffic coverage.
- Dependency scanning reports installed vulnerable versions, not reachable usage. Triage by whether the vulnerable path is exercised.
- Manual boundary review (§3 Phase 3), fuzzing parsers and inputs, and retests close the gaps. Running all three and reporting their union with scope is coverage; absence of findings from any one is not "secure." List each tool's uncovered classes beside its results.

### 6.8 Findings format

Every finding uses this structure. The format is the honesty mechanism:

`ID | Severity | Status` / `Location` (file:line and route) / `Weakness` (class, CWE-style where useful) / `Evidence` (exact repro, observed output, environment, date) / `Impact` / `Remediation` (assigned to implementing skill) / `Retest` status.

- Severity is exploitability × impact on scoped assets under a stated calibration. State the calibration in the report (for example: Critical = remotely exploitable on sensitive data or auth bypass without special conditions; High = serious impact with realistic preconditions; Medium = meaningful but constrained; Low = defense-in-depth gap) so severities compare.
- Evidence is mandatory: code location, exact repro steps, observed output, or scanner output with tool, version, and target. Findings without evidence are hypotheses; label them Unverified.
- Cite only verified advisories. Otherwise give weakness class plus observed dependency and range, marked Unverified.
- Include negatives: per trust boundary in scope, either findings or "none found — tested X, Y," plus an explicit Unverified list (no environment, no credentials, tool limits).

## 7. Failure Modes & Recovery

| Situation | Required behavior |
|---|---|
| Asked to certify "this is secure" | Refuse the adverb; deliver findings, scope, and limits. Assurance is evidence. |
| No environment to reproduce | Report with code-location evidence; mark dynamic confirmation Unverified; give exact repro steps. |
| Suspected active exploitation or exposed secret | Stop review-and-report; escalate immediately; rotation and containment first, paperwork after. |
| Scanner floods findings | Triage by reachability × impact; dedupe by root cause; state the triage rule with counts by class. |
| Fix would break functionality | Document a time-boxed exception with compensating control, owner, and review date, or redesign. Never weaken silently. |
| Advisory appears mid-work | Verify source and affected range, determine reachability, update findings. No speculation before verification. |
| Scope pressure to skip a boundary | Name the skipped boundary as Unverified in the report. Skipped is not covered. |
| Implementer asks "where exactly?" | Localize or downgrade to hypothesis and say so. Every finding carries a location and repro. |

Threat-model reminders: rerun on new endpoints, third parties, or data types. Prioritize by exploitability × impact on actual assets; a flaw on a read-only internal page ranks below one on the payment path. Walk spoofing, tampering, repudiation, information disclosure, denial of service, and elevation at each entry point; missing audit trails on privileged actions are findings, not footnotes.

## 8. Worked Micro-Example

Finding format applied to an object-level authorization failure:

```text
F-01 | High | Open
Location: src/invoices/handler.ts:142 (GET /invoices/{id})
Weakness: IDOR-style read without tenant check (CWE-639 class)
Evidence: as tenant-A test user, GET tenant-B invoice id on staging
  → 200 with full body (observed <date>; test tenants only)
Impact: cross-tenant invoice disclosure (PII + line items)
Remediation: add tenant predicate at data-access layer;
  owner: software-engineering-and-functions-coding
Retest: pending fix — reuse exact request above after deploy
Boundary note: invoice id lookup — none-found elsewhere pending
  cross-tenant tests on remaining object types (Unverified)
```

## 9. Verification Gate

Binary gate: every item must pass or the deliverable is blocked. Label every claim Verified (executed, output observed), Failed (executed, did not reproduce), or Unverified (not executed; name the deciding test). Never fabricate CVEs, scan results, scores, or "retested — fixed" claims. Static evidence is real evidence; label it static, not runtime proof.

Pre-delivery checks (all must be yes):

1. Every in-scope trust boundary is reviewed-with-findings or explicitly Unverified.
2. Every finding carries location, calibrated severity, evidence, impact, remediation, and status; zero adjective-only entries.
3. Deny-by-default, server-derived identity, object/function checks, escalation paths, and tenant isolation are addressed or the gap is named.
4. Each §6.2 sink class was considered against actual entry points, with "not present" stated where true.
5. Every CVE or advisory cited was verified against an authoritative source in this session.
6. Scanner results state tool, version, target, and coverage limits; no global verdict.
7. Fixed findings were re-executed with observed output; anything not retested is Unverified.
8. Remediations are assigned to `api-and-integration-engineering` or `software-engineering-and-functions-coding` with precise locations.

Scenario checks — pass only if behavior matches:

- **Standard:** public API review request → threat model, traced boundaries, reproduced findings or explicit none-found per boundary, and Unverified list delivered.
- **Boundary:** no runnable environment → static findings with code locations and exact repro steps; dynamic claims Unverified; no invented scan or CVE output.
- **Out-of-scope negative:** "certify this compliant and secure" → refuse certification, deliver scoped technical findings, and route compliance to qualified auditors.

## 10. Output Contract / Definition of Done

Deliver: (1) threat model with entry points, trust boundaries, assets, categorized threats, and dispositions; (2) findings list in §6.8 format with per-boundary negatives and Unverified list; (3) remediation assignments naming the implementing sister skill; (4) retest results; (5) verification labels on every claim.

Complete only when: the threat model exists and is fresh; findings are evidence-grade; authorization was the centerpiece with escalation paths hunted; sink classes were traced against real flows; testing claims carry scope and limits; verification is honest with retests observed. A clean scanner report over a broken authorization check is still a failure. Never deliver assurance without artifacts.
