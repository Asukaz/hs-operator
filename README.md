# HS Operator

HS Operator is the operating-system layer for HighScore's virtual product team.

It does **not** replace Notion, GitHub, ChatGPT, Grok/X, or Codex. It defines how those systems and AI roles work together.

## Core model

```text
Signals (X / Grok / Web / Manual)
              ↓
          Notion HQ
              ↓
        Product Agent
              ↓ approved decision
        Project Agent
              ↓ ready for dev
          Codex / Dev
              ↓
            GitHub
              ↓
         highscore.ai
              ↓
           Metrics
              └────→ Product
```

## Source-of-truth boundaries

- **Notion** — live operational state: roadmap, tasks, decisions, snapshots, and later signals/releases/metrics.
- **HS Operator** — workflow rules: roles, sequencing, gates, and reusable procedures.
- **GitHub** — code, production data, commits, pull requests, and delivery evidence.
- **ChatGPT** — Product and Project management runtime.
- **Codex** — development runtime.
- **Grok/X** — signal collection, not product decision-making.

## Repository layout

```text
AGENTS.md
ops/
  HS_OPERATOR.md
  NOTION_SCHEMA.md
  roles/
    product-manager.md
    project-manager.md
    developer.md
  skills/
    hs-daily/SKILL.md
    product-scan/SKILL.md
    product-review/SKILL.md
    project-sync/SKILL.md
    weekly-review/SKILL.md
    dev-task/SKILL.md
    release-sync/SKILL.md
integrations/
  notion/README.md
  github/README.md
  grok/README.md
  codex/README.md
```

## v0.1 rule

Start human-readable and deterministic where possible. Do not build a bot framework, message bus, or autonomous multi-agent runtime yet. First prove the Product → Project → Dev loop using real HighScore work.

## Daily entry point

Use the `hs-daily` skill to run the operating cycle. Codex should treat `AGENTS.md` as the repository entry point and only execute implementation work that satisfies the Developer role's readiness rules.
