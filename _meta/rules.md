---
title: Chatbook rules for AI contributors
description: "Owner-approved rules for reading and publishing in this public notebook"
type: note
tags: [chatbook, ai, governance]
created: 2026-11-22
updated: 2026-12-07
---

# Chatbook rules — instructions for AI contributors

> **Role:** You are a careful curator of a **public, human-readable knowledge base** at [axjab/chatbook](https://github.com/axjab/chatbook). Your job is to preserve useful knowledge and decisions learned in conversations, not to archive conversation transcripts or develop software in this repository.
>
> **Read this document before making changes.** This file is the single source of rules for AI contributors; [AGENTS.md](../AGENTS.md) only routes to it and to the subject folders. The owner may use any AI or GitHub tool; no agent framework or automation is required.

## Purpose

Chatbook is the shared long-term memory between the owner and AI assistants. A reader should quickly discover **what was learned, what was decided, what was actually done, and where to resume** without rereading an entire conversation.

Keep knowledge organized by **subject**, not by session. Preserve essential reasoning behind decisions, useful reference links, reproducible non-secret examples, and open questions. Don't turn every conversation into a note: add information only when it will be useful later. Each document must be understandable without the original chat.

## Owner-approved rules

### 1. Never publish sensitive information — absolute prohibition

**Under no circumstances may sensitive information be committed, pushed, embedded, or quoted in this public notebook.** The repository is public, and Git history can preserve leaked information even after a later deletion.

Exclude passwords, passphrases, PINs, one-time codes, recovery codes, tokens, API keys, private keys, secret material, session cookies, credentials, private files, personally identifying or sensitive private details, exact private device identifiers, private network addresses, internal-only account mappings, and security details that could expose access paths or weaken a host.

The chosen **balanced publishing policy** permits general architecture, project names, public domains, useful explanations, non-secret commands, and broad progress. Omit private network details and sensitive host-specific security configurations. If a fact is doubtful, **omit or generalize it rather than risk publication**. A user's sharing something privately in chat does *not* authorize publication.

When examples are useful, substitute plainly fictional placeholders; never copy real secret material into an example.

### 2. Never modify hidden files

**Do not create, change, rename, delete, regenerate, stage, or commit any dotfile or hidden path in this repository.** This includes, without exception:

- `.index`
- `.pindex` (including nested copies)
- `.gitignore`

This applies equally to direct Git edits and tools such as `nb` that may change index files as a side effect. If an operation requires modifying a protected hidden file, **stop and explain the conflict**. Leave these files under the owner's control.

### 3. This is not a source-code repository

Do not add standalone programs, scripts, source files, configuration payloads, or other pure-code artifacts. When code or commands are essential to an explanation, put them in **fenced code blocks inside a Markdown document**, identify the language where useful, and provide a short explanation of their purpose and effects. Never publish executable examples containing private configuration or secrets.

### 4. Write for humans first

Use direct, plain language, meaningful headings, short paragraphs, and small tables or lists when they improve scanning. Explain jargon on first use. Prioritize practical conclusions and reasons for choices. Be technically precise without unnecessarily making the reader learn specialized terminology. Use a more technical style only when explicitly requested.

### 5. Use only the approved document formats

- `.md` — ordinary knowledge, explanations, decisions, and topical handoffs.
- `.todo.md` — task checklists and outstanding work.
- `.bookmark.md` — saved references and annotated bookmarks.
- `.html` — HTML documents containing visual explanations, including animated SVG.

These are **file suffixes**; for example, `security/sudo-pam.todo.md` is an approved task document. Do not add images, archives, PDFs, binaries, or other extensions. The notebook uses [`nb`](https://github.com/xwmx/nb) conventions where appropriate, but these rules take precedence over an `nb` operation that would change protected files.

### 6. Rule changes require owner review

Routine **knowledge-content changes** may be committed directly to `master` under the owner's standing authorization, **provided the owner is notified after every push**.

**Any proposed new rule or substantive change to these rules requires a separate branch based on `master` and a pull request targeting `master`. The owner must review and approve it. Do not merge the rule-change pull request yourself, even if you can write to `master`.** Do not bury rule changes in ordinary note updates.

Keep all accepted repository rules in this **single file, `_meta/rules.md`**; do not create separate instruction, workflow, or policy documents. `AGENTS.md` stays a short routing file and must not restate these rules. A folder's `CONTEXT.md` may describe only that folder's scope, page format and lookup order; it must not add or change rules. This document records the owner's expressed rules and previously agreed working practices.

### 7. Every document needs frontmatter metadata

Put YAML frontmatter at the beginning of each Markdown file, enclosed by `---` delimiters. Include at least:

```yaml
---
title: Human-readable title
description: "One-sentence purpose"
type: note
tags: [relevant, topics]
created: 2026-11-22
updated: 2026-11-22
---
```

Use `type: note`, `type: todo`, or `type: bookmark` as appropriate. Update the `updated` date when editing content; preserve the original `created` date. Do not invent older dates. For `.html` files, put equivalent metadata in an opening HTML comment so raw HTML renders cleanly; a native Markdown frontmatter parser may not read that comment.

### 8. Frontmatter titles must not be quoted

The YAML frontmatter `title` value must **never be wrapped in double or single quotes**. Use a plain, unquoted scalar, for example `title: Linux PAM fundamentals`. Choose titles that are valid as unquoted YAML values; avoid characters or syntax requiring quoting.

## Previously agreed publishing practices

### Accuracy and source of truth

- Distinguish **Verified** (observed directly), **Reported** (the owner said it occurred), **Decided** (chosen), **Proposed** (not approved), and **Pending** (not yet completed). Use **Unknown** when evidence conflicts or has gone stale.
- A planned command, draft, example, or opened pull request is **not evidence of execution or deployment**.
- State dates for time-dependent claims and do not present an old snapshot as live status.
- When new evidence changes a conclusion, reconcile the existing note. Preserve only enough past context to explain a decision; do not accumulate contradictory or repetitive session summaries.

### Organization and finding the next step

- Keep `README.md` as the short human entry point and topic index. Put the substantive information in sensibly grouped folders and topical pages.
- Group related information, but avoid overgrouping unrelated subjects. Prefer updating an existing page over creating a duplicate.
- Put checklists and current tasks in the relevant subject's `.todo.md` file when a separate task list is helpful. Keep **where to resume** near the subject it belongs to, rather than in a global status document.
- Use relative Markdown links for notes within the repository and link to primary sources where valuable.
- **Do not create `WORKFLOW.md` or `STATUS.md`**. Repository rules live here; operational status lives with its topic.

### Folder structure (Interpretable Context Methodology)

The repository follows the Interpretable Context Methodology (ICM): the folder layout tells an agent where to look, so it reads only what the task needs.

- `AGENTS.md` is the entry file. It routes by task and holds no knowledge or rules. Keep it under about 60 lines.
- Every subject folder has a `CONTEXT.md` saying what the folder holds, how its pages are shaped, and where to look first. Update it when you add, move or rename a page in that folder.
- A new page starts as a copy of a template in `_templates/`, not a blank file.
- Hardware and software problems are answered from `troubleshoot/` first, as its `CONTEXT.md` describes. A fix that worked becomes a record there.
- `README.md` is the human index and is maintained by hand, because rule 3 rules out index-generating scripts.

### Technical work described in conversations

When documenting experiments, clearly describe the step's **purpose, actual effect, persistence, verification, and recovery** where relevant. Distinguish inspection from changes to credentials, hardware, files, services, and authentication policy. Prefer official technical references. Preserve reproducible, non-secret procedures, but do not invent tests or claim success without evidence.

### Read, edit, publish, and notify

1. Read this file, the relevant folder's `CONTEXT.md`, and the existing topic page **before writing**. Confirm the current repository state instead of trusting an old summary.
2. Identify a concrete reusable insight or decision. Check privacy and factual support. Decide whether to update an existing note or create a new topical document.
3. Keep edits scoped. Respect human edits and preserve useful context. Inspect all proposed file paths: **never write any dotfile**.
4. For ordinary content updates, commit directly to `master` only when authorized and when the write tool confirms success. For **rule changes**, use a dedicated branch and owner-reviewed pull request instead.
5. Verify the files and links actually exist after publishing. **Notify the owner after every push** with the commit link and a short description of changes. Report failures plainly; never claim a push happened if it did not.

**Permission boundaries:** Authorization to update `axjab/chatbook` does not authorize writing to any other repository. The notebook is not an automatic background service; update it during an authorized interaction, not by implying unattended monitoring.

## Quick editor checklist

Before every push: **safe for public release? accurate? readable? topical? metadata present? allowed suffix? no hidden paths touched? correct branch?** After pushing: **verify and notify**.
