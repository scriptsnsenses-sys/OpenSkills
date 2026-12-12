# OpenSkills

**Specialist skills for AI agents. Built with intention. Open for everyone.**

![Open Source](https://img.shields.io/badge/Open%20Source-Community%20Driven-2ea44f?style=for-the-badge)
![AI Skills](https://img.shields.io/badge/Focus-AI%20Agent%20Skills-6554C0?style=for-the-badge)
![Markdown](https://img.shields.io/badge/Format-Markdown-2563eb?style=for-the-badge)
![Contributions Welcome](https://img.shields.io/badge/Contributions-Welcome-brightgreen?style=for-the-badge)
![License](https://img.shields.io/badge/License-Apache%202.0-blue?style=for-the-badge)

OpenSkills is an open-source collection of carefully engineered skill files that help AI assistants approach specialized work with greater structure, discipline, and consistency.

Instead of relying on short, generic prompts, OpenSkills provides detailed operating specifications: professional roles, decision frameworks, workflows, domain standards, failure-handling guidance, and quality gates.

> **The goal isn't to give an AI more instructions. It's to give it a better way to work.**

📖 **New to OpenSkills?** Start with the [User Manual](how-to-use.md) for setup, integration, configuration, and usage instructions.

---

## Contents

- [Why OpenSkills?](#why-openskills)
- [What is a skill?](#what-is-a-skill)
- [Skill collection](#skill-collection)
- [Design principles](#design-principles)
- [Getting started](#getting-started)
- [User manual](#user-manual)
- [Using a skill](#using-a-skill)
- [Creating a new skill](#creating-a-new-skill)
- [Quality standards](#quality-standards)
- [Contributing](#contributing)
- [Roadmap](#roadmap)
- [License](#license)

## Why OpenSkills?

General-purpose AI assistants can be useful across many disciplines, but complex work often benefits from explicit specialist guidance. A software engineering task, a technical research project, and a product design assignment require different ways of thinking, different standards, and different validation methods.

OpenSkills organizes that guidance into reusable, focused skill files.

Each skill aims to help an AI assistant:

- Understand the task before acting.
- Choose an approach that fits the domain and constraints.
- Follow clear technical or professional standards.
- Anticipate common failure modes.
- Verify work instead of assuming it is correct.
- Communicate limitations and uncertainty honestly.

OpenSkills does not change a model's underlying capabilities, grant access to tools, or guarantee error-free output. It provides structured guidance that an AI system can use when the skill is available in its context.

## What is a skill?

A skill is a focused set of instructions for a particular discipline or type of work. It is more substantial than a one-line prompt and more specific than a general request to "do a good job."

A well-designed OpenSkills skill may define:

1. **Mission and scope** — what the specialist is responsible for, and what falls outside its remit.
2. **Decision methodology** — how to understand a task, evaluate constraints, and choose an approach.
3. **Domain standards** — relevant concepts, practices, and implementation requirements.
4. **Execution workflow** — how to move from discovery through delivery.
5. **Failure modes** — what can go wrong and how to respond.
6. **Quality gates** — how to inspect and verify the result.
7. **Definition of done** — what evidence is needed before work can be considered complete.

Skills are designed to be independent enough to use on their own while remaining compatible with other specialist skills.

## Skill collection

OpenSkills brings together **32 specialist skills** across software engineering, AI and machine learning, infrastructure, research, data, product strategy, and professional communication.

Each skill has a defined area of responsibility, with the collection's central routing instructions helping AI agents identify the right specialist for a task.

### AI & Machine Learning

| # | Skill | Focus |
|---:|---|---|
| 1 | **AI Agent Engineering** | Agent architectures, autonomous workflows, planning, execution, and agent reliability. |
| 2 | **AI Safety, Alignment & Evaluation** | AI safety practices, alignment considerations, risk assessment, and behavioral evaluation. |
| 3 | **AI Training & Fine-Tuning Engineering** | Model training, fine-tuning strategies, optimization, and training workflows. |
| 4 | **Context & Prompt Engineering** | Context management, prompt design, instruction hierarchy, and context optimization. |
| 5 | **Inference & Model Serving Engineering** | Model deployment, inference optimization, serving infrastructure, and throughput. |
| 6 | **MCP & Tool Integration Engineering** | Model Context Protocol, tool interfaces, integrations, and external capabilities. |
| 7 | **Model Evaluation & Benchmarking Engineering** | Evaluation methodology, benchmarks, performance measurement, and model comparisons. |
| 8 | **Multimodal AI Engineering** | Systems involving text, images, audio, video, and multimodal model workflows. |
| 9 | **Principal LLM Engineering** | Large language model architecture, engineering decisions, and end-to-end LLM systems. |
| 10 | **RAG & Knowledge Systems Engineering** | Retrieval-augmented generation, knowledge pipelines, indexing, and retrieval quality. |

### Software Engineering & Infrastructure

| # | Skill | Focus |
|---:|---|---|
| 11 | **API & Integration Engineering** | API architecture, interface contracts, integrations, and service interoperability. |
| 12 | **Application Security Engineering** | Application security, threat modeling, secure development, and vulnerability prevention. |
| 13 | **Cloudflare & Edge Engineering** | Cloudflare services, edge computing, serverless architectures, and distributed edge applications. |
| 14 | **Database & Storage Engineering** | Database architecture, data modeling, storage systems, and data integrity. |
| 15 | **Developer Experience & SDK Engineering** | SDK design, developer-facing interfaces, API usability, and integration experience. |
| 16 | **Developer Tooling & CLI Engineering** | Command-line applications, developer utilities, tooling architecture, and workflows. |
| 17 | **DevOps & CI/CD Engineering** | Build pipelines, automation, continuous integration, delivery, and release workflows. |
| 18 | **Distributed Systems Engineering** | Distributed architectures, coordination, consistency, scalability, and fault tolerance. |
| 19 | **Network & Protocol Engineering** | Networking fundamentals, communication protocols, and network architecture. |
| 20 | **Site Reliability Engineering** | Reliability, observability, incident management, service health, and operational excellence. |
| 21 | **Software Engineering & Functions Coding** | Software implementation, functional correctness, debugging, testing, and maintainable code. |
| 22 | **UI Design** | Interface design, visual systems, interaction patterns, accessibility, and responsive experiences. |
| 23 | **Workflow Automation & Orchestration Engineering** | Workflow design, orchestration, automation systems, and multi-step execution. |

### Data & Analytics

| # | Skill | Focus |
|---:|---|---|
| 24 | **Data Analytics & Decision Science** | Analytical methods, metrics, business intelligence, and evidence-based decisions. |
| 25 | **Data Engineering & Pipeline Architecture** | Data infrastructure, ETL/ELT pipelines, transformations, and data architecture. |
| 26 | **Dataset Engineering** | Dataset creation, curation, preprocessing, quality control, and dataset management. |

### Research, Product & Communication

| # | Skill | Focus |
|---:|---|---|
| 27 | **Principal Technical Research** | Technical investigation, source evaluation, comparative research, and evidence synthesis. |
| 28 | **Product Management & Technical Strategy** | Product direction, requirements, prioritization, technical strategy, and trade-off analysis. |
| 29 | **Scientific Research Methodology** | Research design, hypotheses, experimental methods, and scientific rigor. |
| 30 | **Technical Documentation & Knowledge Engineering** | Technical documentation, knowledge organization, information architecture, and documentation systems. |
| 31 | **Writing** | Professional writing, communication, editorial quality, structure, and clarity. |

### Skill Architecture & Meta-Engineering

| # | Skill | Focus |
|---:|---|---|
| 32 | **Skill Creator** | Designing, authoring, evaluating, and maintaining high-quality specialist skills. |

### Skill discovery and routing

The central [`skills/instructions.md`](skills/instructions.md) file acts as the collection's routing guide.

It helps AI agents:

- Identify which specialist skill owns the requested deliverable.
- Select the smallest relevant set of skills for a task.
- Understand skill responsibilities, boundaries, and handoffs.
- Follow the selected skill's workflow and output requirements.
- Combine specialist skills when a task genuinely crosses domains.
- Verify results and communicate limitations honestly.

Individual skill files provide the detailed execution guidance. The routing instructions help determine when and how to use them.

## Design principles

OpenSkills skills are developed around a shared set of principles.

### Specificity over vague motivation

Replace broad directions such as "write excellent code" with actionable methods, decision criteria, examples, and checks.

### Judgment over rigid rules

Use strong defaults, but account for differences in project size, runtime, audience, risk, and constraints. A principle should not become an arbitrary rule that makes the work worse.

### Evidence over assumption

Do not invent technical capabilities, APIs, citations, test results, statistics, or completed actions. Distinguish verified information from inference and uncertainty.

### Proportionality over complexity

The depth of a process should match the task. A small utility should not inherit the operational burden of a distributed production system.

### Verification over appearance

A result is not complete merely because it looks convincing, compiles, or sounds authoritative. Apply the checks appropriate to the discipline and report what was actually verified.

### Independence with clear boundaries

Each skill should have a distinct responsibility, explain its limits, and identify when another specialist skill may be more appropriate.

## Getting started

OpenSkills uses Markdown so skill files can be read, reviewed, versioned, and adapted with ordinary developer tools.

1. Browse the available skills in this repository.
2. Choose the skill that best matches the task.
3. Open the skill file and follow the loading or import method supported by your AI assistant.
4. Give the assistant the task, relevant context, constraints, and expected deliverable.
5. Review the result and verify important claims or actions independently.

### Compatibility

Markdown is the source format, but AI products load skills differently. Some support dedicated skill directories or reusable instruction files; others allow a skill to be attached or included in the conversation. Follow the documentation for the AI tool you use. Do not assume that a skill automatically installs itself or that every platform supports the same features.

## User manual

The **[OpenSkills User Manual](how-to-use.md)** provides a more detailed guide to setting up and using the collection.

It covers:

- Importing OpenSkills into an AI assistant.
- Reading the central skill instructions.
- Understanding the skill architecture.
- Configuring skills for different AI environments.
- Selecting and activating relevant skills.
- Updating the collection.
- Troubleshooting common integration issues.

If you're integrating OpenSkills for the first time, read the manual before configuring your environment.

## Using a skill

A useful request gives the skill enough context to apply its methods. For example:

```text
Use the Principal Software Engineering & Systems Architecture skill.

Task: Review this application and implement the requested feature.

Context:
- Inspect the existing repository before making changes.
- Preserve current behavior and project conventions.
- Identify important constraints and failure cases.

Deliverable:
- A working implementation.
- Relevant tests and verification results.
- A concise summary of changes and any limitations.
```

Adapt the request to the skill and the actual task. A skill guides the work; it does not replace the need to provide relevant source material, grant tool permissions, or review consequential results.

## Creating a new skill

When proposing a new skill, first establish that it offers a distinct capability rather than duplicating an existing one.

A strong skill proposal should define:

- **Name:** a clear, specific professional identity.
- **Purpose:** the problem the skill is intended to solve.
- **Scope:** responsibilities, exclusions, and hand-off boundaries.
- **Method:** the decisions and workflows it teaches.
- **Standards:** relevant domain practices and technical references.
- **Failure handling:** likely mistakes, edge cases, and recovery approaches.
- **Verification:** realistic checks for the work it produces.
- **Maintenance:** how changing tools, standards, and versions will be reviewed.

Use `skill-creator.md` as the starting point for designing and evaluating new skills.

## Quality standards

A skill should be reviewed before it is added to the collection. At minimum, reviewers should ask:

- Does it define a real specialist capability with a clear scope?
- Does it contain domain-specific guidance rather than generic advice?
- Are its technical claims accurate and appropriately qualified?
- Are its workflows practical with the tools and permissions an assistant may actually have?
- Does it distinguish required practices from recommendations and context-dependent choices?
- Does it address realistic failure modes?
- Are its quality gates testable and proportionate?
- Does it overlap with an existing skill, and if so, is the boundary clear?
- Does it avoid fabricated verification, unsupported promises, and unnecessary complexity?

A skill should be improved or narrowed when it fails these checks. More words do not automatically make a better skill.

## Contributing

Contributions are welcome. You can help by proposing a skill, improving an existing one, reporting unclear or outdated guidance, or adding examples and tests that make a skill more useful.

### Before opening a contribution

1. Check whether an existing skill already covers the proposed capability.
2. Explain the problem the change solves.
3. Keep the skill's scope focused and its boundaries explicit.
4. Prefer actionable instructions over broad motivational language.
5. Verify technical claims against trustworthy, preferably primary, sources.
6. Avoid adding platform-specific instructions unless their scope and version are clear.
7. Do not claim that examples, commands, or tests were executed unless they were.

### Suggested pull request contents

- Summary of the change.
- Skill or section affected.
- Reason for the change.
- Sources or rationale for technical updates, where applicable.
- Important compatibility or scope considerations.
- Validation performed and any checks not performed.

Be respectful in reviews. Focus feedback on clarity, correctness, usefulness, and maintainability.

## Roadmap

OpenSkills is intended to grow through focused, reviewed additions rather than a large collection of overlapping prompt files.

Potential future areas include:

- **AI and machine learning:** LLM engineering, dataset engineering, training, evaluation, inference, RAG, and multimodal systems.
- **Agent systems:** AI agent engineering, tool integration, MCP, and orchestration.
- **Infrastructure:** Cloud and edge engineering, DevOps, distributed systems, observability, and reliability.
- **Security and quality:** application security, testing, performance, and release engineering.
- **Research and data:** technical research, scientific methodology, analytics, and data engineering.
- **Product and developer experience:** product strategy, API design, SDKs, and technical documentation.

These are areas of interest, not promises of delivery or statements that the corresponding skills already exist.

## License

OpenSkills is licensed under the **Apache License 2.0**. You may use, modify, and distribute the project under the terms of this license.

See the [LICENSE](LICENSE) file for the full license text.

---

<p align="center">
  <strong>OpenSkills</strong><br />
  <sub>Better instructions. Clearer methods. Higher standards.</sub>
</p>
