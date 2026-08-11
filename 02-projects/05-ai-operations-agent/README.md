# Project 05 — AI Operations Agent

## Business Problem

A fintech company's operations team monitors cloud infrastructure, application health, and business metrics across a complex microservices environment. Incident response involves multiple manual steps: checking dashboards, correlating logs, querying databases, and notifying the right teams. On-call engineers are frequently woken for incidents that could be triaged — and sometimes resolved — autonomously.

---

## Current Workflow

```
Alert fires (PagerDuty / CloudWatch)
     ↓
On-call engineer paged (often at night)
     ↓
Engineer logs into AWS console and Grafana (5-10 min)
     ↓
Checks relevant dashboards manually
     ↓
Searches CloudWatch logs (10-20 min if logs are noisy)
     ↓
Correlates with recent deployments (check deployment history manually)
     ↓
Diagnoses root cause (10-30 min)
     ↓
Takes remediation action (scaling, restart, rollback, escalate)
     ↓
Posts incident update in Slack
     ↓
Writes post-mortem (1-2 days later, often incomplete)
```

---

## Pain Points

- On-call burden is high — many pages are for low-severity, repetitive issues
- Incident investigation takes too long — multiple tools, manual correlation
- Post-mortems are inconsistently written or skipped entirely
- Knowledge is siloed — new on-call engineers repeat the same investigation steps
- No automated correlation between alerts and recent deployments
- Runbooks exist as documents but are not actionable in the moment

---

## Proposed Solution

An AI Operations Agent that:

1. **Listens** to alert webhooks from PagerDuty, CloudWatch, and Grafana
2. **Investigates** automatically: checks metrics, fetches logs, queries databases
3. **Correlates** the incident with recent deployments, config changes, and similar past incidents
4. **Diagnoses** the probable root cause with confidence level
5. **Takes automated remediation** for known patterns (restart unhealthy pod, scale up, flush cache) within pre-approved guardrails
6. **Posts structured incident updates** in Slack with investigation summary
7. **Generates post-mortem drafts** automatically after resolution
8. **Escalates** to human with full context when unable to resolve

---

## Architecture

```mermaid
graph TD
    ALERT[Alert\nPagerDuty / CloudWatch / Grafana] --> INTAKE[Alert Intake Service]
    INTAKE --> AGENT[AI Ops Agent\nLangGraph ReAct]

    subgraph Investigation Tools
        AGENT --> M1[fetch_metrics\nPrometheus / CloudWatch]
        AGENT --> M2[search_logs\nCloudWatch Insights / OpenSearch]
        AGENT --> M3[check_deployments\nGitHub / ArgoCD API]
        AGENT --> M4[query_db\nRead-only DB queries]
        AGENT --> M5[search_runbooks\nRAG on runbook docs]
        AGENT --> M6[get_similar_incidents\nHistorical incident DB]
    end

    subgraph Remediation Tools - Pre-approved only
        AGENT --> R1[restart_pod\nKubernetes API]
        AGENT --> R2[scale_deployment\nKubernetes API - limits apply]
        AGENT --> R3[flush_cache\nRedis API]
        AGENT --> R4[toggle_feature_flag\nLaunchDarkly API]
    end

    AGENT --> DIAGNOSIS[Root Cause Diagnosis\nWith Confidence Score]
    DIAGNOSIS --> DECISION{Confidence >\nThreshold?}

    DECISION -- High confidence + known pattern --> REMEDIATE[Auto Remediate]
    DECISION -- Needs human --> ESCALATE[Escalate with Context]

    REMEDIATE --> VERIFY[Verify Metrics Normalized]
    VERIFY --> POSTMORTEM[Auto-draft Post-mortem]
    ESCALATE --> SLACK[Slack Incident Update]
    POSTMORTEM --> SLACK

    SLACK --> INCIDENT_DB[(Incident History DB)]

    style ALERT fill:#ff6b6b,color:#fff
    style REMEDIATE fill:#ff9900,color:#fff
    style SLACK fill:#69db7c
```

---

## Tech Stack

| Component | Technology | Reason |
|---|---|---|
| Agent framework | LangGraph | Stateful investigation loop, branching remediation |
| LLM | GPT-4o | Complex reasoning across multi-source evidence |
| Alert ingestion | Webhook receiver (FastAPI) | Receive alerts from PagerDuty, CloudWatch, Grafana |
| Metrics | Prometheus API / CloudWatch SDK | Fetch metric data for analysis |
| Log search | CloudWatch Logs Insights | Natural language to query translation |
| Deployment history | GitHub API / ArgoCD API | Correlate incidents with recent changes |
| Runbook RAG | Qdrant + GPT-4o | Search operational runbooks |
| Kubernetes API | kubectl / k8s Python client | Approved remediation actions |
| Incident history | PostgreSQL + pgvector | Store and search past incidents by similarity |
| Notifications | Slack API | Incident updates, escalations |
| Post-mortem | GPT-4o | Auto-draft from investigation log |

---

## Agent Tool Examples

```python
from kubernetes import client as k8s_client
import boto3

class OpsToolkit:
    def __init__(self, k8s_config, aws_region: str, max_replicas: int = 10):
        self.k8s = k8s_client.AppsV1Api()
        self.cw_logs = boto3.client("logs", region_name=aws_region)
        self.max_replicas = max_replicas

    def fetch_metrics(self, metric_name: str, period_minutes: int = 30) -> dict:
        """Fetch CloudWatch metrics for a service."""
        # Returns metric data points for the specified period
        ...

    def search_logs(self, log_group: str, query: str, minutes: int = 30) -> list[dict]:
        """Run CloudWatch Logs Insights query."""
        query_string = self._translate_to_cw_insights(query)
        # Execute and return matching log entries
        ...

    def restart_pod(self, namespace: str, deployment: str) -> dict:
        """Restart all pods in a deployment by deleting them."""
        # Guard: only allowed namespaces
        allowed = ["production", "staging"]
        if namespace not in allowed:
            raise PermissionError(f"Namespace {namespace} not in allowed list")
        # Delete pods — Kubernetes recreates them
        ...
        return {"action": "restart_pods", "deployment": deployment, "status": "initiated"}

    def scale_deployment(self, namespace: str, deployment: str, replicas: int) -> dict:
        """Scale a deployment, capped at max_replicas."""
        if replicas > self.max_replicas:
            raise ValueError(f"Requested replicas {replicas} exceeds max {self.max_replicas}")
        body = {"spec": {"replicas": replicas}}
        self.k8s.patch_namespaced_deployment_scale(deployment, namespace, body)
        return {"action": "scale", "deployment": deployment, "replicas": replicas}
```

---

## Safety and Guardrails

The agent must have strict guardrails. Automated ops actions in production carry real risk.

```python
REMEDIATION_GUARDRAILS = {
    "allowed_namespaces": ["production", "staging"],
    "max_scale_replicas": 10,
    "require_human_approval": [
        "database_modifications",
        "network_policy_changes",
        "secret_rotation",
        "cross_region_failover",
    ],
    "never_automated": [
        "delete_persistent_volume",
        "terminate_database_instance",
        "disable_authentication",
        "bulk_delete_records",
    ],
    "auto_remediation_requires": {
        "min_confidence": 0.85,
        "known_pattern": True,  # Must match a known incident pattern
        "low_blast_radius": True,  # Action affects < 5% of traffic
    }
}
```

---

## Post-Mortem Generation

```python
def generate_postmortem(incident_log: list[dict]) -> str:
    """Auto-draft a blameless post-mortem from the agent's investigation log."""

    investigation_summary = format_investigation_log(incident_log)

    prompt = f"""Generate a blameless post-mortem for this incident.

Investigation log:
{investigation_summary}

Include these sections:
## Summary
## Timeline
## Root Cause
## Contributing Factors
## Impact
## Resolution
## Action Items (3-5 specific, assignable items)

Be specific and factual. Use the investigation log evidence.
Focus on system and process improvements, not individual blame."""

    return llm.generate(prompt)
```

---

## Implementation Steps

### Phase 1: Alert Ingestion and Investigation (Week 1-2)
1. Build webhook receiver for PagerDuty/CloudWatch alerts
2. Implement metrics fetching tools (CloudWatch, Prometheus)
3. Implement log search tool (CloudWatch Logs Insights)
4. Basic LangGraph agent with investigation tools only
5. Test with historical incident data

### Phase 2: Correlation and Runbook RAG (Week 3-4)
6. Build deployment history correlation (GitHub API)
7. Index operational runbooks into Qdrant
8. Build incident similarity search (pgvector)
9. Improve agent diagnosis quality with correlation context

### Phase 3: Remediation with Guardrails (Week 5-6)
10. Implement Kubernetes restart and scale tools
11. Implement full guardrail framework
12. Require human approval for first N remediation actions (observe and validate)
13. Gradually enable auto-remediation for proven patterns

### Phase 4: Slack and Post-Mortem (Week 7)
14. Slack integration for incident updates
15. Post-mortem auto-generation
16. Incident history database

### Phase 5: Analytics and Handoff (Week 8)
17. Analytics: MTTR, auto-resolution rate, false positive rate
18. Runbook coverage analysis (which incidents lack runbooks?)
19. On-call team training
20. Handoff documentation

---

## Security

- Agent has read-only access by default; write tools require explicit configuration
- All tool calls logged with inputs, outputs, and agent reasoning
- Kubernetes API access limited to approved namespaces and resource types
- Humans receive all remediation decisions for review during first 30 days
- Alert webhook endpoints authenticated with signatures
- Secrets and API tokens in AWS Secrets Manager

---

## Observability

| Metric | Description |
|---|---|
| Alert-to-diagnosis time | Time from alert receipt to root cause determination |
| Auto-resolution rate | % of incidents resolved without human action |
| False positive rate | % of auto-remediations that didn't resolve the issue |
| Post-mortem completion rate | % of incidents with completed post-mortem (vs. before) |
| MTTR (Mean Time to Recover) | Track trend before and after deployment |
| On-call page reduction | Number of engineer pages per week |

---

## Business Impact

Measure during a 4-week production pilot (track, don't project):

- **MTTR:** Mean time to recovery for incidents investigated by the agent
- **On-call burden:** Pages per week before and after
- **Post-mortem quality:** Completeness rating by engineering team
- **Knowledge capture:** Runbooks improved or created based on agent insights

---

## What to Explore Next

- [08 — Agentic AI](../../roadmap/08-agentic-ai/README.md) — agent architecture and tool use
- [04 — SRE & Observability](../../roadmap/04-sre-observability/README.md) — the observability layer the agent uses
- [Project 06 — Enterprise AI Platform](../06-enterprise-ai-platform/README.md) — platform to host this agent
