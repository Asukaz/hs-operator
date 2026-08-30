# HighScore Ecosystem Architecture

## 1. Portfolio model

The HighScore Ecosystem contains two products with different users, value propositions, roadmaps, delivery streams, and success criteria.

| Product | Type | Primary users | Purpose |
|---|---|---|---|
| **HighScore** | External business product | Existing IT professionals and technically experienced AI learners | Help users transition toward AI-related roles through Role → Map → Discover → Guide → Apply |
| **HS Operator Platform** | Internal platform product | Founder and HighScore AI management/execution team | Manage, coordinate, review, and eventually automate how HighScore is operated |

The two products belong to one portfolio but must not share an undifferentiated product backlog or project backlog.

## 2. Product A — HighScore

HighScore's canonical customer value chain is:

`Role → Map → Discover → Guide → Apply`

- **Role** — transition-path design based on an existing IT background.
- **Map** — structured capability and knowledge system.
- **Discover** — curated high-quality free learning resources.
- **Guide** — distillation of the highest-value material into an efficient learning route.
- **Apply** — connection from acquired capability to job requirements, gaps, job seeking, and applications.

These are product capabilities, not merely web pages.

### Shared knowledge/data foundation

HighScore's website and social channels should not become separate sources of truth.

The underlying HighScore knowledge/data layer is GitHub-backed and should contain reusable structured data and distilled knowledge such as:

- roles and transition paths;
- capabilities and knowledge topics;
- courses and learning resources;
- source evidence and metadata;
- capability/resource mappings;
- distilled explanations and recommendations;
- important sections, prerequisites, what to skip, and why something matters;
- job/skill signals where applicable.

The core principle is:

`Create/maintain knowledge once → render and distribute it through multiple surfaces.`

Web lessons, SEO pages, X posts, LinkedIn posts, videos, and future surfaces may reuse or adapt the same underlying knowledge objects.

### Two primary traffic engines

HighScore uses two primary traffic/acquisition strategies built on the same knowledge foundation.

#### Structured Guide — SEO-first

The Structured Guide is optimized primarily for durable search and structured learning/navigation.

Typical characteristics:

- persistent web pages;
- capability- and role-linked curriculum structure;
- lessons, guides, comparisons, roadmaps, and resource pages;
- strong internal linking and information architecture;
- long-lived search discoverability;
- SEO and future AI-search discoverability.

Its primary surface is Web / SEO, but Structured Guide content may also be adapted into social posts, videos, newsletters, or other formats.

#### Living Guide — social-first

The Living Guide is optimized primarily for freshness, interpretation, frequency, reach, and interaction.

Typical inputs include:

- new courses/resources;
- vendor/model/product updates;
- new GitHub projects;
- practitioner insights;
- job-market signals;
- important AI news or techniques.

HighScore adds judgment and distillation: what changed, why it matters, which capability/role it affects, and what a learner should actually learn or do.

Its primary surfaces are X, LinkedIn, video, and other social/distribution channels, but durable Living Guide insights may later be incorporated into web lessons, capability pages, Discover entries, or Structured Guide content.

### Content crossover is intentional

Structured Guide and Living Guide are **not separate content silos** and are **not defined by exclusive channels**.

Examples of intentional crossover:

- a durable lesson or roadmap can be repackaged into X, LinkedIn, or video;
- a high-performing social insight can be expanded into an SEO lesson or guide;
- distilled social content can enrich existing web lessons;
- structured web data provides authority and depth for social publishing;
- social feedback can reveal which structured content deserves expansion.

The distinction is therefore primarily about **traffic strategy and publishing cadence**:

- **Structured Guide** = SEO-first, durable, structured.
- **Living Guide** = social-first, frequent, timely, interactive.

Both consume the same HighScore knowledge/data foundation.

### Product surfaces

HighScore can reach users through multiple surfaces:

- Web product
- X
- LinkedIn
- Video
- Newsletter / email in the future
- Other interfaces in the future

The website is therefore one HighScore surface, not the definition of HighScore itself.

### Execution organization

HighScore retains four first-class execution areas:

`Intelligence → Knowledge → Web / SEO → Convert`

They are expected to become dedicated execution Agents/teams when deliberately designed.

- **Intelligence** — external signals and opportunities.
- **Knowledge** — validation, structure, classification, mapping, distillation, and reusable knowledge assets.
- **Web / SEO** — customer-facing web product, Structured Guide, search-oriented publishing, and implementation.
- **Convert** — Living Guide, social/content distribution, video, campaigns, conversion, and outcome-oriented work.

The chain above remains a useful simple value-flow shorthand, but the more accurate content dependency model is:

```text
                Intelligence
                     │
                     ▼
                 Knowledge
                  ↙       ↘
         Web / SEO         Convert
      Structured Guide   Living Guide
                  ↘       ↙
             feedback / signals
                     │
                     └────→ Intelligence / Knowledge
```

Web / SEO and Convert can therefore consume Knowledge in parallel; Convert is not required to wait for a Web publication, and Web can incorporate distilled insights first surfaced through social work.

Detailed execution-agent contracts remain TBD in the current phase.

## 3. Product B — HS Operator Platform

HS Operator Platform is analogous to an internal centralized management/release/operating platform supporting the business product.

Its product problem space includes:

- shared management context;
- product-management workflows;
- project/delivery-management workflows;
- portfolio visibility;
- agent coordination;
- GitHub/Notion operating structure;
- workflow skills;
- integrations;
- review loops;
- future automation and orchestration.

HS Operator Platform should be treated as a real product with its own roadmap, specs, projects, releases, and success criteria.

It should not become a runtime dependency for the core HighScore customer experience unless a deliberate architecture decision later requires that.

## 4. Management organization

The management layer is split by product while retaining two portfolio-level roles.

```text
Founder / CEO
│
├── Founder View
│   └── executive portfolio interface
│
├── HS Operator Agent
│   └── cross-product coordination and shared state
│
├── HighScore
│   ├── HS Product Agent
│   └── HS Project Agent
│
└── HS Operator Platform
    ├── Operator Product Agent
    └── Operator Project Agent
```

### Portfolio roles

**Founder View**
- executive picture across both products;
- priorities, health, decisions, risks, trade-offs, and Founder attention;
- does not own a product backlog or execute work.

**HS Operator Agent**
- global shared state;
- cross-product consistency;
- cross-agent coordination;
- dependency/risk/conflict detection;
- reconciliation between Product and Project state;
- does not replace product-specific Product or Project Agents.

### HighScore roles

**HS Product Agent**
- owns WHAT + WHY for the HighScore business product;
- owns customer, problem, value proposition, Role/Map/Discover/Guide/Apply, product priorities, traffic/content architecture, and business-product success criteria.

**HS Project Agent**
- owns WHEN + HOW OF DELIVERY for HighScore;
- manages HighScore roadmap delivery, weekly planning, milestones, blockers, dates, and later coordination of HighScore execution Agents.

### Operator Platform roles

**Operator Product Agent**
- owns WHAT + WHY for the HS Operator Platform;
- treats Founder, management Agents, future execution Agents, and human team members as internal users;
- defines workflows, management UX, agent behavior requirements, information architecture, and automation requirements.

**Operator Project Agent**
- owns WHEN + HOW OF DELIVERY for the HS Operator Platform;
- manages delivery of Notion/GitHub operating changes, agent prompts, workflows, skills, integrations, and automation.

## 5. Source-of-truth layers

### GitHub — versioned/stable truth

GitHub owns:
- ecosystem architecture;
- role contracts;
- operating principles;
- governance boundaries;
- versioned technical/implementation artifacts;
- HighScore canonical structured product/knowledge data where appropriate.

### Notion — dynamic operating truth

Notion owns:
- current Product state;
- Product decisions/specs;
- Projects and Tasks;
- planning cycles;
- reviews;
- blockers/risks;
- current operating status.

Every Product/Project record must use a real relation to one operating context:

- `HighScore`
- `HS Operator`
- `Portfolio`

The canonical Notion databases, relations, and required views are defined in `docs/NOTION_OPERATING_MODEL.md`.

### ChatGPT — management interface

ChatGPT Agents use the versioned role contract and the relevant live Notion state.

A common operating principle is:

`GitHub tells the Agent who it is; Notion tells the Agent what is happening now.`

## 6. Planning separation

HighScore and HS Operator may share the same Monday-to-Sunday calendar Week but must have distinguishable product goals.

Example:

```text
2026-08-24 → 2026-08-30

HighScore
- business-product outcomes

HS Operator
- management/platform outcomes
```

The Product Agent split and Project Agent split exist specifically to prevent the two products from collapsing into one mixed backlog.

## 7. Design references

External inspirations are documented separately in `docs/DESIGN_REFERENCES.md`.

They are references for patterns and mechanisms, not definitions of HighScore or requirements to copy a particular product.

## 8. Phase boundary

Current management roles may be implemented now.

Detailed HighScore execution Agents remain intentionally TBD:

- Intelligence Agent
- Knowledge Agent
- Web / SEO Agent
- Convert Agent

Their design should occur only after Product and Project context is sufficiently clear.
