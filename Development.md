# Development

How to work on and contribute to augur-skills. Read this before making changes.

## Why These Tools?

- **pnpm** over npm/yarn: faster installs, strict dependency resolution, and `pnpm <script>` is pre-approved for agents (see `simpleapps:bash-simplicity`)
- **Plain markdown** over any framework: Claude Code loads skills directly. There is no compile step, no bundler, and no test runner. The only executable code in the repo is `scripts/validate.mjs` and the plugin's own `mcp/` and `bin/` helpers

## Tech Stack

| Tool | Purpose |
|------|---------|
| **pnpm** | Package manager; runs the validator and installs the git hooks |
| **lefthook** | Pre-push hook. The repo's only dependency |
| **Node 24+** | Runtime for `scripts/validate.mjs`. `engines` requires `>=24.0.0`; CI runs on 24 only |
| **pnpm 9+** | `engines` requires `>=9.0.0` |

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
mkdir -p clones goals wip tmp .simpleapps
ln -s repo/.claude .claude
ln -s repo/.claude/CLAUDE.md CLAUDE.md

# Install dependencies
pnpm --dir repo install
```

Each project SHOULD follow this layout:
```
{project}/
├── CLAUDE.md    # → repo/.claude/CLAUDE.md
├── .claude      # → repo/.claude (one symlink for the whole folder)
├── .mcp.json    # → repo/.mcp.json (only when the repo has one)
├── repo/        # This repository
├── wiki/        # GitHub wiki (cloned separately)
├── clones/      # Read-only clones of other repos and wikis (not in git)
├── goals/       # Active goal tracking, current cycle objectives (not in git)
├── wip/         # Work-in-progress files for active tasks; README.md indexes them + open issues (not in git)
├── tmp/         # Temporary files, scratch space (not in git)
└── .simpleapps/ # Config, credentials, site profile (not in git)
```

Wiki pages reference repo files and vice versa via relative paths (`../../wiki/`). The `clones/`, `goals/`, `wip/`, `tmp/`, and `.simpleapps/` directories sit outside both git trees, so they cannot be accidentally committed.

Agents MUST stay inside the project folder: other repos and wikis are read through `clones/<name>`, not by path into another project. Each user's local settings live in the committed `repo/.claude/settings.<login>.json` (`<login>` from `gh api user --jq .login`), with `settings.local.json` symlinked to it and gitignored. Because it is committed, `settings.<login>.json` MUST NOT hold secrets; tokens and API keys go in `~/.claude/settings.json`. The gitignored `settings.local.json` is hidden from the `@` file picker, so edit `settings.<login>.json` directly. `CLAUDE.md` is reachable through both the root link and `.claude/CLAUDE.md` but loads once. The full spec is in the `project-defaults` skill.

Run `/project-init` from any project root to verify and fix the layout automatically. It also syncs plugin rules into `repo/.claude/rules/` (the baseline guardrails that are always loaded, see [[Skill-Format#rules--skills-two-layer-pattern]]), installs dependencies, and points to the repo's `procedures/onboarding.md` when one exists.

## Commands

```bash
pnpm install            # Install dependencies (lefthook only)
pnpm validate           # Plugin validator (see below): the repo's only check
```

### pnpm validate

`scripts/validate.mjs` is this repo's only automated check. Everything it catches is invisible to a compiler, because plugins are static markdown. It fails the build on:

- Version drift across `VERSION`, `marketplace.json` (top level AND every plugin entry), and each `plugin.json`
- SKILL.md frontmatter problems: missing `name`/`description`, a `name` that does not match its directory, a non-kebab-case `name`
- A SKILL.md over the 5K-token budget (~3,750 words), with a warning from 3,375 words
- A `Skill("X")` reference in any command or skill that does not resolve to a real skill
- Command frontmatter problems, including a `name` that does not match its filename
- A rule file that starts with `---`. Rules load unconditionally, so frontmatter has no effect and is forbidden
- Drift between `plugins/<plugin>/rules/` (canonical) and the `.claude/rules/` mirror, comparing same-named files only
- `.claude/CLAUDE.md` over 200 lines

MUST run `pnpm validate` after editing any skill, command, rule, or version field. `git push` runs it automatically (see [[#pre-push-checklist]]), so skipping it locally just moves the failure later.

`pnpm validate` does NOT cover `plugins/<plugin>/output-styles/`. Output style frontmatter is unchecked; verify it by hand (see [[Testing#tier-1-checklist-structure]]).

## Day-to-Day Workflow

1. Create a branch or work on `main` (small team, direct push is fine)
2. Make changes: edit skills, commands, rules, or output styles (all markdown)
3. Run `pnpm validate` before committing
4. Commit using conventional format (see [[#conventions]])
5. Push to `main`

For version bumps and releases, see [[Versioning#version-bump-procedure]].

## Contributing a New Plugin

1. Create the plugin directory structure (see [[Plugin-Structure#creating-a-new-plugin]])
2. Write your skills (see [[Skill-Format#required-frontmatter]])
3. Register the plugin in `.claude-plugin/marketplace.json` (see [[Marketplace#plugin-entry-fields]])
4. Commit and push

## Deploy / Release

**MUST NOT deploy unless the user runs `/publish` or says "publish" (or "deploy").** That is the whole approval: the agent MUST NOT ask again, ask which version, or ask whether to proceed.

"Deploy" means: bump version, commit, tag, push. Full procedure in [[Versioning#version-bump-procedure]]. Use `/publish` to execute the procedure: pre-flight checks, then release with no second confirmation.

### Deployment Page Convention **(platform pattern)**

Every project wiki MUST have a `Deployment.md` page defining project-specific steps for `/submit`, `/stage`, and `/publish`. `/stage` reads the page's `## Deploy` section: the heading kept its name when `/deploy` was renamed to `/stage` (#58), so existing project wikis did not break. Run `/wiki-curate` to generate the page. The command scans the codebase (CI workflows, package.json, deploy scripts) and asks the user about anything it cannot determine. See the `deployment` skill for the expected page format.

### Pre-push Checklist

`lefthook.yml` installs a **pre-push hook** that runs `pnpm validate`. A push that fails it is rejected locally, before anything reaches GitHub. Run it yourself first so the failure arrives while you still have context:

1. `pnpm validate` MUST pass (see [[#pnpm-validate]])
2. Run `gh auth setup-git` before pushing (handles expired HTTPS credentials)
3. Push the commit, then the tag, as two separate commands: `git push origin main`, then `git push origin vYYYY.MM.seq`

MUST NOT use `--no-verify` to get past the hook. See `simpleapps:work-habits` "Resolve, never hide".

## Workflow Commands

The simpleapps plugin provides a command-driven workflow for tackling tasks. Each command feeds structured context to the next:

| Command | Purpose |
|---------|---------|
| `/guide` | Learn how we work. Run this first if new to the project |
| `/project-init` | Set up or migrate the project layout (`.claude`/`.mcp.json` links, `clones/`, per-user settings), sync plugin rules, install dependencies |
| `/triage` | Show open PRs and unlinked issues, to pick what to work on; refreshes the `wip/README.md` index |
| `/wip` | Scaffold a WIP file from a Basecamp URL or GitHub issue |
| `/research` | Deep web research on best practices. Use anytime |
| `/investigate` | Explore the codebase and update the WIP with findings |
| `/discuss` | Conversational alignment. Understand the work before acting |
| `/implement` | Execute the plan autonomously from WIP or session context |
| `/quality` | Discover and run all code quality checks, fix everything |
| `/sanity-check` | Did we solve the right problem, without errors of commission or omission? |
| `/verify` | Run the E2E checklist from the wiki's [[Testing]] page using Chrome automation |
| `/file-issue` | File an issue (local or cross-repo) and cross-link it to the current work |
| `/commit-message` | Generate a conventional commit message from staged changes |
| `/submit` | Commit and create a PR for review |
| `/stage` | Deploy to staging (merge PRs, trigger staging build) |
| `/publish` | Pre-flight checks, version bump, tag, release to production. No confirmation prompt |
| `/wiki` | Load the project wiki into context for reference |
| `/wiki-curate` | Improve wiki, audit CLAUDE.md and rules for context efficiency |
| `/wiki-audit` | Check wiki health: token budget, cross-links, orphan pages |
| `/wiki-sync` | Commit, pull, and push the wiki repo. Wiki-only; grants nothing in `repo/` |
| `/context-audit` | Break down what is consuming the context window |
| `/contract-audit` | Find load-bearing code missing formal contracts |
| `/process-wips` | Daily WIP reconciliation, retention, and wiki promotion |
| `/fyxer` | Process a Fyxer meeting recording and post it to Basecamp |
| `/audit-augur-packages` | Audit a site for custom code that duplicates augur packages |

The table above WILL drift as commands are added. `ls plugins/simpleapps/commands/` is the current set.

Typical flow: `/triage` → `/wip` → `/investigate` → `/discuss` → `/implement` → `/quality` → `/sanity-check` → `/verify` → `/submit` → `/stage` → `/publish`

Not every task uses all steps. Most daily work ends at `/submit`. `/stage` and `/publish` are less frequent. The three shipping commands read project-specific steps from [[Deployment]] and refuse to run if the section they need is missing.

### The WIP carries acceptance criteria

The WIP file is the contract between the steps, not just a notepad. It holds a checkbox list that each command owns a slice of: `/wip` extracts the explicit asks from the issue or Basecamp item, `/investigate` adds the implied ones once the wiki and codebase are loaded, `/implement` ticks what it satisfied, and `/sanity-check` audits the list against the diff. `/implement` MUST refuse to start on a WIP with no criteria.

The criteria MUST be written before the work, because an agent reading a finished diff reconstructs criteria the diff already satisfies. Writing them first is also what makes an omission visible: an unticked box is an artifact where otherwise nothing at all would appear. Format spec and the full ownership table live in the `simpleapps:wip-conventions` skill and MUST NOT be duplicated here.

Commands like `/research` and `/discuss` MAY be used at any stage. `/quality`, `/wiki-curate`, `/wiki-audit`, `/context-audit`, and `/contract-audit` run independently. `/process-wips` runs daily, outside the lifecycle.

## Conventions

- Commits MUST use conventional format (see [Conventional Commits](https://www.conventionalcommits.org/))
- Plugins are static markdown directories, NOT pnpm workspaces
- Scratch files (commit messages, PR and issue bodies) MUST go in the project-level `tmp/`, never `repo/tmp/` or `wiki/tmp/`, where `git add -A` sweeps them into a commit. `git -C repo` resolves `-F` relative to `repo/`, so the commit form is `git -C repo commit -F ../tmp/commit-msg.txt`; `gh` runs from the project root and takes plain `tmp/`
- Bash calls MUST be one plain command. Claude Code prompts on `&&` even when every part is allowed, and on any `$()`, so a compound command stalls the agent. See `simpleapps:bash-simplicity`
- `plugins/<plugin>/rules/` is canonical; `.claude/rules/` mirrors the shared rules. Edit the plugin copy, then copy plugin → repo. `pnpm validate` fails on same-named drift

## Debugging

| Problem | Fix |
|---------|-----|
| SKILL.md frontmatter invalid | `name` MUST be kebab-case and MUST match the directory name; `description` MUST exist |
| `pnpm validate` reports version mismatch | A version field drifted from `VERSION`. See [[Versioning#versioned-files]] for the full list |
| `pnpm validate` reports rule drift | `.claude/rules/<file>` differs from the canonical `plugins/<plugin>/rules/<file>`. Copy plugin → repo |
| `pnpm validate` reports `Unknown Skill("X")` | A command or skill references a skill that does not exist. Check the name against `ls plugins/simpleapps/skills/` |
| `pnpm validate` reports token budget exceeded | A SKILL.md passed ~3,750 words. Move detail into a sibling `.md` and link to it |
| `git push` rejected without reaching GitHub | The lefthook pre-push hook failed. Read its output; MUST NOT bypass with `--no-verify` |
| `gh auth` issues | Run `gh auth login` then `gh auth setup-git` |
