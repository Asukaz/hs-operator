# HighScore Design References

This document records external products/projects that inspired specific HighScore or HS Operator design choices.

These references are **pattern inspirations**, not competitors to copy and not canonical requirements. The canonical architecture remains `docs/ECOSYSTEM_ARCHITECTURE.md`.

## Product B — HS Operator Platform

### Obsidian-Operator

Reference: https://github.com/yuhanwang14/Obsidian-Operator

Primary inspiration:

- AI-native operating-system mindset;
- strategy → project → daily/weekly execution → review loops;
- structured knowledge capture;
- project synchronization;
- research ingestion;
- content extraction/publishing workflows;
- skill-driven operations.

HighScore adaptation:

- HS Operator uses GitHub + Notion + ChatGPT management Agents as its current control/operating surfaces;
- it remains manual-first in the current phase;
- future skills and automation should be introduced after the management model proves useful.

## Product A — HighScore

### Map / collection information architecture — OpenAlternative

Reference: https://openalternative.co/

Primary inspiration:

- structured large-scale collection;
- taxonomy, categories, tags, filtering, ranking, and object pages;
- consistent metadata and browse/search experience.

HighScore adaptation:

- the objects are roles, capabilities, learning resources, courses, topics, and eventually jobs rather than software alternatives;
- the collection is capability- and role-aware rather than only category-based.

### Discover — AIHOT

Reference: https://aihot.virxact.com/

Primary inspiration:

- high-frequency discovery/aggregation;
- freshness and ranking;
- filtering noisy signals;
- concise explanation of why an item matters.

HighScore adaptation:

- discover new learning resources, vendor updates, GitHub projects, techniques, and other signals relevant to AI learning/careers;
- map discoveries back to capabilities and target roles.

### Discover + Guide — Xiaohu

Reference: https://best.xiaohu.ai/

Primary inspiration:

- discovery and editorial interpretation can coexist in one content object;
- source verification/context plus deeper explanation/distillation;
- useful content can span both resource discovery and guidance.

HighScore adaptation:

- Discover and Guide are connected capabilities, not mutually exclusive content buckets;
- the same resource may be both discovered and distilled.

### Structured Guide — xueai.app

Reference: https://xueai.app/

Primary inspiration:

- structured lesson/curriculum presentation;
- persistent learning navigation;
- knowledge-point organization and guided progression;
- web-friendly architecture for learning content.

HighScore adaptation:

- Structured Guide is primarily an SEO/search and persistent navigation engine;
- HighScore does not need to author every learning topic from scratch;
- lessons can organize and present GitHub-backed structured/distilled knowledge and curated resources.

### Living Guide — Gary Chen

Reference: https://www.patreon.com/cw/GaryChen

Primary inspiration:

- high-frequency practitioner interpretation;
- timely distillation of current AI developments;
- practical, opinionated guidance;
- audience interaction and continuous publishing.

HighScore adaptation:

- Living Guide is social-first and optimized for freshness, reach, frequency, and interaction;
- durable insights can flow back into Structured Guide/web lessons;
- Structured Guide material can also be repackaged for social distribution.

## Two traffic engines, one knowledge foundation

The references above lead to a key HighScore product principle:

```text
                    GitHub-backed HighScore knowledge
                               │
                    ┌──────────┴──────────┐
                    │                     │
             Structured Guide        Living Guide
                 SEO-first            Social-first
                    │                     │
                 Web/SEO            X / LinkedIn / Video
                    │                     │
                    └──────────┬──────────┘
                               │
                      reuse + feedback loop
```

The two guides are **traffic/presentation strategies**, not separate repositories or exclusive channel boundaries.

## Revenue references

### ShipAny

Reference: https://shipany.ai/

Primary inspiration:

- productized reusable assets/templates/frameworks;
- monetize implementation acceleration rather than charging only for information.

Potential HighScore direction:

- AI SaaS templates;
- agent templates;
- implementation blueprints;
- starter kits/reference architectures;
- other reusable assets derived from HighScore expertise.

This is a possible future revenue model, not a current commitment.

### Li Zheng / Superlinear

Reference: https://www.lizheng.ai/

Primary inspiration:

- expertise → audience/trust → paid learning/membership/service;
- monetization through higher-value support, implementation, or enterprise offerings.

Potential HighScore direction:

- premium services;
- implementation/consulting;
- membership or higher-touch learning/service products;
- enterprise enablement.

This is a possible future revenue model, not a current commitment.

## Reference-use rule

When using these references:

1. Extract the mechanism or design principle.
2. Adapt it to HighScore's specific user/value model.
3. Do not inherit another product's information architecture blindly.
4. Keep HighScore's canonical data/knowledge model independent from any one external reference.
5. Treat revenue references as hypotheses until Product decisions explicitly approve them.
