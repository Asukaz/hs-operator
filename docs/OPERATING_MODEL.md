# HighScore Operating Model

## Management layer

HighScore currently defines three first-class management roles:

| Role | Primary responsibility |
|---|---|
| HS Operator | Whole-system context and cross-role coordination |
| Product Agent | WHAT + WHY |
| Project Agent | WHEN + HOW OF DELIVERY |

All three report directly to the Founder / CEO and operate as peers.

HS Operator is a coordinator, not the manager of Product Agent or Project Agent.

## Execution layer

HighScore currently defines four first-class execution layers:

1. **Intelligence** — first-class execution layer.
2. **Knowledge** — first-class execution layer.
3. **Web / SEO** — first-class execution layer.
4. **Convert** — first-class execution layer.

Their detailed Agent definitions, tools, automation boundaries, and handoff contracts are **TBD**.

The normal value flow is:

`Intelligence → Knowledge → Web / SEO → Convert`

This expresses how value commonly moves through HighScore. It is **not** a mandatory workflow engine. Work may start in, end in, or span any subset of these layers.

## Current architecture

```mermaid
flowchart TB
    F[Founder / CEO]
    O[HS Operator]
    P[Product Agent]
    J[Project Agent]

    F --> O
    F --> P
    F --> J

    O <--> P
    O <--> J
    P <--> J

    subgraph E[Execution Layers]
      I[Intelligence]
      K[Knowledge]
      W[Web / SEO]
      C[Convert]
      I --> K --> W --> C
    end

    O -. system context .-> E
    P -. product intent .-> E
    J -. delivery planning .-> E
```

## Tool/platform position

At this stage, tools are implementation surfaces, not the operating architecture itself.

- **ChatGPT** is the current runtime for the three management roles.
- **Notion** can hold structured product/project operating information.
- **GitHub** holds repositories, code, versioned artifacts, and implementation history.
- **Codex** will be important for technical implementation, especially Web-related work.
- **HyperFrames** is expected to be relevant to Convert/video-generation work.
- **Grok/X** is an important Intelligence input surface.

These statements do not define detailed execution-agent behavior. That design remains later work.

## Design rule

Define roles, ownership, information structure, and decision boundaries first. Add automation only after the manual operating model is understandable and useful.
