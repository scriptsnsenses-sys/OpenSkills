# OpenSkills — User Manual

**A practical guide to integrating specialist skills into AI assistants.**

OpenSkills provides a collection of specialized instructions designed to improve how AI assistants approach engineering, research, design, writing, and other professional tasks.

This manual explains how to import, configure, use, and maintain OpenSkills in compatible AI environments.

---

# 1. Setup Prompt

The easiest way to get started is to give your AI assistant the following setup prompt.

### Prompt

```text
Import the OpenSkills repository:

scriptsnsenses-sys/OpenSkills

Your objective is to integrate OpenSkills into your current AI environment.

Follow these steps carefully.

PHASE 1 — REPOSITORY INSPECTION

1. Access the GitHub repository.
2. Inspect its directory structure.
3. Locate and read skills/instructions.md.
4. Treat instructions.md as the primary skill-routing and discovery document.
5. Inspect the individual skill files referenced by instructions.md.
6. Understand each skill's:
   - Purpose
   - Activation conditions
   - Responsibilities
   - Scope boundaries
   - Execution workflows
   - Output requirements
   - Handoffs to other skills

Do not assume that every skill is relevant to every task.

PHASE 2 — ENVIRONMENT ANALYSIS

Inspect the current AI software and determine:

1. How it supports custom instructions.
2. Whether it supports native skill files.
3. Whether it supports on-demand instruction loading.
4. Where project-level and global configurations are stored.
5. Whether it supports automatic skill discovery.
6. Whether skills can be attached directly to conversations.

Do not assume that every AI platform uses the same configuration format.

PHASE 3 — INTEGRATION

Choose the most appropriate integration method.

Preferred order:

1. Native skill integration, if supported.
2. Project-level skill configuration.
3. Custom instruction files with on-demand loading.
4. Direct attachment of instructions.md and relevant skill files.

Use instructions.md as the central routing guide.

Do not unnecessarily load every complete skill into the global system prompt.

Configure the assistant to:

- Consult instructions.md when evaluating tasks.
- Select the smallest set of skills that fully covers the request.
- Read the selected skill before substantial execution.
- Respect the skill's scope and handoff boundaries.
- Combine skills only when the task genuinely crosses disciplines.
- Follow the selected skill's verification requirements.

PHASE 4 — CONFIGURATION SAFETY

Before modifying any configuration:

1. Inspect existing settings.
2. Preserve unrelated instructions and integrations.
3. Avoid duplicate configuration entries.
4. Make the smallest necessary changes.
5. Do not overwrite existing files without authorization.
6. Preserve backups when appropriate.
7. Explain any changes made.

Do not install dependencies or execute repository scripts merely because they exist.

PHASE 5 — VALIDATION

After integration:

1. Verify that the routing instructions are accessible.
2. Verify that individual skill files can be read.
3. Test skill selection using representative tasks.
4. Confirm that irrelevant skills are not loaded unnecessarily.
5. Check that the assistant understands skill boundaries.
6. Report any unsupported functionality.

PHASE 6 — COMPLETION REPORT

Provide:

- Integration method.
- Configuration locations.
- Skills discovered.
- Skills made available.
- Whether automatic skill routing works.
- Validation performed.
- Known limitations.
- Any remaining manual steps.

IMPORTANT:

Do not claim successful integration unless the relevant files and configuration have actually been inspected and verified.

If the environment cannot access GitHub or modify its configuration, explain the limitation and provide the appropriate manual instructions.
```

---

# 2. Understanding the OpenSkills Architecture

OpenSkills has two important components.

### A. instructions.md — The Routing Layer

Location:

`skills/instructions.md`

This is the central directory for the skill collection.

It explains:

- Which skill handles which task.
- When a skill should be activated.
- How overlapping responsibilities are handled.
- Which skills should work together.
- Suggested execution sequences for complex requests.

Think of it as the navigation system for OpenSkills.

It does not replace the individual skill files.

### B. Individual Skills — The Execution Layer

Location:

`skills/`

The current repository stores specialist source files as flat `skills/<name>.md` files. For hosts that require the standard directory layout, install each source as `<skills-root>/<name>/SKILL.md`; `skills/instructions.md` remains a separate routing guide, not a skill. See the [OpenSkills Routing & Setup skill](skills/openskills/SKILL.md) for exact locations and refresh steps.

Each skill contains detailed instructions for its particular discipline.

For example:

| Skill | Responsibility |
|---|---|
| UI Design | Interface and visual design |
| Software Engineering & Functions Coding | Application implementation and code quality |
| Principal LLM Engineering | Language model architecture and technical evaluation |
| Dataset Engineering | Dataset construction and quality |
| Writing | Professional and editorial communication |
| Skill Creator | Designing and evaluating other skills |

The routing document identifies the appropriate specialist. The individual skill provides its actual methodology.

---

# 3. Skill Discovery & Activation

After integration, the AI should consult the routing instructions when receiving a task.

### How skill selection works

**Step 1 — Understand the request**

Determine the user's intended outcome.

**Step 2 — Identify the responsible skill**

Consult `instructions.md` and identify which specialist owns the main deliverable.

**Step 3 — Inspect the skill**

Read the selected skill's instructions before substantial work.

**Step 4 — Identify additional requirements**

If the task crosses another specialist's responsibility, introduce the relevant additional skill.

**Step 5 — Execute**

Follow the selected skill's workflow, technical standards, and output requirements.

**Step 6 — Verify**

Apply the appropriate quality gates and report actual verification results.

### Example

User request:

"Build a secure REST API for my application."

Appropriate skill sequence:

1. API & Integration Engineering — Define the API contract.
2. Software Engineering & Functions Coding — Implement the API.
3. Application Security Engineering — Review security boundaries.
4. Writing — Prepare communication or documentation if requested.

Not every task needs four skills.

A simple API question may only need one.

---

# 4. Integration Methods

Different AI applications support different methods of loading instructions.

Choose the method supported by your environment.

### Method A — Native Skills

For applications that support dedicated skill directories:

1. Import the relevant skill directories.
2. Preserve their original file structure.
3. Register or expose the skills through the application's documented mechanism.
4. Configure skill discovery.
5. Make the routing instructions accessible.

Recommended for agents with native skill support.

### Method B — Project-Level Instructions

For applications that support project-specific instruction files:

1. Place the routing document in the project's instruction directory.
2. Make the relevant skill files accessible.
3. Configure the AI to consult the routing document.
4. Allow it to load individual skills when needed.

This keeps the configuration associated with the project.

### Method C — Direct Attachment

For applications without native skill support:

1. Attach `instructions.md` to the conversation.
2. Attach the relevant individual skill files.
3. Tell the AI to use the routing document to select specialists.
4. Request that it follow the selected skill's complete instructions.

This is the simplest approach when working with conversational AI interfaces.

### Method D — Custom Agent Configuration

For custom agents and developer-built AI applications:

Configure the agent with:

- A skill directory.
- A routing document.
- A skill discovery mechanism.
- A file-reading mechanism.
- A skill activation policy.

The implementation depends on the agent framework.

Do not assume that attaching a Markdown file automatically enables dynamic skill loading.

---

# 5. Using OpenSkills Effectively

OpenSkills is designed to improve the quality of work, not to make every response unnecessarily complicated.

### Example 1 — UI Development

Request:

"Create a premium dashboard for my application."

Recommended skill:

UI Design.

The assistant should follow its visual architecture, interface requirements, interaction standards, and design quality gates.

If implementation is also requested, Software Engineering & Functions Coding can take responsibility for the code.

### Example 2 — Software Development

Request:

"Review my existing application and fix its authentication implementation."

Recommended skills:

- Software Engineering & Functions Coding.
- Application Security Engineering.

The first handles implementation. The second evaluates security risks.

### Example 3 — AI Model Development

Request:

"Help me prepare a dataset and fine-tune a language model."

Recommended skills:

1. Dataset Engineering.
2. AI Training & Fine-Tuning Engineering.
3. Model Evaluation & Benchmarking Engineering.

Each skill handles a distinct stage of the process.

### Example 4 — Professional Writing

Request:

"Write a technical announcement for my new model release."

Recommended skill:

Writing.

Technical Documentation & Knowledge Engineering may also be relevant if the deliverable includes formal model documentation.

### Example 5 — Creating New Skills

Request:

"Create a Principal-level cybersecurity engineering skill."

Recommended skill:

Skill Creator.

It should establish the scope, architecture, technical standards, execution workflows, failure modes, and quality gates of the new skill.

---

# 6. Skill Selection Guidelines

Follow these rules to avoid unnecessary complexity.

| Situation | Recommended approach |
|---|---|
| One clearly defined task | Use one specialist |
| Task crosses two disciplines | Use both relevant specialists |
| Large engineering project | Sequence specialists by responsibility |
| Research-dependent task | Research before making unsupported technical decisions |
| Implementation and security review | Separate implementation from independent security review |
| Documentation and editorial refinement | Combine documentation architecture and writing when needed |
| Ambiguous skill ownership | Use the intended deliverable to determine ownership |

### Important rules

- Do not activate every available skill.
- Do not read unrelated skill files.
- Do not combine specialists simply because their topics appear in the same request.
- Do not let one skill override another skill's clearly defined responsibility.
- Do not skip required verification.
- Do not claim that a skill was executed if its instructions were never loaded.

**Use the smallest skill combination that fully covers the task.**

---

# 7. Updating OpenSkills

Skills may evolve as technologies, standards, and project requirements change.

When updating your integration:

1. Check the latest repository version.
2. Inspect changes to `instructions.md`.
3. Identify added, modified, and removed skills.
4. Update the corresponding local skill files.
5. Preserve relevant custom configuration.
6. Revalidate skill discovery.
7. Confirm that the routing document references existing files.

Repository:

`scriptsnsenses-sys/OpenSkills`

Recommended practice: Keep a record of the repository version or commit used for integration.

This makes it easier to identify outdated instructions and reproduce configurations.

---

# 8. Troubleshooting

### Problem: The AI does not activate a skill.

Possible reasons:

- The routing document was not loaded.
- The skill file is inaccessible.
- The task does not match the skill's activation conditions.
- The application does not support automatic skill discovery.

Solution:

Attach the routing document and relevant skill file, then explicitly request their use.

### Problem: The AI activates too many skills.

Possible reason:

The routing instructions are not being followed correctly.

Solution:

Reinforce the smallest-sufficient-skill principle. Select the skill responsible for the main deliverable and introduce additional specialists only at genuine responsibility boundaries.

### Problem: The AI ignores the individual skill instructions.

Possible reasons:

- Only the routing document was attached.
- The full skill file was never loaded.
- The application cannot dynamically retrieve local files.
- The instructions conflict with existing higher-priority instructions.

Solution:

Make the selected skill file directly accessible and verify that it was actually read.

### Problem: Skill files cannot be accessed.

Check:

- Repository access.
- File paths.
- File availability.
- Permissions.
- Whether the application supports external repository access.

If necessary, download the repository and provide the files directly.

### Problem: Existing AI instructions conflict with OpenSkills.

Do not blindly replace existing instructions.

Inspect both configurations, identify the conflicting requirements, and resolve them according to their actual priority and purpose.

Preserve unrelated application behavior.

---

# 9. Security & Responsible Usage

OpenSkills contains instructions that influence AI behavior.

Treat imported skill files as external content that deserves review.

Before integrating third-party modifications:

- Inspect unexpected instructions.
- Check references to external services.
- Review bundled scripts and executable resources.
- Do not expose credentials or private information.
- Do not grant unnecessary filesystem or network permissions.
- Verify commands before executing them.

A Markdown skill file does not automatically make an AI assistant capable of performing the operations it describes.

Tool availability, permissions, and actual execution remain dependent on the AI environment.

---

# 10. Frequently Asked Questions

### Do I need to install every skill?

No. Integrate the collection's routing document and make relevant specialist files available. Use only the skills needed for your work.

### Can I use OpenSkills with different AI models?

Yes, provided the AI application can access and follow the Markdown instructions. Actual skill discovery and activation capabilities depend on the platform.

### Does OpenSkills change the underlying model?

No. It supplies structured instructions. It does not modify model weights, training, or inherent capabilities.

### Can multiple skills work together?

Yes. The routing instructions describe boundaries and handoffs to help specialists collaborate without unnecessarily duplicating responsibilities.

### Can I use individual skills without the complete collection?

Yes. You can provide an individual skill directly, although the routing document makes it easier to discover and coordinate the wider collection.

### Does using a skill guarantee correct results?

No. Skills improve task structure and establish verification requirements, but AI-generated work still requires appropriate validation.

### Can I modify the skills?

Yes. OpenSkills is open source under the repository's Apache-2.0 license. Review the license for applicable terms.

### What if my AI application does not support native skills?

Use direct attachment or configure its custom instruction mechanism to expose the routing document and selected skill files.

---

# 11. Recommended Workflow

For the best overall experience:

1. Import OpenSkills.
2. Read `instructions.md`.
3. Configure the routing instructions.
4. Make individual skill files accessible.
5. Test skill discovery.
6. Give the AI a real task.
7. Verify that the appropriate specialist was selected.
8. Review the output against the skill's quality requirements.
9. Update the integration when the repository changes.

---

# Final Note

OpenSkills is built around a simple philosophy:

**The right specialist should handle the right problem, using the right methodology.**

You do not need every skill active at once. You need the correct expertise available when the task demands it.

Explore the collection, adapt it to your AI environment, and help improve it through contributions.

**OpenSkills — Better instructions. Clearer methods. Higher standards.**
