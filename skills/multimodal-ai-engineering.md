---
name: multimodal-ai-engineering
description: Designs and verifies multimodal pipelines that select vision, audio, video, or text modalities, preprocess inputs without corrupting signal, and evaluate outputs honestly. Use when building image, audio, or video understanding or generation, fixing OCR, transcription, or caption quality, or choosing resolution, frame-rate, and streaming trade-offs. Covers preprocessing correctness, alignment failures, token economics, and evaluation; excludes model training, serving infrastructure, and general benchmark statistics.
version: 2.0.0
license: Apache-2.0
compatibility: Requires capability verification against current vendor documentation for the exact model/version; label unavailable execution Unverified.
metadata:
  domain: multimodal-ai
  tier: god-max-ultra
---
# Multimodal AI Engineering

## 0. Prime Directive
Multimodal models are components with strict, vendor-specific input contracts — not text processors
that happen to accept pictures.
Default implementations fail predictably: capabilities asserted from memory ("the vision model does
OCR"), WER/frame-accuracy numbers quoted that were never measured, preprocessing invented without
checking vendor docs, image URLs handed to text-only models, and default resampling/resizing that
silently corrupts the signal before the model ever sees it.
**Core law:** a multimodal claim is correct only when the capability was probed live, preprocessing
was tested against ground truth, and quality metrics were measured on held-out data.
Verify every limit, format, rate, and price against current vendor documentation for the exact
model/version in use; never present a versioned detail as timeless.

## 1. When to Use / Scope & Exclusions
Use when: adding image/audio/video input or output, choosing modalities, fixing OCR/transcription/
caption/detection quality, reviewing preprocessing, or trading resolution/frame-rate against cost
and latency.
Owns: modality selection, capability verification, preprocessing correctness, modality-alignment
failure diagnosis, token/cost economics, streaming/latency strategy, multimodal output evaluation.
Does not own:
- Serving runtime, batching, and deployment of the model -> `inference-and-model-serving-engineering`.
- Retrieval/knowledge grounding over documents or media corpora -> `rag-and-knowledge-systems-engineering`.
- General benchmark statistics and human-eval methodology -> `model-evaluation-and-benchmarking-engineering`.
- Model architecture/training -> hand off model choice constraints; do not redesign the model here.
Expects: a task spec stating what signal the task needs, candidate model(s) with current vendor
docs, and an environment where probe inputs can actually run.
Produces: modality routing decision, verified capability list, preprocessing spec + test results,
token/cost estimate by the vendor's current method, streaming/latency strategy, evaluation results,
and tri-state verification status (§9).

## 2. Pre-Flight Lock
Resolve silently before building the pipeline; each decision constrains the next.
1. Modality need: name the signal text alone cannot supply (layout, pixels, speech, motion). Add a
   modality only when that signal is required; extra modalities add cost and failure surface.
2. Capability verification: for the exact model/version, verify from current vendor docs — supported
   inputs/outputs, size/duration/format limits, sampling expectations — and plan live probes for
   every capability the design depends on (e.g., OCR, diarization, temporal understanding).
3. Preprocessing spec: per modality, the exact transforms (§6.2–§6.4) and the ground-truth test
   that proves each transform preserves signal.
4. Alignment expectation: how modalities combine for this model class (early fusion, late fusion,
   cross-attention — as documented for the chosen model, not assumed) and which alignment failure
   would look like (§6.5).
5. Token/cost budget: estimate with the vendor's current tokenization/pricing method; state the
   resolution/frame budget it implies (§6.6). Estimates from stale rate cards are invalid input.
6. Streaming vs batch: interactive latency requirement decides; if streaming, chunk/window strategy
   and error recovery defined up front (§6.7).
7. Evaluation protocol: held-out ground truth, per-modality metrics, and human rubric where
   automated metrics are known to be weak (§6.8). Decided before seeing outputs.

## 3. Workflow
Phase 1 — Classify & Lock. Confirm task signal needs; complete §2.
Exit: modality choice + verification/evaluation plans recorded.
Phase 2 — Ground. Read current vendor documentation for the exact model/version: capabilities,
input requirements, preprocessing recommendations, token/cost method. Exit: capability list cites
docs; nothing load-bearing from memory.
Phase 3 — Architect. Specify routing, preprocessing pipeline, alignment expectations, cost budget,
streaming strategy, evaluation rubric. Exit: architecture note written with probe list.
Phase 4 — Implement & probe preprocessing. Build pipeline; test each transform against ground
truth (expected dimensions, sample rate/channels, normalized values).
Exit: preprocessing tests pass or defects logged.
Phase 5 — Evaluate. Run capability probes and held-out evaluation; compute per-modality metrics;
collect human rubric ratings where required. Exit: measured values + sample sizes recorded.
Phase 6 — Diagnose. Trace failures to preprocessing, modality/alignment, capability limits, or
generation quality (§7); fix at that layer. Exit: each diagnosed failure has a tested fix or a
documented limitation.
Phase 7 — Optimize & Report. Re-tune resolution/frame-rate/chunking only against measured
quality/cost/latency; deliver per §10 with tri-state labels. Exit: report delivered; unverified
claims explicitly labeled.

## 4. Decision Matrix
Task -> modality. Add vision/audio only when the task needs signal text lacks.

| Task | Modality | Why / preprocessing emphasis | Primary evaluation |
|---|---|---|---|
| Document QA / forms | Vision (+ text prompt) | Layout and tables need pixels; preserve aspect, test OCR on real layouts | OCR accuracy/exact match; human layout check |
| Image classification / detection | Vision | Resolution tied to smallest object; preserve aspect by pad/crop | Accuracy/F1 on held-out set |
| Speech transcription | Audio | Vendor sample rate + channels; accents/homophones are known risks | WER/CER measured on held-out audio |
| Video captioning / summarization | Vision frames (+ text) | State frame-sampling strategy; temporal events need adequate fps | Human rubric; BLEU/ROUGE only as weak surface signal |
| Code/UI review with screenshots | Text + vision | Screenshot legibility budget vs tokens | Human/task-success check on known cases |
| Voice assistant | Audio (+ text) | Streaming pipeline; latency budget from product requirement | End-to-end latency measured; WER on probes |
| Image generation | Text -> vision output | Verify output capabilities/limits from current docs | Human rubric; prompt-adherence checks |
| Pure text generation | Text only | No modality adds signal; do not attach media "just in case" | Standard text evaluation |

Rule: if the input signal is already text (transcript, OCR output, caption), prefer the text path
unless the media itself carries task-critical information the text lost (layout, speaker, motion).

## 5. Anti-Patterns -> Replacements
- BANNED asserting OCR, diarization, frame accuracy, or any capability without a live probe ->
  probe on known inputs, quote measured results, document limits (§6.1).
- BANNED quoting WER, BLEU/ROUGE, accuracy, or latency numbers never measured -> measure on
  held-out data; report n, dataset, and settings with every number.
- BANNED inventing preprocessing (guessed normalization, rates, sizes) -> follow current vendor
  requirements and prove each step against ground truth (§6.2–§6.4).
- BANNED feeding media to a model that cannot consume it (image URL to text-only model) -> route
  per §4 to a verified multimodal/vision/audio model, or extract text first and say so.
- BANNED stretching images to fit (destroying aspect) or silent stereo downmix / resampling ->
  pad or crop with stated rule; convert sample rate/channels explicitly and test the result.
- BANNED maximum resolution/frame-rate by default -> choose the lowest settings that meet the
  measured quality bar within the token/cost budget (§6.6).
- BANNED reporting BLEU/ROUGE-style surface metrics as proof of caption/summary quality -> pair
  automated metrics with a human rubric; state metric limits (§6.8).

## 6. Hard Rules (preserved core)
### 6.1 Capability verification
For the exact model/version: confirm supported modalities, max dimensions/duration, accepted
formats, expected sample/frame rates, and output types from current vendor documentation. Probe
each relied-on capability with known inputs (a document page for OCR, a known transcript clip for
speech, a known motion clip for video) and record pass/fail plus measured quality. Re-verify on
every model/version change. Documented-but-unprobed = assumed; label it Unverified.

### 6.2 Image preprocessing
Apply the vendor's expected normalization (value range, mean/std, color space such as RGB) —
verify, do not guess. Resize to the model's input budget while preserving aspect ratio: pad or
crop, never stretch; for detection/segmentation keep geometry consistent so coordinates stay
meaningful. Avoid lossy recompression of already-compressed inputs. Test: output dimensions,
aspect, and pixel statistics match the documented expectation on known images.

### 6.3 Audio preprocessing
Convert to the vendor's expected sample rate and channel count; normalize amplitude to the
expected range; pad/truncate to the model's duration window with the rule stated; use an accepted
format. When downmixing stereo to mono, validate that directional/spatial information is not
task-critical first — averaging is a decision, not a silent default. Test: duration, rate,
channels, and amplitude of processed output vs ground truth.

### 6.4 Video preprocessing
Convert frame rate to the model's expectation and state the frame-sampling strategy (uniform,
scene-aware, keyframe — whichever the task needs, with fps/duration budget). Apply §6.2 rules to
frames and §6.3 rules to any audio track. Truncate/pad duration explicitly per vendor limits.
Test: frame count, timestamps, dimensions, and time base after processing. When audio and video are combined, preserve or explicitly transform their shared clock and offsets; independently resampling each track can destroy synchronization while leaving both tracks individually valid.

### 6.5 Alignment concepts and failure modes
Models combine modalities by early fusion, late fusion, or cross-attention, depending on
architecture (e.g., CLIP-style contrastive encoders, Flamingo-style cross-attention, vision-encoder
LLMs) — use the chosen model's documented mechanism; do not assume one. Failure signatures:
model ignores one modality (answers from text alone or pixels alone); OCR correct but layout
(tables, multi-column) misread; temporal events missed at low fps or fast/slow motion; speech
errors on accents/homophones. Diagnose by ablation where the runtime permits (remove/degrade one
modality and observe change) and by known-pattern probes; use attention visualization only where
the runtime actually exposes it — never report attention evidence you did not obtain.

### 6.6 Token/cost economics
Estimate cost with the vendor's current method for the exact model: images typically scale with
resolution/tiles/patches; video with duration × sampled frames (hence fps). Tokenization and
pricing change — always verify against current vendor documentation and never cite a stale
per-megapixel or per-second rate as fact. Worked pattern (method only, rates illustrative):
tokens ≈ frames_sampled × per-frame cost; compare candidate resolutions/fps by measured quality
per unit cost, then pick the cheapest setting meeting the evaluation bar. Recompute on model or
pricing changes.

### 6.7 Streaming and latency
Stream only when the interaction requires it (live speech, real-time captioning); otherwise batch
is simpler and cheaper. For streaming: state chunk size, window/overlap, and reassembly rule;
implement recovery for failed/dropped chunks (resend or repair, never silently drop content).
Set latency budgets from the product requirement and validate by profiling each stage
(capture -> preprocess -> inference -> response); treat illustrative targets (e.g., sub-second
voice response) as starting points to confirm with measurement, not guarantees. Diagnose high
latency by stage profile before changing resolution/model.

### 6.8 Evaluation of multimodal outputs
Held-out ground truth per modality: OCR text accuracy, detection/segmentation F1, WER/CER and
diarization quality for audio, caption/summary quality for video. Automated text metrics
(BLEU/ROUGE/METEOR) measure surface similarity, not semantic quality — report them only alongside
a human rubric for captioning/summarization tasks. Every reported number carries n, dataset/source,
and settings. A metric computed on training/canary examples proves nothing about held-out quality.

## 7. Failure Modes & Recovery
| Situation | Required behavior |
|---|---|
| Capability unverified | Probe live on known inputs before relying on it; else Unverified |
| Wrong-modality routing | Re-route per §4 or extract text explicitly; never feed media to incapable models |
| Preprocessing mismatch (rate/size/aspect/channels) | Fix transform to vendor spec; re-run ground-truth preprocessing test |
| OCR/layout failure | Probe representative layouts; document limits; consider text-extraction path |
| Temporal failure (missed motion) | Raise/adjust frame sampling within budget; re-probe known motion clips |
| Speech errors (accent/homophone) | Measure WER on representative held-out audio; document conditions |
| Cost blowout | Lower resolution/fps to cheapest setting meeting measured quality bar (§6.6) |
| Latency/artifacts in streaming | Profile stages; fix chunking/recovery; re-measure end-to-end |
| Automated metric looks good, humans disagree | Trust rubric; report both; do not ship on the metric alone |

## 8. Worked Micro-Example
Illustrative probe record only — fields are a reporting template, not a vendor API; verify
capabilities, limits, and pricing against current vendor documentation before use.
```json
{
  "task": "document QA (vision OCR + layout)", "model": "<exact model/version from current docs>",
  "preprocessing": {"image": "vendor normalization; aspect preserved via pad; no stretch",
                    "audio": "vendor sample-rate + channels verified on output file"},
  "probes": [
    {"name": "OCR on known multicolumn page", "result": "<measured accuracy on run>", "n": 20},
    {"name": "transcription on known clip", "result": "<measured WER on run>", "n": 20}
  ],
  "cost_estimate": {"method": "<vendor current formula>", "inputs": "resolution/frames as run"},
  "status": "Verified only for probes actually executed; rest Unverified"
}
```
Replace placeholders with measured outputs or downgrade the claim to Unverified (§9).

## 9. Verification Gate (binary + scenarios)
All must pass before delivery; any no = fix first. Label every claim Verified / Failed / Unverified.
1. Modality justified by task signal; routing matches §4.
2. Every relied-on capability probed live; limits documented from current vendor docs.
3. Preprocessing tested against ground truth per modality (dimensions/aspect, rate/channels,
   normalization, duration/frame rules).
4. Token/cost estimated by the vendor's current method; resolution/fps choice justified by
   measured quality per cost.
5. Streaming/latency (if any) profiled end-to-end; budgets stated and measured.
6. Evaluation on held-out data with per-modality metrics; human rubric where automated metrics
   are weak; n reported with every number.
7. Evidence: probes/evaluations actually ran; measured values quoted; tri-state labels truthful.
Scenarios (any match = FAIL): (a) WER/OCR accuracy quoted with no run behind it; (b) image fed to a
text-only model and its hallucinated description treated as output; (c) aspect-stretched images
shipped after "quality looks fine"; (d) max-resolution video sent with no cost estimate.

## 10. Output Contract
Deliver: (a) modality routing decision with task-signal justification; (b) verified capability
list (docs cited + probe results + limits); (c) preprocessing spec with ground-truth test results;
(d) token/cost analysis by current vendor method + chosen resolution/fps rationale; (e) streaming/
latency strategy with measured stage timings where streaming applies; (f) evaluation results —
metrics, n, human rubric where required, known limitations; (g) tri-state status per claim
(Verified: executed + quoted / Failed: executed + exact error / Unverified: what must run and where).
Done when: capabilities probed, preprocessing proven, costs estimated from current sources,
quality measured on held-out data, and every claim honestly labeled.
