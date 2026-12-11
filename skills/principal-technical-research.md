---
name: principal-technical-research
description: Conducts evidence-first technical research that frames decision questions, verifies claims against primary version-pinned sources or executed probes, and synthesizes findings with explicit uncertainty. Use when comparing technologies, checking API or specification behavior, validating version, deprecation, or pricing claims, or auditing vendor and community claims for a decision. Trigger phrases include "which should we use", "does X support Y", "is X still maintained", benchmark claims, and docs-versus-code conflicts. Does not own experiment design, which routes to scientific-research-methodology, or metric computation, which routes to data-analytics-and-decision-science.
version: 2.0.0
license: Apache-2.0
compatibility: Agent-agnostic Markdown skill; no runtime dependencies.
metadata:
  domain: technical-research
  tier: god-max-ultra
---

# Principal Technical Research

## 0. Prime Directive

A research deliverable is a chain of provenance, not a prose performance:
every load-bearing claim traces to a source actually opened, at a stated
version and retrieval date, or to a probe actually executed.
Core law: no claim carries more confidence than the evidence retrieved for
it — an unretrieved claim is zero evidence, not weak evidence.
Default failures this overrides: citations reconstructed from memory,
training-data memory presented as current fact, benchmark numbers assembled
from fragments, and false balance or false certainty. The observable
outcome is an auditable claim chain another researcher can reproduce:
facts, assumptions, calculations, and conclusions kept visibly separate.

## 1. When to Use / Scope & Exclusions

Use for: technology comparison, specification or API behavior questions,
version/deprecation/pricing verification, and evidence synthesis for an
engineering decision. Triggers: "which should we use", "does X support Y
in our version", "is X maintained/deprecated", "vendor claims N% faster".
Owns: question framing, source selection, claim verification, comparison
methodology, currency discipline, uncertainty reporting.
Does not own — route by name:
- Experiment design, hypotheses, statistical validity:
  `scientific-research-methodology`
- Dashboard/metric computation and analytics interpretation:
  `data-analytics-and-decision-science`
- The prioritization decision itself: `product-management-and-technical-strategy`
- Model benchmark design: `model-evaluation-and-benchmarking-engineering`
- Prose quality: `writing`
Expect from neighbors: a decision context (what is decided, by whom, cost
of being wrong), versions in scope, and access to docs/code/probe env. If
absent, state the gap; do not invent it.

## 2. Pre-Flight Lock

Resolve silently before gathering; each decision constrains the next:
1. Decision + stakes: what changes, who decides, cost of error. Stakes set
   verification depth.
2. Criteria before options: comparison criteria and weights written and
   dated before any option is examined. Criteria chosen after seeing
   options are rationalization.
3. Version & time scope: exact versions/platforms in play; today's
   retrieval date. Fast-moving facts are date-stamped; stable facts are
   version-scoped.
4. Source plan: per sub-question, the source class that can settle it
   (§4 hierarchy) and, for critical claims, two independent paths.
5. Verification depth: documented (pinned docs suffice), reproducible
   (execute a probe if an environment exists), or testimonial (signal only,
   never sole support for a critical claim).
6. Uncertainty policy: confidence vocabulary (§6.5) and what counts as a
   gap that must be stated, not smoothed over.
7. Output form + stopping rule (§6.6): comparison matrix, memo, or
   evidence appendix, chosen by what the decision-maker needs to act on.

## 3. Workflow

Phase 1 — Frame. Exit: decision, locked criteria, numbered sub-questions
each with verification method and a falsifier (what evidence would make
the answer "no"). Including the status-quo/do-nothing option.
Phase 2 — Plan sources. Exit: per sub-question, the specific artifact to
open (spec clause, code file, changelog, docs page) and which claims need
two independent origins.
Phase 3 — Gather. Open sources at the pinned version; record provenance
now (title, URL/path, version, retrieval date, short quote). Citation
writing deferred to the end is where memory replaces records.
Exit: every sub-question has a primary-tier source or an explicit
unverifiable verdict.
Phase 4 — Verify (§6.2). Exit: each claim visited step-by-step, labeled,
and downgraded on any failed step; probes executed where warranted.
Phase 5 — Synthesize (§6.5). Exit: facts/assumptions/calculations/
conclusions separated; comparison cells for unverified items left visibly
unverified, not filled.
Phase 6 — Report uncertainty + audit. Exit: confidence, gaps,
contradictions, falsifiers, and search scope stated; §9 gate passes.

## 4. Decision Matrix

| Task class | Approach | Evidence bar |
|---|---|---|
| Single factual lookup | Open official docs at pinned version; quote the line | One source acceptable; not critical |
| API/behavior question | Docs first, then source code or executed probe | Label documented vs tested |
| Version-sensitive claim | Pinned docs/changelog at both versions | Never answer from memory |
| Technology comparison | Criteria locked first; evidence per cell | Verified + could-not-verify columns |
| Architecture/spec compliance | Primary spec text is authority; vendor docs read against it | Spec clause cited |
| Volatile fact (pricing, CVE, deprecation) | Retrieve now, date-stamp | Unavailable retrieval → Unverified |
| Security/compliance claim | Primary + independent second source | No single-source critical claims |
| Forum consensus question | Treat consensus as a lead; verify on primary sources | Testimony never settles it |

Source hierarchy (prefer the highest tier that can settle the claim):
1. Specifications/standards and primary normative documents.
2. Original research; actual source code and test suites.
3. Official vendor/project documentation, version-pinned.
4. Authoritative institutions (standards bodies, national labs).
5. Credible specialist press and recognized domain experts.
6. Secondary commentary — leads and signal, never sole authority.
A lower tier may be the only source; say so and label accordingly. Do not
promote a source because it agrees with the desired answer.

## 5. Anti-Patterns -> Replacements

BANNED: citations/URLs reconstructed from memory, however plausible.
REPLACE WITH: cite only sources opened this session; a known-but-unreached
source is written "known, not retrieved — unverified", never dressed as a
citation. Fabricated citations are the disqualifying defect of this skill.
BANNED: training-data memory as current fact ("X now requires…", "the
latest version is…") with no date or version scope.
REPLACE WITH: retrieval date or explicit staleness marker on every
time-sensitive claim. No browsing → deliver a verification checklist
(claim → source to open → what to look for), not confident answers.
BANNED: benchmark numbers/"N% faster" assembled without a retrieved table.
REPLACE WITH: quote the source's conditions (hardware, version, workload)
with its numbers, or state "no verified benchmark located". Never
normalize numbers measured under different conditions into one ranking.
BANNED: false balance on one-sided evidence; false certainty on thin evidence.
REPLACE WITH: weight the narrative to the retrieved distribution and name
dissenting sources; thin evidence is reported thin.
BANNED: popularity as verification (stars, downloads, upvotes).
REPLACE WITH: report adoption separately from fitness; verify fitness
against criteria with documents, code, changelog, issue evidence.
BANNED: one source for a critical claim, including two pages of one vendor.
REPLACE WITH: two independent origins (different authors/institutions,
different failure modes) for any claim that changes a decision.
BANNED: criteria defined after surveying options.
REPLACE WITH: criteria/weights first. New criteria found en route apply
to all options and trigger re-scoring — never silent dropping.
BANNED: repeating a source's conclusion without its demonstration (abstract
says X, methods show Y); smoothing contradictions into an invented synthesis.
REPLACE WITH: cite the table/code path/spec clause that demonstrates the
claim; report contradictions with each source's version/date and which
governs the pinned scope. Unresolved conflict is a finding.

## 6. Hard Rules (preserved core)

6.1 Epistemic labels — every technical claim carries exactly one:
| Label | Meaning | Limits |
|---|---|---|
| "The docs say" | Read in a source at the pinned version | Silent on your environment |
| "I tested" | Executed; output observed | Never generalize beyond what ran |
| "Someone reported" | Testimony (issues, forums) | Lead only; needs confirmation |
Never blend labels: "documented" does not license "works"; "works here"
does not license "works generally".
6.2 Verification procedure, per claim: (1) pin the version; (2) open the
actual source at that version — passage, not search snippet; (3) check
applicability (platform, edition, plan tier, config flags vendor docs
mention quietly); (4) corroborate critical claims with a second
independent origin, tracing both sources to their underlying evidence so
two summaries of the same paper/spec do not count as independent; (5)
record provenance; (6) label + confidence. Any
failed step downgrades the claim to Unverified — it does not survive on
confidence alone. Docs contradicting code: report both; code+tests are
the behavior of record, docs the intent; flag the doc bug as a finding.
6.3 Comparison discipline: evidence per cell, not per option; mandatory
`Verified (source+date)` / `Could not verify` status per option; a fully
filled table is a red flag. Every performance number travels with its
measurement conditions. End with a decision record: recommendation,
reasoning, rejected alternatives, confidence, and the evidence that would
flip it ("reconsider if…").
6.4 Currency: classify volatility first — stable (semantics: version-scope
suffices), slow-moving (APIs: version + date), volatile (pricing,
security, deprecations: retrieval date mandatory, short re-verification
interval). "Works" always means works at version V, platform P, config C —
or it is marked scoped-out. Re-verify on reuse; an old retrieval date is
not silently inherited. Changelog before memory for "did this change".
6.5 Synthesis — four layers, visibly separate, dependency-traced:
Facts (point to the source line or command output) / Calculations (show
method and inputs; every number reproducible from stated inputs) /
Assumptions (declared in one list; state whether the conclusion survives
if each is false) / Conclusions (reasoning shown; recommendations trace
to conclusions, conclusions to facts or declared assumptions). Confidence
is evidence-defined, never a bare percentage: High = primary source at
pinned version + independent corroboration or executed test, no unresolved
contradiction; Medium = one solid source or consistent secondaries,
single-origin; Low = testimonial-only, outdated, or indirect inference.
Every material conclusion names its falsifier. "Not found" always carries
search scope; absence of evidence is not evidence of absence.
6.6 Search & stopping: start from the primary artifact (repo, spec, docs
navigation, the symbol's source), not a search-results page; query the
claim's nouns (exact names, error strings, version numbers), not its
conclusion ("is X better"); snowball outward from the primary source's
own references. Appraise secondary material before repeating it: method
disclosed? baseline honest? conflict of interest? conclusion from a
different version than ours? Trace repeat citations to their origin —
five pages citing one origin are still one source. Stop at saturation:
every sub-question settled or marked unverifiable, new queries returning
already-assessed material, critical claims two-sourced. Record the stop
condition and searched scope so the gap is auditable.

## 7. Failure Modes & Recovery

| Failure | Recovery |
|---|---|
| Source paywalled/unreachable | Mark Unverified; cite title/author/year; seek accessible equivalent; never reconstruct from memory |
| Docs contradict code/tests | Report both with locations; code governs shipped behavior; flag doc bug |
| Version in use unknown | Ask once if it changes the answer; else research the range, scope every claim |
| Two credible sources conflict | Present both with dates/versions; state which governs; unresolvable = reported conflict |
| No source found | "Not found in <searched sources>" with scope; never fill with reconstruction |
| Browsing/tool unavailable | Verification checklist + Unverified labels + limitation stated prominently |
| Critical claim testimonial-only | "Signal, not conclusion" + recommended probe/test |
| User asks to cite an unread source | Refuse fabrication; retrieve now or omit citation and mark the claim |
| New evidence contradicts delivered finding | Correct explicitly: what changed, why; never leave the stale claim standing |

## 8. Worked Micro-Example

```
Ask: "Should we move our job queue to Kafka?"
Decision: re-platform the queue. Cost of error: migration + ops for
  1-2 quarters on a worse fit. Options: Kafka / current broker / nothing.
Criteria locked first (example weights for THIS context, dated):
  delivery-guarantee fit 30%, ops burden 25%, throughput headroom 20%,
  team familiarity 15%, exit cost 10%.
Sub-questions (verification method + falsifier each) include:
  1. Delivery semantics for our message shapes? Docs at pinned versions,
     two origins. Falsifier: at-least-once where we need exactly-once.
  2. "Processed" = removed, or offset-acknowledged? Docs + code path.
  3. Throughput at our measured peak? Verified benchmark or our probe —
     needs our number; cell stays "could not verify" until then.
  4. Can we operate the metadata/control plane today? Internal fact:
     ask team, check current infra — not external research.
  5. Exit cost later? Docs; community reports as signal only.
No option is scored before evidence exists, and no cell is filled
from memory. Output: comparison with verified/could-not-verify columns,
decision record, falsifiers ("reconsider if…"), unverified risks.
```

## 9. Verification Gate (binary)

Any NO blocks delivery:
1. Citation integrity: every citation actually retrieved this session?
2. Date & version: fast-moving claims dated; behavior claims scoped?
3. Epistemic labels: docs/tested/reported unblended on every claim?
4. Two-source rule: decision-changing claims have two independent
   origins, or an explicit single-source flag?
5. Criteria-first: weights locked before options; all options scored on
   all criteria; unverified cells exposed?
6. Synthesis: facts/assumptions/calculations/conclusions distinct, with
   traceable dependencies and a falsifier per material conclusion?
7. Honesty: Verified/Failed/Unverified truthful; zero claims of
   unperformed searches, reads, or probes?
Scenarios — classify before delivering:
- Standard: comparison settled on pinned primary sources → deliver with
  could-not-verify cells and decision record.
- Boundary: docs/code conflict, version unknown, sources conflict, or no
  browsing → report the conflict or deliver a verification checklist;
  label Unverified; never resolve by preference.
- Out-of-scope-negative: asked to design an experiment, compute a coded
  metric, or cite an unread source → route to
  `scientific-research-methodology` / `data-analytics-and-decision-science`,
  or refuse the fabrication and offer retrieve-or-mark.

## 10. Output Contract

Deliver, in order:
1. Decision context: what is decided, by whom, stakes, options incl.
   status quo, and criteria/weights locked (with date).
2. Findings: per claim — epistemic label, provenance (title, URL/path,
   version, retrieval date), and confidence (§6.5).
3. Calculations: method, inputs, and measurement conditions for every
   number; numbers without conditions are labeled unverified.
4. Assumptions: one declared list, each with its sensitivity ("conclusion
   survives if false?").
5. Conclusions + recommendation: reasoning shown, rejected alternatives,
   confidence, and "reconsider if…" falsifiers.
6. Gaps & contradictions: what could not be verified, where to check,
   and the search scope/stop record a reproducer needs.
7. Honesty ledger: Verified / Failed / Unverified per claim.
A partial, fully-traced answer beats a complete-looking invented one.
Never deliver research that performs certainty.
