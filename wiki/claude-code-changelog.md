# Claude Code changelog — reviewed for the plugin
> last-verified: 2026-12-01
> last-verified: 2026-11-23

**Last changelog version reviewed: 2.1.333** (2.1.321 to 2.1.330 read on 2026-11-23; 2.1.331 and Claude Ship on 2026-11-24; 2.1.332 and 2.1.333 on 2026-12-01). Installed version at that check: 2.1.329. No model newer than Fable 5.2 named.

Source: https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md. At the start of each session, read only the entries after the version above, then update this page (see `CLAUDE.md`).

Impact: `adopt` (use it now) · `adapt` (change the plugin) · `watch` (may matter later) · `no impact`.

## Reviewed entries

| Version | Change | Impact | Notes |
|---|---|---|---|
| 2.1.333 | Claude can stop one running agent of a workflow while the others continue; messaging a workflow agent no longer starts a second copy | no impact | The loops return per-agent results; a stopped agent reads as a failed step |
| 2.1.333 | `claude plugin validate` lists the commands and servers a plugin's files name (`Runs`) | no impact | Informational |
| 2.1.333 | Fixed: rules, skills, commands and agents with Windows line endings ignored their header when it held an unquoted colon or glob | no impact | The generated rules quote their `paths:` globs; the plugin's files are stored LF |
| 2.1.333 | Fixed: a plugin skill name ran a different skill when two folders had the same name; command hooks start faster under Git Bash | no impact | One name per component already (DEC-017) |
| 2.1.332 | Mod API additions (events, state, process options); no change to plugin commands, skills, agents or hooks | no impact | |
| 2.1.331 | `optionalDependencies` in plugin manifests: plugins installed with this one that can be disabled or uninstalled on their own | watch | The two companion plugins (`interfaces`, `web-design-skills`) are really optional (design-studio continues without them). Candidate to move from `dependencies`; needs 2.1.331 to validate (installed here: 2.1.329) |
| 2.1.331 | Managed `extraKnownMarketplaces` auto-update by default from 2026-11-30; a partial plugin folder after a failed update no longer loads | no impact | |
| 2.1.331 | Code Mode on Bedrock, Vertex, Foundry in terminal sessions | no impact | `/setup-check` item 10 already names the user-settings switch |
| 2.1.330 | Claude Ship (article 2026-11-23, docs `code.claude.com/docs/en/claude-ship`, `ship-command`, `pr-steward`, `approvals`): `/ship` (skill `ship-local`: commit, push, open the PR, `/code-review`, watch; the user merges) and `/steward`, typed by the user only, CLI, GitHub, `gh` 2.63+; PR Steward (cloud, Team and Enterprise, pushes fixes, reads `.claude/skills/steward/SKILL.md`); Claude Approvals (`.claude/approvals.yml`, classifiers in `.claude/classifiers/`) | adapt | v4.1.3, DEC-027; see "Claude Ship" under Candidates. `/ship` runs locally, so the secrets guard and the destructive-command guard still judge its git calls |
| 2.1.330 | `claude plugin install --json` gains fields; `/mcp` groups plugin servers | no impact | |
| 2.1.329 | `/code-review` reports only bugs and CLAUDE.md violations; cleanups moved to `/simplify` | adopt | `/5-release` offers `/code-review <last tag>..HEAD` and starts it on a yes (Claude can start it since 2.1.246) |
| 2.1.329 | A failing PreToolUse hook no longer blocks unless `onFailure: "block"` | adopt | v4.1.0: the three PreToolUse guards set `onFailure: "block"` (DEC-013); the other hooks stay fail-open |
| 2.1.329 | Scheduled tasks saved earlier must be rescheduled | no impact | |
| 2.1.328 | `network` field in plugin.json | adopt | Declared `raw.githubusercontent.com`, `github.com` |
| 2.1.327 | `claude plugin eval` keeps deny rules | watch | Eval suite for the phase gates is a candidate (see below) |
| 2.1.325 | `.claude/skills` in `--plugin-dir` plugins no longer load from a session started higher up | no impact | The plugin ships skills under `skills/` |
| 2.1.325 | `pluginDigests` deprecated | no impact | |
| 2.1.323 | `engines["claude-code"]` in plugin.json | adopt | Set to `>=2.1.323` |
| 2.1.323+ | Code Mode (experimental, `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE`): Claude writes JavaScript that calls its tools; PreToolUse hooks still judge each call, and an erroring hook refuses only with `onFailure: "block"` | adopt | v4.1.1: `/setup-check` recommends it in terminal sessions (user settings only, not in the VS Code panel); composed-command cases in `tests/test-hooks.sh` |
| 2.1.323 | The plugin `agent` setting warns (deprecated) | no impact | Not used |
| 2.1.323 | Hook `decision: "block"` applies in more cases | no impact | Hooks use `permissionDecision` |
| 2.1.321 | Fable 5.2 (`claude-fable-5-2`), default model | adopt | Planning and verification agents use `fable` |

## Capabilities the plugin relies on

| Capability | Where | Verified |
|---|---|---|
| Agent frontmatter `model: fable \| opus \| sonnet`, `effort`, `disallowedTools`, `omitClaudeMd` (2.1.271+); the Agent tool's per-call `effort` (2.1.292+) and `isolation: "worktree"` | `agents/*.md`, `skills/cortex` | docs, 2026-11-23 |
| Skill `allowed-tools` pre-approving the bundled `scripts/*.sh`; `!` shell injection in `/phase-status` | `skills/*/SKILL.md`, `commands/phase-status.md` | docs |
| PreCompact hook stdout as summary instructions; `onFailure: "block"` (2.1.295+) on the guards | `hooks/` | docs + `tests/test-hooks.sh` |
| A project skill named `verify` runs before each commit (2.1.286+) | generated projects, `skills/cortex` | docs |
| Workflow script globals `args`, `agent()`, `parallel()`, `pipeline()`, `phase()`, `log()`; the guarded `budget` (the user's `+500k` target) | `workflows/` | docs; `budget` only in the bundled `/workflow-authoring` reference |
| Command frontmatter `argument-hint`, `disable-model-invocation`; `context: fork` + `model` only on read-only reports; no `name` (DEC-009) | `commands/*.md` | docs + `claude plugin validate` |
| Command names starting with a digit (`1-brainstorm`) | `commands/` | `claude plugin validate`, 2026-11-23 |
| SessionStart `additionalContext` plus top-level `systemMessage` (the banner), matchers `startup\|resume\|clear\|compact\|fork` | `hooks/session-start.sh` | docs |
| `UserPromptExpansion` block with `reason` (shown to the user), matcher on the namespaced command name | `hooks/command-gate.sh` | docs + `tests/test-hooks.sh` |
| Plugin workflows (`workflows/*.js`, pure-literal `meta` first), run as `/project-scaffolder:<name>` (DEC-010) | `workflows/` | docs, 2026-11-23 |
| `claude plugin eval` with `evals/<case>/prompt.md` and graders (DEC-012) | `evals/` | docs, 2026-11-23 |
| PreToolUse `permissionDecision: deny \| ask` | guards | docs + `tests/test-hooks.sh` |
| Marketplace `dependencies` with `allowCrossMarketplaceDependenciesOn` | `.claude-plugin/marketplace.json` | docs; install behaviour when a dependency's marketplace is not added: not verified |
| Artifact `quickstart` with `intent: "design"` / `"other"`, Design and Design System types | `skills/design-studio` | tool description, 2026-11-23 |
| Bash sandbox: macOS, Linux, WSL2 only (native Windows unsandboxed); `Read` deny rules merge into it and reach the command's child processes; hooks run outside it; how a denied file looks to a process is not documented | `skills/release` (build scan), `skills/foundation` (key reads) | docs https://code.claude.com/docs/en/sandboxing, 2026-11-23 |

## Known operational limits

- **Fable usage limit (seen 2026-11-23):** a subagent pinned to `model: fable` fails with HTTP 429 when the account's Fable limit is reached. Documented fallback: `CLAUDE_CODE_SUBAGENT_MODEL` with `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` (overrides agent frontmatter; from the sub-agents docs summary, exact behaviour not yet tested), with the session itself on Opus (commands no longer pin a model, DEC-009). For overload errors, `fallbackModel` is a user or project setting the plugin cannot set: `/setup-check` detects it and recommends it.

## Candidates

- **Monitors** (`monitors/monitors.json`): not needed yet.
- **Mod pane** (`modules` in `hooks/hooks.json`): an optional phase pane for VS Code; the band above the prompt does not render there (DEC-011).
- Adopted since: plugin evals (`evals/`, DEC-012), workflows (`workflows/`, DEC-010) and `onFailure: "block"` on the guards (DEC-013).
- **Claude Ship**: adopted in v4.1.3 (DEC-027): the improve loop protects `.claude/approvals.yml` and `.claude/classifiers/`; `/5-release` names `/ship` as the user's way to push on GitHub; `/setup-check` item 11. Not planned: generating an approvals policy or a steward skill in `/2-foundation` (Team and Enterprise only, billed per token, a team decision). Not documented, so `watch`: whether a cloud PR Steward session loads the repository's plugins and their hooks.
- **`optionalDependencies`** (2.1.331) for the two companion plugins: validate once the installed Claude Code is 2.1.331 or later.
- **Folding subagents into the main loop** (Anthropic article of 2026-10-22, read 2026-12-01; see sources.md). Audit of the eight agents:
  1. Kept as they are (the article's cases for a separate agent): `sweeper` and `persona-tester` (parallel, discardable context, compact result), `designer` with `design-critic` (generator and verifier), the release-round hunters (parallel, black-box), the read-only agents' tool limits.
  2. Adopted in v4.1.4 (DEC-028): on a Medium task the `verifier` hunts in its own run; the `bug-hunter` stays for Complex tasks, `/bug-hunt` and releases. To measure: T-009.
  3. Not adopted: Medium task plans written by the session (fills the main context); fewer lenses per release round on small projects (needs a measure first).
  4. Not a candidate without the maintainer: merging `architect` and `builder` (model routing, DEC-002; the article does not discuss per-agent models).
