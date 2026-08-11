# Case Study 03 — E-Commerce: AI-Powered Customer Support at Scale

## Customer Context

A mid-size direct-to-consumer e-commerce brand. Sells across web, mobile app, and marketplace channels. Order volume peaks significantly during holiday seasons. Customer support team of 40-60 agents handling returns, order tracking, product questions, and complaints via email, chat, and phone.

---

## Business Problem

Customer support volume spikes massively during peak seasons (Black Friday, holidays). The company's current model — scaling headcount for peaks — was expensive, slow to ramp, and resulted in inconsistent service quality as new agents learned the product catalog and policies. Off-season, the support team was often underutilized.

Additionally, a significant portion of tickets were repetitive: "Where is my order?", "How do I return this?", "Do you have this in a different size?" These took as much agent time as complex complaints but required far less expertise to handle.

---

## Current State

```
Customer contacts support (email / chat)
     ↓
Ticket created in Zendesk
     ↓
Auto-assigned to available agent
     ↓
Agent reads ticket, looks up order in OMS (5-10 min)
     ↓
Searches knowledge base for relevant policy (3-8 min)
     ↓
Drafts and sends response (5-15 min)
     ↓
If refund / return needed: processes in OMS
```

**Peak season problems:**
- Queue depths reaching 3-4 day backloads
- Significant temp agent hiring, training costs
- High error rate from new agents unfamiliar with policies

---

## Solution

An AI customer support agent with:

1. **Intent classification** — Categorize incoming tickets instantly (order tracking, return request, product question, complaint, other)
2. **Automated resolution** for routine queries — "Where is my order?" resolved fully by AI with real-time OMS lookup, no human needed
3. **RAG-powered FAQ** — Product questions answered from indexed product catalog and support articles
4. **Draft assistance** — For medium-complexity tickets, AI drafts a response for agent review and one-click send
5. **Escalation routing** — Complex cases, complaints, and fraud flags routed to senior agents with context summary
6. **Peak season scaling** — AI handles volume surge without additional headcount

---

## Architecture

```mermaid
graph TD
    TICKET[New Ticket\nEmail / Chat / Web] --> CLASSIFY[Intent Classifier\nGPT-4o-mini]
    CLASSIFY -- Routine\nOrder tracking / FAQ --> AUTO_AGENT[Auto-Resolution Agent]
    CLASSIFY -- Medium\nReturn / Exchange --> DRAFT_AGENT[Draft Agent\nRAG-based]
    CLASSIFY -- Complex\nComplaints / Fraud --> ESCALATE[Senior Agent Queue]

    subgraph Auto-Resolution Tools
        AUTO_AGENT --> OMS[Order Management\nSystem API]
        AUTO_AGENT --> CARRIER[Carrier Tracking\nAPI]
        AUTO_AGENT --> POLICY[Policy RAG\nReturn / Shipping Policies]
    end

    AUTO_AGENT --> SEND[Auto-send Response\nZendesk API]

    DRAFT_AGENT --> CATALOG_RAG[Product Catalog\nRAG]
    DRAFT_AGENT --> POLICY_RAG2[Policy RAG]
    DRAFT_AGENT --> AGENT_UI[Agent Review UI\nOne-click send]
    AGENT_UI --> SEND2[Send Response]

    ESCALATE --> SENIOR_UI[Senior Agent Queue\nWith AI Context Summary]

    SEND --> CSAT[CSAT Survey\n48hr follow-up]
    SEND2 --> CSAT
    CSAT --> ANALYTICS[(Analytics DB)]

    style TICKET fill:#74c0fc
    style SEND fill:#69db7c
    style SEND2 fill:#69db7c
    style ESCALATE fill:#ff9900,color:#fff
```

---

## Key Technical Decisions

### Two-Tier Agent Design
Not all tickets are equal. A tiered approach — fully automated for routine queries, draft-assisted for medium complexity, escalation for complex — optimizes both cost and quality. Attempting full automation for complex complaints would have been a mistake.

### Real-time OMS Integration
"Where is my order?" is the most common ticket type. Integrating directly with the order management system and carrier tracking APIs allowed this to be resolved instantly with accurate data. This was the highest-ROI technical integration of the project.

### Conservative Auto-send Policy
Auto-sending AI responses without any human review was initially discussed. The decision was to auto-send only for order tracking and carrier status queries (where the data comes directly from APIs, not from LLM generation). All other responses go through an agent review step. This proved to be the right call — it maintained customer trust during the early deployment period.

### RAG over Product Catalog
The product catalog changes frequently (new SKUs, updated descriptions, seasonal items). Indexing the catalog into the vector store with scheduled nightly refresh ensured product Q&A was always current without prompting the LLM with the entire catalog.

---

## Results

*(Outcome types described; specific metrics belong to the customer)*

**After full deployment across all support channels:**

- The proportion of tickets fully resolved by AI without human involvement increased significantly, particularly for order tracking queries
- During peak season, the volume spike was handled without proportional headcount increase
- Agent draft acceptance rate (sending AI draft with no/minor edits) was high for FAQ-type responses
- CSAT for AI-resolved tickets was tracked and compared to human-resolved tickets during pilot — used to tune escalation thresholds

**Unexpected outcome:** The agent team reported that their average ticket complexity increased (AI handled simple tickets, leaving complex ones for humans) — which some agents found more engaging and some found more draining. Change management attention was needed.

---

## Lessons Learned

**1. OMS integration is the highest-ROI technical task.**
The single biggest value driver was real-time order status lookup. Everything else was secondary. Always identify the data integration that unlocks the most automation.

**2. CSAT is the ultimate arbiter, not automation rate.**
Initial pressure to maximize automation rate was counterproductive. The right metric was CSAT for AI-handled tickets vs. human-handled tickets. If AI CSAT is equivalent, increase automation. If it drops, investigate and fix before expanding.

**3. The support team needs to feel AI helps them, not replaces them.**
Frame the project as "AI handles the boring repetitive stuff so agents can focus on the interesting complex cases." Involve agents early in feedback sessions. Their input on AI draft quality was invaluable.

**4. Catalog updates require a maintenance plan.**
The nightly re-index worked well for product catalog updates. But the customer needed an internal process to keep source documents current — a content governance problem, not a technology problem.

**5. Test with real peak-season volumes before peak season.**
Load testing with simulated volume is not the same as real traffic during Black Friday. Plan a partial peak test well in advance.

---

## What to Explore Next

- [Project 04 — Customer Support Agent](../../projects/04-customer-support-agent/README.md) — technical implementation of this pattern
- [08 — Agentic AI](../../roadmap/08-agentic-ai/README.md) — agent design with tool use
- [10 — Enterprise AI](../../roadmap/10-enterprise-ai/README.md) — change management and adoption
