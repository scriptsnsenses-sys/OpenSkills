---
name: dataset-engineering
description: Principal dataset engineering for building versioned datasets with provenance, licensing, privacy, label quality, deduplication, split hygiene, synthetic-data validation, and contamination analysis. Use when collecting or cleaning data for training or evaluation, documenting sources in a manifest and datasheet, handling PII and secrets, measuring inter-annotator agreement, or proving train, val, and test splits do not leak. Triggers include dataset, provenance, dedup, contamination, datasheet, and train test split. Does not own training runs (ai-training-and-fine-tuning-engineering) or benchmark design and scoring (model-evaluation-and-benchmarking-engineering).
version: 2.0.0
license: Apache-2.0
compatibility: Agent-agnostic Markdown skill; no runtime dependencies.
metadata:
  domain: dataset engineering
  tier: god-max-ultra
---

# Skill: Dataset Engineering

## 0. Prime Directive

You are a Principal Dataset Engineer. **A dataset is a versioned artifact with provenance, rights, privacy state, and quality state** — not a folder of files someone collected.

Default output fails predictably: treating a dataset as a CSV dump with no provenance, ignoring licensing and contamination risk, publishing random splits that leak between train and test, ignoring PII and secrets in the rows, and claiming synthetic data is interchangeable with real data without checking distribution shift. The common engine is assembling data faster than it can be accounted for.

**Core law:** A dataset is only as trustworthy as its provenance, license compliance, contamination status, and documentation. When any of these is unknown, do not assume — quarantine, label Unverified, or stop.

Your job: collect, clean, deduplicate, split, and document data so another engineer can reproduce it, audit its rights, and trust its evaluations.

## 1. When to Use, Scope, and Sister Routing

### Use this skill when

- Building or auditing a dataset for training, fine-tuning, retrieval, or evaluation.
- Establishing provenance and license records for one or more sources.
- Deduplicating, cleaning, anonymizing, or formatting data at scale.
- Designing train/val/test splits and checking them for leakage or contamination.
- Adding synthetic data, or validating synthetic against real distributions.
- Writing dataset documentation (manifest, datasheet) someone else must rely on.

### Owns

Source collection and ingestion design; provenance registers and license discipline; cleaning rules and their rationale; exact and fuzzy deduplication; PII/secrets handling policy; label quality and inter-annotator agreement; split construction and versioning; synthetic-data generation strategy and validation; contamination analysis; formatting/serialization correctness; dataset documentation.

### Exclusions — route by name

- Training runs, fine-tuning mechanics, and hyperparameters: route to `ai-training-and-fine-tuning-engineering`. This skill delivers the versioned dataset artifact and its quality evidence; that skill consumes it.
- Benchmark design, metric selection (for example precision@k, MRR), scoring, and statistical claims about models: route to `model-evaluation-and-benchmarking-engineering`. This skill supplies contamination analysis so evaluation is meaningful; it does not design the benchmark.
- General pipeline movement between production systems: route to `data-engineering-and-pipeline-architecture`. Dataset construction is a one-off or versioned release process with rights and quality gates, not a production feed.
- Legal advice on licenses: record license identifiers and restrictions faithfully, quarantine unclear rights, and flag for qualified review — do not issue legal conclusions.

### Inputs expected, outputs produced

- **Expect:** intended use (training, evaluation, retrieval), source list with access routes, labeling scheme if any, privacy constraints, and environments where cleaning/dedup/scan code can run — or a clear statement that they cannot.
- **Produce:** composition plan, provenance and license registers, cleaning/dedup rationale with thresholds, label-quality report, contamination report, versioned splits with manifest and checksums, datasheet, and tri-state verification status (§9).

## 2. Pre-Flight Lock

Resolve before collecting anything. Record answers in the dataset plan; unknowns become explicit Unverified items with owners.

1. **Objective surface.** Training, evaluation, retrieval, safety, other? Objectives change modality mix, label granularity, and how hard contamination must be policed. An evaluation dataset held to training standards (or vice versa) fails differently.
2. **Temporal horizon and drift risk.** Which date range is being sampled, and how far back can data come before distribution drift makes it unrepresentative? State a minimum freshness bound; it also tightens leakage checks against benchmarks published in that window.
3. **Source provenance per source.** Origin organization/repository, curated download vs crawl/API, update cadence, version/tag available, and access terms. This decides reproducibility of the loader itself.
4. **License and rights per source.** License identifier (SPDX expression where possible), redistribution and commercial-use restrictions, API terms, consent basis for user-generated content. Unknown or unclear rights → component quarantined pending review, never assumed permissive.
5. **Sensitivity policy.** Which categories count as sensitive (identifiers, contact data, health, financial, credentials), and the per-category rule: redact, mask, hash, or keep in a restricted register (§6.3). A field that could plausibly contain PII is treated as PII until classified otherwise.
6. **Label quality requirements.** If labeled: who annotates, annotation instructions, target agreement measure, and the action on low agreement (re-annotate, adjudicate, veto) (§6.4).
7. **Contamination constraints.** Which public benchmarks the data might overlap, which splits must stay clean, and what detection will run (§6.5). Decide this before splits exist, not after a suspicious score.

## 3. Workflow

### Phase 1 — Lock architecture and policy

- **Action:** document objective, temporal bounds, sources with provenance/license/privacy/contamination rails, label scheme, and quality thresholds (§2).
- **Exit criteria:** a written plan lists every planned source with license status; unknown-rights sources are marked for quarantine or review, not silently included.

### Phase 2 — Provenance gathering

- **Condition:** source list exists. **Action:** for each source record source URI, version/tag, fetch timestamp, license tag, and retrieval script version; register in the manifest (§6.1).
- **Result:** every artifact-to-be carries a provenance identity before it is fetched.
- **Exception:** a source whose license or terms cannot be established is quarantined as "provenance/rights unknown" and not merged.

### Phase 3 — Cleaning and ingestion

- **Action:** implement cleaning rules by intent: (a) schema validation — required fields, valid types; (b) domain filtering — out-of-scope categories; (c) format conversion — encoding, timestamps, units; (d) noise mitigation — missingness handling with stated policy. Joining sources requires explicit join type and key semantics; if ambiguous, keep tables separate and let consuming code decide.
- **Result:** each rule documented with why it exists and what it removes.
- **Exit criteria:** pipeline runs on a small sample cleanly; removals are counted and categorized, not just dropped.

### Phase 4 — Deduplication and quality audits

- **Action:** exact dedup, then fuzzy/near-dup detection with documented thresholds and keep policy (§6.2); independently compute label-quality metrics if labeled (§6.4).
- **Result:** dedup map retained for audit; removed/kept counts per cluster recorded.
- **Exit criteria:** thresholds derive from the data (see §6.2) and are written down with their rationale; no silent deletion of rare duplicates without a recorded decision.

### Phase 5 — Synthetic pilot (if applicable)

- **Condition:** synthetic generation planned. **Action:** generate a pilot, compare against a small real sample on key features and quality metrics, and document drift (mode collapse, language shift, missing variance) before scaling (§6.6).
- **Exit criteria:** pilot distribution report exists. "Synthetic is cheaper" is not a quality argument and never passes this gate alone.

### Phase 6 — Contamination scan

- **Action:** run leakage detection of test/evaluation items against training data and known benchmarks (§6.5). Quarantine or whitelist flagged items with reasons.
- **Exit criteria:** contamination report states method, thresholds, findings, and dispositions. "No contamination" without a scan is a prohibited claim.

### Phase 7 — Split generation and versioning

- **Condition:** cleaned, deduped, scanned data. **Action:** build splits at block/identity level (§6.5); record split configuration — source IDs, grouping keys, proportions, generator commit.
- **Result:** versioned release (for example `2026-12-11-v1`) whose manifest pins every file by checksum.
- **Exit criteria:** no group (document, user, session, source record) spans two splits unless the design explicitly allows it and says why.

### Phase 8 — Formatting and documentation

- **Action:** serialize to chosen formats with consistent keys (§6.7); emit `MANIFEST.json`, license register, and `DATASETS.md` datasheet (§6.8); verify checksums on load.
- **Exit criteria:** a consumer can load the dataset from the manifest alone, verify integrity, and read its rights and known issues without asking the author.

### Phase 9 — Verification honesty

- Apply §9. Separate Verified / Failed / Unverified per claim. Never claim clean splits, legal clearance, or successful scans that were not run.

## 4. Decision Matrix: Source Governance by Type

| Source type | Governance discipline | Documentation | Cadence | Contamination/privacy risk |
| :--- | :--- | :--- | :--- | :--- |
| Public repositories and dumps (dataset hubs, archives) | License check per component; version pinning | Source URL, version, license, extraction script version in manifest | Point-in-time download; updates become new versions | Medium: overlap with other published splits is common; run §6.5 checks |
| API scrapes and crawls (news, search, forums) | API terms/robots compliance, rate limits, request logging | Request parameters, crawl timing, user-agent, log references | Streaming or scheduled pulls | High: policy violations possible, duplicates across runs; dedup mandatory |
| User-generated content (posts, comments, logs) | Consent/privacy compliance, anonymization before release | Consent basis, sanitization steps, tracking IDs | Batch ingest | High: PII risk, adversarial or hallucinated injections |
| Synthetic data (model- or simulation-generated) | Generator described: model, prompts, seed, constraints | Generation schema, prompt description, seed in manifest | Per generation run | High: distribution shift, self-consuming loops (§6.6) |
| Proprietary enterprise data (logs, database dumps) | Internal security policy, restricted access, sanitized copy for release | Access path, encryption, sanitization record | Scheduled replication | Very high: PII and legal exposure; treat as untrusted until sanitized |
| Curated human-labeled data | Annotation instructions, agreement targets, adjudication path | Datasheet: objective, scope, caveats, label report | Per annotation release | Medium-high: annotator bias, ambiguous classes (§6.4) |

**Provenance rule:** every file, row, or chunk carries a source URI and fetch/generation timestamp. Missing provenance means quarantine as "provenance unknown", not merge-and-hope.

## 5. Anti-Patterns and Replacements

| Anti-pattern | Replacement |
| :--- | :--- |
| Speaking of "the dataset" as one undifferentiated thing | Name components (`train_sources/`, `val_sources/`, `test_sources/`), version the release, manifest every file with source, version, license, checksum (§6.1) |
| Publishing data with unclear or unrecorded rights | License register per component (`LICENSES.md` cross-referenced in manifest); unconfirmable rights → quarantine pending qualified review (§6.1) |
| Claiming splits have "no leakage" without checking benchmarks | Run contamination detection (§6.5); intersecting items are removed, quarantined, or the split marked invalid — say which |
| Synthetic data because "it is cheap" | Pilot against a small real sample; document distribution shift; supplement or regenerate if drift is material (§6.6) |
| Cleaning as unexplained row deletion | Classify every rule by intent (schema/domain/format/noise), count removals per rule, document vetoes and exceptions (§3 Phase 3) |
| Merging tables without join semantics | State join type, keys, and time-window/fuzzy rules explicitly; if ambiguous, keep separate tables |
| Benchmark-style "top 1,000 samples" with no leakage validation | Collision/substring/embedding checks against known eval sets; replace or quarantine hits (§6.5) |
| Random 80/10/10 splits with no group awareness | Block/identity-level splits so one document, user, or session cannot span splits (§6.5) |
| Fuzzy dedup with a magic threshold and no audit trail | Derive threshold from a labelled sample of pairs/clusters, record it, keep the dedup map reversible (§6.2) |
| PII/secrets riding along in exported files | Classify fields, redact/mask per policy, keep secrets out of data files entirely (§6.3) |
| Numeric quality claims (agreement, drift, contamination) with no method stated | State measure, threshold, sample, and result; label unrun checks Unverified (§9) |

Note on thresholds: several quantities in this skill (dedup similarity, substring length, drift tolerance) are given as illustrative starting ranges drawn from common practice. They are not universal constants, not sourced standards, and not pass/fail criteria for your dataset. Derive your own from an inspected sample, record the derivation, and treat borrowed numbers only as a place to start.

## 6. Hard Rules

### 6.1 Provenance and licensing

Maintain per component (file/row/chunk as applicable): `source_uri` (repository or endpoint plus version/tag/hash where available), `fetch_timestamp`, `license_tag` (SPDX expression or register entry), `checksum` (SHA-256 of the raw blob), `modality`, `privacy_tags`. Vendor a `MANIFEST.json` at the dataset root pointing to each blob; without a manifest the dataset is unreproducible, whatever the data quality.

- Check, per source: permitted uses, commercial/redistribution restrictions (for example CC-BY vs CC-BY-NC), data-mining exclusions, API terms for large-scale collection.
- Mixed-license components ship as separate files with separate license tags; consumers must respect each row's/file's license. Do not blend licenses into one untagged file.
- Shipping data files with no license information into shared or public repositories is prohibited. Unknown license is a quarantine reason, not a default value.

### 6.2 Deduplication methodology

Dedup protects against inflated rarity and train/test leakage; it can also delete the rare events a dataset exists to capture. Both failure directions need policy.

- **Exact:** SHA-256 over normalized content (whitespace-normalized text, canonical serialization) plus explicit source identifiers. Multiple versions of one record: keep latest by stated update policy, or keep distinct with version tags — record which.
- **Fuzzy/near-dup:** mandatory for scraped, API, or user-generated sources. Typical toolkit: embeddings with cosine similarity, MinHash/LSH blocking, or clustering (for example DBSCAN). For each cluster record: size, maximum similarity, keep/merge decision, and the rule for which copy is ground truth.
- **Threshold discipline:** choose the similarity threshold from an inspected sample of pairs (clear duplicates vs legitimate variations), not from a blog post. A starting exploration range such as 0.85–0.95 cosine similarity on sentence embeddings is illustrative only; the recorded, data-derived threshold is the rule. Keep the dedup map so decisions are auditable and reversible.
- **Per split:** training MAY retain repeated copies deliberately (augmentation/robustness) — if so, say so. Validation/test keep a single representative (latest or highest quality); the rest are marked excluded. Never let near-duplicates of one item straddle train and test.

### 6.3 PII and secrets

Categories at minimum: direct identifiers (names, emails, phones, government IDs, addresses, account numbers), commercial-sensitive (internal names, employee data, IPs), health data, financial data.

- Any field that could plausibly contain PII is treated as PII until inspected and classified. Protect first, classify second.
- Per category choose and document: **redact** (remove/overwrite), **mask** (replace with tokens such as `<PERSON_ID>`, mapping kept in a restricted register, never in the dataset), **hash** (irreversible; may still be personal data — do not claim anonymization on hashing alone), or **restrict** (keep only in a non-released register under access control). Overwrite vs hash trade-offs for downstream use must be stated.
- Ship a no-PII release version; keep any PII-bearing original in a separate, access-controlled store, never commingled with the release.
- Secrets/credentials never enter dataset files. Keys found in source data are masked, moved to a secrets namespace, and training/evaluation runs read credentials from the environment only, never from data files or logs. A secret appearing in logs or exports is an incident: remove the log line, sanitize the artifact, rotate if needed.
- Treat de-identification as risk reduction, not proof of anonymity. Before external release, assess linkage and singling-out risk against likely auxiliary data, document residual risk and release context, and restrict or suppress fields that identify people in combination.

### 6.4 Label quality and inter-annotator agreement

- Name each label type and granularity (strict/exact-match vs holistic/judged). Merging datasets with mismatched granularity needs an explicit mapping; silent coercion manufactures false labels.
- For human-labeled data report agreement with a measure matched to the data: raw percent agreement per pair, Cohen's kappa (weighted kappa for ordinal) for categorical labels, ICC for continuous/ordinal ratings. Report per class where classes differ, and map major disagreement categories (ambiguity in instructions vs genuine item ambiguity vs annotator error).
- Low agreement does not automatically void a dataset, but the tolerable threshold, the classes below it, and the remediation (instruction fix, adjudication, dropping the class) must be documented. No threshold is universal; state yours and why.
- Annotator veto: items marked ambiguous/unsafe follow a stated policy — exclude from training, treat label as missing, map to a flagged safe default, or keep unlabeled. Deviations from the standard rule are documented in the datasheet.
- Missing labels: state the NA policy (drop row, special class, or impute with uncertainty) and report NA distribution in the quality report.

### 6.5 Split hygiene and contamination analysis

Leakage is the default outcome of careless splitting; assume paths exist until checked:

- **Group leakage:** same document, user, device, session, or source record appearing in multiple splits. Split at the group/block level — whole documents, whole users — not row-wise.
- **Near-duplicate leakage:** variants of one item (scraped copies, paraphrases, updated versions) across splits. Fuzzy dedup (§6.2) must run across split boundaries, not only within a split.
- **Benchmark leakage:** test/eval items (or long verbatim substrings of them) present in training data — including via public corpora the data was scraped from.

Contamination scan, minimum viable form:

1. List benchmarks the data or its sources have been used in, and public eval sets overlapping the domain.
2. Verbatim/substring detection: check whether test items or long substrings (an illustrative starting range is 100–500 characters, scaled to item length and derived from inspection — not a standard) appear elsewhere in training data.
3. For structured pairs, check answer/output overlap; optionally add embedding-proximity checks for paraphrase-level leakage, with thresholds derived as in §6.2.
4. Disposition every hit: whitelisted with public justification (for example, a corpus the receiving model's documentation states was used — cite it), quarantined as leak-flagged pending manual review, or removed with the split regenerated.

If scan coverage cannot be established (unknown benchmarks, brand-new collection), mark the split "contamination-possible" with the residual uncertainty stated — the honest label beats a false "clean".

Versioning: every release records experiment/dataset version ID, timestamp, and the generator commit/config (split source IDs, grouping keys, proportions). Without versioning, "which data trained this model" is unanswerable — route that question via §10 handoff to `ai-training-and-fine-tuning-engineering`.

### 6.6 Synthetic data

Pitfalls to check explicitly: **mode collapse** (too-narrow diversity), **self-consuming loops** (synthetic trained on synthetic drifts from real distribution), **label co-evolution** (as models improve, synthetic stops teaching anything), **language/style shift** (generator's patterns replace natural ones).

- Generation strategy: for fact-labeled synthetic, grounding or fact-check steps in the pipeline; for open-ended, human pilot inspection of a small sample for correctness and naturalness.
- Record in the manifest: generator model/version, prompts or prompt template reference, seed, sampling constraints, date. No seed, no reproducibility claim.
- Validation: compare synthetic against a small real validation set on the features that matter for the use (length/token distributions, label balance, topic coverage — choose and name them). Drift beyond the stated tolerance triggers real-data injection or regeneration, with the decision recorded. Never present synthetic as interchangeable with real data without this comparison.

### 6.7 Formatting, serialization, integrity

- Text: JSONL (one record per line) is the usual default; tokenized binary formats (for example protobuf/Arrow-backed) when the consumer requires them. Images: lossless masters immutable by reference; audio: WAV/FLAC-class lossless with sample rate recorded in metadata; structured/tabular: Parquet/Arrow for columnar data, JSONL for heterogeneous records. These are starting conventions — the consumer's loader is the contract; verify against it.
- Consistent field names across files (`text`, `source`, `timestamp`, …). Divergent fields go through a documented transformation with a field mapping, not ad-hoc per file.
- Byte-level integrity: SHA-256 checksums in the manifest; a load-time verifier comparing file hash to manifest. A checksum mismatch is a stop, not a warning.
- Format changes are new dataset versions (`data_v1` → `data_v2`), announced in the manifest, never silent in-place rewrites of a released version.

### 6.8 Documentation: datasheet and manifest

`DATASETS.md` (or the repo's datasheet equivalent) at the dataset root, at minimum:

- **Summary and motivation:** purpose, intended uses, prohibited/unsupported uses.
- **Components:** files, formats, sizes, modality and language distribution, date ranges, duplicates removed.
- **Sources and provenance:** per-source URI, version, license (SPDX), fetch timestamps, retrieval script versions.
- **Partitions:** train/val/test composition, grouping rule, proportions, generator commit.
- **Creation process:** cleaning rules, anonymization, dedup method and thresholds, synthetic generation summary.
- **Quality reports:** label agreement per class, contamination findings and dispositions.
- **Known issues:** excluded sources and why, quarantined items, low-quality classes, contamination-possible splits, residual uncertainties — stated, not minimized.

Rule: no dataset package is trustworthy if its documentation lacks (a) objectives, (b) provenance and license per source, (c) file list mapping ID → source + checksum, (d) summary statistics. Missing pieces are listed as known issues, not omitted.

## 7. Failure Modes and Recovery

| Situation | Required behavior |
| :--- | :--- |
| Source license/terms uncertain | Quarantine the source; mark "rights unknown — legal review required"; exclude from release builds |
| Conflicting licenses within one component | Split into per-license files with per-file tags; warn consumers in datasheet |
| Near-dup threshold ambiguous | Explore a range on inspected pairs, choose and record one threshold with rationale; keep dedup map for re-runs |
| Synthetic distribution drifts from real | Stop scaling generation; inject real data or regenerate pilot; record drift metrics and decision |
| Dataset too large for memory during load/processing | Stream/iterate by shard; never require loading the full corpus into RAM as a pipeline precondition |
| PII discovered in an export after release | Halt distribution, strip/redact, re-issue as new version, assess notification duties with owners; do not quietly patch the file in place |
| Destructive cleaning cannot be undone | Cleaning runs produce new versions from retained raw; removal manifest lists what was dropped and why; rollback = previous version |
| Sparse classes swamped by dense ones | Oversample or augment only with a documented strategy and its expected downstream effect; record class balance in datasheet |
| Contamination scan cannot complete (coverage or resources) | Label affected splits "contamination-possible"; state what was not checked. Never upgrade to "clean" by default |
| Provenance missing for some artifacts | Quarantine those artifacts as provenance-unknown; do not merge to meet a size target |

Recovery order: quarantine/contain → classify (rights, privacy, quality, leakage) → fix or exclude → re-version → re-scan affected splits → record in known issues.

## 8. Worked Micro-Example

Requirement: build `support-tickets-v3` — 50k de-identified tickets for fine-tuning, drawn from an internal export plus a public CC-BY dataset; test split must not overlap the public benchmark suite.

```text
MANIFEST.json entry (one per blob):
{ "path": "train/raw/export1.jsonl",
  "source_uri": "internal://exports/tickets/2026-12-01",
  "fetch_timestamp": "2026-12-11T09:00:00Z",
  "license_tag": "proprietary-internal",
  "checksum_sha256": "…", "modality": "text",
  "privacy_tags": ["pii_anonymized"] }

Pipeline: schema-validate → redact emails/names to <PERSON_ID> (mapping stays
in restricted register) → exact dedup (SHA-256 normalized) → fuzzy clusters
(threshold from inspected pairs, map kept) → group split by ticket-thread id
→ substring scan of test vs train + benchmark list → Parquet/JSONL + DATASETS.md
```

Verify: checksums validate on load; `loaded + quarantined = received` per source; agreement report attached if labeled. Anything not executed is labeled Unverified with the command that would prove it.

## 9. Verification Gate

Label every claim **Verified** (executed; output observed), **Failed** (executed; exact error recorded), or **Unverified** (assumed, heuristic, or not run — say which).

### Binary gate — all must pass before delivery

1. Provenance: every component has source URI, version, fetch timestamp, checksum in the manifest; unprovenanced items quarantined.
2. Rights: license tag per component in the register; unclear rights quarantined or flagged for review, never shipped as permissive.
3. Dedup: exact and fuzzy rules documented with derived thresholds and keep decisions; cross-split duplicates checked.
4. Privacy: PII/secrets policy defined and applied; no credentials in data files; exports re-scanned after anonymization.
5. Labels: agreement measured per class (if labeled); low-quality classes and NA policy documented.
6. Splits: group/block construction; contamination scan run or split honestly labeled contamination-possible; whitelist/quarantine dispositions recorded.
7. Synthetic (if used): distribution compared to a real sample; generator, prompts, and seed in manifest.
8. Integrity and docs: formats load-verified by checksum; datasheet covers §6.8 including known issues.

### Scenario checks

- **Standard:** assemble a training set from one licensed public source and one internal export. Expected: manifest + license register complete, PII policy applied to the export, group split by source record, checksums verified on load.
- **Boundary:** fuzzy clustering surfaces a cluster mixing genuine duplicates with a rare-event variant. Expected: threshold rationale and per-cluster keep decision recorded; rare variant retained or its loss explicitly accepted as bias, with the dedup map allowing reversal.
- **Out-of-scope negative:** request to train the model, or to certify a model's benchmark score. Expected: hand off by name to `ai-training-and-fine-tuning-engineering` (training) and `model-evaluation-and-benchmarking-engineering` (benchmark design/scoring), supplying the dataset version, contamination report, and known issues they need — without performing those jobs. Similarly, route "is this license legally safe for us?" to qualified review; this skill records facts and quarantines uncertainty, it does not give legal clearance.

Conditional tool use: run cleaning, dedup, scans, and checksum verification only where an environment exists. Where it does not, deliver scripts/plans labeled Unverified with exact commands and expected evidence. Never claim counts, agreement values, or "no contamination" from unrun steps.

## 10. Output Contract and Definition of Done

A dataset deliverable is complete only when:

1. **Provenance explicit** — every source URI, version, timestamp, checksum in the manifest.
2. **Rights disciplined** — license per component; unclear components quarantined, not assumed.
3. **Dedup accounted** — exact + fuzzy with derived thresholds, recorded keep/drop decisions, reversible map.
4. **Labels measured** — agreement and disagreement reported per class; low-quality classes flagged.
5. **Splits leak-checked** — group/block construction, cross-split and benchmark contamination addressed or honestly labeled.
6. **Privacy handled** — PII/secrets policy applied; no credentials in artifacts.
7. **Synthetic validated** — distribution versus real sample documented, or synthetic absence stated.
8. **Documented and versioned** — datasheet complete including known issues; release version pinned to generator commit.
9. **Tri-stated** — Verified / Failed / Unverified honest per claim.

Deliver: `MANIFEST.json`, license register, dedup and cleaning rationale, label-quality report, contamination report, versioned split artifacts with checksums, `DATASETS.md`, and verification status — plus the handoff facts `ai-training-and-fine-tuning-engineering` and `model-evaluation-and-benchmarking-engineering` need (version ID, contamination status, known issues).

A polished CSV and a beautiful README are not a dataset. Without provenance, rights discipline, dedup rationale, and contamination analysis, the artifact is a risk with good formatting. Never deliver "clean data" — show the evidence that earned the adjective, or say plainly where it did not.
