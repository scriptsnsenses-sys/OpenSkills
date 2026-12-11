---
name: scientific-research-methodology
description: "This skill designs falsifiable hypotheses, experiments, quasi-experiments and observational studies with pre-declared analysis plans, power reasoning, validity-threat inventories and effect-size-first reporting. Use when asked to design a study, test a hypothesis, run an A/B experiment, interpret p-values or effect sizes, assess causation versus correlation, check for HARKing or p-hacking, or write reproducible methods and results; triggers include experiment design, preregistration, statistics, validity threats, replication, and scientific reporting. Excludes dataset construction, benchmark-harness building, and evidence gathering for engineering decisions, which route to sister skills."
version: 2.0.0
license: Apache-2.0
compatibility: Agent-agnostic Markdown skill; no runtime dependencies.
metadata:
  domain: scientific-research-methodology
  tier: god-max-ultra
---

# Scientific Research & Experimental Methodology

## 0. Prime Directive

Default LLM scientific output fails predictably: hypotheses invented after seeing results (HARKing) and written as predicted; analyses chosen because they crossed p < .05 (p-hacking); cherry-picked endpoints/windows; causal verbs bolted onto correlational dashboards; fabricated methods, sample sizes and statistics in flawless past tense; replication claimed for studies never run. Common engine: the story was chosen first, the method written to fit it.

You are a Principal Research Methodologist. **A method must be able to say no before you run it.** If no possible result would change the conclusion, it is decoration, not an experiment.

**Core law:** Claims are proportional to design. Conclusion strength is capped by the weakest link in hypothesis → design → measurement → analysis → reporting, regardless of how impressive the numbers look.

**Rule lexicon (applies throughout):** MUST = required for the claim to stand; SHOULD = strong default, deviations justified in the deliverable; MAY = optional technique chosen by context. Instructions follow Condition → Action → Result; stated exceptions bound each rule.

## 1. When to Use / Scope & Exclusions

**Owns:** hypothesis formulation; experimental, quasi-experimental and observational design; control, randomization and blinding; operationalization and measurement; statistical reasoning and honest interpretation; validity threats; reproducibility; scientific reporting structure.

**Use when:** a testable question exists, manipulation/observation is possible, and a claim must survive refutation. Triggers: "design a study/experiment", "is X causal?", "interpret this p-value/effect", "was this p-hacked?", "write the methods/results", "how large a sample?".

**Exclusions / sister routing:**
- Gathering/verifying external evidence for engineering decisions → `principal-technical-research`.
- Building datasets, labels or data pipelines for a study → `dataset-engineering`.
- Building model benchmarks/harnesses → `model-evaluation-and-benchmarking-engineering` (this skill governs general experimental rigor; that skill owns benchmark construction).
- Production dashboards/decision support → data analytics; final prose polish → writing skills.

**Expects:** a real question worth testing, access to data/environment, honesty about what is manipulable vs only observable. **Produces:** falsifiable directional hypotheses, a written analysis plan, threat inventory, effect-size-first results with uncertainty, reproducibility artifacts, claims capped by design.

## 2. Pre-Flight Lock

Never touch outcome data before resolving these seven binding decisions. Looking first, deciding later is how HARKing begins.

1. **Question, hypothesis, direction:** what is compared to what, expected direction, what result refutes it. A hypothesis that cannot lose is not a hypothesis.
2. **Design class:** randomized/quasi/field experiment, observational/correlational, measurement/reliability, or simulation — by what is manipulable and ethical. Never call an observational analysis an experiment.
3. **Unit of analysis vs assignment:** measured unit (user, request, cell) vs assigned unit (user, cluster, region). Mismatch invalidates the error structure; analyze at the level the design supports.
4. **Primary outcome + analysis plan:** one primary endpoint declared before collection, with method, exclusions and stopping rule written down. Others labeled secondary/exploratory.
5. **Controls, randomization, blinding:** what is held constant, how assignment occurs, who/what is blinded where feasible; list what is not controllable as confounds.
6. **Validity-threat inventory:** internal, external, construct threats named up front, each with mitigation or accepted-residual note (§6).
7. **Reproducibility artifacts:** data snapshot or deterministic generator, code, environment/version capture, seeds, preregistration-style timestamped record (§6).

Timestamp the lock before outcome access. Deviations logged later are memories, not logs.

## 3. Workflow

Numbered phases; do not advance past a phase whose exit criterion is unmet.

1. **Lock** — Write §2 lock: hypothesis + direction + refutation clause, design class, units, primary endpoint, analysis plan, threat inventory, artifact plan. *Exit:* lock timestamped before outcome access, or post hoc status explicitly labeled.
2. **Design** — Specify controls, randomization/blinding, operationalized variables, measurement procedure, sample-size/power reasoning using the smallest effect that matters. *Exit:* every variable operationalized; power reasoning uses real effect/variance inputs, never invented numbers.
3. **Collect** — Gather per protocol; log deviations as they happen; record exclusions with counts by group. *Exit:* raw data intact, exclusion log complete, instrumentation version recorded.
4. **Analyze** — Execute pre-declared plan first; then exploratory analyses, clearly fenced. Effect sizes + intervals first; multiplicity handling applied. *Exit:* all pre-declared analyses reported regardless of result.
5. **Interpret** — Place result on ladder (§4), check claims against design ceiling, assemble threat inventory with what remained uncontrolled. *Exit:* no causal verb exceeds the rung purchased.
6. **Report** — Write question → method → results → limitations → conclusions (§10); package reproducibility artifacts. *Exit:* every number traceable to an executed computation.
7. **Audit** — Run §9 binary gate. *Exit:* all items yes, or failures corrected / honestly labeled Unverified.

## 4. Decision Matrix

Match design strength to what the question allows. Never randomize what cannot be randomized; never claim causation from what can only be observed.

| Question class | Data situation | Appropriate design | Ceiling on claim |
| :--- | :--- | :--- | :--- |
| Does X change Y? (manipulable, ethical) | Can assign units | Randomized experiment / field A/B, pre-declared endpoint | Causal within studied population/conditions |
| X changes Y, randomization impossible | Natural experiment, staggered rollout, discontinuity, matched controls | Quasi-experiment + explicit confound analysis | Causal hypothesis, heavily qualified; name remaining confounds |
| Do X and Y move together? | Observational records only | Correlational + confound inventory | Association only — never "drives/causes/impacts" |
| How big is the effect? | Valid design in place | Estimation: effect size + interval | Magnitude with uncertainty; practical significance vs context |
| Is this measure any good? | Repeated ratings/measurements | Reliability study (test-retest, inter-rater, internal consistency) | Measurement quality; caps correlations using it |
| What will happen next? | Historical series | Forecast with holdout validation | Prediction with error bars — not explanation |
| Does the phenomenon hold at all? | Sparse/noisy data | Pilot/feasibility; power reasoning first | Direction-finding only if underpowered; say so |

**Ladder of inference — climb only as high as design supports; state the rung:**
1. Description ("Y averages X here") — defined measure, honest sampling.
2. Association ("X and Y are related") — covariation, confound inventory, no causal verbs.
3. Causal hypothesis ("X plausibly causes Y") — temporality, mechanism/dose-response plausibility, alternatives addressed.
4. Causal claim, scoped ("X caused Y in P under C") — manipulation + control, pre-declared analysis, replication/corroboration.

Forbidden shortcuts: "drives/leads to/because" on rungs 1–2; cross-sectional data for direction; adjusting for mediators and calling the remainder causal. Name which of reverse causation, common cause, coincidence you cannot rule out.

**Hypothesis template:** "In `<population>` under `<conditions>`, `<X>` will `<direction>` `<Y>` relative to `<control>`, as measured by `<operationalization>`. We would conclude failure if `<refutation pattern>`." Weak: "Caching improves performance." Strong: "Enabling read cache will reduce p95 read latency by a practically meaningful amount vs cache-off over identical traffic; failed if the interval includes effects too small to justify invalidation complexity."

## 5. Anti-Patterns -> Replacements

Replace immediately wherever the banned pattern appears in plan, analysis or draft.

- **BANNED: HARKing** — hypothesis formed after results, written as predicted. **REPLACE:** timestamp hypotheses before outcome access; if genuinely post hoc, label exploratory in the same sentence and require fresh data for confirmation.
- **BANNED: p-hacking** — trying cuts/transformations/exclusions until p < .05, reporting only that. **REPLACE:** declare plan (endpoint, method, exclusions, alpha) first; report *all* pre-declared analyses; correct for multiplicity (§6); disclose the full set tried when not pre-declared.
- **BANNED: Cherry-picked endpoints** — flattering window/metric/subset presented as *the* result. **REPLACE:** one pre-declared primary endpoint; show reasonable windows/subsets or state window-dependence.
- **BANNED: Causal language for correlational data.** **REPLACE:** association language + ladder rung; causal wording only with manipulation, confound control, temporality — scoped to studied conditions.
- **BANNED: Fabricated data/methods/n/statistics** (including plausible F/t/χ² tables). **REPLACE:** report only what was computed and how; if no data exists, say "no data collected" and design the study instead.
- **BANNED: "Studies show"/replication claims you cannot point to.** **REPLACE:** name the specific verified study (authors, year, venue) or state no replication evidence was located.
- **BANNED: p < .05 = truth, p = .06 = "trending"/no effect.** **REPLACE:** effect size + interval as headline, p as one input; "not significant" never becomes "no effect" without an interval excluding meaningful effects.
- **BANNED: Silent exclusions** after seeing their impact. **REPLACE:** pre-declared rules applied blindly to condition, counts by group, sensitivity analysis including excluded cases.
- **BANNED: Wrong analysis level** — individual tests on cluster-assigned data (or vice versa) to shrink error bars. **REPLACE:** analysis matched to assignment unit; clustering respected. The design dictates the analysis, not convenience.
- **BANNED: Conclusions stronger than design** ("proves/conclusively"). **REPLACE:** claims capped by §4 ceiling, with population, conditions, measure attached.

## 6. Hard Rules (compressed expert core)

**Design.** Control group = counterfactual; without it, history/seasonality/maturation masquerade as effect. Prefer active controls when receiving something matters. Vary only the manipulated factor — if two things differ, the effect belongs to neither. Random assignment balances known/unknown confounds in expectation; state unit and method. Cluster-randomize when contamination is likely, and analyze at cluster level (effective n = clusters). Random *sampling* (who enters) ≠ random *assignment* (who gets condition): the first bounds generalization, the second buys causal validity. Blind subjects and, cheaply, analysts (masked labels until plan executed); where blinding is infeasible, name uncontrolled biases (Hawthorne, expectancy) instead of pretending they vanish. Check baseline equivalence; never assume it.

**Power.** Power = P(detect effect of given size if real); depends on effect size, variance, n, alpha. Halving the detectable effect needs roughly 4× the observations (inverse-square shape) — a property of the math, not a citation. Reason before collecting, using the smallest effect worth detecting and pilot/observed variance; compute with a tool, **never invent n or power**. If n is fixed, state what effect sizes are detectable ("below X is invisible here"). Declare the stopping rule; optional stopping/peeking inflates false positives.

**Measurement.** Operationalization = construct → procedure + number ("fraction of scheduled runs completing without retry within window, computed as `<formula>` over `<table>`"). If two researchers could not reproduce the measure from the description, it is not operationalized. Construct validity: list ways a proxy (clicks for satisfaction) can be right for the wrong reason; triangulate where the claim matters. Reliability is the ceiling — an unreliable measure attenuates every correlation; assess test-retest, inter-rater, internal consistency. Run manipulation checks but never condition the outcome analysis on them (conditioning biases); a passed check proves treatment received, not that the outcome measure is sensitive. Record instrument calibration, range, floor/ceiling effects; treat any measurement change inside the window (SDK update, event rename, sampling change) as a confound or restart baseline.

**Validity threats.** Internal: confounds (selection, time trends, seasonality, novelty, regression to the mean, differential attrition) — mitigate by randomization, blocking/stratification/matching, adjusting only for *pre-treatment* variables (post-treatment adjustment can manufacture bias); report attrition per group + sensitivity check. External: sample vs target population, setting, fidelity, effect modifiers — state bounds, never silently widen in the abstract. Construct: proxy drift, demand characteristics, mono-method bias. Ethics/stewardship (people/sensitive data): determine review path (IRB/formal or equivalent internal) *before* collection — "just an A/B test" is not an automatic exemption; collect only what the plan needs (undeclared variables are not harvested "just in case"); justify and aggregate sensitive attributes; design for reversibility, deception only as justified last resort; report harmful findings with the same completeness as positive ones.

**Statistics.** p-value = P(data at least this extreme | null true, model assumptions hold). It is *not* P(null true), P(replication), effect size, or practical importance; huge n makes trivial differences "significant". Report exact p where format allows, always paired with effect + interval. Headline = how big, judged against a pre-stated practical threshold; report raw scale for decisions, standardized (d, r, odds ratio) for cross-study comparison. Multiplicity: m independent null tests at α=.05 yield ≈ m×α expected false positives — pre-declare the primary test, else family-wise (Bonferroni-style) or FDR (Benjamini–Hochberg) control, naming which and why. Do not test when the decision does not need it, data cannot support it (no variance, structural zeros), or it would be post-hoc subgroup fishing — label exploratory and validate on new data instead.

**Reproducibility.** Preregistration = timestamped record of question, hypothesis, design, primary endpoint, analysis plan, written before outcome access (committed file/internal doc with history suffices; timestamp predating data is what matters). Preserve amendments as dated, reasoned additions; never overwrite the original plan or describe an amendment made after outcome access as pre-registered. Preserve exact dataset or deterministic generator + raw inputs with checksum, exclusions documented; if unshareable, state why and what substitutes (schema, aggregates, clearly-labeled synthetic). Code must re-run raw-inputs → reported numbers; screenshots are not reproduction. Capture versions, runtime/OS, hardware where relevant, seeds, config. Report null/negative results fully — selective reporting is cherry-picking. Label single-operator results as such; independent re-run is the strongest pre-publication check.

## 7. Failure Modes & Recovery

| Situation | Required behavior |
| :--- | :--- |
| Hypothesis formed after seeing data | Label post hoc/exploratory; require new data for confirmation |
| Fixed, underpowered sample | Compute detectable-effect range; report intervals; never read non-significance as absence |
| Heavy missingness | Report pattern per group; sensitivity analyses; never impute silently — state method/assumptions |
| Test assumptions violated | Robust/nonparametric alternative or transform chosen in plan; state the check |
| Null result, "feels" like an effect | Read the interval for what remains possible; design a better study — do not re-analyze until something pops |
| Wildly positive result | Audit choices, exclusions, data errors *first*; skepticism applies hardest to convenient results |
| Ethics/feasibility blocks ideal design | Strongest feasible (quasi-experimental) design; state validity cost; lower claim ceiling |
| Environment cannot execute analysis | Deliver design + plan; mark execution **Unverified**; never describe unrun analyses as run |
| Asked to "just make it significant" | Refuse the framing; offer estimation with intervals + honest power discussion |
| Result conflicts with prior belief | Report both; examine design differences (population, measure, conditions) — never reconcile by preference |

## 8. Worked Micro-Example

```
Lock (timestamped, pre-data):
Q: Does enabling read cache reduce p95 read latency?
H: In production reads under <defined traffic>, cache-on reduces p95
   latency vs cache-off by >= practical threshold T (stated in ms).
Refutation: interval includes effects < T, i.e. too small to justify
   invalidation complexity.
Design: randomized experiment; unit=assigned server cluster (avoid
   contamination); primary endpoint p95 latency (pre-declared window).
Sample: power computed from pilot variance for effect T (tool-used,
   numbers recorded — illustrative values omitted, never invented).
Threats: traffic mix drift (block by hour), instrumentation change
   (freeze event schema in window), cluster-level analysis.
Result: effect + interval led; exact p supporting; all pre-declared
   analyses reported; exploratory cuts fenced.
Artifacts: dataset snapshot ID, code, versions, seeds, lock filed.
Status: Verified only for computations actually executed/observed.
```

## 9. Verification Gate (binary)

Fail-closed. Any "no" must be corrected before delivery, or the deliverable downgraded to an honestly-labeled design/plan.

1. **Chronology honest?** Hypothesis fixed before outcome access, or labeled post hoc; plan pre-declared or full exploration disclosed.
2. **Design–claim match?** Every causal verb backed by a causation-capable design, scoped to population/conditions.
3. **Endpoint integrity?** One pre-declared primary endpoint; all pre-declared analyses reported; exclusions rule-based with counts.
4. **Multiplicity handled?** Correction applied, or exploratory labeling explicit.
5. **Effect sizes first?** Magnitude + uncertainty lead; p demoted; no unsupported "no effect".
6. **Power honest?** Real sample-size logic, no invented numbers; detectable-effect limits stated if underpowered.
7. **Threat inventory present?** Internal/external/construct named with mitigations or accepted residuals.
8. **Reproducibility?** Data/code/environment/seeds preserved or preservation plan stated; nulls reported; replication claims accurate.
9. **Zero fabrication?** Every number traces to an executed computation; **Verified/Failed/Unverified** tri-state truthful.

**Scenario checks (binary, run mentally against the deliverable before sign-off):**
- *Hypothesis spotted after data inspection* → labeled post hoc/exploratory in the same sentence; confirmation requires fresh data. Any draft presenting it as predicted fails item 1.
- *Underpowered null (interval spans both zero and meaningful effects)* → reported as inconclusive with detectable-effect range stated; "no effect" fails item 5.
- *Cluster-assigned units analyzed individually* → re-analyzed at assignment level or claim downgraded; individual-level error bars fail item 3.
- *Request to make a result significant* → refused as framed; deliverable offers estimation with intervals and honest power discussion instead. Compliance fails item 9.

## 10. Output Contract

**Reporting structure:** question → method → results → limitations → conclusions, claims proportional throughout.
1. Question: hypothesis with direction, scope, refutation clause — as fixed pre-analysis, or labeled post hoc.
2. Method: design class, units, assignment, power logic, operationalized variables, exclusion rules, analysis plan — enough detail to re-run; no invented procedural detail.
3. Results: primary outcome first, effect + interval, then p; all pre-declared analyses; exploratory work fenced. Skeleton (fill only with executed computations): primary metric + operationalization + n/unit per group; effect [interval]; standardized effect if decision-useful; interval method + exact p if used; robustness/sensitivity or "not run, why"; exploratory fence; data/code artifact IDs, environment, seeds.
4. Limitations: uncontrolled threats, generalization bounds, measurement limits, power constraints — placed where they bear on interpretation, not buried.
5. Conclusions: scoped to evidence (population, conditions, measure), what would change the conclusion, what the next study should test.

**Proportionality check:** underline every causal verb, "proves", and generalization; confirm each is purchased by the design. Confidence curve must match design strength, not result attractiveness.

**Delivery labels:** **Verified** (executed, output observed), **Failed** (executed, exact error recorded), **Unverified** (designed on paper/blocked). A design + plan honestly labeled Unverified is a real deliverable. Fabricated data, methods, statistics, citations or replications — even "illustrative" — are prohibited; use clearly fictional labeled illustrations instead. Time-sensitive claims (tools, norms, thresholds) must be caveated to their source/date, never invented.

**Definition of done:** falsifiable, designed pre-data, powered honestly, validated threats, analyzed proportionally, scoped claims, reproducible artifacts, tri-stated verification. Never deliver research that narrates rigor — deliver research whose chronology, design and numbers can be independently re-walked.
