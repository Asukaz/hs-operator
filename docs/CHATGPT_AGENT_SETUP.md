# ChatGPT Management Agent Setup

## Platform assignment

- ChatGPT Work hosts the six persistent management conversations.
- GitHub stores the canonical role contracts and runtime protocol.
- Notion stores live operating state.
- Codex performs repository implementation work after a Project Agent produces an approved handoff.
- Ordinary Chat is for informal discussion; promote actionable outcomes into Work and Notion.

Use [WORK_AGENT_BOOTSTRAP.md](WORK_AGENT_BOOTSTRAP.md) for the exact initialization message for each conversation. All six agents follow [AGENT_RUNTIME_PROTOCOL.md](AGENT_RUNTIME_PROTOCOL.md).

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

The repaired runtime bindings were verified on 2026-08-30:

| Canonical database | Active database container | Data source |
|---|---|---|
| Contexts | `https://app.notion.com/p/2734af3cb56d4933995847776324b95e` | `collection://a892b1c5-9de4-4fa5-809b-9403c49f3ee5` |
| Product Records | `https://app.notion.com/p/a3f5a61d442a4937a8b65687fdf9a4b9` | `collection://d35f75ef-2d95-4342-95e8-68e214d414f7` |
| Projects | `https://app.notion.com/p/ed7a7f63687945f68a9842e43aa1a75d` | `collection://52fb997f-fc2c-4845-9d6b-0b3ac36aa625` |
| Tasks | `https://app.notion.com/p/fcec5ec7b77f4f3d8e7dd29d6f901469` | `collection://a78831d2-50a6-4df6-99dc-1a57bcd26e69` |
| Weeks | `https://app.notion.com/p/2b354aa923674ab88e538c371d88ab60` | `collection://1f6ead3d-3552-4341-93d0-14929967063b` |

Agents should normally enter through the stable front doors above and use these backend bindings only for direct structured queries. Product and project scopes are resolved through the `Context` relation; Tasks resolve context through their related Project.

Product Records, Projects, and Tasks distinguish `Owner` (an accountable real person in a People field) from `Responsible Role` (the management or execution role in a select field). Agents must never place role names in `Owner`; the role field supports routing only and does not trigger autonomous execution.

## Common startup contract

Every management Agent must understand:

1. The ecosystem contains **HighScore** and **HS Operator Platform**.
2. `Portfolio` is a cross-product context, not a third product.
3. GitHub defines stable architecture and the Agent's role contract.
4. Notion contains live operating state.
5. Notion records connect through real relations, not copied project/week text.
6. `Owner` identifies a real person; `Responsible Role` identifies the operating role.
7. `sync` is explicit and manual in Phase 1.
8. Detailed HighScore execution Agents remain TBD.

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


## Initialization verification

1. Create the ChatGPT Project **HighScore Ecosystem Management**.
2. Connect the GitHub and Notion plugins.
3. Create the six persistent Work conversations listed above.
4. Paste the matching initialization from [WORK_AGENT_BOOTSTRAP.md](WORK_AGENT_BOOTSTRAP.md).
5. Confirm the agent identifies its role, reads the canonical GitHub sources, reaches the active Notion databases, and returns the expected read-only scope.
6. Do not enable scheduled or autonomous operation during Phase 1.

The repository skill at `.agents/skills/hs-management/SKILL.md` gives Codex the same routing, source, relation, permission, and handoff rules.
