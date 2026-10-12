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
│   ├── validate.mjs         # Plugin validator (markdown-side checks)
│   └── validate.test.mjs    # Its tests, 100% coverage
└── VERSION                  # Canonical version (all other version fields MUST match)
```

## Two Layers

### 1. Marketplace

The repo root is the marketplace. `.claude-plugin/marketplace.json` registers all available plugins. See [[Marketplace#required-fields]] for the config spec.

### 2. Plugins

Each plugin is a directory under `plugins/`. Plugins bundle related skills, commands, agents, rules, output styles, MCP servers, and mods. They are primarily **static markdown**. The exceptions are runtime code: the helper scripts in `simpleapps/bin/`, the retired local MCP server in `simpleapps/mcp/basecamp.py`, and the `simpleapps-statusline` mod.

| Plugin | Holds |
|--------|-------|
| `simpleapps` | The workflow: skills, commands, rules, output styles, MCP servers, `bin/` helpers |
| `simpleapps-statusline` | One mod (`hooks/register.tsx`) drawing two status lines under the prompt, with its tests. Separate so it can be turned off on its own (#75) |

Every plugin ships at the one `VERSION` (see [[Versioning#versioned-files]]), so a release bumps both even when only one changed.

Skills are namespaced as `plugin-name:skill-name`. This prevents collisions when multiple plugins define skills with similar names.

See [[Plugin-Structure#directory-layout]] for the required files and directories.

## MCP Servers

The simpleapps plugin ships two MCP servers in `plugins/simpleapps/.mcp.json`. Their tools are named `mcp__plugin_simpleapps_<server>__<tool>`, so a server key MUST NOT be renamed: the `project-defaults` permission allow pattern and the skills both depend on it.

| Server | Runs as | Auth |
|--------|---------|------|
| `basecamp` | Hosted HTTP: `https://basecamp2.simpleapps.work/mcp` | Claude Code's OAuth sign-in on first use with the augur_info (SimpleApps staff) account, then a one-time link to the person's own Basecamp account through Launchpad. Every tool runs as that person |
| `augur-api` | Hosted HTTP: `https://augur-api.io/mcp` | Claude Code's OAuth sign-in on first use (Site ID, username, password). Joomla Super Users only. Headless sessions use a Bearer JWT header instead (see the `augur-api` skill) |

Both servers were local until 2026-10: `augur-api` ran the retired `uvx simpleapps-com-augur-mcp` package (#74), and `basecamp` ran `mcp/basecamp.py` with tokens in `~/.simpleapps/basecamp.json` (#72). Neither hosted entry carries a header, on purpose: the plugin MUST NOT ship secrets, and OAuth needs nothing in the shipped file. `mcp/basecamp.py` and `bin/basecamp-auth` stay in the repo but are no longer wired into `.mcp.json`.

The hosted Basecamp server returns Basecamp 2's own JSON (not markdown), pages lists as `{items, page, more}` (callers MUST follow `more`), and returns attachment content inline from `download_attachment` instead of saving files. The `basecamp` skill documents the details.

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
- `pnpm quality` (format, lint, typecheck, knip, tests, `pnpm validate`) MUST pass before every push; the pre-push hook and CI run it (see [[Development#commands]])
