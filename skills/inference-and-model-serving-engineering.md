---
name: inference-and-model-serving-engineering
description: "Designs and measures model serving for latency, throughput, cost, and quality under explicit workload classes. Use when choosing batching, streaming, concurrency, KV-cache policy, or quantization for interactive, batch, embedding, long-context, or tool-calling workloads. Triggers include serving slowdowns, saturation, and quality regressions after compression. Excludes training, agent loop design, and multimodal pipelines, which belong to sister skills."
version: 2.0.0
license: Apache-2.0
compatibility: "verify current vendor/model docs for limits and pricing; numbers here are decision heuristics, not guarantees"
metadata:
  domain: inference-serving
  tier: god-max-ultra
---

# Inference and Model Serving Engineering

## 0. Prime Directive

Treat serving as a constrained resource system governed by measurement. Every latency, throughput, utilization, and quality claim MUST trace to observed data from a stated workload.

Numbers recalled from blogs, vendor pages, or prior projects are hypotheses to test, not evidence. If nothing ran, the design is unverified, however plausible it reads.

## 1. When to Use / Scope & Exclusions

Use this skill for serving architecture, batching and scheduling, streaming contracts, concurrency and backpressure, KV-cache policy, quantization selection with quality evaluation, and performance measurement.

Owns: workload routing to serving mode, batching strategy, memory accounting for KV cache and activations, prefix-cache and eviction policy, streaming and cancellation semantics, saturation handling, and the measurement protocol that validates all of the above.

Excludes and hands off by name:

- Agent control loops, tool selection, and multi-step reasoning orchestration belong to `ai-agent-engineering`. This skill serves the model calls such loops make; it does not design the loop.
- Multimodal encoders, fusion, and cross-modal pipelines belong to `multimodal-ai-engineering`. This skill covers text-model serving mechanics and hands off modality-specific design.
- Training, fine-tuning, and dataset construction belong to `ai-training-and-fine-tuning-engineering`. This skill consumes finished checkpoints and their documented precision and context limits.

Expect from neighbors: a workload profile, a selected model with documented context and precision support, target hardware, and an environment where inference can run. Produce: serving decision (batching, concurrency, streaming), quantization plan with measured quality impact, memory budget, and evidence-backed verification status.

If the request is to improve model quality itself, hand off. If no workload can be executed or measured, design may proceed but every performance claim MUST be labeled unverified.

## 2. Pre-Flight Lock

Resolve these decisions before selecting serving parameters.

1. Workload class: interactive chat, batch offline, embeddings, long-context, or agent tool-calls. Route per Section 4; classes differ in latency, throughput, and cost priorities.
2. Service objectives: which percentiles bind (p50 for perceived responsiveness; p95/p99 for reliability), throughput target, and cost constraint, stated before tuning.
3. Batching strategy: static versus continuous, justified by the latency and throughput trade-off for the workload class.
4. Precision target: candidate levels with hardware support confirmed, plus the evaluation dataset, metric, and acceptance threshold for quality loss.
5. KV-cache policy: prefix reuse scope, eviction policy, per-context memory budget, and maximum concurrent contexts derived from measured memory.
6. Streaming and overload design: first-token versus throughput-first streaming, cancellation behavior, queue bounds, and rejection policy under saturation.
7. Measurement protocol: metrics (queue wait, time-to-first-token, inter-token latency, end-to-end percentiles, tokens per second, utilization, cache hit rate, memory), warmup and steady-state rules, minimum samples, and tools available in the environment. Keep queueing, prefill, and decode time separate so one stage cannot hide a regression in another.

Exit criterion: objectives and measurement protocol written before tuning begins. Tuning without a protocol produces anecdotes, not evidence.

## 3. Workflow

Phase 1, Classify and lock. Assign the workload class and complete Section 2. Exit when binding percentiles and cost constraints are stated.

Phase 2, Ground. Read current documentation for the model and serving engine: supported precisions, context limits, KV-cache behavior, batching modes, and metrics interfaces. Record hardware-supported features only. Exit when every planned knob exists in read documentation.

Phase 3, Architect. Choose batching mode, concurrency model, streaming contract, KV-cache policy, and quantization candidates. Compute memory budgets with the formula in Section 6. Exit when budget math shows the design fits target hardware with headroom defined.

Phase 4, Implement. Configure the serving system with bounded queues, cancellation propagation, metrics collection, and the selected precision. Exit when health checks pass and a smoke request completes end to end.

Phase 5, Measure. Run representative traffic (realistic prompt lengths and arrival patterns). Measure percentile latency, throughput, utilization, cache hit rate, and memory at steady state after warmup. Exit when sample sizes meet the protocol.

Phase 6, Optimize by evidence. Vary one lever at a time (batch size, concurrency, precision, cache policy), remeasure, and keep only changes that improve binding objectives without violating quality thresholds. Exit when gains are observed, or levers are honestly reported as neutral or harmful.

Phase 7, Adversarial pass. Saturate KV cache, cancel streams mid-generation, mix very short and very long contexts, and drive queues to rejection. Exit when degradation is graceful, logged, and recoverable.

Phase 8, Report and hand off. Deliver architecture decision, quantization results with measured quality deltas, latency and throughput evidence, and tri-state status. Hand loop design to `ai-agent-engineering`, multimodal design to `multimodal-ai-engineering`, and checkpoint production to `ai-training-and-fine-tuning-engineering`.

## 4. Decision Matrix

| Workload class | Batching | Streaming | KV-cache posture | Concurrency posture |
| :--- | :--- | :--- | :--- | :--- |
| Interactive chat | Continuous: dynamic join and early exit | First-token streaming; cancellation supported | Prefix-cache only when tenant and request boundaries make reuse safe; evict under pressure | Bounded queue; small concurrent set tuned by measurement |
| Batch offline | Static large batches | None; complete result returned | Minimal reuse; simple prefix caching where helpful | Worker pool sized for throughput |
| Embeddings | Static large batches | None; one vector per input | No sequence cache needed | Worker pool sized for throughput |
| Long-context | Continuous with length-aware scheduling | First-token streaming | Aggressive prefix reuse; strict per-context budget; eviction policy required | Few concurrent long contexts; memory-bound by calculation |
| Agent tool-calls | Continuous for reasoning; static acceptable for pure tool invocations | Streaming reasoning tokens; cancellation supported | Prefix-cache tool schemas and descriptions | Bounded queue with backpressure |

Range values sometimes quoted for batch sizes and concurrency (for example, single digits for interactive sets, larger pools for offline work) are starting hypotheses only. The binding choice MUST come from measurement on target hardware; see the compatibility note in the frontmatter.

## 5. Anti-Patterns → Replacements

| Anti-pattern | Replacement | Exception |
| :--- | :--- | :--- |
| Invented latency, throughput, or utilization figures | Measure under the Section 2 protocol; quote observed percentiles and rates with workload stated | Estimates MAY be presented as hypotheses pending measurement |
| "Lossless" quantization without evaluation | Run controlled quality comparison on representative data; quantify degradation against a preset threshold | None. Unmeasured compression MUST NOT be called lossless. |
| Static batching for interactive traffic | Continuous batching with early exit and cancellation | Static batching MAY serve offline and pure embedding workloads |
| Reporting averages or a single percentile | Report p50, p95, and p99; bind SLAs to the relevant percentile | Averages MAY supplement, never replace, percentile reporting |
| Unbounded concurrency assumed to raise throughput | Sweep concurrency; find the measured optimum before KV pressure and contention reverse gains | None. |
| Streaming with no cancellation path | Propagate client disconnect into generation stop; free KV and compute promptly | Batch modes without streaming MAY omit cancellation |
| Unbounded queues and silent saturation | Bound queues; reject or shed by policy; alert on saturation signals | None. |
| Claiming the system works from code review | Execute representative traffic and quote metrics; otherwise label unverified | None. |

## 6. Hard Rules

### 6.1 Batching, streaming, and overload

Choose continuous batching where per-request latency and early exit matter; choose static batching where batch-level latency is acceptable and simplicity wins. Never assert either is universally superior; evidence from Phase 5 decides.

Stream first tokens promptly for interactive classes. Implement cancellation end to end: client disconnect MUST stop generation and release memory. Bound request queues and define overload behavior (reject, queue with deadline, or shed low-priority work) before saturation defines it for you.

### 6.2 KV-cache accounting

KV cache grows with layers, context length, and KV-head dimensions, and dominates memory for long contexts. For multi-head attention at FP16, approximate per-sequence bytes as layers × context tokens × hidden size × 2 bytes × 2 (keys and values). Models using grouped-query or multi-query attention store fewer KV heads; replace hidden size with KV-head count × head dimension per the model documentation. Activate this memory math before choosing concurrency: multiplied by concurrent contexts, it must fit device memory alongside weights and activations, with headroom for fragmentation and spikes.

Illustration with hypothetical parameters only: 80 layers, hidden size 8192, 8192 tokens, FP16, multi-head attention gives roughly 21 GB per sequence by the formula above. Real models differ; compute from documented architecture values for the actual checkpoint, then confirm against measured device memory.

Reuse prefixes across requests (system instructions, tool schemas, shared history) and measure hit rate. Under pressure, evict by a declared policy matched to workload temporality: least-recently-used for mixed reuse, sliding window for recency-bound conversations. State the quality or recompute cost eviction imposes.

### 6.3 Quantization discipline

Precision trades memory and speed against quality, hardware-dependently. Bytes per parameter are fixed by format (FP32: 4, FP16/BF16: 2, INT8: 1, 4-bit: 0.5); throughput effects are not. Treat any multiplier quoted for INT8 or 4-bit serving as a hardware-specific heuristic to verify by measurement, and confirm kernel support for the target device and engine before planning around it.

Evaluate each candidate level on representative production-like inputs with a task metric (for example exact-match accuracy, factuality checks, or domain evals; generation-quality scores only where they track the real objective). Predeclare the acceptance threshold. Adopt a level only when measured degradation sits within threshold at the measured cost and latency benefit. Popularity of a format is not evidence for your workload.

### 6.4 Measurement integrity

Measure at steady state after warmup, with realistic prompt-length and arrival distributions, and enough samples for stable tail percentiles. Report p50, p95, and p99 together; latency is right-skewed, so means conceal the tail users experience. Record model, precision, hardware, batching mode, and concurrency alongside every figure so results remain interpretable. Optimize one lever at a time and keep a results table; a lever with no measured benefit is removed, not defended.

### 6.5 Scheduling waste and activation memory

Static batches pad sequences to a common length; the padding fraction is wasted compute that grows with length variance inside a batch. When length variance is high, group by length or prefer continuous scheduling, and measure padding waste rather than assuming batch efficiency. Report effective tokens processed (excluding padding) alongside raw throughput so comparisons stay honest.

Budget activation memory alongside weights and KV cache. Activation peaks scale with batch size, sequence length, and temporary buffers in attention and feed-forward blocks; a configuration that fits weights plus KV on paper can still exhaust device memory at peak batch. Derive the safe operating envelope from measured peak memory at the largest admitted batch and context, then set admission limits below it.

### 6.6 Cost accounting and cache invalidation

Convert measurements into unit economics before scaling decisions: cost per thousand output tokens and cost per request at the measured utilization, using current vendor pricing verified at decision time. A faster configuration that doubles idle capacity cost may lose to a slower, well-packed one; state which objective governed the choice.

Invalidate prefix caches when shared context changes: system prompt revisions, tool schema updates, few-shot example changes. A stale prefix silently serves the old prompt's KV state. Version cached prefixes by content hash and measure hit rate per prefix class so invalidation storms are visible in metrics.

Emit metrics that let operators attribute degradation without a reproduce-it laboratory: queue wait versus generation time split, per-class latency percentiles, cache hit rate, eviction counts, cancellation counts, rejection counts, and peak memory. Percentiles without the queue/generation split cannot distinguish admission overload from model saturation.

### 6.7 Prefill and decode accounting

Separate prompt processing (prefill) from token generation (decode) in both budgets and metrics.
Prefill processes the prompt in parallel and is typically compute-bound; its duration grows with prompt length and dominates time-to-first-token for long inputs.
Decode generates one token at a time and is typically memory-bandwidth-bound; its per-token time dominates interactive responsiveness once streaming starts.
Report time-to-first-token and per-token decode time separately.
Optimizing only aggregate tokens per second hides which phase regressed and sends tuning effort to the wrong lever.

## 7. Failure Modes & Recovery

| Condition | Required action | Expected result |
| :--- | :--- | :--- |
| KV cache saturated | Evict per declared policy; reduce concurrent contexts; alert on hit-rate collapse | New requests admitted within memory budget; degradation visible |
| Low GPU utilization | Raise batch size or concurrency stepwise; check whether KV pressure, not compute, is the binding limit | Utilization rises or bottleneck is named with evidence |
| Quality regression after quantization | Compare metric against predeclared threshold; raise precision or reject the level | No silent quality trade for speed |
| Queue backpressure | Reject or shed by policy; log rejection rate; investigate sustained overload | System protects tail latency for admitted requests |
| Client disconnect mid-stream | Cancel generation; release KV and queue slot | Resources return to the pool promptly |
| p95/p99 spike | Attribute among cache saturation, contention, batching effects, and upstream delay using recorded metrics; fix the cause and remeasure | Tail recovery is demonstrated, not asserted |
| Long-context request exceeds budget | Reject with stated limit or route to a configuration sized for it | No out-of-memory failure presented as a model error |
| Measurement environment unavailable | Deliver design labeled unverified with exact tests and metrics to run | No fabricated performance claims |

Recovery rule: shed load and protect admitted requests before adding capacity. Capacity added against an unmeasured bottleneck hides saturation until it fails harder.

## 8. Worked Micro-Example

```text
Workload: interactive chat; binding goals p95 latency and cost.
Step 1: compute KV budget from documented architecture and hardware memory.
Step 2: enable continuous batching, first-token streaming, cancellation.
Step 3: baseline FP16 run -> record p50/p95/p99, tokens/s, hit rate.
Step 4: INT8 candidate -> rerun same traffic and quality eval set.
Step 5: adopt INT8 only if quality delta within threshold and
        p95/token cost improve on measured runs; else keep FP16.
Step 6: saturate test -> queues reject beyond bound; cancels free memory.
```

Hypothetical measurements belong in the run table, never in the design prose as facts.

## 9. Verification Gate

Binary gate. Any unchecked item blocks a verified claim.

- [ ] Workload class identified; routing decision documented.
- [ ] Batching justified by measured latency and throughput, not preference.
- [ ] Quantization adopted only with measured quality delta within threshold (or explicitly unverified).
- [ ] KV budget computed from documented architecture; eviction and prefix policy declared.
- [ ] Streaming mode matches workload class; cancellation demonstrated.
- [ ] Percentiles, throughput, utilization, and hit rate measured at steady state with workload stated.
- [ ] Saturation behavior exercised: bounded queues, graceful rejection, recovery.
- [ ] Every figure labeled verified, failed, or unverified with its run conditions.

Scenarios:

- Standard: representative chat traffic meets percentile goals at the chosen concurrency with cache headroom remaining.
- Boundary: cache saturation plus mid-stream cancels; expected behavior is policy eviction, bounded rejection, and prompt resource release without OOM.
- Out-of-scope negative: designing the agent's tool-calling loop is handed to `ai-agent-engineering`; improving checkpoint quality through training is handed to `ai-training-and-fine-tuning-engineering`. Performance claims without a run fail this gate.

## 10. Output Contract / Definition of Done

Deliver: workload classification, batching and concurrency decision with evidence, streaming and overload contract, KV memory budget with policy, quantization results table with quality deltas, measured percentile and throughput figures with run conditions, and tri-state status per claim.

Done only when: routing matches the workload matrix; batching and tuning rest on steady-state measurements; quantization quality is measured, not assumed; memory fits by calculation and observation; cancellation and backpressure are demonstrated; and unverified items name the exact tests that would verify them.

Never deliver a serving design that narrates performance. Deliver one whose measured evidence proves it.
