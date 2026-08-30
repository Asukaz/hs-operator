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
3. **Discover** — find, curate, and contextualize the best free learning resources and courses.
4. **Guide** — distill the highest-value material so learners can focus on what matters instead of spending hundreds of hours starting from zero.
5. **Apply** — connect acquired capabilities to job requirements, skill gaps, job seeking, and job applications.

These are product capabilities, not merely five website pages.

HighScore is not only a website. Web, X, LinkedIn, video, and future channels are product/distribution surfaces through which HighScore value reaches users.

### Shared knowledge foundation

HighScore should avoid separate content silos for web and social.

The canonical product/data foundation is a reusable **GitHub-backed knowledge layer** containing structured and distilled assets such as:

- roles and transition paths;
- capability maps and knowledge topics;
- courses and learning resources;
- source/evidence metadata;
- distilled explanations and recommendations;
- role/resource/capability mappings;
- job and skill-demand signals where relevant.

Web lessons, SEO pages, social posts, video, and future surfaces can consume the same underlying knowledge and package it differently.

### Two primary traffic engines

HighScore uses two complementary guide/publishing modes.

#### Structured Guide — SEO-first

The Structured Guide is primarily optimized for durable search acquisition and structured learning navigation.

Typical outputs include:

- role and transition guides;
- capability pages;
- lesson pages;
- learning paths;
- course/resource comparisons;
- evergreen explainers.

Its primary characteristics are **structured, persistent, navigable, internally linked, and SEO-friendly**.

#### Living Guide — social-first

The Living Guide is primarily optimized for freshness, reach, interaction, and ongoing interpretation.

Typical outputs include:

- X posts and threads;
- LinkedIn posts/carousels;
- short video;
- hot-topic analysis;
- new-course/resource commentary;
- timely distilled insights.

Its primary characteristics are **frequent, timely, opinionated, practical, and interactive**.

These are traffic/presentation strategies, not hard content boundaries.

Structured content may be repackaged for social. Living Guide insights may later enrich web lessons, Discover entries, or evergreen guides. Content crossover is intentional because both modes share the same underlying HighScore knowledge foundation.

### HighScore execution system

HighScore retains four first-class execution areas that are expected to become dedicated execution Agents:

- **Intelligence** — identify external signals, opportunities, new resources, market changes, and useful source material.
- **Knowledge** — validate, structure, classify, map, and distill those signals into reusable HighScore knowledge assets.
- **Web / SEO** — turn relevant knowledge into the structured web product and SEO-oriented experiences.
- **Convert** — turn relevant knowledge into social/content distribution, video, campaigns, conversion, and outcome-oriented work.

The historical shorthand remains useful:

`Intelligence → Knowledge → Web / SEO → Convert`

But it is **not a rigid mandatory publication pipeline**.

A more accurate dependency model is:

```mermaid
flowchart TB
    I[Intelligence]
    K[Knowledge]
    W[Web / SEO\nStructured Guide]
    C[Convert\nLiving Guide / Distribution]
    S[Audience / Product Signals]

    I --> K
    K --> W
    K --> C
    W --> S
    C --> S
    S --> I
```

Web / SEO and Convert can both consume Knowledge directly, and feedback from either surface can feed back into Intelligence and Knowledge.

Detailed execution-Agent contracts remain **TBD**.

## Product B — HS Operator Platform

HS Operator Platform is the internal management product used by the Founder and AI management team to coordinate HighScore.

It owns the operating-system problem space: shared context, product/project management workflows, coordination, review, GitHub/Notion operating structure, future skills, integrations, and automation.

The platform should not be confused with the **HS Operator Agent**, which is one management role operating inside the platform.

## Management team

The target ChatGPT management model contains six persistent roles.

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

## Ecosystem architecture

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
      W[Web / SEO Agent — TBD\nStructured Guide / SEO]
      C[Convert Agent — TBD\nLiving Guide / Social / Conversion]
      HP <--> HJ
      I --> K
      K --> W
      K --> C
      W -. signals .-> I
      C -. signals .-> I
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

- **GitHub** — stable/versioned architecture, role contracts, operating principles, design-reference mapping, and implementation artifacts.
- **Notion** — live product state, projects, tasks, weekly cycles, decisions, risks, and current operating status, connected through the relation-backed model in [`docs/NOTION_OPERATING_MODEL.md`](docs/NOTION_OPERATING_MODEL.md).
- **ChatGPT management agents** — working interfaces that use the GitHub contracts and current Notion state.

The intended refresh sequence is:

`GitHub architecture → Notion operating data → ChatGPT agent prompts → operation`

## Design inspirations

HighScore and HS Operator are original products, but several external projects/products are useful design references for specific mechanisms.

Examples include:

- Obsidian-Operator — HS Operator workflow/operating-system inspiration;
- OpenAlternative — structured collection and browsing inspiration;
- AIHOT — high-frequency discovery/intelligence inspiration;
- Xiaohu — Discover + editorial distillation inspiration;
- xueai.app — Structured Guide / persistent web-learning presentation inspiration;
- Gary Chen — Living Guide / social-first ongoing distillation inspiration;
- ShipAny and Li Zheng / Superlinear — future monetization-model references.

See [`docs/DESIGN_REFERENCES.md`](docs/DESIGN_REFERENCES.md) for the detailed mapping. These are references, not specifications to copy.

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
  DESIGN_REFERENCES.md
  OPERATING_MODEL.md
  NOTION_OPERATING_MODEL.md
  CHATGPT_AGENT_SETUP.md
  WEEK_1.md
```

## Phase 1 principle

Remain management-first and manual-first while the model is being validated.

Do not prematurely introduce autonomous Agent-to-Agent orchestration, scheduled synchronization, or detailed execution-Agent contracts. Separate the two products and make ownership/data boundaries clear first.
