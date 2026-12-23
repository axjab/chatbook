---
title: General agent concepts
description: "Models, harnesses, tools, context, memory, permissions and other ideas behind coding agents"
type: note
tags: [ai, agents, concepts, harness, tools, context]
created: 2026-12-22
updated: 2026-12-22
---

# General agent concepts

**Status (2026-12-22): Synthesis.** These concepts are general; examples marked omp come from the
[oh-my-pi notes](oh-my-pi.md) and its upstream docs, while the rest is general knowledge. It is
not a survey of every framework.

## Model, agent, harness

- **Model**: the network that turns a conversation (prompt) into text. It has no memory, no
  filesystem and no clock of its own — only what the harness sends.
- **Harness**: the program around the model. It assembles context, exposes tools, runs the
  loop, renders UI, persists sessions, enforces approvals and routes models. omp, Claude Code,
  Codex, OpenCode and Gemini CLI are harnesses; Pi is the base omp forked.
- **Agent**: model + harness + tools + instructions + environment, acting toward a goal. "The
  agent" is a system; changing the harness changes what the same model can do.
- **Turn / step / tool call**: the loop is prompt → model output (text and/or tool calls) →
  harness executes tools and appends results → next model request, until the agent yields.
  Tool results are trusted-by-design only if the harness says so; file/web content is untrusted
  data and must not be treated as instructions (prompt injection).
- **Context window**: the finite token budget of one request. It holds system prompt, rules,
  conversation, tool definitions and results. **Compaction** summarizes older context to make
  room; session branching and `checkpoint`/`rewind` trim exploration; skills and on-demand
  tools save budget by not shipping everything upfront.

## Instructions and knowledge

- **System prompt**: harness-authored core instructions (role, style, policies).
- **Rules/context files**: repo-owned `AGENTS.md`, `CLAUDE.md`, etc. loaded into context by
  trust of the workspace; a router-style file keeps them short.
- **Skills**: named procedures (`SKILL.md`) matched to the task; read on demand instead of
  always in context. Managed skills are tool-written, separate from user-authored ones.
- **Memory**: two different things: (a) the automatic session transcript, replayable and
  branchable; (b) curated long-term memory (`retain`/`recall`/`reflect`, `learn`, a session
  mental model). Curated memory is a stored claim that may go stale; date and mark uncertainty.
  Project scope matters: lessons about one repo should not leak to all repos.
- **Session storage**: transcripts on disk (for omp: JSONL per session with parent-linked
  messages). They hold tool calls, results and anything the agent saw, so they are sensitive;
  sharing features need redaction (omp `anonymize`, `/share` redaction).

## Tools and interfaces

- Common tools: read/write/edit, glob/grep, shell, web search/fetch, LSP (definitions,
  references, diagnostics, rename), debugger (DAP), browser/computer use, and a tool that asks
  the user.
- **One interface over many sources**: internal URL schemes (omp `pr://`, `issue://`, `git://`,
  `conflict://`, `agent://`, `ssh://`, `mcp://`) let the same read/grep tools reach many
  backends, instead of a bespoke tool per backend.
- **Structured tool output** beats prose: details objects, typed yields from subagents,
  JSON answers from forms; the model reads only flags or fields it needs.
- **Approval/permission model**: read-only vs write vs destructive tools; approval modes
  (`always-ask`, `write`, `yolo`, cached approvals); sandboxing/isolation (including running
  the whole agent in a container or microVM) for untrusted work. Least privilege and separate
  identities are the default security stance.
- **Trust of project inputs**: opening a repo loads its settings, hooks, extensions and MCP
  config by design — this is code execution. Only open trusted repositories, or disable those
  sources; never let untrusted content (a pasted job post, web page, tool output) change the
  agent's instructions.

## Asking the user

Three shapes, pick by structure:

1. **Plaintext**: open-ended discussion, unknowns, follow-ups, one-off confirmations. Cheap,
   conversational, no fixed options.
2. **Structured questions**: a schema of prompts with options/multi-select (Claude Code
   `AskUserQuestion`, OpenCode `question`, Gemini `ask_user`, Codex `request_user_input`,
   MCP elicitation). Works across many hosts; limited layout.
3. **HTML forms** (omp `ask`, and the sibling project `lemon`): arbitrary semantic HTML
   rendered by the TUI with radios, checkboxes, selects, text fields, validation, tables,
   images, diagrams, option notes and `<booldeck>` yes/no cards. Returns JSON keyed by field
   names; most expressive, but harness-specific and one-shot. See [ask tool forms](ask-tool-forms.md).

A form is interactive UI provided by the harness, not a model capability: the agent only
emits a description (HTML or schema) and the host renders it. Any agent can write HTML; only
harnesses with a form tool can display it interactively. Forms block the turn, collect no
streaming answers, and are poor for open-ended exploration. For bash/sh tooling, terminal form
libraries (`huh`, `gum`, `dialog`/`whiptail`, `survey`) fill the same role when wired to a tool.
Design lessons from the ask form: preselect a recommendation; keep questions closed; allow
"Other" free text; put validation near the field; return typed values; record option notes
separately; treat a timeout as submitting defaults with a flag.

## Planning and task lists

- A **todo list** gives the model a visible plan and progress state; phases group steps,
  statuses are `pending`/`in_progress`/`completed`/`abandoned`. Keep task content stable and
  unique because tools target tasks by content; maintain one active task to make progress
  unambiguous. Persist the list in the session so resume/branch restores it.
- **Plan mode**: read-only exploration followed by an approved plan before edits; review
  state and guardrails may auto-approve only that plan (`--plan-yolo` in omp).
- **Model routing as a cost tool**: plan with a strong/slow model, implement with a cheap one.
  omp **prewalk** formalizes this: after the first workspace edit, hand off to a cheaper target
  with an implementation checklist; **auto-prewalk** uses a classifier to decide whether the
  costly thinking is up front (`prewalk`) or continuous (`primary`), failing open. The same
  idea appears as role routing (`smol`/`slow`/`plan`/`advisor`), fallback chains and
  `prewalk`-style handoffs in other harnesses.
- **Stream rules / TTSR**: instead of paying context for every rule every turn, keep rules
  dormant and trigger one mid-stream when a pattern appears, retrying from that point.
- **Second observer**: an advisor model reading every turn catches what the doer rushed
  past; a reviewer subagent or `/review` verdict does the same offline.

## Subagents and orchestration

- A **subagent** is a separate session with its own context and toolset, spawned by a parent:
  it isolates exploration, enables parallel work in separate worktrees, and returns a
  compressed result (ideally typed/schema-validated) to the parent.
- Costs and risks: each worker burns tokens; context lost between parent/child must be
  restated in the brief; parallel edits need isolation (worktrees) and one integration owner;
  workers can be steered, parked, revived or killed (omp Agent Hub, `agent://` messaging,
  `wait`); a director pattern (`/vibe`) keeps the parent read-only and delegates execution.
- **Eval kernels** (persistent Python/JS cells that can call back into agent tools) are the
  programmatic sibling of subagents: deterministic loops and bulk judging instead of many chat
  turns (`judge_batch`, `workpool`, `agent()`).

## Protocols and interoperability

- **MCP (Model Context Protocol)**: JSON-RPC interface exposing tools, resources and prompts to
  any host. It standardizes tool access, not identity, permissions or sandboxing; a server is
  code and inherits whatever the host grants.
- **ACP (Agent Client Protocol)**: editor/IDE ↔ agent; file reads/writes, terminals and
  permission requests route through the editor (omp `omp acp`, Zed).
- **RPC/SDK**: embedders drive the harness over stdio (NDJSON) or a library API; dialogs, forms
  and extension UI become request/response messages for the host to render (omp `--mode rpc`,
  `rpc-ui`, Node SDK, Python `omp-rpc`).
- **Extensibility**: hooks and extensions subscribe to harness events (session, turn, tool_call
  before/after), register tools/commands/renderers, and may present dialogs; they share the
  harness's privileges, so review them like code. Events can block, rewrite inputs, replace
  results and inject trusted context — powerful for policy and auditing.
- **Portability**: conversation transcripts, saved forms, skills, rules and agent definitions
  are mostly plain text and move between harnesses; UI features, event hooks, tool names and
  approval models do not. Prefer formats the next tool can read (Markdown, HTML, JSON) and keep
  a plaintext fallback when an interaction depends on a host-specific capability.

## Multi-user and sharing

Live session sharing (omp `/collab`) replicates a session to other clients in real time; the
host remains authoritative and runs all tools. Trust is encoded in the link: a read-only key vs
a key with a write token; payloads are encrypted end-to-end so the relay sees ciphertext only.
Treat control links as credentials, note that closing a room does not undo work already
started, and keep host-only commands host-only.

## Verifying claims

- Record **Verified** (observed here), **Reported** (said to work), **Decided**, **Proposed**,
  **Pending**, **Unknown**; date time-sensitive claims and recheck stale facts.
- A plan, draft, mock, screenshot of code, or opened PR is not evidence of execution; run the
  narrowest check that covers the change, plus each named edge case, after the last edit. State
  what checks ran and their result; report unrelated pre-existing failures without fixing them.
- Prefer primary documents (tool docs, source, specs) over summaries; the harness may differ by
  version — record the version (omp v19.8.10 here).
- For agent-authored artifacts, review the diff and verify claims independently when risk is
  high; an agent's confidence is not evidence.

## Where to resume

- Harness-specific details: [oh-my-pi (omp) harness notes](oh-my-pi.md).
- The form mechanism in depth: [ask tool forms](ask-tool-forms.md).
- Learning plan and infrastructure: [AI mastery](overview.md) and
  [current tasks](ai-mastery.todo.md).
