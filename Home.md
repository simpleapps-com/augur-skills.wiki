# augur-skills

Curated skills marketplace for [Claude Code](https://code.claude.com).

**Repo:** [simpleapps-com/augur-skills](https://github.com/simpleapps-com/augur-skills)

---

## New Here? Start with...

| You are a... | Start here |
|--------------|------------|
| **Claude Code user** | [[Getting-Started#for-claude-code-users-marketplace]] — Install and use skills |
| **Plugin author** | [[Plugin-Structure#directory-layout]] — Create your own plugin |
| **Contributor** | [[Development#commands]] — Build, test, and release |
| **AI agent** | [[Architecture#three-layers]] — Project structure and conventions |
| **Working on a task** | [[Development#workflow-commands]] — Command-driven workflow from triage to production release |

---

## What is augur-skills?

**augur-skills** is both a Claude Code plugin marketplace and an npm package for distributing skills to less technical users.

- **Marketplace** = this repo. One marketplace, many plugins.
- **Plugin** = a bundle of related skills (+ optional agents, commands, hooks, rules).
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

- [[Architecture#monorepo-structure]] — How marketplace, plugins, and CLI fit together
- [[Plugin-Structure#directory-layout]] — Required files and directories for a plugin
- [[Skill-Format#required-frontmatter]] — SKILL.md authoring spec
- [[Marketplace#required-fields]] — marketplace.json configuration
- [[Versioning#version-bump-procedure]] — Version management and release process
- [[Deployment]] — How code gets from local to production (submit, deploy, publish)
- [[Development#commands]] — Build commands and tech stack
