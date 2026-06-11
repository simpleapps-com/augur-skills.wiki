# Deployment

How code gets from local to production. This page defines the steps that `/submit`, `/stage`, and `/publish` execute. See the `deployment` skill for how these commands read this page.

## Submit

Commit and push to main. This project uses direct push (small team, no PRs required).

1. Run `pnpm typecheck && pnpm test` — MUST pass before pushing
2. Stage changes and commit using [[Development#conventions|conventional commit format]]
3. Run `gh auth setup-git` if credentials are stale
4. Push to main: `git push origin main`

Pushing to main triggers CI (`.github/workflows/ci.yml`): typecheck, lint, test, and build on Node 24 (current Active LTS). CI failure means the push broke something — fix immediately.

## Deploy

**Not applicable — no staging environment.** This project publishes directly from main to production via `/publish`. When run, `/stage` MUST report that there is no staging environment and stop. There is no deploy step to execute.

## Publish

Release to production — bumps version, tags, and pushes. The tag triggers the release workflow which publishes to npm and creates a GitHub Release.

**MUST NOT proceed without explicit user approval at every step.**

### Prerequisites

- All changes committed and pushed to main
- CI passing on main
- `pnpm typecheck && pnpm test` passing locally

### Versioning scheme

CalVer: `YYYY.MM.seq` (e.g., `2026.03.19`). See [[Versioning#versioning-scheme-calver]] for details.

### Steps

1. **Determine new version** — increment `seq` within the current month, or start at `1` for a new month
2. **Bump version** in ALL of these files (MUST match):
   - `VERSION`
   - `.claude-plugin/marketplace.json` (top-level `version` AND each plugin entry `version`)
   - `plugins/<name>/.claude-plugin/plugin.json`
   - `packages/cli/package.json`
3. **Commit**: `chore: bump version to YYYY.MM.seq`
4. **Tag**: `git tag vYYYY.MM.seq`
5. **Push commit and tag**: `git push origin main && git push origin vYYYY.MM.seq`

### What the tag triggers

`.github/workflows/release.yml` runs:
1. Typecheck and test (with coverage)
2. Build the CLI
3. Copy skills into the CLI package (`pnpm prepare-publish`)
4. Publish `@simpleapps-com/augur-skills` to npm
5. Create a GitHub Release with auto-generated notes

### Verification

After pushing the tag:
- Check the GitHub Actions run: `gh run list --repo simpleapps-com/augur-skills --limit 1`
- Verify the npm package: `npm view @simpleapps-com/augur-skills version`
- Verify the GitHub Release exists on the repo

### Troubleshooting

| Problem | Fix |
|---------|-----|
| Tag pushed but nothing published | Check if the commit was also pushed — tag alone is not enough |
| npm publish fails | Check `NPM_TOKEN` secret is valid, check package.json version matches VERSION |
| CI passes but release fails | Release runs separately from CI — check release workflow logs |
| `git push` fails 401/403 | Run `gh auth setup-git` then retry |
