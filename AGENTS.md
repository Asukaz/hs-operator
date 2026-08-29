# HighScore Agent Instructions

This repository defines the top-level HighScore operating model.

Before changing the model, read:

1. `README.md`
2. `docs/OPERATING_MODEL.md`
3. `docs/WEEK_1.md`

Then use the role definition that matches the requested management work:

- Whole-system coordination → `roles/hs-operator.md`
- Product WHAT + WHY → `roles/product-agent.md`
- Project WHEN + HOW of delivery → `roles/project-agent.md`

## Current design constraints

- HighScore's canonical user-facing product value chain is `Role → Map → Discover → Guide → Apply`.
- The five stages map directly to the product/web-menu model:
  - **Role** — transition path for existing IT professionals.
  - **Map** — structured capability and knowledge system.
  - **Discover** — best free learning resources and courses.
  - **Guide** — distilled curriculum that focuses learners on the highest-value material.
  - **Apply** — connection from learned capabilities to jobs, skill gaps, job seeking, and applications.
- HS Operator, Product Agent, and Project Agent are peer roles reporting directly to the Founder / CEO.
- HS Operator coordinates across their work but does not manage the other two hierarchically.
- HighScore currently has four first-class internal execution layers: `Intelligence → Knowledge → Web / SEO → Convert`.
- The product journey and execution architecture are different models and must not be conflated.
- Detailed execution Agents are **TBD**.
- Do not invent execution-agent responsibilities unless the Founder explicitly asks to design them.
- Do not turn the execution flow into a rigid mandatory pipeline; a work item may involve one or several layers.

## Week 1 rule

Keep the system manual-first and framework-first.

Do not introduce autonomous orchestration, scheduled sync, automatic Agent-to-Agent handoffs, bot frameworks, or GitHub ↔ Notion synchronization as part of Week 1 unless the Founder explicitly changes scope.

Do not prematurely define the Web/SEO Agent, Convert Agent, Intelligence Agent, Knowledge Agent, go-live process, or technical implementation contracts. Those will be designed later with the relevant Product and Project decisions.
