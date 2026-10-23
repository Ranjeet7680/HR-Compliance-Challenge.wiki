# 07. Enterprise Deployment & UAE Sovereignty
### Microsoft Azure UAE North (Dubai) Topology • Oracle Cloud HCM Integration • Disaster Recovery • Database ER Schema

---

## 🇦🇪 UAE Sovereign Cloud Deployment Architecture

To comply with **UAE Federal Decree-Law No. 45 of 2021 on Personal Data Protection (PDPL)** and Emirates Group Information Security Standards, the platform is engineered for zero data egress outside sovereign United Arab Emirates territory.

---

### Diagram 28: Microsoft Azure UAE North Sovereign Cloud Infrastructure Topology

```mermaid
flowchart TD
    subgraph EmiratesOnPrem["Emirates Group Headquarters (EGHQ) / On-Prem"]
        ORACLE["Oracle Cloud HCM Instance"]
        DNATA["dnata Operational Systems"]
        AD["Emirates Azure AD / Okta SSO"]
    end

    subgraph AzureExpressRoute["Encrypted Dedicated Interconnect"]
        ER["Azure ExpressRoute / 10 Gbps IPsec VPN"]
    end

    subgraph AzureUAENorth["Microsoft Azure UAE North (Dubai Data Center)"]
        subgraph PrivateVNet["Emirates Private VNet (10.100.0.0/16) - Air-Gapped"]
            
            subgraph IngressSubnet["Ingress & DMZ Subnet"]
                ALB["Azure Application Gateway / WAF v2<br/>(TLS 1.3 Termination, OWASP Rules)"]
                SFTP_POD["SFTP Ingestion Worker Pod"]
            end

            subgraph ComputeSubnet["Kubernetes (AKS) Processing Subnet"]
                POD1["Compliance Engine Pod 1"]
                POD2["Compliance Engine Pod 2"]
                POD3["Compliance Engine Pod 3"]
                POD4["Bilingual NLG Worker Pod"]
            end

            subgraph DataSubnet["High-Security Storage Subnet"]
                REDIS["Azure Cache for Redis (In-Memory Audit Index)"]
                PG["Azure Database for PostgreSQL Flexible Server<br/>(Customer-Managed Key Encryption)"]
            end

        end
    end

    ORACLE & DNATA --> ER
    ER --> SFTP_POD & ALB
    ALB --> POD1 & POD2 & POD3
    POD1 & POD2 & POD3 --> REDIS & PG
    AD -.-> ALB

    classDef onprem fill:#0F172A,stroke:#C5A059,color:#FFFFFF;
    classDef azure fill:#08162B,stroke:#0078D4,color:#FFFFFF;
    classDef secure fill:#0B231A,stroke:#10B981,color:#FFFFFF,font-weight:bold;
    class ORACLE,DNATA,AD onprem;
    class ALB,POD1,POD2,POD3,POD4 azure;
    class REDIS,PG secure;
```

---

### Diagram 29: Oracle Cloud HCM Integration Protocol (Delta SFTP vs Real-Time Webhooks)

```mermaid
sequenceDiagram
    autonumber
    participant HCM as Oracle Cloud HCM
    participant SFTP as Secure SFTP Staging Volume
    participant WORKER as Ingestion Worker Pod
    participant FASTAPI as FastAPI Compliance Microservice
    participant REDIS as Redis Deduplication Cache

    rect rgb(15, 23, 42)
        Note over HCM,WORKER: Batch Ingestion Mode (Nightly 02:00 GST Pre-Payroll Lock)
        HCM->>SFTP: Upload Delta CSV Batch (Encrypted with GPG Key)
        WORKER->>SFTP: Poll & Pull New Batch
        WORKER->>WORKER: Verify SHA-256 Checksum & Decrypt
        WORKER->>FASTAPI: Stream 10,000 Transactions in Chunks
        FASTAPI->>FASTAPI: Evaluate 100% Rules in Parallel
    end

    rect rgb(11, 28, 45)
        Note over HCM,REDIS: Real-Time Event Mode (Line Manager Pre-Approval Check)
        HCM->>FASTAPI: POST /api/transactions/validate-live (Webhook Payload)
        FASTAPI->>REDIS: Check 30-Day Rolling Duplicate & Velocity
        REDIS-->>FASTAPI: Return History Lookups (<1ms)
        FASTAPI->>FASTAPI: Run Real-Time DOA & SoD Pre-Check (<15ms)
        FASTAPI-->>HCM: Return Pre-Flight Warning Flags Before Submission
    end
```

---

### Diagram 30: Disaster Recovery, Active-Passive Pairing & High Availability

```mermaid
flowchart TD
    subgraph PrimaryRegion["Primary Region: Azure UAE North (Dubai)"]
        K8S_PRI["AKS Cluster (Primary Active)<br/>4x Nodes • Automatic Scaling"]
        PG_PRI["PostgreSQL Primary Database<br/>(Read/Write Node)"]
        REDIS_PRI["Redis Primary Cache"]
    end

    subgraph DRRegion["Disaster Recovery Region: Azure UAE Central (Abu Dhabi)"]
        K8S_DR["AKS Cluster (Secondary Standby)<br/>Warm Standby • Min Replicas"]
        PG_DR["PostgreSQL Read Replica<br/>(Synchronous Streaming Replication)"]
        REDIS_DR["Redis Standby Node"]
    end

    subgraph TrafficManager["Global Traffic Governance"]
        ATM["Azure Traffic Manager / Front Door<br/>Automatic Health Probe Failover"]
    end

    ATM -->|Active Traffic| K8S_PRI
    ATM -.->|Failover Traffic (RTO &lt; 15 min)| K8S_DR
    
    K8S_PRI --> PG_PRI
    PG_PRI == Synchronous Replication (RPO = 0) ==> PG_DR
    REDIS_PRI -. Cross-Region Geo-Replication .-> REDIS_DR

    classDef primary fill:#0A1B2A,stroke:#10B981,color:#FFFFFF,font-weight:bold;
    classDef standby fill:#181A28,stroke:#F59E0B,color:#FFFFFF;
    class K8S_PRI,PG_PRI primary;
    class K8S_DR,PG_DR standby;
```

---

### Diagram 31: Enterprise Database Entity-Relationship (ER) Schema

```mermaid
erDiagram
    EMPLOYEE_MASTER ||--o{ HR_TRANSACTION : "submits / receives"
    EMPLOYEE_MASTER ||--o{ AUDIT_FINDING : "beneficiary of"
    HR_TRANSACTION ||--o{ AUDIT_FINDING : "triggers"
    AUDIT_FINDING ||--o{ HUMAN_DECISION_LOG : "receives"
    AUDIT_FINDING ||--o{ EMPLOYEE_APPEAL : "appealed via"
    POLICY_RULE ||--o{ AUDIT_FINDING : "defines criteria for"

    EMPLOYEE_MASTER {
        string employee_id PK
        string full_name
        int grade
        string department
        string business_unit
        string manager_id FK
        date hire_date
        float base_salary_aed
        int accrued_leave_days
        string declared_relative_id
    }

    HR_TRANSACTION {
        string transaction_id PK
        string employee_id FK
        string transaction_type
        float amount_aed
        int duration_days
        date submission_date
        date effective_date
        string approver_id FK
        int approver_grade
        string documents_attached
        string workflow_status
    }

    AUDIT_FINDING {
        string finding_id PK
        string transaction_id FK
        string employee_id FK
        string rule_id FK
        string rule_name
        string violation_category
        string severity
        string plain_language_explanation
        string plain_language_explanation_ar
        string cited_evidence
        string assigned_owner
        string suggested_corrective_action
        string audit_status
        datetime detection_timestamp
    }

    HUMAN_DECISION_LOG {
        string decision_id PK
        string finding_id FK
        string decision_action
        string justification_notes
        string decided_by
        datetime timestamp
    }

    EMPLOYEE_APPEAL {
        string appeal_id PK
        string finding_id FK
        string employee_id FK
        string appeal_reason
        string context_notes
        string status
        datetime submitted_at
    }

    POLICY_RULE {
        string rule_id PK
        string rule_name
        string category
        string assigned_owner
        string description
    }
```

---

## 🛡️ Enterprise SLA & High-Availability Targets

| Service Level Metric | Guaranteed Target | Realized in Benchmark |
| :--- | :--- | :--- |
| **System Uptime SLA** | 99.95% Availability | High-Availability AKS Pods |
| **Batch Processing Window** | $<10\text{ minutes}$ for 50,000 Txns | $2.3\text{ seconds}$ for 10,000 Txns |
| **Recovery Point Objective (RPO)** | 0 seconds (Zero committed data loss) | Synchronous Azure PG Replication |
| **Recovery Time Objective (RTO)** | $<15\text{ minutes}$ regional failover | Automated Health Probes |
| **Data Encryption Standards** | In-transit: TLS 1.3 • At-rest: AES-256 | FIPS 140-2 Level 3 CMK |
