---
name: data-analytics-and-decision-science
description: Produces decision-linked analysis from computed, traceable numbers with metric definitions, data-quality gates, proportionate methods, honest visualization, and falsifiable recommendations. Use when answering what happened, is this different, or what should we do, or when defining metrics and checking trend claims. Triggers include analyze this data, why did the metric drop, build a dashboard finding, and is this lift real. Pipelines route to data-engineering-and-pipeline-architecture; datasets to dataset-engineering; causal designs to scientific-research-methodology and verification to principal-technical-research.
version: 2.0.0
license: Apache-2.0
compatibility: Requires identified data sources and computation access when available; uncomputed figures are reported as not computed, never estimated into existence.
metadata:
  domain: data-analytics
  tier: god-max-ultra
---
# Skill: Data Analytics and Decision Science

## 0. Prime Directive

Analysis exists to inform a decision, not to produce charts. Every reported figure was computed from identified data; every recommendation carries confidence and a falsifier; every claim matches what the data design can support.

Core law: a quantitative finding without a computed result is not established; a number without provenance is unusable; a recommendation without a falsifier is weakly testable. Qualitative evidence can support a finding when the method and sample are explicit. The common failure is a story first, numbers fitted afterward — or no numbers at all. Fix questions and definitions before querying; browse afterward only as labeled exploration.

## 1. When to Use, Scope & Exclusions

Use this skill when the task is to interpret data for a decision: define metrics, check quality, compute findings, visualize honestly, and recommend with uncertainty.

- **Owns:** question-first framing, metric design with guardrails, data-quality preconditions, descriptive/inferential/predictive method selection by lightest sufficient tool, time-series interpretation, uncertainty communication, visualization integrity, and the decision-support output format.
- **Supports:** experiment readout and experiment briefing. This skill interprets pre-designed tests; it does not design causal identification.
- **Defers by name:** `data-engineering-and-pipeline-architecture` for moving and transforming data; `dataset-engineering` for dataset construction and curation; `scientific-research-methodology` for controlled-experiment and causal-study design; `principal-technical-research` for verifying external or technology claims. The product decision itself and final prose polish belong to their owners.
- **Expects inputs:** a stated decision, audience, and deadline (or an explicit exploratory label); a data source that actually exists with schema inspected; honest freshness and coverage limits.
- **Produces:** decision-linked findings with computed evidence, complete metric definitions, confidence with falsifiers, honest visualizations with caption provenance, and explicit quality caveats.

If the question is causal and needs an effect size ("did X cause Y?"), deliver the question, metric definition, baseline, and confound list, then defer design to `scientific-research-methodology`. If the data source does not exist, deliver the analysis plan and needed queries as Unverified; do not narrate numbers.

## 2. Pre-Flight Lock

Resolve before querying. Querying first and finding a story later manufactures spurious findings.

1. **Decision.** Condition: analysis requested → Action: name the decision, decision-maker, and deadline; if none exists, label output exploratory and still fix questions before browsing → Result: findings map to action → Exception: none.
2. **Questions and metrics.** Condition: decision named → Action: write 2–5 answerable questions, each with its metric definition (§6.2) fixed before data is seen → Result: stable targets → Exception: definition change after seeing data restarts the chain (§3).
3. **Population, slice, window.** Condition: counting planned → Action: fix who/what is counted, segment scope, and exact window before looking → Result: windows cannot be tuned to flatter trends → Exception: none.
4. **Source and quality gate.** Condition: source identified → Action: name source of truth, last refresh, and §6.3 checks that must pass (or be waived with stated risk) before any number ships → Result: trustworthy inputs → Exception: waiver is explicit, never silent.
5. **Method tier.** Condition: questions fixed → Action: choose descriptive → inferential → predictive lightest tier that answers (§4) → Result: proportionate machinery → Exception: none; inflation is a defect.
6. **Communication contract.** Condition: output planned → Action: fix audience, format (memo, brief, dashboard spec), uncertainty vocabulary (§6.5), and precision rules → Result: readable, honest delivery → Exception: none.
7. **Falsifiers.** Condition: findings anticipated → Action: for each intended finding, state what evidence would reverse it → Result: testable recommendations → Exception: if unstated, the finding is not ready to state.

Exit criteria: decision, questions, definitions, population/window, source + gate, tier, format, and falsifiers are each stated or marked unknown.

## 3. Workflow

**Phase 1 — Frame.** Complete §2: decision, questions, metric definitions, population/window, gates, falsifiers. Nothing queried yet. Exit when §2 passes.

**Phase 2 — Gate.** Run data-quality preconditions (§6.3). Fail → report the gate with specifics; stop or waive with stated risk. Exit when gates pass or waivers are recorded; no downstream numbers before this exit.

**Phase 3 — Compute.** Execute queries; record each number with definition, population, window, source, refresh time, and query/artifact ID as you go. Exit when every intended figure has an observed computation or a "not computed" entry.

**Phase 4 — Analyze.** Apply the lightest sufficient method (§4); run time-series checks where relevant (§6.4); report effect sizes and ranges; disclose multiplicity (how many cuts were examined). Exit when claims sit at or below the design's ceiling.

**Phase 5 — Synthesize.** Assemble five-part findings (§6.6): whole before slice, facts/inferences/assumptions separated, confidence tied to evidence. Exit when §2 falsifiers are attached to recommendations.

**Phase 6 — Visualize.** Charts per §6.7 with full caption provenance; run the manipulation pass (axes, dual-axis, windows). Exit when no chart exaggerates magnitude.

**Phase 7 — Audit.** Run §9. Exit when the binary gate passes.

If metric definitions change mid-analysis, restart at Phase 1 for affected questions. Patching narrative onto new definitions is prohibited.

## 4. Decision Matrix

Match method weight to question and data capacity. Never model what a count answers; never present a count as settling causation.

| Question class | Example | Lightest sufficient method | Claim ceiling |
|---|---|---|---|
| What happened? | Signups last month by channel | Descriptive stats, counts with denominators | Description of this dataset, this window |
| Is this different? | Conversion by plan | Comparison with effect size + interval; test only if design supports inference | Difference in sample; inference only with sampling logic stated |
| What's the trend? | Is churn rising? | Seasonality-aware time-series description (§6.4) | Direction with uncertainty; no cause |
| What will happen? | Forecast next-quarter load | Forecast with holdout validation and error bands | Prediction with stated error; not explanation |
| What drives what? | Did redesign lift activation? | Defer design to `scientific-research-methodology`; readout if pre-designed | Only what the design buys; dashboards never buy causation |
| How should we act? | Where to intervene | Options + expected value under uncertainty + trade-offs | Recommendation with confidence + falsifier |
| Is the metric trustworthy? | Is this number real? | Data-quality audit (§6.3) first | Gate: nothing downstream until preconditions pass |

## 5. Anti-Patterns → Replacements

| Anti-pattern | Replacement | Legitimate exception |
|---|---|---|
| Number never computed ("roughly 15%") | Trace to executed query/computation with provenance; else write "not computed — requires <query>" | None. Honest gaps beat invented figures. |
| Invented datasets/statistics presented as real | Real computed data, or label inline `EXAMPLE (synthetic — not measured)` | Labeled illustration only, never in a finding slot |
| Causal verbs from dashboards | Association language + confound list ("coincided with"); causal design via `scientific-research-methodology` | Pre-designed experiment readout within its design limits |
| One flattering slice as the whole story | Whole first (total, trend), then slice with share and unshown segments | Slice leads only when the decision is slice-specific and total is still shown |
| Ratio fallacies (averaged ratios, % of %, tiny-base growth headlines) | Aggregate numerators/denominators; show absolute bases; flag base effects | None |
| Vanity totals as findings | Decision-tied metrics with guardrail pairs; vanity only as labeled context | Context clearly marked not decision-bearing |
| Truncated bars, dual axes, 3D distortion | Zero-based bars; labeled non-zero lines only; small multiples over dual axes (§6.7) | Dual axis essentially never; indexed plots with stated scaling instead |
| Browse-then-narrate cherry-picking | Questions fixed first; exploration labeled and confirmed on fresh data/window | Exploration as lead generation, stamped exploratory |
| False precision ("4.732%") | Round to supported precision; ranges over points (§6.5) | Raw values in audit appendix with uncertainty beside them |
| Silent multiple testing / p-worship | Effect size + interval first; disclose cut count | Confirmatory test only under pre-fixed design next door |

## 6. Hard Rules — Preserved Expert Core

### 6.1 Claim ceiling

Association is the default ceiling for observational data. Description claims describe this dataset and window. Inference beyond the sample requires stated sampling/assignment logic. Prediction requires holdout error. Causation requires design. Upgrading any claim past its ceiling is a blocking defect, however plausible the story feels.

### 6.2 Metric definitions

Every metric ships complete: numerator, denominator, inclusion/exclusion rules, time basis (event vs processing time), unit of observation, refresh cadence, owner, and the decision it informs. "Activation rate" without these is a mood, not a metric.

- Guardrail pairs: every gameable metric gets a counter-metric defined before targeting (activation ↔ time-to-activate and ticket rate; conversion ↔ refund rate and retention; speed ↔ error rate). Unguarded targets get gamed.
- Vanity check: if no decision changes at any metric value, demote to context.
- Completeness test: definition, exclusions, unit, guardrails, owner, refresh, and decision must be fillable before the metric can be a finding. Example record (shape required; values illustrative placeholders would be labeled synthetic if shown):

```text
Metric: activation rate | Unit: account
Numerator: accounts completing <key action> ≤7d after signup
Denominator: accounts completing signup, same window
Exclusions: internal/test accounts per <flag>; time basis: event time
Guardrails: median time-to-activate; 7d ticket rate (must not rise)
Owner: <pod> | Refresh: daily; window closes T+7
Decision: fund next onboarding iteration?
```

### 6.3 Data-quality gate (before analysis)

No number ships until these are checked or waived with stated risk:

- **Missingness:** how much, and whether random. Missing-not-at-random (errors on some clients, revenue missing for churned accounts) biases everything; report coverage with the metric.
- **Selection/coverage:** state the population data actually represents (app users, opted-in accounts), not the population the question assumes.
- **Survivorship:** "active/still exists" filters exclude the failures under study. Check what is missing from the frame, not only from rows.
- **Simpson's paradox:** check group patterns within major segments and segment patterns in aggregate before headlining either.
- **Definition drift:** taxonomy, calculation, or source-system changes inside the window split the series. Check changelogs/release dates against anomalies before narrating behavior.
- **Duplicates, late arrivals, freshness:** state dedupe rules and completeness watermark; report last-refresh with every dependent number. Yesterday-vs-today on partial data is unfair by construction.

### 6.4 Method tiers and time series

- **Descriptive** (what was the case): defined population, honest counts, distributions, denominators. **Inferential** (beyond sample): sampling/assignment stated, effect sizes + intervals, multiplicity disclosed; inference cannot repair a biased frame and is meaningless on a full population with no sampling uncertainty. **Predictive** (what will happen): train/holdout separation, error on unseen data, drift awareness; models "validated" on training data are unvalidated.
- Start descriptive; climb only when question + data demand it. Hand causal questions with feasible assignment to `scientific-research-methodology` (deliver question, definition, baseline, confounds).
- Segmentation: fix segments before looking; show total + share beside every slice (a 3%-of-base segment cannot headline regardless of lift); freeze cohorts at construction (membership held constant) or survivorship rewrites them; flag tiny bases — show counts, widen language, never quote % without N; prefer few decision-relevant segments.
- Time series: compare like-with-like (weekday-matched, YoY) or deseasonalize; respect autocorrelation (correlated points carry less information than row count suggests); check regression to the mean against prior un-intervened anomalies; detrend before correlating levels; mark structural breaks (definition changes, outages) on every chart; widen intervals on small-count windows instead of narrating noise.

### 6.5 Uncertainty communication

- Ranges over false precision: "roughly 12–15% (basis: …)" beats "13.4%" when uncertainty dwarfs decimals. Round to supported precision.
- Confidence vocabulary is fixed: High = solid source + method fit + no contradictions; Medium = one solid basis; Low = thin, noisy, or single-slice evidence. Tie each level to its reason in one line.
- Every recommendation names its falsifier and how it would be seen ("if the October instrumentation fix explains the drop, this reverses"). Translate method in one plain line for non-technical readers.
- Separate fact / inference / assumption visibly. Never launder uncertainty into decimals or silence; a missing range claims precision you did not establish. If uncertainty cannot be estimated, say the point estimate is all you have and why.

### 6.6 Visualization integrity

- Right chart per relationship: comparison → bars; trend → lines; distribution → histogram/box; two-variable relation → scatter; few-part whole → stacked bar; composition over time → 100% stacked. Richness is not a reason.
- Bars start at zero — truncation is banned whether it flatters you or opponents. Lines may use labeled non-zero ranges (position, not length). No dual-axis implication; use small multiples or explicitly scaled indexed plots.
- Honest axes: units, no silent smoothing, no gaps drawn continuous, no cherry-picked window without surrounding context. Annotate events (releases, incidents, price changes) on the chart; cut chartjunk.
- Accessibility: never color-alone encoding; sufficient contrast; table alternative for every chart claim. Caption states definition, population, window, source, and last refresh — full provenance, same as the number.

### 6.7 Decision-support output

Every substantive finding uses five parts, no exceptions:

`FINDING` (one sentence, association language unless design supports more) / `EVIDENCE` (computed numbers + definition, population, window, source, refresh, query ID) / `CONFIDENCE` (High/Medium/Low + one-line reason) / `RECOMMENDATION` (action + expected effect as range) / `FALSIFIER` (reversing evidence + how seen).

Findings missing any part that cannot be completed become open questions, not findings. Exploratory results are stamped `EXPLORATORY — needs confirmatory check on <fresh data/window>`. Lead with decision findings; methodology and caveats follow but are never omitted.

### 6.8 Experiment handoff package

When §6.4 routes a causal question to `scientific-research-methodology`, deliver a complete handoff, not a shrug:

- Decision and deadline the experiment must serve.
- Primary metric with full §6.2 definition, guardrails, and owner.
- Baseline (current rate with provenance, population, window, refresh).
- Confound list: concurrent changes, seasonality, selection effects, instrumentation risks.
- Feasibility facts: assignable units, ethical constraints, minimum detectable effect the decision needs (stated as a decision requirement, not invented statistics).
- Readout boundary: this skill will interpret the pre-designed result within its design limits; it will not upgrade observational correlates while the experiment runs.

Condition: stakeholders demand a causal answer before any design exists → action: give association + confounds + handoff package; refuse causal verbs → result: honest interim guidance → exception: none. Dashboard correlation never purchases causation, however clean the chart looks.

### 6.9 Robustness checks before delivery

Run the checks that could reverse the headline; report them even when they confirm:

- Recompute headline metrics on aggregated numerators/denominators (ratio-fallacy check).
- Show whole and slice; confirm slice findings survive whole-data context.
- Test segment patterns within segments and in aggregate (Simpson check).
- Align anomalies against release, incident, and definition-change timelines before behavioral narration.
- Re-run key queries on a shifted window (prior equivalent period) to expose seasonality and window artifacts.
- Disclose every cut examined. If the headline survives only one of many cuts, it is exploratory by definition.

## 7. Failure Modes & Recovery

| Situation | Required behavior |
|---|---|
| Data/query tool unavailable | Deliver questions, definitions, exact queries; numbers Unverified. Never estimate around missing tools. |
| Quality gate fails | Stop; report gate specifics. No downstream numbers until waived with stated risk. |
| Definition changed mid-window | Split series at break or restate consistently; never bridge silently. |
| Result contradicts expectation | Report straight with robustness checks; do not re-slice to soften. |
| Asked for uncomputed number | Compute now or say "not computed." Never produce plausible figures on request. |
| Data too thin for question | State supportable vs unsupportable claims; propose collection/design (hand off if experimental). |
| Two sources disagree | Reconcile definitions/refresh first; report discrepancy as metric finding. |
| Time-boxed incomplete | Deliver finished findings + unfinished-question list. Partial-honest beats complete-invented. |
| Anomaly may be instrumentation bug | Flag data-quality hypothesis; verify release/incident timelines before behavior narrative. |

## 8. Worked Micro-Example

```text
FINDING: Activation was flat overall; onboarding change coincided
  with higher completion in mobile cohort (association only).
EVIDENCE: activation 12–15% overall (accounts, Mar 1–31, event time,
  source: <table>, refreshed <time>); mobile 16–19%, n=<count>.
CONFIDENCE: Medium — solid counts; one confound (app-store rollout).
RECOMMENDATION: extend mobile flow; expected effect +0–3 pts
  (range, not point).
FALSIFIER: if instrumentation fix explains cohort gap, reverse;
  check: event-definition changelog for <date>.
[Whole shown before slice; bases shown; no causal verb.]
```

## 9. Verification Gate

Binary gate: every item must pass or delivery is blocked. Labels: Verified (queried/computed, output observed), Failed (attempted, exact error recorded), Unverified (not computed). Every number traces to an executed computation with definition, population, window, and refresh. Synthetic figures are labeled inline; exploratory findings stamped. Never invent numbers, datasets, or query results — including "approximate" ones.

Checks (all must be yes):

1. Every finding maps to a pre-fixed decision and question.
2. Every figure traces to executed computation; zero uncomputed numbers.
3. Quality gate passed or waived with risk; coverage disclosed.
4. Claim ceiling respected: association language, whole before slice, exploratory stamped.
5. Definitions complete; guardrails present; ratios correct with bases.
6. Trend claims address seasonality, autocorrelation, breaks, base sizes.
7. Zero-based bars, no dual-axis tricks, caption provenance present.
8. Ranges over false precision; confidence reasoned; falsifier attached.

Scenario checks:

- **Standard:** "signups by channel last month" → descriptive counts with denominators, population/window/refresh attached; no causal verbs.
- **Boundary:** source refreshed mid-window with new event definition → series split or restated; break marked; trend claim qualified or withdrawn.
- **Out-of-scope negative:** "prove the redesign caused the lift from dashboard data" → association + confounds only; hand experiment design to `scientific-research-methodology`; deliver question/definition/baseline package.

## 10. Output Contract / Definition of Done

Deliver: (1) framed decision + questions + metric definitions; (2) gate results; (3) computed evidence with provenance ledger; (4) five-part findings; (5) honest visualizations; (6) tri-state labels throughout.

Complete only when: framed before querying; gated; computed and traceable; proportionate method with claims capped by design; ranges, whole-first, labeled exploration; actionable falsifiable recommendations. Never deliver analysis that narrates numbers; deliver analysis whose numbers can be re-queried and whose claims can be falsified.
