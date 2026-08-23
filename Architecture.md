# Architecture

How the augur-skills repo is organized. Read this to understand how the marketplace and plugins relate to each other.

## Why This Structure?

Claude Code skills are static markdown files: no compilation, no runtime dependencies. The marketplace therefore needs no registry server, package resolution, or build pipeline. A git repo with a JSON index is sufficient.

The two-layer design (marketplace → plugins) separates concerns: the marketplace curates, plugins bundle. Adding a new plugin means adding a directory and a JSON entry, with no infrastructure changes.

## Repo Structure

```
augur-skills/
├── .claude-plugin/
│   └── marketplace.json     # Marketplace registry
├── plugins/
│   └── <name>/              # Plugin directories (see Plugin-Structure for full layout)
│       ├── .claude-plugin/
│       │   └── plugin.json
│       ├── skills/
│       ├── commands/
│       ├── agents/
│       ├── rules/
│       ├── output-styles/
│       ├── mcp/
│       └── bin/
├── scripts/
│   └── validate.mjs         # The repo's only automated check
└── VERSION                  # Canonical version (all other version fields MUST match)
```

## Two Layers

### 1. Marketplace

The repo root is the marketplace. `.claude-plugin/marketplace.json` registers all available plugins. See [[Marketplace#required-fields]] for the config spec.

### 2. Plugins

Each plugin is a directory under `plugins/`. Plugins bundle related skills, commands, agents, rules, output styles, and MCP servers. They are primarily **static markdown**. The exceptions are MCP servers (e.g., `mcp/basecamp.py`) and the helper scripts in `bin/`, which are runtime code.

Skills are namespaced as `plugin-name:skill-name`. This prevents collisions when multiple plugins define skills with similar names.

See [[Plugin-Structure#directory-layout]] for the required files and directories.

## Distribution

Plugins reach users through Claude Code's marketplace commands:

```bash
/plugin marketplace add simpleapps-com/augur-skills
/plugin install <plugin>@augur-skills
```

There is no npm package and no registry server. A release is a version bump plus a tag push (see [[Deployment#publish]]).

## Context Efficiency

Always-loaded content (CLAUDE.md, rules without `paths`) is paid on every prompt. Write it as **pointers, not content**: short guardrails that invoke skills for detail (see [[Skill-Format#rules--skills-two-layer-pattern]]). Task-specific instructions belong in skills (on-demand), not rules (always-on). See the `context-efficiency` reference skill for platform limits and the evergreen content principle.

Skill **descriptions** are also always loaded, so Claude can decide when to invoke. They share one listing budget, and when it overflows, descriptions are dropped starting with the least-invoked skills. A skill whose description is gone stops auto-triggering while still appearing to be installed. See [[Skill-Format#description-and-listing-budget]] for the exact limits and the settings that control them.

## Conventions

- Skills MUST live in `plugins/<name>/skills/<skill-name>/SKILL.md`
- Commits MUST use conventional format (see [Conventional Commits](https://www.conventionalcommits.org/))
- Version MUST use CalVer (YYYY.MM.seq) and be managed via `VERSION` file (see [[Versioning#versioning-scheme-calver]])
- `pnpm validate` MUST pass before every push. It is the repo's only automated check (see [[Development#pnpm-validate]])
