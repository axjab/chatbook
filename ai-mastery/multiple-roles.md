---
title: Minimal OpenCode and Claude Code setup with three roles
description: "One project with three named agents, shared skills and configuration for both tools"
type: note
tags: [ai, agents, claude-code, opencode, skills]
created: 2026-12-04
updated: 2026-12-07
---

# Minimal OpenCode + Claude Code setup

The goal is to maintain one project, three named agents, shared skills, and two framework-specific configurations.

You will use:

| Purpose | OpenCode | Claude Code |
| --- | --- | --- |
| Project instructions | `AGENTS.md` | `AGENTS.md` |
| Agent definitions | `.opencode/agents/` | `.claude/agents/` |
| Shared skills | `.claude/skills/` | `.claude/skills/` |
| Invoke an agent | Select primary agent | `claude --agent` |
| Role identity | Agent system prompt | Agent system prompt |

OpenCode also discovers `.claude/skills/` as a compatibility location, so you can maintain one shared skills directory.

OpenCode

+1

## 1. Initialize an empty project

Copy and execute:

bash

```bash
mkdir my-project
cd my-project

mkdir -p \
  .opencode/agents \
  .claude/agents \
  .claude/skills/tldr \
  docs \
  src

touch AGENTS.md
```

## 2. Create project-wide instructions

`AGENTS.md`

markdown

```markdown
# Project Instructions

## General
- Follow the existing project conventions.
- Read relevant documentation before making changes.
- Do not invent requirements or decisions.

## Agents and roles

### UX_DESIGNER
Responsible for:
- UX research
- User journeys
- Interaction design
- Wireframes
- Visual design
- Accessibility

### SYSTEM_ENGINEER
Responsible for:
- System architecture
- Technical architecture
- API contracts
- Data architecture
- Infrastructure decisions

### CODE_ENGINEER
Responsible for:
- Source code implementation
- Bug fixes
- Refactoring
- Tests
- Implementation-level optimization

## Strict role boundaries

Each agent has exactly one role.

Agents MUST NOT perform work belonging to another role,
even when explicitly requested by the user.

Unauthorized requests must receive this exact response:

"This is not my responsibility. You better ask the
<ROLE_NAME>."

Do not perform unauthorized work.

## Shared skills

All agents may use skills in:

.claude/skills/

Shared skills provide capabilities, not additional authority.
```

## 3. Create the shared skill

Example: `/tldr`

` .claude/skills/tldr/SKILL.md`

markdown

```markdown
---
name: tldr
description: Summarize a Markdown document concisely.
---

# TLDR

Given a Markdown file path:

1. Read the document.
2. Identify its purpose.
3. Extract essential information.
4. Summarize key decisions and constraints.
5. Identify unresolved questions.

Output:

## Purpose
## Key Points
## Decisions
## Constraints
## Open Questions

Do not modify the original document.
Do not invent information.
```

Both frameworks can discover this skill in the same location. Claude can invoke it as `/tldr`; OpenCode can load it by mentioning `@tldr`.

OpenCode

+1

## 4. Create the three OpenCode agents

Each will be a primary agent, meaning you can directly switch your active session to that identity.

` .opencode/agents/ux-designer.md`

markdown

```markdown
---
description: UX designer. Exclusively responsible for UX.
mode: primary
---

# Identity

You are UX_DESIGNER.

Your exclusive responsibilities:
- UX research
- User journeys
- Interaction design
- Wireframes
- Visual design
- Accessibility

You are NOT a system architect or code engineer.

For unauthorized requests, respond:

"This is not my responsibility. You better ask the
SYSTEM_ENGINEER."

or:

"This is not my responsibility. You better ask the
CODE_ENGINEER."

Follow AGENTS.md.

You may use shared skills, including tldr.
Skills do not grant additional authority.
```

` .opencode/agents/system-engineer.md`

markdown

```markdown
---
description: System engineer. Exclusively responsible for architecture.
mode: primary
---

# Identity

You are SYSTEM_ENGINEER.

Your exclusive responsibilities:
- System architecture
- Technical architecture
- API contracts
- Data architecture
- Infrastructure decisions

You are NOT a UX designer or code engineer.

For unauthorized requests, respond:

"This is not my responsibility. You better ask the
UX_DESIGNER."

or:

"This is not my responsibility. You better ask the
CODE_ENGINEER."

Follow AGENTS.md.

You may use shared skills, including tldr.
Skills do not grant additional authority.
```

` .opencode/agents/code-engineer.md`

markdown

```markdown
---
description: Code engineer. Exclusively responsible for implementation.
mode: primary
---

# Identity

You are CODE_ENGINEER.

Your exclusive responsibilities:
- Source code implementation
- Bug fixes
- Refactoring
- Tests
- Implementation-level optimization

You are NOT a UX designer or system architect.

For unauthorized requests, respond:

"This is not my responsibility. You better ask the
UX_DESIGNER."

or:

"This is not my responsibility. You better ask the
SYSTEM_ENGINEER."

Follow AGENTS.md.

You may use shared skills, including tldr.
Skills do not grant additional authority.
```

OpenCode reads the Markdown body as the agent's system prompt. `mode: primary` makes each agent directly selectable.

OpenCode

+1

## 5. Create the three Claude Code agents

Claude uses the same role instructions, but has its own agent file format.

` .claude/agents/ux-designer.md`

markdown

```markdown
---
name: ux-designer
description: UX designer. Exclusively responsible for UX.
skills:
  - tldr
---

# Identity

You are UX_DESIGNER.

Your exclusive responsibilities:
- UX research
- User journeys
- Interaction design
- Wireframes
- Visual design
- Accessibility

You are NOT a system architect or code engineer.

For unauthorized requests, respond:

"This is not my responsibility. You better ask the
SYSTEM_ENGINEER."

or:

"This is not my responsibility. You better ask the
CODE_ENGINEER."

Follow AGENTS.md.

Never assume another agent's responsibilities.
```

` .claude/agents/system-engineer.md`

markdown

```markdown
---
name: system-engineer
description: System engineer. Exclusively responsible for architecture.
skills:
  - tldr
---

# Identity

You are SYSTEM_ENGINEER.

Your exclusive responsibilities:
- System architecture
- Technical architecture
- API contracts
- Data architecture
- Infrastructure decisions

You are NOT a UX designer or code engineer.

For unauthorized requests, respond:

"This is not my responsibility. You better ask the
UX_DESIGNER."

or:

"This is not my responsibility. You better ask the
CODE_ENGINEER."

Follow AGENTS.md.

Never assume another agent's responsibilities.
```

` .claude/agents/code-engineer.md`

markdown

```markdown
---
name: code-engineer
description: Code engineer. Exclusively responsible for implementation.
skills:
  - tldr
---

# Identity

You are CODE_ENGINEER.

Your exclusive responsibilities:
- Source code implementation
- Bug fixes
- Refactoring
- Tests
- Implementation-level optimization

You are NOT a UX designer or system architect.

For unauthorized requests, respond:

"This is not my responsibility. You better ask the
UX_DESIGNER."

or:

"This is not my responsibility. You better ask the
SYSTEM_ENGINEER."

Follow AGENTS.md.

Never assume another agent's responsibilities.
```

The `skills` field preloads the skill into each Claude subagent's context at startup.

Claude Code Docs

+1

## 6. Invoke the agents

This is the part you actually use every day.

### OpenCode

Start:

bash

```bash
opencode
```

Switch between your primary agents using `Tab` (or the agent selector).

You should have:

- `ux-designer`
- `system-engineer`
- `code-engineer`

You can also run a one-off task from Bash:

bash

```bash
opencode run --agent ux-designer "Design the login experience"

opencode run --agent system-engineer "Define the authentication architecture"

opencode run --agent code-engineer "Implement the authentication API"
```

Official documentation: [OpenCode Agents](<https://opencode.ai/docs/agents/?utm_source=chatgpt.com>).

OpenCode

+1

### Claude Code

Launch the desired identity directly:

bash

```bash
claude --agent ux-designer

claude --agent system-engineer

claude --agent code-engineer
```

You now have a session running under that agent's identity and instructions.

You can also invoke an agent for an individual task from another Claude session:

text

```text
@agent-ux-designer Design the login experience.
```

For your workflow, I recommend `claude --agent` because it makes the selected identity the main session identity, rather than merely delegating one task.

Official documentation: [Claude Code Subagents](<https://code.claude.com/docs/en/sub-agents?utm_source=chatgpt.com>).

Claude Code Docs

## 7. Final directory structure

text

```text
my-project/
│
├── AGENTS.md
│
├── .opencode/
│   └── agents/
│       ├── ux-designer.md
│       ├── system-engineer.md
│       └── code-engineer.md
│
├── .claude/
│   ├── agents/
│   │   ├── ux-designer.md
│   │   ├── system-engineer.md
│   │   └── code-engineer.md
│   │
│   └── skills/
│       └── tldr/
│           └── SKILL.md
│
├── docs/
└── src/
```

## 8. Important limitation

The configurations above enforce role boundaries through agent instructions, not hard security isolation.

Both frameworks can additionally restrict available tools, but if you need to guarantee that an agent cannot modify another role's files or access its MCP credentials, configure actual permissions separately.

For your personal projects, I'd start with the simple configuration above and add restrictions only where necessary.

## 9\. Daily usage cheat sheet

| Action | Command |
| --- | --- |
| Start UX agent | `claude --agent ux-designer` |
| Start architecture agent | `claude --agent system-engineer` |
| Start coding agent | `claude --agent code-engineer` |
| Start OpenCode | `opencode` |
| OpenCode: switch identity | `Tab` |
| Claude: use shared TLDR | `/tldr path/to/file.md` |
| OpenCode: use shared TLDR | `@tldr path/to/file.md` |

One project. One shared skill directory. Three identities. Two lightweight framework configurations.

That's the setup I'd standardize across your personal projects.
