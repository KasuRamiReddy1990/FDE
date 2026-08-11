# Project 04 — Customer Support Agent

## Business Problem

A SaaS company's customer support team handles thousands of tickets weekly. Many tickets are repetitive: password resets, billing questions, feature how-tos, and status checks that could be resolved without a human. Support agents spend a disproportionate amount of time on low-complexity tickets, leaving insufficient capacity for complex technical issues where human expertise is genuinely needed.

---

## Current Workflow

```
Customer submits ticket (email / web form / chat)
     ↓
Zendesk assigns to queue
     ↓
Support agent reads ticket (2-5 min)
     ↓
Searches knowledge base manually (3-10 min)
     ↓
Drafts and sends response (5-15 min)
     ↓
If not resolved: escalates to tier 2
     ↓
Customer may wait 24-48 hours for tier 1 response alone
```

---

## Pain Points

- High volume of repetitive, low-complexity tickets drowns the team
- Knowledge base is poorly organized and hard to search
- Inconsistent responses to the same question from different agents
- Long first-response time (FRT) degrades customer satisfaction
- After-hours tickets wait until next business day
- Escalation decisions are inconsistent — some agents escalate too early

---

## Proposed Solution

An agentic AI customer support system that:

1. **Receives** new tickets via Zendesk webhook
2. **Classifies** ticket intent and complexity
3. **Attempts resolution** by searching knowledge base and taking actions (check order status, reset password, apply discount code) for simple/routine cases
4. **Drafts responses** for medium-complexity tickets for agent review
5. **Escalates** complex and sensitive tickets to human agents with context and suggested approach
6. **Learns from feedback** — agent edits and ratings improve response quality over time

---

## Architecture

```mermaid
graph TD
    TICKET[New Ticket\nZendesk / Email] --> WEBHOOK[Webhook Receiver]
    WEBHOOK --> CLASSIFY[Ticket Classifier\nIntent + Complexity]

    CLASSIFY -- Simple / Routine --> AGENT[Support Agent\nReAct Loop]
    CLASSIFY -- Medium --> DRAFTER[Response Drafter\nRAG-based]
    CLASSIFY -- Complex / Sensitive --> ESCALATE[Escalation Handler]

    subgraph Agent Tools
        AGENT --> TOOL1[Search Knowledge Base\nRAG]
        AGENT --> TOOL2[Check Order Status\nOrder DB API]
        AGENT --> TOOL3[Account Lookup\nCRM API]
        AGENT --> TOOL4[Apply Coupon\nBilling API - restricted]
        AGENT --> TOOL5[Reset Password\nAuth API]
    end

    TOOL1 --> AGENT
    TOOL2 --> AGENT
    TOOL3 --> AGENT
    TOOL4 --> AGENT
    TOOL5 --> AGENT

    AGENT --> RESPONSE_READY[Draft Response]
    DRAFTER --> RESPONSE_READY
    RESPONSE_READY --> REVIEW{Auto-send\nor Human Review?}

    REVIEW -- Auto send --> SEND[Post to Zendesk]
    REVIEW -- Human review --> AGENT_UI[Agent Review UI]
    AGENT_UI --> SEND

    ESCALATE --> AGENT_UI

    SEND --> FEEDBACK[(Feedback DB\nAgent ratings + edits)]
    FEEDBACK --> EVAL[Eval Pipeline\nQuality monitoring]

    style TICKET fill:#74c0fc
    style SEND fill:#69db7c
    style ESCALATE fill:#ff6b6b,color:#fff
```

---

## Tech Stack

| Component | Technology | Reason |
|---|---|---|
| Ticket ingestion | Zendesk Webhooks API | Real-time ticket arrival |
| Classifier | GPT-4o-mini + structured output | Fast and cheap for classification |
| Agent framework | LangGraph | Stateful ReAct loop with tool use and error recovery |
| Knowledge base | RAG on help center + internal docs | Source of truth for product answers |
| Vector store | Qdrant | Efficient filtering by product area, ticket type |
| CRM/order tools | REST API wrappers | Read-only access to order system, CRM |
| Auth tool | Internal API (write, restricted) | Password reset — high sensitivity tool |
| Response posting | Zendesk API | Post draft or final response back to ticket |
| Review UI | FastAPI + React | Streamlined agent review experience |
| Database | PostgreSQL | Ticket history, feedback, analytics |
| LLM | GPT-4o for agent reasoning, GPT-4o-mini for classification | Cost-optimize by task |

---

## Agent Design

The support agent follows a strict ReAct loop with guardrails.

```python
from langgraph.graph import StateGraph, END
from typing import TypedDict, Annotated
import operator

class SupportAgentState(TypedDict):
    ticket_id: str
    ticket_content: str
    customer_id: str
    product_area: str
    complexity: str  # simple | medium | complex
    messages: Annotated[list, operator.add]
    tools_used: list[str]
    resolution_confidence: float
    draft_response: str | None
    escalation_reason: str | None
    iteration_count: int

def should_escalate(state: SupportAgentState) -> str:
    """Decide whether to escalate, continue, or finalize."""
    if state["iteration_count"] > 8:
        return "escalate"
    if state["complexity"] == "complex":
        return "escalate"
    if state["resolution_confidence"] > 0.85:
        return "finalize"
    return "continue"
```

### Tool Permission Model

```python
class SupportToolPermissions:
    """Enforce least privilege for support agent tools."""

    # Read-only tools — always permitted
    READ_TOOLS = {
        "search_knowledge_base",
        "get_order_status",
        "lookup_account",
        "get_subscription_info",
    }

    # Write tools — require validation
    WRITE_TOOLS = {
        "apply_credit": {"max_amount": 50.0, "requires_account_match": True},
        "reset_password": {"requires_account_match": True},
        "update_subscription_tier": {"allowed_changes": ["downgrade"]},
    }

    # Never automated — always escalate
    HUMAN_ONLY = {
        "process_refund",
        "account_deletion",
        "legal_requests",
        "fraud_investigation",
    }
```

---

## Escalation Logic

Clear escalation criteria protect customers from bad AI decisions.

```python
ESCALATION_RULES = {
    "always_escalate": [
        "refund request over $100",
        "account deletion request",
        "legal or compliance mention",
        "angry / abusive tone",
        "data breach concern",
        "security incident report",
    ],
    "escalate_with_context": [
        "unresolved after 3 agent attempts",
        "tool call failed twice",
        "confidence below 0.6 after retrieval",
        "customer explicitly requests human",
    ],
    "flag_for_review": [
        "novel issue not in knowledge base",
        "contradictory information in retrieved docs",
        "customer mentions competitor by name",
    ]
}
```

---

## Implementation Steps

### Phase 1: Classification and RAG (Week 1-2)
1. Set up Zendesk webhook receiver
2. Build ticket classifier (intent, complexity, product area)
3. Index help center content and internal support docs into Qdrant
4. Basic RAG response drafting for simple tickets

### Phase 2: Agent with Tools (Week 3-4)
5. Implement LangGraph ReAct agent
6. Build tool wrappers: order status, account lookup (read-only first)
7. Implement escalation logic
8. End-to-end test with historical ticket sample

### Phase 3: Write Tools and Safety (Week 5)
9. Add password reset tool with strict validation
10. Add credit application tool with amount limits
11. Implement full permission model
12. Adversarial testing: attempt to manipulate agent via ticket content

### Phase 4: Review UI and Integration (Week 6-7)
13. Agent review UI for medium complexity tickets
14. Feedback capture (agent ratings, edit tracking)
15. Zendesk integration for response posting

### Phase 5: Analytics and Handoff (Week 8)
16. Quality dashboard: resolution rate, escalation rate, CSAT
17. Evaluation pipeline with RAGAS + ticket-specific metrics
18. Documentation and handoff

---

## Security

- Prompt injection defense: customer ticket content is structurally separated from system instructions
- All tool calls logged with inputs and outputs
- Write tools require account ownership verification before execution
- Agent cannot access tickets from other customers
- Sensitive ticket content (medical, legal, financial) auto-escalated
- PII redacted from evaluation logs and analytics

---

## Observability

| Metric | Description |
|---|---|
| Auto-resolution rate | % of tickets fully resolved without human |
| Escalation rate by category | Which ticket types need humans most |
| Draft acceptance rate | % of AI drafts sent without edit |
| First response time | With and without AI assist |
| CSAT (customer satisfaction) | Survey after resolution |
| Tool call success rate | % of tool calls returning valid results |
| Iteration count distribution | Flag tickets using many loops |

---

## Business Impact

Measure during a 4-week pilot before committing to projections:

- **First response time:** Track FRT for AI-handled vs. human-handled tickets
- **Agent capacity:** Measure how many tickets agents review vs. handle from scratch
- **Resolution rate:** What % of AI-attempted tickets are resolved satisfactorily (no follow-up needed)
- **CSAT:** Customer satisfaction for AI-resolved vs. human-resolved tickets

---

## What to Explore Next

- [Project 02 — Enterprise RAG](../02-enterprise-rag/README.md) — knowledge base that powers this agent
- [08 — Agentic AI](../../roadmap/08-agentic-ai/README.md) — agent patterns and tool use
- [09 — AI Security](../../roadmap/09-ai-security/README.md) — prompt injection via customer input
