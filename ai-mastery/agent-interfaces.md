---
title: Agent interfaces ranked for four devices
description: "Which TUI, web, Android and Windows interfaces can open an agent workspace, launch or resume Claude Code, and reconnect from another device"
type: note
tags: [ai, agents, claude-code, tui, remote-access, android]
created: 2026-12-09
updated: 2026-12-13
---

# Agent interfaces ranked for four devices

For the separate decision on a beginner-friendly general-purpose chat interface, see [General-purpose self-hosted chat interface](general-purpose-chat-interface.md). Its selection of LobeHub and rejection of Happy use different criteria from the coding-agent rankings here.

**Status (2026-12-09):** Documented. Every claim below comes from official documentation, release pages or source code read on 2026-12-09. Nothing was installed or run, so no row is **Tested**. Rows marked **Uncertain** have no clear documentation behind them. For each close result, [Settle the close calls](#settle-the-close-calls) gives the shortest test that would decide it.

This page re-checks an earlier comparison report, adds contenders with more than 5,000 GitHub stars, and ranks each one by three things: how easily you can **select an existing workspace directory**, **launch or resume the agent there**, and **reconnect from another device**. Claude Code is the reference agent.

## The setup being evaluated

| Device | What it needs from an interface |
|---|---|
| Remote server (bare metal, OS not specified) | Runs agents headless. The tmux-based tools (Agent of Empires, Agent Deck, Claude Squad) need Linux or macOS. On a Windows server, only Herdr, tuios, HAPI (Bun ConPTY), Orca and Claude Code itself remain. |
| Local Linux computer | Full TUI, desktop app or browser |
| Local Windows computer | A native TUI (Herdr, tuios), a Windows desktop app, a browser, or WSL2 for the tmux tools |
| Android phone | A native app, a mobile browser (PWA), or an SSH client running a TUI. These are three different things, and the rankings keep them apart. |

Each agent has one workspace directory and keeps it across roles. That makes **worktree-per-task products a poor fit**: they create a new branch directory for every task. Some make worktrees optional, and the profiles say which.

## The reference: Claude Code on its own

Claude Code is the baseline every product is compared with. It already covers most of the requirements with no third-party tool:

```bash
cd ~/agents/research && claude              # launch in the workspace
claude --continue                           # resume the latest conversation here
claude --resume                             # pick an earlier conversation
claude --remote-control "research"          # also reachable from claude.ai/code and the Claude app
```

- **Remote Control** keeps the agent on your machine. You can reach the session from claude.ai/code in any browser and from the Claude Android and iOS apps, and you can type into the terminal and the phone interchangeably. Forwarded permission prompts and questions stay open until you answer them from any client. `--continue` and `--resume` reconnect to the recorded Remote Control session. ([Remote Control](https://code.claude.com/docs/en/remote-control))
- **Costs and limits:** you need a Pro, Max, Ultra, Team or Enterprise plan. API keys, Bedrock, Vertex and long-lived `setup-token` tokens are not supported, and Team or Enterprise admins must turn the feature on. Traffic goes outbound over HTTPS through Anthropic's servers, and the transcript is stored there. If the terminal closes, the session goes offline, so on a server run it inside tmux. In server mode (`claude remote-control`), the process gives up after about 10 minutes without a network connection.
- **Claude Desktop** runs on Windows and macOS, with a Linux beta for Debian and Ubuntu. It runs Claude Code on a local folder or on an **SSH host**, and installs Claude Code on the remote host itself. ([Desktop](https://code.claude.com/docs/en/desktop))
- **Claude Code on the web** (cloud sessions) runs on Anthropic infrastructure and clones your GitHub remote rather than using your local directory, so it does **not** meet the "same workspace" requirement. ([Cloud sessions](https://code.claude.com/docs/en/claude-code-on-the-web))

A third-party product earns a place only if it beats this baseline on something. Examples: no Anthropic relay, a Windows server, an API key instead of a subscription, several agents at a glance, or a full TUI.

## Rankings

Each ranking covers third-party products only. The reference line says how Claude Code on its own compares.

### Local TUI (full-screen terminal UI on the Linux computer)

| Place | Product | Why |
|---|---|---|
| **Winner** | **Agent of Empires** | One new-session dialog picks the directory and the agent. Sessions are plain tmux sessions, so detaching leaves the agent running and `aoe` re-attaches. AoE records Claude's conversation ID through a hook and resumes it, and `aoe session import` adopts Claude conversations you started outside AoE. |
| Runner-up | **Agent Deck** | Almost the same workflow: `agent-deck launch . -c claude`, then Enter to attach and Ctrl+Q to detach. It also adds remote SSH machines to the same deck. |
| Also qualifies | Herdr, tuios, Claude Squad | Herdr and tuios are terminal workspace managers: you open a pane and run `claude` yourself. Claude Squad puts every task in its own git worktree. |

**Decisive tradeoff:** AoE and Agent Deck both need tmux, so they run only on Linux, macOS or WSL2. AoE wins on resume and import, and its web UI shows the same live sessions. Agent Deck wins if you want remote machines inside the TUI.

**Reference:** bare `claude` is a full TUI, but it shows one agent at a time. Every product here exists to show many agents at once.

### Remote TUI (driving agents on the server from a terminal)

| Place | Product | Why |
|---|---|---|
| **Winner** | **Herdr** | `herdr machine add <ssh-target>` saves the server, and the local and remote agents then share one window, each machine reconnecting on its own. Herdr installs itself on the remote with your confirmation. It also runs natively on Windows (now generally available), so the Windows computer can drive the server with no WSL. After a server restart it resumes Claude with `claude --resume <id>` once you install the Claude integration. |
| Runner-up | **Agent Deck** | `agent-deck remote add dev user@host` installs Agent Deck on the remote if it is missing. Pressing `n` on a remote group creates the session on the remote host, with path suggestions read from that host. The client runs on Linux, macOS or WSL only. |
| Also qualifies | AoE, Claude Squad or tuios over SSH | You SSH into the server and run the TUI there. tuios has an experimental remote protocol. |

**Decisive tradeoff:** Herdr's sessions don't appear in Herdr's own Android app (see [Herdr](#herdr)), so the phone has to use an SSH client. Agent Deck gives the phone a web UI instead.

**Reference:** `ssh server -t tmux new -A -s research claude` gets you most of the way, without a multi-agent view.

### Best TUI for both local and remote: Herdr

Herdr is the only TUI in the top two of both rankings that runs natively on all three computers (Linux, Windows and a server of either kind). It loses the local ranking narrowly because it does not offer a "pick a directory, launch Claude" dialog: you create a workspace with `--cwd` and start the agent in a pane. If the remote server will run Linux and you never need Windows without WSL, **Agent Deck** is the alternative: it is runner-up in both rankings and also gives the phone a browser UI.

### WebUI (a browser on any device)

| Place | Product | Why |
|---|---|---|
| **Winner** | **HAPI** | The free web app (PWA) can browse the workspace roots you allow, spawn Claude on any connected machine, import local Claude Code sessions, show a terminal, and approve or deny permission requests. It wraps the official `claude` CLI, and its "seamless handoff" lets you move one session between terminal and phone. |
| Runner-up | **Agent of Empires** (`aoe serve`) | The same sessions as the TUI, with a new-session wizard that picks the project from Recent or by browsing. It has built-in Tailscale or Cloudflare tunnels, token or passphrase sign-in, and a `--read-only` mode. |
| Also qualifies | CloudCLI, Agent Deck web, Paseo, T3 Code | CloudCLI finds existing Claude sessions automatically. Agent Deck's web UI is a browser terminal. Paseo and T3 Code are full chat UIs. |

**Decisive tradeoff:** HAPI needs a hub plus a runner on each machine, and its public relay (`relay.hapi.run`) is the default unless you bring your own HTTPS endpoint. AoE is one process, but its phone approval cards exist only for *structured* sessions. Those drive Claude through the Agent Client Protocol (ACP) adapter rather than the terminal UI. In a terminal session, you answer prompts by typing.

**Reference:** claude.ai/code via Remote Control does all of this with zero setup, if you accept Anthropic's relay and a subscription plan.

### Android UI (a native app, not a browser or SSH client)

| Place | Product | Why |
|---|---|---|
| **Winner** | **HAPI** (paid app) | A native Kotlin app with chat, approvals, session creation, files and push notifications, connected to your own hub. It wraps the real Claude Code. The free PWA is a full fallback. |
| Runner-up | **Happy** (free app) | `happy claude` wraps the real Claude Code. The phone can start and resume sessions in a directory you pick and answer permission requests. The relay stores only encrypted data, and a direct mode skips it. |
| Also qualifies | Orca, Paseo, T3 Code, Agent Orchestrator | Each pairs with its own desktop app or daemon. Paradev's app needs its Pro plan. OpenChamber's Android build is a canary APK and runs OpenCode, not Claude Code. |

**Decisive tradeoff:** Happy is free, but its original CLI is in **maintenance mode**. New features go to Happy Desktop, which by default runs **Happy's own agent loop** and uses real Claude Code only through an opt-in beta `claude_code` harness. HAPI costs money for the native app but is under active development (v0.37.3, 2026-12-07) and stays on the official CLI.

**Reference:** the official Claude Android app with Remote Control is free on top of your plan, approves prompts, and needs nothing installed beyond Claude Code.

### Windows GUI (optional; a desktop app, not a browser)

| Place | Product | Why |
|---|---|---|
| **Winner** | **Orca** | A native Windows installer. It runs the real Claude Code in a terminal pane on a local folder or on an **SSH host** (Orca installs its managed server there). Its session history resumes with `claude --resume <id>`, and an Android app pairs with it. |
| Runner-up | **Paseo** | A native Windows app that connects to a Paseo daemon on the server directly, over SSH, or through an optional relay. A workspace can use the plain project directory, so a worktree is not required. |
| Also qualifies | T3 Code, Emdash, Agent Orchestrator | T3 Code runs agents inside a WSL distribution it manages. Emdash and Agent Orchestrator are built around one worktree per task. |

**Decisive tradeoff:** Orca is built around worktrees and treats a plain folder as a secondary "folder project". It also resumes only in local workspaces, not SSH ones. Paseo does not document a resume command for a stopped Claude conversation. Settle both with [the tests below](#settle-the-close-calls).

**Reference:** Claude Desktop on Windows already opens local folders and SSH hosts with real Claude Code. Choose a third-party app only if you want several agents on one board or a phone app that is not tied to Anthropic's relay.

## Comparison table

Key: **Full TUI** is a full-screen terminal interface. **Mgmt CLI** is a command-line tool without one. **Native** means a real Android or Windows app. **PWA** is a browser app installed to the home screen. "Real CC" means the official `claude` CLI runs; "SDK" means Anthropic's Claude Agent SDK; "ACP" means an Agent Client Protocol adapter.

| Product | TUI | Web | Android | Windows | Runs Claude as | Worktree | Phone approvals | Relay / paid |
|---|---|---|---|---|---|---|---|---|
| Claude Code (reference) | Full TUI (1 agent) | claude.ai/code | Native (Claude app) | Desktop app | Real CC | Optional | Yes | Anthropic relay; Pro plan or above |
| Agent of Empires | Full TUI | Yes | PWA | WSL2 only | Real CC; ACP in structured view | Optional | Structured view only | Own tunnel; free |
| Agent Deck | Full TUI | Browser terminal | PWA | WSL only | Real CC | Optional | By typing in terminal | Own proxy; free |
| Herdr | Full TUI | None found | Native app, but not for TUI sessions | Native | Real CC | Optional | By typing in terminal | Free |
| tuios | Full TUI | `tuios-web` terminal | Browser | Native | Real CC | Optional | TUI Inbox | Free |
| Claude Squad | Full TUI | None | SSH only | Fails natively ([#275](https://github.com/smtg-ai/claude-squad/issues/275)) | Real CC | **Required** | None | Free |
| HAPI | Mgmt CLI + wrapped CC | PWA | Native (**paid**) | Hub/runner via Bun | Real CC (wrapped) | Optional | Yes | Optional hosted relay; free except apps |
| Happy | Mgmt CLI + wrapped CC | Unconfirmed | Native (free) | Desktop app | Real CC (CLI); own loop (Desktop) | Optional | Yes | Hosted encrypted relay or direct; voice paid |
| CloudCLI | None | Yes | Browser | Tray companion | SDK chat + real CC shell tab | Optional | Uncertain | Self-host free; Cloud paid |
| Paseo | Mgmt CLI | Yes | Native | Native | Real CC + SDK | Optional | CLI documented; phone uncertain | Optional encrypted relay; free |
| T3 Code | Mgmt CLI | Yes | Native | Native (managed WSL) | Real CC | Optional | Uncertain | T3 Connect sign-in; free for 3 hosts |
| Orca | None found | Paired client only | Native (beta) | Native | Real CC; chat optional | Default; folder allowed | "Needs you" list | Relay needs sign-in; LAN or Tailscale free |
| OpenChamber | None | Yes | Canary APK | Native | **OpenCode** | Optional | Yes (OpenCode) | Encrypted relay |
| AionUi | None | WebUI | Browser | Native | ACP or own engine | n/a | Per-agent dialogs | Free |
| Vibe Kanban | None | Yes | Browser | Browser | Real CC | **Required** | n/a | **Sunsetting** |
| Paradev | Mgmt CLI | Yes | Native (**Pro**) | **None** | Real CC | **Required** | Chat mode | Remote access is Pro |
| Coder | None | Yes | Browser | SSH or browser | Any, inside a workspace | n/a | n/a | Premium for team workspaces |
| Agent Orchestrator | Mgmt CLI | None found | Native | Native | Real CC | **Required** | Yes | AO account for remote hosts |
| Emdash Classic | None | None | None | Native | Real CC | **Required** | n/a | Free |

## Adoption

Stars were read from the GitHub API on 2026-12-09. Trendshift shows the best daily rank between 2026-10-10 and 2026-12-09, read from each project's Trendshift page on 2026-12-09. "Outside" means no top-25 entry in that window. The date of the last appearance is given where it helps.

| Project | Stars | Trendshift, Oct 10–Dec 9 | Latest release |
|---|---:|---|---|
| [Claude Code](https://github.com/anthropics/claude-code) | 158.7k | not looked up | — |
| [Orca](https://github.com/stablyai/orca) | 169.2k | not looked up | v1.4.302, 2026-12-09 |
| [T3 Code](https://github.com/pingdotgg/t3code) | 94.5k | [#1 overall, 2026-10-31](https://trendshift.io/repositories/22711) | v0.1.15, 2026-12-08 |
| [Herdr](https://github.com/herdrdev/herdr) | 55.0k | [#7 Rust, 2026-10-30](https://trendshift.io/repositories/32084) | v0.9.5, 2026-10-14 |
| [AionUi](https://github.com/iOfficeAI/AionUi) | 34.8k | [Outside](https://trendshift.io/repositories/15423) (last 2026-05-11) | v2.2.2, 2026-09-09 |
| [Vibe Kanban](https://github.com/BloopAI/vibe-kanban) | 29.0k | [Outside](https://trendshift.io/repositories/14921) (last 2026-05-30) | 2026-12-05 |
| [Paseo](https://github.com/getpaseo/paseo) | 27.6k | [#25 overall, #6 TypeScript, 2026-11-25](https://trendshift.io/repositories/23675) | v0.20.3, 2026-12-09 |
| [Happy](https://github.com/slopus/happy) | 25.0k | [#14 Swift, 2026-11-25](https://trendshift.io/repositories/19679) | cli-1.2.5, 2026-09-22 |
| [Coder](https://github.com/coder/coder) | 17.6k | [Outside](https://trendshift.io/repositories/1658) (#1 Go, 2026-09-19) | v2.39.6, 2026-12-08 |
| [Paradev](https://github.com/ParadevAI/Paradev) | 17.3k | [Outside](https://trendshift.io/repositories/19853) (last 2026-03-09) | desktop-v2.0.16, 2026-12-08 |
| [Agent Orchestrator](https://github.com/OrchestratorInc/agent-orchestrator) | 15.7k | not looked up | v0.15.10, 2026-12-06 |
| [CloudCLI](https://github.com/siteboon/claudecodeui) | 15.0k | [Outside](https://trendshift.io/repositories/15586) (last 2026-02-26) | v1.37.12, 2026-12-07 |
| [OpenChamber](https://github.com/openchamber/openchamber) | 13.6k | [Outside](https://trendshift.io/repositories/23325) (last 2026-08-12) | v2.9.1, 2026-12-09 |
| [Claude Squad](https://github.com/smtg-ai/claude-squad) | 9.0k | [Outside](https://trendshift.io/repositories/22852) (last 2026-06-20) | v1.0.20, 2026-08-20 |
| [tuios](https://github.com/Gaurav-Gosain/tuios) | 6.9k | not looked up | v0.13.3, 2026-11-16 |
| [Emdash Classic](https://github.com/generalaction/emdash) | 6.4k | not looked up | v1.2.18, 2026-12-09 |
| [HAPI](https://github.com/tiann/hapi) | 5.6k | [Outside](https://trendshift.io/repositories/21772) (last 2026-01-30) | v0.37.3, 2026-12-07 |
| [Agent of Empires](https://github.com/agent-of-empires/agent-of-empires) | 5.5k | [#15 Rust, 2026-11-04](https://trendshift.io/repositories/22434) | v1.27.0, 2026-12-05 |
| [Agent Deck](https://github.com/asheshgoplani/agent-deck) (below 5k, kept as a baseline) | 1.4k | not looked up | v1.16.44, 2026-12-06 |

Stars measure attention, not fit. Orca's count is unusually high for a project created in March 2026. Treat it as context only.

## Product profiles

Every profile uses an illustrative workspace, `~/agents/research`. "Second human" means another person who opens the same interface.

### Agent of Empires

*Full TUI, web UI and management CLI. Documented, v1.27.0.*

- **Launch and resume:** `aoe add ~/agents/research --launch` creates and starts a session. In the TUI, select it and press Enter; `Ctrl+b d` detaches and `aoe` reopens it. AoE captures Claude's conversation ID through a hook and resumes that exact conversation. `aoe session import` adopts conversations started outside AoE.
- **Where it runs and what limits it:** in tmux on the host that runs `aoe`. The agent has your OS user's access unless you choose the optional Docker or Podman sandbox.
- **Second human:** `aoe serve --read-only` lets them watch without sending keystrokes. The daemon is single-user by design: each person gets their own daemon, and multi-user accounts belong to the separate CityHall service ([ADR 0002](https://github.com/agent-of-empires/agent-of-empires/blob/main/docs/adr/0002-single-user-daemon-multi-user-in-cityhall.md), status *proposed*).
- **Likely friction:** Windows works only through WSL2. `--remote` tokens rotate every four hours, and a Cloudflare quick tunnel changes its URL on restart, which breaks an installed PWA. Prefer Tailscale or a named tunnel.
- Sources: [README](https://github.com/agent-of-empires/agent-of-empires) · [web dashboard](https://github.com/agent-of-empires/agent-of-empires/blob/main/docs/guides/web-dashboard.md) · [session resume](https://github.com/agent-of-empires/agent-of-empires/blob/main/docs/guides/session-resume.md) · [CLI reference](https://github.com/agent-of-empires/agent-of-empires/blob/main/docs/cli/reference.md)

### Agent Deck

*Full TUI, browser-terminal web UI and management CLI. Documented, v1.16.44.*

- **Launch and resume:** `cd ~/agents/research && agent-deck launch . -c claude`, then run `agent-deck` and press Enter to attach and Ctrl+Q to detach. Group `default_path` settings fix the directory for new sessions. Switching a session to another Claude account restarts it with `--resume`.
- **Remote:** `agent-deck remote add dev user@server`, then `agent-deck remote attach dev <session>`. From the TUI, `n` on a remote group creates the session on that host.
- **Web:** `agent-deck web --no-tui --listen 0.0.0.0:8420 --token-file …`. A non-loopback bind is refused without a token. On a phone, the terminal is cropped so it does not resize desktop viewers.
- **Second human:** `agent-deck web --read-only`, or share the token (full control). There are no per-user accounts.
- **Likely friction:** Linux, macOS or WSL only. Phone alerts go through a Telegram, Slack, Discord or Mattermost "conductor" bridge that you set up yourself.
- Sources: [README](https://github.com/asheshgoplani/agent-deck) · [remote and web](https://github.com/asheshgoplani/agent-deck/blob/main/docs/guide/remote-and-web.md) · [conductor](https://github.com/asheshgoplani/agent-deck/blob/main/docs/guide/conductor.md)

### Herdr

*Full TUI and management CLI. The Android and desktop apps are a separate product line. Documented, v0.9.5.*

- **Launch and resume:** `herdr workspace create --cwd ~/agents/research --label research`, then run `claude` in the pane or use `herdr agent start research --kind claude --pane <id>`. `ctrl+b q` detaches and `herdr` reattaches. After a server restart, Herdr rebuilds the layout and runs `claude --resume <id>`. This needs `herdr integration install claude`.
- **Remote:** `herdr machine add <ssh-target>` saves the server, or `herdr --remote <ssh-target>` attaches once. Each machine runs its own Herdr server and keeps its own processes.
- **Second human:** `herdr terminal session observe` gives read-only observers. One controller owns input at a time, and `--takeover` hands control over. Uncertain: what happens when two full TUI clients type into the same pane.
- **Likely friction:** the official Android app works only with **herdr-core**, the engine in Herdr's desktop app. "Herdr TUI isn't supported", so TUI sessions don't appear on the phone. On native Windows, direct `terminal attach` and live handoff are missing.
- Sources: [connecting machines](https://herdr.dev/docs/connecting-machines/) · [remote and persistence](https://herdr.dev/docs/persistence-remote/) · [session state](https://herdr.dev/docs/session-state/) · [Windows](https://herdr.dev/docs/windows-beta/) · [mobile](https://herdr.dev/mobile/)

### tuios

*Full TUI (a terminal window manager) plus a `tuios-web` browser terminal. Documented, v0.13.3. Added contender.*

- **What it adds:** an Inbox that collects every waiting approval, question and error across sessions and machines. `tuios integration install claude-code` enables Claude approvals there. Native binaries exist for Linux, Windows and BSD.
- **Second human:** anyone who opens `tuios-web` gets a shell on the machine. Set a password, or use read-only mode.
- **Likely friction:** the remote protocol (TRP) is experimental. The project is younger and smaller than Herdr.
- Sources: [README](https://github.com/Gaurav-Gosain/tuios) · [agents](https://github.com/Gaurav-Gosain/tuios/blob/main/docs/AGENT_STATE.md) · [web](https://github.com/Gaurav-Gosain/tuios/blob/main/docs/WEB.md)

### Claude Squad

*Full TUI. Documented, v1.0.20 (2026-08-20).*

- **Launch and resume:** `cs` inside a git repository, then `n` for a new session. Each session gets its own git worktree and branch. `c` commits and pauses a session; `r` resumes it.
- **Likely friction:** it requires git and a worktree per task, so a non-git workspace doesn't fit. It has no web or mobile client. The native Windows build fails to create sessions ([#275](https://github.com/smtg-ai/claude-squad/issues/275)). The last release was in August 2026.
- Source: [README](https://github.com/smtg-ai/claude-squad)

### HAPI

*Wrapped Claude Code in the terminal, a PWA, native apps and a management CLI. Documented, v0.37.3.*

- **Launch and resume:** run `hapi hub --relay` (or `--no-relay` behind your own HTTPS), then `hapi runner start --workspace-root ~/agents` on each machine. From the phone or browser: **New session**, pick the machine and a directory under that root, then Claude. In a terminal, `cd ~/agents/research && hapi claude`. Sessions created outside HAPI can be imported, and re-importing appends only new messages.
- **Where it runs and what limits it:** the runner spawns the real `claude` where the files and the login are. `--workspace-root` limits what the picker can browse and spawn, including symlink targets. After launch, the agent has whatever access its OS user has.
- **Reconnect and approvals:** the hub stores history in SQLite. Web and native clients approve or deny permissions, and the terminal can take the session back without a restart.
- **Second human:** separate namespaces give separate sessions, but a namespace is a suffix on the same base token, so use separate hubs for people who don't trust each other. Passkeys use the relying-party ID `auth.hapi.run`, even on a self-hosted hub, and rotating the token invalidates them.
- **Likely friction:** two services to run (hub and runner), with versions that must stay compatible. The native apps are paid. Native pairing requires HTTPS.
- Sources: [README](https://github.com/tiann/hapi) · [how it works](https://github.com/tiann/hapi/blob/main/docs/guide/how-it-works.md) · [installation](https://github.com/tiann/hapi/blob/main/docs/guide/installation.md) · [native apps](https://github.com/tiann/hapi/blob/main/docs/guide/native-apps.md) · [import](https://github.com/tiann/hapi/blob/main/docs/guide/import-local-sessions.md) · [namespaces](https://github.com/tiann/hapi/blob/main/docs/guide/namespace.md)

### Happy

*The original CLI wraps Claude Code. Happy Desktop and Happy Agent run Happy's own harness. Native mobile apps. Documented.*

- **Launch and resume:** `npm install -g happy`, then `cd ~/agents/research && happy claude`. A background daemon lets the phone start and resume sessions in a directory you pick, with no terminal attached.
- **Different harness warning:** Happy Desktop's default harness runs Happy's own loop, using Claude Code's prompts and tools on your subscription. The real Claude Code runs only through the opt-in beta `[harnesses.claude_code]` setting, which uses the Agent SDK. The original CLI is in **maintenance mode**: it receives critical fixes, but new features go to Desktop.
- **Second human:** team mode runs one Happy Agent on your machine. Members sign in through WorkOS and can all steer a session. There are no per-member permissions or "remove member" action yet, and any member can switch a session to Full access. Provider sign-ins belong to the server's service account.
- **Likely friction:** you are choosing between a CLI in maintenance mode and a desktop product that replaces Claude Code's loop. A Happy web client is unconfirmed.
- Sources: [migration](https://happy.engineering/migrate/) · [terminal guide](https://happy.engineering/guides/terminal/) · [how it works](https://happy.engineering/how-it-works/) · [mobile](https://happy.engineering/mobile/) · [team server](https://happy.engineering/guides/team-server/)

### CloudCLI (Claude Code UI)

*Web UI with an optional tray companion app. Documented, v1.37.12.*

- **Launch and resume:** `npx @cloudcli-ai/cloudcli` (Node 22+), then open port 3001. It discovers existing Claude sessions in `~/.claude` automatically, and you can resume them from the sidebar.
- **How it runs Claude:** the chat uses the bundled **Claude Agent SDK** (`@anthropic-ai/claude-agent-sdk` in `package.json`), which reads and writes the same transcripts. A shell tab runs the real CLI through a pseudo-terminal.
- **Second human:** no per-user model was found. Anyone with the URL and login shares one view.
- **Likely friction:** the paid CloudCLI Cloud is the recommended path in the README, and the self-hosted path is plainer. The optional Docker sandbox is marked experimental. The desktop app is a tray companion, not a full GUI. Uncertain: how approvals show on a phone.
- Sources: [README](https://github.com/siteboon/claudecodeui) · [conversation handoff](https://github.com/siteboon/claudecodeui/blob/main/docs/architecture/03-conversation-handoff.md)

### Paseo

*Desktop (Windows, Linux, macOS), web, native Android and iOS, and a management CLI. Documented, v0.20.3.*

- **Launch:** `npm install -g @getpaseo/cli && paseo` on the server starts the daemon, listening on 127.0.0.1:6767. On desktop, add the project and choose **Project directory** isolation (no worktree), then Claude. From a shell: `paseo run "…"`, `paseo ls`, `paseo attach <id>`.
- **How it runs Claude:** "through the official `claude` CLI and the Claude Agent SDK". The split between the two is not documented.
- **Reconnect:** several clients (app, CLI, web) attach to one daemon. The relay is off until you enable it and is end-to-end encrypted. SSH is supported as a CLI host.
- **Second human:** pairing gives full control, so treat the QR code like a password. An optional password protects direct access. There are no per-project rights.
- **Uncertain:** resuming a stopped Claude conversation, and approving permissions from the phone. Only `paseo permit` is documented. There is no full-screen TUI.
- Sources: [docs](https://paseo.sh/docs) · [connectivity](https://paseo.sh/docs/connectivity) · [security](https://paseo.sh/docs/security) · [Claude Code](https://paseo.sh/docs/supported-providers/claude-code) · [workspaces](https://paseo.sh/docs/workspaces)

### T3 Code

*Desktop, web, native mobile apps and a management CLI. Documented, v0.1.15.*

- **Launch and resume:** `t3 ~/agents/research` starts a server and opens the web app; on a headless server use `t3 serve`. Threads stay in the sidebar and resume when you send a message.
- **Existing sessions are imported as copies:** T3 keeps the first prompt and up to 200 recent messages, without tool activity or attachments. It is not a native resume of the same Claude session.
- **Remote:** T3 Connect requires sign-in, is free for 3 hosts, and does not need port forwarding. `t3 pair` (QR code) and `t3 serve --tailscale-serve` avoid Connect. On Windows, agents run in a WSL distribution that T3 manages.
- **Second human:** a guest link works in one browser for 24 hours. Guests see messages and command output but no diffs or files, and they cannot answer approvals. Their messages wait for the host to send them.
- **Likely friction:** the default permission mode for new threads is **Full access**, so change it per project. Uncertain: whether a second device can answer approvals.
- Sources: [install](https://t3.codes/docs/install) · [remote access](https://t3.codes/docs/remote-access) · [Claude provider](https://t3.codes/docs/providers-claude) · [permission modes](https://t3.codes/docs/permission-modes) · [guest links](https://t3.codes/docs/guest-links)

### Orca

*Desktop (Windows, Linux, macOS), headless `orca serve`, and native Android and iOS apps (beta). Documented, v1.4.302. Added contender.*

- **Launch and resume:** add the folder as a project, start Claude in CLI or chat mode, and use the session history's **Resume**, which runs `claude --resume <id>` in the session's directory. Resume works only for local workspaces.
- **Remote:** **SSH hosts** (Orca installs a managed server on the host, and agents run there), or a **Remote Orca Server** (`orca-ide serve` on Linux, paired through a revocable link).
- **Phone:** connects over LAN or Tailscale with no account, or through Orca Relay, which requires sign-in. A **Needs you** list collects tool approvals.
- **Second human:** each paired client gets a revocable token with full control. Orca's docs say pairing "is not an enterprise read-only or per-repository sandbox".
- **Likely friction:** worktree-first design, Android in beta, and no full TUI. Uncertain: whether terminal-mode Claude prompts reach the Needs-you list.
- Sources: [ways to run](https://orca.dev/docs/ways-to-run) · [mobile](https://orca.dev/docs/mobile) · [remote servers](https://orca.dev/docs/remote-servers) · [SSH](https://orca.dev/docs/ssh) · [session history](https://orca.dev/docs/agents/session-history)

### OpenChamber

*Desktop, web/PWA, VS Code extension and mobile apps. The agent is OpenCode. Documented, v2.9.1.*

It runs **OpenCode, not Claude Code**, and the desktop app bundles the OpenCode CLI. It is strong on devices: QR pairing, an end-to-end encrypted private relay, and revocation per device. But it needs another harness, which loses native Claude Code and its plugins. Android is a canary APK. Source: [README](https://github.com/openchamber/openchamber).

### AionUi

*Desktop and WebUI. Documented, v2.2.2 (2026-09-09).*

A general assistant with a built-in engine. It reaches Claude Code through ACP adapters rather than the terminal UI. The WebUI ships one `admin` account, and phone access is through the browser or a chat bot (Telegram and others). It fits personal-assistant work better than continuing a Claude Code workspace. Sources: [README](https://github.com/iOfficeAI/AionUi) · [WebUI guide](https://github.com/iOfficeAI/AionUi/wiki/WebUI-Configuration-Guide).

### Vibe Kanban

*Web UI. Sunsetting.*

The README now opens with "Vibe Kanban is sunsetting". The closure announcement dated 2026-04-10 is reported by the earlier report and was not re-read. Every task runs in a git worktree. Behind a hostname, set `VK_ALLOWED_HOSTS`, or every request returns 403. Not recommended for new setups. Source: [README](https://github.com/BloopAI/vibe-kanban).

### Paradev (formerly Superset)

*Desktop on macOS, experimental Linux, no Windows. Mobile apps and a management CLI.*

Every task gets its own worktree. The mobile app and remote access need the **Pro** plan, and cloud workspaces need Team or Ultra. Chat mode lets you approve actions with a click. It is a poor fit here: no Windows app, mandatory worktrees, and remote access behind a paywall. Source: [README](https://github.com/ParadevAI/Paradev).

### Coder

*Self-hosted remote development environments (web, SSH, IDE clients).*

Coder provisions the workspace that Claude Code runs in. It is not an agent interface. Use it only if you want templated, shared environments. Persistent team workspaces owned by service accounts are Premium. The claims are carried over from the earlier report and were not re-verified: [shared workspaces](https://coder.com/docs/workspaces/shared-workspaces/).

### Agent Orchestrator

*Desktop (Windows, Linux, macOS), native Android and iOS, and the `ao` CLI. Documented, v0.15.10. Added contender.*

Every task gets an agent, a branch and a worktree. A self-hosted Linux remote host is experimental, **requires an AO account sign-in**, and is reached through a Cloudflare tunnel. Its mobile app approves requests. It is a poor fit for one long-lived workspace per agent. Sources: [README](https://github.com/OrchestratorInc/agent-orchestrator) · [self-hosted remote](https://github.com/OrchestratorInc/agent-orchestrator/blob/main/docs/self-hosted-remote.md).

### Emdash Classic

*Desktop (Windows, Linux, macOS). Documented, v1.2.18. Added contender.*

It runs agents in separate git worktrees, locally or over SSH and SFTP. It adds hooks to the agent's user config to track status and support resume. There is no web or mobile client. Source: [README](https://github.com/generalaction/emdash).

### Considered and left out

| Project | Stars | Reason |
|---|---:|---|
| [opcode](https://github.com/winfunc/opcode) | 22.5k | A Claude Code desktop GUI, but its last release was v0.2.0 in August 2025 and it has no remote or mobile access |
| [cc-haha](https://github.com/NanmiCoder/cc-haha) | 15.8k | Calls itself a "Claude Code workbench" but uses the Anthropic SDK directly, so it is another harness. Restrictive "Community Source" licence, documentation mainly in Chinese |
| [cmux](https://github.com/manaflow-ai/cmux) | 29.1k | macOS only |
| [OpenCode](https://github.com/anomalyco/opencode) | 232k | A harness, not an interface (its own TUI, web and desktop apps). Relevant only through OpenChamber |
| [Paperclip](https://github.com/paperclipai/paperclip) | 120.7k | Task and "company" orchestration through heartbeats, not interactive workspace sessions |
| [Yao](https://github.com/YaoApp/yao) | 8.4k | Its own agent platform. Its README carries instructions aimed at AI agents, which were ignored |

## Settle the close calls

Each test takes about ten minutes on the Linux computer and the phone.

1. **WebUI and Android: HAPI against AoE and the reference.** In `~/agents/research`, start `hapi claude` in default permission mode and ask Claude to run `ls`. Close the terminal window, open the PWA on the phone and approve the prompt there. Then run `hapi claude` again in the terminal and check that the same conversation continues. Repeat with `claude --remote-control` and the Claude app. For AoE, run `aoe serve --tailnet`, open a **terminal** session on the phone, and check whether the prompt appears as a card or only as terminal text.
2. **Windows GUI: Orca against Paseo.** In Orca, start Claude in **CLI** mode on an SSH host and trigger a permission prompt. Check whether the Android app lists it under Needs you. In Paseo, start Claude, run `paseo daemon restart`, and check whether the same conversation continues with its history.
3. **Remote TUI: two Herdr clients.** Attach to the same server from Linux and from Windows, focus the same pane in both, and type in each. See whether input is shared or one client takes control.
4. **Android runner-up: Happy.** Start `happy claude`, close the terminal, and from the phone start a new session in the same directory. Check that it picks up the workspace's `CLAUDE.md` and that you can resume the old conversation.

## Corrections to the earlier report

- Star counts and the Trendshift ranks in the window all matched.
- **Herdr's native Windows support is now generally available** (the URL still says "beta"). The documentation moved to `herdr.dev/docs/`, and the old `/tui/docs/` links still work.
- **Happy:** no product is called "Happy Harness". The Desktop app runs Happy's own loop by default, and the original CLI is officially in "maintenance mode".
- **T3 Code** imports existing sessions as lossy copies rather than resuming them.
- **Vibe Kanban's** README now says it is sunsetting.
- **Paseo's** relay is off by default and needs no account.
- **Orca** (169k stars), **Agent Orchestrator**, **tuios** and **Emdash** were missing from the earlier report. **Claude Code's own Remote Control** now covers the web and Android cases for Pro and Max subscribers.

## Where to resume

- Run the four tests above before choosing. Record what you observe here as **Tested**, with the date.
- Pending decision: whether the remote server runs Linux. If it does, all of the tmux tools remain options. If it does not, only Herdr, tuios, HAPI, Orca and Claude Code remain.
