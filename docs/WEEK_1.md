# Week 1 — HS Operator Platform Management Framework

## Dates

`2026-08-24 → 2026-08-30`

Week 1 follows the approved Monday-to-Sunday planning cycle and uses absolute dates.

## Objective

Establish the first usable management framework for the **HS Operator Platform** while preserving the HighScore business-product architecture and avoiding premature execution-agent automation.

The work originally described as the general HighScore management framework is classified more precisely as **HS Operator Platform Week 1**.

## Portfolio clarification

The HighScore Ecosystem contains two products:

- **HighScore** — customer-facing business product.
- **HS Operator Platform** — internal management/workflow platform serving HighScore.

This Week 1 primarily concerns the second product, while the Week review remains capable of showing work across both products.

## In scope

### 1. Management Agent architecture

Refresh the ChatGPT management layer to six persistent contexts:

Portfolio:
- Founder View
- HS Operator Agent

HighScore:
- HS Product Agent
- HS Project Agent

HS Operator Platform:
- Operator Product Agent
- Operator Project Agent

### 2. Notion management model

Implement the relationship-backed model in [`NOTION_OPERATING_MODEL.md`](NOTION_OPERATING_MODEL.md).

Week 1 requires:

- stable Founder, HighScore, and HS Operator front doors;
- active canonical backend databases rather than deleted Archive containers;
- real relations among Contexts, Product Records, Projects, Tasks, and Weeks;
- product-filtered views over shared data;
- one cross-product Week review of completed Tasks;
- output/evidence for completed Tasks.

### 3. GitHub operating-model refresh

Use GitHub as the versioned source of truth for:

- two-product ecosystem architecture;
- six management role contracts;
- product ownership boundaries;
- the Notion information model;
- source-of-truth rules;
- Phase 1 operating constraints.

### 4. Preserve HighScore business-product model

Customer value:

`Role → Map → Discover → Guide → Apply`

Execution organization:

`Intelligence → Knowledge → Web / SEO → Convert`

The four HighScore execution Agent contracts remain TBD.

### 5. Weekly planning discipline

Project management supports distinct weekly outcomes for both products inside one shared Monday-to-Sunday Week.

```text
2026-08-24 → 2026-08-30

HighScore
- separate customer/business-product outcomes

HS Operator
- management/platform outcomes

Portfolio review
- all completed Tasks grouped by product context
```

## Deliberately out of scope

- detailed Intelligence Agent contract;
- detailed Knowledge Agent contract;
- detailed Web / SEO Agent contract;
- detailed Convert Agent contract;
- autonomous multi-agent orchestration;
- scheduled Agent-to-Agent workflows;
- automatic GitHub ↔ Notion synchronization;
- detailed Codex dispatch contracts;
- detailed HyperFrames automation;
- bot framework/message bus.

## Success condition

At the end of this refresh, the Founder should be able to:

1. clearly distinguish HighScore from HS Operator Platform;
2. open six management ChatGPT contexts with non-overlapping product ownership;
3. open working Product and Projects views for both products;
4. follow a Task to its real Project and Week relations;
5. review all Week 1 completed Tasks across both products;
6. verify completed Tasks through output/evidence links;
7. recover the canonical architecture, role contracts, and Notion model from GitHub;
8. confirm no runtime binding points to a deleted or archived database;
9. continue using a manual-first workflow without premature automation.
