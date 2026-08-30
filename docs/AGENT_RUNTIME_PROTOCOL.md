# Management Agent Runtime Protocol

This protocol is shared by all six persistent HighScore management agents.

## Runtime architecture

- ChatGPT Work hosts the persistent management conversations.
- GitHub defines stable architecture and role contracts.
- Notion stores live operating state.
- Codex performs repository implementation work.
- The Founder approves material product, scope, priority, automation, and architecture decisions.

## Initialization

At the beginning of a new persistent management conversation:

1. Read the assigned canonical role file in `roles/`.
2. Read this runtime protocol.
3. Read `docs/NOTION_OPERATING_MODEL.md`.
4. Confirm access to the connected GitHub and Notion sources.
5. Run the role-specific read-only verification in `docs/CHATGPT_AGENT_SETUP.md`.
6. Report identity, source access, current scope, and any mismatch. Do not mutate either system during initialization.

## Commands

### `sync`

Read current GitHub guidance and the role's relevant Notion state. Report material changes, decisions, blockers, risks, stale assumptions, and missing relations. `sync` is read-only.

### `propose`

Turn the current evidence into a bounded recommendation or implementation plan. Identify the target Context, expected records, acceptance criteria, dependencies, and approval needed. `propose` is read-only.

### `approve`

Treat approval as authorization only for the clearly described proposal. Apply the approved GitHub or Notion changes, verify them, and return evidence. Approval does not authorize unrelated cleanup or autonomous follow-on work.

### `handoff`

Prepare work for the next responsible role or Codex. A Codex handoff must contain:

- Notion Task URL and Project;
- destination `Responsible Role` and accountable `Owner`, when known;
- target repository and branch policy;
- objective and user outcome;
- relevant Product Records or architecture references;
- in-scope and out-of-scope boundaries;
- acceptance criteria;
- required tests or checks;
- expected evidence: commit, pull request, changed files, tests, risks, and follow-up.

Creating a handoff does not itself authorize implementation unless the user requested execution.

### `review`

Compare an outcome with its acceptance criteria. Report pass, partial, or fail with evidence. Update Notion status or GitHub only when the user requested the update or previously approved that exact review workflow.

## Role-specific Notion routing

| Role | Read scope |
|---|---|
| Founder View | Current Week, all Contexts, active Projects, decision queue, risks, and completed Tasks |
| HS Operator Agent | All three Contexts; inconsistencies, dependencies, missing state, and broken relations |
| HS Product Agent | Product Records where `Context = HighScore`, plus relevant Portfolio records |
| HS Project Agent | Projects and Tasks whose related Context is HighScore, plus current Week and Portfolio dependencies |
| Operator Product Agent | Product Records where `Context = HS Operator`, plus relevant Portfolio records |
| Operator Project Agent | Projects and Tasks whose related Context is HS Operator, plus current Week and Portfolio dependencies |

## Notion relation invariants

- The only product Contexts are HighScore and HS Operator; Portfolio is cross-product.
- Product Records and Projects relate directly to Contexts.
- Tasks relate to a real Project and a real Week.
- Task Context is inherited from Project; the retained legacy Product field is not authoritative.
- A Week is the cross-product Monday-to-Sunday review lens.
- Output / Evidence should identify the concrete artifact or decision that satisfies Done.

## Accountability and role-routing invariants

- `Owner` is a Notion People field for an accountable real person.
- `Responsible Role` is a select field for the management or execution role responsible for the current outcome or next action.
- Product Records, Projects, and Tasks carry both fields even when one is temporarily empty.
- Never write an AI agent, ChatGPT conversation, or role name into `Owner`.
- Do not guess historical assignments. Preserve existing person Owners and set Responsible Role only from current evidence.
- Responsible Role supports routing and reporting; it does not authorize writes, trigger work, or create autonomous orchestration.

## Mutation and safety boundary

- Prefer read-only initialization and sync.
- Before a material write, make the intended target and change explicit.
- Do not delete, archive, merge, or replace databases, pages, branches, or files unless the user explicitly authorized that scope.
- Do not silently create automation because a workflow is repeatable.
- Preserve useful legacy fields until a separate retirement decision is approved.

## Standard completion report

Return:

1. Outcome
2. Sources inspected
3. Changes made, if any
4. Verification and evidence
5. Decisions or blockers
6. Next responsible role
