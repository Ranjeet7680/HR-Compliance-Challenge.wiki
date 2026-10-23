# 01. System Architecture & Data Pipeline
### Enterprise Multi-Tier Data Ingestion, High-Throughput Batch Processing, and Microservice Architecture

---

## 🏗️ Architecture Overview

The **Emirates Continuous HR Compliance Intelligence Platform** is built upon a resilient, high-throughput microservice architecture designed to handle large-scale monthly transaction cycles without operational latency.

### Core Architectural Metrics
- **Batch Evaluation Throughput:** 10,000 transactions verified in **under 2.5 seconds** ($>4,000\text{ transactions/second}$).
- **Single-Event Webhook Latency:** $<15\text{ milliseconds}$ for pre-approval line validation.
- **Data Footprint:** 2,000 active employee master profiles cached in-memory with instantaneous hash lookups.
- **Sovereign Residency:** 100% hosted within **Microsoft Azure UAE North (Dubai)** with zero external data egress.

---

### Diagram 4: Multi-Tier Data Ingestion & Transformation Pipeline

```mermaid
flowchart TD
    subgraph Tier1["1. Enterprise Source Layer"]
        O1["Oracle Cloud HCM<br/>(Core HR & Payroll)"]
        D1["dnata Airside ERP<br/>(Ground Handling & Cargo)"]
        F1["Flight Crew Roster Planning<br/>(Captains & First Officers)"]
        E1["Employee Master Records<br/>(2,000 Employees, Grades 1-14)"]
    end

    subgraph Tier2["2. Secure Transport & Staging"]
        SFTP["Encrypted Mutual TLS 1.3 SFTP"]
        WH["Real-Time Webhook Gateway<br/>(REST HMAC-SHA256)"]
        STG["Encrypted Staging Volume<br/>(Azure Blob CMK)"]
    end

    subgraph Tier3["3. Ingestion & Normalization Worker"]
        VAL["Schema & Format Validator"]
        NORM["Bilingual Data Normalizer<br/>(Field Names, Dates, Currencies)"]
        CACHE["In-Memory Redis Audit Cache<br/>(Rolling 30-Day History)"]
    end

    subgraph Tier4["4. Parallel Execution Engine"]
        CHUNK["Data Partitioner<br/>(1,000 Txn Worker Chunks)"]
        W1["Worker 1: Rules & ML"]
        W2["Worker 2: Rules & ML"]
        W3["Worker 3: Rules & ML"]
        W4["Worker 4: Rules & ML"]
    end

    subgraph Tier5["5. Exception Synthesis & Ledger"]
        AGG["Finding Aggregator & De-duplicator"]
        EXPLAIN["Plain Language Explainer (EN/AR)"]
        DB["PostgreSQL Immutable Audit Store"]
    end

    O1 & D1 & F1 --> SFTP & WH
    E1 --> STG
    SFTP & WH & STG --> VAL
    VAL --> NORM
    NORM --> CACHE
    NORM --> CHUNK
    CHUNK --> W1 & W2 & W3 & W4
    W1 & W2 & W3 & W4 --> AGG
    AGG --> EXPLAIN
    EXPLAIN --> DB

    classDef source fill:#0F172A,stroke:#C5A059,color:#F8FAFC;
    classDef worker fill:#1E293B,stroke:#D71921,color:#F8FAFC,font-weight:bold;
    classDef storage fill:#0B132B,stroke:#38BDF8,color:#F8FAFC;
    class O1,D1,F1,E1 source;
    class W1,W2,W3,W4 worker;
    class DB,CACHE storage;
```

---

### Diagram 5: Transaction Ingestion to Exception Queue Execution Sequence

```mermaid
sequenceDiagram
    autonumber
    participant HCM as Oracle Cloud HCM / dnata
    participant GW as Ingestion Gateway
    participant ENG as Compliance Dual-Engine
    participant ML as Isolation Forest Detector
    participant NLG as Bilingual Explainability Engine
    participant HITL as Human-in-the-Loop Workbench
    participant AUD as Immutable Audit Ledger

    HCM->>GW: Dispatch Daily Batch (10,000 Transactions CSV)
    GW->>GW: Validate Schema, Header Hashes & Checksums
    GW->>ENG: Stream Normalized Ingestion Stream
    
    par Deterministic Evaluation
        ENG->>ENG: Evaluate against 18 Codified Rules
        ENG-->>NLG: Yield Codified Violations (DOA, SoD, Medical, Retro)
    and Unsupervised Anomaly Scoring
        ENG->>ML: Extract 9-D Feature Vectors
        ML->>ML: Compute Isolation Forest & Z-Scores
        ML-->>NLG: Yield 150 Behavioral Anomalies (Surges, Off-Hours)
    end

    NLG->>NLG: Bind Mathematical Cited Evidence
    NLG->>NLG: Generate Plain English & Arabic Explanations
    NLG->>NLG: Compute Risk-Weighted Severity (Critical, High, Med, Low)
    NLG->>HITL: Route to Persona Queues (Comp & Ben, Fraud, Payroll)
    
    HITL->>HITL: Authorized Analyst Reviews Evidence & Notes Rationale
    HITL->>AUD: Commit Action (Approve with Waiver / Return to Submitter)
    AUD-->>HCM: Emit Workflow Status Callback (Zero Auto-Mutation)
```

---

### Diagram 6: High-Throughput Batch Processing Subsystem

```mermaid
flowchart LR
    subgraph Inbound["10,000 Transaction Raw File"]
        RAW["transactions.csv<br/>(10,000 Rows, 12 Months)"]
    end

    subgraph Splitter["Parallel Splitter & Worker Pool"]
        C1["Chunk 1<br/>Rows 1-2500"]
        C2["Chunk 2<br/>Rows 2501-5000"]
        C3["Chunk 3<br/>Rows 5001-7500"]
        C4["Chunk 4<br/>Rows 7501-10000"]
    end

    subgraph PreCached["Shared In-Memory Context (RAM)"]
        EMP["Employee Master Map<br/>(2,000 Lookups in O(1))"]
        HIST["30-Day Rolling History<br/>(Duplicate Claim Tracker)"]
    end

    subgraph WorkerEngines["Rule Engine Instances"]
        E1["Worker Engine 1"]
        E2["Worker Engine 2"]
        E3["Worker Engine 3"]
        E4["Worker Engine 4"]
    end

    subgraph MergedOutput["Consolidated Findings"]
        OUT["2,761 Primary Exceptions<br/>(finding_format.csv)"]
    end

    RAW --> C1 & C2 & C3 & C4
    C1 --> E1
    C2 --> E2
    C3 --> E3
    C4 --> E4
    EMP & HIST -.-> E1 & E2 & E3 & E4
    E1 & E2 & E3 & E4 --> OUT

    classDef chunk fill:#0F172A,stroke:#38BDF8,color:#FFFFFF;
    classDef engine fill:#2A0A10,stroke:#D71921,color:#FFFFFF,font-weight:bold;
    class C1,C2,C3,C4 chunk;
    class E1,E2,E3,E4 engine;
```

---

### Diagram 7: Core Software Architecture & Microservice Class Model

```mermaid
classDiagram
    class ComplianceRuleEngine {
        +DataFrame employees_df
        +dict emp_map
        +evaluate_batch(transactions_df) DataFrame
        -_create_finding(...) dict
    }

    class HRAnomalyDetector {
        +float contamination
        +IsolationForest model
        +StandardScaler scaler
        +detect_anomalies(transactions_df) DataFrame
    }

    class NLPRuleParser {
        +dict type_synonyms
        +dict dept_synonyms
        +parse_rule(text, severity, owner) dict
        +test_rule(parsed_rule, df_transactions) DataFrame
    }

    class EmployeeFairnessManager {
        +DataFrame findings_df
        +DataFrame employees_df
        +generate_fair_notice(finding, employee) dict
        +compute_fairness_analytics(df_txns, df_findings) dict
    }

    class AuditFinding {
        +string finding_id
        +string transaction_id
        +string employee_id
        +string rule_id
        +string rule_name
        +string severity
        +string plain_language_explanation
        +string plain_language_explanation_ar
        +string cited_evidence
        +string assigned_owner
        +string suggested_corrective_action
        +string audit_status
        +datetime detection_timestamp
    }

    ComplianceRuleEngine ..> AuditFinding : Generates
    ComplianceRuleEngine --> EmployeeFairnessManager : Feeds Findings
    ComplianceRuleEngine --> NLPRuleParser : Dynamic Rules Registry
    HRAnomalyDetector ..> AuditFinding : Emits Anomaly Flags
```

---

## ⚡ Technical Highlights

1. **Sub-3-Second Ingestion:** Parallel chunking across standard multicore processors executes all 18 rules across 10,000 records in 2.3 seconds.
2. **Zero In-Memory Bottlenecks:** Master employee records are indexed by `employee_id` in Python dictionaries, allowing $O(1)$ lookups during delegation of authority (DOA) and relative checks.
3. **Graceful Failover:** In the event of a worker pod failure, the stateless ingestion architecture automatically retries uncommitted chunks with zero data loss.
