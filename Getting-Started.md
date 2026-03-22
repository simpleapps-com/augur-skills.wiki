# Getting Started

Install and use augur-skills. Choose your install method below based on whether you use Claude Code directly or prefer npm.

## For Claude Code Users (Marketplace)

```bash
/plugin marketplace add simpleapps-com/augur-skills
/plugin install <plugin>@augur-skills
```

## For npm Users

```bash
# List available skills
npx augur-skills list

# Install all skills from a plugin (user scope)
npx augur-skills install <plugin>

# Install a single skill
npx augur-skills install <plugin>:<skill>

# Install into current project
npx augur-skills install <plugin> --scope project

# Uninstall
npx augur-skills uninstall <plugin>
```

## Install Scopes

| Scope | Target | When to Use |
|-------|--------|-------------|
| `--scope user` (default) | `~/.claude/skills/` | Personal skills you want everywhere (workflow, writing style, habits) |
| `--scope project` | `.claude/skills/` | Team skills committed to the repo so all contributors share them |

**User scope** = your personal defaults. **Project scope** = team standards checked into version control.

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `npx augur-skills list` returns nothing | Check network connection; the CLI fetches from GitHub |
| Skill not loading after install | Restart Claude Code or run `/skills` to verify installation path |
| Permission errors on install | Check write access to `~/.claude/skills/` or `.claude/skills/` |
| Wrong skills version | Run `npx augur-skills uninstall <plugin>` then reinstall |

## Next Steps

- [[Development#workflow-commands]] — Available slash commands for day-to-day work
- [[Plugin-Structure#creating-a-new-plugin]] — Create your own plugin
- [[Skill-Format#required-frontmatter]] — Write a SKILL.md
- [[Architecture#three-layers]] — Understand how marketplace, plugins, and CLI relate
