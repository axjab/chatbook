---
title: Designing and improving Claude Code skills
description: "Lessons from building a hands-on tutor for a project spanning multiple repositories"
type: note
tags: [ai, agents, claude-code, skills, learning]
created: 2026-12-01
updated: 2026-12-01
---

# Designing and improving Claude Code skills

## What to learn from bundled skills

Start with the workflow. Look for the trigger, the inputs the skill needs, the order in which it gathers evidence and acts, and the condition that tells it the work is complete. Where a skill invokes tools, ask what those tools contribute and how the skill responds when one fails. Claude Code distinguishes prompt-driven bundled skills from built-in commands implemented by the application. Use the documented skill format for behavior you want to reproduce. [Claude Code skills documentation](https://code.claude.com/docs/en/skills)

One `SKILL.md` can define a useful workflow. Keep its instructions focused on what must happen each time. Link to supporting files when a specific step needs a long reference, a reusable example, or an experiment script. Career Ops uses a shared skill to route requests to distinct workflow files. Its structure fits the number and variety of workflows it supports. [Career Ops repository](https://github.com/career-ops-hq/career-ops)

## Decisions from building the tutor

- Use an explicitly invoked skill for a temporary role in the current conversation. The tutor uses `/tutor on` and `/tutor off`. The skill can guide tool use, and session permissions govern actual tool access.
- Put permanent teaching rules in the skill, learner preferences in a personal preferences file, and project findings in a project journal. A preference such as “one command at a time” can travel across projects. A finding about which worker handles a request belongs with the project evidence.
- Teach business intent first. Trace a real input to an outcome. Across repositories, identify the caller, receiver and data exchanged, with references to both ends. Say which rationale the sources document and which rationale is an inference.
- Give the learner a small local experiment. State the directory and command, ask them to predict the result, and discuss what they observed. Change one input to exercise a boundary case. Connect that outcome to the Go or other language feature that implements it. A missing prerequisite is evidence about the environment where the command ran.
- Check learning with a new case. The learner should be able to explain the outcome and why it changes in everyday language.

## Improve one lesson at a time

1. Capture the original request, what happened, and the outcome you wanted. For example, “I got three commands and couldn't tell which one to run first.”
2. Change one preference or tighten the relevant instruction. For example, “Give one command, its working directory, and the output to look for, then wait.” Remove a redundant rule when it competes with the task.
3. Run the same prompt in a fresh session against the same checkout and environment. Look for the behavior you asked for. Try a second workflow that could expose a regression, such as a cross-repository call after testing a local CLI.
4. Commit durable changes to the skill source so you can see why each change was made and revert it if needed.

**Status:** The tutor design and its archive were prepared. A live Workshop lesson that crosses a repository boundary remains to be verified. Use the learner's ability to explain the rule from observed results as the completion check.
