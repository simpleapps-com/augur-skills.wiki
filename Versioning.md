# Versioning & Release

How to bump versions and deploy. The `VERSION` file is the single source of truth — all other version fields MUST match it.

## Why Manual Versioning?

Plugins are static markdown — no build step, no lockfile changes. Automated version bumps add complexity without value here. The manual 7-step procedure takes under a minute and ensures every version field is intentionally updated.

## Source of Truth

The `VERSION` file at the repo root contains the canonical version. All other version fields MUST match it.

## Versioned Files

All versions MUST stay in sync:

1. `VERSION` — single line, e.g. `0.0.12`
2. `.claude-plugin/marketplace.json` — top-level `version` field
3. `.claude-plugin/marketplace.json` — each plugin entry `version` field
4. `packages/cli/package.json` — `version` field
5. `plugins/<name>/.claude-plugin/plugin.json` — `version` field (all plugins)

`src/index.ts` reads from `package.json` at runtime — no manual update needed.

## Version Bump Procedure

**MUST NOT deploy (commit + tag + push) without explicit user approval.**

### Step 1: Edit VERSION

Set `VERSION` to the new version number.

### Step 2: Find old version strings

```bash
grep -rl '"version": "OLD_VERSION"' --include="*.json" .
```

Update `version` in ALL matched files.

### Step 3: Verify no old versions remain

```bash
grep -rl '"version": "OLD_VERSION"' --include="*.json" .
```

MUST return no results. If any files still contain the old version, go back to Step 2.

### Step 4: Check working tree

Run `git status`. Ask about any unstaged/untracked files beyond the version-bumped files.

### Step 5: Stage and commit

```bash
git add VERSION .claude-plugin/marketplace.json plugins/*/.claude-plugin/plugin.json packages/cli/package.json
git commit -m "chore: bump version to X.Y.Z"
```

### Step 6: Tag

```bash
git tag vX.Y.Z
```

### Step 7: Push commit and tag

```bash
gh auth setup-git
git push origin main && git push origin vX.Y.Z
```

**Note**: If `git push` fails with 401/403, run `gh auth setup-git` first.

## Release Workflow

Pushing a `v*` tag triggers `.github/workflows/release.yml`:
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
