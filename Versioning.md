# Versioning & Release

How to bump versions and deploy. The `VERSION` file is the single source of truth — all other version fields MUST match it.

## Versioning Scheme: CalVer

This repo uses **Calendar Versioning** (CalVer) with the format `YYYY.MM.seq`:

- `YYYY` — four-digit year
- `MM` — two-digit month (zero-padded)
- `seq` — sequential release number within that month, starting at 1

Example: `2026.03.1` is the first release in March 2026. `2026.03.2` would be the second.

**Why CalVer?** This repo contains skills and knowledge — versions communicate "how current is this content," not API compatibility. CalVer makes freshness obvious at a glance.

**npm compatibility:** `YYYY.MM.seq` is valid semver (npm interprets it as major.minor.patch). No special handling needed.

## Why Manual Versioning?

Plugins are static markdown — no build step, no lockfile changes. Automated version bumps add complexity without value here. The manual procedure takes under a minute and ensures every version field is intentionally updated.

## Source of Truth

The `VERSION` file at the repo root contains the canonical version. All other version fields MUST match it.

## Versioned Files

All versions MUST stay in sync (see [[Marketplace#version-sync]] for the marketplace side):

1. `VERSION` — single line, e.g. `2026.03.1`
2. `.claude-plugin/marketplace.json` — top-level `version` field
3. `.claude-plugin/marketplace.json` — each plugin entry `version` field
4. `packages/cli/package.json` — `version` field
5. `plugins/<name>/.claude-plugin/plugin.json` — `version` field (see [[Plugin-Structure#pluginjson]])

`src/index.ts` reads from `package.json` at runtime — no manual update needed.

## Version Bump Procedure

**MUST NOT deploy (commit + tag + push) without explicit user approval.** Use `/publish` to execute this procedure with a mandatory verification gate — it shows the version transition, included changes, and test status before proceeding.

### Step 1: Edit VERSION

Set `VERSION` to the new CalVer version (YYYY.MM.seq).

### Step 2: Update all versioned files

Update `version` in ALL of these files to match `VERSION`:
1. `.claude-plugin/marketplace.json` — top-level `version`
2. `.claude-plugin/marketplace.json` — each plugin entry `version`
3. `plugins/<name>/.claude-plugin/plugin.json` — `version`
4. `packages/cli/package.json` — `version`

### Step 3: Stage and commit

Stage all 4 versioned files and commit with message `chore: bump version to YYYY.MM.seq`.

### Step 4: Tag and push

Tag as `vYYYY.MM.seq`, then push both the commit and the tag. If push fails with 401/403, run `gh auth setup-git` first.

See [[Development#pre-push-checklist]] — typecheck and tests MUST pass before pushing.

## Release Workflow

Pushing a `v*` tag triggers `.github/workflows/release.yml` (see [[Architecture#three-layers]] for how the CLI is built and published):
1. Runs typecheck and tests
2. Builds the CLI
3. Publishes to npm
4. Creates a GitHub Release with auto-generated notes

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `grep` still finds old version | Re-check files from Step 2, ensure all were saved |
| `git push` fails with 401/403 | Run `gh auth setup-git` then retry |
| npm publish fails | Check `packages/cli/package.json` version matches `VERSION` |
| Release workflow fails | Check typecheck + tests pass locally first (`pnpm typecheck && pnpm test`) |
