# HighScore Agent Instructions

This repository defines the top-level operating model for the **HighScore Ecosystem**.

Before changing or using the model, read:

1. `README.md`
2. `docs/ECOSYSTEM_ARCHITECTURE.md`
3. `docs/OPERATING_MODEL.md`
4. `docs/NOTION_OPERATING_MODEL.md`
5. `docs/AGENT_RUNTIME_PROTOCOL.md`
6. `docs/CHATGPT_AGENT_SETUP.md` when configuring or validating management agents
7. `docs/WEEK_1.md`
8. `docs/DESIGN_REFERENCES.md` when external inspiration/context is relevant

## Two-product rule

The ecosystem contains two products:

- **HighScore** — external business product.
- **HS Operator Platform** — internal management/workflow product serving HighScore.

Always identify which product a decision, spec, project, task, risk, or review belongs to. Use `Portfolio` only for genuinely cross-product items.

## Management runtime

Use `.agents/skills/hs-management/SKILL.md` for portfolio sync, product decisions, project planning, weekly reviews, role routing, and Codex handoffs. The shared command and permission contract is `docs/AGENT_RUNTIME_PROTOCOL.md`.

## Management role routing

Use the role definition that matches the requested work:

- Founder executive/portfolio view → `roles/founder-view.md`
- Cross-product/global coordination → `roles/hs-operator.md`
- HighScore WHAT + WHY → `roles/hs-product-agent.md`
- HighScore WHEN + HOW OF DELIVERY → `roles/hs-project-agent.md`
- HS Operator Platform WHAT + WHY → `roles/operator-product-agent.md`
- HS Operator Platform WHEN + HOW OF DELIVERY → `roles/operator-project-agent.md`

`roles/product-agent.md` and `roles/project-agent.md` are deprecated compatibility pointers and must not be used as the canonical prompts for new persistent management chats.

## HighScore business-product model

HighScore customer value:

`Role → Map → Discover → Guide → Apply`

HighScore uses one shared GitHub-backed knowledge/data foundation across web and social surfaces.

Its two primary traffic engines are:

- **Structured Guide** — SEO-first, durable, structured, primarily Web / SEO.
- **Living Guide** — social-first, frequent, timely, interactive, primarily Convert/social distribution.

These are not separate content silos. Content reuse and crossover are intentional in both directions.

HighScore execution organization retains the shorthand:

`Intelligence → Knowledge → Web / SEO → Convert`

Do **not** interpret this as a rigid publishing pipeline. For traffic/content work, the more accurate dependency is:

```text
Intelligence
    ↓
Knowledge
  ↙     ↘
Web/SEO  Convert
  ↘     ↙
feedback / signals
```

Web / SEO and Convert may both consume Knowledge directly.

The four HighScore execution Agents remain **TBD**. Do not invent detailed execution-agent responsibilities unless the Founder explicitly asks to design them.

## HS Operator Platform model

HS Operator Platform is an internal product. Its scope includes management workflows, information architecture, agent coordination, GitHub/Notion structure, skills, integrations, reviews, and future automation.

Do not confuse **HS Operator Platform** with **HS Operator Agent**.

## Source-of-truth rule

- GitHub = stable/versioned architecture and role contracts; also canonical structured HighScore data/knowledge where appropriate.
- Notion = live product/project operating state using the relationship model in `docs/NOTION_OPERATING_MODEL.md`.
- ChatGPT Agents = working interfaces that consume both.

The expected update sequence is:

`GitHub → Notion → ChatGPT prompts → operation`

## Phase 1 rule

Remain manual-first and framework-first.

Do not introduce autonomous orchestration, scheduled sync, automatic Agent-to-Agent handoffs, or detailed execution-Agent contracts as an accidental side effect of the management refresh.
