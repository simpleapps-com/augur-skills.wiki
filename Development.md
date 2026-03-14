# Development

How to build, test, and contribute to augur-skills. Read this before making changes.

## Why These Tools?

- **pnpm** over npm/yarn — faster installs, strict dependency resolution, native workspace support
- **vitest** over jest — native ESM support (this project is `"type": "module"`), faster execution, compatible API
- **tsup** over tsc — bundles to a single file for the CLI, handles ESM output cleanly
- **TypeScript** — only the CLI is TypeScript. Plugins are static markdown, no compilation needed

## Tech Stack

| Tool | Purpose |
|------|---------|
| **pnpm** | Package manager + workspaces |
| **TypeScript** | CLI source |
| **tsup** | ESM bundler |
| **vitest** | Testing (100% coverage MUST be maintained) |
| **commander** | CLI parsing |
| **Node 18+** | Runtime |

## Local Setup

```bash
# Clone repo and wiki side by side
git clone https://github.com/simpleapps-com/augur-skills.git repo
git clone https://github.com/simpleapps-com/augur-skills.wiki.git wiki

# Install dependencies
cd repo
pnpm install
```

The project layout SHOULD be:
```
skills/
├── repo/        # This repository
├── wiki/        # GitHub wiki (cloned separately)
├── wip/         # Work-in-progress files for active tasks (not in git)
├── tmp/         # Temporary files, scratch space (not in git)
└── .simpleapps/ # Credentials (not in git)
```

Wiki pages reference repo files and vice versa via relative paths (`../../wiki/`). The `wip/`, `tmp/`, and `.simpleapps/` directories sit outside both git trees — they can never be accidentally committed.

## Commands

```bash
pnpm install            # Install dependencies
pnpm build              # Build CLI
pnpm test               # Run tests
pnpm test:coverage      # Run tests with coverage
pnpm typecheck          # TypeScript check
pnpm validate-skills    # Validate SKILL.md frontmatter
```

## Day-to-Day Workflow

1. Create a branch or work on `main` (small team, direct push is fine)
2. Make changes — edit skills (markdown) or CLI (TypeScript)
3. Run `pnpm typecheck && pnpm test` before committing
4. Run `pnpm validate-skills` if you changed any SKILL.md files
5. Commit using conventional format (see [[#conventions]])
6. Push to `main`

For version bumps and releases, see [[Versioning#version-bump-procedure]].

## Contributing a New Plugin

1. Create the plugin directory structure (see [[Plugin-Structure#creating-a-new-plugin]])
2. Write your skills (see [[Skill-Format#required-frontmatter]])
3. Register the plugin in `.claude-plugin/marketplace.json` (see [[Marketplace#plugin-entry-fields]])
4. Run `pnpm validate-skills` to verify all frontmatter
5. Commit and push

## Deploy / Release

**MUST NOT deploy without explicit user approval.** The user MUST say "deploy" before committing, tagging, or pushing.

"Deploy" means: bump version, commit, tag, push. Full procedure in [[Versioning#version-bump-procedure]].

### Pre-push Checklist

1. `pnpm typecheck && pnpm test` MUST pass
2. `pnpm validate-skills` MUST pass
3. Run `gh auth setup-git` before pushing (handles expired HTTPS credentials)
4. Push with `git push origin main && git push origin vX.Y.Z`

## Workflow Commands

The simpleapps plugin provides a command-driven workflow for tackling tasks. Each command feeds structured context to the next:

| Command | Purpose |
|---------|---------|
| `/triage` | Show open PRs and unlinked issues — pick what to work on |
| `/wip` | Scaffold a WIP file from a Basecamp URL or GitHub issue |
| `/research` | Deep web research on best practices — use anytime |
| `/investigate` | Explore the codebase and update the WIP with findings |
| `/discuss` | Conversational alignment — understand the work before acting |
| `/implement` | Execute the plan autonomously from WIP or session context |
| `/quality` | Discover and run all code quality checks, fix everything |
| `/curate-wiki` | Improve the wiki using session learnings and codebase verification |

Typical flow: `/triage` → `/wip` → `/investigate` → `/discuss` → `/implement` → `/quality` → `/curate-wiki`

Commands like `/research` and `/discuss` can be used at any stage. `/quality` and `/curate-wiki` can run independently.

## Conventions

- Commits MUST use conventional format (see [Conventional Commits](https://www.conventionalcommits.org/))
- Tests MUST maintain 100% coverage
- Plugins are static markdown directories, NOT pnpm workspaces

## Debugging

| Problem | Fix |
|---------|-----|
| `pnpm test` fails | Check test output for specific failure; run single test with `pnpm vitest run <file>` |
| `pnpm typecheck` errors | Fix TypeScript errors in `packages/cli/src/` |
| `pnpm validate-skills` fails | Check SKILL.md frontmatter — `name` MUST be kebab-case, `description` MUST exist |
| `pnpm build` fails | Check `tsup` config in `packages/cli/` |
| `gh auth` issues | Run `gh auth login` then `gh auth setup-git` |
