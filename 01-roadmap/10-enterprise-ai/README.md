# 10 — Enterprise AI

## What Makes Enterprise AI Different

Building an AI chatbot is not the same as deploying AI in an enterprise. Enterprise environments add:

- **Integration complexity** — AI must connect to ERP, CRM, ITSM, and legacy systems
- **Data governance** — strict rules about what data the AI can access and retain
- **Change management** — thousands of employees need to adopt new workflows
- **Compliance** — GDPR, HIPAA, SOX, FedRAMP, ISO 27001 may all apply
- **SLAs** — enterprise customers expect contractual uptime and quality guarantees
- **Cost at scale** — 10,000 employees using an LLM daily is a material budget item

FDEs who understand enterprise dynamics ship solutions that actually get adopted. FDEs who don't spend months in integration hell or watch their projects die in procurement.

---

## Enterprise System Integration

### Common Enterprise Systems FDEs Integrate With

| System Type | Examples | Integration Method |
|---|---|---|
| CRM | Salesforce, HubSpot, Dynamics 365 | REST API, GraphQL, webhooks |
| ERP | SAP, Oracle, NetSuite | REST API, SOAP, BAPI, RFC |
| ITSM | ServiceNow, Jira Service Desk, Zendesk | REST API, webhooks |
| HRMS | Workday, BambooHR, SAP SuccessFactors | REST API, SCIM |
| Document Management | SharePoint, Confluence, Google Drive | REST API, connectors |
| Data Warehouse | Snowflake, BigQuery, Redshift | JDBC, Python connectors, APIs |
| Communication | Slack, Teams, Email | Webhooks, SDKs |
| Identity | Okta, Azure AD, LDAP | OIDC, SAML, LDAP |

### Salesforce Integration Pattern

```python
from simple_salesforce import Salesforce
from typing import Optional

class SalesforceConnector:
    def __init__(self, username: str, password: str, security_token: str):
        self.sf = Salesforce(
            username=username,
            password=password,
            security_token=security_token
        )

    def get_account(self, account_id: str) -> Optional[dict]:
        try:
            account = self.sf.Account.get(account_id)
            return {
                "id": account["Id"],
                "name": account["Name"],
                "industry": account["Industry"],
                "annual_revenue": account["AnnualRevenue"],
                "employee_count": account["NumberOfEmployees"]
            }
        except Exception as e:
            return None

    def create_case(self, subject: str, description: str, account_id: str) -> str:
        case = self.sf.Case.create({
            "Subject": subject,
            "Description": description,
            "AccountId": account_id,
            "Status": "New",
            "Origin": "AI Assistant"
        })
        return case["id"]

    def search_contacts(self, query: str) -> list[dict]:
        soql = f"""
        SELECT Id, Name, Email, Title, AccountId
        FROM Contact
        WHERE Name LIKE '%{query}%'
        LIMIT 10
        """
        result = self.sf.query(soql)
        return result["records"]
```

---

## Data Governance for AI

Enterprise AI must respect data governance policies. FDEs need to design for this upfront.

### Data Classification Framework

| Classification | Examples | AI Access Rules |
|---|---|---|
| Public | Marketing materials, public docs | Full access |
| Internal | Internal policies, meeting notes | Access with authentication |
| Confidential | Customer data, financial data | Role-based access, audit log |
| Restricted | PII, PHI, trade secrets | Explicit approval required, redact before LLM |

### Row-Level Security Pattern

```python
class SecureDocumentRetriever:
    """Retriever that respects data access controls."""

    def __init__(self, vector_store, access_control_service):
        self.vector_store = vector_store
        self.acl = access_control_service

    def retrieve(
        self,
        query: str,
        user_id: str,
        user_roles: list[str],
        top_k: int = 5
    ) -> list[dict]:
        # Get what this user can access
        allowed_classifications = self.acl.get_allowed_classifications(user_roles)
        allowed_departments = self.acl.get_allowed_departments(user_id)

        # Apply filters in vector search
        results = self.vector_store.search(
            query=query,
            filters={
                "classification": {"$in": allowed_classifications},
                "department": {"$in": allowed_departments}
            },
            top_k=top_k
        )

        # Audit log every retrieval
        self._log_retrieval(user_id, query, [r["id"] for r in results])
        return results

    def _log_retrieval(self, user_id: str, query: str, doc_ids: list[str]):
        import logging
        logging.info(f"DOC_RETRIEVAL user={user_id} query_hash={hash(query)} docs={doc_ids}")
```

---

## AI Adoption Patterns

Enterprise AI adoption typically follows one of these patterns:

### Pattern 1: Embedded Co-pilot
AI is embedded directly into existing workflows (CRM, ITSM, email).
- **Adoption:** High — users don't change workflow
- **Value:** Medium — constrained by existing interface
- **Example:** AI summarizes Salesforce cases automatically

### Pattern 2: New Interface
A new AI-powered interface replaces or supplements existing tools.
- **Adoption:** Medium — requires behavior change
- **Value:** High — purpose-built for AI interactions
- **Example:** Internal AI assistant replacing knowledge base search

### Pattern 3: Autonomous Automation
AI runs processes autonomously with human review at decision points.
- **Adoption:** Requires change management
- **Value:** Highest — eliminates manual work
- **Example:** AI processes invoices, humans approve exceptions

---

## Change Management for AI Deployments

Technical success ≠ business success. FDEs often need to drive change management.

```
1. STAKEHOLDER MAPPING
   Identify: sponsors (want it), users (affected), blockers (threatened)
   Action: Brief sponsors, involve users early, address blockers' concerns

2. PILOT DESIGN
   Choose: 10-20 power users willing to experiment
   Goal: Prove value AND surface real-world problems before broad rollout

3. FEEDBACK LOOPS
   Weekly check-ins during pilot
   Capture: "What's working?", "What's frustrating?", "What would make this 10x better?"

4. ROLLOUT STRATEGY
   Department by department, not all at once
   Provide training, FAQs, internal champions

5. SUCCESS METRICS
   Define before deploying: what does success look like in 30/60/90 days?
   Time saved, error reduction, user satisfaction (NPS), tasks completed
```

---

## ROI Measurement

Every enterprise AI project needs a business case. FDEs should help customers measure ROI.

### ROI Framework

```
ROI = (Value Generated - Total Cost) / Total Cost × 100%

Value Generated:
  + Time savings: (hours saved per week × hourly cost × weeks)
  + Error reduction: (errors prevented × cost per error)
  + Revenue impact: (additional revenue enabled)
  + Risk reduction: (avoided compliance fines, incidents)

Total Cost:
  - Development cost (FDE time)
  - Infrastructure cost (cloud, APIs)
  - Licensing cost (software)
  - Change management cost (training, support)
  - Ongoing maintenance cost
```

Use placeholder ranges rather than invented specifics. Validate with actual pilot measurements before committing to projections.

---

## AI FinOps: Managing LLM Costs at Scale

LLM costs scale with usage. At enterprise scale, unchecked costs become a serious problem.

```python
from dataclasses import dataclass
from datetime import datetime

@dataclass
class TokenUsageRecord:
    timestamp: datetime
    model: str
    department: str
    user_id: str
    prompt_tokens: int
    completion_tokens: int
    estimated_cost_usd: float  # Based on provider pricing at time of use

class LLMCostTracker:
    def __init__(self, db_connection):
        self.db = db_connection
        # Pricing reference — update from provider docs
        self.cost_per_1k = {
            "gpt-4o": {"input": 0.0025, "output": 0.010},
            "gpt-4o-mini": {"input": 0.000150, "output": 0.000600},
            "claude-3-5-sonnet": {"input": 0.003, "output": 0.015},
        }

    def record_usage(self, model: str, department: str, user_id: str,
                     prompt_tokens: int, completion_tokens: int) -> float:
        pricing = self.cost_per_1k.get(model, {"input": 0, "output": 0})
        cost = (
            (prompt_tokens / 1000) * pricing["input"] +
            (completion_tokens / 1000) * pricing["output"]
        )
        record = TokenUsageRecord(
            timestamp=datetime.utcnow(),
            model=model,
            department=department,
            user_id=user_id,
            prompt_tokens=prompt_tokens,
            completion_tokens=completion_tokens,
            estimated_cost_usd=cost
        )
        self.db.insert(record)
        return cost
```

### Cost Optimization Tactics

| Tactic | Impact | Complexity |
|---|---|---|
| Route simple queries to cheaper model | High | Low |
| Cache repeated queries in Redis | High | Low |
| Compress context (summarize history) | Medium | Medium |
| Batch requests where latency allows | Medium | Medium |
| Set per-department spending limits | Risk reduction | Medium |
| Regular usage reviews with stakeholders | Governance | Low |

---

## Model Routing at Scale

```mermaid
graph TD
    QUERY[User Query] --> CLASSIFIER[Query Classifier\nSimple vs Complex]
    CLASSIFIER -- Simple / FAQ --> MINI[gpt-4o-mini\nLow Cost]
    CLASSIFIER -- Complex / Reasoning --> FULL[gpt-4o\nHigher Quality]
    CLASSIFIER -- Cached --> CACHE[(Redis Cache)]
    CACHE --> RESPONSE[Response]
    MINI --> RESPONSE
    FULL --> RESPONSE
```

---

## What to Learn Next

- [11 — System Design](../11-system-design/README.md) — architect scalable enterprise AI systems
- [12 — Business Consulting](../12-business-consulting/README.md) — the business layer above the technical layer
- [Project: Enterprise AI Platform](../../projects/06-enterprise-ai-platform/README.md) — full platform implementation
