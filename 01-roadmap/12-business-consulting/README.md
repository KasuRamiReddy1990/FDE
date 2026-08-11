# 12 — Business Consulting for FDEs

## Why Consulting Skills Matter for FDEs

FDEs who can only code solve half the problem. The other half is understanding what problem to solve, aligning stakeholders around it, and communicating results to executives who make budget decisions.

Consulting skills are what differentiate an FDE who builds impressive demos from one who drives lasting business change. They're also what makes the difference between a 3-month engagement that gets renewed and one that ends after the PoC.

---

## The FDE Engagement Flow

```
DISCOVERY          →    DEFINITION       →    BUILD           →    DEPLOY          →    MEASURE
────────────────        ────────────────        ────────────────        ────────────────        ────────────────
Workshop with           Problem statement       Build solution          Production deploy        Measure against
stakeholders            Success metrics         with customer           with handoff plan        success metrics
Observe workflows       Prioritized scope       engineers               Training users           ROI report
Map pain points         Architecture            Testing                 Go-live support          Iterate or expand
```

---

## Discovery Workshops

The discovery workshop is where you learn enough to design a real solution. It's the most important thing you do in week one.

### Workshop Agenda (2-3 hours)

```
Opening (15 min)
  - Introductions
  - Purpose: "We're here to understand the problem deeply before proposing anything"
  - Ground rules: no wrong answers, challenge assumptions

Current State (45 min)
  - Walk me through how this process works today (step by step)
  - Where does the data come from?
  - Who does what?
  - Where are the handoffs?

Pain Points (30 min)
  - Where does the process break down?
  - What takes longest?
  - What causes the most errors?
  - What do people complain about most?

Impact Quantification (20 min)
  - How many times per day/week does this happen?
  - How long does each instance take?
  - What's the cost of errors or delays?

Success Definition (20 min)
  - If this was perfect in 6 months, what would you see?
  - What does good look like?
  - How would you measure improvement?

Wrap-up (10 min)
  - Summarize what you heard
  - Agree on next steps
```

### Discovery Questions to Ask

| Category | Questions |
|---|---|
| Process | "Walk me through this step by step." "What happens when X fails?" |
| Data | "Where does this data come from?" "How reliable is it?" "Who owns it?" |
| Volume | "How many [transactions/tickets/documents] per day?" "Peak vs. normal?" |
| People | "Who does this today?" "How long have they been doing it?" |
| Systems | "What tools are involved?" "Are they connected?" |
| Pain | "What's the most frustrating part?" "What would you fix first?" |
| Success | "What does good look like?" "How would you know if it improved?" |

---

## Workflow Analysis

After discovery, map the current state workflow before designing the future state.

### Current State Map Template

```
PROCESS: [Process Name]
OWNER: [Department / Person]
TRIGGER: [What starts this process?]

STEPS:
1. [Step 1]
   Actor: [who]
   Tool: [what system]
   Time: [how long]
   Pain: [what goes wrong]

2. [Step 2]
   ...

OUTPUT: [What is produced?]
DOWNSTREAM: [Who uses this output?]

METRICS TODAY:
  Volume: [X per day/week]
  Cycle time: [X hours/days]
  Error rate: [X%]
  Manual effort: [X hours/week]
```

---

## Stakeholder Mapping

Not all stakeholders are equal. Map them before starting to build.

```
High Influence
     ┌─────────────────────────────────┐
     │                                 │
     │  MANAGE CLOSELY    KEEP ENGAGED │
     │  (high power,      (high power, │
     │   low interest)     high interest)│
     │                                 │
Low  ├─────────────────────────────────┤ High
Interest                              Interest
     │  MONITOR           KEEP INFORMED│
     │  (low power,       (low power,  │
     │   low interest)     high interest)│
     │                                 │
     └─────────────────────────────────┘
Low Influence
```

### Key Stakeholder Types in AI Projects

| Role | Typical Concern | How to Engage |
|---|---|---|
| Executive Sponsor | ROI, strategic fit, risk | Business case, executive summary |
| Department Head | Team impact, efficiency | Process improvement story |
| End Users | Job security, usability | Early involvement, training |
| IT / Security | Data handling, compliance | Technical architecture review |
| Legal / Compliance | Data privacy, liability | Governance documentation |
| Finance | Budget, cost tracking | ROI model, FinOps plan |

---

## Problem Definition

A well-defined problem is half the solution. FDEs who rush past problem definition build the wrong thing.

### Problem Statement Template

```
PROBLEM STATEMENT

Current situation:
[Describe what happens today, factually, without solution bias]

Impact:
[Quantify the pain: time, cost, errors, risk]

Root cause:
[What fundamentally causes this problem?]

Affected parties:
[Who is impacted, and how?]

Success criteria:
[How will we know the problem is solved? Measurable targets.]

Constraints:
[What can't change? Budget, timeline, technology, regulation.]
```

### Example

```
PROBLEM STATEMENT

Current situation:
The accounts payable team manually processes ~300 invoices per week.
Each invoice requires 15-20 minutes of manual data entry into SAP.
Data is extracted from PDFs by reading and typing.

Impact:
~90 hours/week of manual data entry labor.
Average 3-4 week invoice processing backlog.
Error rate of approximately 2-3% requires rework.

Root cause:
No automated extraction from PDF invoices. 
Vendor invoices arrive in varied formats without standards.

Affected parties:
AP team (8 people), Finance reporting, vendor relationships (delayed payments).

Success criteria:
- Reduce manual data entry by 70%+ for structured invoices
- Processing time per invoice < 5 minutes (vs. 15-20 today)
- Error rate < 0.5%
- 95%+ of invoices processed same-day

Constraints:
- Data must stay within EU region (GDPR)
- Must integrate with existing SAP instance
- Budget approved for 3-month pilot
```

---

## Solution Options Framework

Present options, not a single answer. This builds trust and shows analytical rigor.

### Option Evaluation Template

| Criterion | Weight | Option A | Option B | Option C |
|---|---|---|---|---|
| Addresses root cause | 30% | Score 1-5 | Score 1-5 | Score 1-5 |
| Implementation speed | 20% | | | |
| Integration complexity | 20% | | | |
| Cost | 15% | | | |
| Risk | 15% | | | |
| **Weighted Total** | | | | |

Always include at least one "do nothing" option so customers understand the cost of inaction.

---

## ROI Calculation

```
SIMPLE ROI MODEL

COSTS:
  Development: [FDE engagement cost]
  Infrastructure: [Monthly cloud + API costs]
  Licensing: [Software costs if any]
  Change management: [Training, internal project time]
  Ongoing maintenance: [Monthly estimate]
  Total Cost: $XX,XXX over [timeframe]

BENEFITS:
  Labor savings: [Hours saved/week × loaded hourly cost]
  Error reduction: [Errors prevented × cost per error]
  Cycle time improvement: [Days saved × business value per day]
  Risk reduction: [Estimated value of risk mitigated]
  Total Benefit: $XX,XXX over [timeframe]

ROI = (Total Benefit - Total Cost) / Total Cost
Payback period = Total Cost / Monthly Benefit
```

**FDE Note:** Use ranges, not precise numbers, unless you have data to back them up. "Estimated labor savings of $150K–$250K annually" is more credible than "$187,500 annually" without supporting data.

---

## Executive Communication

Executives care about outcomes, not technology. Adjust your communication accordingly.

### The Pyramid Principle

Structure your executive communication from conclusion to supporting detail:

```
1. CONCLUSION (lead with this)
   "The AI invoice processing system reduced manual effort significantly
   and eliminated the processing backlog."

2. KEY SUPPORTING POINTS (3 max)
   "Invoice processing time reduced from X to Y minutes on average."
   "Backlog eliminated within [timeframe] of deployment."
   "Error rate decreased from X% to Y%."

3. DETAIL (available but don't lead with it)
   Architecture, implementation details, technical challenges
```

### One-Page Executive Summary Template

```
PROJECT: [Name]
DATE: [Date]
STATUS: [On Track / At Risk / Blocked]

OBJECTIVE
[One sentence: what problem does this solve?]

PROGRESS
[2-3 bullet points of what was accomplished]

RESULTS TO DATE
[2-3 measurable outcomes, use ranges if exact numbers not yet available]

NEXT STEPS
[3 specific actions with owners and dates]

RISKS / BLOCKERS
[Any items needing executive attention]
```

---

## Common FDE Consulting Mistakes

| Mistake | Why It Happens | Fix |
|---|---|---|
| Building before understanding | Eager to show technical skill | Spend at least 3 days in discovery |
| Overpromising in demos | Demo environment is controlled | Always demo on realistic data |
| Ignoring IT/Security stakeholders | Focus on business users | Involve IT from day one |
| No success metrics defined upfront | Avoided difficult conversation | Define metrics before building |
| Gold-plating the solution | Engineer instinct | Solve the stated problem, then iterate |
| Presenting complexity to executives | Technical fluency | Pyramid principle — lead with outcomes |

---

## What to Learn Next

- [00 — FDE Overview](../00-overview/README.md) — revisit the FDE mindset with consulting in mind
- [Career: FDE Career Path](../../career/01-fde-career-path/README.md) — how consulting skills accelerate your career
- [Case Studies](../../case-studies/) — see these consulting skills applied in real scenarios
