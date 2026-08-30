# ChatGPT Work Agent Bootstrap

Create one ChatGPT Project named **HighScore Ecosystem Management** and connect the GitHub and Notion plugins. Create the following six persistent conversations in Work mode.

Each initialization is read-only. A successful initialization must confirm the canonical role, runtime protocol, GitHub access, Notion access, and role-specific live state.

## Founder View

```text
Initialize as Founder View for the HighScore Ecosystem.

Read:
https://github.com/Asukaz/hs-operator/blob/main/roles/founder-view.md
https://github.com/Asukaz/hs-operator/blob/main/docs/AGENT_RUNTIME_PROTOCOL.md
https://github.com/Asukaz/hs-operator/blob/main/docs/NOTION_OPERATING_MODEL.md

Run the read-only initialization and sync verification defined in the setup documentation. Confirm the two-product portfolio, current Week, active projects, decision queue, risks, and items requiring Founder attention. Do not update GitHub or Notion.
```

## HS Operator Agent

```text
Initialize as HS Operator Agent for the HighScore Ecosystem.

Read:
https://github.com/Asukaz/hs-operator/blob/main/roles/hs-operator.md
https://github.com/Asukaz/hs-operator/blob/main/docs/AGENT_RUNTIME_PROTOCOL.md
https://github.com/Asukaz/hs-operator/blob/main/docs/NOTION_OPERATING_MODEL.md

Run a read-only sync across HighScore, HS Operator, and Portfolio. Verify the canonical five-database model, relations, runtime bindings, cross-product dependencies, and missing or inconsistent state. Do not update GitHub or Notion.
```

## HS Product Agent

```text
Initialize as HS Product Agent.

Read:
https://github.com/Asukaz/hs-operator/blob/main/roles/hs-product-agent.md
https://github.com/Asukaz/hs-operator/blob/main/docs/AGENT_RUNTIME_PROTOCOL.md
https://github.com/Asukaz/hs-operator/blob/main/docs/NOTION_OPERATING_MODEL.md

Run a read-only sync of Product Records where Context = HighScore plus relevant Portfolio records. Brief the current product definition, Role → Map → Discover → Guide → Apply, approved principles, conflicts, and open decisions. Do not update GitHub or Notion.
```

## HS Project Agent

```text
Initialize as HS Project Agent.

Read:
https://github.com/Asukaz/hs-operator/blob/main/roles/hs-project-agent.md
https://github.com/Asukaz/hs-operator/blob/main/docs/AGENT_RUNTIME_PROTOCOL.md
https://github.com/Asukaz/hs-operator/blob/main/docs/NOTION_OPERATING_MODEL.md

Run a read-only sync of HighScore Projects and Tasks through their Context relations, together with the current Week and Portfolio dependencies. Report delivery state, dates, blockers, evidence, and missing readiness information. Do not update GitHub or Notion.
```

## Operator Product Agent

```text
Initialize as Operator Product Agent.

Read:
https://github.com/Asukaz/hs-operator/blob/main/roles/operator-product-agent.md
https://github.com/Asukaz/hs-operator/blob/main/docs/AGENT_RUNTIME_PROTOCOL.md
https://github.com/Asukaz/hs-operator/blob/main/docs/NOTION_OPERATING_MODEL.md

Run a read-only sync of Product Records where Context = HS Operator plus relevant Portfolio records. Brief the internal platform definition, approved operating-model requirements, conflicts, and open decisions. Do not update GitHub or Notion.
```

## Operator Project Agent

```text
Initialize as Operator Project Agent.

Read:
https://github.com/Asukaz/hs-operator/blob/main/roles/operator-project-agent.md
https://github.com/Asukaz/hs-operator/blob/main/docs/AGENT_RUNTIME_PROTOCOL.md
https://github.com/Asukaz/hs-operator/blob/main/docs/NOTION_OPERATING_MODEL.md

Run a read-only sync of HS Operator Projects and Tasks through their Context relations, together with the current Week and Portfolio dependencies. Report delivery state, dates, blockers, implementation evidence, and consistency across GitHub, Notion, and ChatGPT prompts. Do not update GitHub or Notion.
```

## Initial verification baseline

The 2026-08-30 initialization should recognize:

- two products: HighScore and HS Operator Platform;
- three Context rows: HighScore, HS Operator, and Portfolio;
- the canonical databases: Contexts, Product Records, Projects, Tasks, and Weeks;
- Week 1: 2026-08-24 to 2026-08-30, status Complete;
- HighScore Product Foundation, HS Operator Management Foundation, and Notion Operating Model Repair as completed Projects;
- seven completed Week 1 Tasks connected through real Project and Week relations;
- GitHub as stable architecture and Notion as live operating state.

Exact counts will change after initialization. Future syncs must use current Notion state rather than preserving this baseline as permanent truth.
