---
title: CLI and TUI design skill for Bubble Tea
description: "Preferred skill for CLI and TUI design discussions, with its install command and local installation status"
type: bookmark
tags: [ai, skills, tui, cli, bubbletea, design]
created: 2026-12-22
updated: 2026-12-22
---

# CLI and TUI design skill for Bubble Tea

**Status (2026-12-22):** Verified — installed locally and listed by `skillfish`; the skill and its repository were inspected.

When a conversation turns to designing a CLI or TUI, use the **bubbletea-designer** skill from Human Frontier Labs.

## Install command

```bash
npx skillfish add human-frontier-labs-inc/human-frontier-labs-marketplace bubbletea-designer
```

## What the skill does

It designs Bubble Tea terminal interfaces (Go, Charmbracelet ecosystem) through six steps:

1. **Requirement analysis** — features, keyboard or mouse interaction, data types, single or multi-view, and special needs such as progress or real-time updates.
2. **Component mapping** — selects primary, supporting and styling components, with a reason and alternatives for each.
3. **Pattern selection** — ranks up to 3–5 relevant examples from a 46-entry Charm example inventory.
4. **Architecture design** — Model/Init/Update/View structure, component hierarchy, message flow, state and rendering plan, with ASCII diagrams.
5. **Workflow generation** — ordered phases, dependencies, example file references and test checkpoints.
6. **Design report** — combines the analyses into a specification with code scaffolding and a suggested file layout.

It covers installers and package managers (progress tracking and step indication), dashboards, file managers, forms and wizards, data and log viewers, monitoring tools, chat interfaces and menus. Example requests: "Design a TUI for...", "Build an installation progress tracker", "Which Bubble Tea components should I use for...".

## Local state

Verified 2026-12-22 with `npx skillfish list`: installed globally for Claude Code, Codex, OpenCode and Qwen Code. Run the install command again only if the skill is removed.

## Scope and caveats

- The skill is Bubble Tea and Go specific. For Ratatui, Textual, Ink or framework-agnostic CLI/TUI work, use a matching design skill instead.
- The source repository is small (6 GitHub stars), at version 1.0.0, last updated 2026-12-08. Treat generated architecture as a starting point and read its references before implementing.
- Source: [human-frontier-labs-inc/human-frontier-labs-marketplace — bubbletea-designer](https://github.com/human-frontier-labs-inc/human-frontier-labs-marketplace/tree/master/plugins/bubbletea-designer)
