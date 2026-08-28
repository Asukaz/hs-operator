# HS Operator

HS Operator defines the workflow for HighScore's virtual product team.

It is a workflow specification, not a fourth AI employee.

## Roles

### Product Agent
Owns WHY and WHAT.

Inputs include signals, product metrics, user evidence, current product model, and recent releases.

Outputs include product decisions, priorities, experiments, catalog/capability updates, content opportunities, and explicit `Not Priority` decisions.

### Project Agent
Owns WHEN and HOW work is organized.

Inputs include approved Product Decisions, active Projects, Tasks, GitHub evidence, blockers, and delivery constraints.

Outputs include initiatives, milestones, tasks, priority/dependencies, Definition of Ready/Done, and the `Ready for Dev` queue.

### Developer
Owns BUILD.

Inputs include only approved / ready implementation work unless the user explicitly requests immediate implementation.

Outputs include code/data changes, validation evidence, branch/PR information, blockers, and product questions discovered during implementation.

## Canonical operating loop

```text
X / Grok / Web / Manual
          ↓
       Signals
          ↓
     Product Agent
          ↓
   Product Decision
          ↓
     Project Agent
          ↓
        Tasks
          ↓ Ready for Dev
        Codex
          ↓
        GitHub
          ↓
       Release
          ↓
       Metrics
          └────────→ Product Agent
```

## Daily workflow

Run in this order:

1. Sync previous delivery evidence.
2. Check whether weekly/monthly/quarterly reviews are due.
3. Collect and normalize new signals.
4. Product review.
5. Project sync.
6. Build the Ready-for-Dev queue.
7. Reconcile releases / metrics when evidence exists.
8. Produce one concise HS Daily briefing.

Do not automatically execute every Ready-for-Dev task during the management cycle. Development dispatch may remain human-approved in v0.1.

## Weekly workflow

At week close, or before the first daily cycle of a new week if the prior week is not closed:

1. Review what actually shipped.
2. Review important product/user metrics.
3. Synthesize meaningful market/learning signals.
4. Product sets a small number of next-week priorities.
5. Explicitly identify work that is not priority.
6. Project converts approved priorities into executable work.
7. Carry unfinished work only if it still supports current priorities.

## Product decision taxonomy

Use one of these outcomes where applicable:

- IGNORE
- WATCH
- ADD TO KNOWLEDGE
- UPDATE COURSE
- UPDATE CAPABILITY MAP
- UPDATE GUIDE
- CREATE PRODUCT FEATURE
- CREATE EXPERIMENT
- CREATE CONTENT

A signal is not automatically a product requirement.

## Human approval gates — v0.1

AI may autonomously:

- collect / normalize / deduplicate signals;
- research and score relevance;
- make recommendations;
- draft product decisions and project plans;
- reconcile task status from evidence;
- generate implementation and tests;
- draft content.

Keep human approval for:

- major product-direction decisions;
- production releases when risk is meaningful;
- public social publishing;
- destructive/irreversible changes.

## Source-of-truth boundaries

### Notion
Current operational state:

- roadmap
- tasks
- decision log
- current status snapshots
- later: signals, releases, metrics

### GitHub product repositories
Production truth:

- application source
- course/catalog data
- capability/curriculum data
- assets/config
- commits / branches / PRs

### `Asukaz/hs-operator`
Operating rules:

- role definitions
- workflow sequencing
- readiness gates
- reusable skills
- integration contracts

Do not duplicate production datasets or live task state here.

## Automation maturity

### v0.1
Human-readable Operator + roles + skills, Notion state, ChatGPT Product/Project work, Codex development.

### v0.2
A small `hs-operator` runtime may automate deterministic routing and invoke Notion/GitHub/Codex interfaces.

Do not add a bot framework, message bus, vector DB, or custom multi-agent runtime until the operating loop has proved useful with real work.
