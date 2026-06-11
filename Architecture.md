# Architecture

How the augur-skills monorepo is organized. Read this to understand how the marketplace, plugins, and CLI relate to each other.

## Why This Structure?

Claude Code skills are static markdown files — no compilation, no runtime dependencies. This means the marketplace doesn't need a registry server, package resolution, or build pipeline. A git repo with a JSON index and a thin CLI is sufficient.

The three-layer design (marketplace → plugins → CLI) separates concerns: the marketplace curates, plugins bundle, and the CLI distributes. Adding a new plugin means adding a directory and a JSON entry — no infrastructure changes.

## Monorepo Structure

```
augur-skills/
├── .claude-plugin/
│   └── marketplace.json     # Marketplace registry
├── packages/
│   └── cli/                 # npm package (augur-skills)
├── plugins/
│   └── <name>/              # Plugin directories (see Plugin-Structure for full layout)
│       ├── .claude-plugin/
│       │   └── plugin.json
│       ├── skills/
│       ├── commands/
│       ├── agents/
│       ├── rules/
│       ├── mcp/
│       └── bin/
└── VERSION                  # Canonical version (all other version fields MUST match)
```

## Three Layers

### 1. Marketplace

The repo root is the marketplace. `.claude-plugin/marketplace.json` registers all available plugins. See [[Marketplace#required-fields]] for the config spec.

### 2. Plugins

Each plugin is a directory under `plugins/`. Plugins bundle related skills, commands, agents, and MCP servers. They are primarily **static markdown** — not pnpm workspaces. The exception is MCP servers (e.g., `mcp/basecamp.py`), which are runtime code.

Skills are namespaced as `plugin-name:skill-name`. This prevents collisions when multiple plugins define skills with similar names.

See [[Plugin-Structure#directory-layout]] for the required files and directories.

### 3. CLI

`packages/cli/` is the npm package (`augur-skills`). It provides a simple interface for users who prefer npm over Claude Code's marketplace commands:

| Command | Purpose |
|---------|---------|
| `list` | Show available skills |
| `install <plugin>` | Install all skills from a plugin |
| `install <plugin>:<skill>` | Install a single skill |
| `uninstall <plugin>` | Remove installed skills |

Install scopes:

| Scope | Target | Use Case |
|-------|--------|----------|
| `--scope user` (default) | `~/.claude/skills/` | Available across all projects |
| `--scope project` | `.claude/skills/` | Scoped to current project, committable |

## Context Efficiency

Always-loaded content (CLAUDE.md, rules without `paths`) is paid on every prompt. Write it as **pointers, not content** — short guardrails that invoke skills for detail (see [[Skill-Format#rules--skills-two-layer-pattern]]). Task-specific instructions belong in skills (on-demand), not rules (always-on). See the `context-efficiency` reference skill for platform limits and the evergreen content principle.

Skill **descriptions** are also always loaded (so Claude can decide when to invoke), and share a budget that defaults to 1% of context window or 8,000 characters. When this budget is exceeded, descriptions get truncated and skills stop triggering reliably. See [[Skill-Format#skill-loading-and-description-budgets]] for the budget mechanics, the `SLASH_COMMAND_TOOL_CHAR_BUDGET` env var, and `skillOverrides` for managing it.

## Conventions

- Skills MUST live in `plugins/<name>/skills/<skill-name>/SKILL.md`
- Commits MUST use conventional format (see [Conventional Commits](https://www.conventionalcommits.org/))
- Tests MUST maintain 100% coverage
- Version MUST use CalVer (YYYY.MM.seq) and be managed via `VERSION` file (see [[Versioning#versioning-scheme-calver]])
