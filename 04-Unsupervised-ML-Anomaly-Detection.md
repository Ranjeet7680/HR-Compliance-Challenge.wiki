# 04. Unsupervised ML Anomaly Detection
### Unsupervised Machine Learning • Isolation Forest Algorithms • Approver Velocity Surges • 150 Behavioral Outliers

---

## 🧠 Why Unsupervised Machine Learning?

Written policy rules codify known boundaries (e.g. *“DOA max is AED 10,000”* or *“Sick leave &gt; 2 days requires medical proof”*). However, sophisticated workflow exploits often comply with individual rules on paper while exhibiting anomalous aggregate behavior:
- **Approver Velocity Surges:** A manager rubber-stamping 25 approvals on a Sunday evening in 30 minutes.
- **Fragmented Requisitions:** Submitting four AED 9,500 allowances over 20 days to bypass a single AED 10,000 threshold.
- **Off-Hours High-Value Filings:** Submitting unusual financial claims during weekend nights outside standard operating rhythms.

To catch these emergent patterns, our platform embeds an **Unsupervised Anomaly Detector** powered by scikit-learn's **Isolation Forest** and statistical Z-Score clustering.

---

### Diagram 16: 9-Dimensional Feature Engineering & Isolation Forest Pipeline

```mermaid
flowchart TD
    subgraph InputData["Inbound Transactions"]
        RAW["transactions.csv (10,000 Records)"]
    end

    subgraph FeatureEngineering["Feature Engineering Matrix (9 Dimensions)"]
        F1["f1: amount_clean (Standardized Requisition Sum)"]
        F2["f2: amount_to_salary (Ratio of Amount to Base Salary)"]
        F3["f3: tenure_clean (Employee In-Role Tenure in Months)"]
        F4["f4: duration_clean (Leave Days Requested)"]
        F5["f5: grade_clean (Corporate Grade 1 to 14)"]
        F6["f6: approver_7d_velocity (Rolling 7-Day Approval Count)"]
        F7["f7: beneficiary_30d_velocity (Rolling 30-Day Request Count)"]
        F8["f8: dept_amount_zscore (Normalized to Department Mean & Std)"]
        F9["f9: is_weekend (Binary Flag: Friday/Saturday/Sunday Filing)"]
    end

    subgraph Scaler["StandardScaler Normalization"]
        NORM["StandardScaler()<br/>Zero Mean, Unit Variance"]
    end

    subgraph Model["Isolation Forest Algorithm"]
        IFOREST["IsolationForest(n_estimators=100, contamination=0.015)<br/>Splits Outliers along Random Hyperplanes"]
        SCORE["Compute Decision Function Score<br/>Anomaly Score &lt; 0.0 &rarr; Outlier"]
    end

    subgraph Classification["Behavioral Classification"]
        C1["High-Velocity Approver Clustering"]
        C2["Beneficiary Transaction Burst"]
        C3["Departmental Financial Outlier (>3.0&sigma;)"]
        C4["Off-Hours Weekend High-Value Filing"]
        C5["Multi-variate Correlation Outlier"]
    end

    RAW --> FeatureEngineering
    F1 & F2 & F3 & F4 & F5 & F6 & F7 & F8 & F9 --> Scaler
    Scaler --> Model
    Model --> SCORE
    SCORE --> Classification

    classDef feat fill:#0F172A,stroke:#38BDF8,color:#FFFFFF;
    classDef model fill:#2E0818,stroke:#D71921,color:#FFFFFF,font-weight:bold;
    classDef cls fill:#141C30,stroke:#C5A059,color:#FFFFFF;
    class F1,F2,F3,F4,F5,F6,F7,F8,F9 feat;
    class IFOREST,SCORE model;
    class C1,C2,C3,C4,C5 cls;
```

---

### Diagram 17: Approver Velocity Clustered Approval Detection Logic

```mermaid
flowchart TD
    TXN(["Incoming Approved Transaction"]) --> GRP_APP["Group by approver_id over Rolling 7-Day Window"]
    
    GRP_APP --> COUNT_APP["Calculate approver_7d_velocity Count"]
    
    COUNT_APP --> EVAL_VEL{"Velocity &ge; 12 Approvals in 7 Days?"}
    
    EVAL_VEL -->|No| NORM_VEL["Normal Operational Rhythm (Pass)"]
    
    EVAL_VEL -->|Yes| EVAL_SUM{"Total Sum Approved &ge; AED 150,000?"}
    
    EVAL_SUM -->|Yes| FLAG_SURGE["FLAG: High-Velocity Approver Surge<br/>Indicates Rubber-Stamping or Automated Script Bypass"]
    EVAL_SUM -->|No| MON_SURGE["Informational Queue Monitor (Audit Log)"]

    FLAG_SURGE --> REMEDY["Remediation Action:<br/>Review approver workstation audit log for substantive due diligence"]

    classDef pass fill:#064E3B,stroke:#10B981,color:#FFFFFF;
    classDef flag fill:#7F1D1D,stroke:#EF4444,color:#FFFFFF,font-weight:bold;
    class NORM_VEL pass;
    class FLAG_SURGE flag;
```

---

### Diagram 18: Departmental Z-Score Distribution & Outlier Cutoff Boundaries

```mermaid
xychart-beta
    title "Departmental Allowance Amount Z-Scores (Standard Deviations &sigma;)"
    x-axis ["Peer Median", "+1.0&sigma;", "+1.5&sigma;", "+2.0&sigma;", "+2.5&sigma;", "+3.0&sigma; (Threshold)", "+3.5&sigma; (Outlier)", "+4.2&sigma; (Critical)"]
    y-axis "Transaction Frequency" 0 --> 3000
    bar [2850, 1920, 840, 310, 110, 32, 14, 5]
```
*(Transactions exceeding $+3.0\sigma$ from departmental baseline are flagged for exploratory internal audit review).*

---

### Diagram 19: Anomaly Lifecycle & Investigation Workflow

```mermaid
stateDiagram-v2
    [*] --> AnomalyDetected: Isolation Forest Score &lt; 0.0
    
    state AnomalyDetected {
        [*] --> ClassifyPattern: Cluster by Feature Driver
        ClassifyPattern --> VelocityCluster: Velocity Surge
        ClassifyPattern --> BudgetSpike: Z-Score Outlier
        ClassifyPattern --> OffHours: Weekend Night Filing
    }
    
    AnomalyDetected --> TriagedByAnalyst: Dispatched to Anomaly Studio
    
    state TriagedByAnalyst {
        [*] --> InspectContext: Review Employee & Department Baseline
        InspectContext --> LegitimateOperationalShift: Legitimate Restructure / Surge
        InspectContext --> PotentialControlBypass: Suspected Circumvention
    }

    LegitimateOperationalShift --> RetrainBaseline: Add to Model Inliers
    PotentialControlBypass --> EscalateToAudit: Trigger Substantive Inquiry
    EscalateToAudit --> [*]: Investigation Archived
```

---

## 📈 Breakdown of 150 Isolated Behavioral Anomalies

Running the unsupervised pipeline over `data/transactions.csv` detected **150 statistical and behavioral anomalies**:
1. **Departmental Financial Outliers (76 Cases):** Allocations exceeding $3.0\sigma$ above departmental peer medians.
2. **Beneficiary Transaction Bursts (28 Cases):** Individuals receiving 4+ separate transactions within 30 days.
3. **Off-Hours Weekend Submissions (23 Cases):** Financial submissions $>AED\text{ 20,000}$ filed on Friday or Saturday nights.
4. **Multi-variate Statistical Outliers (23 Cases):** Complex correlation anomalies across grade, tenure, and allowance ratio.
