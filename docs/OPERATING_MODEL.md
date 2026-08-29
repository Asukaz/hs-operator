# HighScore Operating Model

## Product value layer

HighScore is primarily an **AI learning and career-transition product for technically experienced learners, especially existing IT professionals moving toward AI-related roles**.

The canonical user-facing product value chain maps directly to the web menu:

`Role → Map → Discover → Guide → Apply`

| Product stage | User need | HighScore value |
|---|---|---|
| **Role** | Where should I transition next from my current IT background? | Design a transition path and identify suitable target roles. |
| **Map** | What do I need to know for that role? | Provide a structured capability and knowledge system. |
| **Discover** | Where should I learn it? | Find and curate the best free learning resources and courses. |
| **Guide** | Do I need to complete everything from the beginning? | Distill the highest-value material into an efficient curriculum guide. |
| **Apply** | How does this learning help me get a job? | Connect learned capabilities to job requirements, skill gaps, job seeking, and job applications. |

The product journey describes **what value the learner receives**. It is distinct from the internal execution architecture described below.

## Management layer

HighScore currently defines three first-class management roles:

| Role | Primary responsibility |
|---|---|
| HS Operator | Whole-system context and cross-role coordination |
| Product Agent | WHAT + WHY |
| Project Agent | WHEN + HOW OF DELIVERY |

All three report directly to the Founder / CEO and operate as peers.

HS Operator is a coordinator, not the manager of Product Agent or Project Agent.

## Execution layer

HighScore currently defines four first-class internal execution layers:

1. **Intelligence** — first-class execution layer.
2. **Knowledge** — first-class execution layer.
3. **Web / SEO** — first-class execution layer.
4. **Convert** — first-class execution layer.

Their detailed Agent definitions, tools, automation boundaries, and handoff contracts are **TBD**.

The normal execution flow is:

`Intelligence → Knowledge → Web / SEO → Convert`

This expresses how work commonly moves through HighScore. It is **not** a mandatory workflow engine. Work may start in, end in, or span any subset of these layers.

### Canonical distinction

- `Role → Map → Discover → Guide → Apply` = **user-facing product journey and core value**.
- `Intelligence → Knowledge → Web / SEO → Convert` = **internal execution architecture**.

Neither chain should be used as a substitute for the other.

## Current architecture

```mermaid
flowchart TB
    F[Founder / CEO]
    O[HS Operator]
    P[Product Agent]
    J[Project Agent]

    F --> O
    F --> P
    F --> J

    O <--> P
    O <--> J
    P <--> J

    subgraph PRODUCT[User-facing Product Value]
      R[Role]
      M[Map]
      D[Discover]
      G[Guide]
      A[Apply]
      R --> M --> D --> G --> A
    end

    subgraph E[Internal Execution Layers]
      I[Intelligence]
      K[Knowledge]
      W[Web / SEO]
      C[Convert]
      I --> K --> W --> C
    end

    P -. defines product intent .-> PRODUCT
    O -. coordinates global view .-> E
    P -. clarifies product direction .-> E
    J -. plans delivery .-> E
```

## Tool/platform position

At this stage, tools are implementation surfaces, not the operating architecture itself.

- **ChatGPT** is the current runtime for the three management roles.
- **Notion** can hold structured product/project operating information.
- **GitHub** holds repositories, code, versioned artifacts, and implementation history.
- **Codex** will be important for technical implementation, especially Web-related work.
- **HyperFrames** is expected to be relevant to Convert/video-generation work.
- **Grok/X** is an important Intelligence input surface.

These statements do not define detailed execution-agent behavior. That design remains later work.

## Design rule

Define product value, roles, ownership, information structure, and decision boundaries first. Add automation only after the manual operating model is understandable and useful.
