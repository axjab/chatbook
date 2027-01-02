---
title: Chatbook
description: "Index of the public conversational knowledge base"
type: note
tags: [chatbook, index]
created: 2026-11-22
updated: 2027-01-02
---

# Chatbook

What was learned, decided and done, sorted by subject. Each page says where things stand and what to do next.

## Fix a problem

- [Kata VM stalls on Debian](troubleshoot/kata-shared-memory-debian.md) — check shared memory and SSH addresses
- [DisplayLink dock on Debian 13](troubleshoot/displaylink-debian13-niri.md): install the driver, and get the monitors back after a kernel update
- [Share the full screen on niri / Wayland](troubleshoot/screen-sharing-niri-wayland.md): make browsers share the whole monitor
- [DualSense stick drift](troubleshoot/dualsense-stick-drift.md): diagnose drift and plan controller repair
- [Kata microVM freezes and drops SSH](troubleshoot/kata-microvm-freeze-debian13.md): size VM memory to fit the host's `/dev/shm`

## Set something up

- [Sudo with a YubiKey touch](security/yubikey/sudo-fido-setup.md): passwordless sudo with FIDO2
- [GPG and gopass with a YubiKey](security/yubikey/gpg-yubikey-setup.md): decrypt without a passphrase
- [Touch notifications](security/yubikey/touch-notifications-setup.md): a desktop alert when the key wants a touch

## Security

**YubiKey basics**
- [Fundamentals](security/yubikey/yubikey-fundamentals.md): OTP, FIDO2 and how the hardware behaves
- [Applications](security/yubikey/applications.md): FIDO, OpenPGP, PIV, OATH and what each is for (**unreviewed**)
- [Registrations](security/yubikey/registrations.md): where the keys are enrolled

**Using the YubiKey**
- [sudo and PAM](security/yubikey/sudo-pam.md): design and safeguards · [task list](security/yubikey/sudo-pam.todo.md)
- [PAM fundamentals](security/pam/fundamentals.md): how PAM works, with a safe lab
- [GPG and gopass](security/yubikey/gpg-gopass.md): card-backed decryption and backup checks
- [SSH](security/yubikey/ssh.md): hardware-backed SSH options
- [Disk encryption](security/yubikey/luks-fido2.md): unlocking LUKS with FIDO2
- [Web logins](security/yubikey/web-sso.md): passwordless sign-in with Pocket ID
- [Touch notifications](security/yubikey/touch-notifications.md): research behind the setup guide
- [Script authentication](security/yubikey/script-auth.md): an experimental idea
- [Auth CLI prompt](security/yubikey/auth-cli.md): handoff for building a YubiKey command-line tool
- [Integration task list](security/yubikey/integration.todo.md): login screen, disk unlock and other pending tasks

## AI and self-hosting

- [Overview](ai-mastery/overview.md): goals, agent basics and the learning plan · [next steps](ai-mastery/ai-mastery.todo.md)
- [Designing Claude Code skills](ai-mastery/claude-code-skills.md): lessons from building a tutor skill
- [One project, three agent roles](ai-mastery/multiple-roles.md): OpenCode and Claude Code side by side
- [Agent interfaces ranked](ai-mastery/agent-interfaces.md): TUI, web, Android and Windows options for Claude Code agents
- [Earlier agent interface report](ai-mastery/agents-report.md): background research · [ranking prompt](ai-mastery/interface-review-prompt.md)
- [Daily AI model and harness lineup](ai-mastery/model-lineup.md): chosen Claude, OpenCode Go, Vaaya, OpenRouter, Z.ai and local-model roles, costs and privacy limits
- [Balancing AI work across models](ai-mastery/model-load-balancing.md): model and effort level per role, cost comparison, live sources and a local-LLM plan
- [General-purpose chat interface](ai-mastery/general-purpose-chat-interface.md): LobeHub decision, Open WebUI fallback and checks before deployment
- [Agent in a Kata microVM](ai-mastery/kata-agent-sandbox.md): install Kata for Docker, prove VM isolation, run Claude Code inside
- [CLI and TUI design skill](ai-mastery/cli-tui-design.bookmark.md): Bubble Tea designer skill, install command and local status
- [SFTPGo with Pocket ID](ai-mastery/sftpgo-pocketid-virtual-folders.md): sign-in and virtual folders
- [SFTPGo getting started](ai-mastery/sftpgo-getting-started.md): reference copy of the official guide
- [Interactive terminal forms with the ask tool](ai-mastery/ask-tool-forms.md): HTML forms and booldeck in chat, answers as JSON
- [oh-my-pi (omp) harness notes](ai-mastery/oh-my-pi.md): forms, todos, prewalk, collab, sessions, hooks and other gems
- [General agent concepts](ai-mastery/agent-concepts.md): models, harnesses, tools, context, memory, permissions and verification

## Entertainment

- [Movie history and preferences](entertainment/movie-history.md): film tastes, confirmed viewing reactions, saved watchlist and previous recommendations

## Other projects

- [Host Doctor](host-doctor/README.md): local health checks and USB presence detection
- Naming: [devices](naming/device-names.md) and [services](naming/service-names.md)

## Reading these notes

- Statuses tell you how sure a note is: **Verified** (seen working), **Reported** (said to work), **Decided**, **Proposed**, **Pending** or **Unknown**.
- Dates are snapshots, not live status.
- **Unreviewed** pages haven't been checked by the owner yet.
- This repository is public: no secrets, private addresses or device serials.

AI assistants: start at [AGENTS.md](AGENTS.md).
