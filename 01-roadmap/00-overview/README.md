# 00 — FDE Roadmap Overview

## What is a Forward Deployed Engineer?

A **Forward Deployed Engineer (FDE)** is a customer-facing technical engineer who embeds with enterprise clients to solve real business problems using AI, software, and data. Unlike a traditional engineer who builds products in isolation, an FDE operates at the intersection of engineering, consulting, and product thinking.

FDEs are deployed into customer environments — sometimes on-site, sometimes remotely — to:

- Understand business workflows and pain points
- Design and build AI-powered solutions tailored to the customer's context
- Integrate those solutions into existing enterprise systems
- Ensure solutions are production-grade, secure, and observable
- Transfer knowledge to the customer's team

> **FDE Mindset:** Problem First → Technology Second → Business Outcome Always

---

## The FDE Mindset

```mermaid
flowchart TD
    A[Customer Business Problem] --> B[Workflow Analysis]
    B --> C[Define Success Metrics]
    C --> D[Evaluate Technology Options]
    D --> E[Build Minimum Viable Solution]
    E --> F[Deploy & Integrate]
    F --> G[Observe & Iterate]
    G --> H[Measure Business Outcome]
    H --> I{Problem Solved?}
    I -- No --> B
    I -- Yes --> J[Knowledge Transfer & Handoff]

    style A fill:#ff6b6b,color:#fff
    style H fill:#51cf66,color:#fff
    style J fill:#339af0,color:#fff
```

The FDE loop is iterative. Business context changes, customer needs evolve, and production reveals surprises that demos never do. FDEs stay until the outcome is achieved, not just until the code is deployed.

---

## Who Are FDEs?

FDEs typically come from backgrounds in:

- **Software Engineering** — strong builders who understand systems
- **Machine Learning / AI** — practitioners who can work with models at scale
- **DevOps / Platform Engineering** — engineers who can ship and operate solutions
- **Solutions Architecture** — engineers who can design and communicate systems

What differentiates an FDE is the **customer-facing, outcome-obsessed** orientation on top of technical depth.

### FDE vs. Other Roles

| Dimension | FDE | Solutions Architect | AI Engineer | Consultant |
|---|---|---|---|---|
| Primary output | Working software | Architecture diagrams | AI models/pipelines | Recommendations |
| Customer contact | Daily / embedded | Periodic | Rare | Project-based |
| Builds production code | Yes | Sometimes | Yes | No |
| Business framing | Strong | Moderate | Weak | Strong |
| Technical depth | Deep | Broad | Deep | Shallow |

---

## Companies That Hire FDEs

Many AI-first and enterprise software companies hire FDEs to accelerate customer adoption and deployment. Examples include (always check current job listings — roles and titles vary):

- **OpenAI** — Forward Deployed Engineer
- **Anthropic** — Solutions Engineer / FDE
- **Palantir** — Forward Deployed Engineer (a role Palantir invented)
- **Scale AI** — Forward Deployed Engineer
- **Cohere** — Solutions Engineer
- **Mistral AI** — Solutions Engineer
- **Glean** — Forward Deployed Engineer
- **Weights & Biases** — Solutions Engineer
- **DataStax** — Field Engineer
- **Databricks** — Solutions Architect / Field Engineer

> **Note:** Title varies — "FDE", "Solutions Engineer", "Field Engineer", "Technical Customer Success Engineer" are all variants of the same pattern.

---

## The FDE Skill Map

FDEs need breadth across multiple domains with depth in at least two or three.

```
┌─────────────────────────────────────────────────────────────┐
│                    FDE SKILL MAP                            │
├──────────────────┬──────────────────┬───────────────────────┤
│  FOUNDATION      │  AI / ML LAYER   │  ENTERPRISE LAYER     │
├──────────────────┼──────────────────┼───────────────────────┤
│ Software Eng.    │ AI Engineering   │ Enterprise AI         │
│ Cloud Eng.       │ LLMs             │ System Design         │
│ DevOps           │ RAG              │ Business Consulting   │
│ SRE / Observ.    │ Agentic AI       │ Case Studies          │
│                  │ AI Security      │                       │
└──────────────────┴──────────────────┴───────────────────────┘
```

### Skill Depth Guide

| Skill Area | Required Depth | Why |
|---|---|---|
| Python | Deep | Primary FDE language |
| REST APIs | Deep | Integration with every enterprise system |
| Cloud (AWS/Azure/GCP) | Broad + 1 deep | Customer infra lives here |
| Docker / Kubernetes | Working | Ship and operate customer solutions |
| LLM APIs | Deep | Core AI tooling |
| Prompt Engineering | Deep | First line of AI customization |
| RAG | Deep | Most common enterprise AI pattern |
| Agentic AI | Growing | Next wave of enterprise automation |
| SQL / NoSQL | Working | Every enterprise has data |
| Security (AI) | Working | Non-negotiable in enterprise |
| System Design | Broad | Credibility with enterprise architects |
| Business Communication | Strong | FDEs present to executives |

---

## How to Navigate This Roadmap

This roadmap is structured in three layers:

### Layer 1 — Foundation (Modules 01–04)
Build the engineering base that every FDE needs. Don't skip these even if you're experienced.

- [01 — Software Engineering](../01-software-engineering/README.md)
- [02 — Cloud Engineering](../02-cloud-engineering/README.md)
- [03 — DevOps Platform](../03-devops-platform/README.md)
- [04 — SRE & Observability](../04-sre-observability/README.md)

### Layer 2 — AI Core (Modules 05–09)
The AI-specific skills that define modern FDE work.

- [05 — AI Engineering](../05-ai-engineering/README.md)
- [06 — LLMs](../06-llms/README.md)
- [07 — RAG](../07-rag/README.md)
- [08 — Agentic AI](../08-agentic-ai/README.md)
- [09 — AI Security](../09-ai-security/README.md)

### Layer 3 — Enterprise Layer (Modules 10–12)
The business and systems thinking that makes an FDE effective at large enterprises.

- [10 — Enterprise AI](../10-enterprise-ai/README.md)
- [11 — System Design](../11-system-design/README.md)
- [12 — Business Consulting](../12-business-consulting/README.md)

### Projects
Apply every skill in end-to-end projects. See the [projects/](../../projects/) directory.

### Career
Understand the FDE career path, interview prep, and role comparisons. See the [career/](../../career/) directory.

---

## Recommended Learning Path

```mermaid
graph LR
    A[01 Software Eng] --> B[02 Cloud]
    B --> C[03 DevOps]
    C --> D[04 SRE]
    D --> E[05 AI Engineering]
    E --> F[06 LLMs]
    F --> G[07 RAG]
    G --> H[08 Agentic AI]
    H --> I[09 AI Security]
    I --> J[10 Enterprise AI]
    J --> K[11 System Design]
    K --> L[12 Business Consulting]

    style A fill:#74c0fc
    style E fill:#b197fc
    style J fill:#69db7c
```

You don't have to go strictly in order. If you have a strong SE background, jump into the AI modules. If you're already doing ML, focus on enterprise and consulting layers.

---

## Next Step

Start with [01 — Software Engineering](../01-software-engineering/README.md) if you're building the foundation, or jump to [05 — AI Engineering](../05-ai-engineering/README.md) if you already have solid SE skills.
