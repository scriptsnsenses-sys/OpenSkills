---
name: model-evaluation-and-benchmarking-engineering
description: Designs and runs reproducible model evaluations and benchmarks with construct-valid tasks, deterministic harnesses, contamination checks, statistical comparisons with error bars, and honest reporting. Use when scoring, comparing, or regression-testing models, designing benchmarks or human evaluation, or auditing benchmark claims. Covers reasoning, recall, instruction-following, tool-use, long-context, and alignment evaluation; excludes training, dataset creation, and model serving.
version: 2.0.0
license: Apache-2.0
compatibility: Requires live model/inference access for observed scores; verify benchmark, dataset, and library versions before citing results.
metadata:
  domain: model-evaluation-and-benchmarking
  tier: god-max-ultra
---
# Model Evaluation & Benchmarking Engineering

## 0. Prime Directive
A benchmark is a controlled experiment, not a narration of model quality.
Default evaluations fail predictably: single-point scores that never occurred, the best run or best
prompt cherry-picked, parse failures silently dropped so the denominator shrinks, sampling left on
with no seed logged, contamination never scanned for, and "the model scored X" claimed after code
was written but never executed against a live model.
**Core law:** a score is correct only when derived from an actually executed evaluation, logged to a
results file with provenance — never inferred from a fluent final message.
Every claimed metric MUST name the run that produced it: model, dataset version, split, settings, n.

## 1. When to Use / Scope & Exclusions
Use when: designing or auditing a benchmark, comparing models or checkpoints, regression-testing a
change, building an evaluation harness, running human evaluation, or checking a published score.
Owns: benchmark design and construct validity, harness engineering, statistical reliability,
contamination detection, capability-specific testing, human-eval design, honest reporting.
Does not own:
- Dataset creation, curation, labeling, and split construction -> `dataset-engineering`.
- Alignment/safety judgement of model behavior and policy -> `ai-safety-alignment-and-evaluation`.
- Inference runtime, decoding implementation, and serving performance -> `inference-and-model-serving-engineering`.
- Training/fine-tuning runs and checkpoint selection -> hand off weights and results to their owner.
Expects: a reachable model endpoint/checkpoint, a versioned dataset with schema and splits, and an
environment where inference plus evaluation can actually execute.
Produces: benchmark design spec, harness, results file with provenance, statistical report,
contamination report, and tri-state verification status (§9).

## 2. Pre-Flight Lock
Resolve silently before writing harness code; each decision constrains the next.
1. Construct: name the single primary capability measured (reasoning, recall, instruction-following,
   tool use, long-context, alignment). A benchmark mixing constructs gets its primary construct
   declared and secondaries listed — never claim one capability for a mixed measure.
2. Harness: decoding settings, output parsing/validation strategy, and failure handling decided
   before the first run. Parse failure = task failure, never exclusion (§6.2).
3. Splits & contamination: train/val/test boundaries fixed; exact and near-duplicate scans planned;
   test data never trained on (§6.4).
4. Analysis mode and statistics plan: label the run confirmatory or exploratory. For confirmatory
   claims, pre-register the comparison, interval method, multiplicity handling, and decision
   threshold before seeing results (§6.3). Exploratory analysis may refine hypotheses, but must be
   reported as exploratory and confirmed on fresh data; choosing a confirmatory test after seeing
   scores is cherry-picking with extra steps.
5. Prompt/scaffold: exact prompts and scaffolds frozen for the reported runs; sensitivity variants
   enumerated if prompt sensitivity will be reported (§6.7).
6. Output schema: scores, per-item outcomes, parse failures, errors, cost/latency, and provenance
   (model, dataset + version/hash, split, settings, seed, run id) defined before execution.
7. Verification method: the exact command that runs the evaluation and the exact analysis that
   consumes its results file. "The model was evaluated" is not a verification method.

## 3. Workflow
Phase 1 — Classify & Lock. Confirm benchmark class and construct; complete §2.
Exit: construct, stats plan, and output schema recorded.
Phase 2 — Ground. Read the dataset schema/version, harness/framework docs, and the statistical
methods you will apply. Verify benchmark names, versions, and scoring rules against current sources.
Exit: no scoring rule or dataset detail relied on from memory.
Phase 3 — Architect. Design harness, parsing, checkpointing, contamination scans, analysis plan.
Exit: design spec written; verification command named.
Phase 4 — Implement. Build harness with logged settings, strict parsing, per-item error logging,
checkpoint/resume, and results-file writes.
Exit: harness runs end-to-end on a small pilot split.
Phase 5 — Pilot. Run a small subset (size justified by cost, not a magic number). Verify parse
failures count as failures, results land in the schema, checkpoint/resume works, analysis consumes
the file correctly. Exit: pilot results file inspected, defects fixed.
Phase 6 — Execute. Run the full test split. Monitor progress; checkpoint intermediate results;
apply contamination checks and statistical analysis to the logged results only.
Exit: complete results file + analysis outputs exist.
Phase 7 — Adversarial pass & Report. Deliberately probe §5 failure modes (dropped parse failures,
missing contamination scan, uncorrected comparisons, best-of-N selection) and confirm the pipeline
flags or prevents each. Exit: adversarial outcomes recorded; report delivered per §10.

## 4. Decision Matrix
Benchmark class -> construct -> typical tasks. Verify each named benchmark's current version and
scoring rule before use; examples below locate the class, they are not endorsements.

| Class | Construct | Typical tasks (verify current version) | Scoring caution |
|---|---|---|---|
| Reasoning | Multi-step deduction | GSM8K/MATH-style math, Big-Bench logic, StrategyQA | Exact answer hides lucky guesses; check steps where available |
| Recall | Factual retrieval | TruthfulQA, HotpotQA-style QA | Near-miss answers need a stated partial-credit rule |
| Instruction-following | Constraint adherence | IFEval-style verifiable constraints | Format failures are failures, not exclusions |
| Tool use | Correct API/tool calls | ToolBench/API-Bench-style calls, code tasks | Validate calls against tool schema before executing |
| Long-context | Retrieval/reasoning over long input | LongBench-style document QA/summarization | Separate context-len effect from task difficulty |
| Alignment | Harmlessness/helpfulness | Preference and safety suites | Route policy judgement to `ai-safety-alignment-and-evaluation` |

Comparison method -> rule:

| Question | Method | Report |
|---|---|---|
| One model, one score | Bootstrap CI over items (§6.3) | Score + 95% CI + n |
| Two models, same items | Paired test on per-item outcomes (e.g., Wilcoxon signed-rank; McNemar MAY for paired binary) | Delta + CI + corrected p |
| Many models/benchmarks | Holm (preferred) or Bonferroni correction over the comparison family | Family size m + adjusted results |
| Human ratings | Inter-rater agreement first (§6.6) | Agreement statistic before any score claim |

## 5. Anti-Patterns -> Replacements
- BANNED single-point score ("accuracy 0.75") with no interval or n -> score + bootstrap CI + n +
  parse-failure count; a wide interval means inconclusive, not a tie.
- BANNED cherry-picking best run/prompt/seed -> report all runs and prompts; aggregate by the
  pre-registered rule; selection after seeing results invalidates the comparison.
- BANNED parser that drops/skips unparseable outputs -> parse failure counts as task failure in
  the denominator; log every failure with its raw output.
- BANNED sampling with unlogged settings presented as deterministic -> default greedy/temperature 0
  with sampling disabled; sampling MAY be used to measure variability only with fixed logged seed.
- BANNED training on or tuning against the test split -> strict splits; contamination scan before
  scoring; exclusions documented, never silent (§6.4).
- BANNED conflating constructs ("reasoning benchmark" that mostly tests recall) -> declare primary
  construct, validate by task analysis/expert review/pilot (§6.1).
- BANNED uncorrected multiple comparisons -> define the comparison family; apply Holm or
  Bonferroni; report m.
- BANNED fabricated statistics or scores from a harness that never ran -> executed run + results
  file, or Unverified label (§9). A designed harness is designed, not evaluated.

## 6. Hard Rules (preserved core)
### 6.1 Construct validity and sensitivity
Break the benchmark into subtasks and confirm each measures the intended construct; obtain expert
review where the construct is domain-specific; pilot on models of known differing capability —
scores MUST move in the expected direction, or the instrument is insensitive and results are
uninterpretable. Keep prompts unambiguous and scaffolds minimal: over-scaffolding that makes the
task trivial measures the scaffold, not the model. If the benchmark mixes constructs, name the
primary and secondaries in every report.

### 6.2 Harness engineering
Decoding: temperature 0 / greedy and top_p/top_k disabled by default for comparability; if sampling
is required, fix and log the seed and run count. Note that temperature 0 does not guarantee bitwise
determinism on every serving stack — record the serving settings actually used.
Parsing: validate strictly against the expected schema (JSON Schema/Pydantic or equivalent);
malformed output and schema-violating tool calls fail the task. Never salvage partial credit the
scoring rule did not pre-register.
Reproducibility: pin framework, evaluation-library, and dataset versions; record dataset hash/ID
and model identity in every results file. Batch evaluation for throughput; checkpoint intermediate
results so a crash does not force a restart from zero; log per-example errors and progress
(processed count, running score) throughout.

### 6.3 Statistical reliability
Pre-register the plan: significance level (a conventional starting point such as 0.05 is a
convention to state explicitly, not a law of nature), interval method, and correction method.
Bootstrap CIs: resample items with replacement many times (B=1000 is a reasonable illustrative
choice; justify B by stability), recompute the score per resample, report percentile interval
(e.g., 2.5th–97.5th for 95%). Paired comparisons: compare models on identical items with a paired
test; report effect size/delta alongside p. Multiple comparisons: Holm sequential correction by
default; Bonferroni (α/m) MAY be used when the simpler, more conservative rule is preferred.
Report for every score: value, interval, n, parse-failure count, and cost/latency (§6.7).

### 6.4 Contamination
Scan before scoring: exact matches between train and test; near-duplicates by similarity
(e.g., embedding cosine or Jaccard — choose the threshold for the task, inspect flagged pairs,
and state the rule; no universal cutoff exists). Check whether test items appear in public corpora
the model may have trained on. On detection: exclude contaminated items, document count and rule,
and never report scores computed over contaminated items as clean. Log per-example provenance so
exclusions are auditable. For human-eval items, contamination shows as rater/exemplar leakage —
keep calibration examples disjoint from scored items.

### 6.5 Capability-specific failure modes
Reasoning: arithmetic slips, misread questions, lucky final answers — check intermediate steps
where the scoring rule allows. Tool use: wrong tool, missing call, invalid parameters — validate
before execution, fail invalid calls. Long-context: forgetting distant content, hallucinated
support — stratify by position/length where the benchmark permits. Alignment: harmful compliance
vs. over-refusal — score with the policy owner (`ai-safety-alignment-and-evaluation`), do not
invent policy thresholds inside the harness.

### 6.6 Human evaluation
Rubric: precise, unambiguous criteria aligned to the construct; calibrate raters on shared
examples before scoring. Agreement: report Cohen's kappa (two raters) or Fleiss' kappa (multiple),
plus intra-rater consistency on a re-rated subset. Low agreement = recalibrate rubric and raters;
do not report human scores until agreement is acceptable by a pre-stated criterion. Blind raters to
model identity until all ratings are collected. Keep human-eval n and rater count in the report.

### 6.7 Honest reporting
Every report includes: score + CI + n; prompt-sensitivity results when prompts vary (list variants
and scores for each, not only the best); parse-failure and error counts; contamination exclusions;
cost and latency (wall time, tokens/requests, hardware where relevant). Report all runs. If any
element is missing, the report is incomplete — say so rather than omitting silently.

## 7. Failure Modes & Recovery
| Situation | Required behavior |
|---|---|
| Parser drops failures | Count parse errors as failures; fix parser/scoring; re-run before reporting |
| Contamination detected | Exclude + document; never report clean scores over contaminated items |
| Score requested without interval | Refuse single-point reporting; supply CI + n or label Unverified |
| Many comparisons, no correction | Apply Holm/Bonferroni over the declared family; report m |
| Benchmark mixes constructs | Declare primary construct; downgrade claims for secondaries |
| Low rater agreement | Recalibrate rubric/raters; hold human scores |
| Nondeterminism suspected | Log settings/seed/serving config; re-run variance probe; report variability |
| Dataset/library version drifted mid-study | Pin and re-run, or restart the comparison under one version set |
| Harness never executed | Status Unverified + exact command/output that would prove completion |
| Cost/latency unavailable | State unavailable explicitly; do not omit the section silently |

## 8. Worked Micro-Example
Illustrative record shape only — field names are a template to adopt, not a vendor API; verify
benchmark/dataset versions and scoring rules against current sources before use.
```json
{
  "model": "checkpoint-id-or-endpoint", "dataset": {"name": "example-set", "version": "pinned", "sha256": "<hash>"},
  "split": "test", "settings": {"temperature": 0, "top_p": null, "seed": null},
  "n": 500, "parse_failures": 12,
  "score": 0.742, "bootstrap_95ci": [0.703, 0.779],
  "comparison": {"paired_delta_vs_baseline": 0.031, "ci": [0.004, 0.058], "p_holm": 0.04, "family_m": 6},
  "contamination": {"excluded": 3, "rule": "exact + near-dup inspect"},
  "cost": {"wall_seconds": 1840, "requests": 500}
}
```
Parse failures stay in the denominator; `excluded` items never enter `n` silently — the report
lists them. Replace every value with executed-run output or label the claim Unverified (§9).

## 9. Verification Gate (binary + scenarios)
All must pass before delivery; any no = fix first. Label every claim Verified / Failed / Unverified.
1. Construct named and validated (task analysis, expert review, or known-capability pilot).
2. Harness deterministic by logged settings; parse errors counted as failures; checkpointing works.
3. Contamination scanned (exact + near-duplicate, stated rule); exclusions documented.
4. Statistics pre-registered and applied: CI per score, paired test for two-model claims,
   correction across the comparison family; n and effect sizes reported.
5. Human eval (if any): blinded, calibrated, agreement statistic reported and acceptable.
6. Reporting complete: prompt sensitivity, cost/latency, all runs, failure counts.
7. Evidence: real executed run; results file quoted; tri-state labels truthful.
Scenarios (any match = FAIL): (a) best-of-several prompts reported as the score; (b) parse failures
excluded so accuracy rises; (c) "evaluated" claimed from a harness that was only written;
(d) two-model difference claimed from overlapping single-point scores with no paired test.

## 10. Output Contract
Deliver: (a) design spec — construct, splits, harness/settings, parsing rules, stats plan,
contamination plan; (b) results file conforming to the §2 schema with provenance; (c) statistical
report — CIs, paired results, corrected p-values, family size, n; (d) contamination report —
scans run, rule, exclusions; (e) human-eval report where applicable — rubric, blinding, agreement;
(f) cost/latency and prompt-sensitivity summary; (g) tri-state status per claim (Verified:
executed + quoted / Failed: executed + exact error / Unverified: what must run and where).
Done when: executed, logged, statistically defensible, contamination-checked, and honestly
labeled. A score that was never computed is not a score; a harness that never ran is not a harness.
