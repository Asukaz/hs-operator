# HighScore Operating Model

## Portfolio

The **HighScore Ecosystem** is a two-product portfolio:

1. **HighScore** — external business product.
2. **HS Operator Platform** — internal management/workflow platform used to operate HighScore.

The two products share one Founder and portfolio context, but they require separate Product and Project ownership contexts.

## Product A — HighScore

HighScore is an AI learning and career-transition product for technically experienced learners, especially existing IT professionals moving toward AI-related roles.

### Customer value

`Role → Map → Discover → Guide → Apply`

| Stage | Customer need | HighScore value |
|---|---|---|
| Role | Where should I transition from my current IT background? | Identify suitable target roles and transition paths. |
| Map | What do I need to know? | Provide a structured capability and knowledge system. |
| Discover | Where should I learn it? | Curate the best free learning resources and courses. |
| Guide | What actually matters in those resources? | Distill the highest-value material into an efficient learning route. |
| Apply | How does this help me get a job? | Connect capability to job requirements, gaps, job seeking, and applications. |

The five stages are product capabilities, not merely web pages. Web, X, LinkedIn, video, and future channels are HighScore surfaces.

### Execution organization

HighScore retains four first-class execution areas:

`Intelligence → Knowledge → Web / SEO → Convert`

These areas are expected to become dedicated execution Agents/teams. Their detailed contracts remain TBD.

## Product B — HS Operator Platform

HS Operator Platform is the internal product used by the Founder and AI team to manage HighScore.

It covers:

- portfolio and shared-state management;
- Product-management workflows;
- Project/delivery-management workflows;
- agent coordination;
- Notion/GitHub operating structure;
- reviews;
- skills and integrations;
- future automation/orchestration.

HS Operator Platform has its own product state, specs, roadmap, projects, and success criteria. It must not be treated as merely a collection of helper scripts.

## Management roles

### Portfolio layer

| Role | Responsibility |
|---|---|
| Founder View | Executive/portfolio view across HighScore and HS Operator |
| HS Operator Agent | Cross-product coordination, shared state, consistency, risks, and dependencies |

### HighScore business product

| Role | Responsibility |
|---|---|
| HS Product Agent | WHAT + WHY for HighScore |
| HS Project Agent | WHEN + HOW OF DELIVERY for HighScore |

### HS Operator Platform

| Role | Responsibility |
|---|---|
| Operator Product Agent | WHAT + WHY for the HS Operator Platform |
| Operator Project Agent | WHEN + HOW OF DELIVERY for the HS Operator Platform |

The Founder / CEO remains the ultimate decision-maker. The management Agents do not form a traditional hierarchy unless the Founder explicitly defines one.

## Current architecture

```mermaid
flowchart TB
    F[Founder / CEO]
    FV[Founder View]
    O[HS Operator Agent]

    F --> FV
    F --> O
    FV <--> O

    subgraph HS[Product A — HighScore]
      HP[HS Product Agent]
      HJ[HS Project Agent]
      I[Intelligence — Agent TBD]
      K[Knowledge — Agent TBD]
      W[Web / SEO — Agent TBD]
      C[Convert — Agent TBD]
      HP <--> HJ
      I --> K --> W --> C
    end

    subgraph OP[Product B — HS Operator Platform]
      OPD[Operator Product Agent]
      OPJ[Operator Project Agent]
      OPD <--> OPJ
    end

    O <--> HP
    O <--> HJ
    O <--> OPD
    O <--> OPJ

    F --> HP
    F --> HJ
    F --> OPD
    F --> OPJ
```

## Information model

Every Product-management and Project-management record must relate to one operating context:

- `HighScore`
- `HS Operator`
- `Portfolio`

This must be a real Notion relation to the canonical Contexts database, not a copied text value, select-only label, or formula-generated link. The full database and view contract is defined in [`NOTION_OPERATING_MODEL.md`](NOTION_OPERATING_MODEL.md).

### GitHub

GitHub owns stable/versioned truth:

- architecture;
- role definitions;
- operating principles;
- governance boundaries;
- versioned artifacts.

### Notion

Notion owns live operating truth:

- current product state;
- decisions;
- specs;
- projects;
- tasks;
- weekly plans;
- reviews;
- blockers and risks.

### ChatGPT

ChatGPT management Agents consume the GitHub role contract and the relevant live Notion state.

## Planning model

HighScore and HS Operator can have work in the same calendar week, but they must be visible as separate product streams.

A planning cycle is one authoritative Monday-to-Sunday Week record with absolute dates. Projects and Tasks relate to that Week; they do not repeat the week name as free text.

The HS Product/Project Agents do not absorb Operator Platform work. The Operator Product/Project Agents do not decide or schedule HighScore customer-product work.

HS Operator Agent coordinates across both when dependencies or conflicts exist.

## Design rule

Separate product ownership before adding automation. Preserve the manual-first operating model until the information boundaries and handoffs are proven useful.
