# Codex Integration

Codex is the Developer runtime for HS Operator.

## Responsibilities

- consume tasks that are Ready for Dev / Codex Ready
- inspect the target repository before editing
- implement only approved scope
- run relevant validation
- return branch/PR/check evidence to Project

## Entry point

When Codex works inside `hs-operator`, read root `AGENTS.md` first.

When Codex works inside a target product repository, the task should carry the relevant Product/Project context and acceptance criteria from Notion.

## v0.1

Use Codex interactively or through app automation for supervised development.

## Later

A small deterministic HS Operator runtime may invoke Codex CLI/SDK for unattended Dev dispatch. Avoid treating a Windows batch file as the orchestration architecture; a shell/batch file should only be a thin launcher if needed.
