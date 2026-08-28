# Grok / X Integration

Grok/X acts as a **signal sensor**, not the HighScore Product Agent.

## Responsibilities

- monitor selected vendors, universities, providers, creators, and AI topics
- surface new courses, important product announcements, and hot ecosystem topics
- provide source URLs and concise discovery context

## Routing

```text
Grok/X discovery
      ↓
normalize / dedupe
      ↓
Notion Signals
      ↓
Product Agent decision
```

## Rule

Do not let Grok/X automatically create product requirements or publish changes into production data without Product review and the appropriate delivery workflow.
