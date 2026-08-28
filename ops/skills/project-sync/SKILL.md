---
name: project-sync
description: "Translate approved HighScore product decisions into projects/tasks, reconcile delivery state with GitHub, surface blockers, and maintain a trustworthy Ready-for-Dev queue."
---

# Project Sync

## Goal

Keep operational delivery state aligned with approved product intent and actual GitHub progress.

## Inputs

- approved Product Decisions
- active Roadmap milestones / Projects
- open Tasks
- GitHub issues / branches / PRs / CI / merged changes
- release state

## Procedure

1. Find approved Product Decisions that require delivery but have no task representation.
2. Create/update the smallest useful milestone/task structure.
3. Reconcile existing task status with GitHub evidence.
4. Identify stale, duplicate, blocked, or no-longer-relevant work.
5. Check each candidate task against Definition of Ready.
6. Promote only eligible work to `Ready for Dev` / `Codex Ready`.
7. Build a prioritized delivery plan.

## Definition of Ready

A task needs:

- clear goal
- linked product intent / decision
- enough context
- acceptance criteria / Definition of Done
- priority
- dependencies resolved or documented
- target repository / area when applicable

## GitHub reconciliation guidance

- no branch/PR/delivery evidence → do not infer In Progress
- active implementation evidence → In Progress
- unresolved dependency or product choice → Blocked
- merged code alone does not prove production deployment when deployment is separate
- mark Done only when Definition of Done is satisfied

## Daily output

```text
P0
- ...

P1
- ...

READY FOR DEV
- ...

BLOCKED
- <task> — <blocker / next action>

STATE CORRECTIONS
- <changes made because evidence differed from Notion>
```
