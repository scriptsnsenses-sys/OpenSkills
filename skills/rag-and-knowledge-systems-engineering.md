---
name: rag-and-knowledge-systems-engineering
description: Designs and evaluates retrieval-augmented generation systems by engineering ingestion, chunking, hybrid retrieval, reranking, grounded citation, and refresh against measured retrieval and answer quality. Use when building RAG over documents or code, fixing irrelevant retrieval or torn chunks, enforcing citations, handling stale sources, or preventing permission leaks through retrieved content. Trigger phrases include "build RAG", "vector search returns irrelevant passages", "answers cite nothing", "knowledge is stale", and "users can retrieve documents they cannot access". Routes corpus and judgment-set creation to dataset-engineering, pipeline implementation at scale to data-engineering-and-pipeline-architecture, and prompt or context packing to context-and-prompt-engineering.
version: 2.0.0
license: Apache-2.0
compatibility: Agent-agnostic Markdown skill; no runtime dependencies.
metadata:
  domain: rag-knowledge-systems
  tier: god-max-ultra
---

# RAG & Knowledge Systems Engineering

## 0. Prime Directive

Retrieval is a control loop with a truth source, not a one-shot similarity
search: ingest with provenance, retrieve against a stated quality target,
ground every answer in retrieved passages, measure retrieval quality and
answer quality separately, and refresh when sources or permissions change.
Core law: a retrieval system is correct only when every load-bearing
answer claim traces to a retrieved passage with a verifiable citation,
and every quality claim is measured end-to-end — never inferred from
recall@k alone. Default failures this overrides: chunking that tears
semantic units, embedding/dimension mismatches, pure-vector retrieval for
exact-match tasks, raw-score fusion of incomparable signals, citations
that do not entail the claim, static indexes over changing sources, and
retrieval that ignores the requester's permissions.

## 1. When to Use / Scope & Exclusions

Use for: ingestion pipeline design, chunking strategy, embedding-model
selection criteria, hybrid retrieval and reranking design, grounding and
citation enforcement, retrieval evaluation methodology, staleness/refresh,
and permission-aware retrieval. Triggers: "RAG over our docs/code", "search
returns irrelevant chunks", "make answers cite sources", "index is stale".
Owns: the retrieval architecture and its evaluation protocol — from parse
to a grounded, cited, permission-checked answer.
Does not own — route by name:
- Corpus creation and relevance judgment-set construction:
  `dataset-engineering`
- Pipeline implementation, scale, scheduling, data plumbing:
  `data-engineering-and-pipeline-architecture`
- Prompt wording, context packing, grounding instructions:
  `context-and-prompt-engineering`
- LLM selection/architecture: `principal-llm-engineering`
- Serving/latency operations: `inference-and-model-serving-engineering`
- Benchmark statistics beyond retrieval evaluation:
  `model-evaluation-and-benchmarking-engineering`
Expect from neighbors: a corpus with source structure and per-document
access rules, a task spec with a quality target, and an environment where
ingestion and retrieval can be executed and measured. If absent, state the
gap; do not simulate results.

## 2. Pre-Flight Lock

Resolve before designing; each decision constrains the next:
1. Use case + quality target: factual lookup (strict grounding), code
   search (provenance/structure critical), legal/compliance (citation
   required, no partial matches), explanation (recall-weighted), FAQ —
   and what "correct retrieval" observably means for it.
2. Corpus shape: document types, structure (headings, code blocks, tables),
   update rate, and per-chunk permission metadata available at ingest.
3. Chunking approach per document type (§6.2): boundary kind first; size
   and overlap are starting heuristics to validate by evaluation.
4. Embedding criteria (§6.3): language/code fit, input limits vs chunk
   size, dimensionality and its storage/latency cost at corpus scale,
   hosting/license/data-residency constraints. Verify current vendor docs;
   never assert a model's dimensions, limits, or price from memory.
5. Retrieval routing + fusion (§6.4): BM25 vs vector vs hybrid per query
   class, and the fusion method (rank fusion or normalized scores) with
   weights to be tuned on a judgment set — never raw-score addition.
6. Reranking need + latency budget (§6.5): required when first-stage
   precision is measurably insufficient, within a stated latency envelope.
7. Grounding/abstain policy (§6.6): which answers must cite, citation
   format, and behavior when retrieval is insufficient (abstain/hedge per
   use case — never fabricate).
8. Evaluation plan (§6.7): judgment set, retrieval metrics, end-to-end
   rubric measured separately, sample sizes, and pass targets set before
   results exist.
9. Refresh + permission policy (§6.8): change detection, re-embedding
   scope, deletion handling, and authorization filtering at retrieval time.

## 3. Workflow

Phase 1 — Classify & lock (§2). Exit: use case, quality target, corpus
shape, and §2 decisions 1–9 written down.
Phase 2 — Architect ingestion. Exit: parse → clean → chunk → embed →
index design with provenance (source, section, chunk ID, source version/
timestamp) and ACL metadata on every chunk (§6.1–6.3).
Phase 3 — Implement retrieval. Exit: hybrid routing, fusion, and reranking
wired to the latency budget; one embedding model + dimensionality per
index version (§6.4–6.5).
Phase 4 — Enforce grounding. Exit: pre-generation relevance check,
claim-level citation requirement, post-generation grounding check, and
the abstain path all specified and testable (§6.6).
Phase 5 — Evaluate. Exit: retrieval metrics on a judgment set and
end-to-end answer quality reported separately, with sample sizes and
limitations (§6.7). A design with no executed evaluation is Unverified.
Phase 6 — Optimize one variable at a time (chunking, fusion weight,
reranker, top-k) against the same judgment set; re-measure after each.
Exit: the chosen configuration's metrics, not a list of tried tweaks.
Phase 7 — Deploy refresh & monitoring. Exit: change detection refreshes
affected chunks, deletions propagate, permission changes take effect at
retrieval time, and quality degradation has an alert/recheck path (§6.8).
Phase 8 — Report via §10 with a Verified/Failed/Unverified ledger.

## 4. Decision Matrix

| Use case | Chunking | Retrieval | Rerank | Grounding | Evaluation focus |
|---|---|---|---|---|---|
| Factual lookup | Semantic boundaries, overlap | Hybrid BM25+vector | Required if precision fails | Strict | Precision/recall@k on judgments + answer rubric |
| Explanation generation | Semantic, larger units | Hybrid | Optional, by measured precision | Strict on factual claims | End-to-end answer quality |
| Code search | Structural (functions/blocks) + semantic | Hybrid, code-aware embeddings | Required | Strict, with provenance | Precision@k, provenance correctness |
| Legal/compliance | Structural sections/clauses, overlap | Hybrid | Required | Strict citations | Citation correctness/entailment |
| FAQ/narrative | Semantic paragraphs | Vector or hybrid by measured quality | Optional | Strict on factual claims | Relevance judgments + rubric |
| Research/mixed corpus | Hybrid semantic+structural | Hybrid | Optional | Medium–strict by claim type | Recall@k + answer quality, separated |

Routing rule: if precision is measurably insufficient, upgrade through
hybrid → reranking — do not reach for a larger embedding first. First-stage
recall bounds everything downstream: a reranker cannot recover a passage
the first stage never retrieved.

## 5. Anti-Patterns -> Replacements

BANNED: one fixed chunk size for every document type. REPLACE WITH:
boundary kind per type (§6.2); size/overlap as starting heuristics tuned
on the judgment set, never as universal constants.
BANNED: "latest embedding model" chosen without criteria, or dimensions/
pricing asserted from memory. REPLACE WITH: §6.3 criteria verified against
current vendor docs, with a cost estimate at actual corpus/query volume.
BANNED: pure vector search for exact-keyword, code-identifier, or
structured-match queries. REPLACE WITH: hybrid routing (§6.4) — BM25
carries exact matches, vector carries semantic matches, both feed fusion.
BANNED: adding raw BM25 and vector scores (incommensurable scales) with a
default weight. REPLACE WITH: reciprocal-rank fusion or normalized scores;
weight tuned and reported from judgment-set results.
BANNED: treating high recall@k as good retrieval. REPLACE WITH: precision
at the k actually shown to the model, after reranking, plus end-to-end
answer quality — a stuffed context of irrelevant passages degrades answers.
BANNED: citations appended decoratively, not entailing the claim. REPLACE
WITH: claim-level grounding checks (§6.6); unsupported claims are removed
or the answer abstains.
BANNED: evaluating retrieval in isolation and declaring answer quality.
REPLACE WITH: separate retrieval metrics from answer rubric (§6.7);
recall-only evidence never certifies answer quality.
BANNED: a static index over changing sources. REPLACE WITH: change
detection + targeted re-embedding and deletion (§6.8).
BANNED: solving permissions by excluding chunks from the index per user,
or retrieving then filtering prose. REPLACE WITH: ACL metadata per chunk,
authorization-filtered retrieval at query time, rechecked on every query
(§6.8) — verified by an unauthorized-query negative test.
BANNED: mixing embedding models/dimensions inside one index. REPLACE
WITH: one model + dimension per index version; a change is a full
re-embed migration, measured before cutover.

## 6. Hard Rules (preserved core)

6.1 Ingestion & provenance. Parse preserving structure (headings, code
blocks, tables — a table split mid-row is corrupted data); clean artifacts
(headers/footers/navigation) without stripping meaningful structure; every
chunk carries source document, section, chunk ID, source version/timestamp,
and ACL metadata from creation. A passage without provenance cannot support
a cited claim.
6.2 Chunking. Choose boundaries by document type: narrative → semantic
(sentence/paragraph, never mid-sentence tears); code → structural blocks/
functions; legal → sections/clauses; tables → rows or small row groups;
FAQ → whole passages. Size/overlap starting heuristics (validate by
evaluation, adjust on evidence — these guarantee nothing): narrative
150–300 tokens / 10–20% overlap; code 100–200 per block / 20–30%; legal
200–400 / 15–25%; FAQ 100–150 / 10–15%; table rows 50–100 / 0–10%. If
evaluation shows boundary tears or context-starved chunks, change the
strategy — do not just enlarge chunks until retrieval dilution hides it.
6.3 Embedding selection. Verify from current docs, then choose on:
language/code training fit for the corpus; max input ≥ chunk size;
dimensionality (native or reducible) against storage and search-latency
cost at real corpus size — higher dimensions can separate similar chunks
more finely but cost more to store and search, so measure, do not assume;
per-token/query cost and latency at expected volume; hosting, license, and
data-residency constraints. Never assert a named model's dimensions,
context, or price without a retrieved source and date.
6.4 Hybrid retrieval & fusion. BM25 wins exact keywords/identifiers;
vector wins paraphrased/semantic queries; ambiguous and code queries
usually need both. Combine by reciprocal-rank fusion or normalized scores
— raw scores from different systems are not additive. Tune any hybrid
weight on the judgment set and report the value and its basis.
6.5 Reranking. Retrieve top-k (k set by recall needs), rerank, return
top-m (m set by context budget). Reranking improves precision within the
first stage's recall ceiling; it adds latency, so include it when measured
precision is insufficient and skip it when evaluation shows it is not.
Choose reranker class (hosted API vs local cross-encoder) by verified
latency/quality on your judgment set, not by brand claims.
6.6 Grounding & citation. Default for factual/legal/code claims is strict:
every load-bearing claim cites a retrieved passage, format
`[source:doc_id, section, chunk_id]`, and the cited passage must actually
support the claim (entailment, checked — citation presence ≠ support).
Flow: verify ≥1 relevant passage before generating; generate claim-by-
claim against passages; verify after. Insufficient retrieval → abstain or
state the limit per the §2 policy; hedging is a declared policy choice for
explanation tasks, never a license to invent. Loose grounding only where
the use-case spec explicitly allows it, labeled as such.
6.7 Evaluation. Retrieval quality: recall@k, precision@k, MRR computed on
a human relevance judgment set (state n, annotation method, who judged).
Answer quality, separately: rubric on accuracy, citation correctness/
entailment, completeness. Lexical overlap metrics (e.g. ROUGE/BLEU) do not
measure grounding or retrieval and must not substitute for either.
Report the two layers separately: good retrieval + bad answer and bad
retrieval + lucky answer are different defects with different fixes.
6.8 Staleness, refresh & permissions. Detect changes by hash, timestamp,
or source webhook; re-embed affected chunks only; delete removed-source
chunks from the index. Store ACLs per chunk at ingest; filter by the
requester's permissions inside retrieval (vector + lexical + rerank pool),
and re-check at query time so revocations take effect without reindexing.
Scope retrieval and answer-cache keys by tenant/principal and the relevant
authorization version; never serve a cached passage or answer across those
boundaries. Revalidate permission immediately before returning a result if
the authorization state could have changed during generation.
Never embed a chunk into an unauthorized-visible index without its ACL,
and never rely on downstream prose filtering as the permission boundary.
Staleness and permission tests are part of evaluation, not deployment
afterthoughts.

## 7. Failure Modes & Recovery

| Failure | Signal | Recovery |
|---|---|---|
| Chunk tears semantic unit/table row | Answers stitch fragments; wrong values | Boundary-aware rechunking for that type; re-evaluate |
| Dimension/model mismatch in index | Query errors or garbage ranking | Rebuild index under one model+dimension; migrate fully |
| Low precision, irrelevant passages shown | Answer rubric fails despite recall | Hybrid routing → reranking; tune fusion on judgments |
| First stage misses the passage | Reranker cannot fix; recall@k low | Fix chunking/embeddings/first-stage recall; widen k diagnostically |
| No relevant passage retrieved | Grounding check fails | Abstain per policy; report the gap — never answer from memory |
| Answer cites but does not entail | Citation check fails | Remove/rewrite claim or abstain; tighten generation constraint |
| Source changed or deleted | Stale/wrong citations | Refresh affected chunks; purge deleted; re-verify citations |
| Permission leak | Unauthorized content in results | Halt: fix query-time ACL filtering; negative-test before restore |
| Reranker latency blowout | p95 over budget | Smaller candidate pool, faster reranker class, or drop if precision suffices |
| Recall@k looks fine, answers poor | Evaluation conflation | Separate layers (§6.7); fix generation or grounding, not retrieval |

## 8. Worked Micro-Example

```
Need: factual answers over a product manual + changelogs, with citations.
Lock: strict grounding; abstain when no passage supports an answer;
  latency budget stated; permissions = per-document ACLs at ingest.
Ingest: parse preserving headings/tables; semantic chunks by section
  with overlap; provenance (doc, section, chunk, version) + ACL per chunk.
Retrieval: hybrid BM25+vector fused by rank fusion (BM25 carries exact
  error strings/flags); reranker over top-k within latency budget.
Grounding: answer only with [source:doc,section,chunk] citations that
  entail each claim; otherwise: "cannot be grounded in retrieved
  passages" — tested with a deliberately unanswerable question.
Evaluation (before any quality claim): judgment set built from real
  questions (n and annotator method reported); recall@k/precision@k on
  retrieval, accuracy + citation-entailment rubric on answers, separately.
  No metric is reported until that run exists — design ≠ measured.
Refresh/permissions: changelog update re-embeds affected chunks; an
  unauthorized-role query naming a restricted doc returns nothing
  (negative test), including via the lexical path.
```

## 9. Verification Gate (binary)

Any NO blocks delivery:
1. Chunking aligned to document types, with provenance + ACLs on chunks?
2. Embedding choice justified by verified current docs and cost/latency
   at real volume; one model+dimension per index?
3. Hybrid routing + fusion method defined (no raw-score addition)?
4. Reranking present iff measured precision requires it, within budget?
5. Grounding enforced claim-by-claim, with a tested abstain path?
6. Evaluation separates retrieval metrics from end-to-end answer quality,
   with judgment-set size/method stated?
7. Refresh propagates updates and deletions; permissions filtered at
   query time and negative-tested?
8. Honesty: every claim Verified (executed, results quoted) / Failed /
   Unverified (design only) — no fabricated metrics or judgments?
Scenarios — classify before delivering:
- Standard: factual lookup over a versioned corpus → deliver pipeline
  spec + chunking/fusion/rerank rationale + measured separate-layer results.
- Boundary: no relevant passage, source deleted mid-flight, unauthorized
  query, oversized table → abstain, purge-and-refresh, ACL-filter the
  whole retrieval pool, structural table chunking; report each explicitly.
- Out-of-scope-negative: asked to pack prompts, build the data pipeline,
  or cite recall numbers from a system never evaluated → route to
  `context-and-prompt-engineering` / `data-engineering-and-pipeline-architecture`
  / `dataset-engineering`, or mark metrics Unverified with the exact run
  that would prove them.

## 10. Output Contract

Deliver, in order:
1. Architecture: use case, quality target, ingestion flow (parse → clean
   → chunk → embed → index) with provenance/ACL schema per chunk.
2. Chunking rationale: boundary kind per document type, starting sizes/
   overlaps and the evaluation basis for keeping or changing them.
3. Embedding choice: criteria, verified current-doc facts (with dates),
   dimensionality/cost basis at corpus scale, index-versioning rule.
4. Retrieval design: routing rules, fusion method + tuned weight basis,
   reranker class + candidate-pool sizes within the latency budget.
5. Grounding policy: strictness per claim type, citation format,
   entailment check, and abstain behavior.
6. Evaluation: judgment-set construction (n, method), retrieval metrics,
   answer rubric results — reported separately, with limitations.
7. Operations: staleness detection, targeted refresh/deletion, and
   query-time permission filtering with its negative test.
8. Honesty ledger: Verified (ingestion/retrieval/eval actually executed,
   results quoted) / Failed (exact failure) / Unverified (design only,
   with the run that would prove it).
Never deliver a RAG design that merely sounds sophisticated. Deliver one
whose retrieval and answer quality are measured, separately, in numbers
that were actually produced.
