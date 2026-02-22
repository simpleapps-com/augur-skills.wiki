# Development

How to build, test, and release augur-skills. Read this before contributing.

## Tech Stack

| Tool | Purpose |
|------|---------|
| **pnpm** | Package manager + workspaces |
| **TypeScript** | CLI source |
| **tsup** | ESM bundler |
| **vitest** | Testing (100% coverage MUST be maintained) |
| **commander** | CLI parsing |
| **Node 18+** | Runtime |

## Commands

```bash
pnpm install            # Install dependencies
pnpm build              # Build CLI
pnpm test               # Run tests
pnpm test:coverage      # Run tests with coverage
pnpm typecheck          # TypeScript check
pnpm validate-skills    # Validate SKILL.md frontmatter
```

## Deploy / Release

**MUST NOT deploy without explicit user approval.** The user MUST say "deploy" before committing, tagging, or pushing.

"Deploy" means: bump version, commit, tag, push. Full procedure in [[Versioning#version-bump-procedure]].

### Pre-push Checklist

1. `pnpm typecheck && pnpm test` MUST pass
2. `pnpm validate-skills` MUST pass
3. Run `gh auth setup-git` before pushing (handles expired HTTPS credentials)
4. Push with `git push origin main && git push origin vX.Y.Z`

## Conventions

- Commits MUST use conventional format (see [Conventional Commits](https://www.conventionalcommits.org/))
- Tests MUST maintain 100% coverage
- Plugins are static markdown directories, NOT pnpm workspaces
