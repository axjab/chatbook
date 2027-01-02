---
title: General-purpose self-hosted chat interface
description: "Decision and pending checks for a mobile-friendly self-hosted AI chat interface"
type: note
tags: [ai, self-hosting, chat, mobile]
created: 2026-12-13
updated: 2026-12-13
---

# General-purpose self-hosted chat interface

**Status (2026-12-13): Decided.** LobeHub is the primary candidate, with Open WebUI as the fallback. Installation, deployment and compatibility tests are pending. Recheck by 2027-03-13.

## What was decided and why

The goal is a beginner-friendly, general-purpose chatbot interface that can be self-hosted and used on mobile. The owner selected LobeHub; use Open WebUI if LobeHub fails an essential deployment, agent-integration or mobile requirement.

Happy was rejected for this decision because it is primarily a mobile interface for coding agents. Community reports describe reliability problems, but this evaluation did not establish a hands-on failure. The separate [agent interface comparison](agent-interfaces.md) addresses coding-agent workspaces and has different criteria.

## Components and mobile access

- LobeHub documents [connecting external agents](https://github.com/lobehub/lobehub/blob/canary/docs/usage/agent/connect-external-agents.mdx), including coding agents, through a connected execution device. Open WebUI documents [connecting agents](https://docs.openwebui.com/getting-started/quick-start/connect-an-agent/), including Claude Code and Codex through Open Terminal.
- A local model server such as [llama.cpp](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md) or LM Studio is optional. It runs models and exposes an API; the interface, model server, model and agent runtime have different roles. A compatible model API does not automatically provide an existing agent session or its approval workflow.
- LobeHub has official Android and iOS apps. A [project discussion](https://github.com/lobehub/lobehub/discussions/15275) reports that connecting to a self-hosted server requires a community account and developer mode for a custom URL. Confirm current behavior and whether account services or other third parties receive conversation data. An [older issue](https://github.com/lobehub/lobehub/issues/17429) reports mobile problems with external coding agents; current behavior remains untested.
- Open WebUI can be used in a mobile browser or through the independent [Conduit app](https://conduit.mobile/docs/open-webui/) for Android and iOS. Conduit documents a self-hosted UnifiedPush option for Android; check other [notification paths](https://conduit.mobile/docs/push-notifications/) separately.

## Data and licensing

Self-hosting puts the server application and its stored data under the operator's control. Configured model providers, external tools, search services, notification services and mobile clients may receive or store data needed for their functions. Verify the actual configuration and data paths.

As assessed on 2026-12-13, [LobeHub's license](https://github.com/lobehub/lobehub/blob/main/LICENSE) adds restrictions to Apache 2.0, including a commercial derivative-distribution condition. A [project discussion](https://github.com/lobehub/lobehub/discussions/16717) describes its native mobile app as closed source. [Open WebUI's license documentation](https://docs.openwebui.com/license/) describes branding conditions and says the license is not OSI-approved. Review the current terms for the intended use; licensing and control of self-hosted data are separate questions.

## Where to resume

Before deployment, check:

1. Whether current Android and iOS apps connect to the intended self-hosted LobeHub server, including account and relay dependencies.
2. Markdown, chat history, attachments and behavior after a phone disconnects.
3. Whether the intended agent runtime can be started or connected, distinguishing new sessions from attachment to already-running sessions.
4. Mobile tool approvals, cancellation and notifications, including any third-party notification delivery.
5. Authentication, network exposure, backups, updates and the license for the intended deployment.
6. If an essential check fails, evaluate the equivalent Open WebUI and Conduit path before switching.
