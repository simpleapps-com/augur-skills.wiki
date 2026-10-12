# Deployment

How code gets from local to production. This page defines the steps that `/submit`, `/stage`, and `/publish` execute. See the `deployment` skill for how these commands read this page.

## Submit

Commit and push to main. This project uses direct push (small team, no PRs required).

1. Run `pnpm quality` (format, lint, typecheck, knip, tests, `pnpm validate`). It MUST pass before pushing; `pnpm validate` catches the markdown-side breakage nothing else can see (see [[Development#pnpm-validate]]). After a mod change, the local mod checks MUST pass too (`claude plugin validate --strict`, `claude plugin test`, `tsc`; see [[Testing#test-tiers]]); CI does not run them
2. Stage changes and commit using [[Development#conventions|conventional commit format]]
3. Run `gh auth setup-git` if credentials are stale
4. Push to main: `git push origin main`

The lefthook pre-push hook re-runs `pnpm quality` and rejects the push locally if it fails.

Pushing to main triggers CI (`.github/workflows/ci.yml`): `pnpm install --frozen-lockfile` and `pnpm quality` on Node 24. CI failure means the push broke something. Fix it immediately.

`--frozen-lockfile` means a stale `pnpm-lock.yaml` fails CI even when everything passes locally. After any dependency change, run `pnpm install` at the repo root and commit the updated lockfile in the same commit.

## Deploy

**Not applicable: no staging environment.** This project publishes directly from main to production via `/publish`. When run, `/stage` MUST report that there is no staging environment and stop. There is no deploy step to execute.

## Publish

Release to production. Bumps version, tags, and pushes. The tag triggers the release workflow, which creates a GitHub Release. Plugin consumers install from the marketplace; there is no npm package (see [[Architecture#distribution]]).

**MUST NOT publish unless the user invoked `/publish` or said "publish".** That invocation is the approval for every step below; the agent MUST NOT ask for a second confirmation. It stops only when a prerequisite or check fails.

### Prerequisites

- All changes committed and pushed to main
- CI passing on main
- `pnpm quality` passing locally (the pre-push hook runs it, so a failure rejects step 5)

### Versioning scheme

CalVer: `YYYY.MM.seq` (e.g., `2026.03.19`). See [[Versioning#versioning-scheme-calver]] for details.

### Steps

1. **Determine new version**: increment `seq` within the current month, or start at `1` for a new month. CalVer fixes the answer, so the agent MUST NOT ask for it
2. **Bump version** in ALL of these files (MUST match):
   - `VERSION`
   - `.claude-plugin/marketplace.json` (top-level `version` AND each plugin entry `version`)
   - `plugins/<name>/.claude-plugin/plugin.json` for EVERY plugin (`simpleapps` and `simpleapps-statusline`)

   Run `pnpm validate` after editing. It fails on any field that did not get bumped, which is the whole reason the check exists.
3. **Commit**: `chore: bump version to YYYY.MM.seq`
4. **Tag**: `git tag vYYYY.MM.seq`
5. **Push the commit**: `git push origin main`
6. **Push the tag**: `git push origin vYYYY.MM.seq`

Steps 5 and 6 MUST be two separate commands. `&&` is a denied operator under `simpleapps:bash-simplicity` and will stall the release on a permission prompt.

### What the tag triggers

`.github/workflows/release.yml` runs:
1. `pnpm validate`
2. Create a GitHub Release with auto-generated notes

### Verification

After pushing the tag:
- Check the GitHub Actions run: `gh run list --repo simpleapps-com/augur-skills --limit 1`
- Verify the GitHub Release exists on the repo: `gh release list --repo simpleapps-com/augur-skills --limit 1`

### Troubleshooting

| Problem | Fix |
|---------|-----|
| Tag pushed but no Release appears | Check if the commit was also pushed. The tag alone is not enough |
| CI passes but release fails | Release runs separately from CI. Check the release workflow logs |
| `git push` fails 401/403 | Run `gh auth setup-git` then retry |
