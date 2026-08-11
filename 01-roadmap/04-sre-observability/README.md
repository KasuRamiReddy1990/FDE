# 04 — SRE & Observability for FDEs

## Why Observability Matters for FDEs

You deploy an AI solution at a customer site. It goes to production. Three weeks later, the customer calls: "The AI is giving wrong answers and nobody knows why."

Without observability, you're flying blind. With it, you can pinpoint:
- Which requests are failing and why
- What prompts are being sent to the LLM
- How long each pipeline stage takes
- When vector search starts degrading
- What changed in the last deployment

Enterprise customers have SLAs, compliance requirements, and audit needs. FDEs who can instrument, monitor, and respond to production issues are far more effective than those who can't.

---

## The Three Pillars of Observability

```mermaid
graph TD
    LOGS[Logs - What happened?] --> PLATFORM[Observability Platform]
    METRICS[Metrics - How is performance?] --> PLATFORM
    TRACES[Traces - Where did time go?] --> PLATFORM
    PLATFORM --> ALERTS[Alerting]
    PLATFORM --> DASHBOARDS[Dashboards]
    PLATFORM --> INCIDENT[Incident Response]
    style LOGS fill:#74c0fc
    style METRICS fill:#69db7c
    style TRACES fill:#b197fc
```

---

## SLIs, SLOs, and SLAs

| Term | Definition | Example |
|---|---|---|
| **SLI** | The metric you measure | P95 response latency |
| **SLO** | Your internal target | P95 latency < 3 seconds |
| **SLA** | The contractual commitment | 99.5% uptime per month |

### Example SLOs for AI Services

```
Availability:   >= 99.5% uptime (rolling 30 days)
Latency:        P95 < 4 seconds for LLM queries
                P95 < 500ms for cached/retrieval queries
Error Rate:     < 1% 5xx errors over any 5-minute window
Quality:        Hallucination rate < target% (measured via eval pipeline)
```

**Error Budget:** 99.5% SLO = 0.5% budget = ~3.6 hours downtime/month allowed. Track your error budget to balance feature velocity vs. reliability investment.

---

## Structured Logging

Always log as JSON in production. Structured logs are queryable in CloudWatch, Elasticsearch, and Loki.

```python
import logging
import json
import time
from contextvars import ContextVar

request_id_var: ContextVar[str] = ContextVar("request_id", default="")

class StructuredLogger:
    def __init__(self, service_name: str):
        self.service_name = service_name

    def _log(self, level: str, message: str, **kwargs):
        entry = {
            "timestamp": time.strftime("%Y-%m-%dT%H:%M:%SZ", time.gmtime()),
            "level": level,
            "service": self.service_name,
            "request_id": request_id_var.get(),
            "message": message,
            **kwargs
        }
        print(json.dumps(entry))

    def info(self, message: str, **kwargs):
        self._log("INFO", message, **kwargs)

    def error(self, message: str, **kwargs):
        self._log("ERROR", message, **kwargs)

logger = StructuredLogger("ai-service")

# Log LLM request
logger.info(
    "LLM request completed",
    model="gpt-4o",
    prompt_tokens=1200,
    completion_tokens=350,
    latency_ms=2340,
    user_id="user-123"
)
```

### What to Log in AI Services

| Event | Key Fields |
|---|---|
| LLM Request | model, prompt_tokens, completion_tokens, latency_ms |
| RAG Retrieval | num_results, top_score, index_name, latency_ms |
| Embedding Generation | text_length, model, latency_ms |
| Errors | error_type, error_message, stack_trace, request_id |
| Guardrail Triggered | rule_name, severity, action_taken |

---

## Metrics with Prometheus

```python
from prometheus_client import Counter, Histogram, Gauge

REQUEST_COUNT = Counter(
    "ai_requests_total",
    "Total AI service requests",
    ["method", "endpoint", "status"]
)

REQUEST_LATENCY = Histogram(
    "ai_request_duration_seconds",
    "Request latency in seconds",
    ["endpoint"],
    buckets=[0.1, 0.5, 1.0, 2.5, 5.0, 10.0]
)

LLM_TOKEN_COUNT = Counter(
    "llm_tokens_total",
    "Total LLM tokens consumed",
    ["model", "type"]  # type: prompt | completion
)

VECTOR_SEARCH_SCORE = Histogram(
    "vector_search_top_score",
    "Top relevance score from vector search",
    buckets=[0.5, 0.6, 0.7, 0.75, 0.8, 0.85, 0.9, 0.95, 1.0]
)
```

### Key PromQL Queries

```promql
# Request rate (per second over 5 min)
rate(ai_requests_total[5m])

# P95 latency
histogram_quantile(0.95, rate(ai_request_duration_seconds_bucket[5m]))

# Error rate
rate(ai_requests_total{status=~"5.."}[5m]) / rate(ai_requests_total[5m])

# LLM tokens per minute
rate(llm_tokens_total[1m]) * 60

# Vector search quality degradation signal
histogram_quantile(0.5, rate(vector_search_top_score_bucket[10m])) < 0.7
```

---

## Distributed Tracing with OpenTelemetry

Tracing shows where time is spent in a request. Critical for AI pipelines with multiple stages.

```python
from opentelemetry import trace

tracer = trace.get_tracer("ai-service")

async def rag_query(query: str, user_id: str) -> str:
    with tracer.start_as_current_span("rag_query") as span:
        span.set_attribute("user.id", user_id)
        span.set_attribute("query.length", len(query))

        with tracer.start_as_current_span("embed_query"):
            embedding = await embed_text(query)

        with tracer.start_as_current_span("vector_search") as vs_span:
            results = await vector_store.search(embedding, top_k=5)
            vs_span.set_attribute("results.count", len(results))
            vs_span.set_attribute("top_score", results[0].score if results else 0)

        with tracer.start_as_current_span("llm_generate") as llm_span:
            response = await llm.generate(query, context=results)
            llm_span.set_attribute("tokens.prompt", response.prompt_tokens)
            llm_span.set_attribute("tokens.completion", response.completion_tokens)

        return response.text
```

---

## Grafana Dashboard Panels

| Panel | Alert Threshold |
|---|---|
| Request rate (RPS) | — |
| P50 / P95 / P99 latency | P95 > SLO |
| Error rate % | > 1% |
| LLM token consumption (hourly) | Cost spike detection |
| Vector search score distribution | P50 < 0.7 |
| Cache hit rate | < 60% |

---

## Alerting Rules (Prometheus)

```yaml
groups:
  - name: ai-service
    rules:
      - alert: HighErrorRate
        expr: >
          rate(ai_requests_total{status=~"5.."}[5m]) /
          rate(ai_requests_total[5m]) > 0.01
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "AI service error rate above 1%"

      - alert: HighP95Latency
        expr: >
          histogram_quantile(0.95,
            rate(ai_request_duration_seconds_bucket[5m])) > 4.0
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "P95 latency above 4s SLO"

      - alert: LowVectorSearchQuality
        expr: >
          histogram_quantile(0.5,
            rate(vector_search_top_score_bucket[10m])) < 0.65
        for: 15m
        labels:
          severity: warning
        annotations:
          summary: "Vector search relevance score degrading"
```

---

## Incident Response for FDEs

When something breaks at a customer site:

```
1. ACKNOWLEDGE  — Confirm investigating. Set expectations.
2. SCOPE        — How many users affected? What's the blast radius?
3. MITIGATE     — Restore service fast: rollback, disable feature, scale up.
4. INVESTIGATE  — Root cause using logs, metrics, traces.
5. FIX          — Apply actual fix.
6. VERIFY       — Confirm metrics return to normal.
7. DOCUMENT     — Blameless post-mortem. Share with customer.
```

---

## What to Learn Next

- [05 — AI Engineering](../05-ai-engineering/README.md) — apply observability to AI-specific metrics
- [03 — DevOps Platform](../03-devops-platform/README.md) — deployment pipeline that feeds observability
- [10 — Enterprise AI](../10-enterprise-ai/README.md) — SLAs and governance at enterprise scale
