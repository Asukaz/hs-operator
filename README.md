# HS Operator

`hs-operator` defines the top-level operating model for HighScore.

HighScore is primarily an **AI learning product for technically experienced learners who want to build with AI**.

Its core value is:

1. Build a complete AI engineering skill map.
2. Help learners find the best learning resources without wasting time.

## Week 1 operating model

```mermaid
flowchart TB
    CEO[Founder / CEO]

    OP[HS Operator\nWhole-system coordination]
    PA[Product Agent\nWHAT + WHY]
    PJ[Project Agent\nWHEN + HOW of delivery]

    CEO --> OP
    CEO --> PA
    CEO --> PJ

    OP <--> PA
    OP <--> PJ
    PA <--> PJ

    subgraph EXEC[HighScore execution system]
      I[Intelligence]
      K[Knowledge]
      W[Web / SEO]
      C[Convert]
      I --> K --> W --> C
    end

    OP -. coordinates global view .-> EXEC
    PA -. clarifies product direction .-> EXEC
    PJ -. plans delivery .-> EXEC
```

The three management roles are **peers**. HS Operator coordinates across the system but does not manage Product Agent or Project Agent hierarchically.

The execution layers are first-class parts of HighScore, but their detailed execution Agents are **TBD**.

The normal value flow is:

`Intelligence → Knowledge → Web / SEO → Convert`

This is a useful model, not a rigid mandatory pipeline. A work item may involve one or several layers.

## Repository structure

```text
README.md
AGENTS.md
roles/
  hs-operator.md
  product-agent.md
  project-agent.md
docs/
  OPERATING_MODEL.md
  WEEK_1.md
```

## Week 1 principle

Define the management framework before automating it.

Week 1 deliberately avoids detailed execution-agent design, autonomous Agent-to-Agent workflows, scheduled orchestration, automatic GitHub ↔ Notion synchronization, and premature implementation contracts.

See:

- [`docs/OPERATING_MODEL.md`](docs/OPERATING_MODEL.md) — the system-level model and boundaries.
- [`docs/WEEK_1.md`](docs/WEEK_1.md) — the current framework phase and non-goals.
- [`roles/`](roles/) — the three ChatGPT role definitions.
