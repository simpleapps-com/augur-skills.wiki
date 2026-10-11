# augur-skills

Curated skills marketplace for [Claude Code](https://code.claude.com).

**Repo:** [simpleapps-com/augur-skills](https://github.com/simpleapps-com/augur-skills)

---

## New Here? Start with...

| You are a... | Start here |
|--------------|------------|
| **Claude Code user** | [[Getting-Started#install]]: install and use skills |
| **Plugin author** | [[Plugin-Structure#directory-layout]]: create your own plugin |
| **Contributor** | [[Development#commands]]: validate and release. Start with [[Development#pnpm-validate]] |
| **AI agent** | [[Architecture#two-layers]]: project structure and conventions |
| **Working on a task** | [[Development#workflow-commands]]: command-driven workflow from triage to production release |

---

## What is augur-skills?

**augur-skills** is a Claude Code plugin marketplace: static markdown skills distributed through `/plugin install`.

- **Marketplace** = this repo. One marketplace, many plugins.
- **Plugin** = a bundle of related skills, plus optional agents, commands, hooks, and rules.
- **Skill** = an individual `SKILL.md`. Namespaced as `plugin:skill`.

```
augur-skills (marketplace)
├── plugin-a (bundle of related skills)
│   ├── skill-1
│   ├── skill-2
│   └── skill-3
└── plugin-b
    ├── skill-4
    └── skill-5
```

## Quick Links

- [[Architecture#repo-structure]]: how the marketplace and plugins fit together
- [[Architecture#mcp-servers]]: the plugin's Basecamp and Augur API MCP servers and how they sign in
- [[Plugin-Structure#directory-layout]]: required files and directories for a plugin
- [[Plugin-Structure#hooks]]: hook types, location, and which events accept a matcher
- [[Plugin-Capabilities]]: everything the platform lets a plugin do, including mods
- [[Skill-Format#required-frontmatter]]: SKILL.md authoring spec
- [[Marketplace#required-fields]]: marketplace.json configuration
- [[Versioning#version-bump-procedure]]: version management and release process
- [[Deployment]]: how code gets from local to production (submit, deploy, publish)
- [[Development#commands]]: repo commands and tech stack
- [[Development#the-wip-carries-acceptance-criteria]]: how the WIP contract works across the lifecycle
- [[Testing#test-tiers]]: how to verify a change before shipping it
