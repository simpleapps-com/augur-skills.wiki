# Marketplace Configuration

How to configure the marketplace registry. The marketplace is defined by `.claude-plugin/marketplace.json` at the repo root.

## Required Fields

```json
{
  "name": "augur-skills",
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
      "version": "0.0.11"
    }
  ]
}
```

## Top-Level Fields

| Field | Requirement | Description |
|-------|-------------|-------------|
| `name` | MUST | Marketplace identifier |
| `description` | MUST | Human-readable description |
| `owner` | MUST | Object with `name` and `email` |
| `plugins` | MUST | Array of plugin entries |

## Plugin Entry Fields

| Field | Requirement | Description |
|-------|-------------|-------------|
| `name` | MUST | Plugin identifier (MUST match directory name under `plugins/`) |
| `description` | MUST | Brief description |
| `source` | MUST | Relative path (e.g., `./plugins/<name>`) |
| `version` | MUST | SemVer version, MUST match `VERSION` file |

## Version Sync

All `version` fields in `marketplace.json` MUST match the `VERSION` file. See [[Versioning#version-bump-procedure]] for the full sync procedure.
