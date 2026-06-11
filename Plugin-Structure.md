# Plugin Structure

How to create a plugin. A plugin is a directory under `plugins/` that bundles related skills, commands, and agents.

## Why This Structure?

Each directory type serves a distinct purpose in how Claude Code loads and uses content:

- **`skills/`** — Loaded when Claude detects a matching task. The description in SKILL.md frontmatter drives skill selection. Skills also create `/slash-commands` — the platform now treats skills and commands equivalently.
- **`commands/`** — Also creates `/slash-commands`. Functionally identical to skills — both paths work. Skills are the recommended path for new work; existing commands keep working.
- **`agents/`** — Subagent definitions spawned via the Task tool for parallel or isolated work. *(Not yet active in any plugin.)*
- **`references/`** — Supporting content that skills load on demand. Keeps SKILL.md files lean while providing deep context when needed. The same pattern works inline: any `.md` file alongside SKILL.md (referenced from it) loads only when Claude reads it — see [[Skill-Format#content]] on progressive disclosure. *(`references/` directory documented for future use — not yet active in any plugin.)*
- **`hooks/`** — Event handlers that run automatically on triggers (e.g., pre-commit, post-tool-call). *(Documented for future use — not yet active in any plugin.)*
- **`rules/`** — Rule templates synced into project `repo/.claude/rules/` by `/project-init`. Rules are always loaded into context — they enforce baseline guardrails without depending on a skill being invoked. Each rule is a lightweight trigger that invokes a full skill. **Rules are plain markdown with NO YAML frontmatter** — because they load unconditionally, `description`/`globs` (the Cursor `.mdc` conditional-attach convention) have no effect here and are forbidden; `scripts/validate.mjs` enforces this. Current rules: `git-safety` (no commits without approval), `bash-simplicity` (one command per call, use dedicated tools), `wiki-over-memory` (shared knowledge goes to wiki/skills, not memory), `work-habits` (scope, error overlays, tools), `workflow` (development lifecycle sequence).

Separating these concerns means Claude loads only what's relevant to the current task, keeping context windows efficient.

## Directory Layout

Each plugin MUST have this structure:

```
plugins/<name>/
├── .claude-plugin/
│   └── plugin.json          # REQUIRED: name, description, version
├── skills/                   # At least one of: skills/, agents/, commands/
│   └── <skill-name>/
│       └── SKILL.md
├── commands/                 # Optional: markdown slash commands
├── agents/                   # Optional: subagent definitions
├── hooks/                    # Optional: event handlers
├── references/               # Optional: reference materials for skills
├── rules/                    # Optional: rule templates synced to projects
├── mcp/                      # Optional: MCP server implementations
├── bin/                      # Optional: shell scripts added to PATH
└── README.md                 # Optional
```

## Requirements

- Each plugin MUST have `.claude-plugin/plugin.json` with `name`, `description`, `version`
- Each plugin MUST have at least one of: `skills/`, `agents/`, `commands/`
- Each skill MUST have a `SKILL.md` file (see [[Skill-Format#required-frontmatter]])

## plugin.json

```json
{
  "name": "my-plugin",
  "description": "What this plugin provides",
  "version": "YYYY.MM.seq"
}
```

The `version` MUST match the `VERSION` file at the repo root. See [[Versioning#source-of-truth]].

### Optional Fields

| Field | Type | Purpose |
|-------|------|---------|
| `author` | object | `name` and `email` of the plugin author |

## Naming Conventions

- Plugin directory name = plugin identifier
- Skill directory name = skill identifier
- Skills are namespaced as `plugin-name:skill-name`
- All identifiers MUST use kebab-case

## Creating a New Plugin

1. Create `plugins/<name>/` directory
2. Add `.claude-plugin/plugin.json` with name, description, version
3. Add at least one skill: `skills/<skill-name>/SKILL.md` (see [[Skill-Format#example]])
4. Register in `.claude-plugin/marketplace.json` (see [[Marketplace#plugin-entry-fields]])
5. Run `pnpm typecheck && pnpm test` to verify

## Optional Directories

| Directory | Purpose |
|-----------|---------|
| `commands/` | Markdown slash command files (e.g., `commit-message.md`) |
| `agents/` | Subagent definition files (placeholder — not yet used) |
| `hooks/` | Event handlers scoped to plugin lifecycle *(not yet active)* |
| `references/` | Reference materials consumed by skills at runtime *(not yet active)* |
| `rules/` | Rule templates synced into projects by `/project-init` (see [[Skill-Format#rules--skills-two-layer-pattern]]). Always loaded — enforces baseline guardrails. |
| `mcp/` | MCP server implementations (e.g., `basecamp.py`) |
| `bin/` | Shell scripts added to user's PATH via `project-defaults` setup |
