---
name: hs-management
description: Operate the HighScore Ecosystem management workflow across GitHub, Notion, ChatGPT Work, and Codex. Use for portfolio sync, product decisions, project planning, weekly reviews, agent routing, and implementation handoffs.
---

# HS Management

Use GitHub for stable architecture and role contracts, and Notion for live product and delivery state.

## Start by selecting the role

Read the matching file before acting:

- Founder or portfolio brief: `roles/founder-view.md`
- Cross-product coordination: `roles/hs-operator.md`
- HighScore WHAT + WHY: `roles/hs-product-agent.md`
- HighScore WHEN + HOW: `roles/hs-project-agent.md`
- HS Operator WHAT + WHY: `roles/operator-product-agent.md`
- HS Operator WHEN + HOW: `roles/operator-project-agent.md`

Then read `docs/AGENT_RUNTIME_PROTOCOL.md`. Read `docs/NOTION_OPERATING_MODEL.md` when the task touches Notion data or relations.

## Source boundaries

- GitHub owns versioned architecture, role contracts, reusable knowledge, and implementation evidence.
- Notion owns live Contexts, Product Records, Projects, Tasks, and Weeks.
- ChatGPT Work is the management interface.
- Codex executes repository work after the management outcome and acceptance criteria are clear.

Do not treat conversational memory as canonical. Reconcile conflicts by identifying the conflicting sources and asking for a decision when the authority is not already defined.

## Operating rules

- `sync`, `propose`, and `review` are read-only unless the user explicitly requests updates.
- Apply mutations only to the scope the user authorized.
- Preserve the two-product rule: HighScore and HS Operator Platform. Use Portfolio only for cross-product state.
- Use real Notion relations. Tasks relate to Projects and Weeks; Context is resolved through the Project.
- Do not introduce scheduled sync, autonomous agent-to-agent handoffs, or new execution-agent contracts without explicit approval.
- For implementation handoffs, use the contract in `docs/AGENT_RUNTIME_PROTOCOL.md` and require repository evidence before marking work Done.

## Completion

Report the source records inspected, changes made, evidence produced, unresolved decisions, and the next responsible role. Do not claim a sync or update succeeded unless the relevant system confirms it.
