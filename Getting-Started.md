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

| Scope | Target | Use Case |
|-------|--------|----------|
| `--scope user` (default) | `~/.claude/skills/` | Available across all projects |
| `--scope project` | `.claude/skills/` | Scoped to current project, committable |

## Next Steps

- [[Plugin-Structure#directory-layout]] — Create your own plugin
- [[Skill-Format#required-frontmatter]] — Write a SKILL.md
- [[Architecture#three-layers]] — Understand how marketplace, plugins, and CLI relate
