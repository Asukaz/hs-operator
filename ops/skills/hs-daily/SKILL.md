---
name: hs-daily
description: "Run the HighScore daily operating cycle across Product, Project, Dev readiness, releases, and metrics using Notion as current state and GitHub as delivery evidence."
---

# HS Daily

## Goal

Produce one trustworthy daily operating update and keep the Product → Project → Dev loop aligned.

## Procedure

1. **Sync yesterday / current delivery evidence**
   - reconcile relevant GitHub changes against Notion Tasks
   - do not infer deployment from merge alone

2. **Check operating boundaries**
   - if prior weekly review is due, run `weekly-review` before normal daily planning
   - note monthly/quarterly review needs when defined

3. **Collect / normalize signals**
   - run `product-scan`
   - deduplicate against existing signals/decisions/catalog when possible

4. **Product review**
   - run `product-review`
   - create/update decisions only for meaningful items

5. **Project sync**
   - run `project-sync`
   - convert approved decisions into executable work
   - reconcile stale statuses

6. **Dev queue**
   - list tasks that truly satisfy Definition of Ready
   - do not automatically dispatch all work in v0.1

7. **Release / metrics loop**
   - run `release-sync` when verified merge/deploy/release evidence exists
   - surface missing measurement data explicitly

8. **Daily briefing**

```text
HS DAILY — YYYY-MM-DD

PRODUCT
- important signals
- decisions / recommendations
- watch items

PROJECT
- active priorities
- blockers
- state corrections

DEV
- Ready for Dev
- in progress / review evidence

SHIPPED
- verified releases only

METRICS
- meaningful movement or missing data

DECISIONS NEEDED
- human/product approvals
```

## Rules

- Prefer a small number of high-value items over exhaustive activity logs.
- Never invent current state when a connector/repository is unavailable.
- Record blockers in Notion rather than leaving them only in chat.
