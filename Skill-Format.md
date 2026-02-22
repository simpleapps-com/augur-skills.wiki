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

| Field | Purpose |
|-------|---------|
| `argument-hint` | Hint shown during autocomplete for expected arguments |
| `disable-model-invocation` | `true` to prevent Claude from auto-loading this skill |
| `user-invocable` | `false` to hide from the `/` menu |
| `allowed-tools` | Tools Claude MAY use without permission when skill is active |
| `model` | Model to use when this skill is active |
| `context` | `fork` to run in a forked subagent context |
| `agent` | Subagent type to use when `context: fork` is set |
| `hooks` | Hooks scoped to this skill's lifecycle |

## Content

Everything after the frontmatter is the skill's instructions in markdown. This is what Claude reads when the skill is activated.

The main SKILL.md SHOULD stay under 5K tokens. Move detailed reference content into separate `.md` files in the same directory — they load only when actively needed.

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

## File Location

Skills MUST live at: `plugins/<plugin-name>/skills/<skill-name>/SKILL.md`

Additional reference files MAY be placed alongside SKILL.md in the same directory.
