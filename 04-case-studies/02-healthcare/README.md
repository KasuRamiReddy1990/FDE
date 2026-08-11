# Case Study 02 — Healthcare: Clinical Documentation Assistant

## Customer Context

A regional hospital network with multiple facilities. Clinical staff includes physicians, nurses, and allied health professionals. Significant administrative burden due to documentation requirements — clinical notes, discharge summaries, referral letters, and care plan documentation. Staff report that documentation takes hours daily, reducing time available for direct patient care.

---

## Business Problem

Clinicians are required to document patient encounters in the Electronic Health Record (EHR). These notes are important for care continuity, billing, and compliance. However, writing detailed clinical notes takes significant time — time that comes at the cost of direct patient care or personal rest for clinical staff.

The hospital had seen increasing rates of clinical staff burnout. Exit interviews frequently cited documentation burden as a major contributor.

---

## Current State

```
Patient encounter (consultation, procedure, rounds)
     ↓
Clinician makes mental notes during encounter
     ↓
After encounter: logs into EHR system
     ↓
Types clinical note from memory (15-40 min per encounter)
     ↓
Types discharge summary if applicable (30-60 min)
     ↓
Types referral letters to specialists (15-30 min each)
     ↓
Signs off on documentation
     ↓
Moves to next patient
```

Busy clinicians may fall behind on documentation, creating compliance risk and billing delays.

---

## Solution

An AI clinical documentation assistant that:

1. **Transcribes** clinical encounters from audio (with patient and clinician consent)
2. **Structures** transcription into draft clinical note sections (chief complaint, history, examination, assessment, plan)
3. **Pulls context** from the EHR: prior notes, medication list, active diagnoses
4. **Generates drafts** of clinical notes and discharge summaries for clinician review
5. **Clinician edits and signs** — all AI-generated content clearly labeled; clinician review and sign-off is mandatory
6. **Integrates** final signed note back into the EHR

**Non-negotiable design constraints:**
- Patient audio is processed ephemerally — not stored after transcription
- All AI-generated text is labeled as AI-assisted until clinician signs
- PHI (Protected Health Information) never leaves the hospital's infrastructure
- HIPAA compliance verified by legal and compliance teams before go-live

---

## Architecture

```mermaid
graph TD
    AUDIO[Encounter Audio\nConsent required] --> TRANSCRIBE[Transcription Service\nWhisper - On-premises]
    EHR_CTX[EHR Context\nPrior notes, meds] --> NOTE_GEN[Note Generator\nLLM - Private cloud]
    TRANSCRIBE --> NOTE_GEN
    NOTE_GEN --> DRAFT[Draft Note\nLabeled AI-generated]
    DRAFT --> CLINICIAN_UI[Clinician Review UI\nEHR integrated]
    CLINICIAN_UI --> EDIT[Clinician Edits]
    EDIT --> SIGN[Clinician Signs Note]
    SIGN --> EHR_WRITE[Write to EHR\nFinal signed note]
    SIGN --> AUDIT_LOG[(Audit Log\nHIPAA compliant)]

    AUDIO -->|Deleted after transcription| TRASH[Ephemeral - Not Stored]

    style AUDIO fill:#ff6b6b,color:#fff
    style CLINICIAN_UI fill:#ff9900,color:#fff
    style SIGN fill:#69db7c
```

---

## Key Technical Decisions

### On-Premises Everything
HIPAA requirements and the hospital's information security policy required all PHI to remain on hospital-controlled infrastructure. The solution used on-premises GPU servers running both the transcription model (Whisper large-v3) and the note generation LLM (a Llama-based model fine-tuned on de-identified clinical text).

### Audio Ephemerality
Audio is the most sensitive input. Transcription happens in a sandboxed service, and audio is deleted immediately after transcription. Only the text transcript is passed downstream. Even the transcript is ephemeral after note generation is complete — only the generated note and the clinician's edits are retained.

### EHR Integration
The hospital used Epic. Integration required working through Epic's API (SMART on FHIR standard). This added complexity — FHIR data models are verbose and require mapping to the LLM's expected context format.

### Specialty-Specific Prompts
Note structure varies significantly by specialty. A cardiologist's note looks different from a psychiatric note. The system required specialty-specific prompts for each department — discovered during discovery workshops with clinical department heads.

---

## Results

*(Outcome types described; specific metrics not published)*

**During a 60-day pilot with a single department:**

- Clinicians reported spending less time on documentation after encounters
- Documentation completeness improved (fewer missing fields, fewer addendum notes needed)
- Staff reported that the quality of draft notes was good enough to edit rather than rewrite from scratch in most cases
- Several clinicians initially skeptical became advocates after seeing the drafts

**Challenges encountered:**

- Accuracy for highly specialized terminology (rare procedures, specific drug names) required additional prompt tuning
- Some clinicians initially over-trusted the drafts without adequate review — required training reinforcement
- EHR integration with Epic's API required more time than estimated

---

## Lessons Learned

**1. Clinician trust is earned slowly.**
The first reaction from many clinicians was skepticism: "Will it be accurate enough?" and "Is this safe?" Pilot with willing early adopters. Let word-of-mouth spread within the clinical community. Don't mandate adoption before trust is established.

**2. Compliance and legal must be engaged from week one.**
HIPAA analysis, Business Associate Agreements, and security review took longer than expected. Start this process immediately — it runs in parallel with technical development.

**3. Specialty variation is significant.**
Treating "clinical notes" as a monolithic problem misses the diversity of documentation across specialties. Spend discovery time with representatives from each target department.

**4. "AI-assisted" labeling is non-negotiable, not a nice-to-have.**
Medical liability requires clear documentation of what was human-authored vs. AI-generated. Build this into the data model, not as an afterthought.

**5. The business problem is burnout, not documentation speed.**
Framing the solution as "reducing burnout" resonated far more with clinical leadership than "faster notes." Understand the underlying human problem.

---

## What to Explore Next

- [09 — AI Security](../../roadmap/09-ai-security/README.md) — PHI handling and HIPAA-relevant security patterns
- [10 — Enterprise AI](../../roadmap/10-enterprise-ai/README.md) — enterprise integration and compliance
- [12 — Business Consulting](../../roadmap/12-business-consulting/README.md) — stakeholder mapping in complex organizations
