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

All projects live under `~/projects/` in two groups:

```
~/projects/
├── simpleapps/          # Internal repos (augur-*, shared infra)
│   └── <repo-name>/
├── clients/             # Client site repos
│   └── <site-name>/
└── workspaces/          # VSCode/Cursor workspace files
    └── <project-name>.code-workspace
```

```bash
# Set up augur-skills
mkdir -p ~/projects/simpleapps/augur-skills && cd $_
git clone https://github.com/simpleapps-com/augur-skills.git repo
git clone https://github.com/simpleapps-com/augur-skills.wiki.git wiki
mkdir -p wip tmp .simpleapps .claude

# Install dependencies
cd repo
pnpm install
```

Each project SHOULD follow this layout:
```
{project}/
├── repo/        # This repository
├── wiki/        # GitHub wiki (cloned separately)
├── wip/         # Work-in-progress files for active tasks (not in git)
├── tmp/         # Temporary files, scratch space (not in git)
└── .simpleapps/ # Config, credentials, site profile (not in git)
```

Wiki pages reference repo files and vice versa via relative paths (`../../wiki/`). The `wip/`, `tmp/`, and `.simpleapps/` directories sit outside both git trees — they can never be accidentally committed.

Run `/project-init` from any project root to verify and fix the layout automatically. This also syncs plugin rules into `repo/.claude/rules/` — baseline guardrails that are always loaded (see [[Skill-Format#rules--skills-two-layer-pattern]]).

## Commands

```bash
pnpm install            # Install dependencies
pnpm build              # Build CLI
pnpm test               # Run tests
pnpm test:coverage      # Run tests with coverage
pnpm typecheck          # TypeScript check
```

## Day-to-Day Workflow

1. Create a branch or work on `main` (small team, direct push is fine)
2. Make changes — edit skills (markdown) or CLI (TypeScript)
3. Run `pnpm typecheck && pnpm test` before committing
4. Commit using conventional format (see [[#conventions]])
6. Push to `main`

For version bumps and releases, see [[Versioning#version-bump-procedure]].

## Contributing a New Plugin

1. Create the plugin directory structure (see [[Plugin-Structure#creating-a-new-plugin]])
2. Write your skills (see [[Skill-Format#required-frontmatter]])
3. Register the plugin in `.claude-plugin/marketplace.json` (see [[Marketplace#plugin-entry-fields]])
4. Commit and push

## Deploy / Release

**MUST NOT deploy without explicit user approval.** The user MUST say "deploy" before committing, tagging, or pushing.

"Deploy" means: bump version, commit, tag, push. Full procedure in [[Versioning#version-bump-procedure]]. Use `/publish` to execute the procedure with a mandatory verification gate.

### Deployment Page Convention **(platform pattern)**

Every project wiki SHOULD have a `Deployment.md` page defining project-specific steps for `/submit`, `/deploy`, and `/publish`. Run `/curate-wiki` to generate it — it scans the codebase (CI workflows, package.json, deploy scripts) and asks the user about anything it cannot determine. See the `deployment` skill for the expected page format.

### Pre-push Checklist

1. `pnpm typecheck && pnpm test` MUST pass
2. Run `gh auth setup-git` before pushing (handles expired HTTPS credentials)
3. Push with `git push origin main && git push origin vYYYY.MM.seq`

## Workflow Commands

The simpleapps plugin provides a command-driven workflow for tackling tasks. Each command feeds structured context to the next:

| Command | Purpose |
|---------|---------|
| `/guide` | Learn how we work — run this first if new to the project |
| `/project-init` | Verify project layout, sync plugin rules, configure permissions |
| `/triage` | Show open PRs and unlinked issues — pick what to work on |
| `/wip` | Scaffold a WIP file from a Basecamp URL or GitHub issue |
| `/research` | Deep web research on best practices — use anytime |
| `/investigate` | Explore the codebase and update the WIP with findings |
| `/discuss` | Conversational alignment — understand the work before acting |
| `/implement` | Execute the plan autonomously from WIP or session context |
| `/quality` | Discover and run all code quality checks, fix everything |
| `/verify` | Run E2E checklist from wiki's Testing page using Chrome automation |
| `/file-issue` | File an issue (local or cross-repo) and cross-link it to the current work |
| `/commit-message` | Generate a conventional commit message from staged changes |
| `/submit` | Commit and create a PR for review |
| `/deploy` | Deploy to staging (merge PRs, trigger staging build) |
| `/publish` | Version bump, tag, release to production (with verification) |
| `/wiki` | Load the project wiki into context for reference |
| `/curate-wiki` | Improve wiki, audit CLAUDE.md and rules for context efficiency |
| `/wiki-audit` | Check wiki health — token budget, cross-links, orphan pages |
| `/audit-augur-packages` | Audit site for custom code that duplicates augur packages |

Typical flow: `/triage` → `/wip` → `/investigate` → `/discuss` → `/implement` → `/quality` → `/verify` → `/submit` → `/deploy` → `/publish`

Not every task uses all steps. Most daily work ends at `/submit`. `/deploy` and `/publish` are less frequent. The three shipping commands read project-specific steps from `wiki/Deployment.md` — run `/curate-wiki` to generate it.

Commands like `/research` and `/discuss` can be used at any stage. `/quality`, `/curate-wiki`, and `/wiki-audit` can run independently.

## Conventions

- Commits MUST use conventional format (see [Conventional Commits](https://www.conventionalcommits.org/))
- Tests MUST maintain 100% coverage
- Plugins are static markdown directories, NOT pnpm workspaces

## Debugging

| Problem | Fix |
|---------|-----|
| `pnpm test` fails | Check test output for specific failure; run single test with `pnpm vitest run <file>` |
| `pnpm typecheck` errors | Fix TypeScript errors in `packages/cli/src/` |
| SKILL.md frontmatter invalid | `name` MUST be kebab-case, `description` MUST exist |
| `pnpm build` fails | Check `tsup` config in `packages/cli/` |
| `gh auth` issues | Run `gh auth login` then `gh auth setup-git` |
