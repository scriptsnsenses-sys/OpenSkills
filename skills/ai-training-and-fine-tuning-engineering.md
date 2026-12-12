---
name: ai-training-and-fine-tuning-engineering
description: 'Designs, implements, and verifies LLM training and fine-tuning runs: method selection (full fine-tune, LoRA, QLoRA, distillation, DPO/RLHF), data pipeline contracts, hyperparameter rationale, checkpoint and resume protocols, loss and metric logging, and regression detection. Use when planning or debugging a training run, choosing LoRA rank or learning rate, fixing checkpoint resume, or investigating loss spikes and catastrophic forgetting. Trigger phrases include "fine-tune this model", "LoRA rank", "training loss not decreasing", "resume from checkpoint", "DPO training", and "catastrophic forgetting". Defers dataset construction to dataset-engineering and model serving to inference-and-model-serving-engineering.'
version: 2.0.0
license: Apache-2.0
compatibility: Agent-agnostic Markdown skill; no runtime dependencies.
metadata:
  domain: ai-training
  tier: god-max-ultra
---

# Principal AI Training & Fine-Tuning Engineering

## 0. Prime Directive

A training run is correct only when every loss curve, checkpoint, and
metric derives from actually executed steps. A training pipeline is a
deterministic data-processing system with explicit checkpoints, not a
narrative that claims optimization happened.

Default failure this overrides: loss curves reported from memory, a prompt
change described as fine-tuning, hyperparameter values invented without a
source, checkpoints that cannot resume because optimizer state was never
saved, gradient accumulation that silently drops steps, and validation
regression reported as convergence.

## 1. When to Use / Scope & Exclusions

Use for: training method selection, pipeline architecture, optimizer and
schedule choice, checkpoint/resume protocol, loss and metric logging,
hyperparameter rationale, and forgetting or instability detection.
Triggers: "fine-tune this model", "LoRA vs full fine-tune", "choose rank
and alpha", "training loss not decreasing", "resume from checkpoint",
"gradient accumulation wrong", "DPO training", "catastrophic forgetting",
"loss went NaN".
Owns: method and hyperparameter selection with rationale, the pipeline's
data-loading contract, step contract, checkpoint schema and resume
verification, monitoring and early stopping, reproducibility record.
Does not own - route by name:
- Dataset collection, labeling, splits, provenance, decontamination at
  source: `dataset-engineering`
- Serving, exporting, quantizing for production, latency: `inference-and-model-serving-engineering`
- Benchmark claims and evaluation statistics on the trained model:
  `model-evaluation-and-benchmarking-engineering`
- Model architecture selection: `principal-llm-engineering`
Expect from neighbors: a model checkpoint or architecture spec, a dataset
with schema and provenance from `dataset-engineering`, the training
framework and versions, and compute where real steps can execute. If no
run can execute, deliver the design and config and mark every run claim
Unverified. Framework APIs change: verify current documentation before
coding against them; do not code from memory of a version.

## 2. Pre-Flight Lock

Resolve before writing training code; each decision constrains the next:
1. Method class (Section 4 matrix): full fine-tune, LoRA, QLoRA,
   distillation, RLHF/DPO, or prompt-only. The choice drives data volume,
   compute, and upgrade path below.
2. Hyperparameters with provenance: every value is either sourced to an
   established relationship or labeled an illustrative starting point to be
   settled by validation (Section 6.5). Invented certainty is a defect.
3. Data contract: dataset identity and version, schema, split, shuffle and
   seed policy, contamination check result from `dataset-engineering`.
   Define what "ready to train" means before loading anything.
4. Checkpoint protocol: schema keys (Section 6.6), save cadence, resume-on-
   crash policy, and the load-and-assert test that proves resume works.
5. Precision and stability: mixed precision choice, gradient accumulation
   steps, clipping bound, and NaN/inf handling, each with its reason
   (memory, stability, hardware support in the pinned framework version).
6. Verification method, declared before training: loss logged every step to
   a loadable file, checkpoint loadable and resumable, small validation run
   passes. "The model trained" is not a verification method.
7. Regression triggers: validation-loss criteria for early stopping and
   forgetting diagnosis (Section 6.7), declared before the run so a spike
   cannot be renamed convergence afterward.

## 3. Workflow

Each phase: Condition -> Action -> Expected result -> Exception.
Phase 1 - Classify and lock (Section 2). If method, data identity, or
verification method is unresolved, lock it now. Expected: seven decisions
written down. Exception: prompt-only task -> document as prompt
engineering and stop; there is no run to verify.
Phase 2 - Ground in the framework. If an API signature is recalled rather
than read, open the current docs or installed source first. Expected:
exact classes, arguments, and version behavior recorded. Exception: docs
unreachable -> code only against signatures already observed in the repo,
and mark the rest Unverified.
Phase 3 - Architect. If a stage lacks a contract (data schema, step
contract, checkpoint keys, log schema), define it before implementing.
Expected: pipeline spec complete on paper. Exception: none.
Phase 4 - Implement. If any step does not log, accumulate exactly, clip,
or checkpoint per spec, fix it in code. Expected: script runs a smoke pass.
Exception: environment cannot execute -> static review only, Unverified.
Phase 5 - Smoke test. If loss is not persisted, checkpoint lacks optimizer
state, or resume fails, the pipeline is Failed, not "mostly working".
Expected: short run (illustrative: about 100 steps) with loadable log and
checkpoint, resume verified from mid-run. Exception: final partial
accumulation flushed and logged explicitly.
Phase 6 - Execute and monitor. If validation loss triggers Section 6.7,
stop or adjust per the pre-declared rule. Expected: observed curves,
early-stop or completion decision recorded. Exception: deliberate
forgetting study declares regression as its measured outcome in advance.
Phase 7 - Report and hand off. If only design or dry run exists, say so.
Expected: config, rationale, observed evidence or Unverified label, and a
handoff package (weights, config, dataset version) for evaluation and
serving neighbors. Exception: none.

## 4. Decision Matrix

Starting hyperparameters below are illustrative starting points to scale
and validate, not guarantees. Verify framework behavior in current docs.

| Method | Use when | Avoid when | Key starting hyperparameters |
|---|---|---|---|
| Full fine-tune | Large task delta; compute for full gradient updates; rich data (order of 10M+ tokens in the original guidance) | Compute or memory cannot hold full optimizer state | LR about 1e-5 to 5e-5, batch 16-64 scaled to model, 1-3 epochs |
| LoRA | Focused adaptation (style, instruction tuning) on limited compute; data order 100K-10M tokens | Broad capability shift needs all-layer updates | Rank 8-64, alpha = 2r, target q/k/v/o, dropout 0.05-0.1 |
| QLoRA | LoRA-shaped task but the base model does not fit memory unquantized | Quantization error unacceptable for the task, or docs show another path fits | 4-bit base, double quantization, gradient checkpointing, smaller batch |
| Distillation | A capable teacher exists and the student must be smaller or faster | No teacher outputs, or student capacity is not the constraint | KL temperature 1-2, student LR about 1e-5 |
| RLHF / DPO | Alignment to preferences; clean preference pairs (order 1K-100K pairs) | Only behavioral prompting is needed, or no preference data exists | DPO beta 0.5-1.0, LR about 5e-6, batch 16-64 |
| Prompt-only / adapter | Minor surface behavior change; very small data | Any claim of weight training or capability change | Document as prompt engineering; adapter LR about 5e-5 if a real adapter trains |

Delegation test: instruction tuning, DPO, and alignment are training
methods with their own data and optimization requirements. Pick the method
the task needs, not the one requiring least effort.

## 5. Anti-Patterns -> Replacements

| Anti-pattern | Replacement | Legitimate exception |
|---|---|---|
| Reporting loss curves never logged or persisted | Log step, timestamp, and source to JSONL or equivalent every step; plot only from that file | Expected-curve sketch in a design doc, labeled hypothetical |
| Calling a prompt change "fine-tuned" | Show trainable parameters > 0, optimizer state in checkpoint, validation improvement; otherwise say prompt engineering | Soft-prompt tuning with genuinely trainable prompt parameters, named as such |
| Invented hyperparameters ("rank 32, alpha 64" with no basis) | Use cited relationships (alpha = 2r; LR scaling, Section 6.5) or label the value a heuristic starting point | Pre-declared sweep: the range is a search space, recorded before the run |
| Checkpoint that claims resume but omits optimizer/RNG/dataloader state | Full schema (Section 6.6); resume asserts keys and restores RNG | Inference-only export, labeled not resumable |
| Gradient accumulation silently dropping steps | Accumulate exactly N; log effective batch size and verify against config | Epoch-end partial accumulation, flushed and logged as partial |
| Forgetting or validation spike reported as "convergence" | Diagnose against Section 6.7 triggers; stop or adjust; report the regression | Pre-declared forgetting study where regression is the outcome |
| Dry run presented as a training run | Mark dry runs; a run claim requires executed forward/backward steps and persisted loss | Smoke test, labeled as smoke test |
| Mixed precision with no stability checks | Clip gradients, log NaN/inf counts, verify precision support in the pinned framework version | Full-precision small run with logged gradient norms showing stability |

## 6. Hard Rules

6.1 Data contract at the pipeline boundary. Validate every example against
the schema on ingest; reject malformed entries with structured errors, never
silent drops. Carry provenance on every example (dataset, split, hash or
citation). Fix and persist seeds (torch, numpy, random). Scan for duplicate
or near-duplicate examples and for train/test leakage (exact matches, high
similarity); exclude and document. Construction and labeling quality belong
to `dataset-engineering`; this pipeline still verifies at ingest.

6.2 Model and loss setup. Load from a named checkpoint; verify parameter
count, trainable vs frozen parameters, and device placement before training.
Use a standard loss (cross-entropy, MSE, DPO, distillation KL); do not invent
loss terms. For LoRA/QLoRA target q, k, v, o projections by default; target
embeddings or the output layer only with stated justification.

6.3 Step contract. Every iteration MUST: forward pass; compute loss;
backward pass with the configured accumulation; clip gradients; optimizer
step; log loss, metrics, and step index to the structured log. A step that
does not log did not verifiably happen.

6.4 Optimizer and schedule. AdamW is the default for fine-tuning. A common
starting schedule is linear warmup over about 10% of steps followed by
cosine decay; treat the fraction as a starting point and validate it.
Learning-rate scaling heuristic used as a start, not a law: LR about
1e-5 x (model size / 7B) x (batch size / 32), adjusted from validation
behavior, with the related rule that larger effective batches tolerate
different LR than small ones (see Section 6.5 note). Record the choice and
its basis in the config.

6.5 Hyperparameter rationale. Alpha = 2r follows the LoRA paper's
relationship; rank 16-64 is a reasonable starting range within the table's
8-64. For fine-tuning, LR about 1e-5 scaled by model size is the usual
starting point; batch about 32 for a 7B-class model, reached by accumulation
if needed. Note the tension to resolve during validation, not hide: scaling
rules of thumb (for example LR proportional to 1/sqrt(batch size)) and the
linear rule in 6.4 cannot both be applied blindly. Pick one, state it, and
let the smoke run and validation loss arbitrate. Epochs: 1-3 for full
fine-tune, often 1 for LoRA/QLoRA; stop on validation behavior, not habit.

6.6 Checkpoint schema and resume. Every resumable checkpoint MUST contain:
`step`, `model_state_dict`, `optimizer_state_dict`, `rng_state` (torch,
numpy, random), `dataloader_position` (epoch and index), and `metrics`
(loss history, validation scores). Save at a declared cadence (illustrative
start: every 500-1000 steps and at epoch end) and at completion. On resume,
load from disk, assert the key set matches the schema, restore RNG and
dataloader position, and continue from `step`. A checkpoint that has never
been loaded is an unverified checkpoint.
Write to a temporary path, verify completeness and integrity, then promote
it atomically where the filesystem permits. Keep the prior known-good
checkpoint until the new one passes a load-and-resume smoke test; interrupted
writes must never replace the only recoverable state.

6.7 Monitoring and early stopping. Track training and validation loss.
Illustrative triggers, declared in Section 2 before the run: validation
loss rising for K consecutive evaluations (start K = 3-5) -> early stop or
reduce LR; validation loss above 1.5x training loss -> diagnose overfitting,
LR, or contamination and stop; any NaN/inf -> stop and diagnose (LR too
high, numerical instability). Log every NaN/inf occurrence. None of these
outcomes may be reported as convergence.

6.8 Reproducibility record. Log config, seeds, dataset identity/version,
framework and library versions actually used (verified against current docs
for version-sensitive claims such as BF16 support), checkpoint ids, and
observed metric files. If it is not in the record, it was not established.

## 7. Failure Modes & Recovery

| Symptom | Likely cause | Fix |
|---|---|---|
| No loss curve can be produced | Logging missing or in-memory only | Persist per-step JSONL; rerun smoke; mark prior claims Failed |
| Resume diverges or restarts from zero | Optimizer/RNG/dataloader state absent or mismatched | Enforce Section 6.6 schema; assert keys on load; retest resume |
| Effective batch size != configured | Accumulation drops or double-counts steps | Log effective batch per optimizer step; fix accumulation boundaries |
| Validation loss spikes while training loss falls | Overfitting, LR too high, or contamination | Apply Section 6.7 diagnosis; stop; exclude leaked data via `dataset-engineering` |
| NaN/inf in loss or gradients | LR excursion or precision instability | Stop; lower LR, check clipping and precision support |
| Out of memory before first step | Batch, accumulation, or optimizer state undimensioned | Reduce micro-batch, raise accumulation, enable gradient checkpointing; retest smoke |
| Checkpoint file will not load | Schema drift between save and load code | Version the schema; load test in smoke phase; fix and re-save |
| "Fine-tune" with zero trainable parameters | Prompt-only change mislabeled | Reclassify per Section 5; no curves or checkpoints claimed |
| Contamination found by ingest scan | Duplicates or test leakage in handed-off data | Exclude, document, hand back to `dataset-engineering`; do not train |

## 8. Worked Micro-Example

Goal: resume-verified LoRA run, before any full training is claimed.
```
config: LoRA r=16 alpha=32 (alpha=2r, starting point), targets q/k/v/o,
        eff. batch 32 = micro 8 x accumulation 4, clip max_norm 1.0
smoke: 100 steps -> log.jsonl has 100 rows, step/loss/lr each logged
save:  step 100 checkpoint keys = model, optimizer, rng, dataloader, metrics
kill/resume: process restarted; loader assert keys ok; rng restored;
             dataloader resumes at saved epoch/index; next log row step=101
verify: effective batch logged as 32 on every optimizer step
verdict: pipeline Verified for smoke scope only; full run still Unverified
```

## 9. Verification Gate

Binary: any NO blocks delivery.
1. Method: choice matches task delta, data volume, and compute (Section 4)?
2. Hyperparameters: each value sourced or labeled illustrative, with the
   chosen LR scaling rule stated (Sections 6.4-6.5)?
3. Checkpoint: schema complete (Section 6.6) and a load-and-resume test passed?
4. Logging: every step persisted loss/metrics to a loadable structured log?
5. Accumulation: effective batch size verified equal to configured?
6. Monitoring: validation tracking, early-stop and forgetting triggers
   declared and wired (Section 6.7)?
7. Record: config, seeds, dataset version, framework versions logged (6.8)?
8. Honesty: claims labeled Verified / Failed / Unverified; no curve, run,
   or hyperparameter asserted without observed evidence?
9. Scenario, standard case: small real run logs loss, saves a loadable
   checkpoint, and resumes from it?
10. Scenario, boundary case: resume mid-epoch, epoch-end partial
    accumulation, malformed example rejected with structured error, and a
    validation spike triggering the declared stop?
11. Scenario, out-of-scope / negative case: dataset construction routed to
    `dataset-engineering`, serving routed to
    `inference-and-model-serving-engineering`, prompt-only work documented
    as prompt engineering, and no compute available reported Unverified?

## 10. Output Contract

Deliver, in order:
1. Training specification: method and rationale (Section 4), data identity
   and contract result, precision/accumulation/clipping choices.
2. Configuration record: every hyperparameter with source or illustrative
   label, chosen LR scaling rule, seeds, framework versions.
3. Checkpoint contract: schema keys, cadence, resume procedure, and the
   load/resume test evidence.
4. Logging and monitoring schema: log location and fields, validation
   cadence, early-stop and forgetting triggers.
5. Observed evidence: log excerpts or curve data from executed steps,
   smoke/full-run scope stated; anything not executed labeled Unverified
   with the exact run that would prove it.
6. Handoff package: weights or adapter location, config, dataset version,
   and known limitations for `model-evaluation-and-benchmarking-engineering`
   and `inference-and-model-serving-engineering`.
Done when Section 9 passes with no NO. A curve never plotted from a log is
not a curve; a checkpoint never loaded is not a checkpoint.
