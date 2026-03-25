# Skill Format (SKILL.md)

How to write a skill. Every skill is a `SKILL.md` file with YAML frontmatter followed by markdown instructions.

## Required Frontmatter

```yaml
---
name: my-skill
description: Brief description of what the skill does and when to use it
---
```

| Field | Rules |
|-------|-------|
| `name` | MUST be kebab-case, lowercase letters/numbers/hyphens, max 64 chars. Falls back to directory name if omitted. |
| `description` | MUST be human-readable. Claude uses this to decide when to apply the skill. Falls back to first paragraph if omitted. |

## Optional Frontmatter

These are Claude Code platform features available to any skill. Fields marked with * are actively used in this repo's skills.

| Field | Purpose | When to Use |
|-------|---------|-------------|
| `argument-hint` | Hint shown during autocomplete for expected arguments | Skills that take input (e.g., a PR number) |
| `disable-model-invocation` | `true` to prevent Claude from auto-loading this skill | Skills that SHOULD only run when explicitly invoked via `/skill-name` |
| `user-invocable` | `false` to hide from the `/` menu | Reference skills loaded by other skills, not meant for direct user invocation |
| `allowed-tools` * | Tools Claude MAY use without permission when skill is active | Skills that need Bash, Read, etc. without prompting each time |
| `model` | Model to use when this skill is active | Skills optimized for a specific model (e.g., haiku for fast tasks) |
| `context` | `fork` to run in a forked subagent context | Skills that do isolated work and shouldn't pollute the main conversation |
| `agent` | Subagent type to use when `context: fork` is set | Paired with `context: fork` to specify the agent type |
| `effort` | Effort level override: `low`, `medium`, `high`, `max` (Opus 4.6 only for `max`) | Skills where reasoning depth matters (e.g., `high` for research, `low` for triage) |
| `hooks` | Hooks scoped to this skill's lifecycle | Skills that need pre/post processing (e.g., validation before commit) |

**Note:** `allowed-tools` is an allowlist only — there is no `disallowed-tools` for skills. To deny tools, use `permissions.deny` in `settings.json`. Agents (`.claude/agents/*.md`) do support `disallowedTools`.

## Content

Everything after the frontmatter is the skill's instructions in markdown. This is what Claude reads when the skill is activated.

The main SKILL.md SHOULD stay under 5K tokens (~15KB). If a skill needs more context, move detailed reference content into separate `.md` files in the same directory. These load only when the skill explicitly references them, keeping the initial context lean.

### Special syntax

- **`${CLAUDE_SKILL_DIR}`** — resolves to the skill's directory at runtime. Use it to reference sibling files without hardcoding paths.
- **`` !`command` ``** — dynamic context injection. Runs a shell command before the skill content is sent to Claude; the output replaces the placeholder.
- **`ultrathink`** — include this word anywhere in skill content to enable extended thinking.

## Version Tracking

Version is tracked at the **plugin level** (`plugin.json`), NOT in individual SKILL.md files. See [[Versioning#source-of-truth]].

## Example

```markdown
---
name: code-review
description: Review code changes for quality and best practices
allowed-tools: ["Bash", "Read", "Grep", "Glob"]
---

# Code Review

Review the staged changes for:
- Code quality issues
- Security vulnerabilities
- Missing test coverage
```

## Reference Skills

A reference skill is a non-user-invocable skill that other skills and commands load for shared guardrails or conventions. Set `user-invocable: false` to hide it from the `/` menu — it only activates when another skill calls `Skill("name")`.

Example: `git-safety` is a reference skill that enforces "MUST NOT commit without user approval." Commands like `/curate-wiki` and `/implement` load it via `Skill("git-safety")`, ensuring the rule is consistent across all workflows without duplicating it in every command.

Use reference skills when a behavioral rule MUST apply across multiple skills or commands. One source of truth, loaded on demand. See [[Plugin-Structure#optional-directories]] for where skills live in the plugin layout.

### Rules + Skills: Two-Layer Pattern

For critical guardrails, use both layers: a **rule** (always loaded) that triggers a **skill** (full context on demand). The rule in `rules/` is a lightweight pointer — always in context, enforces the baseline. The skill in `skills/` provides detailed behavioral guidance when invoked.

Current rule+skill pairs:

| Rule | Skill it invokes | What it enforces |
|------|-----------------|-----------------|
| `git-safety` | `git-safety` | No commits, pushes, or PRs without user approval |
| `bash-simplicity` | `bash-simplicity` | One command per call, use dedicated tools, avoid denied commands |
| `wiki-over-memory` | `wiki` | Shared knowledge goes to wiki/skills, not memory |
| `work-habits` | `work-habits` | Scope, error overlays, use dedicated tools |
| `workflow` | `workflow` | Development lifecycle sequence, session knowledge capture |

See [[Plugin-Structure#why-this-structure]] for where rules fit in the plugin layout.

## File Location

Skills MUST live at: `plugins/<plugin-name>/skills/<skill-name>/SKILL.md` (see [[Plugin-Structure#directory-layout]]). Files in `commands/` are functionally identical — the platform treats skills and commands equivalently (see [[Plugin-Structure#why-this-structure]]).

Skills are namespaced as `plugin-name:skill-name` (see [[Architecture#conventions]]). Additional reference files MAY be placed alongside SKILL.md in the same directory.
