# Versioning & Release

How to bump versions and deploy. The `VERSION` file is the single source of truth — all other version fields MUST match it.

## Source of Truth

The `VERSION` file at the repo root contains the canonical version. All other version fields MUST match it.

## Versioned Files

All versions MUST stay in sync:

1. `VERSION` — single line, e.g. `0.0.11`
2. `.claude-plugin/marketplace.json` — top-level `version` field
3. `.claude-plugin/marketplace.json` — each plugin entry `version` field
4. `packages/cli/package.json` — `version` field
5. `plugins/<name>/.claude-plugin/plugin.json` — `version` field (all plugins)

`src/index.ts` reads from `package.json` at runtime — no manual update needed.

## Version Bump Procedure

**MUST NOT deploy (commit + tag + push) without explicit user approval.**

### Step 1: Update VERSION file

Update the `VERSION` file to the new version number.

### Step 2: Update all matching files

Search for files still containing the old version:

```bash
grep -rl '"version": "OLD_VERSION"' --include="*.json" .
```

Update `version` in ALL matched files.

### Step 3: Verify

```bash
grep -rl '"version": "OLD_VERSION"' --include="*.json" .
```

SHOULD return no results.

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
