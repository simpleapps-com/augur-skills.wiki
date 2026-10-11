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
| `name` | MUST be kebab-case, lowercase letters/numbers/hyphens, max 64 chars, no leading, trailing, or consecutive hyphens, and SHOULD match the directory name ([Agent Skills spec](https://agentskills.io/specification)). Claude Code falls back to the directory name if omitted. |
| `description` | MUST be human-readable. Claude uses this to decide when to apply the skill. Falls back to first paragraph if omitted. Keep under ~200 chars where possible (see [[#description-and-listing-budget]]). |

## Optional Frontmatter

These are Claude Code platform features available to any skill. Fields marked with * are actively used in this repo's skills.

| Field | Purpose | When to Use |
|-------|---------|-------------|
| `when_to_use` | Additional trigger phrases or example requests, appended to `description` in the listing | Skills where the description alone doesn't cover all the ways users phrase the request |
| `argument-hint` | Hint shown during autocomplete for expected arguments | Skills that take input (e.g., a PR number) |
| `arguments` | Named positional arguments for `$name` substitution | Skills with multiple positional inputs (e.g., `arguments: [issue, branch]`) |
| `paths` | Glob patterns that limit when the skill is auto-activated | Skills only relevant in certain file types (e.g., `paths: ["**/*.tsx"]`) |
| `disable-model-invocation` | `true` to prevent Claude from auto-loading this skill | Skills that SHOULD only run when explicitly invoked via `/skill-name`. Also removes the description from context, freeing budget |
| `user-invocable` | `false` to hide from the `/` menu | Reference skills loaded by other skills, not meant for direct user invocation |
| `allowed-tools` * | Tools Claude MAY use without permission when skill is active | Skills that need Bash, Read, etc. without prompting each time |
| `disallowed-tools` | Tools removed from Claude's pool while the skill is active | Autonomous skills that MUST never call a tool (e.g. `AskUserQuestion` in a background loop) |
| `model` | Model to use when this skill is active | Skills optimized for a specific model (e.g., haiku for fast tasks) |
| `context` | `fork` to run in a forked subagent context | Skills that do isolated work and shouldn't pollute the main conversation |
| `agent` | Subagent type to use when `context: fork` is set | Paired with `context: fork` to specify the agent type |
| `background` | With `context: fork`, `false` waits for the result in the invoking turn | Forked skills whose output the current turn needs. Default `true` (runs in background) |
| `effort` | Effort level override: `low`, `medium`, `high`, `xhigh`, `max` | Skills where reasoning depth matters (e.g., `high` for research, `low` for triage). Levels available depend on model |
| `shell` | `bash` (default) or `powershell` for `` !`command` `` execution | Cross-platform skills running on Windows |
| `hooks` | Hooks scoped to this skill's lifecycle | Skills that need pre/post processing (e.g., validation before commit) |
| `metadata` | Free-form string map (Agent Skills spec) | Client-specific data (e.g., `author`). Not for version; see [[#version-tracking]] |
| `license` | License name or bundled license file (Agent Skills spec) | Skills distributed outside the org |
| `compatibility` | Environment requirements, ≤500 chars (Agent Skills spec) | Skills needing specific tools, network, or product |

`name`, `description`, `license`, `compatibility`, `metadata`, and `allowed-tools` come from the open [Agent Skills spec](https://agentskills.io/specification), which other agents also read; the rest are Claude Code extensions. The spec caps `description` at 1,024 chars, below Claude Code's 1,536-char listing cap. Commands (`commands/*.md`) do not support `name` or `paths`.

**Note:** `allowed-tools` and `disallowed-tools` are both turn-scoped. The grant or restriction clears when the user sends the next message, even though the skill body [stays in context](#skill-content-lifecycle). For durable rules use `permissions.allow` / `permissions.deny` in `settings.json`. Neither field can remove `EndConversation` while any other tool remains.

## Content

Everything after the frontmatter is the skill's instructions in markdown. This is what Claude reads when the skill is activated.

**SKILL.md SHOULD stay under 500 lines** (per [Anthropic's authoring guidance](https://code.claude.com/docs/en/skills#add-supporting-files)). If a skill needs more context, move detailed reference content into separate `.md` files in the same directory and reference them from SKILL.md. These load only when Claude explicitly reads them, keeping the initial context lean.

Once a skill is invoked, its rendered content enters the conversation and **stays in context for the rest of the session**. Claude Code does not re-read the file on later turns. Every line is a recurring token cost. State what to do, not how or why; apply the same brevity test you would for CLAUDE.md.

### Special syntax

- **`${CLAUDE_SKILL_DIR}`**: resolves to the skill's directory at runtime. Use it to reference sibling files without hardcoding paths.
- **`${CLAUDE_SESSION_ID}`**: the current session ID. Useful for logging or session-scoped files.
- **`${CLAUDE_EFFORT}`**: current effort level (`low`/`medium`/`high`/`xhigh`/`max`). Use to adapt skill content to active effort.
- **`$ARGUMENTS`**, **`$ARGUMENTS[N]`**, **`$N`**: positional argument substitution. `$0`, `$1` etc. for individual args; `$ARGUMENTS` for the full string.
- **`$name`**: named argument from the `arguments` frontmatter list.
- **`${CLAUDE_PROJECT_DIR}`**: project root. **`${CLAUDE_PLUGIN_ROOT}`** / **`${CLAUDE_PLUGIN_DATA}`**: plugin install dir and persistent data dir (plugin skills only). **`${user_config.KEY}`**: a non-sensitive plugin option. These are substituted into the body; they are NOT set in the Bash tool's environment.
- **`` !`command` ``**: dynamic context injection. Runs a shell command before the skill content is sent to Claude; the output replaces the placeholder. Use `` ```! `` fenced blocks for multi-line commands. Disable repo-wide via `"disableSkillShellExecution": true` in settings.
- **`ultrathink`**: include this word anywhere in skill content to request deeper reasoning for that turn. Claude Code adds an in-context instruction; the effort level sent to the API is unchanged. `think` / `think hard` / `think more` are NOT keywords and are passed through as ordinary text.

## Authoring Conventions

Style rules that improve trigger reliability and read like the rest of the marketplace. Aligned with Anthropic's [plugin-dev:skill-development](https://github.com/anthropics/claude-plugins) guidance.

### Description format

Write descriptions in **third-person trigger form**:

```yaml
description: This skill should be used when the user asks to "review a PR", "check staged diff", or before commit. Covers code quality, security, and test coverage.
```

| Pattern | Use this | Not this |
|---------|----------|----------|
| Voice | `This skill should be used when…` | `Use this skill when…` / `Load when…` |
| Triggers | Quoted user phrases (`"create a hook"`, `"add a PreToolUse hook"`) | Vague topics (`"hook help"`, `"working with hooks"`) |
| First sentence | The use case + trigger phrases | The skill's mechanics |

Each description is capped at ~1,536 chars, AND all descriptions together share a context-scaled listing budget (~1% of the window). Either limit can cut yours short (see [[#description-and-listing-budget]]). Anything past the first sentence MAY be dropped, so front-load the trigger keywords.

### Body writing style

Write the SKILL.md body in **imperative/infinitive form**, not second-person. The skill is instructions for another Claude instance to follow, not advice to a human reader.

| Use | Don't use |
|-----|-----------|
| `Parse the frontmatter with sed.` | `You should parse the frontmatter…` |
| `Validate input before processing.` | `You need to validate the input…` |
| `To rotate a PDF, run scripts/rotate.py.` | `If you want to rotate a PDF, you can…` |
| `Refuse to operate without a Deployment page.` | `Claude should refuse to operate…` |

Imperative form is denser, removes ambiguity about who acts, and matches how procedure manuals (the analogy in Anthropic's guidance) are written.

### Word targets

Anthropic's authoring guidance (stricter than the 500-line ceiling):

| Target | Word count | Notes |
|--------|------------|-------|
| Ideal SKILL.md body | **1,500–2,000 words** | Sweet spot for a triggered skill |
| Maximum SKILL.md body | **~3,000 words** | Beyond this, move detail to references |
| Hard cap | **5,000 words** | Above this, the skill is doing too much |
| Reference file | **2,000–5,000+ words** | Loaded only when SKILL.md points Claude to it |

Reference files >10k words SHOULD include grep patterns in SKILL.md so Claude can search rather than read whole.

## Skill Loading and Description Budgets

If you see "skill not loaded" messages or skills failing to trigger, the cause is almost always one of these budgets. Authoritative source: [Anthropic skills docs](https://code.claude.com/docs/en/skills#skill-descriptions-are-cut-short).

### Description and listing budget

Skill **names** are always loaded into context so Claude knows what's available. **Descriptions** share a budget that scales with the context window:

| Limit | Value | Notes |
|-------|-------|-------|
| Per-skill description cap | **1,536 characters** | Combined `description` + `when_to_use`. Truncated beyond this, regardless of total budget. Configurable via `skillListingMaxDescChars` |
| Total listing budget | **1% of the model's context window** | Raise with the `skillListingBudgetFraction` setting (e.g. `0.02` = 2%) |
| Override env var | `SLASH_COMMAND_TOOL_CHAR_BUDGET` | Sets a fixed character count instead of a fraction |

When the listing overflows, Claude Code drops descriptions **starting with the skills invoked least**, so frequently used skills keep their full text and a rarely used skill is the first to lose the keywords that would have triggered it. Symptom: a skill exists but Claude never auto-loads it.

### Mitigations

1. **Lead with the use case in `description`**: the first sentence MUST contain the trigger keywords. Truncation cuts from the end.
2. **Keep descriptions concise**: under ~200 chars where possible. Push detail into `when_to_use`, which is dropped first.
3. **Set low-priority skills to `"name-only"`** in `skillOverrides`. See [[#skill-overrides]].
4. **Hide non-trigger skills with `disable-model-invocation: true`**: removes the description from context entirely; user can still invoke via `/name`.
5. **Hide reference skills with `user-invocable: false`** combined with the above when only other skills load them via `Skill("name")`.
6. **Raise the budget**: `export SLASH_COMMAND_TOOL_CHAR_BUDGET=16000` (or higher) if you genuinely need many descriptions in context.

### Skill content lifecycle

Once invoked, a skill's content stays in conversation context for the rest of the session. **Auto-compaction** preserves invoked skills with a token budget:

- Each re-attached skill keeps its **first 5,000 tokens** after compaction
- Re-attached skills share a combined **25,000-token budget**, filled most-recent-first
- Older skills MAY be dropped entirely after compaction in long sessions

If a skill seems to "wear off," re-invoke it to restore the full content.

### Skill overrides

`skillOverrides` in `settings.json` controls visibility without editing SKILL.md (useful for shared/plugin skills you don't own). Press `Space` in the `/skills` menu to cycle states:

| Value | Listed to Claude | In `/` menu |
|-------|-----------------|-------------|
| `"on"` (default) | Name + description | Yes |
| `"name-only"` | Name only | Yes |
| `"user-invocable-only"` | Hidden | Yes |
| `"off"` | Hidden | Hidden |

```json
{
  "skillOverrides": {
    "legacy-context": "name-only",
    "rarely-used-skill": "off"
  }
}
```

Plugin skills are not affected by `skillOverrides`. Manage those through `/plugin`.

## Version Tracking

Version is tracked at the **plugin level** (`plugin.json`), NOT in individual SKILL.md files. See [[Versioning#source-of-truth]].

## Example

```markdown
---
name: code-review
description: This skill should be used when the user asks to "review a PR", "check staged diff", or before commit. Covers code quality, security, and test coverage.
allowed-tools: ["Bash", "Read"]
---

# Code Review

Review the staged changes for code quality, security vulnerabilities, and missing test coverage.

For deep architectural review, consult [architecture-checklist.md](architecture-checklist.md).
For language-specific patterns, consult [patterns/](patterns/).
```

The description uses third-person trigger form ("This skill should be used when…") with quoted user phrases, so Claude's auto-trigger matches more phrasings and survives the 1,536-char truncation. The body uses imperative form ("Review the staged changes…", not "You should review…"). Detailed reference material lives in sibling files that load only when Claude reads them, keeping the initial activation cost low. This is **progressive disclosure**: the SKILL.md is a navigation hub, not a manual.

## Reference Skills

A reference skill is a non-user-invocable skill that other skills and commands load for shared guardrails or conventions. Set `user-invocable: false` to hide it from the `/` menu. It only activates when another skill calls `Skill("name")`.

Example: `git-safety` is a reference skill that enforces "MUST NOT commit without user approval." Commands like `/wiki-curate` and `/implement` load it via `Skill("git-safety")`, ensuring the rule is consistent across all workflows without duplicating it in every command.

Use reference skills when a behavioral rule MUST apply across multiple skills or commands. One source of truth, loaded on demand. See [[Plugin-Structure#optional-directories]] for where skills live in the plugin layout.

### Rules + Skills: Two-Layer Pattern

For critical guardrails, use both layers: a **rule** (always loaded) that triggers a **skill** (full context on demand). The rule in `rules/` is a lightweight pointer that stays in context and enforces the baseline. The skill in `skills/` provides detailed behavioral guidance when invoked.

The economics are the point. A pointer rule costs tens of tokens on every prompt and its skill costs nothing until needed. A rule carrying the full guidance inline pays the whole cost on every prompt forever, including the overwhelming majority of prompts where it is irrelevant.

Rules that follow the pattern (each ends with `Load Skill("X")`):

| Rule | Skill it invokes | What it enforces |
|------|-----------------|-----------------|
| `bash-simplicity` | `bash-simplicity` | One command per call, dedicated tools over shell equivalents |
| `code-contracts` | `code-contracts` | Formal contracts on load-bearing code; drift is a defect |
| `git-safety` | `git-safety` | No commits, pushes, or PRs without user approval |
| `wiki-over-memory` | `wiki-conventions` | Shared knowledge goes to wiki/skills, not memory |
| `work-habits` | `work-habits` | Scope, project boundary (`clones/`), error overlays, verify before claiming done |
| `workflow` | `workflow` | Development lifecycle sequence, session knowledge capture |

Rules that carry their guidance inline, by decision:

| Rule | Why it stays inline |
|------|--------------------|
| `chrome-resilience` | The retry procedure is short enough that a skill hop would cost more than it saves |
| `subagent-briefing` | The briefing requirements MUST be in context at the moment delegation is decided. A rule that says "load a skill before delegating" gets skipped precisely when the agent is in a hurry |
| `tldr-last` | It governs the shape of every response, including the guarantee that a blocking question reaches the screen instead of dying in a thinking block. A skill hop at the end of every turn costs more than the rule does standing |
| `verify-before-asserting` | It governs every claim the agent makes, at the moment of making it. There is no `verify-before-asserting` skill to hop to, and loading one before each assertion would cost more than the rule does standing |

The pointer pattern is the default, not an absolute. A rule MAY keep its content inline when it is small and when the cost of an agent *not* loading the skill is higher than the standing token cost. Both of these clear that bar. A rule that grows past roughly this size SHOULD be reassessed.

Repo-only rules (`marketplace`, `plugin-structure`, `skill-format`, `skill-token-limit`, `versioning`) live in `.claude/rules/` without a plugin counterpart. They govern work on this repo itself and MUST NOT be shipped to projects. `pnpm validate` compares same-named files only, so their absence from the plugin is not drift.

See [[Plugin-Structure#why-this-structure]] for where rules fit in the plugin layout.

## File Location

Skills MUST live at: `plugins/<plugin-name>/skills/<skill-name>/SKILL.md` (see [[Plugin-Structure#directory-layout]]). Files in `commands/` are functionally identical; the platform treats skills and commands equivalently (see [[Plugin-Structure#why-this-structure]]).

A skill MUST NOT share a name with a command in the same plugin. Both resolve to `plugin:name`, and one shadows the other: `Skill("name")` then loads the wrong file. Reference skills that back a same-topic command take a suffix (`wiki-conventions` behind `/wiki`, `wip-conventions` behind `/wip`).

Skills are namespaced as `plugin-name:skill-name` (see [[Architecture#conventions]]). Additional reference files MAY be placed alongside SKILL.md in the same directory. The Agent Skills spec's conventional subdirectories are `scripts/` (executable code), `references/` (docs loaded on demand), and `assets/` (templates, data); keep references one level deep from SKILL.md.
