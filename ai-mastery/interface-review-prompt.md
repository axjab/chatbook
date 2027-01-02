---
title: Prompt for ranking agent interfaces
description: "Prompt for evaluating and ranking agent interfaces across four devices"
type: note
tags: [ai, agents, interfaces]
created: 2026-12-10
updated: 2027-01-02
---

# Evaluate and rank agent interfaces

Use the attached comparison report as a starting point. Evaluate every product it covers, including Agent Deck and CloudCLI. Add directly relevant contenders with more than 5,000 GitHub stars. Verify material claims against current official documentation, releases, or source code.

## Device inventory

- One remote server
- One local Linux computer
- One local Windows computer
- One Android phone

All four are bare metal. The remote server's OS is unspecified. State any platform requirements that affect your findings.

## What matters

Each agent has its own workspace directory and can handle multiple responsibilities there. For each interface, check whether you can select an existing directory, launch or resume its agent, and continue in the same workspace. Use Claude Code as the reference and identify products that require another harness.

Where cross-device access is supported, verify whether another client can reconnect to the same conversation and act on pending approvals. Explain any required worktrees, companion services, hosted relays, paid plans, or setup steps.

## Deliver the comparison

Rank products separately for **local TUI, remote TUI, WebUI, Android UI, and optional Windows GUI**. Identify the best TUI for both local and remote use if one qualifies. Distinguish a full TUI from a management CLI, an Android app from a mobile browser or SSH client, and a Windows desktop app from a browser interface.

For each ranking, name the winner, runner-up, and decisive tradeoff. Base the ranking on how easily you can select a workspace, launch or resume the agent, and reconnect. Use verified GitHub stars and dated Trendshift results as adoption context.

Include a compact comparison table and a short profile of each product. Show a concrete launch and resume example, where the agent runs, what limits its access, what a second human can see or control, and the most likely friction. Link to sources and distinguish tested behavior from documented or uncertain claims. If a close result hinges on an unknown, give the shortest practical test that would settle it.

## Related pages

- Comparison report: [Choosing an agent interface for two Workshops](agents-report.md)
- Ranked comparison: [Agent interfaces ranked](agent-interfaces.md)
