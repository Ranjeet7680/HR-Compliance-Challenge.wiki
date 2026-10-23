# 05. No-Code NLP Rule Studio
### Natural Language Policy Authoring • AST Compiler • Real-Time Batch Simulation • Hot Dynamic Deployment

---

## ✍️ Democratizing Compliance Rule Authoring

HR compliance policies change rapidly: corporate travel rules shift, housing allowance caps adjust for inflation, and emergency health guidelines are issued. Traditionally, updating compliance rules required:
1. Writing a formal functional specification.
2. Handing it to IT software engineering.
3. Writing unit tests, compiling code, and waiting for sprint releases.

The **No-Code NLP Rule Studio** enables HR compliance analysts to type new rules in **plain English**. The engine tokenizes the sentence, compiles it into an executable Python Abstract Syntax Tree (AST), validates it against 10,000 historical transactions in under 300 milliseconds, and deploys it dynamically into the active engine with a single click.

---

### Diagram 20: Natural Language Parsing, Tokenization, and NER Extraction Flow

```mermaid
flowchart TD
    INPUT(["Human Plain-English Prompt:<br/>'Flag any housing allowance exceeding 12000 AED for Grade 6 or below'"]) --> PREPROC["Text Preprocessor & Normalizer<br/>(Lowercasing, Punctuation Stripping)"]

    PREPROC --> NER_STAGE["Named Entity Recognition (NER) Tokenizer"]

    subgraph TokenExtractors["Entity Extraction Modules"]
        T1["Transaction Type Matcher:<br/>'housing allowance' &rarr; 'Housing Allowance'"]
        T2["Department Matcher:<br/>'flight ops' &rarr; 'Flight Operations'"]
        T3["Threshold & Operator Extractor:<br/>'exceeding 12000' &rarr; (> 12000.0)"]
        T4["Grade Hierarchy Extractor:<br/>'grade 6 or below' &rarr; (&le; 6)"]
        T5["Duration Extractor:<br/>'exceeding 3 days' &rarr; (> 3)"]
        T6["Missing Document Extractor:<br/>'without certificate' &rarr; (!= doc)"]
    end

    NER_STAGE --> T1 & T2 & T3 & T4 & T5 & T6

    T1 & T2 & T3 & T4 & T5 & T6 --> VALIDATE{"Semantic Consistency Check"}
    VALIDATE -->|Inconsistent| ERR["Prompt Syntax Error<br/>(Request Clarification)"]
    VALIDATE -->|Consistent| JSON_SPEC["Compiled Intermediate Representation (IR)<br/>Schema-Mapped Filter Parameters"]

    classDef proc fill:#0F172A,stroke:#38BDF8,color:#FFFFFF;
    classDef extract fill:#1E293B,stroke:#C5A059,color:#FFFFFF;
    classDef valid fill:#064E3B,stroke:#10B981,color:#FFFFFF,font-weight:bold;
    class PREPROC,NER_STAGE proc;
    class T1,T2,T3,T4,T5,T6 extract;
    class JSON_SPEC valid;
```

---

### Diagram 21: Abstract Syntax Tree (AST) Generation & Lambda Compilation Architecture

```mermaid
flowchart TD
    IR["Intermediate Representation (IR)"] --> COMPILER["AST Compiler Engine"]

    subgraph ASTNodes["Constructed Abstract Syntax Tree"]
        ROOT["BoolOp (And)"]
        N1["Compare: txn.transaction_type == 'Housing Allowance'"]
        N2["Compare: float(txn.amount_aed) > 12000.0"]
        N3["Compare: int(txn.grade) &le; 6"]
        ROOT --> N1 & N2 & N3
    end

    COMPILER --> ASTNodes
    ASTNodes --> CODEGEN["Python Bytecode Code Generator"]

    CODEGEN --> LAMBDA["Executable Lambda Predicate:<br/>lambda row: (row['transaction_type'] == 'Housing Allowance' and<br/>float(row.get('amount_aed', 0)) > 12000.0 and<br/>int(row.get('grade', 0)) &le; 6)"]

    LAMBDA --> BENCHMARK["Safety & Memory Sandbox Verification"]

    classDef ast fill:#161E31,stroke:#8B5CF6,color:#FFFFFF;
    classDef code fill:#0A1812,stroke:#10B981,color:#FFFFFF,font-weight:bold;
    class ROOT,N1,N2,N3 ast;
    class LAMBDA,BENCHMARK code;
```

---

### Diagram 22: Real-Time 10,000 Transaction Sandbox Simulation Sequence

```mermaid
sequenceDiagram
    autonumber
    participant UI as No-Code Rule Studio (UI)
    participant API as FastAPI Rule Router
    participant AST as AST Compiler
    participant DATA as 10,000 Transaction Memory Buffer
    participant METRICS as Impact Analysis Engine

    UI->>API: POST /api/rules/nlp-parse { text: "Flag housing allowance > 12k for Grade 6" }
    API->>AST: Parse & Compile into Executable AST Lambda
    AST-->>API: Return Compiled Lambda Predicate
    
    API->>DATA: Execute Lambda across all 10,000 Transactions in Memory
    DATA-->>API: Collect Matching Transaction Rows (17 Matches Found)
    
    API->>METRICS: Calculate Impact Metrics
    METRICS->>METRICS: Compute Match Rate (0.17%) & Latency (18ms)
    METRICS->>METRICS: Format Sample Flagged Records Table
    
    API-->>UI: Return Simulation Response (Rule ID, Stats, Matches)
    UI->>UI: Render Live Preview Table to Analyst
```

---

### Diagram 23: Dynamic Hot-Reload Registry State Machine

```mermaid
stateDiagram-v2
    [*] --> DraftState: Natural Language Prompt Typed
    
    DraftState --> CompiledState: AST Parsing Succeeded
    CompiledState --> SimulatedState: Sandbox Run on 10,000 Txns
    
    state SimulatedState {
        [*] --> ReviewFalsePositives: Inspect Sample Matches
        ReviewFalsePositives --> AdjustThreshold: Fine-Tune Prompt
        AdjustThreshold --> ReSimulate: Re-execute Sandbox
        ReviewFalsePositives --> ApproveRule: Ready to Deploy
    }
    
    SimulatedState --> HotReloadState: Click 'Deploy to Active Registry'
    
    state HotReloadState {
        [*] --> AtomicLockRegistry: Thread-Safe Mutex Lock
        AtomicLockRegistry --> AppendRuleDefinition: Add to Active Engine Rulebook
        AppendRuleDefinition --> ReleaseLock: Lock Released (<2ms)
    }

    HotReloadState --> ProductionActiveState: Immediately Active for Batch Audits
    ProductionActiveState --> [*]: Zero Downtime Maintained
```

---

## 🧪 Simulation Benchmark on Primary Dataset

| Input Prompt | Extracted Predicate | Execution Latency | Primary Batch Matches | Impact % |
| :--- | :--- | :--- | :--- | :--- |
| *“Flag housing allowance exceeding 12000 AED for Grade 6 or below”* | `Housing Allowance` &amp; `amount > 12000` &amp; `grade <= 6` | 18 ms | 17 Txns | 0.17% |
| *“Flag sick leave exceeding 3 days missing Medical_Certificate”* | `Sick Leave` &amp; `duration > 3` &amp; `missing Medical_Certificate` | 14 ms | 48 Txns | 0.48% |
| *“Flag transactions where amount is greater than 35000 in Catering Services”* | `Catering Services` &amp; `amount > 35000` | 12 ms | 11 Txns | 0.11% |
| *“Flag salary adjustment exceeding 20000 AED approved by Grade 8”* | `Salary Adjustment` &amp; `amount > 20000` &amp; `approver_grade == 8` | 15 ms | 24 Txns | 0.24% |
