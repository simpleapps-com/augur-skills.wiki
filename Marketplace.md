# Marketplace Configuration

How to configure the marketplace registry. The marketplace is defined by `.claude-plugin/marketplace.json` at the repo root.

## Why a Marketplace File?

The marketplace JSON is the index that tells Claude Code (and the CLI) what plugins exist and where to find them. Without it, there's no way to discover or install plugins from this repo. The `owner` field identifies who maintains the marketplace. The `version` field ensures the CLI and all plugins stay in sync.

The fields below are **this repo's convention**. The platform requires only `name`, `owner.name`, and `plugins` at the top level, and `name` + `source` per entry; it also supports `github`, `git-subdir`, `npm`, `archive`, and `command` sources, `strict` mode, and more. See [[Plugin-Capabilities#marketplace]].

## Required Fields

```json
{
  "name": "augur-skills",
  "version": "YYYY.MM.seq",
  "description": "Curated skills marketplace for Claude Code",
  "owner": {
    "name": "SimpleApps",
    "email": "owner@example.com"
  },
  "plugins": [
    {
      "name": "simpleapps",
      "description": "SimpleApps plugin bundle",
      "source": "./plugins/simpleapps",
      "version": "YYYY.MM.seq"
    }
  ]
}
```

## Top-Level Fields

| Field | Requirement | Description |
|-------|-------------|-------------|
| `name` | MUST | Marketplace identifier |
| `version` | MUST | CalVer version (YYYY.MM.seq), MUST match `VERSION` file |
| `description` | MUST | Human-readable description |
| `owner` | MUST | Object with `name` and `email` |
| `plugins` | MUST | Array of plugin entries |

## Plugin Entry Fields

| Field | Requirement | Description |
|-------|-------------|-------------|
| `name` | MUST | Plugin identifier (MUST match directory name under `plugins/`) |
| `description` | MUST | Brief description |
| `source` | MUST | Relative path (e.g., `./plugins/<name>`) |
| `version` | MUST | CalVer version (YYYY.MM.seq), MUST match `VERSION` file |

## Adding a Plugin to the Marketplace

1. Create the plugin directory (see [[Plugin-Structure#creating-a-new-plugin]])
2. Add a new entry to the `plugins` array in `marketplace.json`
3. Set `source` to the relative path of the plugin directory
4. Set `version` to match the current `VERSION` file
5. Verify with `pnpm validate` (see [[Development#commands]])

## Version Sync

All `version` fields in `marketplace.json` MUST match the `VERSION` file. See [[Versioning#version-bump-procedure]] for the full sync procedure.
