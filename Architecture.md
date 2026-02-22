# Architecture

How the augur-skills monorepo is organized. Read this to understand how the marketplace, plugins, and CLI relate to each other.

## Monorepo Structure

```
augur-skills/
├── .claude-plugin/
│   └── marketplace.json     # Marketplace registry
├── packages/
│   └── cli/                 # npm package (augur-skills)
├── plugins/
│   └── <name>/              # Plugin directories (static markdown, NOT pnpm workspaces)
│       ├── .claude-plugin/
│       │   └── plugin.json
│       ├── skills/
│       ├── commands/
│       └── agents/
└── VERSION                  # Canonical version (all other version fields MUST match)
```

## Three Layers

### 1. Marketplace

The repo root is the marketplace. `.claude-plugin/marketplace.json` registers all available plugins. See [[Marketplace#required-fields]] for the config spec.

### 2. Plugins

Each plugin is a directory under `plugins/`. Plugins bundle related skills, commands, and agents. They are **static markdown** — not pnpm workspaces or compiled code.

Skills are namespaced as `plugin-name:skill-name`.

See [[Plugin-Structure#directory-layout]] for the required files and directories.

### 3. CLI

`packages/cli/` is the npm package (`augur-skills`). It provides:
- `list` — Show available skills
- `install <plugin>` — Install all skills from a plugin
- `install <plugin>:<skill>` — Install a single skill
- `uninstall <plugin>` — Remove installed skills

Install targets:
| Scope | Target | Use Case |
|-------|--------|----------|
| `--scope user` (default) | `~/.claude/skills/` | Available across all projects |
| `--scope project` | `.claude/skills/` | Scoped to current project, committable |

## Conventions

- Skills MUST live in `plugins/<name>/skills/<skill-name>/SKILL.md`
- Commits MUST use conventional format (see [Conventional Commits](https://www.conventionalcommits.org/))
- Tests MUST maintain 100% coverage
- Version MUST be managed via `VERSION` file (see [[Versioning#source-of-truth]])
