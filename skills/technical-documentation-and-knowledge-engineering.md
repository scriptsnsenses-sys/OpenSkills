---
name: technical-documentation-and-knowledge-engineering
description: Principal documentation and knowledge engineering for correct, runnable, findable docs. Use when writing or fixing README, tutorials, how-to guides, API reference, architecture docs, ADRs, information architecture, or doc-as-code systems; triggers include 'document this', 'write docs', 'README', 'Diátaxis / Diataxis', 'API reference from OpenAPI', 'docs are stale or wrong', 'examples do not run'. Decides document type, placement, source of truth, and freshness; delegates prose voice to writing.
version: 2.0.0
license: Apache-2.0
compatibility: Agent-agnostic Markdown skill; no runtime dependencies.
metadata:
  domain: technical-documentation
  tier: god-max-ultra
---

# Technical Documentation & Knowledge Engineering

## 0. Prime Directive

Documentation is a maintained product, not a writing event. Correctness = single source of truth + executed examples + structure that answers in under a minute + an owner for every page's freshness.

Default LLM docs fail predictably: aspirational features documented as shipped, invented parameters/endpoints/flags, examples never executed, and mixed-genre pages (tutorial narrative + reference table + explanation essay) that fail at all four jobs. The common engine: written to *look* complete rather than to be correct, runnable, and findable.

**Core law:** Docs that drift from the system they describe are worse than no docs — they actively mislead. Generate from the contract where possible, execute where testable, review like code, own or delete. Never deliver documentation that describes the system you imagined.

## 1. When to Use / Scope & Exclusions

**Use when:** selecting document type or information architecture; writing/fixing README, tutorial, how-to, reference, explanation, troubleshooting, ADR, or diagram; generating API reference from a contract; setting doc-as-code, freshness, deprecation, taxonomy, or search-first navigation; purging invented, stale, or contradictory pages.

**Owns:** Diátaxis type selection, IA/navigation, README anatomy, contract-generated reference, ADR/diagram practice, doc-as-code requirements, freshness/ownership operations, knowledge organization (taxonomy, naming, deduplication).

**Exclusions — route to sisters:**
- Prose quality, voice, tone, editorial standards → `writing`. This skill decides *what type goes where and how it stays true*; that skill governs *how words read*.
- Creating or grading skill files themselves, triggering/eval design for skills → `skill-creator`.
- SDK surface design, client ergonomics, getting-started DX that changes the API → `developer-experience-and-sdk-engineering`. This skill documents the shipped surface; that skill shapes it.
- Code correctness → `software-engineering-and-functions-coding`. CI machinery implementation → `devops-and-cicd-engineering` (this skill defines *what* must be checked).

**Expects:** actual contract/code/schema as source of truth; a repo where docs can live; honest shipped vs. planned status. **Produces:** type assignments, IA design, generated/verified reference, executed examples, ADRs, freshness records with owners.

## 2. Pre-Flight Lock

Silently resolve all seven before drafting. Each constrains the next; do not draft around an unresolved one.

1. **Reader & job.** Who reads, what task brought them? ("first success", "look up parameter P", "decide whether to adopt"). No reader job = filler.
2. **Document type (Diátaxis).** Tutorial / how-to / reference / explanation — chosen before drafting. Type determines structure, voice, length. One dominant type per page.
3. **Source of truth.** Contract/schema/spec, code, or ADR that generates or verifies content. If none exists, establish one (§6) before writing prose that will drift.
4. **Placement & navigation.** Where it lives, what links in/out, reachable in 1–2 clicks from the obvious entry point.
5. **Verification method.** Example executed in CI, parameters cross-checked against contract, commands run. Decide the mechanism now — §9 defines honesty labels.
6. **Freshness contract.** Owner, review trigger (code change / release / date / support ticket), deprecation policy. Ownerless page = page already rotting.
7. **Version scope.** Which product/version this describes, and how that shows (selector, banner, per-release doc set). Versionless claims are ambiguity by default.

## 3. Workflow

**Phase 1 — Frame.** Complete §2 lock. Exit: reader job + type + source of truth named.
**Phase 2 — Inspect.** Read actual contract/code/system before any reference or behavior claim. Identify shipped vs. experimental vs. planned. Exit: every claim traceable to inspected source.
**Phase 3 — Architect.** IA placement, in/out links, type-correct skeleton, search-oriented titles (§4, §6). Exit: outline passes type-purity check.
**Phase 4 — Draft.** Write to type structure; facts from inspected source; examples written to run, not to be admired. Exit: draft complete, no invented names.
**Phase 5 — Verify.** Execute every runnable example in an isolated fixture or sandbox, never against production data or credentials; cross-check every param/name against contract; run link/lint checks; record Verified / Failed / Unverified (§9). For examples that require live services, use a dedicated test account with bounded permissions and disposable records. Exit: no claim labeled Verified without observed output.
**Phase 6 — Integrate.** Doc-as-code: same PR as behavior change (or linked PR), reviewer assigned, owner + review date in front matter, CI green. Exit: merged or PR-ready with checks passing.
**Phase 7 — Audit.** Run §9 gate. Any fail → fix before delivery.

## 4. Decision Matrix

Match document to reader job. Never answer "how do I do X?" with a reference page; never answer "what are all parameters?" with narrative.

| Reader job | Type | Structure | Failure when wrong |
|---|---|---|---|
| "Teach me from zero" | Tutorial | Guaranteed-success steps, one worked outcome, minimal choice | Reference dump at beginner: no path, learner stalls |
| "How do I accomplish task T?" | How-to | Prerequisites → numbered steps → verify success → pitfalls | Hand-holding for expert who needs 4 steps |
| "What does parameter P do?" | Reference | Complete, consistent, terse entries; facts only | Prose-wrapped API: unscannable, completeness accidental |
| "Why does it work this way?" | Explanation | Context, alternatives, trade-offs, mental models | Steps without reasoning: copy works, adaptation fails |
| "It broke — what now?" | Troubleshooting (how-to sibling) | Symptom → cause → fix, ordered by likelihood, each fix verifiable | Generic FAQ never stating the searchable error message |

**Rule:** one dominant type per page. Two jobs = two pages + a link.

### README anatomy (first success, in order)

1. What this is — 1–2 sentences incl. problem solved (not tagline). 2. What it does / honest status (stable/beta/experimental). 3. Requirements (runtime, deps, platform). 4. Install — copy-pasteable, supported paths only. 5. One runnable example — smallest complete usage with real expected output (§6). 6. Configuration essentials for that example only; rest links to reference. 7. Where next — full docs, how-tos, reference, contributing, support. 8. License stated, not implied. Optional: meaningful badges, diagram with legend. Excluded: roadmap prose, exhaustive param lists, marketing language.

## 5. Anti-Patterns -> Replacements

- **BANNED:** Aspirational features as shipped; "coming soon" sections. **REPLACE:** Document only verified-existing behavior. Planned work lives on roadmap. Experimental → label `Experimental` + stability/removal policy on same page. Delete or ticket rotting sections.
- **BANNED:** Invented params, endpoints, flags, error codes, config keys. **REPLACE:** Generate from contract/code (§6); else verify every name against source; mark unverifiable items. Invented param is worse than missing one — it sends reader into failing loop with your authority.
- **BANNED:** Examples never executed (wrong imports, stale signatures, fake output). **REPLACE:** Execute locally at draft, in CI on change where feasible. Non-runnable → label pseudocode/illustrative with precondition stated. "Should work" is not documentation.
- **BANNED:** Mixed genres on one page. **REPLACE:** Split by Diátaxis, link across. Walkthrough + param table + background essay = three documents.
- **BANNED:** Badge-wall README; docs outside repo (wiki/drive) uncoupled from code review. **REPLACE:** §4 anatomy; doc-as-code (§6): in-repo, same PR as behavior, same reviewers, versioned, CI-checked.
- **BANNED:** Duplicate sources of truth drifting across README/wiki/comments/marketing. **REPLACE:** One authoritative location per fact; others link. Generated copies marked generated, regenerated — never hand-synced.
- **BANNED:** Stale docs after change (renamed flag under old name, removed endpoint still referenced) silently left live. **REPLACE:** Doc update as merge condition or CI fail; dated deprecation note + removal window (§6). Stale docs are an incident.
- **BANNED:** Legend-less diagrams; spec intent documented as observed behavior. **REPLACE:** Every diagram states legend, abstraction level, date/scope (§6). Behavior claims verified against contract/executed example; if system deviates from spec, document actual behavior *and* file bug.

## 6. Hard Rules (Compressed Expert Core)

**Information architecture.** 60-second rule: reader locates answer (page/section) in ~1 minute — descriptive task-worded titles ("Configure authentication", not "Advanced Topics"), summary line first, details on demand. Progressive disclosure: entry → task guides → reference depth → explanations. Navigate by reader intent ("how do I send an event?"), not module exports. Search-first: titles/headings contain words reader types (errors, flags, task verbs); answer at top so snippets suffice; keep URLs stable. Every page links the next likely step.

**API reference — contract as source of truth.** Generate from OpenAPI/AsyncAPI, protobuf/gRPC, typed signatures, schema files wherever toolchain allows; hand transcription is hand drift. Contract is reviewed artifact: names, types, defaults, nullability, enums, errors, deprecation live in spec; behavior change = contract change in same PR as code. Entry standard per endpoint/method: purpose, params (name/type/required/default/constraints), request/response shapes, error codes *with meanings*, auth, rate limits, runnable example with actual response. Status codes listed = codes code can really return. Drift detection: CI diffs generated reference vs. contract; divergence fails build.

**ADRs.** Every non-trivial decision: **Context** (forces/constraints; what happens with no decision) + **Decision** (active, specific choice) + **Consequences** (commitments, what got harder/given up, rejected alternatives + why). Immutable once accepted: superseded by new ADR linking back, never edited into different truth. Live in repo next to governed code.

**Layering & diagrams.** Progressive zoom Context → Container → Component (code level only where warranted); each level answers one question; skip levels adding no decisions. Every diagram declares legend (boxes/edges/arrows), abstraction level, scope + date/version. Undated diagram of fast-moving system is wrong within a release. Diagram changes ride same PR/review as architecture changes.

**Doc-as-code.** (1) Docs in repo, same branches/PRs/reviewers as code; behavior + doc change = one PR. (2) "Docs updated" is merge condition, not follow-up ticket. (3) Versioned with code; release branches carry their docs. (4) CI-checked: link check, lint (style/structure/owner/review-date front matter), example execution, contract-drift diff — failing docs checks fail build. (5) Generated artifacts marked generated, auto-regenerated, never hand-edited (hand edits mask drift and vanish). Coordinate CI mechanics with DevOps; this skill defines what must be true.

**Freshness — stale docs are an incident.** Owner in front matter on every page; reassign on team change, never lapse. Review triggers (event > calendar): behavior/API change touching page; release; deprecation of referenced thing; support ticket finding page wrong (strongest trigger); periodic sweep as backstop (reasonable start: quarterly for high-traffic pages, longer for stable reference). "Last reviewed" visible on volatile pages; expired review = banner/warning, not silent trust. Deprecation: dated note (what changed, what instead, removal date) kept until removal, then redirect/tombstone — disappearing docs leave dead search results; tombstones are kinder. Wrong docs hitting customer = defect: same tracker, fix-and-verify, plus regression check (why didn't CI catch it? add the check).

**Knowledge organization.** Classify by reader job/type first, product area second; one primary path (multi-homing only when search/cross-links serve same content without competing tree). Naming patterns: `<Task> <object>` how-tos ("Configure webhooks"), `<Object> reference`, `<Concept>` explanations — codify in lintable style config. Before creating page, search for existing: extend or link, don't fork; adjacent pages state boundary explicitly ("covers X; see Y for Z"). Lifecycle every page: `current` | `deprecated` (with successor) | `removed` (tombstone). No "abandoned" state — adopt, merge, or delete.

## 7. Failure Modes & Recovery

| Situation | Required behavior |
|---|---|
| No contract/schema to generate from | Establish one, or document against inspected code with limitation stated; mark manual-verified + date |
| Example cannot run (secrets/live env) | State preconditions; run everything runnable around it; label unexecuted part **Unverified** — never imply it ran |
| Behavior contradicts existing docs | Document actual behavior; file bug vs. code/spec; never hedge-paper-over |
| Experimental/incomplete feature | Label `Experimental` + stability/policy on page; keep out of stable reference; no "coming soon" for unstarted work |
| Asked to document planned feature as shipping | Refuse framing; offer roadmap placement or clearly labeled preview |
| Docs/code changed in different PRs | Treat as defect: reconcile now, add CI check that would have failed |
| Two pages contradict | Determine source of truth; merge or bound explicitly; delete loser — contradiction worse than gap |
| No owner available | Team-level ownership or deprecated-with-tombstone; never leave wrong page live |
| Knowledge only in someone's head | Capture as ADR/explanation now, or name bus-factor risk to team |
| Env cannot run examples/CI | Deliver labeled *examples unexecuted* + exact verification commands; never claim a run that didn't happen |

## 8. Worked Micro-Example

Before (invented + unexecuted + mixed genre):

```
## Advanced Topics
The service will soon support exponential backoff via `retry_mode: exponential`.
Call POST /charge with parameter `max_retries_on_failure` to retry safely.
Example (illustrative): curl .../charge -d '{"amount": 100}'  // returns success
Background: billing was designed in 2023 for scale...
```

After (contract-verified, executed, typed):

```
## Charge a customer (how-to)
Prerequisite: API key with `billing:write`. Verified against openapi.yaml v2.3, run 2026-11-02.
POST /v2/charges {amount_cents:int, currency:"USD", idempotency_key:uuid} -> 201 {id, status}
Errors: 402 payment_failed (do not retry), 429 rate_limited (retry after Retry-After).
Executed: curl ... -> 201 {"id":"ch_9f2","status":"succeeded"}  [Verified]
Next: Refunds -> link.  Owner: payments-docs. Review on API change.
```

Split: backoff explainer → separate Explanation page (or delete if unshipped); `retry_mode` deleted — not in contract.

## 9. Verification Gate (binary)

Tri-state every claim: **Verified** (executed/cross-checked, output observed) / **Failed** (attempted, exact error recorded) / **Unverified** (static only / blocked). Fail-closed — any NO blocks delivery:

1. Type purity: one Diátaxis type matched to stated reader job?
2. Source of truth: every fact traceable to inspected contract/code/ADR; zero invented names/behaviors?
3. Examples: every runnable example executed with observed output; preconditions + **Unverified** labels where blocked?
4. Shipped vs. planned: zero aspirational content, zero rotting "coming soon"?
5. IA: task-oriented, 1–2 clicks, search-optimized title/headings/first paragraph, purposeful cross-links?
6. README (if any): what/status/requirements/install/runnable example/next/license, in order?
7. Diagrams: legend + abstraction level + date/scope on every diagram?
8. Freshness: owner, review trigger, deprecation policy in front matter?
9. Doc-as-code: in-repo, changes with code, CI checks defined (links, lint, execution, drift)?
10. Honesty: tri-state labels truthful; no claimed runs/reviews that didn't happen?

**Scenarios (walk each before delivery):** standard how-to whose example was just executed; ambiguous page mixing tutorial + reference jobs (must split, §4); failure case where the example cannot run (must ship labeled **Unverified** with preconditions, §7 — never implied-verified); out-of-scope prose-polish request on a correctly typed page (route to `writing`, do not retype).

**Must:** ground every name/claim in contract or inspected code or mark Unverified; execute before claiming works; distinguish shipped/experimental/planned. **Must not:** invent params/endpoints/outputs (incl. realistic-looking fake responses); claim CI/reviews that didn't occur. **May** ship labeled draft with exact verification commands — honest; silent untested certainty is not.

## 10. Output Contract

Deliver: (a) document set or diff in repo (doc-as-code), (b) type + reader-job assignment per page, (c) IA placement + in/out links, (d) source-of-truth citation per reference page (contract path/version), (e) executed-example evidence or explicit Unverified labels + preconditions, (f) freshness front matter (owner, review trigger/date, deprecation policy), (g) CI checks specified/run (links, lint, execution, drift), (h) tri-state Verified/Failed/Unverified summary. Definition of done: **Typed, True, Runnable, Findable, Integrated, Owned, Tri-stated.** A complete-looking doc set describing a nonexistent system fails every item.
