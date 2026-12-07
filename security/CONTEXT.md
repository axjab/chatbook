---
title: Security notes
description: "Where to start for YubiKey, PAM, sudo, GPG, SSH and disk-unlock questions"
type: note
tags: [security, index]
created: 2026-12-07
updated: 2026-12-07
---

# security — hardware-backed authentication and host security

One job: hold what was learned and decided about authentication on the owner's Linux hosts. Pages describe designs, evidence and safe procedures; they never hold secrets or private host details ([rules](../_meta/rules.md), rule 1).

## Subfolders

| Folder | Holds |
|---|---|
| [pam/](pam/fundamentals.md) | how Linux PAM works, with an isolated lab |
| `yubikey/` | everything YubiKey: concepts, per-topic notes, setup cheatsheets, task lists |

## Start here, by question

| Question | Read first |
|---|---|
| What can a YubiKey do? | [yubikey/yubikey-fundamentals.md](yubikey/yubikey-fundamentals.md), then [yubikey/applications.md](yubikey/applications.md) (unreviewed) |
| Set something up on a new host | the cheatsheets: [sudo-fido-setup.md](yubikey/sudo-fido-setup.md), [gpg-yubikey-setup.md](yubikey/gpg-yubikey-setup.md), [touch-notifications-setup.md](yubikey/touch-notifications-setup.md) |
| Why was it designed this way? | the topic note: [sudo-pam.md](yubikey/sudo-pam.md), [gpg-gopass.md](yubikey/gpg-gopass.md), [touch-notifications.md](yubikey/touch-notifications.md), [ssh.md](yubikey/ssh.md), [luks-fido2.md](yubikey/luks-fido2.md), [web-sso.md](yubikey/web-sso.md), [script-auth.md](yubikey/script-auth.md) |
| Which key is enrolled where? | [yubikey/registrations.md](yubikey/registrations.md) (public summary only) |
| Where to resume? | [yubikey/integration.todo.md](yubikey/integration.todo.md), then [yubikey/sudo-pam.todo.md](yubikey/sudo-pam.todo.md) |
| Build the `auth` CLI | [yubikey/auth-cli.md](yubikey/auth-cli.md); its code belongs in a separate repository |

A YubiKey that misbehaves as hardware (not detected, no touch prompt) is also a troubleshooting question: check [troubleshoot/](../troubleshoot/CONTEXT.md) too.

## Page shapes

- **Cheatsheet** (`*-setup.md`): step-by-step setup for one host, with verification and rollback.
- **Topic note** (`*.md`): design, evidence labelled Verified/Reported/Decided/Proposed/Pending, and recovery.
- **Task list** (`*.todo.md`): open work and the exact resume point.

New pages start from [_templates/](../_templates/).
