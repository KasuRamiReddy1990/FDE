# Case Study 04 — Logistics: AI-Powered Operations Intelligence

## Customer Context

A regional third-party logistics (3PL) provider managing warehouse operations, last-mile delivery, and freight forwarding for multiple retail and manufacturing clients. Operations span multiple warehouse facilities and a fleet of delivery vehicles. Uses a legacy Warehouse Management System (WMS) and Transportation Management System (TMS) that are functional but lack modern analytics and AI capabilities.

---

## Business Problem

Operations managers are drowning in data but starved for insight. The WMS and TMS generate extensive logs and reports, but extracting actionable intelligence requires manual analysis by experienced operations staff. Critical problems:

- **Shipment delay prediction:** Delays are detected reactively, after they happen. By then, it's too late to prevent downstream impact.
- **Exception management:** Warehouse exceptions (damaged goods, mispicks, short shipments) require manual investigation across multiple systems.
- **Carrier performance:** Evaluating carrier performance requires manual data extraction and spreadsheet analysis, done monthly — not real-time.
- **Capacity planning:** Demand spikes and shortfalls are often identified too late to adjust staffing and equipment allocation.

---

## Current State

```
Operations data generated continuously:
  - WMS: picks, scans, exceptions, inventory
  - TMS: shipments, tracking, carrier events
  - Fleet: GPS, delivery confirmations, exceptions

Daily operations manager routine:
  ↓
Log into WMS and TMS separately (different UI)
  ↓
Pull status reports manually (30-60 min morning)
  ↓
Identify exceptions and investigate each one manually
  ↓
Reply to client status inquiries manually (scattered throughout day)
  ↓
End-of-day: update tracking spreadsheet for key clients
  ↓
Monthly: pull carrier performance data, analyze in Excel
```

---

## Solution

An AI operations intelligence layer on top of the existing WMS and TMS:

1. **Unified data pipeline** — Real-time ingestion from WMS and TMS APIs into a central analytics store
2. **Delay prediction** — ML model predicts shipment delays 12-24 hours in advance based on carrier, route, time, and historical patterns
3. **Exception intelligence** — AI classifies and prioritizes warehouse exceptions, suggests probable root cause
4. **Natural language query** — Operations managers ask questions in plain English: "Which shipments for Client X are at risk today?"
5. **Proactive alerts** — AI alerts before delays materialize, not after
6. **Carrier scorecards** — Automated weekly carrier performance reports

---

## Architecture

```mermaid
graph TD
    subgraph Data Sources
        WMS[WMS\nWarehouse Management] --> INGESTION[Data Ingestion Layer\nEvent streaming]
        TMS[TMS\nTransportation Mgmt] --> INGESTION
        FLEET[Fleet GPS\nTracking events] --> INGESTION
    end

    INGESTION --> DWH[(Analytics Warehouse\nPostgreSQL / Redshift)]

    subgraph AI Layer
        DWH --> PREDICT[Delay Prediction\nML Model]
        DWH --> CLASSIFY[Exception Classifier\nLLM]
        DWH --> NL_QUERY[NL Query Engine\nText-to-SQL + LLM]
        PREDICT --> ALERTS[Proactive Alert Engine]
    end

    subgraph Outputs
        ALERTS --> SLACK_ALERT[Slack Alerts\nOperations team]
        ALERTS --> EMAIL_CLIENT[Client Email\nAutomatic updates]
        NL_QUERY --> OPS_DASHBOARD[Operations Dashboard\nChat + Visual]
        DWH --> CARRIER_REPORT[Carrier Scorecard\nAutomated weekly]
    end

    style WMS fill:#74c0fc
    style TMS fill:#74c0fc
    style OPS_DASHBOARD fill:#69db7c
    style SLACK_ALERT fill:#ff9900,color:#fff
```

---

## Key Technical Decisions

### Text-to-SQL for Natural Language Operations Queries

Operations managers are not data analysts. They need to ask questions in plain English. The solution used an LLM to convert natural language queries into SQL against the analytics warehouse.

```python
from openai import OpenAI

SCHEMA_CONTEXT = """
Tables available:
- shipments (id, client_id, carrier_id, origin, destination, scheduled_delivery, actual_delivery, status)
- tracking_events (shipment_id, event_type, timestamp, location, notes)
- warehouse_exceptions (id, warehouse_id, exception_type, shipment_id, created_at, resolved_at)
- carriers (id, name, on_time_rate_30d, claim_rate_30d)
- clients (id, name, tier, account_manager)
"""

def natural_language_to_sql(question: str) -> str:
    client = OpenAI()
    response = client.chat.completions.create(
        model="gpt-4o",
        messages=[
            {"role": "system", "content": f"""Convert the operations question to SQL.
Schema:
{SCHEMA_CONTEXT}

Rules:
- Only SELECT queries allowed
- Always add LIMIT 1000
- Use CTEs for complex queries
- Return only the SQL query, no explanation"""},
            {"role": "user", "content": question}
        ],
        temperature=0
    )
    return response.choices[0].message.content
```

### Delay Prediction as ML, Not LLM

Shipment delay prediction is a structured prediction problem with historical numerical data — a good fit for a gradient boosting model (XGBoost), not an LLM. The LLM is used for classification, explanation, and query answering. Prediction models are used for numerical forecasting. Don't over-apply LLMs.

### Legacy System Integration

The WMS and TMS were older systems with limited APIs. Integration required:
- Building a change-data-capture layer that polled database views (the WMS vendor exposed read-only database views)
- Working with the TMS vendor's SOAP API (yes, SOAP)
- Building normalizers to standardize event formats across systems

This integration work took longer than expected and was the critical path of the project.

---

## Results

*(Outcome types described; specific numbers not published)*

**Operational changes observed during pilot:**

- Operations managers reported significantly less time spent on morning manual reporting
- Proactive delay alerts allowed the team to notify clients before they noticed delays — improved client relationship sentiment
- Exception investigation time reduced through AI-generated root cause suggestions
- Carrier scorecard generation automated (was previously a monthly manual task)

**Challenges:**

- Delay prediction model accuracy was lower than expected for certain carrier/route combinations with sparse historical data — required data stratification and model tuning
- Some operations managers initially didn't trust the natural language query results and verified with manual pulls. This was healthy and gradually reduced as confidence built.

---

## Lessons Learned

**1. Legacy integration is the hardest and most critical part.**
The AI capabilities were straightforward to build once the data was flowing. Getting clean, reliable data from the WMS and TMS took the most engineering effort. Budget significant time for legacy integration.

**2. Use the right model for the right task.**
Text-to-SQL: LLM. Delay prediction: ML (XGBoost). Exception classification: LLM. Don't use LLMs for structured prediction tasks where ML models are more appropriate and more reliable.

**3. Operations teams trust tools that explain their reasoning.**
"This shipment is at risk" is less trusted than "This shipment is at risk because Carrier X has a 35% on-time rate on this route in the last 30 days, and weather delays are forecast for the delivery zone tomorrow." Explainability matters more in operations than in consumer products.

**4. Start with the highest-frequency pain, not the most exciting feature.**
The delay prediction model was exciting. The morning reporting automation (just aggregating data from two systems) was boring. But the morning report time savings were more immediately impactful and built trust faster.

**5. Client communication is a hidden benefit.**
Proactive client communication — AI alerting clients before they call asking for status — was an unexpected differentiator. The customer used it as a sales point with prospective clients.

---

## What to Explore Next

- [10 — Enterprise AI](../../roadmap/10-enterprise-ai/README.md) — legacy system integration patterns
- [11 — System Design](../../roadmap/11-system-design/README.md) — data pipeline architecture
- [12 — Business Consulting](../../roadmap/12-business-consulting/README.md) — stakeholder alignment in operational environments
