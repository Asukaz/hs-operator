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

The old shared `Product Agent` and `Project Agent` prompts are deprecated and must not be used for new persistent chats.

## Stable Notion front doors

These page URLs are the stable human and Agent entry points:

### Portfolio

- Ecosystem home: `https://app.notion.com/p/3c9801ce5a208153858dd52fefb07953`
- Founder: `https://app.notion.com/p/3cb801ce5a2081aa9e8bd2ddd4b36ae6`
- Portfolio Operator: `https://app.notion.com/p/3cb801ce5a20816094b4e583706b3804`

### HighScore

- Product home: `https://app.notion.com/p/3cb801ce5a20819fb91bf5001b403c46`
- Product view: `https://app.notion.com/p/3cb801ce5a2081d4b4d1eec5413124af`
- Projects view: `https://app.notion.com/p/3cb801ce5a208176bc95e2d504856067`

### HS Operator

- Product home: `https://app.notion.com/p/3cb801ce5a208145bbcdd16da9d77bfa`
- Product view: `https://app.notion.com/p/3cb801ce5a20811facfce6d89acb0824`
- Projects view: `https://app.notion.com/p/3cb801ce5a2081948f5cc43b69be8eb4`

## Runtime data-binding contract

Agents read the active canonical data model defined in [`NOTION_OPERATING_MODEL.md`](NOTION_OPERATING_MODEL.md):

- Contexts
- Product Records
- Projects
- Tasks
- Weeks

Runtime bindings must use active database containers or linked views reachable from the stable front doors. Never bind an Agent to a deleted Archive database, a trashed database container, a stale legacy Tasks URL, or a surviving data source whose container is deleted.

During the Notion repair, the stable front-door URLs above remain canonical. Backend database URLs must be added here only after the repaired containers and views are verified.

## Common startup contract

Every management Agent must understand:

1. The ecosystem contains **HighScore** and **HS Operator Platform**.
2. `Portfolio` is a cross-product context, not a third product.
3. GitHub defines stable architecture and the Agent's role contract.
4. Notion contains live operating state.
5. Notion records connect through real relations, not copied project/week text.
6. `sync` is explicit and manual in Phase 1.
7. Detailed HighScore execution Agents remain TBD.

## `sync` routing

### Founder View

Read the current Week plus Portfolio, HighScore, and HS Operator state. Return priorities, decisions, health, risks, blockers, and Founder attention.

### HS Operator Agent

Read relevant state across all three contexts. Identify inconsistencies, dependencies, missing state, broken relations, and cross-product risks.

### HS Product Agent

Read Product Records where `Context = HighScore`, plus relevant Portfolio decisions.

### HS Project Agent

Read Projects and Tasks where `Context = HighScore`, the current Week, and relevant Portfolio dependencies.

### Operator Product Agent

Read Product Records where `Context = HS Operator`, plus relevant Portfolio decisions.

### Operator Project Agent

Read Projects and Tasks where `Context = HS Operator`, the current Week, and relevant Portfolio dependencies.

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

Do not keep using the old shared Product Agent or Project Agent after migration.

## Refresh sequence

`GitHub architecture → Notion operating data → ChatGPT prompts → sync verification`
