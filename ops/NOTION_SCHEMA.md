# Notion Operational Contract

HS Operator uses the existing **HighScore Product HQ** as the live operational state. Do not create duplicate Roadmap, Tasks, or Decision databases when those already exist.

## Existing core databases

### Roadmap
Purpose: milestones / product operating stages.

Expected fields currently include:
- Milestone
- Version
- Status: Done | Now | Next | Later
- Summary
- Date

### Tasks
Purpose: executable delivery work.

Expected fields currently include:
- Task
- Area
- Priority: P0 | P1 | P2 | P3
- Status: Backlog | Next | In Progress | Blocked | Done
- Codex Ready
- Definition of Done

### Decision Log
Purpose: durable decisions and rationale.

Expected fields currently include:
- Decision
- Area
- Status: Active | Revisit | Superseded
- Rationale
- Date

## Future operational databases

Add only when needed by the workflow.

### Signals
Suggested fields:
- Title
- Source
- Source URL
- Provider
- Signal Type
- Related Capability
- Novelty (1–5)
- Relevance (1–5)
- Confidence
- Potential Action
- Content Potential
- Status

### Releases
Suggested fields:
- Release
- Date
- Related Decision
- Related Tasks
- GitHub Evidence
- What Shipped
- User Impact
- Validation
- Measurement
- Status

### Metrics
Suggested fields:
- Metric
- Date
- Value
- Period
- Source
- Related Decision / Release
- Notes

## Relationship model

```text
Signal → Product Decision → Roadmap / Project → Task → Release → Metric
   ↑                                                        │
   └──────────────────────── product learning ───────────────┘
```

## Current-state rule

Notion stores **what is true now** operationally. GitHub stores production/delivery evidence. `hs-operator` stores workflow rules.

When the same fact exists in more than one system, reconcile from the appropriate canonical source rather than blindly copying the older value.
