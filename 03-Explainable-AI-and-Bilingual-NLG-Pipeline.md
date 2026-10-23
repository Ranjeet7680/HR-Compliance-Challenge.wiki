# 03. Explainable AI & Bilingual NLG Pipeline
### Plain Language Explanation Generation, Mathematical Evidence Binding, and Intelligent Operational Routing

---

## 🎯 Explainability Architecture

In legacy audit tools, compliance breaches are expressed as opaque system codes (e.g., `ERR_VAL_DOA_892`), causing confusion among HR business partners and line managers.

Our **Explainable AI Pipeline** guarantees that every flagged finding is:
1. **Factually Grounded:** Explanations are deterministically mapped to verified data fields, preventing LLM hallucinations.
2. **Conversational & Actionable:** Formatted in plain English and professional Arabic (`العربية`) with native Right-to-Left (RTL) support.
3. **Mathematically Proven:** Accompanied by exact cited evidence comparing authorized limits to actual transaction sums.

---

### Diagram 12: Violation Telemetry to Bilingual Explanation Generation Sequence

```mermaid
sequenceDiagram
    autonumber
    participant DET as Rule Detection Engine
    participant BIND as Evidence Binding Unit
    participant NLG_EN as English Template Synthesizer
    participant NLG_AR as Arabic Legal Localization Unit
    participant SEV as Severity Matrix Calculator
    participant ROUTE as Operational Dispatch Router
    participant OUT as finding_format.csv Record

    DET->>BIND: Emit Violation Vector (Rule ID, Offending Fields, Values)
    
    BIND->>BIND: Compare Offending Value vs Policy Limit
    BIND->>BIND: Format Exact Cited Evidence Key-Value String
    
    par English Synthesis
        BIND->>NLG_EN: Deliver Field Mappings & Delta Values
        NLG_EN->>NLG_EN: Assemble Conversational Plain English Narrative
        NLG_EN->>NLG_EN: Append Rule Handbook Citation
    and Arabic Localization
        BIND->>NLG_AR: Deliver Field Mappings & Delta Values
        NLG_AR->>NLG_AR: Compose Formal Arabic Translation (العربية)
        NLG_AR->>NLG_AR: Ensure UAE PDPL Legal Phrasing
    end

    DET->>SEV: Assess Financial Exposure & Governance Risk
    SEV->>SEV: Assign Tier (CRITICAL / HIGH / MEDIUM / LOW)
    
    SEV->>ROUTE: Pass Severity, Category & Business Unit
    ROUTE->>ROUTE: Lookup Accountable Operational Lead Queue
    ROUTE->>ROUTE: Attach Step-by-Step Corrective Action
    
    NLG_EN & NLG_AR & SEV & ROUTE ->> OUT: Assemble Final Finding Object
```

---

### Diagram 13: Mathematical Evidence Binding & Delta Extraction Mechanism

```mermaid
flowchart LR
    subgraph RawFields["Raw Transaction Fields"]
        AMT["amount_aed = AED 18,500.00"]
        APPG["approver_grade = 8 (Manager)"]
        DATE["submission_date = 2026-04-12"]
    end

    subgraph PolicyReference["Codified Policy Baseline"]
        CAP["POL-DOA-001 Section 4.2<br/>Grade 08 Ceiling = AED 10,000.00"]
        AUTH["Executive Approval Required for > 60k"]
    end

    subgraph Comparator["Mathematical Delta Extractor"]
        DIFF["Calculate Excess:<br/>AED 18,500 - AED 10,000 = +AED 8,500"]
        PCT["Calculate Breach Magnitude:<br/>(8,500 / 10,000) * 100 = +85.0%"]
    end

    subgraph FormattedEvidence["Canonical cited_evidence String"]
        EVID["amount=AED 18500.00; approver_grade=8;<br/>grade_limit=AED 10000.00; excess=AED 8500.00"]
    end

    AMT & APPG --> Comparator
    CAP --> Comparator
    Comparator --> DIFF & PCT
    DIFF & PCT --> FormattedEvidence

    classDef input fill:#0F172A,stroke:#38BDF8,color:#FFFFFF;
    classDef calc fill:#1E293B,stroke:#F59E0B,color:#FFFFFF;
    classDef out fill:#091410,stroke:#10B981,color:#FFFFFF,font-weight:bold;
    class AMT,APPG input;
    class DIFF,PCT calc;
    class EVID out;
```

---

### Diagram 14: Severity Matrix Determination Statechart

```mermaid
stateDiagram-v2
    [*] --> EvaluateRiskDimension: Inbound Exception Flag
    
    state EvaluateRiskDimension {
        [*] --> FinancialExposure: Assess Sum at Risk
        FinancialExposure --> StatutoryViolation: Assess GCAA / UAE Law
        StatutoryViolation --> SegregationBypass: Assess Fraud Intent
    }
    
    EvaluateRiskDimension --> CriticalTier: Excess &ge; 50% OR Flight Medical Missing OR Self-Approval OR Dup Claim
    EvaluateRiskDimension --> HighTier: Standard DOA Exceedance OR Missing Attested Docs OR Retro &gt; 30d
    EvaluateRiskDimension --> MediumTier: Sick Leave &gt; 2d No DHA OR Service Tenure &lt; 12mo OR Notice Shortfall
    EvaluateRiskDimension --> LowTier: Annual Leave Overdraft &le; 5 Days

    state CriticalTier {
        [*] --> CRITICAL_STATUS: Immediate Workflow Freeze
        CRITICAL_STATUS --> EscalateToAuditOrSVP: Priority SLA (24h)
    }

    state HighTier {
        [*] --> HIGH_STATUS: Route to Department Head
        HIGH_STATUS --> ReviewWithin48h: Priority SLA (48h)
    }

    state MediumTier {
        [*] --> MEDIUM_STATUS: Route to Shared Services Desk
        MEDIUM_STATUS --> RequestEmployeeDocumentation: Standard SLA (5 Days)
    }

    state LowTier {
        [*] --> LOW_STATUS: Informational Audit Entry
        LOW_STATUS --> LineManagerNotification: Standard Review
    }
```

---

### Diagram 15: Intelligent Queue Dispatcher & Workload Balancing Routing Tree

```mermaid
flowchart TD
    FINDING(["Synthesized Finding Object"]) --> CAT_SPLIT{"Violation Category"}

    CAT_SPLIT -->|DOA Limits or Remuneration| Q_COMP["Queue: HR Operations<br/>Compensation & Benefits Lead"]
    CAT_SPLIT -->|Segregation of Duties or Conflict| Q_FRAUD["Queue: Enterprise Internal Audit<br/>Fraud Risk & HR Governance"]
    CAT_SPLIT -->|Medical or Dependent Docs| Q_SHARED["Queue: HR Shared Services<br/>Employee Services Desk"]
    CAT_SPLIT -->|Aviation GCAA Clearance| Q_CREW["Queue: Aviation Crew HR<br/>Regulatory Aviation Lead"]
    CAT_SPLIT -->|Tenure Mobility or Lateral Transfers| Q_TALENT["Queue: Talent Acquisition<br/>Mobility & Succession Lead"]
    CAT_SPLIT -->|Exit Notice or Handover Handshakes| Q_OFFBOARD["Queue: Talent Operations<br/>Offboarding Specialist"]
    CAT_SPLIT -->|Airside Security Passes| Q_SEC["Queue: Aviation Security<br/>dnata Compliance Manager"]

    Q_COMP & Q_FRAUD & Q_SHARED & Q_CREW & Q_TALENT & Q_OFFBOARD & Q_SEC --> ROUTE_ACTION["Attach Step-by-Step Corrective Remedy<br/>&amp; Dispatch Notification via Workbench"]

    classDef queue fill:#0C1A30,stroke:#38BDF8,color:#FFFFFF,font-weight:bold;
    class Q_COMP,Q_FRAUD,Q_SHARED,Q_CREW,Q_TALENT,Q_OFFBOARD,Q_SEC queue;
```

---

## 🌐 Sample Bilingual Output Pair

### English Output Card
> **Plain Language Explanation:**  
> *"Transaction of AED 18,500.00 for ad-hoc retention bonus was approved by a Grade 08 Manager whose maximum single transaction approval threshold is AED 10,000.00. This violates corporate financial delegation limits."*  
> **Cited Evidence:** `amount=AED 18500.00; approver_grade=8; max_threshold=AED 10000.00; excess=AED 8500.00`  
> **Suggested Corrective Action:** *"Route to Grade 10 VP for secondary counter-approval or reduce amount to Grade 08 ceiling."*

### Arabic Output Card (`العربية`)
> **التفسير باللغة العربية:**  
> *"معاملة مالية بقيمة 18,500 درهم تم اعتمادها من قبل مفوض بالدرجة 08، متجاوزة سقف الصلاحية المالية للدرجة (10,000 درهم) بمقدار 8,500 درهم."*  
> **الأدلة الرقمية:** `amount=AED 18500.00; approver_grade=8; max_threshold=AED 10000.00; excess=AED 8500.00`  
> **الإجراء التصحيحي المقترح:** *"تصعيد المعاملة إلى نائب رئيس الدائرة (الدرجة 10+) أو لجنة المكافآت للمصادقة الاستثنائية، أو تعديل المبلغ لسقف الدرجة."*
