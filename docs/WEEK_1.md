# Week 1 — HS Operator Platform Management Framework

## Dates

`2026-08-28 → 2026-09-03`

## Objective

Establish the first usable management framework for the **HS Operator Platform** while preserving the HighScore business-product architecture and avoiding premature execution-agent automation.

The work originally described as the general HighScore management framework is now classified more precisely as **HS Operator Platform Week 1**.

## Portfolio clarification

The HighScore Ecosystem contains two products:

- **HighScore** — customer-facing business product.
- **HS Operator Platform** — internal management/workflow platform serving HighScore.

This Week 1 primarily concerns the second product.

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

Make the live operating data two-product aware.

Every relevant Product/Project record should identify:

- `HighScore`
- `HS Operator`
- `Portfolio`

Keep shared databases where practical, but provide product-specific filtered views.

### 3. GitHub operating-model refresh

Use GitHub as the versioned source of truth for:

- two-product ecosystem architecture;
- six management role contracts;
- product ownership boundaries;
- source-of-truth rules;
- Phase 1 operating constraints.

### 4. Preserve HighScore business-product model

Customer value:

`Role → Map → Discover → Guide → Apply`

Execution organization:

`Intelligence → Knowledge → Web / SEO → Convert`

The four HighScore execution Agent contracts remain TBD.

### 5. Weekly planning discipline

Project management should support distinct weekly outcomes for both products, even when they share the same planning cycle.

Example:

```text
2026-08-28 → 2026-09-03

HighScore
- separate customer/business-product outcomes

HS Operator
- management/platform outcomes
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
3. view Product/Project work in Notion by `HighScore`, `HS Operator`, or `Portfolio`;
4. distinguish customer value from HighScore execution organization;
5. recover the canonical architecture and role contracts from GitHub;
6. continue using a manual-first workflow without premature automation.
