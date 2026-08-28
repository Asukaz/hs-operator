---
name: release-sync
description: "Reconcile merged or deployed HighScore work into operational release state, verify what actually shipped, close eligible tasks, and define post-release measurement follow-up."
---

# Release Sync

## Goal

Close the delivery loop after implementation by recording what actually shipped and what Product should measure next.

## Inputs

- merged PRs / commits
- deployment evidence when deployment is separate
- related Tasks / Roadmap work
- linked Product Decision
- acceptance criteria

## Procedure

1. Verify the implementation event: merged, deployed, or production-data update.
2. Identify related Tasks and Product Decision.
3. Check Definition of Done against evidence.
4. Mark Tasks Done only when the required delivery condition is satisfied.
5. Record concise release/user impact in Notion when a Releases layer exists or in the current status record until then.
6. Identify success metric/evidence Product should monitor.
7. Move the related Product Decision into measurement/review state when appropriate.

## Rules

- A merged PR is not automatically a deployment.
- A production-data edit must still satisfy source/schema validation.
- Do not close the product loop at Shipped; specify measurement when the decision had an expected outcome.
- If delivery differs materially from approved scope, flag the variance to Project and Product.
