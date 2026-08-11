# Project 02 — Enterprise RAG

## Business Problem

A large professional services firm has accumulated years of internal knowledge: process documentation, policy manuals, past project reports, legal contracts, and technical guides. This knowledge is spread across SharePoint, Confluence, shared drives, and email archives. Employees spend significant time searching for information, often finding outdated documents or not finding the answer at all and asking colleagues instead.

---

## Current Workflow

```
Employee has a question
     ↓
Search SharePoint / Confluence (5-15 min, often yields outdated results)
     ↓
     OR
Ask a colleague (interrupts someone, 10-30 min)
     ↓
     OR
Escalate to subject matter expert (wait 1-2 days)
     ↓
Maybe get the right answer
```

---

## Pain Points

- Knowledge is fragmented across five different systems
- Search relevance is poor — keyword search misses context
- Documents are often outdated and there's no way to know which version is current
- Onboarding new employees takes months because knowledge is hard to find
- Subject matter experts spend significant time answering repetitive questions
- No way to know what employees are actually searching for (no analytics)

---

## Proposed Solution

A production-grade Enterprise RAG system that:

1. **Ingests** documents from SharePoint, Confluence, and file shares on a scheduled basis
2. **Indexes** documents with metadata, versioning, and access controls
3. **Answers** natural language questions grounded in the company's actual documents
4. **Cites sources** so employees can verify and drill down
5. **Respects permissions** — users only see documents they're authorized to access
6. **Surfaces analytics** — what questions are employees asking? What's not being answered well?

---

## Architecture

```mermaid
graph TD
    subgraph Sources
        SP[SharePoint] --> CONNECTOR[Source Connectors]
        CF[Confluence] --> CONNECTOR
        GD[Google Drive] --> CONNECTOR
    end

    subgraph Indexing Pipeline - Scheduled
        CONNECTOR --> LOADER[Document Loader]
        LOADER --> CHUNK[Chunker\n512 tokens, 64 overlap]
        CHUNK --> EMBED[Embedding Model\ntext-embedding-3-small]
        EMBED --> VSTORE[(Vector Store\nQdrant)]
        LOADER --> META_DB[(Metadata DB\nPostgreSQL)]
    end

    subgraph Query Pipeline - Realtime
        USER[User Query] --> AUTH[Auth Check\nOIDC / SAML]
        AUTH --> EMBED_Q[Query Embedding]
        EMBED_Q --> RETRIEVE[Filtered Vector Search\nRBAC applied]
        RETRIEVE --> RERANK[Cohere Reranker]
        RERANK --> GEN[GPT-4o Generation\nWith Citations]
        GEN --> RESPONSE[Response + Sources]
    end

    VSTORE --> RETRIEVE
    META_DB --> RETRIEVE
    RESPONSE --> ANALYTICS[(Analytics DB)]

    style USER fill:#74c0fc
    style RESPONSE fill:#69db7c
    style VSTORE fill:#ff9900,color:#fff
```

---

## Tech Stack

| Component | Technology | Reason |
|---|---|---|
| Document loaders | LlamaIndex connectors | Pre-built SharePoint, Confluence, Google Drive loaders |
| Chunking | LlamaIndex + custom | Handles PDF, DOCX, HTML, Markdown differently |
| Embedding model | OpenAI text-embedding-3-small | Good quality, cost-effective at scale |
| Vector store | Qdrant (self-hosted) | Strong filtering/RBAC support, open source |
| Metadata store | PostgreSQL (RDS) | Document metadata, versions, access rules |
| Reranker | Cohere Rerank v3 | Significantly improves retrieval precision |
| LLM | GPT-4o | Best citation quality and instruction following |
| Authentication | Azure AD / OIDC | Integrate with customer's existing identity |
| API | FastAPI | Async, OpenAPI docs auto-generated |
| Frontend | React + TypeScript | Clean chat interface with source citations |
| Infrastructure | AWS ECS + Terraform | Customer's existing AWS account |
| Scheduling | AWS EventBridge + Lambda | Trigger nightly re-indexing |
| Evaluation | RAGAS | Continuous quality monitoring |

---

## Implementation Steps

### Phase 1: Foundation (Week 1-2)
1. Set up Qdrant and PostgreSQL in customer VPC
2. Build document loader for one source (SharePoint first — highest document volume)
3. Implement chunking pipeline with metadata extraction
4. Build embedding + indexing pipeline
5. Basic retrieval endpoint with score filtering

### Phase 2: Security & Access Control (Week 3)
6. Integrate with Azure AD for user authentication
7. Implement permission filtering in vector search
8. Store document ACLs in PostgreSQL
9. Test that users can't retrieve documents they don't have access to

### Phase 3: Quality (Week 4-5)
10. Add Cohere reranker
11. Implement citation extraction and formatting
12. Build evaluation dataset (20-30 question/answer pairs from SMEs)
13. Run RAGAS evaluation, establish quality baseline

### Phase 4: Frontend and Additional Sources (Week 6-7)
14. Build React chat interface with citation display
15. Add Confluence and Google Drive connectors
16. Scheduled nightly re-indexing via EventBridge

### Phase 5: Analytics and Handoff (Week 8)
17. Analytics dashboard: query volume, unanswered questions, popular topics
18. Performance optimization and load testing
19. Documentation and runbook
20. Handoff and training for customer team

---

## Security

- Document content stays within customer's AWS VPC
- Zero-retention API agreement with OpenAI for embeddings and generation
- ACL enforcement at retrieval time — server-side permission check, not client-side
- PII detection before LLM calls — customer names and personal data flagged
- All queries and source accesses logged for compliance audit
- API keys and secrets in AWS Secrets Manager
- HTTPS everywhere, mTLS between internal services

---

## Observability

| Metric | Purpose |
|---|---|
| Query latency (P50 / P95 / P99) | User experience monitoring |
| Retrieval score distribution | Detect knowledge base quality degradation |
| Answer acceptance rate (thumbs up/down) | User-reported quality signal |
| Queries with no results (score < threshold) | Identify knowledge gaps |
| Index freshness (time since last update per source) | Data staleness alerting |
| Token consumption per query | Cost tracking |

---

## Business Impact

Measure during a 4-week pilot with 20-30 active users before committing to projections:

- **Time to answer:** Track average time from question to acceptable answer (baseline vs. with system)
- **SME interruptions:** Count SME questions per week before and after
- **Onboarding speed:** Survey new hires — time to find answers independently
- **Query analytics:** Which topics generate the most questions? What's missing from the knowledge base?

---

## What to Explore Next

- [Project 04 — Customer Support Agent](../04-customer-support-agent/README.md) — builds on this RAG system
- [07 — RAG](../../roadmap/07-rag/README.md) — detailed RAG concepts
- [09 — AI Security](../../roadmap/09-ai-security/README.md) — RBAC and data governance for RAG
