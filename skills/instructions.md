# Skill Routing Instructions

Use this guide to choose the smallest set of skills that fully covers a task. The detailed workflows, boundaries, and output requirements live in each linked skill file under [`OpenCode/`](OpenCode/).

## How to choose a skill

1. **Route by the requested outcome.** Pick the skill that owns the main deliverable, not every skill whose subject appears in the prompt.
2. **Check its scope and handoffs.** Open the linked skill and read its scope, pre-flight decisions, workflow, and output contract before substantial work.
3. **Add a neighbor only at a real boundary.** Bring in another skill when the task crosses ownership, such as moving from API contract design into implementation, or from implementation into security review.
4. **Keep evidence honest.** Follow the chosen skill's verification rules. Mark work unverified when required sources, access, or execution are unavailable.
5. **For mixed tasks, sequence the work.** Frame the decision or requirements first, do the specialist design and implementation, then verify and document the result.

If a request is ambiguous between two skills, use the user’s intended deliverable to decide. Ask a concise question only when that ambiguity would materially change the work.

## Skill directory

### AI systems

| Skill | Use it when… |
|---|---|
| [AI Agent Engineering](OpenCode/ai-agent-engineering.md) | Designing an agent loop, planning, tool selection, delegation, state, budgets, stopping conditions, or debugging loops and false completion. |
| [AI Safety, Alignment & Evaluation](OpenCode/ai-safety-alignment-and-evaluation.md) | Threat modeling or red-teaming an AI system for jailbreaks, prompt injection, unsafe output, leakage, over-refusal, sycophancy, or tool abuse; deciding deployment controls. |
| [AI Training & Fine-Tuning Engineering](OpenCode/ai-training-and-fine-tuning-engineering.md) | Planning or debugging pretraining, SFT, LoRA/QLoRA, preference optimization, checkpoints, training metrics, or regressions after fine-tuning. |
| [Context & Prompt Engineering](OpenCode/context-and-prompt-engineering.md) | Writing or evaluating system/developer prompts, instruction priority, structured output, few-shot examples, or context budgeting. |
| [Inference & Model Serving Engineering](OpenCode/inference-and-model-serving-engineering.md) | Serving models under latency, throughput, cost, concurrency, batching, streaming, KV-cache, quantization, or workload constraints. |
| [MCP & Tool Integration Engineering](OpenCode/mcp-and-tool-integration-engineering.md) | Building or debugging an MCP client/server, choosing tools/resources/prompts, protocol revisions, schemas, transports, auth, or wire-level behavior. |
| [Model Evaluation & Benchmarking Engineering](OpenCode/model-evaluation-and-benchmarking-engineering.md) | Designing or running reproducible model comparisons, regression evaluations, human evaluations, benchmark harnesses, or statistical score comparisons. |
| [Multimodal AI Engineering](OpenCode/multimodal-ai-engineering.md) | Processing or evaluating images, audio, or video; selecting modality inputs, frame rates, resolution, alignment, transcription, OCR, or captions. |
| [Principal LLM Engineering](OpenCode/principal-llm-engineering.md) | Selecting a model family or assessing architecture, tokenizer/chat template, context limits, modality, quantization, or training-stage claims. |
| [RAG & Knowledge Systems Engineering](OpenCode/rag-and-knowledge-systems-engineering.md) | Building or diagnosing retrieval-augmented generation: ingestion, chunking, hybrid search, reranking, citations, freshness, ACLs, and answer grounding. |

### Software, platforms & operations

| Skill | Use it when… |
|---|---|
| [API & Integration Engineering](OpenCode/api-and-integration-engineering.md) | Designing or consuming REST/RPC APIs and webhooks, handling pagination, idempotency, retries, versioning, or integration errors. |
| [Application Security Engineering](OpenCode/application-security-engineering.md) | Reviewing an application for vulnerabilities, authorization flaws, injection, SSRF, session issues, secrets, or supply-chain risks; producing repro-backed findings. |
| [Cloudflare & Edge Engineering](OpenCode/cloudflare-and-edge-engineering.md) | Choosing or configuring Cloudflare Workers, Pages, D1, KV, R2, Durable Objects, Queues, routing, or edge caching. |
| [Database & Storage Engineering](OpenCode/database-and-storage-engineering.md) | Selecting a datastore, designing schemas/indexes/transactions, investigating query plans, or planning safe database migrations and partitioning. |
| [Developer Experience & SDK Engineering](OpenCode/developer-experience-and-sdk-engineering.md) | Designing an SDK or client library, types, error models, safe defaults, pagination/retries, semver, or a runnable consumer quickstart. |
| [Developer Tooling & CLI Engineering](OpenCode/developer-tooling-and-cli-engineering.md) | Designing a CLI command surface, flags/help, configuration, exit codes, JSON output, dry-run, confirmation, or non-interactive behavior. |
| [DevOps & CI/CD Engineering](OpenCode/devops-and-cicd-engineering.md) | Building or fixing CI pipelines, deployment automation, release strategies, build caching, environment parity, or rollback procedures. |
| [Distributed Systems Engineering](OpenCode/distributed-systems-engineering.md) | Reasoning about cross-service consistency, messaging, ordering, delivery, coordination, leases, sagas, outbox patterns, or backpressure. |
| [Network & Protocol Engineering](OpenCode/network-and-protocol-engineering.md) | Diagnosing DNS, TLS, HTTP, proxy/CDN, socket, connection, or timeout failures at the network/protocol layer. |
| [Site Reliability Engineering](OpenCode/site-reliability-engineering.md) | Defining SLIs/SLOs and error budgets, improving alerting/observability, responding to incidents, writing postmortems, or reducing on-call toil. |
| [Software Engineering & Functions Coding](OpenCode/software-engineering-and-functions-coding.md) | Implementing, reviewing, refactoring, or debugging application code, endpoints, workers, libraries, migrations, or concurrency behavior. |
| [UI Design](OpenCode/ui-design.md) | Designing or revising screens, components, interaction states, responsive behavior, visual systems, motion, or accessibility. |
| [Workflow Automation & Orchestration Engineering](OpenCode/workflow-automation-and-orchestration-engineering.md) | Building scheduled/event-driven jobs, DAGs, queues, fan-out/fan-in, durable steps, retries, backpressure, or workflow observability. |

### Data, research & product

| Skill | Use it when… |
|---|---|
| [Data Analytics & Decision Science](OpenCode/data-analytics-and-decision-science.md) | Computing what happened, diagnosing metric changes, comparing outcomes, creating decision-linked analyses, or defining metrics and dashboards. |
| [Data Engineering & Pipeline Architecture](OpenCode/data-engineering-and-pipeline-architecture.md) | Designing ingestion or transformation pipelines, CDC/streaming/batch, schema evolution, backfills, quality gates, quarantine, or lineage. |
| [Dataset Engineering](OpenCode/dataset-engineering.md) | Collecting, cleaning, documenting, labeling, deduplicating, splitting, privacy-reviewing, or checking contamination in a dataset. |
| [Principal Technical Research](OpenCode/principal-technical-research.md) | Verifying version-sensitive technical claims, comparing technologies, resolving docs/code conflicts, or researching a decision from sourced evidence. |
| [Product Management & Technical Strategy](OpenCode/product-management-and-technical-strategy.md) | Framing a product problem, writing outcome requirements, prioritizing work, scoping an MVP, shaping a roadmap, or making a build-vs-buy decision. |
| [Scientific Research Methodology](OpenCode/scientific-research-methodology.md) | Designing an experiment or observational study, assessing causality, interpreting statistics, checking for p-hacking, or writing reproducible methods/results. |

### Communication & skill design

| Skill | Use it when… |
|---|---|
| [Technical Documentation & Knowledge Engineering](OpenCode/technical-documentation-and-knowledge-engineering.md) | Creating or repairing READMEs, tutorials, how-to guides, references, ADRs, information architecture, or documentation freshness and automation. |
| [Writing](OpenCode/writing.md) | Drafting, rewriting, or polishing prose, messages, articles, proposals, guides, specifications, or other publishable communication. |
| [Skill Creator](OpenCode/skill-creator.md) | Creating, auditing, revising, consolidating, or validating reusable skill files and skill-library architecture. |

## Common boundaries and handoffs

| If the task crosses… | Route the work like this |
|---|---|
| Product intent → implementation | Use Product Management & Technical Strategy to establish problem, outcome, constraints, and acceptance criteria; then use the relevant engineering skill to design or build. |
| Research → decision or experiment | Use Principal Technical Research to verify technical claims. Use Scientific Research Methodology for study design and causal claims. Use Data Analytics & Decision Science to compute and interpret supplied data. |
| API → code or consumer library | Use API & Integration Engineering for the service contract/integration behavior; Software Engineering for application implementation; Developer Experience & SDK Engineering for the client library surface. |
| CLI → SDK | Use Developer Tooling & CLI Engineering for commands and terminal contracts; Developer Experience & SDK Engineering for imported library APIs and consumer ergonomics. |
| MCP → agent | Use MCP & Tool Integration Engineering for protocol/server/client contracts; AI Agent Engineering for the model’s control loop and tool-choice policy. |
| Prompt → retrieval | Use Context & Prompt Engineering for instructions and context assembly; RAG & Knowledge Systems Engineering for corpus ingestion, retrieval, permissions, freshness, and grounding. |
| Dataset → training/evaluation | Use Dataset Engineering for dataset construction and provenance; AI Training & Fine-Tuning Engineering for training runs; Model Evaluation & Benchmarking Engineering for evaluation tasks and score comparisons. |
| Application risk → AI-specific risk | Use Application Security Engineering for application trust boundaries and vulnerabilities; AI Safety, Alignment & Evaluation for model behavior, jailbreaks, refusal quality, and AI deployment controls. Use both when both risk classes are in scope. |
| Workflow → infrastructure or service contract | Use Workflow Automation & Orchestration Engineering for durable orchestration; DevOps & CI/CD Engineering for provisioning and delivery; API & Integration Engineering for external service contracts. |
| Code → production reliability | Use Software Engineering for application behavior; Site Reliability Engineering for SLOs, alerting, incident response, and operational readiness. |
| Documentation → prose editing | Use Technical Documentation & Knowledge Engineering for source of truth, page type, structure, and maintenance; Writing for voice, clarity, and editorial quality. |
| Edge → general system design | Use Cloudflare & Edge Engineering for Cloudflare-specific product fit and behavior; use Database, Distributed Systems, DevOps, or SRE for the underlying data, consistency, delivery, or reliability question. |

## Suggested sequence for common requests

- **Build a product feature:** product framing (when needed) → specialist design/implementation skill → security or reliability review when applicable → documentation and writing.
- **Investigate a technical claim:** Principal Technical Research → specialist engineering skill for the affected system → implementation or documentation only after the claim is verified.
- **Ship an AI feature:** Principal LLM or model-selection work (when needed) → prompt/RAG/agent/MCP specialist as applicable → application security and AI safety review → evaluation and serving → operational readiness.
- **Analyze an experiment:** Scientific Research Methodology for design and causal limits; Data Analytics & Decision Science for computation and decision interpretation. Dataset Engineering owns construction and provenance if the data itself needs work.
- **Create or change a skill:** Skill Creator for the skill specification; Writing for prose quality only when editorial work is also requested.

These sequences are starting points, not mandatory ceremonies. Skip stages that do not match the requested work, and follow each skill’s explicit scope and evidence requirements.
