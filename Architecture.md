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

## MCP Servers

The simpleapps plugin ships two MCP servers in `plugins/simpleapps/.mcp.json`. Their tools are named `mcp__plugin_simpleapps_<server>__<tool>`, so a server key MUST NOT be renamed: the `project-defaults` permission allow pattern and the skills both depend on it.

| Server | Runs as | Auth |
|--------|---------|------|
| `basecamp` | Local stdio: `uv run ${CLAUDE_PLUGIN_ROOT}/mcp/basecamp.py` | OAuth tokens in `~/.simpleapps/basecamp.json`, first written by `bin/basecamp-auth`. Access tokens expire every 14 days; on a 401 the server refreshes, saves the rotated refresh token, and retries once. If the refresh fails, the user re-runs `basecamp-auth` |
| `augur-api` | Hosted HTTP: `https://augur-api.io/mcp` | Claude Code's OAuth sign-in on first use (Site ID, username, password). Joomla Super Users only. Headless sessions use a Bearer JWT header instead (see the `augur-api` skill) |

`augur-api` was a local `uvx simpleapps-com-augur-mcp` server until that PyPI package was retired in 2026-10 (#74). The hosted entry carries no header on purpose: OAuth needs nothing in the shipped file, while a Bearer header would need a per-user JWT in it.

A hosted Basecamp server also exists; moving the plugin's `basecamp` entry to it is tracked in #72. Its output (Basecamp's own JSON, `{items, page, more}` paging, attachment content returned inline) differs from the local server's, so skills change with it.

A `.mcp.json` change reaches users only through a release. Until they update, installed copies keep the old server (see [[Testing#testing-an-unreleased-change]]).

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
