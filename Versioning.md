# Versioning & Release

How to bump versions and deploy. The `VERSION` file is the single source of truth; all other version fields MUST match it.

## Versioning Scheme: CalVer

This repo uses **Calendar Versioning** (CalVer) with the format `YYYY.MM.seq`:

- `YYYY`: four-digit year
- `MM`: two-digit month (zero-padded)
- `seq`: sequential release number within that month, starting at 1

Example: `2026.03.1` is the first release in March 2026. `2026.03.2` would be the second.

**Why CalVer?** This repo contains skills and knowledge, so versions communicate "how current is this content," not API compatibility. CalVer makes freshness obvious at a glance.

Tags are prefixed: version `2026.03.1` ships as tag `v2026.03.1`.

## Why Manual Versioning?

Plugins are static markdown: no build step, no lockfile changes. Automated version bumps add complexity without value here. The manual procedure takes under a minute and ensures every version field is intentionally updated.

## Source of Truth

The `VERSION` file at the repo root contains the canonical version. All other version fields MUST match it.

## Versioned Files

All versions MUST stay in sync (see [[Marketplace#version-sync]] for the marketplace side):

1. `VERSION`: single line, e.g. `2026.03.1`
2. `.claude-plugin/marketplace.json`: top-level `version` field
3. `.claude-plugin/marketplace.json`: each plugin entry `version` field
4. `plugins/<name>/.claude-plugin/plugin.json`: `version` field (see [[Plugin-Structure#pluginjson]])

The root `package.json` is private and unversioned. It exists only to declare the `validate` script and the lefthook dependency.

## Version Bump Procedure

**MUST NOT deploy (commit + tag + push) unless the user runs `/publish` or says "publish".** That is the approval; the agent MUST NOT ask again or ask which version (CalVer determines it). Use `/publish` to execute this procedure. Invoking it is the approval: it runs pre-flight checks (version transition, included changes, test status), shows the summary, and publishes without a second confirmation. It stops only when a check fails.

### Step 1: Edit VERSION

Set `VERSION` to the new CalVer version (YYYY.MM.seq).

### Step 2: Update all versioned files

Update `version` in ALL of these files to match `VERSION`:
1. `.claude-plugin/marketplace.json`: top-level `version`
2. `.claude-plugin/marketplace.json`: each plugin entry `version`
3. `plugins/<name>/.claude-plugin/plugin.json`: `version`

### Step 3: Stage and commit

Stage all 3 versioned files and commit with message `chore: bump version to YYYY.MM.seq`.

### Step 4: Tag and push

Tag as `vYYYY.MM.seq`, then push both the commit and the tag. If push fails with 401/403, run `gh auth setup-git` first.

See [[Development#pre-push-checklist]]. `pnpm quality` MUST pass before pushing: the pre-push hook runs it, so a lint or format failure rejects the release push.

## Release Workflow

Pushing a `v*` tag triggers `.github/workflows/release.yml`:
1. Runs `pnpm validate`
2. Creates a GitHub Release with auto-generated notes

That is the whole release. There is no npm publish and no build artifact; the plugin ships as the repo contents at that tag (see [[Architecture#distribution]]).

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `grep` still finds old version | Re-check files from Step 2, ensure all were saved |
| `git push` fails with 401/403 | Run `gh auth setup-git` then retry |
| Tag pushed but no Release appears | Check the commit was pushed too. The tag alone does not carry the code |
| Release workflow fails | Run `pnpm validate` locally; it is the only step that can fail |
