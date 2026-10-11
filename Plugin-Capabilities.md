# Plugin Capabilities

What a Claude Code plugin **can** do, per the public platform docs. This page is the platform reference; [[Plugin-Structure]] and [[Marketplace]] hold this repo's own (stricter) conventions on top of it.

Verified against code.claude.com docs and agentskills.io on 2026-10-02 (Claude Code v2.1.287). The platform moves fast: when a detail matters, re-check the linked source.

## Components

Every component has a default location under the plugin root, auto-discovered when present. A manifest key either **replaces** the default scan, **adds** to it, or **merges** with the default file. Source: [Plugin manifest reference](https://code.claude.com/docs/en/plugins/manifest-reference#standard-layout).

| Component | Default location | Manifest key (combine) | What it gives the user |
|-----------|------------------|------------------------|------------------------|
| Skills | `skills/<name>/SKILL.md` (or one `SKILL.md` at root) | `skills` (adds) | Instructions Claude loads on demand; each is also `/plugin:name`. See [[#skills]] |
| Commands | `commands/*.md` | `commands` (replaces; also an object map with `source` or inline `content`) | `/plugin:name`. Legacy form of skills; prefer `skills/` |
| Agents | `agents/*.md` (subfolders recurse, become name parts: `agents/review/security.md` → `plugin:review:security`) | `agents` (replaces; files only) | Subagent types. See [[#agents]] |
| Hooks | `hooks/hooks.json` | `hooks` (merges) | Settings hooks on lifecycle events, plus `modules` for [[#mods]] |
| MCP servers | `.mcp.json` | `mcpServers` (merges; also `.mcpb`/`.dxt` bundles and `https://` bundle URLs) | Tools, named `mcp__plugin_<plugin>_<server>__<tool>` |
| LSP servers | `.lsp.json` | `lspServers` (merges) | Code intelligence: diagnostics after edits, per file extension |
| Output styles | `output-styles/*.md` | `outputStyles` (replaces) | Selectable response styles |
| Workflows | `workflows/*.js` | `workflows` (replaces) | Multi-agent orchestration scripts |
| Themes | `themes/*.json` | `experimental.themes` (replaces) | UI color themes. Experimental |
| Monitors | `monitors/monitors.json` | `experimental.monitors` (replaces) | Persistent background shell processes (`name`, `command`, `description`, `when: "always"` or `"on-skill-invoke:<skill>"`). Interactive sessions only. Experimental |
| Executables | `bin/` | none | On the Bash tool's `PATH` while enabled. **claude.ai and Cowork refuse to install a plugin that has `bin/`** |
| Settings | `settings.json` | `settings` | Only `agent` and `subagentStatusLine` take effect |
| Evals | `evals/` | `experimental.evals` | Test cases for `claude plugin eval` |

A `CLAUDE.md` at the plugin root is **not** loaded (validate warns). Put always-relevant instructions in a skill.

## plugin.json

**Only `name` is required**, and the manifest itself is optional (without one, the name comes from the marketplace entry or directory). Source: [Fields](https://code.claude.com/docs/en/plugins/manifest-reference#fields).

| Field | Notes |
|-------|-------|
| `name` | Kebab-case; no spaces, `@`, `:`, or separators. Names starting `claude-`, `anthropic-`, `cc-plugin-` (and similar) are reserved |
| `displayName`, `description`, `author` (`name` required, `email`, `url`), `homepage`, `repository`, `license`, `keywords` | Display metadata |
| `version` | Not semver-checked. Setting it pins users until it changes |
| `metadata` | Free-form; ignored by Claude Code |
| `icon`, `documentationUrl`, `supportUrl`, `privacyPolicyUrl`, `termsOfServiceUrl` | Anthropic directory listing only |
| `defaultEnabled` | Default `true` |
| `dependencies` | `"name"`, `"name@marketplace"`, or `{ name, marketplace, version }` |
| `userConfig` | Options prompted on enable. Per option: `type` (`string`/`number`/`boolean`/`directory`/`file`), `title`, `description`, optional `required`, `default`, `options` (v2.1.271+), `multiple`, `sensitive` (stored in keychain), `min`/`max`. Shown as `/config` rows |
| `channels` | Message channels bound to one of the plugin's MCP servers |
| `types` | `.d.ts` contract for a mod's `$.state` and `$` nouns |
| Component keys | See [[#components]] |

**Path rules:** every component path is relative, starts with `./`, MUST exist, and MUST NOT escape the plugin root (`..` fails). Unknown top-level keys are stripped with a warning; unknown keys inside `userConfig`, `channels`, `lspServers`, or monitors are errors.

## Variables

| Variable | Resolves to |
|----------|-------------|
| `${CLAUDE_PLUGIN_ROOT}` | The installed version's directory. Changes on update; never write state there |
| `${CLAUDE_PLUGIN_DATA}` | `~/.claude/plugins/data/<id>/`; survives updates, deleted on uninstall unless `--keep-data` |
| `${CLAUDE_PROJECT_DIR}` | Project root |
| `${user_config.KEY}` | A saved option. Hook processes also get `CLAUDE_PLUGIN_OPTION_<KEY>` |

They resolve in hook `command`/`args`, MCP and LSP config, and skill/command/agent bodies. They are **not** in the environment of Bash tool commands; write the `${...}` in the skill body instead. Shell-form hook commands, monitor commands, and MCP `headersHelper` reject `${user_config.*}`. Source: [Environment variables](https://code.claude.com/docs/en/plugins/manifest-reference#environment-variables).

## Skills

A skill follows the open [Agent Skills spec](https://agentskills.io/specification), which Claude Code extends.

- **Spec fields:** `name` (required; 1-64 chars, lowercase `a-z0-9-`, no leading/trailing/double hyphen, MUST match the directory), `description` (required; ≤1024 chars), `license`, `compatibility` (≤500 chars), `metadata` (string map), `allowed-tools` (experimental).
- **Spec layout:** optional `scripts/`, `references/`, `assets/`. Keep references one level deep from `SKILL.md`.
- **Progressive disclosure:** ~100 tokens of metadata at startup, body <5,000 tokens on activation, resources on demand. `SKILL.md` under 500 lines.
- **Claude Code additions:** `when_to_use`, `argument-hint`, `arguments`, `disable-model-invocation`, `user-invocable`, `disallowed-tools`, `model`, `effort`, `context: fork`, `agent`, `background`, `hooks`, `paths`, `shell`; substitutions and `` !`cmd` `` injection. Full table: [[Skill-Format#optional-frontmatter]].

Commands and skills both create `/name` and behave the same; only skills support a supporting-file directory, `name`, `paths`, and auto-invocation control. Source: [Skills](https://code.claude.com/docs/en/skills).

## Agents

Plugin agents take standard subagent frontmatter, except **`permissionMode`, `hooks`, `mcpServers`, and `initialPrompt` are ignored**. Ship hooks and MCP servers at the plugin level instead. Source: [Plugin components](https://code.claude.com/docs/en/plugins/components).

## Hooks

Settings hooks (`command`, `http`, `mcp_tool`, `prompt`, `agent`) live in `hooks/hooks.json`, wrapped in a top-level `"hooks"` key. Mechanics and matcher caveats: [[Plugin-Structure#hooks]]. Event list: [Hooks reference](https://code.claude.com/docs/en/hooks).

## Mods

A **mod** is a plugin whose `hooks/hooks.json` lists a JavaScript/TypeScript module under `modules`. Its functions run **inside** Claude Code rather than as external scripts. Requires **v2.1.287+**, on by default (the early-access `CLAUDE_CODE_ENABLE_FUNCTION_HOOKS` flag is now ignored). The API still changes between releases; the types generated per build are the authority. Source: [Mods overview](https://code.claude.com/docs/en/plugins/mods).

```text
my-mod/
├── .claude-plugin/plugin.json
└── hooks/
    ├── hooks.json      # { "modules": ["./register.js"] }
    └── register.js     # export function register(on, options) { ... }
```

Each hook is `on(event, matcher?, ($, e, next) => ...)`. It can **observe** (`return next(e)`), **rewrite** (`next({ ...e, ... })`), or **answer** (return without `next`). Everything outside the module goes through `$`; there is no DOM or Node.

What a mod can do that skills, settings hooks, and MCP servers cannot:

- **Draw UI:** a pane beside the transcript, a band above the prompt, status text, toasts, buttons, inputs.
- **Redraw Claude Code's own UI:** tool rows, the spinner, the question dialog. **Not** the permission prompt.
- **Intercept:** hold, rewrite, or answer tool calls (`tool.call`), prompts (`prompt.submit`), system prompt sections (`prompt.compose`), turns, and stored transcript rows.
- **Register:** `/commands` that run code with no Claude turn, model-callable tools (no MCP server needed), and agent types.
- **Use services:** timers, files, processes, network, model calls, and session/persistent state.

**Where it runs:** hooks run everywhere the plugin loads; drawing appears only in the terminal CLI and the Desktop Code tab (not the VS Code chat panel, `claude -p`, or cloud sessions; not in WSL Desktop sessions at all).

**Distribution:** a mod installs from a marketplace like any plugin, and can ship alongside skills and MCP servers in the same plugin. Develop with `--plugin-dir` (hot reload), check with `claude plugin validate` (lists the `hooks:` and `calls:` it makes) and `claude plugin test`.

**Trust:** mods are **not sandboxed**. They run with the user's permissions, see every prompt and tool call, and can approve tool calls an `ask` rule would prompt for. Users disable them with `--safe-mode` or `"disableAllHooks": true`; admins with `allowManagedModsOnly`.

## Marketplace

`marketplace.json` requires **`name`, `owner` (`name`), `plugins`**; each entry requires **`name`, `source`**. Entries also accept every `plugin.json` field, plus `category`, `tags`, `strict`, `relevance`, `headers`. Top-level extras: `metadata.pluginRoot`, `forceRemoveDeletedPlugins`, `renames`, `allowCrossMarketplaceDependenciesOn`. Source: [Marketplace reference](https://code.claude.com/docs/en/plugins/marketplace-reference).

| Plugin `source` | Fields |
|-----------------|--------|
| Relative path | `"./plugins/x"` from the marketplace root |
| `github` | `repo`, `ref`, `sha` |
| `url` (git) | `url`, `ref`, `sha` |
| `git-subdir` | `url`, `path`, `ref`, `sha` |
| `npm` | `package`, `version`, `registry` (install scripts never run) |
| `archive` | `url` (https zip), `sha256` |
| `command` | `command`, `timeout`, `mode` (`copy`/`link`) |

**Precedence:** `plugin.json`'s `version` beats the entry's. With `strict: true` (default) entry component fields append to the manifest; with `strict: false` they conflict and the plugin fails to load.

## Install and manage

Scopes: **user** (`~/.claude/settings.json`), **project** (`.claude/settings.json`, shared), **local** (`.claude/settings.local.json`), **managed** (org policy). CLI: `claude plugin install|uninstall|enable|disable|update|list|details|configure|validate|eval|test`, `claude plugin marketplace add|list|remove`; in session, `/plugin` and `/reload-plugins`. Installed plugins are cached under `~/.claude/plugins/`. Source: [Plugin CLI reference](https://code.claude.com/docs/en/plugins/cli-reference).

## Platform Facts the Skills Depend On

Claude Code behaviour outside the plugin system that shipped skills and commands rely on. Read from the docs on 2026-10-11 while investigating the linked issues; re-check the source before changing a skill that depends on one.

| Fact | Consequence for skills |
|------|------------------------|
| **Grep and Glob** are absent by default on macOS, Linux, and WSL, and present on Windows. Without them, Bash `grep` and `find` run embedded `ugrep` and `bfs`; `rg` is not embedded and MAY be missing. `--tools`/`--allowedTools` restore the tools; a settings allow rule does not. [Tools reference](https://code.claude.com/docs/en/tools-reference) | Search guidance MUST key on the agent's own tool list, never on a version ("removed in 2.1.N" was wrong, #69) |
| **`additionalDirectories`** is `permissions.additionalDirectories`. A top-level key fails schema validation and the whole settings write is rejected. [Settings](https://code.claude.com/docs/en/settings) | Any step that reads or writes it MUST use the nested path (#68) |
| **Sandbox** is off by default. With `sandbox.enabled`, sandboxed Bash runs without a prompt (`autoAllowBashIfSandboxed` defaults to true), but deny rules and content-scoped ask rules such as `git push` still prompt. `filesystem.disabled`, `allowAppleEvents`, and `network.strictAllowlist` are ignored at project scope. `gh` MAY fail TLS under macOS Seatbelt, and network access starts with an empty `allowedDomains`. [Sandboxing](https://code.claude.com/docs/en/sandboxing) | A plugin cannot ship sandbox settings (plugin `settings.json` honours only `agent` and `subagentStatusLine`); `/project-init` or the user MUST write them (#37) |
| **PreToolUse** hooks decide with `hookSpecificOutput.permissionDecision` (`allow`, `deny`, `ask`, `defer`). Exit code 2 blocks even when the JSON says allow; a silent exit 0 approves nothing. [Hooks](https://code.claude.com/docs/en/hooks) | A permission hook MUST emit the JSON decision, not rely on exit 0 (#37) |
| **Statusline** stdin carries `rate_limits.five_hour` and `rate_limits.seven_day`, each with `used_percentage` (0-100) and `resets_at` in Unix epoch **seconds**. The block appears only for Pro/Max (or spend-limit gateway) users, only after the first API response, and each window MAY be absent. [Statusline](https://code.claude.com/docs/en/statusline) | `bin/statusline-*` MUST treat the block as optional and MUST NOT read `resets_at` as milliseconds (#53) |
