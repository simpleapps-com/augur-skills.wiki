# Plugin Structure

How to create a plugin. A plugin is a directory under `plugins/` that bundles related skills, commands, and agents.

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
├── scripts/                  # Optional: automation scripts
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
  "version": "0.0.11"
}
```

The `version` MUST match the `VERSION` file at the repo root. See [[Versioning#source-of-truth]].

## Naming Conventions

- Plugin directory name = plugin identifier
- Skill directory name = skill identifier
- Skills are namespaced as `plugin-name:skill-name`
- All identifiers MUST use kebab-case

## Optional Directories

| Directory | Purpose |
|-----------|---------|
| `commands/` | Markdown slash command files (e.g., `commit-message.md`) |
| `agents/` | Subagent definition files |
| `hooks/` | Event handlers scoped to plugin lifecycle |
| `references/` | Reference materials consumed by skills at runtime |
| `scripts/` | Automation scripts |
