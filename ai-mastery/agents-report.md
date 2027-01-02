---
title: Choosing an agent interface for two Workshops
description: "Earlier research report on agent interfaces, kept as the input to the ranked comparison"
type: note
tags: [ai, agents, interfaces]
created: 2026-12-09
updated: 2027-01-02
---

# Choosing an agent interface for two Workshops

**Status (2026-12-09):** Documented. Nothing was installed or run. This is the earlier report; [Agent interfaces ranked](agent-interfaces.md) re-checks it and is the page to use.

Research snapshot · December 9, 2026

## Evaluation context

Each personal or professional Workshop contains workspace directories. Each directory belongs to one agent whose responsibilities can include development, review, planning and research. Role instructions live in the workspace and automatic memory is off. A role transition should preserve the directory, agent and conversation. The examples below describe product capabilities documented on the snapshot date. Worktrees, parallel agents and shared accounts are optional product features with distinct implications.

## Popularity and momentum

Stars are rounded GitHub snapshots. For the first ten rows plus CloudCLI, the rank is the best visible daily placement in Trendshift's October 10–December 9 chart. “Outside” means the chart shows no top-25 appearance in that window. Language ranks and overall ranks have different denominators. Coder and Paradev have dated historical results because their retrieved pages used an older layout.

| Project | GitHub stars | Trendshift | Primary reason to consider it |
|---|---:|---|---|
| [Happy](https://github.com/slopus/happy) | 25.0k | [#14 Swift](https://trendshift.io/repositories/19679) | Named humans can steer one agent |
| [Agent of Empires](https://github.com/agent-of-empires/agent-of-empires) | 5.5k | [#15 Rust](https://trendshift.io/repositories/22434) | Full TUI, web controls and optional session containers |
| [AionUi](https://github.com/iOfficeAI/AionUi) | 34.8k | [Outside](https://trendshift.io/repositories/15423) | General-purpose personal assistants and recurring tasks |
| [Vibe Kanban](https://github.com/BloopAI/vibe-kanban) | 29.0k | [Outside](https://trendshift.io/repositories/14921) | Turn issues into parallel agent work and review diffs |
| [HAPI](https://github.com/tiann/hapi) | 5.6k | [Outside](https://trendshift.io/repositories/21772) | Terminal-to-phone continuity, passkeys, multiple runners |
| [Paseo](https://github.com/getpaseo/paseo) | 27.6k | [#25 overall, #6 TypeScript](https://trendshift.io/repositories/23675) | Desktop, web and phone access to your own development hosts |
| [Herdr](https://github.com/herdrdev/herdr) | 55.0k | [#7 Rust](https://trendshift.io/repositories/32084) | A terminal workspace spanning SSH machines |
| [T3 Code](https://github.com/pingdotgg/t3code) | ~94k | [#1 overall](https://trendshift.io/repositories/22711) | Popular multi-provider UI with scoped guest feedback |
| [OpenChamber](https://github.com/openchamber/openchamber) | 13.6k | [Outside](https://trendshift.io/repositories/23325) | Remote and mobile UI for OpenCode |
| [Claude Squad](https://github.com/smtg-ai/claude-squad) | 9.0k | [Outside](https://trendshift.io/repositories/22852) | Lightweight terminal management of parallel Git tasks |
| [CloudCLI](https://github.com/siteboon/claudecodeui), baseline | 15.0k | [Outside](https://trendshift.io/repositories/15586) | Browser access to CLI agents |
| [Coder](https://github.com/coder/coder) | 17.6k | [#21 overall, Sept 18, 2026](https://trendshift.io/repositories/1658) | Provisioned remote environments shared by named people |
| [Paradev, formerly Superset](https://github.com/ParadevAI/Paradev) | 17.3k | [#17 overall, Mar 3, 2026](https://trendshift.io/repositories/19853) | Parallel Git workspaces on personal or shared hosts |

## The seven requested products

### Agent of Empires

**Operation.** Install AoE and its terminal dependencies in the environment that can see the project files. Run a daemon for remote management and use the web dashboard via `aoe serve`. The TUI, command-line interface and web client can work with the same live sessions. The browser includes a streamed terminal and a structured, mobile-friendly view for supported agents. The latter gives a phone user approval cards instead of making them type into a tiny terminal. Linux and macOS are the natural hosts. Use WSL2 for the terminal workflow on Windows, or connect with a Windows browser. [Quick start](https://github.com/agent-of-empires/agent-of-empires/blob/main/docs/quick-start.md) · [Web interface](https://www.agent-of-empires.com/web/)

**Workshop example.** Register `/workspace/task`, `/workspace/chef` and `/workspace/market` as projects. From the TUI select one, start Claude, detach and come back. The CLI equivalent for a fresh session is `aoe add /workspace/chef --launch`. A project can use its normal directory without creating a Git branch. Add a worktree for a parallel code change or choose Docker/Podman when you want a separate runtime. In your architecture, one deployment option is to run AoE inside each existing Workshop using ordinary sessions. Its per-session sandbox option creates a container. Selecting a custom image does not establish that it will reuse your already-running named container and persistent home. [Quick start](https://github.com/agent-of-empires/agent-of-empires/blob/main/docs/quick-start.md) · [Project documentation](https://www.agent-of-empires.com/docs/)

**Two people.** One supported workflow is driver and observer. A teammate opens a read-only link and watches the same live session. CityHall adds self-hosted accounts and workspaces. This adds a service to operate. I found no equivalent promise of per-author messages from two writers on a single AoE session. The viewer link allows observation without granting write access. [Viewer mode](https://www.agent-of-empires.com/web/) · [CityHall](https://cityhall.agent-of-empires.com/docs/) · [Workspace access](https://cityhall.agent-of-empires.com/docs/workspaces/)

### Happy

**Operation.** Happy has two workflows under one name. The original `happy claude` wraps Claude Code in your terminal and lets you continue on your phone. The current platform uses Happy Desktop on Linux, macOS or Windows, Happy Agent on the execution machine, and native iOS/Android clients. The original repository also includes a web client and encrypted relay. The project directs people who want teams or multi-model sessions to the newer Happy Harness. A phone pairs separately with each Happy Agent. [Repository and component map](https://github.com/slopus/happy) · [Migration guide](https://happy.engineering/migrate/)

**Workshop example.** For solo cooking, start the CLI wrapper in `/workspace/household` and ask the same agent to plan meals and then review the shopping list. For a shared professional project, run Happy Agent in team mode on a dedicated machine or suitably provisioned environment. You and a colleague join the same task, see each other's prompts and steer one session. Happy records each author, and the agent is told when the speaker changes. Each member has a separate sign-in. The server supplies the model-provider accounts and bears their usage. [Team server](https://happy.engineering/guides/team-server/)

**Tradeoffs.** Happy documents OS sandbox modes and review for actions crossing the sandbox. Any team member can select Full Access. Everyone on that team server can access the shared projects and tasks, so server membership determines which professional projects are visible. Team sign-in uses WorkOS by default. Also test your exact Praxis commands and resume behavior in Happy Harness before assuming the experience matches native Claude. Desktop/team functionality, the original web client and the original CLI have separate component histories. [Team operation and permissions](https://happy.engineering/guides/team-server/) · [Desktop](https://github.com/slopus/happy-desktop)

### HAPI

**Operation.** Run `hapi hub` on an available host. Start `hapi runner start --workspace-root /workspace` inside each Workshop that should accept remote launches. Use `hapi claude` for a terminal-led session. The free mobile web/PWA includes a remote terminal. The iOS and Android apps are paid downloads with native push. Telegram is optional. A Windows browser can control Linux-hosted runners. Use your own HTTPS endpoint or the optional relay. [Installation, runners and deployment](https://hapi.run/docs/guide/installation) · [FAQ](https://hapi.run/docs/guide/faq)

**Workshop example.** From your phone select the personal machine and `/workspace/market`, then start Claude without an existing terminal. The hub persists history; the runner launches the agent where the files and provider login exist. Restricting runner workspace roots limits what the picker can browse or launch. Keep Workshop's container permissions for commands after launch. Hub and runner versions must remain compatible. [Installation](https://hapi.run/docs/guide/installation)

**Two people and passkeys.** Separate namespaces give two users separate machines and sessions. Sharing one namespace gives both access to its sessions under a common authority. Namespaces are suffixes on the same base secret, a poor boundary between mutually untrusted users. For your professional/personal split, use separate hub secrets if the second human should have access only to professional work. HAPI accepts hardware security keys. The documented relying-party ID is `auth.hapi.run`, even with a self-hosted hub. Your hub stores the public key and mapping. Token rotation invalidates registered passkeys. [Authentication](https://hapi.run/docs/guide/authentication) · [Namespace design](https://hapi.run/docs/guide/namespace) · [Passkey protocol](https://hapi.run/docs/api/client-contract/auth)

### Herdr

**Operation.** Herdr TUI is a persistent terminal workspace for many agents across machines. Save an SSH target once with `herdr machine add`, switch between local and remote machines in one window, or go straight to `herdr --remote workbox`. Each machine owns its processes and sessions. The TUI fits narrow phone screens over SSH. Native Windows TUI support uses ConPTY and has limitations, including no direct single-terminal attach. I did not verify automatic per-agent container provisioning. Run it at the Workshop boundary you intend. A saved SSH connection to the Docker host terminates on that host unless you also arrange entry into the container. [Connecting machines](https://herdr.dev/tui/docs/connecting-machines/) · [Terminal attach](https://herdr.dev/tui/docs/persistence-remote/) · [Windows support](https://herdr.dev/tui/docs/windows-beta/)

**Workshop example.** Keep personal `chef` and professional `task` in distinct named workspaces. In one terminal, switch to the machine whose agent needs attention. If your laptop disconnects, reconnect to the machine running the process. Two colleagues can observe the same terminal through the documented observer interface. One writable controller owns input and resize at a time, and control can be handed over. This is terminal-level handoff. It does not attribute individual prompts to team accounts. [Remote persistence and control](https://herdr.dev/tui/docs/persistence-remote/)

**The phone caveat.** Herdr's desktop app and official iPhone/iPad/Android app use **herdr-core**. Herdr TUI runs its own server. A session launched from Herdr TUI does **not** appear in the official phone app. Use mobile SSH for the same TUI session, evaluate a third-party web bridge such as Ovis, or deliberately adopt the core/app workflow. Two Herdr components on the same machine can otherwise look like a broken session sync. [Official compatibility statement](https://herdr.dev/mobile/) · [Phone SSH workflow](https://herdr.dev/tui/docs/how-to-work/) · [Ovis](https://herdrweb.dev/)

### Paseo

**Operation.** Paseo combines agent chat, editor, terminals, diff review and browser preview. It offers desktop apps for Linux, macOS and Windows, mobile apps, a web UI and remote CLI commands. For a headless host install `@getpaseo/cli` and run `paseo`. The desktop bundles a daemon. Connect directly, by SSH where supported, or through the encrypted relay. A CLI for managing agents is documented; I did not verify a full-screen multi-host TUI comparable to Herdr. [Getting started](https://paseo.sh/docs) · [Connectivity](https://paseo.sh/docs/connectivity) · [Interface walkthrough](https://paseo.sh/docs/why)

**Workshop example.** Run one daemon per Workshop, pair a phone, open the professional project, start Claude and review the resulting diff on desktop. Worktrees let two agents edit independent branches. The official Docker image packages the daemon and web UI. Provider CLIs and authentication still need provisioning in the environment running the agents. If you adopt its image, account for its home directory and persistent data. Installing the daemon as user `a` in your existing image may be less work. [Provider setup](https://paseo.sh/docs/providers) · [Docker and security](https://paseo.sh/docs/security)

**Two people.** Pairing is convenient for one owner's devices. Direct daemon access can be protected with a password, but a trusted client controls that daemon's agents and terminals. I did not find documented per-project guest rights or named joint authorship. A colleague who should see one professional task should not be paired to a daemon that can read your personal files. [Access model](https://paseo.sh/docs/security)

### AionUi

**Operation.** A general-purpose desktop assistant with a web interface, multi-agent support, scheduled jobs and messaging integrations. This is a plausible match for cooking, shopping and admin work even if the directories have no meaningful Git branches. Windows, macOS and Linux desktop are supported. On a headless host, use the packaged standalone `aionui-web` or the repository's `bun run webui`. The browser works from a phone. A CLI that launches the server does not provide a terminal workspace selector. [Repository and examples](https://github.com/iOfficeAI/AionUi) · [WebUI operations](https://github.com/iOfficeAI/AionUi/wiki/WebUI-Configuration-Guide)

**Workshop example.** Select the agent and the chef workspace, ask for a meal plan, and open the same bundled WebUI from a phone. For portability, keep the actual role instructions in the repository and test that the selected provider reads them. AionUi has its own assistants and storage. Standalone WebUI has a different default database from the desktop-bundled WebUI, so running both can make conversations and scheduled jobs appear missing. Persist the data directory for the mode you deploy. [State and deployment](https://github.com/iOfficeAI/AionUi/wiki/WebUI-Configuration-Guide)

**Two people and sandboxing.** The current WebUI explicitly ships one account, `admin`. Its “team” features organize AI agents. Two humans sharing that password act as the same administrator, and resetting it invalidates existing sessions. I did not verify a uniform per-session OS sandbox across its supported agent backends. Keep your two Workshops separate. [WebUI authentication](https://github.com/iOfficeAI/AionUi/wiki/WebUI-Configuration-Guide)

### Vibe Kanban

**Operation.** Run `npx vibe-kanban` on the execution machine. Use its browser interface or desktop workflow to turn issues into workspaces, start agents in Git worktrees and review the changes. A Windows browser can use the remote server. For a remote hostname behind Caddy, set `VK_ALLOWED_HOSTS` or requests can return 403. Plain local mode and the self-hosted collaboration server are different deployments. [Getting started](https://github.com/BloopAI/vibe-kanban/blob/main/docs/getting-started.mdx) · [Repository and remote setup](https://github.com/BloopAI/vibe-kanban)

**Workshop example.** One colleague writes an issue, another launches two implementation attempts, then reviews and comments on the better diff. Shared boards, issues and assignments fit this scenario. Same-session named co-driving was not established. For `chef/`, asking a question without a code change gives this worktree/review workflow little to do. Git worktrees isolate edited files across branches; enforce runtime confinement separately. [Project docs](https://github.com/BloopAI/vibe-kanban/blob/main/docs/index.mdx) · [Team workflow](https://www.vibekanban.com/blog/introducing-vibe-kanban-cloud)

**Maintenance.** Bloop announced its closure April 10, 2026, a 30-day wind-down for its hosted services, and community maintenance for the code. The current repository still links instructions for operating your own Vibe Kanban Cloud. Treat historical hosted-team screenshots as illustrations and budget to operate the service yourself. [Shutdown announcement](https://www.vibekanban.com/blog/shutdown) · [Current repository](https://github.com/BloopAI/vibe-kanban)

## Additional contenders above 5,000 stars

| Project | Interfaces, deployment and isolation | Two-person example and tradeoff |
|---|---|---|
| **T3 Code** | Desktop, web, native iOS/Android and management CLI. Install on each machine with an authenticated provider. Run `t3 serve` headless, `t3 up` for remote access, or `t3 ./project` locally. Windows supported, with a managed WSL runtime. Per-thread approval modes are provider-dependent. Default new-thread mode is Full access unless overridden. Keep the Workshop boundary. | Share a single thread with a guest. They watch live and submit a message for your approval. The link works in one browser for 24 hours, requires T3 Connect and the Labs switch, and omits diffs and file browsing. No equivalent full-screen terminal dashboard verified. [Installation](https://t3.codes/docs/install) · [Permissions](https://t3.codes/docs/permission-modes) · [Guest links](https://t3.codes/docs/guest-links) |
| **Coder** | Self-hosted platform with named users, Terraform workspace templates, SSH, web terminals, IDE clients and a separate native AI agent. A Docker- or VM-backed template determines the runtime boundary. Provision a professional workspace from your Workshop image, then use Claude inside. Windows clients can connect over SSH or browser. | Share the professional workspace with a named colleague. Both can enter the environment, or use a shared terminal multiplexer when they need to observe the same Claude process. The workspace access system is more substantial than a role launcher. Service-account-owned persistent team workspaces have a documented Premium path. [Overview](https://coder.com/docs/) · [Shared workspaces](https://coder.com/docs/workspaces/shared-workspaces/) · [Persistent team deployment](https://coder.com/docs/workspaces/persistent-shared-workspaces/) |
| **Paradev** | Formerly Superset. Desktop IDE plus headless CLI, worktrees, mobile clients for cloud workspaces. macOS desktop, experimental Linux support and no native Windows desktop in the current README. Free local workspaces, Pro remote access, Team/Ultra per-workspace cloud machines. Local worktrees share host privileges. | Invite a colleague to a shared host under Settings → Hosts. This proves shared-machine access. Named simultaneous control of one transcript remains unverified. Price tiers and desktop platform coverage reduce its fit for your Debian-first workflow. [Current platform, plans and FAQ](https://github.com/ParadevAI/Paradev) |
| **OpenChamber** | Desktop on Windows/Linux/macOS, browser, mobile and VS Code integration for OpenCode. Connect to a remote instance over SSH or deploy the web service. Select a role directory and pair a phone by QR. Supports passkeys and per-device revocation. A connected user can exercise the server OS user's file and shell access. | A colleague's paired device can access the instance. Device revocation is useful, but offering project-scoped human permissions requires separate verification. The supported agent is OpenCode. You give up native Claude Code and its plugin workflow on this path. [Repository](https://github.com/openchamber/openchamber) · [Security](https://github.com/openchamber/openchamber/blob/main/SECURITY.md) · [Remote access](https://github.com/openchamber/openchamber/blob/main/packages/docs/content/docs/remote-instances.mdx) |
| **Claude Squad** | Install the terminal program and tmux on the execution host. Use `cs` to start several agents in Git worktrees, inspect a diff, and reattach. SSH handles remote entry. No first-party browser/mobile dashboard or per-session runtime sandbox verified. Select Linux over SSH or WSL for Windows users. A reported native Windows build launches but fails creating a session. | Two trusted people could share tmux through OS access. The product's own unit of work is an agent in a branch. Its deployment needs a separate solution for mobile and cross-host discovery. [Repository](https://github.com/smtg-ai/claude-squad) · [Windows issue](https://github.com/smtg-ai/claude-squad/issues/275) |

## Baselines and open questions

[Agent Deck](https://github.com/asheshgoplani/agent-deck) supplies the original TUI comparison. [CloudCLI](https://github.com/siteboon/claudecodeui) supplies the original browser comparison. Evaluate both under the same rules as the other candidates.

For every product, verify launch directory, role transitions within a session, remote reconnection and cross-device visibility. Distinguish files on the execution host, the agent transcript, the interface database and model-provider credentials. A successful remote connection alone establishes none of their migration or restore properties. The published documentation was reviewed without installing the products in the Workshop image.
