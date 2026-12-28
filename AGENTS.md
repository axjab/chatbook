---
title: AGENTS.md
description: "Entry file for AI contributors: where things live and where to go for each task"
type: note
tags: [chatbook, ai, governance]
created: 2026-11-22
updated: 2026-12-27
---

# Chatbook — entry file for AI contributors

Chatbook is a **public**, human-readable knowledge base ([axjab/chatbook](https://github.com/axjab/chatbook)): what was learned, decided and done, by subject. This file only routes. It holds no knowledge and no rules.

**Before any change, read [_meta/rules.md](_meta/rules.md).** It is the single home of the owner's rules: never publish secrets, never touch dotfiles (`.index`, `.pindex`, `.gitignore`), no code files, approved suffixes, frontmatter, and branch/PR rules.

## Where things live

| Folder | What it holds |
|---|---|
| [troubleshoot/](troubleshoot/CONTEXT.md) | one record per hardware or software problem and its fix |
| [security/](security/CONTEXT.md) | YubiKey, PAM, sudo, GPG, SSH, disk unlock: notes, setup cheatsheets, task lists |
| [ai-mastery/](ai-mastery/CONTEXT.md) | AI agents, Claude Code skills, self-hosted infrastructure (Forgejo, SFTPGo) |
| [entertainment/](entertainment/CONTEXT.md) | film preferences, viewing history, watchlists and recommendations |
| [naming/](naming/CONTEXT.md) | prompts and registries for naming devices and services |
| [host-doctor/](host-doctor/README.md) | the Host Doctor diagnostics project |
| `_meta/` | [rules.md](_meta/rules.md): the repository rules |
| `_templates/` | blank starters: a new page is a copy of one of these |
| [README.md](README.md) | the human index of every page |

## Route by task

| If the owner asks… | Go to first | Then |
|---|---|---|
| to solve a problem with hardware, a device, drivers, display, dock, audio, Wi-Fi, desktop or an app | [troubleshoot/CONTEXT.md](troubleshoot/CONTEXT.md) and search its records | the related subject folder, then official docs and the web |
| about a YubiKey, sudo, PAM, GPG, SSH or LUKS | [security/CONTEXT.md](security/CONTEXT.md) | the topic page and its `.todo.md` |
| about AI agents, skills or the infrastructure milestones | [ai-mastery/CONTEXT.md](ai-mastery/CONTEXT.md) | [ai-mastery.todo.md](ai-mastery/ai-mastery.todo.md) |
| about films, movie preferences, viewing history or recommendations | [entertainment/CONTEXT.md](entertainment/CONTEXT.md) | [movie-history.md](entertainment/movie-history.md) |
| to name a device or service | [naming/CONTEXT.md](naming/CONTEXT.md) | the matching prompt |
| where to resume a subject | that subject's `CONTEXT.md` | its `.todo.md` |
| to record something new | [_meta/rules.md](_meta/rules.md) and the folder's `CONTEXT.md` | copy from `_templates/` |

## The one rule

Read only what the task needs: this file, one folder's `CONTEXT.md`, then the pages it points at. Don't read the whole repository.
