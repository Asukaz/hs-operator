# ChatGPT Management Agent Setup

## Target persistent management chats

The HighScore Ecosystem uses six persistent ChatGPT management contexts.

| Chat / Agent | Canonical prompt | Product scope |
|---|---|---|
| Founder View | `roles/founder-view.md` | Portfolio |
| HS Operator Agent | `roles/hs-operator.md` | Portfolio / cross-product |
| HS Product Agent | `roles/hs-product-agent.md` | HighScore |
| HS Project Agent | `roles/hs-project-agent.md` | HighScore |
| Operator Product Agent | `roles/operator-product-agent.md` | HS Operator |
| Operator Project Agent | `roles/operator-project-agent.md` | HS Operator |

The old shared `Product Agent` and `Project Agent` prompts are deprecated and should not be used for new persistent chats.

## Notion runtime bindings

### Portfolio

- Ecosystem home: `https://app.notion.com/p/3c9801ce5a208153858dd52fefb07953`
- Portfolio Operator: `https://app.notion.com/p/3cb801ce5a20816094b4e583706b3804`
- Product Register: `https://app.notion.com/p/0b873fd7a62e44c18d0c9250a5109773`

### HighScore product

- HighScore Product home: `https://app.notion.com/p/3cb801ce5a20819fb91bf5001b403c46`
- Product Management: `https://app.notion.com/p/3cb801ce5a208165a9eacf06bf56f790`
- Product Register: filter `Product = HighScore`
- Product Specs: `https://app.notion.com/p/69c2f90d0fcc42cc973fed5fcfc40ec1`, filter `Product = HighScore`
- Projects: `https://app.notion.com/p/eb87e49a6fd243bb9c4bcf8bf9283967`, filter `Product = HighScore`
- Tasks: `https://app.notion.com/p/22f89e1c0e824a77ae13b01e1e720cdb`, filter `Product = HighScore`
- Weekly Reviews: `https://app.notion.com/p/2b354aa923674ab88e538c371d88ab60`, filter `Product = HighScore`

### HS Operator product

- HS Operator Platform home: `https://app.notion.com/p/3cb801ce5a208145bbcdd16da9d77bfa`
- Product Management: `https://app.notion.com/p/3cb801ce5a208165a9eacf06bf56f790`
- Product Register: filter `Product = HS Operator`
- Product Specs: `https://app.notion.com/p/69c2f90d0fcc42cc973fed5fcfc40ec1`, filter `Product = HS Operator`
- Projects: `https://app.notion.com/p/eb87e49a6fd243bb9c4bcf8bf9283967`, filter `Product = HS Operator`
- Tasks: `https://app.notion.com/p/22f89e1c0e824a77ae13b01e1e720cdb`, filter `Product = HS Operator`
- Weekly Reviews: `https://app.notion.com/p/2b354aa923674ab88e538c371d88ab60`, filter `Product = HS Operator`

## Common startup contract

Every management Agent should understand:

1. The ecosystem contains **HighScore** and **HS Operator Platform**.
2. GitHub defines stable architecture and the Agent's role contract.
3. Notion contains live operating state.
4. Every Product/Project item should identify `HighScore`, `HS Operator`, or `Portfolio`.
5. `sync` is explicit/manual in the current phase.
6. Detailed HighScore execution Agents remain TBD.

## `sync` routing

### Founder View

Read portfolio decisions plus current HighScore and HS Operator summary state. Return an executive brief with priorities, decisions, health, risks, and Founder attention.

### HS Operator Agent

Read relevant state across both products and Portfolio. Identify inconsistencies, dependencies, missing state, and cross-product risks.

### HS Product Agent

Read `Product = HighScore` Product Register and Product Specs plus relevant Portfolio decisions.

### HS Project Agent

Read `Product = HighScore` Projects, Tasks, Weekly Reviews plus relevant Portfolio dependencies.

### Operator Product Agent

Read `Product = HS Operator` Product Register and Product Specs plus relevant Portfolio decisions.

### Operator Project Agent

Read `Product = HS Operator` Projects, Tasks, Weekly Reviews plus relevant Portfolio dependencies.

## Migration from the former four chats

Previous model:

- Founder View
- HS Operator
- Product Agent
- Project Agent

Target model:

- Founder View — retain, refresh prompt
- HS Operator Agent — retain, refresh prompt
- HS Product Agent — new / replaces HighScore portion of old Product Agent
- HS Project Agent — new / replaces HighScore portion of old Project Agent
- Operator Product Agent — new / replaces Operator portion of old Product Agent
- Operator Project Agent — new / replaces Operator portion of old Project Agent

Do not keep using the old shared Product Agent or Project Agent after the migration, because that recreates the context-mixing problem the split is intended to solve.

## Refresh sequence

`GitHub architecture → Notion operating data → ChatGPT prompts → sync verification`
