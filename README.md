# AI Proposal Automation

![Exact workflow shown on Rico Integration](docs/portfolio-preview.png)

> Public case study for a human-in-the-loop n8n system that converts meeting context into structured requirements, proposal drafts, internal review, approved delivery, and CRM activity.

![n8n](https://img.shields.io/badge/n8n-Automation-FF6D5A?logo=n8n&logoColor=white) ![AI](https://img.shields.io/badge/AI-Structured_Drafting-412991) ![Timezone](https://img.shields.io/badge/Timezone-America%2FNew__York-12366D)

## Workflow preview

![AI Proposal Automation workflow](docs/workflow-preview.png)

## System flow

```mermaid
flowchart LR
    M["Meeting context"] --> R["Requirements"]
    R --> A["AI proposal draft"]
    A --> H["Human review"]
    H -->|Approved| D["Controlled delivery"]
    D --> C["CRM activity"]
    H -->|Changes| A
```

## Key decisions

- Human approval is mandatory before client delivery.
- AI output uses structured sections and guarded parsing.
- Fictional test payloads keep the portfolio safe.
- Generation and approved delivery are separate workflows.
- `America/New_York` follows EST and EDT automatically.
- Credentials, production prompts, document generation, email, and CRM connectors remain private.

## Public sample

Import [`sample-workflow/proposal-outline-demo.json`](sample-workflow/proposal-outline-demo.json) into n8n. It creates a fictional proposal outline without API calls, credentials, email, CRM writes, or external side effects.

## Private source

The complete implementation is maintained privately. Verified employers or clients may request a guided code review. This repository contains only the case study, visual reference, and limited credential-free sample.

## Contact

[Rico Integration](https://ricointegration.com/)
