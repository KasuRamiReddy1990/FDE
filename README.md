# Forward Deployed Engineer (FDE) Roadmap

**A practical, project-based learning hub to become a Forward Deployed Engineer in the AI era.**

📖 **Printable book:** [Download the A4 PDF](FDE-BOOK.pdf) · [Read the Markdown edition](FDE-BOOK.md)

---

[![GitHub Stars](https://img.shields.io/github/stars/techmahato/forward-deployed-engineer-roadmap?style=social)](https://github.com/techmahato/forward-deployed-engineer-roadmap)
[![GitHub Forks](https://img.shields.io/github/forks/techmahato/forward-deployed-engineer-roadmap?style=social)](https://github.com/techmahato/forward-deployed-engineer-roadmap/fork)
[![GitHub Watchers](https://img.shields.io/github/watchers/techmahato/forward-deployed-engineer-roadmap?style=social)](https://github.com/techmahato/forward-deployed-engineer-roadmap)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/techmahato/forward-deployed-engineer-roadmap/pulls)
[![Maintained](https://img.shields.io/badge/Maintained-yes-green.svg)](https://github.com/techmahato/forward-deployed-engineer-roadmap)

[![YouTube](https://img.shields.io/badge/YouTube-TechMahato-red?logo=youtube)](https://www.youtube.com/@techmahato)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-ArbindMahato-blue?logo=linkedin)](https://www.linkedin.com/in/arbindmahato/)
[![Medium](https://img.shields.io/badge/Medium-@techmahato-black?logo=medium)](http://medium.com/@techmahato)
[![Website](https://img.shields.io/badge/Website-techmahato.com-orange)](https://techmahato.com)
[![GitHub](https://img.shields.io/badge/GitHub-techmahato-black?logo=github)](https://github.com/techmahato/)

---

> ⭐ **If this roadmap helps you, please Star and Fork this repository!**
> It helps more engineers discover this resource and motivates continued updates.
>
> 👉 [⭐ Star this repo](https://github.com/techmahato/forward-deployed-engineer-roadmap) · [🍴 Fork this repo](https://github.com/techmahato/forward-deployed-engineer-roadmap/fork) · [📺 Watch on YouTube](https://www.youtube.com/@techmahato)

---

## Table of Contents

- [What is a Forward Deployed Engineer?](#what-is-a-forward-deployed-engineer)
- [Why This Roadmap?](#why-this-roadmap)
- [Who This Is For](#who-this-is-for)
- [Skill Map](#skill-map)
- [Roadmap](#roadmap)
- [Projects](#projects)
- [Case Studies](#case-studies)
- [Career](#career)
- [How to Use This Roadmap](#how-to-use-this-roadmap)
- [Repository Structure](#repository-structure)
- [About the Author](#-about-the-author)
- [Support This Project](#-support-this-project)
- [Contributing](#contributing)

---

## What is a Forward Deployed Engineer?

A **Forward Deployed Engineer (FDE)** is a customer-facing technical engineer who embeds with enterprise clients to solve real business problems using AI, software, and data. FDEs don't just recommend solutions — they build them on-site, at speed, in production.

FDEs operate at the intersection of five disciplines:

| Discipline | Role in FDE Work |
|---|---|
| **Software Engineering** | Build production-grade systems and integrations |
| **AI Engineering** | Design and deploy LLM-powered solutions |
| **Cloud & DevOps** | Deploy, scale, and operate reliably on cloud infrastructure |
| **Product Thinking** | Translate business needs into technical solutions |
| **Consulting** | Discover problems, communicate ROI, influence decisions |

### The FDE Mindset

> **Problem First → Technology Second → Business Outcome Always**

Companies like **OpenAI, Anthropic, Palantir, Scale AI, Cohere, and Databricks** hire FDEs to deploy AI at enterprise customers. This roadmap teaches you how to think and build like one.

---

## Why This Roadmap?

Most AI and DevOps learning resources teach skills in isolation. This roadmap is different:

- **Project-based from day one** — every skill ties to a real deliverable you can put in your portfolio
- **Enterprise-focused** — covers ERP/CRM integration, multi-tenancy, AI governance, and FinOps that other roadmaps skip
- **End-to-end coverage** — from Python APIs to multi-agent LangGraph systems to communicating ROI to a CTO
- **FDE-specific framing** — every module is anchored to customer-facing AI deployment scenarios
- **Built by a practitioner** — created by a working Senior Cloud & DevOps Engineer with real corporate training experience

---

## Who This Is For

This roadmap is built for engineers who want to:

- Build production-grade AI solutions for enterprise customers
- Work at companies like OpenAI, Anthropic, Palantir, Scale AI, Cohere, or Databricks
- Transition from software engineering, ML engineering, or DevOps into AI deployment work
- Develop full-stack skills to take a problem from discovery through production
- Land an FDE, AI Solutions Engineer, or Technical Customer Success Engineer role

**Prerequisites:** Basic programming experience. No ML research background required.

---

## Skill Map

### Layer Overview

| Layer | Modules | What You Learn |
|---|---|---|
| **Foundation** | 01–04 | Python, Cloud, DevOps, SRE — the engineering base every FDE needs |
| **AI Core** | 05–09 | LLM APIs, RAG, Agents, AI Security — the AI deployment layer |
| **Enterprise** | 10–12 | Enterprise integration, system design, business consulting |

### Full Skill Coverage

| Skill Area | Module |
|---|---|
| Python, REST APIs, Testing, Design Patterns | [01 — Software Engineering](01-roadmap/01-software-engineering/README.md) |
| AWS/Azure/GCP, Terraform, Docker, IAM | [02 — Cloud Engineering](01-roadmap/02-cloud-engineering/README.md) |
| CI/CD, Kubernetes, GitOps, Secrets Management | [03 — DevOps Platform](01-roadmap/03-devops-platform/README.md) |
| SLIs/SLOs, Prometheus, Grafana, OpenTelemetry | [04 — SRE & Observability](01-roadmap/04-sre-observability/README.md) |
| LLM APIs, Prompt Engineering, Embeddings, Evaluation | [05 — AI Engineering](01-roadmap/05-ai-engineering/README.md) |
| GPT-4, Claude, Llama, Token Economics, Fine-tuning | [06 — LLMs](01-roadmap/06-llms/README.md) |
| RAG Architecture, Chunking, Vector Search, RAGAS | [07 — RAG](01-roadmap/07-rag/README.md) |
| Agents, ReAct, LangGraph, CrewAI, AutoGen | [08 — Agentic AI](01-roadmap/08-agentic-ai/README.md) |
| Prompt Injection, OWASP LLM Top 10, Guardrails, PII | [09 — AI Security](01-roadmap/09-ai-security/README.md) |
| ERP/CRM/ITSM Integration, AI FinOps, Governance | [10 — Enterprise AI](01-roadmap/10-enterprise-ai/README.md) |
| Scalability, CAP Theorem, API Design, Caching, Queuing | [11 — System Design](01-roadmap/11-system-design/README.md) |
| Discovery Workshops, ROI Modeling, Executive Communication | [12 — Business Consulting](01-roadmap/12-business-consulting/README.md) |

---

## Roadmap

### Layer 1: Foundation

Build the engineering base. Without this layer, AI work is fragile and undeployable.

| # | Module | What You Learn |
|---|---|---|
| 00 | [Overview](01-roadmap/00-overview/README.md) | FDE definition, mindset, skill map, how to navigate this roadmap |
| 01 | [Software Engineering](01-roadmap/01-software-engineering/README.md) | Python, REST APIs, databases, testing, design patterns |
| 02 | [Cloud Engineering](01-roadmap/02-cloud-engineering/README.md) | AWS core services, Terraform, containers, IAM, networking |
| 03 | [DevOps Platform](01-roadmap/03-devops-platform/README.md) | CI/CD pipelines, Docker Compose, Kubernetes basics, secrets management |
| 04 | [SRE & Observability](01-roadmap/04-sre-observability/README.md) | Logging, metrics, tracing, alerting, incident response |

### Layer 2: AI Core

The AI deployment layer. Build, evaluate, secure, and scale AI systems in production.

| # | Module | What You Learn |
|---|---|---|
| 05 | [AI Engineering](01-roadmap/05-ai-engineering/README.md) | LLM APIs, prompt engineering, embeddings, AI pipelines, evaluation |
| 06 | [LLMs](01-roadmap/06-llms/README.md) | How LLMs work, major model families, fine-tuning vs RAG tradeoffs |
| 07 | [RAG](01-roadmap/07-rag/README.md) | Full RAG pipeline: load, chunk, embed, retrieve, rerank, generate |
| 08 | [Agentic AI](01-roadmap/08-agentic-ai/README.md) | ReAct loops, tool use, multi-agent systems, LangGraph, CrewAI |
| 09 | [AI Security](01-roadmap/09-ai-security/README.md) | Prompt injection, OWASP LLM Top 10, guardrails, PII handling |

### Layer 3: Enterprise

The FDE differentiator. Most engineers skip this layer — it's what separates FDE work from internal ML engineering.

| # | Module | What You Learn |
|---|---|---|
| 10 | [Enterprise AI](01-roadmap/10-enterprise-ai/README.md) | ERP/CRM integration, data governance, AI FinOps, compliance |
| 11 | [System Design](01-roadmap/11-system-design/README.md) | Scalability, reliability, API design, caching, queueing patterns |
| 12 | [Business Consulting](01-roadmap/12-business-consulting/README.md) | Discovery workshops, stakeholder mapping, ROI modeling, exec communication |

---

## Projects

End-to-end projects that combine multiple skills across all three layers. Build these for your FDE portfolio — each is designed to be walked through both technically and from a business perspective.

| # | Project | Core Skills |
|---|---|---|
| 01 | [AI Email Automation](02-projects/01-ai-email-automation/README.md) | LLM classification, RAG, email API integration |
| 02 | [Enterprise RAG](02-projects/02-enterprise-rag/README.md) | Full RAG pipeline, access control, evaluation with RAGAS |
| 03 | [AI Invoice Processor](02-projects/03-ai-invoice-processor/README.md) | Vision models, structured extraction, SAP integration |
| 04 | [Customer Support Agent](02-projects/04-customer-support-agent/README.md) | LangGraph agent, tool use, Zendesk integration |
| 05 | [AI Operations Agent](02-projects/05-ai-operations-agent/README.md) | Autonomous ops, Kubernetes tools, incident response automation |
| 06 | [Enterprise AI Platform](02-projects/06-enterprise-ai-platform/README.md) | AI gateway, multi-tenancy, model routing, FinOps dashboard |

---

## Case Studies

Real-world deployment scenarios with architecture decisions, tradeoffs, and lessons learned.

| Industry | Case Study | What You Learn |
|---|---|---|
| Fintech | [AI Compliance Document Review](04-case-studies/01-fintech/README.md) | Regulated AI, audit trails, document intelligence |
| Healthcare | [Clinical Documentation Assistant](04-case-studies/02-healthcare/README.md) | HIPAA constraints, clinical NLP, EHR integration |
| E-Commerce | [AI Customer Support at Scale](04-case-studies/03-ecommerce/README.md) | High-volume agent systems, escalation logic, CRM sync |
| Logistics | [AI Operations Intelligence](04-case-studies/04-logistics/README.md) | Real-time data pipelines, predictive ops, fleet integration |

---

## Career

Resources to help you land and grow in an FDE role.

| Resource | What It Covers |
|---|---|
| [FDE Career Path](03-career/01-fde-career-path/README.md) | Levels, transitions in/out, skills that accelerate growth |
| [FDE Skills Inventory](03-career/02-fde-skills/README.md) | Full skills list with self-assessment template |
| [FDE vs. AI Engineer](03-career/03-fde-vs-ai-engineer/README.md) | Key differences, when to choose each path |
| [FDE vs. Solutions Architect](03-career/04-fde-vs-solutions-architect/README.md) | Role spectrum, overlap, and differentiation |
| [FDE Interview Guide](03-career/05-fde-interview-guide/README.md) | Interview rounds, prep strategies, common questions and answers |

---

## How to Use This Roadmap

**Starting from scratch?**
Go through modules in order: **01 → 12**. Each module links to the next. Tackle projects as you complete the relevant modules. Expect 6–12 months for a thorough pass.

**Strong software engineering background?**
Skip to [05 — AI Engineering](01-roadmap/05-ai-engineering/README.md) and work through the AI Core and Enterprise layers. Return to Foundation modules only for specific gaps.

**Already doing ML or AI work?**
Focus on [10 — Enterprise AI](01-roadmap/10-enterprise-ai/README.md), [11 — System Design](01-roadmap/11-system-design/README.md), and [12 — Business Consulting](01-roadmap/12-business-consulting/README.md) — these layers differentiate FDE from internal ML engineering.

**Preparing for interviews?**
Start with the [FDE Interview Guide](03-career/05-fde-interview-guide/README.md). Build at least one project and be able to walk through it technically and from a business outcome perspective.

---

## Repository Structure

```
forward-deployed-engineer-roadmap/
├── README.md                              ← You are here
├── 01-roadmap/                            ← Learning modules (00–12)
│   ├── 00-overview/README.md
│   ├── 01-software-engineering/README.md
│   ├── 02-cloud-engineering/README.md
│   ├── 03-devops-platform/README.md
│   ├── 04-sre-observability/README.md
│   ├── 05-ai-engineering/README.md
│   ├── 06-llms/README.md
│   ├── 07-rag/README.md
│   ├── 08-agentic-ai/README.md
│   ├── 09-ai-security/README.md
│   ├── 10-enterprise-ai/README.md
│   ├── 11-system-design/README.md
│   └── 12-business-consulting/README.md
├── 02-projects/                           ← End-to-end project guides
│   ├── 01-ai-email-automation/README.md
│   ├── 02-enterprise-rag/README.md
│   ├── 03-ai-invoice-processor/README.md
│   ├── 04-customer-support-agent/README.md
│   ├── 05-ai-operations-agent/README.md
│   └── 06-enterprise-ai-platform/README.md
├── 03-career/                             ← Career guides and interview prep
│   ├── 01-fde-career-path/README.md
│   ├── 02-fde-skills/README.md
│   ├── 03-fde-vs-ai-engineer/README.md
│   ├── 04-fde-vs-solutions-architect/README.md
│   └── 05-fde-interview-guide/README.md
├── 04-case-studies/                       ← Real deployment scenarios
│   ├── 01-fintech/README.md
│   ├── 02-healthcare/README.md
│   ├── 03-ecommerce/README.md
│   └── 04-logistics/README.md
└── 05-docs/                               ← Architecture diagrams and resources
    ├── architecture/
    ├── diagrams/
    └── resources/
```

---

## 👨‍💻 About the Author

**[Arbind Kumar Mahato](https://techmahato.com)** — *Senior Cloud & DevOps Engineer | AWS Community Builder | AI & Agentic AI Corporate Trainer*

Arbind Kumar Mahato is a Senior Cloud & DevOps Engineer specializing in AWS, Kubernetes, Terraform, Platform Engineering, DevSecOps, and AI-driven automation. He creates practical, hands-on content focused on cloud, DevOps, Kubernetes, AI engineering, and modern platform engineering.

Under the **Tech Mahato** brand — *India's #1 Cloud DevOps & Agentic AI Training* — Arbind has trained hundreds of engineers across India in cloud-native and AI technologies through live workshops, corporate training, and free YouTube content.

### Connect & Follow

| Platform | Link |
|---|---|
| 🌐 Website | [techmahato.com](https://techmahato.com) |
| 📺 YouTube | [youtube.com/@techmahato](https://www.youtube.com/@techmahato) |
| 💼 LinkedIn | [linkedin.com/in/arbindmahato](https://www.linkedin.com/in/arbindmahato/) |
| ✍️ Medium | [medium.com/@techmahato](http://medium.com/@techmahato) |
| 💻 GitHub | [github.com/techmahato](https://github.com/techmahato/) |

> 📺 **Subscribe to [Tech Mahato on YouTube](https://www.youtube.com/@techmahato)** for free video content on Cloud, DevOps, Kubernetes, Terraform, and Agentic AI.

---

## 🌟 Support This Project

If this roadmap helped you:

- ⭐ **[Star the repository](https://github.com/techmahato/forward-deployed-engineer-roadmap)** — it helps others discover this resource
- 🍴 **[Fork and personalize](https://github.com/techmahato/forward-deployed-engineer-roadmap/fork)** — adapt it to your own learning journey
- 📢 **Share with your network** — help other engineers find their path to FDE
- 📺 **[Subscribe on YouTube](https://www.youtube.com/@techmahato)** — free cloud, DevOps, and AI content every week
- 💼 **[Connect on LinkedIn](https://www.linkedin.com/in/arbindmahato/)** — stay updated on new content
- ✍️ **[Follow on Medium](http://medium.com/@techmahato)** — deep-dive articles on cloud and AI

---

## Contributing

Contributions are welcome. Before opening a PR:

- Follow the naming convention: `lowercase-kebab-case` for all folders and files
- Every folder must have a `README.md` with real, substantive content — no placeholders
- Content must be technically accurate — cite sources for any statistics or external claims
- Follow the FDE mindset: practical, business-outcome-oriented, not purely theoretical
- Verify that all internal links resolve correctly before submitting
- Keep PRs focused — one topic or fix per PR makes review faster

---

*Built with ❤️ by [Arbind Kumar Mahato](https://techmahato.com) | [Tech Mahato](https://www.youtube.com/@techmahato) — India's #1 Cloud DevOps & Agentic AI Training*

*This roadmap is a living document. The AI field moves fast — content is updated as practices evolve.*
