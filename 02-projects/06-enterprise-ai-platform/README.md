# Project 06 — Enterprise AI Platform

## Business Problem

A large enterprise has successfully run multiple AI pilots: a document Q&A system, an email automation tool, and a customer support agent. Each pilot was built independently with its own infrastructure, its own LLM API integrations, its own authentication, its own monitoring. Now the CISO is asking about data governance, the CFO wants consolidated cost reporting, and the CTO wants to stop rebuilding the same infrastructure for every new AI project.

The enterprise needs a shared AI Platform — an internal platform that all AI projects build on top of.

---

## Current State

```
Project A: Document Q&A        Project B: Email Automation    Project C: Support Agent
─────────────────────────      ─────────────────────────      ─────────────────────────
Own OpenAI API key             Own Anthropic API key          Own OpenAI API key
Own auth implementation        Own auth implementation        Own auth (different)
Own vector store               Own vector store               Own vector store
Own rate limiting              No rate limiting               Own rate limiting
Own cost tracking              No cost tracking               Partial cost tracking
Own logging (different format) Own logging (different format) Own logging (different format)
Own deployment pipeline        Own deployment pipeline        Own deployment pipeline
```

This is unsustainable at scale. It creates security risk, drives up costs, and makes governance impossible.

---

## Platform Vision

The Enterprise AI Platform provides shared infrastructure that all internal AI projects use:

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        ENTERPRISE AI PLATFORM                               │
├──────────────┬──────────────┬──────────────┬──────────────┬─────────────────┤
│  AI Gateway  │  RAG Core    │  Auth &      │  Observ. &   │  Developer      │
│  (LLM API)  │  (Shared     │  Identity    │  Analytics   │  Portal         │
│             │  Vector)     │              │              │                 │
└──────────────┴──────────────┴──────────────┴──────────────┴─────────────────┘
                    ↑                   ↑                   ↑
              Project A            Project B            Project C
           (builds on top)      (builds on top)      (builds on top)
```

---

## Architecture

```mermaid
graph TD
    subgraph Client Applications
        APP_A[App A\nDocument Q&A]
        APP_B[App B\nEmail Automation]
        APP_C[App C\nSupport Agent]
    end

    subgraph AI Gateway
        GW[API Gateway\nFastAPI]
        GW --> AUTH_MW[Auth Middleware\nJWT / API Keys]
        GW --> RL[Rate Limiter\nRedis]
        GW --> ROUTER[Model Router\nCost + Quality Rules]
        GW --> CACHE[Response Cache\nRedis Semantic Cache]
    end

    subgraph LLM Providers
        ROUTER --> OPENAI[OpenAI API]
        ROUTER --> BEDROCK[AWS Bedrock\nClaude / Llama]
        ROUTER --> AZURE[Azure OpenAI\nGPT-4o]
    end

    subgraph RAG Core
        VSTORE[(Qdrant\nMulti-tenant)]
        EMBED_SVC[Embedding Service]
        IDX_SVC[Indexing Service]
    end

    subgraph Platform Services
        IAM[Identity Service\nOIDC / Azure AD]
        COST[Cost Tracker\nPostgreSQL]
        OBS[Observability\nPrometheus + Grafana]
        AUDIT[Audit Log\nPostgreSQL / S3]
    end

    subgraph Developer Portal
        DOCS[API Docs\nOpenAPI]
        SDKS[SDKs\nPython / TypeScript]
        USAGE[Usage Dashboard]
    end

    APP_A --> GW
    APP_B --> GW
    APP_C --> GW

    GW --> VSTORE
    GW --> EMBED_SVC
    GW --> IAM
    GW --> COST
    GW --> OBS
    GW --> AUDIT

    IDX_SVC --> EMBED_SVC
    IDX_SVC --> VSTORE

    style GW fill:#ff9900,color:#fff
    style VSTORE fill:#74c0fc
```

---

## Core Platform Components

### 1. AI Gateway

The central entry point for all LLM API calls.

```python
from fastapi import FastAPI, Depends, HTTPException
from fastapi.security import HTTPBearer
from pydantic import BaseModel

app = FastAPI(title="Enterprise AI Gateway", version="1.0.0")

class CompletionRequest(BaseModel):
    messages: list[dict]
    model: str | None = None       # Optional: platform auto-selects if not specified
    max_tokens: int = 1024
    temperature: float = 0.1
    project_id: str                # Required: for cost attribution
    use_cache: bool = True

class CompletionResponse(BaseModel):
    content: str
    model_used: str
    prompt_tokens: int
    completion_tokens: int
    cache_hit: bool
    request_id: str
    cost_usd: float

@app.post("/v1/chat/completions", response_model=CompletionResponse)
async def create_completion(
    request: CompletionRequest,
    token_payload: dict = Depends(verify_platform_token)
):
    # 1. Validate project_id belongs to requester
    project = await get_project(request.project_id, token_payload["sub"])

    # 2. Check rate limits
    await rate_limiter.check(project.id, "completions")

    # 3. Check cache
    cached = await cache.get(request.messages, request.model)
    if cached and request.use_cache:
        return cached

    # 4. Route to model
    model = request.model or router.select_model(request.messages)

    # 5. Call LLM
    result = await llm_client.complete(model, request.messages, request.max_tokens)

    # 6. Track cost
    await cost_tracker.record(project.id, model, result.usage)

    # 7. Audit log
    await audit_log.record(project.id, token_payload["sub"], request, result)

    # 8. Cache and return
    response = CompletionResponse(
        content=result.content,
        model_used=model,
        prompt_tokens=result.usage.prompt_tokens,
        completion_tokens=result.usage.completion_tokens,
        cache_hit=False,
        request_id=result.request_id,
        cost_usd=result.cost_usd
    )
    await cache.set(request.messages, model, response)
    return response
```

### 2. Multi-Tenant Vector Store

```python
class MultiTenantVectorStore:
    """Namespace isolation for multiple projects sharing Qdrant."""

    def __init__(self, qdrant_client):
        self.client = qdrant_client

    def collection_name(self, project_id: str, namespace: str) -> str:
        """Each project+namespace gets its own collection."""
        return f"{project_id}_{namespace}"

    async def upsert(self, project_id: str, namespace: str, points: list) -> None:
        collection = self.collection_name(project_id, namespace)
        await self.client.upsert(collection_name=collection, points=points)

    async def search(
        self,
        project_id: str,
        namespace: str,
        query_vector: list[float],
        top_k: int = 5,
        filters: dict | None = None
    ) -> list[dict]:
        collection = self.collection_name(project_id, namespace)
        results = await self.client.search(
            collection_name=collection,
            query_vector=query_vector,
            limit=top_k,
            query_filter=filters
        )
        return [{"id": r.id, "score": r.score, "payload": r.payload} for r in results]
```

### 3. Model Router

```python
from dataclasses import dataclass

@dataclass
class RoutingRule:
    model: str
    max_input_tokens: int
    cost_per_1k_input: float
    cost_per_1k_output: float
    latency_p50_ms: int

ROUTING_RULES = [
    RoutingRule("gpt-4o-mini", 128000, 0.00015, 0.0006, 500),
    RoutingRule("gpt-4o", 128000, 0.0025, 0.010, 1200),
    RoutingRule("claude-3-5-sonnet", 200000, 0.003, 0.015, 1500),
]

class ModelRouter:
    def select_model(
        self,
        messages: list[dict],
        quality_requirement: str = "standard",
        max_cost_per_call: float = 0.10
    ) -> str:
        token_count = self._estimate_tokens(messages)

        if quality_requirement == "high" or token_count > 50000:
            return "claude-3-5-sonnet"

        # Use cheapest model that fits within cost budget
        for rule in sorted(ROUTING_RULES, key=lambda r: r.cost_per_1k_input):
            estimated_cost = (token_count / 1000) * rule.cost_per_1k_input
            if estimated_cost <= max_cost_per_call and token_count <= rule.max_input_tokens:
                return rule.model

        return "gpt-4o"  # Fallback
```

---

## Tech Stack

| Component | Technology | Reason |
|---|---|---|
| API Gateway | FastAPI | Async, OpenAPI auto-docs, easy middleware |
| Auth | Keycloak / Azure AD | Enterprise SSO integration |
| Rate limiting | Redis + custom middleware | Per-project limits |
| Caching | Redis | Response and semantic cache |
| Vector store | Qdrant | Multi-tenancy via collections, strong filtering |
| Database | PostgreSQL (RDS) | Cost tracking, projects, audit logs |
| LLM providers | OpenAI, AWS Bedrock, Azure OpenAI | Failover + cost optimization |
| Observability | Prometheus + Grafana | Centralized metrics for all projects |
| Infrastructure | AWS EKS + Terraform | Scalable, customer's existing AWS |
| Developer portal | Backstage or custom React | SDK docs, usage dashboards |
| CI/CD | GitHub Actions | Automated test + deploy |

---

## Implementation Steps

### Phase 1: Core Gateway (Week 1-3)
1. FastAPI gateway with basic auth (API keys)
2. Single LLM provider (OpenAI) integration
3. Rate limiting per project
4. Cost tracking database schema
5. Basic Prometheus metrics

### Phase 2: Multi-tenancy and RAG Core (Week 4-6)
6. Multi-tenant Qdrant setup
7. Embedding service
8. Indexing API
9. Search API with project isolation

### Phase 3: Model Router and Caching (Week 7-8)
10. Model routing logic
11. Redis response cache
12. Multi-provider support (Bedrock, Azure OpenAI)

### Phase 4: Observability and Governance (Week 9-10)
13. Grafana dashboards for all projects
14. Cost reporting by project/department
15. Audit log API
16. Data governance policies in platform config

### Phase 5: Developer Portal and Onboarding (Week 11-12)
17. API documentation and SDK generation
18. Usage dashboards for project teams
19. Onboarding guide for new AI projects
20. First existing project migrated to platform

---

## Security

- All traffic encrypted in transit (TLS 1.3)
- Secrets management: AWS Secrets Manager for all provider API keys
- No LLM provider API keys in application code
- RBAC: project-level access control, data never crosses project boundaries
- Full audit trail: every API call logged with requester, project, and data classification
- DPA (Data Processing Agreement) enforced per project configuration
- PII detection middleware applied before all LLM calls

---

## Observability

| Metric | Level |
|---|---|
| API gateway latency (P50 / P95 / P99) | Platform |
| Cost per project per day | Project |
| Token consumption by model | Platform + Project |
| Cache hit rate | Platform |
| Rate limit violations | Project |
| Error rate by provider | Platform |
| Vector search latency | Platform |

---

## Business Impact

Success for this platform is measured by:

- **Adoption:** % of new AI projects built on platform vs. standalone
- **Cost visibility:** Finance team can attribute AI costs to departments
- **Security posture:** Audit coverage % across all AI systems
- **Developer velocity:** Time for a new project team to get their first LLM call working
- **Cost efficiency:** Platform-level caching and routing reducing per-call costs

---

## What to Explore Next

- [10 — Enterprise AI](../../roadmap/10-enterprise-ai/README.md) — governance and integration patterns
- [11 — System Design](../../roadmap/11-system-design/README.md) — platform architecture fundamentals
- [09 — AI Security](../../roadmap/09-ai-security/README.md) — platform-level security design
