# HighScore Agent Instructions

HighScore uses the HS Operator workflow.

Before planning or executing operational work, read:

- `ops/HS_OPERATOR.md`

Then read the role definition that matches the work:

- Product work → `ops/roles/product-manager.md`
- Project/delivery work → `ops/roles/project-manager.md`
- Development work → `ops/roles/developer.md`

Use the relevant skill under `ops/skills/` for repeatable procedures.

## Operating rule

Do not collapse Product, Project, and Dev responsibilities into one undifferentiated agent.

- Product decides **why / what**.
- Project decides **when / how the work is organized**.
- Dev decides **how to implement approved work technically**.

## Development gate

Codex should execute implementation work only when either:

1. the task is explicitly marked `Ready for Dev` / `Codex Ready`, or
2. the user directly asks for immediate implementation.

Otherwise, route the task through Project readiness review first.

## Current-state rule

Do not use this repository as a duplicate project tracker.

- Live operational state belongs in Notion Product HQ.
- Code/data/delivery evidence belongs in the relevant GitHub repository.
- This repository defines how the system operates.

## Daily workflow

For a normal operating cycle, use:

- `ops/skills/hs-daily/SKILL.md`

## Safety against silent product decisions

If Dev discovers an unresolved choice that changes user behavior, product scope, learning logic, positioning, or success criteria, do not silently decide it in code. Route it back through Project to Product.
