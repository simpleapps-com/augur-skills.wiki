# Getting Started

Install and use augur-skills.

## Install

```bash
/plugin marketplace add simpleapps-com/augur-skills
/plugin install <plugin>@augur-skills
```

| Plugin | Install | Gives you |
|--------|---------|-----------|
| `simpleapps` | `/plugin install simpleapps@augur-skills` | The workflow: skills, commands, rules, output styles, MCP servers |
| `simpleapps-statusline` | `/plugin install simpleapps-statusline@augur-skills`, then `/reload-plugins` | Two status lines under the prompt (a mod, Claude Code 2.1.287+). Then delete `statusLine` from `~/.claude/settings.json`. In an untrusted folder it loads only after the trust prompt |

That is the only distribution channel. There is no npm package: the CLI that used to publish to `@simpleapps-com/augur-skills` was removed, and anything still on the registry is stale (see [[Architecture#distribution]]).

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `/plugin marketplace add` fails | Check network access to GitHub and that the repo name is `simpleapps-com/augur-skills` |
| Skill not loading after install | Restart Claude Code or run `/skills` to verify the installation path |
| Skill installed but never triggers | Its description was trimmed from the listing budget. See [[Skill-Format#description-and-listing-budget]] |
| Wrong skills version | Re-run `/plugin install <plugin>@augur-skills` to pull the current marketplace state |

## Next Steps

- [[Development#workflow-commands]]: available slash commands for day-to-day work
- [[Plugin-Structure#creating-a-new-plugin]]: create your own plugin
- [[Skill-Format#required-frontmatter]]: write a SKILL.md
- [[Architecture#two-layers]]: understand how the marketplace and plugins relate
