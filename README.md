# HS Operator

`hs-operator` defines the top-level operating model for HighScore.

HighScore is primarily an **AI learning and career-transition product for technically experienced learners, especially existing IT professionals moving toward AI-related roles**.

## HighScore product value

The canonical user-facing product value chain maps directly to the HighScore web menu:

`Role → Map → Discover → Guide → Apply`

1. **Role — Design the transition path.** Help an existing IT professional identify suitable target roles based on their current background and experience.
2. **Map — Structure the knowledge system.** Show the capabilities and knowledge required for the target role in a clear, connected capability map.
3. **Discover — Find the best free learning resources.** Curate high-quality free courses and learning resources so learners do not need to search across hundreds of sources themselves.
4. **Guide — Distill what actually matters.** Abstract and organize the highest-value parts of large learning resources into a curriculum guide, reducing the need to spend hundreds of hours learning everything from the beginning.
5. **Apply — Turn learning into job outcomes.** Connect acquired knowledge and capabilities to real job requirements, skill gaps, job seeking, and job applications.

HighScore therefore does more than provide a course directory: it helps a learner move from **where should I go next?** to **I am ready to apply for the job.**

### Product vs. execution architecture

These are two different models and should not be mixed:

- **User-facing product value:** `Role → Map → Discover → Guide → Apply`
- **Internal execution architecture:** `Intelligence → Knowledge → Web / SEO → Convert`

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

The normal execution flow is:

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
