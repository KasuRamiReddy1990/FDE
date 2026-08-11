# 11 — System Design for FDEs

## Why System Design Matters for FDEs

FDEs don't just write application code — they design systems that need to scale, stay available, and integrate cleanly with existing enterprise architecture. When you present a solution to a customer's engineering team, you need to defend architectural decisions.

System design credibility also opens doors. Enterprise architects and senior engineers respect FDEs who can engage at the architectural level. It's the difference between being treated as a vendor and being treated as a trusted partner.

---

## Core Principles

### Scalability

The system can handle growing load by adding resources.

- **Vertical scaling:** Bigger machines (CPU, RAM). Simple but has limits.
- **Horizontal scaling:** More machines. Requires stateless services, load balancing.
- **Scale out AI services:** LLM API calls are stateless — trivially horizontally scalable. Vector stores and databases require more care.

### Reliability

The system continues working correctly even when components fail.

- Design for failure: assume any component can fail at any time
- Use retries with exponential backoff for external API calls
- Circuit breakers prevent cascading failures

```python
import time
import random
from functools import wraps

def retry_with_backoff(max_retries: int = 3, base_delay: float = 1.0):
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(max_retries):
                try:
                    return func(*args, **kwargs)
                except Exception as e:
                    if attempt == max_retries - 1:
                        raise
                    delay = base_delay * (2 ** attempt) + random.uniform(0, 1)
                    time.sleep(delay)
        return wrapper
    return decorator

@retry_with_backoff(max_retries=3, base_delay=1.0)
def call_llm_api(prompt: str) -> str:
    # LLM API call that may fail transiently
    ...
```

### Availability

The system is accessible when users need it. Measured as uptime percentage.

| Availability | Downtime/Year | Downtime/Month |
|---|---|---|
| 99% | ~3.65 days | ~7.3 hours |
| 99.5% | ~1.83 days | ~3.6 hours |
| 99.9% | ~8.76 hours | ~43.8 minutes |
| 99.99% | ~52.6 minutes | ~4.4 minutes |

Availability is achieved through: redundancy, health checks, automatic failover, graceful degradation.

---

## CAP Theorem

In a distributed system, you can guarantee at most two of:

- **C**onsistency — every read gets the most recent write
- **A**vailability — every request gets a response (not guaranteed to be latest data)
- **P**artition tolerance — system continues despite network partitions

Network partitions are unavoidable in distributed systems, so the real choice is **CP vs. AP**:

| Choice | Systems | When to Use |
|---|---|---|
| CP (Consistent + Partition tolerant) | PostgreSQL, MongoDB (strong), HBase | Financial transactions, inventory |
| AP (Available + Partition tolerant) | DynamoDB, Cassandra, CouchDB | User sessions, analytics, content |

**FDE Rule:** AI chat history is AP — eventual consistency is fine. Invoice records are CP — you need exact consistency.

---

## Microservices vs. Monolith

FDEs deploying PoCs should start with a modular monolith. Don't over-engineer.

```
MONOLITH                    MICROSERVICES
────────────────────        ────────────────────────────────
Single deployable unit      Multiple independent services
Simple to develop           Complex to orchestrate
Easy to debug               Hard to trace across services
Scales as one unit          Scales independently per service

Use for:                    Use for:
- PoCs and pilots           - Proven, scaling products
- Teams < 10 engineers      - Teams > 50 engineers
- Early customer deploys    - Multiple independent release cycles
```

### Modular Monolith Pattern (FDE Recommended for Pilots)

```
ai-service/
├── src/
│   ├── api/           # FastAPI routes only
│   ├── ingestion/     # Document loading and indexing
│   ├── retrieval/     # Vector search
│   ├── generation/    # LLM calls
│   ├── integration/   # CRM, ERP connectors
│   └── core/          # Config, logging, shared models
├── tests/
└── main.py
```

Each module is independently testable but deployed together. When scaling requires it, each module can be extracted into a separate service.

---

## API Design

Well-designed APIs make your AI service easy for customer teams to integrate with.

### REST API Best Practices

```python
from fastapi import FastAPI, HTTPException, status
from pydantic import BaseModel

app = FastAPI(title="Enterprise AI Service", version="1.0.0")

class AskRequest(BaseModel):
    question: str
    session_id: str | None = None
    max_tokens: int = 1024

class AskResponse(BaseModel):
    answer: str
    sources: list[str]
    session_id: str
    tokens_used: int

# Use nouns, not verbs in URLs
# Good: POST /questions  (create a new question/answer)
# Bad: POST /ask-question

@app.post("/questions", response_model=AskResponse, status_code=status.HTTP_200_OK)
async def ask_question(request: AskRequest):
    try:
        result = await rag_service.answer(request.question, request.session_id)
        return AskResponse(**result)
    except ValueError as e:
        raise HTTPException(status_code=400, detail=str(e))
    except Exception as e:
        raise HTTPException(status_code=500, detail="Internal error")

# Health and readiness endpoints — required for Kubernetes
@app.get("/health")
async def health():
    return {"status": "healthy"}

@app.get("/ready")
async def ready():
    checks = {
        "vector_store": await check_vector_store(),
        "llm_api": await check_llm_api(),
        "database": await check_database()
    }
    if not all(checks.values()):
        raise HTTPException(status_code=503, detail=checks)
    return checks
```

---

## Caching Strategy

```mermaid
graph TD
    REQUEST[Incoming Request] --> L1[L1: In-Memory Cache\nLocal, fast, small]
    L1 -- Miss --> L2[L2: Redis Cache\nShared, larger, TTL-based]
    L2 -- Miss --> L3[L3: Database / Vector Store\nSource of truth]
    L3 --> L2
    L2 --> L1
    L1 --> RESPONSE[Response]
```

| Cache Layer | Tool | TTL | Use Case |
|---|---|---|---|
| L1 in-memory | Python dict / lru_cache | Seconds | Per-request dedup |
| L2 distributed | Redis | Minutes–hours | LLM response caching, session state |
| L3 semantic | Redis + embedding similarity | Hours | Semantically similar query caching |

---

## Message Queuing

Use queues for work that:
- Takes longer than a user wants to wait (async processing)
- Needs reliable delivery guarantees
- Should be decoupled from the request/response cycle

```mermaid
graph LR
    API[API Service] --> QUEUE[(SQS / RabbitMQ\n/ Redis Queue)]
    QUEUE --> WORKER1[Worker 1\nDocument Processor]
    QUEUE --> WORKER2[Worker 2\nDocument Processor]
    QUEUE --> WORKER3[Worker 3\nDocument Processor]
    WORKER1 --> VSTORE[(Vector Store)]
    WORKER2 --> VSTORE
    WORKER3 --> VSTORE
```

### When to Queue vs. Synchronous

| Scenario | Synchronous | Queue |
|---|---|---|
| User asks a question | Yes | No |
| User uploads 500 documents | No | Yes |
| Nightly index refresh | No | Yes (scheduled) |
| Webhook from CRM (process lead) | No | Yes |
| Real-time translation | Yes | No |

---

## AI System Design Patterns

### Pattern 1: Request-Response RAG
Standard synchronous Q&A. Request → retrieve → generate → respond.
Best for: < 5 second acceptable latency, single-turn queries.

### Pattern 2: Streaming RAG
Generate and stream tokens back as produced. User sees output appearing progressively.
Best for: Long responses, chat interfaces, > 3 second expected generation time.

### Pattern 3: Async Job Queue
Request triggers background job, client polls or receives webhook when done.
Best for: Document processing, batch analysis, long-running agent tasks.

### Pattern 4: Event-Driven AI
System events trigger AI processing (new document, new ticket, new lead).
Best for: Automation pipelines, autonomous workflows.

```python
# Event-driven pattern with SQS
import boto3
import json

def process_new_document_event(event: dict):
    """Triggered by S3 ObjectCreated event via SQS."""
    for record in event["Records"]:
        s3_info = record["body"]
        message = json.loads(s3_info)

        bucket = message["s3"]["bucket"]["name"]
        key = message["s3"]["object"]["key"]

        # Process asynchronously
        document_pipeline.run(bucket=bucket, key=key)
```

---

## What to Learn Next

- [12 — Business Consulting](../12-business-consulting/README.md) — communicate these architectures to executives
- [10 — Enterprise AI](../10-enterprise-ai/README.md) — enterprise-specific architectural concerns
- [Project: Enterprise AI Platform](../../projects/06-enterprise-ai-platform/README.md) — apply system design to a full platform
