---
title: Troubleshooting records
description: "How to look up, apply and add fixes for hardware and software problems"
type: note
tags: [troubleshoot, hardware, index]
created: 2026-12-07
updated: 2027-01-02
---

# troubleshoot — fixes for hardware and software problems

One job: answer "how do I fix this?" from problems already solved. **Look here first** whenever the owner reports a problem with a device, driver, display, dock, peripheral, desktop session or application.

## Records

Each record's status lives in its own frontmatter.

| Record | Problem |
|---|---|
| [kata-shared-memory-debian.md](kata-shared-memory-debian.md) | Kata VM stalls, SSH hangs, docker exec times out or the guest IP changes |
| [displaylink-debian13-niri.md](displaylink-debian13-niri.md) | DisplayLink USB-C dock driver, EVDI module errors, monitors lost after a kernel update |
| [screen-sharing-niri-wayland.md](screen-sharing-niri-wayland.md) | browsers cannot share the full screen on niri/Wayland |
| [dualsense-stick-drift.md](dualsense-stick-drift.md) | diagnose and plan repair for a drifting DualSense analog stick |
| [kata-microvm-freeze-debian13.md](kata-microvm-freeze-debian13.md) | SSH to a Kata microVM keeps dropping because the VM freezes when `/dev/shm` is overcommitted |

## Look up a fix

1. Match the problem against each record's frontmatter: `symptoms`, `hardware` and `tags`. For example, `grep -il 'dock' troubleshoot/*.md`.
2. Read only the records that match. Check the record's `status` and `updated` date. Say if the owner's setup differs (OS release, compositor, hardware).
3. If nothing matches, check the related subject folder (for example [security/](../security/CONTEXT.md) for YubiKey hardware), then official documentation and the web. Tell the owner that no record existed.
4. Distinguish a known fix from a new suggestion. Don't claim a fix worked until the owner confirms it.

## Record format

- One problem per file, named `<subject>-<platform>.md` in kebab-case (for example `displaylink-debian13-niri.md`).
- Start from [_templates/troubleshoot-record.md](../_templates/troubleshoot-record.md).
- Frontmatter adds `status`, `hardware` and `symptoms` to the standard fields. `status` is one of `open` (not yet fixed), `reported` (procedure recorded, outcome not confirmed), `resolved` (owner confirmed the fix) or `superseded` (replaced by another record, which it links to).
- Keep private details out: generic hardware models are fine; serial numbers, private addresses and credentials are not ([rules](../_meta/rules.md), rule 1).

## Add or update a record

When a new problem is solved, or a fix is confirmed or found stale, offer to update or add a record and its row in the table above. Content changes follow the publish-and-notify steps in [_meta/rules.md](../_meta/rules.md).
