# Plugin Structure

How to create a plugin. A plugin is a directory under `plugins/` that bundles related skills, commands, and agents.

This page is **this repo's conventions**, which are stricter than the platform. For everything the platform supports (LSP servers, monitors, themes, workflows, `userConfig`, mods, and more), see [[Plugin-Capabilities]].

## Why This Structure?

Each directory type serves a distinct purpose in how Claude Code loads and uses content:

- **`skills/`**: loaded when Claude detects a matching task. The description in SKILL.md frontmatter drives skill selection. Skills also create `/slash-commands`; the platform now treats skills and commands equivalently.
- **`commands/`**: also creates `/slash-commands`. Functionally identical to skills, both paths work. Skills are the recommended path for new work; existing commands keep working.
- **`agents/`**: subagent definitions spawned via the Agent tool for parallel or isolated work. *(Directory exists but is empty; no plugin ships an agent yet.)*
- **`references/`**: supporting content that skills load on demand. Keeps SKILL.md files lean while providing deep context when needed. The same pattern works inline: any `.md` file alongside SKILL.md (referenced from it) loads only when Claude reads it. See [[Skill-Format#content]] on progressive disclosure. *(`references/` directory documented for future use, not yet active in any plugin.)*
- **`hooks/`**: event handlers the harness fires on lifecycle events, and the module list that makes a plugin a mod. `simpleapps-statusline` uses it for its mod; no plugin ships a settings hook yet. See [[#hooks]] for the mechanics.
- **`rules/`**: rule templates synced into project `repo/.claude/rules/` by `/project-init`. Rules are always loaded into context, so they enforce baseline guardrails without depending on a skill being invoked. A rule SHOULD be a lightweight trigger that invokes a full skill for detail (see [[Skill-Format#rules--skills-two-layer-pattern]]). **Rules are plain markdown with NO YAML frontmatter.** Because they load unconditionally, `description`/`globs` (the Cursor `.mdc` conditional-attach convention) have no effect here and are forbidden; `scripts/validate.mjs` enforces this. Run `ls plugins/simpleapps/rules/` for the current set. Every rule is paid on every prompt, so a new rule MUST justify that standing cost.

Separating these concerns means Claude loads only what's relevant to the current task, keeping context windows efficient.

## Directory Layout

Each plugin MUST have this structure:

```
plugins/<name>/
├── .claude-plugin/
│   └── plugin.json          # REQUIRED: name, description, version
├── skills/                   # At least one of: skills/, agents/, commands/
│   └── <skill-name>/
│       └── SKILL.md
├── commands/                 # Optional: markdown slash commands
├── agents/                   # Optional: subagent definitions
├── hooks/                    # Optional: event handlers
├── references/               # Optional: reference materials for skills
├── rules/                    # Optional: rule templates synced to projects
├── output-styles/            # Optional: output style markdown files
├── .mcp.json                 # Optional: MCP server definitions
├── mcp/                      # Optional: MCP server implementations
├── bin/                      # Optional: executables on the Bash tool's PATH
└── README.md                 # Optional
```

## Requirements

- Each plugin MUST have `.claude-plugin/plugin.json` with `name`, `description`, `version` (repo convention; the platform requires only `name`)
- Each plugin MUST have at least one of: `skills/`, `agents/`, `commands/`
- Each skill MUST have a `SKILL.md` file (see [[Skill-Format#required-frontmatter]])

## plugin.json

```json
{
  "name": "my-plugin",
  "description": "What this plugin provides",
  "version": "YYYY.MM.seq"
}
```

The `version` MUST match the `VERSION` file at the repo root. See [[Versioning#source-of-truth]].

### Optional Fields

| Field | Type | Purpose |
|-------|------|---------|
| `author` | object | `name` and `email` of the plugin author |

The platform accepts many more (`displayName`, `dependencies`, `userConfig`, component path overrides, etc.). See [[Plugin-Capabilities#pluginjson]].

## Naming Conventions

- Plugin directory name = plugin identifier
- Skill directory name = skill identifier
- Skills are namespaced as `plugin-name:skill-name`
- All identifiers MUST use kebab-case

## Creating a New Plugin

1. Create `plugins/<name>/` directory
2. Add `.claude-plugin/plugin.json` with name, description, version
3. Add at least one skill: `skills/<skill-name>/SKILL.md` (see [[Skill-Format#example]])
4. Register in `.claude-plugin/marketplace.json` (see [[Marketplace#plugin-entry-fields]])
5. Run `pnpm validate` to verify

## Optional Directories

| Directory | Purpose |
|-----------|---------|
| `commands/` | Markdown slash command files (e.g., `commit-message.md`) |
| `agents/` | Subagent definition files (placeholder, not yet used) |
| `hooks/` | `hooks.json` declaring event handlers or mod `modules` (see [[#hooks]]). Used by `simpleapps-statusline` |
| `references/` | Reference materials consumed by skills at runtime *(not yet active)* |
| `rules/` | Rule templates synced into projects by `/project-init` (see [[Skill-Format#rules--skills-two-layer-pattern]]). Always loaded, enforcing baseline guardrails. Repo convention, not a platform component |
| `output-styles/` | Output style markdown files (`goldilocks.md` etc.), selectable via `/output-style` |
| `.mcp.json` | MCP server definitions. Local (stdio) servers use `${CLAUDE_PLUGIN_ROOT}` paths; hosted servers use `"type": "http"` and a `url` (e.g., `augur-api`) |
| `mcp/` | Local MCP server implementations. Repo convention; the platform only reads `.mcp.json`. `simpleapps` keeps the retired `basecamp.py` here, unused since the plugin moved to hosted servers |
| `bin/` | Executables on the Bash tool's `PATH` while the plugin is enabled. Its presence blocks install via claude.ai and Cowork |

## Hooks

No plugin in this repo ships settings hooks yet. `simpleapps-statusline` uses `hooks/hooks.json` only to load a mod module (see **Mods** below). The mechanics are recorded here so the first settings hook does not start from research.

A hook is a **deterministic trigger**. The harness fires it on an event and the model has no say. That makes hooks the only way to guarantee an action on every occurrence of something. A rule guarantees only presence in context, which is a weaker thing (see [[Architecture#context-efficiency]]).

**Location.** `hooks/hooks.json` in the plugin root, or inline in `plugin.json`.

**Types.** `command` (shell script), `prompt` (evaluate a prompt with an LLM), `agent` (agentic verifier with tools, experimental), `http` (POST the event JSON to a URL), and `mcp_tool` (call a tool on a configured MCP server). `prompt` and `agent` take `$ARGUMENTS` as the placeholder for the hook input JSON.

**`type: "prompt"` needs no script.** It is the type that fits this repo: a hook ships as JSON next to markdown, adding no executable. A `command` hook costs a script plus a runtime to execute it.

**Matchers are not universal.** `PreToolUse` and `PostToolUse` match on tool name. `UserPromptSubmit`, `Stop`, `PostToolBatch`, and others accept no matcher and fire on every occurrence; a `matcher` field added to them is silently ignored. A hook on an unmatched event pays its cost every turn, so an LLM-evaluated hook there MUST justify running unconditionally.

**Blocking.** Exit code 2 blocks. On `UserPromptSubmit` it erases the prompt; on `Stop` it prevents the turn ending and continues the conversation. The docs describe no circuit breaker for a `Stop` hook that keeps blocking, so a subjective pass/fail condition there risks wedging the session.

**Choosing the event.** A check needs a comparison target. `Stop` receives `last_assistant_message`, which is the final response text and nothing else, so it can verify the shape of a report but cannot detect work that was never done. Put that kind of check where the criteria already exist (see [[Development#workflow-commands]]), not in a hook.

**Mods.** The same `hooks/hooks.json` MAY list a JS/TS module under `modules`, making the plugin a mod: in-process functions that can draw UI and intercept events. See [[Plugin-Capabilities#mods]]. This repo's conventions, from `simpleapps-statusline`:

- A mod MUST be its own plugin, so users can disable it without losing the skills.
- Layout: `.claude-plugin/plugin.json` (with `types` when it keeps `$.state`), `hooks/hooks.json`, `hooks/register.tsx`, `types/index.d.ts`, `tests/*.test.ts`, `README.md`.
- `claude plugin validate --strict`, `claude plugin test`, and a `tsc` run against the generated types MUST pass before pushing (see [[Testing#test-tiers]]). CI does not run them; in CI, `pnpm quality` only lints and formats a mod, and `pnpm validate` only checks its version. `claude plugin test` does not type-check, so test stubs drift from the real API silently without the `tsc` run.
- A drawn row SHOULD use `flexWrap="wrap"` with `flexShrink={0}` parts, so a narrow terminal moves whole parts down instead of splitting words. A resize redraws a moment later; capture after a short wait when checking it in tmux.
- The `atom` key's `plugin` and the `PluginState` key MUST equal the plugin `name`.
- The API types Claude Code generates under `--plugin-dir` (`.claude-plugin/types/`, `tsconfig.json`) are gitignored. Without them the editor reports `Cannot find module 'claude-code'`; that is not a defect. Tests import the mod without the `.tsx` extension (`../hooks/register`), which the generated tsconfig requires.
- Give the mod a text `/command` that prints what it draws, so `claude -p "/<command>"` can check it.

Reference: [Hooks](https://code.claude.com/docs/en/hooks), [Plugins](https://code.claude.com/docs/en/plugins-reference).
