# 08. Persona Journeys & Operational Runbooks
### Role-Based Workbenches • Standard Operating Procedures (SOPs) • Triage, Queue Management & Audit Oversight

---

## 👥 Built for Emirates Group Stakeholders

The platform features tailored, role-based interfaces designed for four distinct stakeholder groups:
1. **HR Compliance Analyst:** Reviews flagged exceptions, inspects bilingual plain-language reasoning, reviews cited data evidence, and takes action.
2. **HR Operations Team Lead:** Owns the prioritized operational queue with SLA tracking and workload balancing.
3. **Enterprise Internal Audit Lead:** Monitors systemic hotspots, views 12-month compliance curves, and exports complete audit packs in 1 click.
4. **Employees (Fairness & Trust):** Receives dignified, non-punitive "Fair Notices" and accesses a 1-click dispute/appeal channel with a 3-day resolution SLA.

---

### Diagram 32: HR Compliance Analyst Exception Triage User Journey

```mermaid
flowchart TD
    LOGIN(["Analyst Logs into Workbench<br/>(SSO via Azure AD)"]) --> QUEUE["View Flagged Exceptions Queue<br/>Filter by Severity / Department"]
    
    QUEUE --> SELECT["Select Flagged Item<br/>(e.g. FND-2026-00001)"]
    
    SELECT --> SPLIT_VIEW["Split-Screen Deep Dive Inspection"]
    
    subgraph ReviewContext["Detailed Audit Review"]
        V1["Read Plain Language Explanation (EN / AR)"]
        V2["Inspect Cited Mathematical Evidence Matrix"]
        V3["Review Employee & Approver Hierarchy"]
        V4["Check Attached Documents"]
    end

    SPLIT_VIEW --> V1 & V2 & V3 & V4
    V1 & V2 & V3 & V4 --> DECISION{"Determine Remediation Action"}

    DECISION -->|Legitimate Business Exception| ACT_WAIVER["Execute 'Approve with Waiver'<br/>Attach VP written memo"]
    DECISION -->|Documentation Missing| ACT_RETURN["Execute 'Return to Submitter'<br/>Issue Fair Notice"]
    DECISION -->|Sum Exceeded Ceiling| ACT_REMED["Execute 'Remediate & Close'<br/>Cap sum to Grade threshold"]
    DECISION -->|Deliberate Fraud Suspicion| ACT_AUDIT["Execute 'Escalate to Audit'<br/>Freeze processing"]

    ACT_WAIVER & ACT_RETURN & ACT_REMED & ACT_AUDIT --> NOTES["Enter Mandatory Justification Notes"]
    NOTES --> COMMIT["Commit Decision to Immutable Ledger"]

    classDef analyst fill:#0C1C36,stroke:#38BDF8,color:#FFFFFF,font-weight:bold;
    classDef action fill:#1A2614,stroke:#10B981,color:#FFFFFF;
    class LOGIN,QUEUE,SELECT,SPLIT_VIEW analyst;
    class ACT_WAIVER,ACT_RETURN,ACT_REMED,ACT_AUDIT,COMMIT action;
```

---

### Diagram 33: HR Operations Team Lead Prioritized Queue Management & Escalation Runbook

```mermaid
flowchart TD
    OPS_START(["Ops Lead Morning Queue Review"]) --> LOAD_DASH["Access Operational Queues Dashboard"]
    
    LOAD_DASH --> ASSESS_SLA{"Evaluate SLA Risk Matrix"}

    ASSESS_SLA -->|Critical Severity &gt; 24h| ESC_CRIT["Critical SLA Breach:<br/>Direct Escalation to Department VP"]
    ASSESS_SLA -->|High Severity &gt; 48h| ESC_HIGH["High SLA Warning:<br/>Reassign to Senior Analyst"]
    ASSESS_SLA -->|Standard SLA Normal| WORKLOAD["Workload Balancing Grid"]

    WORKLOAD --> REBALANCE{"Analyst Workload Distribution"}
    REBALANCE -->|Analyst Overloaded| REASSIGN["Reassign 25% of Pending Queue to Peer"]
    REBALANCE -->|Balanced| TRACK_PROGRESS["Monitor Daily Burn-Down Rate"]

    ESC_CRIT & ESC_HIGH & REASSIGN & TRACK_PROGRESS --> PRE_PAYROLL{"Pre-Payroll Cutoff Lock (T-48h)"}
    PRE_PAYROLL -->|Zero Unreviewed Exceptions| CERTIFY["Certify Batch for Payroll Run (PASS)"]
    PRE_PAYROLL -->|Unresolved Critical Exceptions| HOLD["Place Hold on Disputed Transactions Only"]

    classDef ops fill:#1B172E,stroke:#8B5CF6,color:#FFFFFF;
    classDef alert fill:#7F1D1D,stroke:#EF4444,color:#FFFFFF,font-weight:bold;
    class OPS_START,LOAD_DASH,WORKLOAD,CERTIFY ops;
    class ESC_CRIT,HOLD alert;
```

---

### Diagram 34: Enterprise Internal Audit Lead Continuous Assurance & Hotspot Review Runbook

```mermaid
flowchart TD
    AUDIT_START(["Internal Audit Oversight Access"]) --> HOTSPOTS["Open Hotspots & Trends Studio"]
    
    subgraph HotspotAnalytics["Macro Risk Telemetry"]
        H1["Violations by Policy Rule<br/>(DOA, SoD, GCAA Medical)"]
        H2["Departmental Risk Matrix<br/>(Flight Ops vs dnata vs Cargo)"]
        H3["12-Month Monthly Trend Curve"]
        H4["Financial Exposure At-Risk<br/>(AED 14.8M Monitored)"]
    end

    HOTSPOTS --> H1 & H2 & H3 & H4

    H1 & H2 & H3 & H4 --> ASSESS_TREND{"Systemic Hotspot Detected?"}
    
    ASSESS_TREND -->|Yes: Repeat GCAA Lapses in Fleet| AUDIT_DEEP["Initiate Thematic Fleet Deep-Dive"]
    ASSESS_TREND -->|Yes: Off-Cycle Spike in dnata| AUDIT_DNATA["Dispatch Forensic Sampling to Airport Ops"]
    ASSESS_TREND -->|No: Standard Steady-State| EXPORT["Click 'Export Findings CSV'<br/>Generate Verified Audit Package"]

    AUDIT_DEEP & AUDIT_DNATA --> GOV_REPORT["Present Quarterly Governance Report to Executive Board"]
    EXPORT --> ARCHIVE["Archive finding_format.csv in Regulatory Repository"]

    classDef audit fill:#26180C,stroke:#C5A059,color:#FFFFFF,font-weight:bold;
    class AUDIT_START,HOTSPOTS,EXPORT,ARCHIVE,GOV_REPORT audit;
```

---

### Diagram 35: Employee Self-Service Fair Notice & Appeal Resolution Journey

```mermaid
flowchart TD
    FLAG(["Transaction Flagged by System"]) --> FAIR_NOTICE["System Emits Empathetic 'Fair Notice'<br/>(Non-Accusatory Tone in EN &amp; AR)"]
    
    FAIR_NOTICE --> EMP_RECEIVES["Employee Receives Portal Notification:<br/>'Documentation Clarification Required'"]
    
    EMP_RECEIVES --> EMP_ACTION{"Employee Response Option"}

    EMP_ACTION -->|Uploads Missing Document| UPLOAD["Employee Uploads Valid Medical / Ejari Doc"]
    UPLOAD --> VERIFY["Automated OCR / Analyst Verification"]
    VERIFY --> CLEAR["Exception Cleared • Transaction Proceeds"]

    EMP_ACTION -->|Disputes Policy Finding| APPEAL["Click 'Submit 1-Click Appeal'<br/>Enter Extenuating Operational Context"]
    APPEAL --> PANEL["Independent Governance Review Panel<br/>(Strict 3-Day SLA Target)"]
    PANEL --> PANEL_RULING{"Panel Determination"}
    PANEL_RULING -->|Appeal Upheld| WAIVE["Waiver Approved • Payroll Adjustment Authorized"]
    PANEL_RULING -->|Appeal Denied| COUNSEL["Empathetic Policy Counseling Provided"]

    EMP_ACTION -->|Grace Period Expires (5 Days)| AUTO_HOLD["Hold Disputed Requisition Pending Consultation"]

    classDef emp fill:#0F1D2B,stroke:#0284C7,color:#FFFFFF;
    classDef clear fill:#064E3B,stroke:#10B981,color:#FFFFFF,font-weight:bold;
    class FAIR_NOTICE,EMP_RECEIVES,APPEAL,PANEL emp;
    class CLEAR,WAIVE clear;
```

---

## 🛠️ Operational Runbook Summary

| Persona | Core Metric | Runbook Objective | Daily Cadence |
| :--- | :--- | :--- | :--- |
| **HR Compliance Analyst** | Clean Queue Rate | Review cited evidence, evaluate business justification, record notes. | Continuous Daily |
| **HR Operations Lead** | SLA Breach Rate &lt; 1% | Prioritize queues, rebalance analyst workload, sign off waivers. | 09:00 &amp; 16:00 GST |
| **Internal Audit Lead** | Zero Sampling Blind Spots | Monitor heatmaps, inspect tamper-proof hashes, export audit CSV. | Weekly / Monthly |
| **Employee Self-Service** | 3-Day Appeal SLA | Read transparent explanations, upload documents, exercise appeal rights. | As Notified |
