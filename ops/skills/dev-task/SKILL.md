---
name: dev-task
description: "Execute an approved HighScore development task: inspect the repo, implement only the defined scope, validate the result, and return branch/PR evidence plus blockers or product questions."
---

# Dev Task

## Goal

Deliver one approved HighScore task with minimal scope drift and verifiable implementation evidence.

## Preconditions

Proceed when either:
- the task is `Ready for Dev` / `Codex Ready`, or
- the user explicitly asks for immediate implementation.

## Procedure

1. Read root `AGENTS.md` and task context.
2. Inspect existing files/patterns before editing.
3. Check implementation against acceptance criteria.
4. Implement the smallest coherent change.
5. Run relevant tests/build/lint/data validation/targeted checks.
6. Review changed files for accidental scope expansion.
7. Create/update branch or PR as appropriate.
8. Return delivery evidence to Project.

## Product-question rule

If implementation exposes an unresolved choice that changes user behavior, product scope, learning logic, positioning, or success criteria, route it back to Product via Project rather than silently deciding it.

## Rules

- Never claim a check passed unless it ran successfully.
- Never claim release/deployment unless verified.
- Avoid unrelated refactors.
- Preserve repository conventions unless the task explicitly changes them.
