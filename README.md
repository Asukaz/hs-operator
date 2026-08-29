# HS Operator

`hs-operator` defines the versioned operating model for the **HighScore Ecosystem**.

The ecosystem contains two distinct products:

1. **HighScore** — the external business product for technically experienced learners, especially existing IT professionals transitioning toward AI-related roles.
2. **HS Operator Platform** — the internal AI-native management and workflow product used to operate HighScore.

This separation is intentional. HighScore creates customer value; HS Operator provides the management, coordination, workflow, and future automation capability used to build and run it.

## Product A — HighScore

The canonical customer value chain is:

`Role → Map → Discover → Guide → Apply`

1. **Role** — design a transition path from an existing IT background to suitable target roles.
2. **Map** — provide a structured capability and knowledge system.
3. **Discover** — find and curate the best free learning resources and courses.
4. **Guide** — distill the highest-value material so learners can focus on what matters instead of spending hundreds of hours starting from zero.
5. **Apply** — connect acquired capabilities to job requirements, skill gaps, job seeking, and job applications.

HighScore is not only a website. Web, X, LinkedIn, video, and future channels are product/distribution surfaces through which HighScore value can reach users.

### HighScore execution system

HighScore is operated through four first-class execution areas that are expected to become dedicated execution Agents:

`Intelligence → Knowledge → Web / SEO → Convert`

Their detailed Agent contracts remain **TBD**.

## Product B — HS Operator Platform

HS Operator Platform is the internal management product used by the Founder and AI management team to coordinate HighScore.

It owns the operating-system problem space: shared context, product/project management workflows, coordination, review, GitHub/Notion operating structure, future skills, integrations, and automation.

The platform should not be confused with the **HS Operator Agent**, which is one management role operating inside the platform.

## Management team

The target ChatGPT management model contains six persistent roles:

### Portfolio layer

- **Founder View** — executive/portfolio view across both products.
- **HS Operator Agent** — cross-product system coordinator and shared-state owner.

### HighScore business-product layer

- **HS Product Agent** — WHAT + WHY for HighScore.
- **HS Project Agent** — WHEN + HOW OF DELIVERY for HighScore.

### HS Operator Platform layer

- **Operator Product Agent** — WHAT + WHY for the HS Operator Platform.
- **Operator Project Agent** — WHEN + HOW OF DELIVERY for the HS Operator Platform.

The Founder / CEO remains the ultimate decision-maker.

## Architecture

```mermaid
flowchart TB
    F[Founder / CEO]
    FV[Founder View\nPortfolio executive view]
    O[HS Operator Agent\nCross-product coordination]

    F --> FV
    F --> O
    FV <--> O

    subgraph HSP[Product A — HighScore]
      HP[HS Product Agent]
      HJ[HS Project Agent]
      I[Intelligence Agent — TBD]
      K[Knowledge Agent — TBD]
      W[Web / SEO Agent — TBD]
      C[Convert Agent — TBD]
      HP <--> HJ
      I --> K --> W --> C
    end

    subgraph OPP[Product B — HS Operator Platform]
      OP[Operator Product Agent]
      OJ[Operator Project Agent]
      OP <--> OJ
    end

    O <--> HP
    O <--> HJ
    O <--> OP
    O <--> OJ

    F --> HP
    F --> HJ
    F --> OP
    F --> OJ
```

## Source-of-truth model

- **GitHub** — stable/versioned architecture, role contracts, operating principles, and implementation artifacts.
- **Notion** — live product state, product specs, projects, tasks, weekly plans, reviews, decisions, risks, and current operating status.
- **ChatGPT management agents** — working interfaces that use the GitHub contracts and current Notion state.

The intended refresh sequence is:

`GitHub architecture → Notion operating data → ChatGPT agent prompts → operation`

## Repository structure

```text
README.md
AGENTS.md
roles/
  founder-view.md
  hs-operator.md
  hs-product-agent.md
  hs-project-agent.md
  operator-product-agent.md
  operator-project-agent.md
  product-agent.md          # deprecated compatibility pointer
  project-agent.md          # deprecated compatibility pointer
docs/
  ECOSYSTEM_ARCHITECTURE.md
  OPERATING_MODEL.md
  CHATGPT_AGENT_SETUP.md
  WEEK_1.md
```

## Phase 1 principle

Remain management-first and manual-first while the model is being validated.

Do not prematurely introduce autonomous Agent-to-Agent orchestration, scheduled synchronization, or detailed execution-Agent contracts. Separate the two products and make ownership/data boundaries clear first.
