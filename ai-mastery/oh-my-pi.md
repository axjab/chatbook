---
title: oh-my-pi (omp) harness notes
description: "How omp works: forms, todos, prewalk, collab, sessions, tools, hooks and the rest"
type: note
tags: [ai, agents, omp, harness, forms, todo, prewalk, collab]
created: 2026-12-22
updated: 2026-12-22
---

# oh-my-pi (omp) harness notes

**Status (2026-12-22): Partly verified in an interactive session, the rest Reported from upstream
documentation.** Verified directly on this host: omp v19.8.10 is installed; the `ask` HTML form
rendered and returned JSON twice (mixed controls and a `<booldeck>`); the forms were persisted
verbatim in the session transcript; three extracted copies exist in the config repository at
`tools/forms/`; the `omp --help` command and flag list; the docs tree listed below was read from
GitHub. Every other behavior here comes from upstream `docs/` on 2026-12-22 unless marked
otherwise; it was not exercised on this host.

Related pages: [ask tool forms in detail](ask-tool-forms.md) ·
[general agent concepts](agent-concepts.md) · [model lineup](model-lineup.md) ·
[agent interfaces](agent-interfaces.md).

## What omp is

- A coding agent harness: a **fork of Pi** (`badlogic/pi-mono` by Mario Zechner), developed by
  Stencil Labs / can1357 at <https://github.com/can1357/oh-my-pi>, site <https://omp.sh>.
- Written mostly in TypeScript, with a large Rust native core (the README claims ~80,000 lines
  across six crates: an embedded bash 5.3 engine with many in-process coreutils, search, AST,
  PTY, desktop control, token counting and image decoding), shipped as a single binary or npm/Bun
  package. MIT license.
- Configured: 60+ model providers, 31 built-in tools, LSP and DAP (debugger) integration.
- omp reads the project files other tools already use (`AGENTS.md`, `CLAUDE.md`, `.claude/`
  skills, commands and MCP config, Codex config, OpenCode config, `.agents/`); it never reads
  another tool's home-directory config.

### Entry surfaces

| Surface | How | Notes |
|---|---|---|
| Interactive TUI | `omp` | Default; tool cards, dialogs and forms live here |
| One-shot | `omp -p "prompt"` | Prints and exits; no interactive UI (so `ask` fails) |
| RPC | `omp --mode rpc` / `rpc-ui` | NDJSON over stdio for non-Node embedders; hosts answer dialogs and form requests |
| ACP | `omp acp` | Agent Client Protocol for editors such as Zed; permissions and files route through the editor |
| SDK | npm `@oh-my-pi/pi-coding-agent` | Embed the session directly in Node/TypeScript |

### Key locations

- State root: `~/.omp/agent` (override with `PI_CODING_AGENT_DIR` or `--profile <name>`).
  Observed present: `config.yml`, sessions, extensions, `agent.db`, `history.db`, caches.
- Sessions: `~/.omp/agent/sessions/<cwd-slug>/<timestamp>_<uuid>.jsonl`; sibling directory per
  session holds `local/` spilled tool output, `blobs/` and `changes.jsonl` (file-edit backups).
- Project input: `.omp/` in the repository, e.g. `.omp/AGENTS.md`, `.omp/config.yml`, and hook
  files under `.omp/hooks/pre/` or `.omp/hooks/post/` (a factory directly in `.omp/hooks/` is
  not discovered).
- CLI flag `--hook` is an alias for `--extension`. `--no-session` starts ephemeral.
- `collab` local host registry metadata: `~/.omp/run/collab-hosts`.

## Mental model

The **model** reasons and emits text and tool calls. The **harness** (omp) owns the loop: it
assembles the prompt (system prompt, rules, skills, context files, tool schemas, memory), streams
the response, dispatches tool calls, feeds results back, renders UI, persists the session and
enforces approvals. Tools live in the same namespace as `read` and `bash`; rarely used tools can
mount as bash commands via `tools.commands`. A tool call's output and the UI state are
harness-side; the model only sees what the harness puts in the conversation.

Model **roles** route work by intent: `default`, `smol` (cheap fan-out), `slow` (deep
reasoning), `plan` (plan mode), `commit` (changelogs), `vision`, `task`, `advisor`, `tiny`
(namesakes). Override at launch with `--smol`, `--slow`, `--plan`; swap mid-session with `/model`
or cycle with `Ctrl+P`. Other routing knobs: fallback chains per role/model
(`retry.fallbackChains`), path-scoped model sets (`enabledModels` with `path:`), round-robin
credentials per provider, and custom OpenAI-compatible providers in `models.yml`.

## Forms — the `ask` tool

The agent calls `ask` with one raw HTML `<form>` string; the interactive TUI parses it into a
typed model and draws it as a terminal dialog. Answers return as indented JSON keyed by control
`name`. Full detail — controls, validation, booldeck, option notes, answer shape, parser/renderer
internals — lives in [ask tool forms](ask-tool-forms.md). The points that matter across this
note:

- **Authoring**: plain semantic HTML; one `<form>`, ≤64 KiB, at least one named control.
  `<script>`, `<style>`, buttons, `file`/submit inputs are dropped. `checked`/`selected`/`value`
  preselect; `required`, `pattern`, `min`/`max`, `minlength`/`maxlength` are enforced on submit.
  Radio/checkbox groups of ≥2 options get an automatic free-text "Other" row.
- **Pictures and figures**: `<img src>` from http(s), `data:`, `file:` or a path relative to the
  session cwd; inline `<svg>`; `<pre class="mermaid">`. Prefer `data:` URIs for portability.
- **`<booldeck>`**: rapid yes/no cards, one `<card name>` each, `true`/`false` answers, skipped
  cards omitted, optional per-card notes (`↑` in TUI). A deck form holds **only** cards; mixing
  it with other named controls is an error. TUI keys: `←/h/n` no, `→/l/y` yes, `s` skip,
  `↑/k` note, `↓/j/Backspace/u` back, `Enter` submits once every card has a verdict.
- **Option notes**: `n` (`Alt+N` in a dropdown) attaches free text without choosing; notes are
  returned under `Option notes:` and in `details.notes`.
- **Answer**: result text is `User answers:` + JSON; `details` carries
  `{answers:[{name,question,answer}], notes?, timedOut?}` with question labels resolved. A
  timeout submits current values (`ask.timeout` default 0 = off; plan mode disables timeouts).
  Pasted images become `[Image #N, WxH]` references plus content blocks.
- **Storage**: the form is not a file of its own — the HTML string sits in the session transcript
  as the `ask` tool call's `arguments.html`, and answers sit in the next `toolResult` record.
  `/tree` re-answer recovers that HTML and reopens the form as a new branch. The rendered dialog
  and parsed model are in-memory only.
- **Portability**: any saved `.html` holding one `<form>` can be injected in another workspace by
  asking the assistant to render it (the assistant reads the file and passes it to `ask`). Three
  demo forms are saved in the config repository at `tools/forms/` (`new-component.html`,
  `all-features.html`, `deck-demo.html`) with a README and an entry in `docs/updates.md`.
- **Scripts and hooks**: there is no shell command that opens a form directly and headless
  `omp -p` refuses. Programmatic paths: RPC hosts receive one `form` request carrying the HTML
  (the Python SDK's `omp-rpc` README describes it), ACP turns it into an elicitation, and a hook
  or extension can consume answers from `tool_result` (`event.details.answers/notes`), rewrite or
  block the call in `tool_call` (`input.html`), but cannot itself open the HTML form dialog
  (`HookUIContext`/`ExtensionContext.ui` have `select`, `confirm`, `input`, `editor`, `custom`;
  extensions keep a structured `askDialog`). Triggering an HTML ask from a hook is indirect:
  inject a message or register a slash command that tells the model to call `ask`.
- **Other harnesses**: the concept is a harness feature, not a model feature. On 2026-12-22 the
  docs showed omp (and a sibling, `z80dev/lemon`) exposing agent-authored HTML forms; Claude Code
  (`AskUserQuestion` with `questions[]`/`options`/`multiSelect`), OpenCode (`question` tool),
  Gemini CLI (`ask_user`) and Codex (`request_user_input`) use structured question schemas
  instead. MCP elicitation is schema-based (not arbitrary HTML), terminal libraries such as
  `huh`/`gum`/`dialog`/`whiptail` can render forms if a harness wires a tool to them, and Chrome
  WebMCP exposes HTML forms *to* agents rather than rendering agent HTML.

## Todos — the `todo` tool

A session todo list with phases, owned by the parent session. Every call is **one** operation
(single-op payload); the result is a text summary plus the full phase/task state.

| Op | Fields | Effect |
|---|---|---|
| `init` | `list` (phases) or flat `items` + optional `phase` | Replace the whole list; every task starts `pending` |
| `start` | `task` | Mark one task `in_progress`; demote any other active task to `pending` |
| `done` | `task`, `phase`, or neither | Mark task, phase, or all tasks `completed` |
| `drop` | `task`, `phase`, or neither | Mark target(s) `abandoned` |
| `rm` | `task`, `phase`, or neither | Remove task, clear a phase's tasks, or clear all task lists |
| `append` | `items` + optional `phase` | Append new `pending` tasks; creates a missing phase; duplicate content rejected |
| `view` | none | Read-only echo; does not write or normalize |

- Task and phase names are matched by **exact string equality**; tasks are referenced by their
  content, never by an index such as `task-1`. Keep content unique.
- Statuses: `pending`, `in_progress`, `completed`, `abandoned`. After every successful mutation
  only one task may be `in_progress`; if none is, the first pending task is auto-promoted.
- Any error in an op discards the whole op's mutations and returns `isError: true`; `details`
  carries `phases`, `storage: "session" | "memory"`, optional `completedTasks` and resolved `op`.
  A runtime failure injects a hidden next-turn reminder so the model knows progress is stale.
- Persistence: successful state-changing results carry `details.phases`, restored on resume,
  rewind, fork or branch. `/todo` edits also append a `user_todo_edit` entry and inject a
  visible system reminder describing the manual edit; Markdown round-trip uses
  `[ ]` pending, `[/]` in progress, `[x]` done, `[-]` abandoned. HUD collapses to 8 items and
  auto-hides 60 s after everything is closed (`tasks.todoClearDelay`).
- Availability: gated by `todo.enabled`; a prewalk arm adds it even when disabled (prewalk's
  planning nudge needs it) and keeps it until `/new`. Subagents do not inherit `todo`; the
  exception is prewalk-armed subagents, which keep it for their own handoff gate.
- Optional `todo.backend` extension can accept (`replace`) or refuse (`apply`) main-session
  changes.

## Prewalk — cheap implementation after expensive planning

Prewalk is a **one-shot model handoff** after planning: the starting model inspects the
repository, writes a todo list and starts implementing; at the first workspace edit the session
switches to a faster/cheaper target model that continues with an implementation checklist.
Off by default.

- Settings: `prewalk.enabled` (arm new sessions), `prewalk.into` (handoff target, default
  `@smol`), `prewalk.from` (planning model, default `@default`). Flags: `--prewalk`,
  `--no-prewalk`, `--prewalk-into <model-or-role>`. Slash commands: `/prewalk [into]`,
  `/prewalk restart [from] [into]`, `/prewalk off`. Live setting changes take effect in a
  top-level session.
- Trigger sequence when armed: a planning nudge is injected after the first completed assistant
  turn (never the task's first request); any successful `todo` call (even `view`) opens the
  handoff gate; the switch happens at the completed assistant-turn boundary containing the
  first eligible `edit` or `write` result (the result need not succeed). Other tools do not
  trigger; a `write` that changes no files does not; a `bash` run counts only when its dispatch
  is classified as a workspace write (read-only LSP or test-runner dispatches do not).
- After the switch: prewalk disarms, removes the planning nudge, and steers the target with the
  checklist. The handoff is recorded in the session, so resume/restore/revived subagent stay on
  the target; the next task returns if auto-prewalk owns it; an explicit model or thinking-level
  choice wins and cancels a pending switch.
- `/prewalk restart` returns to `from` and re-arms; startup flags apply only to the startup
  session; `/new` re-arms from settings. Resuming a session does not re-arm.
- **Auto-prewalk** (`prewalk.auto`: `off` default, `suggest`, `on`, `escalate`): a native judge
  model decides per new top-level user task whether prewalk fits. Routes: `prewalk` (hard
  thinking first, then bounded implementation — trace an unfamiliar subsystem, diagnose to a
  concrete fix), `primary` (strong reasoning needed throughout — races, invariants, high-risk),
  `direct` (no up-front phase — explanation, trivial edit). It arms only when `prewalk` wins
  with probability ≥ 0.70. `suggest` only reports the decision (use it to calibrate);
  `escalate` first moves the task to `prewalk.from` to plan, then hands off, with `@initial`
  meaning return to the task's starting model. Auto-prewalk fails open (judge error/timeout →
  task unchanged); each task is judged anew, one task at a time; judge failure costs latency
  only (`prewalk.escalateTimeoutMs` default 1000; `judgment.attemptTimeoutMs` default 3000).
- Requirements: the `judge` model role must resolve to a native judgment backend; prompted chat
  judges are never used. Subagents have their own controls (`task.agentPrewalk`,
  `task.agentPrewalkAuto`), judged once at spawn with the same threshold.

## Collab — live shared sessions

`/collab` shares a running session in real time: guests render the **same session natively in
their own TUI** (streaming text, tool cards, footer, ctrl+o, `/dump`) — not a terminal mirror.
The host machine runs the agent and all tools; guests with control access can prompt and
interrupt.

| Command | Effect |
|---|---|
| `/collab` | Start full-control sharing (or reprint it); replaces a view-only room |
| `/collab view [relay]` | Start or reprint read-only sharing |
| `/collab <relay>` | Use a specific relay (`relay.example.com`, `ws://localhost:7475`) |
| `/collab status` / `/collab stop` / `/collab list` | Room status and participants, stop, list local hosts |
| `/join <link>` / `/leave` | Guest join / leave (host stop) |

- Default relay `wss://my.omp.sh`; links come as `<roomId>.<key>` or `#<key>` variants, a
  browser deep link (`https://host/#<link>`) or `omp join "<link>"`. `/collab` prints a QR.
- **Keys and trust**: the link fragment carries the room secret. Full link = 48 bytes (32-byte
  AES-256-GCM key + 16-byte write token); view-only = 32-byte key with no write token. Payloads
  are sealed before the socket; the relay sees room ids, frame sizes, ciphertext and a 4-byte
  routing prefix. The relay production source is not currently distributed for self-hosting; a
  local dev stand-in exists in `packages/collab-web/scripts/local-relay.ts` (WebSocket only).
- Guests with a full link: read the back-transcript and live session, prompt, interrupt, use
  Agent Hub on host subagents, answer host `select`/`editor` prompts. View-only guests read
  but cannot act. Host-only: `/model`, `/compact`, `/resume`, `/branch`, bash, python, skills
  and most session commands; guests have a small local allowlist (`/dump`, `/export`, `/copy`,
  `/open`, `/help`, `/hotkeys`, `/theme`, `/settings`, `/leave`, `/collab`, `/exit`, `/quit`).
- Web client: `packages/collab-web` — no omp install needed; the relay serves it at `/`, and the
  key stays in the URL fragment. `collab.webUrl` hosts the UI separately from the relay.
- Auto-start: `collab.autoStart` = `view` or `control` hosts every interactive session at
  startup; rooms follow the session through `/new`, `/resume`, `/fork` and branching (old link
  never sees a different session). Guests cannot prompt until the host finishes startup.
- Local host registry (`omp collab list [--json]`, `omp collab link <instanceId|pid> [--view]`):
  metadata only (instance id, generation, PID, session, cwd, model, participants, relay status,
  `inputRequired`, `inputKind` approval/ask/dialog, `busy`); never prints links except on an
  explicit `link` request bound to the observed generation. Metadata lives under
  `~/.omp/run/collab-hosts` with owner-only permissions; control URLs must be treated as
  secrets.
- Guest's previous session is restored on `/leave`; host always remains authoritative (guests
  never peer).

## Other gems

### Prompt-level controls

- **Magic keywords** (`docs/magic-keywords.md`): standalone lowercase words in prose add hidden
  per-turn notices — `ultrathink` (max reasoning), `chillax` (brief reasoning), `orchestrate`
  (parallel-subagent contract), `workflowz` (eval-kernel multi-agent workflow), `jevify` (bulk
  `judge()` classification). Exact lowercase; ignored inside code/markup, identifiers, paths.
  Config `magicKeywords.*`; the word stays visible, the notice is hidden and user-attributed.
- **TTSR (Time-Traveling Stream Rules)**: regex rules dormant until a match; a match aborts the
  stream mid-token, injects the rule as a system reminder, retries from the same point, and
  survives compaction. `omp ttsr` inspects/tests them.
- **`/fresh`**: reset stale provider stream state without touching the transcript.

### Sessions, branching, sharing

- `/tree` — branch/navigate the session tree; re-answering an `ask` call reopens its original
  form. `/share` — encrypted session link (`share.serverUrl`, `share.store` blob/gist,
  `share.redactSecrets` true by default). `omp anonymize` — shareable redacted copy with
  consistent mock tokens. `omp --export` — HTML transcript. `/record` + `omp play` / `omp clip`
  / `omp stream` — record, replay, upload, broadcast. `/collab` as above.
- Session forks: `omp --fork <id|path>`; `--resume`, `--restore` (resume and continue
  unfinished work), `--from-claude`/`--from-codex`/`--from-agy` imports.
- `checkpoint` / `rewind` — mark state and later collapse exploratory context into a report
  (setting-gated off by default).

### Orchestration and models

- **Subagents**: `task` fans out into parallel isolated worktrees; each worker gets its own tool
  surface, transcript and model; yields can be schema-validated; peers can talk over `agent://`
  messaging; `agent://<id>/<path>` reads fields of a subagent's output. **Alt+A / Agent Hub**
  shows live roster, activity and cost, opens live transcripts, steers, revives parked workers,
  kills stuck ones. Custom task agents are discovered (frontmatter controls, `task.agentModelOverrides`,
  `task.prewalk`, etc.).
- **Vibe mode** (`/vibe`): the top-level session becomes a director of persistent background
  `fast`/`good` workers (`vibe_spawn`, `vibe_send`, `vibe_wait`, `vibe_kill`, `vibe_list`); the
  director keeps only `read`, optional `todo` and the vibe tools, and verifies claims. Mutual
  exclusion with plan/goal modes.
- **Advisor** (`--advisor`, `/advisor`): a second model reads every turn and injects inline
  notes/concerns/blockers from its own context.
- **Eval kernels**: persistent Python and Bun JS cells with a shared prelude; cells can call back
  into the agent's tools over a loopback bridge. Helpers include `judge`, `judge_batch`,
  `completion`, `agent()`, `workpool()`, `browser`, `computer`, `dsm`.
- **Plan/resolve**: `ast_edit` stages replacements as a *(proposed)* card; `resolve` accepts
  atomically (plan review cards); `--plan-yolo` auto-approves the plan then implements.

### One URL namespace

Internal schemes resolve through ordinary FS-shaped tools (`read`, `grep`, …): `pr://`,
`issue://`, `git://` (log/diff/show/commit/branch/tag), `conflict://`, `agent://`, `skill://`,
`memory://`, `cfg://`, `local://`, `history://`, `session://`, `ssh://`, `mcp://`, `proc://`.
Highlights: `read pr://1428` same shape as a file; `grep` walks a diff; `conflict://N` is a
merge conflict whose content you resolve by writing `@theirs`/`@ours`/`@base` (bulk
`conflict://*`); `cfg://` reads and changes settings (writes need approval); `agent://all`
broadcasts; `proc://<id>` inspects jobs.

### Code intelligence and verification

LSP (`lsp`, 14 ops: definitions, references, hover, diagnostics, rename with
`workspace/willRenameFiles`, code actions, raw requests) and real DAP debugging (`debug`:
breakpoints, stepping, threads, stack, variables; lldb/dlv/debugpy). `ast_grep` and `ast_edit`
(tree-sitter/ast-grep structural search and rewrite over 50+ grammars). `security_scan` (Codex
Security cloud), `github`/`gitlab` tools, `web_search` (25-provider chain with site-aware
extraction), `browser` (Puppeteer tabs; relay into your own Chrome), `computer` (desktop
windows, screenshots, native input, accessibility tree, clipboard), `generate_image`, `tts`.
`omp debug` profiles/dumps a running session from another terminal; `omp git` is a fullscreen
git UI; `omp find` is semantic "describe a behavior → files and line ranges"; `omp compress`
rewrites text into dense prompt register; `omp toks` counts tokens with embedded tokenizers;
`omp spot` ranks lines; `omp bench`/`if-bench`/`size-bench`/`wm-bench` exist as benchmarks;
`omp tiny-models` downloads small local models for titles/memory/completion; `omp say` local
TTS; `omp ps` daemon processes; `omp secrets` encrypted named secrets; `omp auth-broker` and
`omp auth-gateway`; `omp worktree`; `omp mv` moves a folder with its sessions; `omp completions`;
`omp profiles` via `--profile` + `--alias`.

### Memory and skills

- Session transcript is automatic; **memory** is curated: `retain` (durable facts), `recall`
  (search raw memories), `reflect` (synthesize an answer), `memory_edit` (update/forget/
  invalidate), plus `learn` (capture a lesson, optionally mint/update a managed skill) and
  `manage_skill` (isolated managed-skills folder). Sessions can be compressed into a mental
  model loaded on the next session; backends selectable (`memory.backend`). Memory is
  project-scoped by default. These tools are setting-gated and off by default.
- **Skills**: `SKILL.md` procedures discovered by matcher; model must read a matching skill
  first. Managed vs user-authored skills are isolated; omp can search/install/publish on the
  Skillshare registry (`omp skill`).

### Extensions and hooks

- Extensions are TypeScript modules with the same tool API, slash-command registry, hotkey
  table and TUI primitives as built-ins. They register event handlers (`pi.on`), custom tools,
  slash commands, message renderers and hooks; `/reload` picks up new ones. Discovery: project
  `.omp/` and `.omp/hooks/pre|post/`, user `~/.omp/agent/hooks/pre|post/`, plugins and
  explicit `--extension`/`--hook` paths.
- Hook events: session lifecycle (`session_start`, `session_before_switch`, `session_before_branch`,
  `session_before_compact`, `session.compacting`, `session_before_tree`, …), context/agent
  (`context` message chain, `before_agent_start`, `turn_start/end`, `agent_start/end`), tool
  (`tool_call` pre: block/rewrite input/additionalContext; `tool_result` post: override
  content/details/isError, additionalContext). UI context: `select`, `confirm`, `input`,
  `editor`, `custom`, `notify`, `setStatus`, editor text get/set, theme; no UI in headless mode
  (dialogs return defaults). See omp `docs/hooks.md` and `docs/extensions.md`.
- Note: the hooks doc says legacy `--hook` is now loaded as an extension; new integrations
  should use the extension API; an open issue (#21766) asks for programmatic `invokeTool`,
  pending dialogs and slash commands from non-TUI frontends.

### Settings-gated tools

Off by default (per README): `github`, `security_scan`, `generate_image`, `tts`, `checkpoint`,
`rewind`, and the memory tools (`retain`/`recall`/`reflect`/`memory_edit`, per `memory.backend`).
`todo` is gated by `todo.enabled` but is added by prewalk even when off. Core enabled tools
include `read`, `edit`, `write`, `ast_edit`, `ast_grep`, `grep`, `glob`, `bash`, `eval`, `lsp`,
`debug`, `task`, `wait`, `todo`, `ask`.

## Session file shape (observed)

Each line of `<timestamp>_<uuid>.jsonl` is a record. Seen in this session's file:

- `{"type":"title", ...}` — auto title (derived from the ask intent text in the created
  session) and `title_change`.
- `{"type":"session", "version":3, "id":..., "timestamp":..., "cwd":..., "title":...,
  "additionalDirectories":[...]}`.
- `{"type":"custom", "customType":..., "data":...}` — e.g. `committed-head` snapshots
  (system prompt/model key), `memory-snapshot`, `session_activation`, `date-cwd-reminder`,
  `tool_execution_start`; user edits etc.
- `{"type":"message", "id", "parentId", "timestamp", "message":{role:...}}` — an assistant
  message holds `content: [{type:"toolCall", id, name, arguments}]`; a tool result holds
  `role:"toolResult"`, `toolCallId`, `toolName`, `content`, `details`, `isError`.
- The session directory beside the JSONL holds `local/` logs (spilled tool output),
  `blobs/`, `changes.jsonl` (file changes); not form data.

Messages form a tree via `parentId`, which is what `/tree` branches and `/fork` copies.
`--no-session` skips persistence. Exact schemas beyond these observations are unverified.

## Open questions / where to resume

- Try the untested paths when useful: submit a form that fails `required`/`pattern`, a timeout
  with non-zero `ask.timeout`, consuming an `ask` result in a `tool_result` hook, rendering a
  form over RPC, and a prewalk handoff with `/prewalk` and auto-prewalk `suggest`.
- The production `collab` relay is not self-hostable; only the local dev relay exists. Treat
  collab control links as secrets even though frames are end-to-end encrypted.
