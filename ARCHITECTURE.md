# BidEasier: architecture and decisions

A high-level view of the application structure reviewed on November 28, 2026. This describes major components, not a complete deployment or security audit.

```mermaid
flowchart LR
    User[Small business or consultant] --> UI[React and TypeScript frontend]
    UI --> Auth[Supabase Auth]
    UI --> API[Node and Express API]
    Source[SAM.gov opportunity data] --> Ingestion[Ingestion workflow]
    Ingestion --> DB[(PostgreSQL)]
    API --> DB
    API --> Auth
    API --> Workflow[Pipeline contacts and document workflows]
```

## Decisions and tradeoffs

| Decision | Why it matters | Tradeoff |
|---|---|---|
| Focus the first release on discovery and capture | Connect finding an opportunity with organizing a pursuit | AI assistance remains a later phase |
| Use structured opportunity ingestion | Make source notices useful in a consistent discovery interface | Source freshness and data quality need ongoing checks |
| Build organization separation into the product | Support teams working with their own pursuit information | Isolation needs explicit permission tests and continuing review |
| Separate the UI, API, and data layers | Allow workflows and data processing to evolve independently | More service boundaries to monitor and validate |

The application documentation identifies React/TypeScript, Node/Express, Supabase Auth, PostgreSQL, and Drizzle. The [founder case study](CASE-STUDY.md) discusses organization separation and ingestion. This diagram does not certify isolation, availability, or launch readiness.

[Walkthrough](WALKTHROUGH.md) · [Progress](PROGRESS.md)
