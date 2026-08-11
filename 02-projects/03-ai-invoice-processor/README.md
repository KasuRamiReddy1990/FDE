# Project 03 — AI Invoice Processor

## Business Problem

A manufacturing company's accounts payable team processes hundreds of supplier invoices weekly. Invoices arrive as PDF attachments in email, via vendor portals, and occasionally as paper scans. Each invoice must be validated, data-entered into SAP, approved, and paid. The manual process is slow, error-prone, and creates a significant payment backlog.

---

## Current Workflow

```
Invoice arrives (PDF email / portal / scan)
     ↓
AP team member downloads and opens PDF
     ↓
Manually reads and types data into SAP (15-20 min per invoice)
     - Invoice number, date, due date
     - Vendor name, address, tax ID
     - Line items, quantities, unit prices
     - Tax amounts, totals
     ↓
Validates totals manually (calculator/spreadsheet)
     ↓
Routes to approver (email)
     ↓
Approver reviews and approves (1-3 day SLA)
     ↓
Payment scheduled in SAP
```

---

## Pain Points

- 15-20 minutes per invoice for data entry — highly repetitive
- Human error in transcription (wrong amounts, swapped digits)
- Processing backlog causes late payment penalties and strained vendor relationships
- Approver bottleneck — emails get missed or delayed
- No real-time visibility into invoice status
- Difficult to detect duplicate invoices or overpayments
- Auditing requires manual document retrieval

---

## Proposed Solution

An AI-powered invoice processing pipeline that:

1. **Ingests** invoices from email, vendor portal, and scan (via API or file upload)
2. **Extracts** structured data using LLM vision + structured output
3. **Validates** extracted data (totals match, required fields present, duplicate check)
4. **Matches** invoices to purchase orders in SAP
5. **Routes** to appropriate approver based on amount and category
6. **Integrates** with SAP to create invoice records automatically
7. **Tracks** status throughout the approval workflow
8. **Provides** AP team a review interface for exceptions and overrides

---

## Architecture

```mermaid
graph TD
    subgraph Ingestion
        EMAIL[Email Attachment] --> INTAKE[Intake Service]
        PORTAL[Vendor Portal API] --> INTAKE
        SCAN[Scanned PDF] --> INTAKE
    end

    INTAKE --> QUEUE[(Processing Queue\nSQS)]
    QUEUE --> EXTRACTOR[Extraction Service\nGPT-4o Vision]

    subgraph Extraction
        EXTRACTOR --> VALIDATE[Validation Engine\nTotals, Required Fields]
        VALIDATE --> DEDUP[Duplicate Detector\nVector Similarity]
        DEDUP --> MATCHER[PO Matcher\nSAP Integration]
    end

    MATCHER --> EXCEPTION{Exception?}
    EXCEPTION -- Yes --> REVIEW_QUEUE[(Exception Queue)]
    EXCEPTION -- No --> APPROVAL[Approval Workflow\nEmail / Slack]

    REVIEW_QUEUE --> AP_UI[AP Review Dashboard]
    AP_UI --> APPROVAL
    APPROVAL --> SAP[SAP Integration\nCreate Invoice Record]
    SAP --> PAYMENT[Payment Scheduling]

    EXTRACTOR --> AUDIT_LOG[(Audit Log\nPostgreSQL)]
    APPROVAL --> AUDIT_LOG

    style INTAKE fill:#74c0fc
    style SAP fill:#ff9900,color:#fff
    style PAYMENT fill:#69db7c
```

---

## Tech Stack

| Component | Technology | Reason |
|---|---|---|
| PDF extraction | GPT-4o Vision API | Handles varied invoice formats and layouts reliably |
| Structured output | Pydantic + OpenAI structured response | Type-safe, validated extraction |
| Queue | AWS SQS | Reliable async processing, handles spikes |
| Duplicate detection | pgvector similarity + exact hash | Catches both exact and near-duplicate invoices |
| PO matching | SAP BAPI / REST API | Direct integration with customer SAP instance |
| Approval workflow | Custom + email / Microsoft Approvals | Simple, low adoption friction |
| AP Review UI | FastAPI + React | Exception handling and override interface |
| Database | PostgreSQL (RDS) | Invoice records, status tracking, audit logs |
| Storage | AWS S3 | Original PDF storage for audit trail |
| Infrastructure | AWS ECS Fargate + Terraform | Customer's AWS account |

---

## Data Model

```python
from pydantic import BaseModel, Field
from datetime import date
from decimal import Decimal
from enum import Enum

class InvoiceStatus(str, Enum):
    RECEIVED = "received"
    EXTRACTING = "extracting"
    VALIDATING = "validating"
    PENDING_APPROVAL = "pending_approval"
    APPROVED = "approved"
    REJECTED = "rejected"
    POSTED_TO_SAP = "posted_to_sap"
    EXCEPTION = "exception"

class LineItem(BaseModel):
    description: str
    quantity: Decimal
    unit_price: Decimal
    amount: Decimal
    tax_code: str | None = None

class ExtractedInvoice(BaseModel):
    invoice_number: str
    invoice_date: date
    due_date: date | None
    vendor_name: str
    vendor_address: str | None
    vendor_tax_id: str | None
    purchase_order_number: str | None
    line_items: list[LineItem]
    subtotal: Decimal
    tax_amount: Decimal
    total_amount: Decimal
    currency: str = "USD"
    extraction_confidence: float = Field(ge=0, le=1)
    extraction_notes: str | None = None
```

---

## Extraction Service

```python
from openai import OpenAI
import base64

client = OpenAI()

def extract_invoice_data(pdf_path: str) -> ExtractedInvoice:
    """Extract structured data from invoice PDF using GPT-4o Vision."""

    # Convert PDF page to image (first page typically has invoice data)
    image_b64 = pdf_to_base64_image(pdf_path)

    system_prompt = """You are an invoice data extraction system.
Extract all invoice fields accurately. 
If a field is not present, use null.
Calculate and verify that line items sum to subtotal, 
and subtotal + tax = total_amount.
Set extraction_confidence based on clarity of the document."""

    response = client.beta.chat.completions.parse(
        model="gpt-4o",
        messages=[
            {"role": "system", "content": system_prompt},
            {"role": "user", "content": [
                {"type": "text", "text": "Extract all invoice data from this document:"},
                {"type": "image_url", "image_url": {"url": f"data:image/jpeg;base64,{image_b64}"}}
            ]}
        ],
        response_format=ExtractedInvoice,
    )
    return response.choices[0].message.parsed
```

---

## Validation Engine

```python
from decimal import Decimal, ROUND_HALF_UP

class InvoiceValidator:
    TOLERANCE = Decimal("0.02")  # 2 cent rounding tolerance

    def validate(self, invoice: ExtractedInvoice) -> list[str]:
        errors = []

        # Check line items sum to subtotal
        calculated_subtotal = sum(item.amount for item in invoice.line_items)
        if abs(calculated_subtotal - invoice.subtotal) > self.TOLERANCE:
            errors.append(
                f"Line items sum ({calculated_subtotal}) != subtotal ({invoice.subtotal})"
            )

        # Check subtotal + tax = total
        calculated_total = invoice.subtotal + invoice.tax_amount
        if abs(calculated_total - invoice.total_amount) > self.TOLERANCE:
            errors.append(
                f"Subtotal + tax ({calculated_total}) != total ({invoice.total_amount})"
            )

        # Required fields
        if not invoice.invoice_number:
            errors.append("Missing invoice number")
        if not invoice.vendor_name:
            errors.append("Missing vendor name")
        if invoice.extraction_confidence < 0.75:
            errors.append(f"Low extraction confidence: {invoice.extraction_confidence}")

        return errors
```

---

## Implementation Steps

### Phase 1: Extraction Pipeline (Week 1-2)
1. Set up S3 bucket for invoice storage
2. Build email ingestion (Microsoft Graph API attachment polling)
3. Implement GPT-4o Vision extraction with Pydantic models
4. Build validation engine
5. Store extracted data in PostgreSQL

### Phase 2: Duplicate Detection and PO Matching (Week 3)
6. Implement exact duplicate detection (hash of invoice number + vendor + amount)
7. Build PO matching via SAP API
8. Flag exceptions for human review

### Phase 3: Approval Workflow (Week 4-5)
9. Build approval routing logic (by amount threshold and GL code)
10. Email-based approval workflow with secure approval links
11. Rejection handling with comments

### Phase 4: SAP Integration (Week 5-6)
12. Integrate with SAP to create invoice records on approval
13. Map extracted fields to SAP invoice fields
14. Handle SAP posting errors gracefully

### Phase 5: UI and Analytics (Week 7-8)
15. Exception review dashboard for AP team
16. Invoice status tracking view
17. Analytics: processing volume, exception rate, average processing time
18. Testing, handoff documentation

---

## Security

- Original PDFs stored in S3 with server-side encryption (AES-256)
- PII and financial data stays within customer's AWS VPC
- Zero-retention data processing agreement with OpenAI
- SAP integration uses service account with minimum required permissions
- Approval links are time-limited and single-use tokens
- Full audit trail: who approved what, when, with what data
- Bank account changes require dual approval — not AI-automated

---

## Observability

| Metric | Description |
|---|---|
| Extraction confidence scores | Track model confidence distribution over time |
| Validation pass rate | % of invoices passing validation without errors |
| Exception rate | % requiring human review |
| Processing time (ingest to SAP) | End-to-end latency |
| Duplicate detection rate | Flag anomalies |
| Approval SLA compliance | % approved within target window |

---

## Business Impact

Baseline and measure during pilot (validate, don't invent):

- **Data entry time per invoice:** Measure before and after
- **Processing backlog:** Track queue depth week over week
- **Error rate:** Compare transcription errors vs. AI extraction errors
- **Exception handling time:** Measure time AP team spends on exceptions vs. total data entry today

---

## What to Explore Next

- [Project 01 — AI Email Automation](../01-ai-email-automation/README.md) — email ingestion patterns used here
- [10 — Enterprise AI](../../roadmap/10-enterprise-ai/README.md) — SAP and ERP integration patterns
- [09 — AI Security](../../roadmap/09-ai-security/README.md) — financial data handling requirements
