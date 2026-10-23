# 02. Deterministic Policy Rule Engine
### The 18 Codified Emirates HR Governance Policies • Mathematical Logic, DOA Limits, and Decision Trees

---

## 📜 Policy Architecture Overview

The **Deterministic Rule Engine** enforces 18 codified Emirates Group policies across corporate remuneration, segregation of duties, aviation regulatory compliance, and statutory timing windows.

Every transaction is evaluated with **zero tolerance for ambiguity**, ensuring 100% auditable traceability from raw transaction fields directly to formal HR handbook articles.

---

### Diagram 8: Delegation of Authority (DOA) Financial Approval Hierarchy Decision Tree

```mermaid
flowchart TD
    START(["Inbound Financial Transaction<br/>(amount_aed > 0)"]) --> CHK_GRADE{"Approver Grade Level"}

    CHK_GRADE -->|Grade 01 to 08| G8_CHECK{"amount_aed &le; AED 10,000?"}
    CHK_GRADE -->|Grade 09 to 10| G10_CHECK{"amount_aed &le; AED 25,000?"}
    CHK_GRADE -->|Grade 11 to 12| G12_CHECK{"amount_aed &le; AED 60,000?"}
    CHK_GRADE -->|Grade 13+| EXEC_PASS["Executive Approval Authorized<br/>(Unlimited Ceiling)"]

    G8_CHECK -->|Yes| PASS_G8["DOA Compliant (Pass)"]
    G8_CHECK -->|No| G8_EXCESS{"Excess &ge; 50% or > 25k?"}
    G8_EXCESS -->|Yes| FLAG_CRIT_8["FLAG: POL-DOA-001 (CRITICAL)<br/>Exceeded Limit Significantly"]
    G8_EXCESS -->|No| FLAG_HIGH_8["FLAG: POL-DOA-001 (HIGH)<br/>Exceeded Grade 08 Ceiling"]

    G10_CHECK -->|Yes| PASS_G10["DOA Compliant (Pass)"]
    G10_CHECK -->|No| G10_EXCESS{"Excess &ge; 50% or > 60k?"}
    G10_EXCESS -->|Yes| FLAG_CRIT_10["FLAG: POL-DOA-001 (CRITICAL)<br/>Exceeded VP Limit by >50%"]
    G10_EXCESS -->|No| FLAG_HIGH_10["FLAG: POL-DOA-001 (HIGH)<br/>Exceeded Grade 10 Ceiling"]

    G12_CHECK -->|Yes| PASS_G12["DOA Compliant (Pass)"]
    G12_CHECK -->|No| FLAG_CRIT_12["FLAG: POL-DOA-001 (CRITICAL)<br/>Requires Executive Sign-Off"]

    EXEC_PASS --> PASS_FINAL["Transaction Authorized"]
    PASS_G8 & PASS_G10 & PASS_G12 --> PASS_FINAL

    classDef pass fill:#064E3B,stroke:#10B981,color:#FFFFFF,font-weight:bold;
    classDef flagCrit fill:#7F1D1D,stroke:#EF4444,color:#FFFFFF,font-weight:bold;
    classDef flagHigh fill:#78350F,stroke:#F59E0B,color:#FFFFFF,font-weight:bold;
    class PASS_G8,PASS_G10,PASS_G12,EXEC_PASS,PASS_FINAL pass;
    class FLAG_CRIT_8,FLAG_CRIT_10,FLAG_CRIT_12 flagCrit;
    class FLAG_HIGH_8,FLAG_HIGH_10 flagHigh;
```

---

### Diagram 9: Segregation of Duties (SoD) Anti-Fraud Evaluation & Inversion Check Flow

```mermaid
flowchart TD
    TXN(["Evaluate Inbound Transaction"]) --> SOD1{"Is Beneficiary Self-Approving?<br/>(approver_id == employee_id)"}
    
    SOD1 -->|Yes| BENEFIT_TYPE{"Personal Benefit Transaction?<br/>(Salary, Allowance, Leave)"}
    BENEFIT_TYPE -->|Yes| FLAG_SOD1["FLAG: POL-SOD-001 (CRITICAL)<br/>Self-Approval Prohibition Breached"]
    BENEFIT_TYPE -->|No| SOD2

    SOD1 -->|No| SOD2{"Is Approver Subordinate?<br/>(approver_grade &lt; employee_grade)"}
    SOD2 -->|Yes| FLAG_SOD2["FLAG: POL-SOD-002 (HIGH)<br/>Subordinate Inversion Approval"]
    
    SOD2 -->|No| SOD3{"Is Approver Declared Relative?<br/>(approver_id == declared_relative_id)"}
    SOD3 -->|Yes| FLAG_REL["FLAG: POL-REL-001 (CRITICAL)<br/>Conflict of Interest / Nepotism"]
    
    SOD3 -->|No| SOD_PASS["Segregation of Duties Verified (PASS)"]

    classDef pass fill:#064E3B,stroke:#10B981,color:#FFFFFF;
    classDef flagCrit fill:#7F1D1D,stroke:#EF4444,color:#FFFFFF,font-weight:bold;
    classDef flagHigh fill:#78350F,stroke:#F59E0B,color:#FFFFFF,font-weight:bold;
    class SOD_PASS pass;
    class FLAG_SOD1,FLAG_REL flagCrit;
    class FLAG_SOD2 flagHigh;
```

---

### Diagram 10: Multi-Stage Rule Evaluation State Machine

```mermaid
stateDiagram-v2
    [*] --> IngestionState: Raw Transaction Stream
    
    IngestionState --> SchemaValidation: Check Required Attributes
    SchemaValidation --> Stage1_PreChecks: Integrity & Segregation of Duties
    
    state Stage1_PreChecks {
        [*] --> CheckSelfApproval: POL-SOD-001
        CheckSelfApproval --> CheckSubordinateInversion: POL-SOD-002
        CheckSubordinateInversion --> CheckRelativeConflict: POL-REL-001
    }
    
    Stage1_PreChecks --> Stage2_FinancialDOA: Financial Limits Validation
    
    state Stage2_FinancialDOA {
        [*] --> CheckDOACeiling: POL-DOA-001
        CheckDOACeiling --> CheckHousingCap: POL-ALLOW-002
        CheckHousingCap --> CheckEducationCap: POL-ALLOW-001
        CheckEducationCap --> Check15PercentSalaryCap: POL-SAL-001
        Check15PercentSalaryCap --> CheckRolling30DayDuplicate: POL-DUP-001
    }
    
    Stage2_FinancialDOA --> Stage3_RegulatoryDocs: Statutory Document Verification
    
    state Stage3_RegulatoryDocs {
        [*] --> CheckSickLeaveDHA: POL-DOC-001 (>2 Days)
        CheckSickLeaveDHA --> CheckDependentProof: POL-DOC-002
        CheckDependentProof --> CheckExitHandover: POL-DOC-003
        CheckExitHandover --> CheckGCAAMedical: POL-DOC-004 (Aircrew)
        CheckGCAAMedical --> CheckAirsidePass: POL-SEC-001 (dnata)
    }

    Stage3_RegulatoryDocs --> Stage4_TimingWindows: Timing & Tenure Checks

    state Stage4_TimingWindows {
        [*] --> CheckRetro30Days: POL-TIM-001
        CheckRetro30Days --> Check12MoInRoleTenure: POL-TIM-002
        Check12MoInRoleTenure --> CheckSeparationNotice: POL-TIM-003
        CheckSeparationNotice --> CheckProbationMobility: POL-PROB-001
        CheckProbationMobility --> CheckLeaveOverdraft: POL-LEAVE-001
    }

    Stage4_TimingWindows --> SynthesisState: Consolidate & Rank Findings
    SynthesisState --> [*]: Final finding_format.csv Record
```

---

### Diagram 11: Timing Windows & Retrospective Approval Validation Flow

```mermaid
flowchart TD
    SUB(["Transaction Submitted<br/>submission_date"]) --> RETRO{"Delta Days:<br/>(submission_date - effective_date)"}
    
    RETRO -->|Delta &gt; 30 Days| CHK_WAIVER{"documents_attached has<br/>'SVP_Retrospective_Waiver'?"}
    CHK_WAIVER -->|No| FLAG_RETRO["FLAG: POL-TIM-001 (HIGH)<br/>Unauthorized Backdated Effective Date"]
    CHK_WAIVER -->|Yes| PASS_RETRO["Authorized SVP Waiver Attached (PASS)"]
    
    RETRO -->|Delta &le; 30 Days| PASS_RETRO
    
    PASS_RETRO --> CHK_TYPE{"Transaction Type?"}
    
    CHK_TYPE -->|Transfer| CHK_TENURE{"tenure_months &ge; 12.0 Months?"}
    CHK_TENURE -->|No| CHK_RESTRUCT{"Reason == Corporate Restructure?"}
    CHK_RESTRUCT -->|No| FLAG_TENURE["FLAG: POL-TIM-002 (MEDIUM)<br/>In-Role Service Tenure &lt; 12 Months"]
    CHK_RESTRUCT -->|Yes| PASS_TENURE["Restructure Waiver Valid (PASS)"]
    CHK_TENURE -->|Yes| PASS_TENURE

    CHK_TYPE -->|Exit| CHK_NOTICE{"Notice Days Provided:<br/>(effective_date - submission_date)"}
    CHK_NOTICE -->|Gr 1-6 &lt; 30d OR Gr 7+ &lt; 90d| CHK_BUYOUT{"documents_attached has<br/>'Notice_Period_Waiver'?"}
    CHK_BUYOUT -->|No| FLAG_NOTICE["FLAG: POL-TIM-003 (MEDIUM)<br/>Contractual Notice Period Shortfall"]
    CHK_BUYOUT -->|Yes| PASS_NOTICE["Notice Buyout Validated (PASS)"]

    classDef pass fill:#064E3B,stroke:#10B981,color:#FFFFFF;
    classDef flag fill:#78350F,stroke:#F59E0B,color:#FFFFFF,font-weight:bold;
    class PASS_RETRO,PASS_TENURE,PASS_NOTICE pass;
    class FLAG_RETRO,FLAG_TENURE,FLAG_NOTICE flag;
```

---

## 📊 Summary of Primary Findings on 10,000 Transactions

Running the 18 policy rules on the full dataset flags **2,761 primary exceptions**:
- **Critical Breaches (1,029):** Self-approval violations, GCAA medical omissions, 15%+ salary increment spikes, duplicate claims.
- **High Breaches (1,335):** DOA approval limit breaches, missing dependent proofs, retrospective adjustments $>30$ days.
- **Medium Breaches (334):** Extended sick leave without DHA certificate, lateral transfers under 12 months in-role.
- **Low Breaches (63):** Annual leave overdrafts exceeding the 5-day advance ceiling.
