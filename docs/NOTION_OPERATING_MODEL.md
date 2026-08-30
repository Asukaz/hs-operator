# Notion Operating Model

## Purpose

Notion is the live operating layer for the HighScore Ecosystem. GitHub defines stable architecture and role contracts; Notion holds current state and the relationships needed to operate that model.

This document is the canonical contract for the Notion information architecture. Runtime page IDs and view URLs belong in `docs/CHATGPT_AGENT_SETUP.md`; the logical model belongs here.

## Visible navigation

The user-facing navigation remains intentionally small:

```text
HighScore Ecosystem
├── Founder
├── HighScore
│   ├── Product
│   └── Projects
└── HS Operator
    ├── Product
    └── Projects
```

Backend databases support these pages through filtered linked views. Backend database containers must remain active and must not live only inside Archive or Trash.

## Canonical databases

### Accountability and responsibility

Product Records, Projects, and Tasks separate human accountability from operational responsibility:

- `Owner` — a Notion People field containing the accountable real person. AI agents and role names must never be stored in this field.
- `Responsible Role` — a Notion select field identifying the management or execution role responsible for the current outcome or next action. It is an operating assignment, not a person, permission grant, or autonomous trigger.

The initial `Responsible Role` values are:

- `Founder / CEO`
- `Founder View`
- `HS Operator Agent`
- `HS Product Agent`
- `HS Project Agent`
- `Operator Product Agent`
- `Operator Project Agent`
- `Codex`

`Owner` and `Responsible Role` may differ. Set the role when responsibility is known. Leave `Owner` empty when no accountable person has been verified, and do not infer either field for historical records without evidence.

### 1. Contexts

One record for each operating context:

- `HighScore` — external business product.
- `HS Operator` — internal platform product.
- `Portfolio` — cross-product context, not a third product.

Every Product Record, Project, Task, and material operating item must use a real relation to Contexts. A select label, formula-generated link, or repeated text value is not a substitute for this relation.

### 2. Product Records

Product Records is the single structured system for live product state. It replaces separate overlapping Product Register and Product Specs databases.

Required fields:

- `Name`
- `Context` — relation to Contexts
- `Type` — Approved State, Decision, Spec, Proposal, Open Question, Risk, or Conflict
- `Area`
- `Status` — Proposed, Needs Decision, Approved/Current, Resolved, or Superseded
- `Summary`
- `Rationale`
- `Owner` — People; accountable real person
- `Responsible Role` — select; operational role responsible for the record
- `Decision Date`
- `Reference` — GitHub, implementation, evidence, or supporting source

### 3. Projects

Projects represent outcome-oriented delivery work.

Required fields:

- `Project`
- `Context` — relation to Contexts
- `Status` — Backlog, Planning, In Progress, Paused, Done, or Cancelled
- `Dates`
- `Owner` — People; accountable real person
- `Responsible Role` — select; operational role responsible for delivery
- `Outcome / Weekly Goal`
- `Done Standard`
- `Workstream`
- `Tasks` — relation to Tasks
- `Weeks` — relation to Weeks
- `Blockers / Decisions` — relation to relevant Product Records where practical

Do not maintain a second `Delivery State` when Project Status already represents lifecycle state.

### 4. Tasks

Tasks are the atomic delivery records.

Required fields:

- `Task`
- `Project` — relation to Projects
- `Context` — rollup from Project; direct relation is allowed only for genuinely projectless Portfolio work
- `Week` — relation to Weeks
- `Status` — Not Started, In Progress, Blocked, or Done
- `Due`
- `Workstream`
- `Owner` — People; accountable real person
- `Responsible Role` — select; operational role responsible for execution
- `Output / Evidence` — link or concise proof of completion

`Project` and `Week` must never be stored only as copied text. A completed task must be auditable from its output, evidence, or referenced artifact.

### 5. Weeks

Weeks combine weekly planning and weekly review in one authoritative record.

Rules:

- One Week record per calendar cycle.
- The cycle is always Monday through Sunday and uses absolute dates.
- Projects and Tasks from both products may relate to the same Week.
- Product separation is preserved through Context and product-filtered views.
- The Week page provides one cross-product completed-task view grouped by Context.

Required fields:

- `Week` — for example `Week 1 — 2026-08-24 to 2026-08-30`
- `Start`
- `End`
- `Status` — Planned, In Progress, Review, or Complete
- `Projects` — relation to Projects
- `Tasks` — relation to Tasks
- `Plan`
- `Outcomes`
- `Decisions`
- `Risks / Blockers`
- `Next Week`

## Required relationship model

```mermaid
flowchart TD
    C[Contexts]
    R[Product Records]
    P[Projects]
    T[Tasks]
    W[Weeks]

    C --> R
    C --> P
    P --> T
    W --> P
    W --> T
```

Labels and formulas may improve presentation, but they must not replace these relations.

## Required views

### Founder

- Current Week across all contexts
- Active Projects grouped by Context
- Blocked or overdue Tasks
- Decision Queue
- Current Risks

### HighScore Product

- Current Product Records where `Context = HighScore`
- Needs Decision
- Active Specs and Risks

### HighScore Projects

- Active Projects where `Context = HighScore`
- Current Week Tasks for HighScore
- Blocked Tasks

### HS Operator Product

- Current Product Records where `Context = HS Operator`
- Needs Decision
- Active Specs and Risks

### HS Operator Projects

- Active Projects where `Context = HS Operator`
- Current Week Tasks for HS Operator
- Blocked Tasks

### Week review

- All Done Tasks related to the Week, with no product filter
- Group by Context
- Show Project, Output / Evidence, and completion status

## Runtime integrity rules

1. There is one canonical active database per entity.
2. Front-door pages use linked views of those canonical databases.
3. Runtime Agent bindings must never point to deleted, archived, or trashed database containers.
4. Renaming a Project, Week, or Context must not break related records.
5. Product-specific pages filter shared data; they do not create duplicate product silos.
6. Portfolio is used only for genuinely cross-product items.
7. `Owner` remains a People field and never contains an AI agent or role name.
8. `Responsible Role` supports routing and visibility only; it does not initiate autonomous work.
9. Phase 1 remains manual-first: no automatic GitHub–Notion sync or autonomous Agent-to-Agent orchestration.

## Migration rule

When repairing an earlier Notion setup:

1. create active canonical database containers;
2. migrate useful records from surviving legacy data sources;
3. convert copied text fields into relations;
4. recreate the required filtered views on the stable front-door pages;
5. verify every management Agent can follow its bindings;
6. only then retire legacy containers and broken views.

When introducing `Responsible Role`:

1. add it as a select field to Product Records, Projects, and Tasks;
2. use the canonical initial values defined above;
3. preserve the existing `Owner` People fields and every existing person assignment;
4. backfill active records only where the responsible role is supported by current evidence;
5. leave ambiguous historical responsibility blank rather than guessing;
6. verify that Task product scoping still resolves through Project → Context and does not depend on `Responsible Role`;
7. expose the field in relevant operating views without using it as an automation trigger.

Deleted legacy database URLs are migration sources only. They are never valid runtime bindings.
