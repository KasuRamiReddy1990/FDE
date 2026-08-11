# Project 01 — AI Email Automation

## Business Problem

A mid-size B2B company receives hundreds of inbound emails daily across sales, support, and operations. Each email must be read, categorized, routed to the right team, and responded to — often within hours. The current process is entirely manual.

---

## Current Workflow

```
Inbound Email
     ↓
Shared Inbox (Outlook / Gmail)
     ↓
Team member reads email (3-5 min)
     ↓
Manually categorize (support / sales / billing / other)
     ↓
Forward to correct team
     ↓
Team member drafts reply (10-20 min)
     ↓
Send response
```

---

## Pain Points

- High volume means emails sit unread for hours during peak periods
- Misrouting causes delay and frustration — emails go to wrong teams
- Repetitive queries (pricing, tracking, status) consume skilled employee time
- Inconsistent response quality and tone across the team
- No visibility into response times or volume by category
- After-hours emails go unaddressed until next business day

---

## Proposed Solution

An AI-powered email triage and response system that:

1. **Ingests** inbound emails in near real-time
2. **Classifies** by intent: support, sales inquiry, billing, general, spam
3. **Extracts** key entities: customer name, order number, product, urgency
4. **Routes** to the correct team queue automatically
5. **Drafts** a suggested response for common query types
6. **Human review** approves or edits drafted responses before sending
7. **Logs** all actions for analytics and compliance

Human agents remain in the loop for all outbound responses. The AI reduces time-to-draft from minutes to seconds.

---

## Architecture

```mermaid
graph TD
    EMAIL[Inbound Email\nOutlook / Gmail] --> WEBHOOK[Webhook / Poll\nEmail Connector]
    WEBHOOK --> QUEUE[Message Queue\nSQS / Redis]
    QUEUE --> PROCESSOR[Email Processor Service]

    subgraph Processor
        CLASSIFY[Intent Classifier\nLLM] --> EXTRACT[Entity Extractor\nLLM Structured Output]
        EXTRACT --> ROUTER[Routing Engine\nRule + LLM Hybrid]
        ROUTER --> DRAFTER[Response Drafter\nRAG + LLM]
    end

    DRAFTER --> REVIEW_DB[(Review Queue DB\nPostgreSQL)]
    REVIEW_DB --> UI[Agent Review UI]
    UI --> SEND[Send Email\nEmail API]

    PROCESSOR --> ANALYTICS[(Analytics DB)]
    UI --> ANALYTICS

    style EMAIL fill:#74c0fc
    style UI fill:#ff9900,color:#fff
    style SEND fill:#69db7c
```

---

## Tech Stack

| Component | Technology | Reason |
|---|---|---|
| Email ingestion | Microsoft Graph API / Gmail API | Native integration with enterprise mail |
| Message queue | AWS SQS | Reliable async processing, decouples ingestion from processing |
| Classifier | OpenAI GPT-4o-mini + structured output | Fast, cheap, accurate for classification |
| Entity extractor | OpenAI GPT-4o + Pydantic models | Reliable structured extraction |
| Response drafter | GPT-4o + RAG over knowledge base | Grounds responses in company policy docs |
| Vector store | pgvector (PostgreSQL extension) | Simplifies stack — no separate vector DB needed for this scale |
| Review UI | FastAPI + simple React frontend | Lightweight human-in-the-loop interface |
| Database | PostgreSQL (RDS) | Relational data for routing rules, audit logs |
| Infrastructure | AWS ECS Fargate + Terraform | Containerized, IaC-managed |
| CI/CD | GitHub Actions | Automated test + deploy |
| Observability | CloudWatch + structured logs | Centralized logging for customer's AWS account |

---

## Implementation Steps

### Phase 1: Core Pipeline (Week 1-2)
1. Set up email webhook/polling integration
2. Build classification pipeline with LLM structured output
3. Implement routing rules engine
4. Store emails and classifications in PostgreSQL

### Phase 2: Response Drafting (Week 3-4)
5. Build knowledge base from existing email templates and FAQs
6. Implement RAG pipeline over knowledge base
7. Build response drafting with context (email thread + similar past responses)
8. Create review queue API

### Phase 3: UI and Integration (Week 5-6)
9. Build minimal agent review UI
10. Implement one-click approve / edit flow
11. Connect to send via email API
12. End-to-end testing with real email samples

### Phase 4: Analytics and Hardening (Week 7-8)
13. Analytics dashboard: volume by category, response time, draft acceptance rate
14. Performance testing under load
15. Security review: input sanitization, PII handling
16. Runbook and handoff documentation

---

## Security

- PII redaction before LLM processing (customer names, contact details hashed in logs)
- All email content stays within customer's AWS VPC
- No email content stored in external LLM provider's training data (use zero-data-retention agreements)
- RBAC for review UI — agents only see their assigned queue
- Audit log of all AI classifications, routing decisions, and approved responses
- API keys stored in AWS Secrets Manager, never in code

---

## Observability

Key metrics to track:

| Metric | Target | Alert Threshold |
|---|---|---|
| Email processing latency (ingest to draft) | < 30 seconds | > 120 seconds |
| Classification confidence | > 85% avg | < 70% avg |
| Draft acceptance rate (no edit needed) | Track over time | Drop > 20% from baseline |
| Misrouting rate | < 2% | > 5% |
| Queue depth | < 50 unprocessed | > 200 |
| Error rate | < 1% | > 3% |

---

## Business Impact

This project is expected to deliver value in the following areas (validate with actual pilot measurements):

- **Volume handled per agent:** Agents can review and send AI-drafted responses significantly faster than writing from scratch
- **Routing accuracy:** Automated routing eliminates manual forwarding overhead
- **After-hours coverage:** Emails can be triaged and queued immediately, even overnight
- **Response consistency:** AI drafts from the same knowledge base, reducing quality variance

Measure actual improvements during a 4-week pilot before committing to long-term projections.

---

## What to Explore Next

- [Project 02 — Enterprise RAG](../02-enterprise-rag/README.md) — the knowledge base used in this project
- [07 — RAG](../../roadmap/07-rag/README.md) — deep dive on the retrieval layer
- [09 — AI Security](../../roadmap/09-ai-security/README.md) — PII handling and prompt injection in email context
