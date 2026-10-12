# Testing

How to verify a change to augur-skills actually works. `/verify` walks this page.

This repo has no browser UI, so there is no Chrome E2E pass. The equivalent risk lives elsewhere: the product is **markdown that other agents load**, and broken markdown fails silently. A malformed skill does not crash, it just never triggers, and nobody notices for weeks. The checks below exist to make that failure loud.

## Test Tiers

| Tier | Command | Covers | Runtime |
|------|---------|--------|---------|
| 1. Structure | `pnpm quality` | Format, lint, type-check, knip (dead code), `pnpm test` (the validator's own tests, 100% coverage required), and `pnpm validate`: frontmatter, naming, token budgets, `Skill()` references, version sync, rule drift | Seconds |
| 1b. Mods | `claude plugin validate --strict plugins/<mod>`, `claude plugin test plugins/<mod>`, and `pnpm exec tsc -p plugins/<mod>/tsconfig.json --noEmit` (after `claude --plugin-dir` has generated the API types) | A mod plugin's manifest, hooks, API calls, its `*.test.ts`, and its types against the real `claude-code` API | Seconds |
| 2. Install | Manual, see below | The artifact works in a real Claude Code session | Minutes |

Tier 1 runs in CI and in the lefthook pre-push hook. Tier 1b runs only locally: CI has no Claude Code, so it MUST be run by hand after any change under a mod plugin (today `simpleapps-statusline`). Tier 2 does not run anywhere automatically, which makes it the tier most worth doing by hand before a release.

`scripts/validate.mjs` and each mod have unit tests. `pnpm test` enforces 100% coverage on `scripts/`. `claude plugin test` reports no coverage, so a mod's tests MUST cover each fallback path by hand (no reading yet, failed command, cached value, non-GitHub remote, error reply). There is no build; the TypeScript CLI that carried the old tiers 2 through 4 was removed along with the npm channel.

## Tier 1 checklist: structure

Run `pnpm quality`. It MUST pass, ending with `pnpm validate` printing `PASS`. The full list of what it enforces is in [[Development#pnpm-validate]]. When it fails, fix the source; MUST NOT edit the validator to make a failure go away.

Beyond what the validator can check automatically, verify by hand after editing a skill:

- [ ] The `description` leads with the trigger use case, not the skill's mechanics. Truncation cuts from the end (see [[Skill-Format#description-format]])
- [ ] Any behavioural claim about Claude Code (a settings key, a frontmatter field, a tool name) was verified against the current docs, not recalled. See the `claude-code-docs` skill and [[Plugin-Capabilities#platform-facts-the-skills-depend-on]]
- [ ] No always-loaded rule pins tool availability to a version ("X removed in 2.1.N"). State the condition instead ("if Grep is in your tool list"). A version-pinned claim goes stale silently and keeps steering every synced project
- [ ] Every directive sentence uses an RFC 2119 keyword. Soft directives are silently downgraded by the agents reading them
- [ ] A rule edit was made in `plugins/<plugin>/rules/` first, then copied to `.claude/rules/`. The reverse order passes validate but makes the plugin copy stale

`pnpm validate` does NOT cover `plugins/<plugin>/output-styles/`. Output style frontmatter (`name`, `description`, `keep-coding-instructions`) MUST be checked by hand until the validator grows a pass for it.

## Tier 2 checklist: install smoke test

The one path no automated check covers: does the published artifact actually load? Run this before a release, and after any change to the plugin directory layout.

- [ ] `/plugin marketplace add simpleapps-com/augur-skills` succeeds
- [ ] `/plugin install simpleapps@augur-skills` succeeds
- [ ] `/skills` lists the simpleapps skills with their descriptions intact, not truncated
- [ ] A representative slash command (`/guide`) runs and produces its expected output
- [ ] A skill auto-triggers from a natural request, without being invoked by name. This is the check that catches a description that reads well but does not match how anyone actually asks
- [ ] An output style appears in `/config` and applies when selected

### Testing an unreleased change

The installed plugin is the last released version, cached under `~/.claude/plugins/`. A session started normally runs that copy, not the working tree. To exercise an edited command or skill before release, start Claude Code in a scratch project folder with `claude --plugin-dir <path-to>/repo/plugins/simpleapps`. A layout-changing command such as `/project-init` MUST be tested in a scratch folder and MUST NOT be tried first on a real project.

## Known Failure Patterns

Recorded as they are found, so the next agent recognises them on sight.

| Symptom | Cause |
|---------|-------|
| Skill installed but never auto-triggers | Its description was dropped from the listing budget, or the description describes mechanics instead of triggers. See [[Skill-Format#description-and-listing-budget]] |
| `pnpm validate` fails only after a version bump | A `version` field was missed. `marketplace.json` holds two kinds: one top level, plus one per plugin entry. Missing the per-entry one is the common case |
| `pnpm validate` reports rule drift right after editing a rule | The edit landed in `.claude/rules/` instead of the canonical `plugins/<plugin>/rules/` |
| CI fails on install while everything passes locally | `pnpm-lock.yaml` is stale. CI uses `--frozen-lockfile` (see [[Deployment#submit]]) |
| Tag pushed, nothing released | The commit was not pushed. The tag alone does not carry the code |
| An edited command still behaves like the old version | The session is running the installed, cached plugin, not the working tree. See [[#testing-an-unreleased-change]] |
| A `tmp/commit-msg.txt` shows up in `git status` of `repo/` or `wiki/` | A `git -C` command was given `tmp/` instead of `../tmp/`, which resolves inside the repo. See [[Development#conventions]] |
| A `bin/` script gives "permission denied" or `which` cannot find it | It was committed as mode 100644. Fix with `git update-index --chmod=+x <file>`; `git ls-files -s plugins/<plugin>/bin` shows the committed modes. `pnpm validate` does not check modes |
| A settings write fails with "Unrecognized field: additionalDirectories" | The key was written at the top level; it MUST nest under `permissions` (see [[Plugin-Capabilities#platform-facts-the-skills-depend-on]]) |
| Teammates stop getting notified on a Basecamp todo after an agent comments | Basecamp 2 resets a todo's subscribers to just the commenter when a comment is posted with `content` only (undocumented). The hosted server reads the todo's `subscribers[].id` first and sends them; the retired local `mcp/basecamp.py` does not. Check the session is on the hosted server (see [[Architecture#mcp-servers]]) |
| A skill lists "all" todos or messages but misses some | The hosted Basecamp server returns one page (50 records) per call. The caller MUST follow `more: true` with `page + 1` |
| A `.claude` link appears inside `repo/.claude/` after re-linking | `ln -sf repo/.claude .claude` was run while `.claude` was already a symlink to a directory, so `ln` created the new link inside the target. `unlink .claude` first, then `ln -s` (no `-f`); `/project-init` step 5b does this |
| `git status` keeps showing `.claude/settings.local.json` as changed after the per-user settings migration | The file was tracked by git before the switch to `settings.<login>.json`; `.gitignore` does not untrack it. Run `git -C repo rm --cached .claude/settings.local.json` once |
| A skill's guidance contradicts another skill's | Two skills were edited in separate sessions. Cross-check any shared convention (git safety, Bash rules, `gh` flags) across every skill that repeats it |

## Adding to This Page

Testing knowledge is cumulative. When a session surfaces a new edge case, failure pattern, or verification step, add it here in the same session, while the detail is still exact. `/wiki-curate` MUST fold session testing knowledge into this page. A pattern that cost an hour to diagnose and was never written down will cost an hour again.
