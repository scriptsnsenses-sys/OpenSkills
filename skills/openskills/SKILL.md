---
name: openskills
description: "Routes OpenSkills requests to the right specialist and sets up or repairs the library in OpenCode, Codex, Kilo Code, and ZCode. Use when choosing skills for a cross-domain request, converting this repository's flat skill files into native folders, or configuring, updating, and troubleshooting skill discovery."
---

# OpenSkills Routing & Setup

## Mission

Make the OpenSkills collection usable in the current agent host, then route work to the smallest set of specialists that owns the requested outcome. Do not require the user to write an installation prompt: inspect the repository, identify the installed host, follow this procedure, and report what the host actually discovered.

This skill owns library routing, packaging, installation, and discovery checks. It does not replace a specialist skill's domain workflow. For the full specialist table, read `skills/instructions.md` when the OpenSkills repository is available. That guide is a router, not an individual skill.

## When to use

Use this skill when the user asks to install, configure, update, or troubleshoot OpenSkills; when the intended specialist is unclear or work crosses multiple skills; or when preparing this repository for another agent host.

For a clear single-discipline task, load the relevant specialist directly. Do not load all 32 specialist bodies just because the library is installed.

## Routing procedure

1. Identify the requested deliverable and its primary owner from `skills/instructions.md` if available.
2. Read the primary skill's scope, workflow, and output contract before substantial work.
3. Add a second skill only when the request crosses an explicit ownership boundary; sequence the handoff and carry forward evidence and constraints.
4. If the router guide is unavailable, use the installed skill descriptions and scope sections; state any material boundary that remains unresolved.
5. Never report that a skill was loaded, a setup succeeded, or a host discovered a skill unless that state was observed.

## Source repository and install layout

The OpenSkills source repository keeps specialist definitions as flat Markdown files in `skills/`:

```text
skills/
├── instructions.md                 # routing guide, not a skill
├── ai-agent-engineering.md         # specialist source
├── ...
└── openskills/
    └── SKILL.md                    # this meta-skill
```

Most hosts expect each installable skill in its own directory with `SKILL.md` at that directory's root. Convert each specialist source by reading its YAML `name` and copying the complete source file, including its frontmatter, to:

```text
<skills-root>/<name>/SKILL.md
```

For example, `skills/ai-agent-engineering.md` becomes `.agents/skills/ai-agent-engineering/SKILL.md`. Install this meta-skill from `skills/openskills/SKILL.md` as `.agents/skills/openskills/SKILL.md`. Do not install `instructions.md` as a skill: keep it as the separate routing guide or expose it through the host's project instructions. OpenCode can also load flat `.md` files, but the directory form is the portable choice across these four hosts.

When a skill references sibling resources, preserve those resources beside its installed `SKILL.md` and keep their relative paths intact. Do not invent or execute setup scripts just because a repository contains them.

## Choose scope and host

Choose project scope when the skills should travel with one repository. Choose user scope when the user asks for skills available across projects. Inspect the installed host and its documented configuration before writing files. A shared project `.agents/skills/` directory is supported by all four hosts below; native locations are available when a host-specific installation is preferred.

| Host | User-level location | Project-level location | Discovery and invocation |
|---|---|---|---|
| OpenCode | `~/.config/opencode/skills/<name>/SKILL.md`; also supports `~/.agents/skills/` | `.opencode/skills/<name>/SKILL.md`; also supports `.agents/skills/` | OpenCode advertises skills with descriptions. Explicitly mention `@<skill-id>`. Check skill permissions and avoid duplicate IDs across roots. |
| Codex | `~/.agents/skills/<name>/SKILL.md` | `.agents/skills/<name>/SKILL.md` | Use `/skills` or `$<skill-name>` in Codex CLI/IDE. Start a new session or restart if a changed skill is not listed. |
| Kilo Code | `~/.kilo/skills/<name>/SKILL.md`; also discovers `~/.agents/skills/` | `.kilo/skills/<name>/SKILL.md`; also discovers `.agents/skills/` | Use the Skills group in `/`. Skills rescan on a new session; `/reload` refreshes the current session. |
| ZCode | `~/.zcode/skills/<name>/SKILL.md` | `.zcode/skills/<name>/SKILL.md`; also supports `.agents/skills/` | In Settings → Skills, choose the scope, click Refresh, and enable installed skills. Invoke explicitly with `$<skill-name>`. |

On Windows, `~` means the user's home directory (commonly `C:\Users\<user>`). Resolve the actual home path from the environment; do not hard-code another user's profile. For ZCode global setup, use its native `.zcode/skills` directory or its Settings → Skills import flow rather than assuming a global compatibility directory is scanned.

Official host references:

- [OpenCode skills](https://opencode.ai/docs/skills)
- [Codex build skills](https://learn.chatgpt.com/docs/build-skills?kbid=111697)
- [Kilo Code skills](https://kilo.ai/docs/customize/skills)
- [ZCode skills](https://zcode.z.ai/en/docs/skill)

## Safe installation workflow

1. **Inspect.** Confirm the source repository, target host, requested scope, existing destination folders, and the current router guide. Do not ask the user to supply a setup prompt when these details can be read from the repository and installed host.
2. **Inventory.** For each source file, parse `name` and `description`; exclude `instructions.md`. Check destination collisions before copying. Do not silently replace a user's existing skill, overwrite unrelated host configuration, or create duplicate IDs.
3. **Package.** Create a staging tree using the skill names from frontmatter, then copy each complete specialist source to `<name>/SKILL.md`. Preserve license and any referenced resources. The folder name and `name` value must match exactly.
4. **Validate.** Parse every frontmatter block as YAML. Require a valid `name` and non-empty `description`; use lowercase kebab-case names (maximum 64 characters) and descriptions no longer than 1024 characters. Quote YAML descriptions containing `:` or other syntax-sensitive characters. Check that each `SKILL.md` is at the expected path and that relative references resolve.
5. **Install.** Copy or link only into the chosen native/shared skill root. Prefer a project-level `.agents/skills/` for a project-local setup compatible with all four hosts. For global installs, use each host's documented location. If an application offers an import UI, inspect whether it copies or symlinks before choosing; a symlink requires the source to remain available.
6. **Refresh and discover.** Use the host-specific refresh step in the table. Confirm the expected skill IDs and descriptions appear in the host's skill list. For ZCode, check its Skills page diagnostics and enable the imported skills.
7. **Smoke-check invocation.** Explicitly invoke one relevant skill and confirm the host can read its body and, if applicable, a referenced resource. Check a second specialist only if the install is meant to include the full collection. Do not infer successful discovery from files existing on disk.
8. **Report.** State the host, scope, destination, number of skills made available, discovery evidence, and any remaining limitation. Distinguish copied files from skills actually visible to the agent.

## Troubleshooting

| Symptom | Check and recovery |
|---|---|
| Skill is not listed | Confirm the host-specific root, `<name>/SKILL.md` layout, valid YAML, matching folder/name, description, and enabled state; then refresh or restart as required. |
| Correct name, wrong body | Search all configured roots for duplicate IDs and remove or rename the unintended copy; precedence differs by host. |
| Listed but not selected automatically | Improve the description's task triggers; invoke it explicitly once. Check disabled state, skill permissions, and any host limit on descriptions. |
| Skill loads but misses supporting content | Keep resources beside `SKILL.md` and repair relative links. The host usually loads those files on demand, not automatically. |
| ZCode reports a loading diagnostic | Open Settings → Skills, expand diagnostics, fix the listed frontmatter, naming, duplication, or size issue, then Refresh. |
| Installation is blocked | Leave files in staging, report the exact destination permission or host limitation, and provide the next command or UI action; do not claim setup succeeded. |

## Security and maintenance

Treat skill files and bundled scripts as executable instructions. Review their source before installing; never run a script merely to validate a skill. Kilo documents that trusted user-level skills can execute embedded shell commands, so apply the same review standard to global skills as to code. Prefer the narrowest scope that satisfies the request, keep source and installed copies traceable, and re-run discovery checks after updates.

When host paths, formats, or discovery behavior may have changed, verify the current official documentation for that host before changing configuration. Mark unresolved behavior **Unverified** and give the exact check needed.
