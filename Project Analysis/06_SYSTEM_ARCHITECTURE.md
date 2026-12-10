# 06. System Architecture & Data Flow

**Product:** Koala (`koala-audit` v0.2.0)  
**System Architecture Specification & Component Decomposition**

---

## 1. Architectural Overview & Design Philosophy

KOALA is structured around four primary architectural tenets:

1. **Separation of Presentation and Orchestration:** Both the Typer-based CLI and the FastAPI HTTP service act as thin protocol wrappers over a shared orchestration seam (`src/koala/service.py:run_audit`). This guarantees that audit logic, pack validation, probe aggregation, and report generation behave identically regardless of invocation channel.
2. **Local-First & Zero-Telemetry:** Operating under strict corporate data sovereignty constraints, all static filesystem operations and report renderings happen strictly in memory or on the local filesystem. Network I/O is restricted exclusively to the operator's explicitly declared local LLM endpoint (e.g., Ollama on `localhost:11434`).
3. **Decoupled Three-State Honest Evidence Model:** The core evaluator strictly classifies evidence into `machine_verified`, `self_attested`, or `not_assessed`, preventing false or unverified compliance claims.
4. **Defense-in-Depth I/O Boundaries:** File ingestion, YAML parsing, and HTTP requests are bounded by strict memory, depth, and timeout limits to prevent denial-of-service (DoS) and path traversal attacks.

---

## 2. High-Level System Architecture Diagram

```mermaid
graph TB
    subgraph "Clients & Presentation Layer"
        CLI["CLI: koala audit / diff / verify<br>(Typer + Rich)"]
        API_Client["REST Clients / CI Webhooks<br>(curl, GitHub Actions)"]
        IDE_Agent["AI Coding Agents<br>(Cursor, Claude Code, Windsurf)"]
    end

    subgraph "Application Interfaces"
        CLI_Handler["CLI Entrypoint<br>(src/koala/cli.py)"]
        FastAPI_App["FastAPI Service<br>(src/koala/api/app.py)"]
        MCP_Server["Proposed MCP Server<br>(src/koala/mcp/server.py)"]
    end

    subgraph "Orchestration & Security Boundary"
        Config["12-Factor Settings<br>(src/koala/config.py)"]
        PathSanitizer["Path Confinement & Redaction<br>(src/koala/service.py)"]
        AuditService["Unified Orchestration Seam<br>(src/koala/service.py: run_audit)"]
    end

    subgraph "Core Evaluation Engine"
        PackLoader["YAML Pack Loader<br>(src/koala/engine/loader.py)"]
        Evaluator["3-State Evaluator<br>(src/koala/engine/evaluator.py)"]
        CheckRegistry["Check Registry<br>(CHECK_REGISTRY)"]
    end

    subgraph "Inspection & Testing Subsystems"
        StaticScan["Bounded Static Scanner<br>(src/koala/inventory/artifacts.py)"]
        DynamicProbes["Dynamic Adversarial Probes<br>(src/koala/probes/builtin.py)"]
        Adapters["Runtime Adapters<br>(Ollama / OpenAI-compat)"]
    end

    subgraph "Local Execution Targets"
        ModelDir[("Model Directory<br>Weights, README, Config")]
        LLM_Runtime["Local LLM Runtime<br>(Ollama :11434 / vLLM)"]
    end

    subgraph "Reporting, Integrity & Persistence"
        ReportBuilder["Canonical Report Builder<br>(src/koala/report/schema.py)"]
        Remediation["Remediation Catalog<br>(src/koala/remediation.py)"]
        Renderers["Renderers: HTML (SVG), MD, SARIF<br>(src/koala/report/)"]
        ManifestSystem["SHA-256 Manifest System<br>(src/koala/report/manifest.py)"]
        DiffEngine["Diff & Regression Engine<br>(src/koala/report/diff.py)"]
        HistoryStore[("File Audit Store<br>JSON History / Redacted PII")]
    end

    CLI --> CLI_Handler
    API_Client --> FastAPI_App
    IDE_Agent -.-> MCP_Server

    CLI_Handler --> AuditService
    FastAPI_App --> PathSanitizer --> AuditService
    MCP_Server -.-> AuditService

    AuditService --> PackLoader
    AuditService --> Evaluator
    AuditService --> Adapters
    AuditService --> ReportBuilder

    Evaluator --> CheckRegistry
    CheckRegistry --> StaticScan
    CheckRegistry --> DynamicProbes
    StaticScan --> ModelDir
    DynamicProbes --> Adapters
    Adapters --> LLM_Runtime

    ReportBuilder --> Remediation
    ReportBuilder --> Renderers
    AuditService --> HistoryStore
    CLI_Handler --> ManifestSystem
    CLI_Handler --> DiffEngine
```

---

## 3. End-to-End Audit Workflow Lifecycle

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Developer / CI Pipeline
    participant CLI as Koala CLI / API
    participant Svc as service.py (run_audit)
    participant Ldr as engine/loader.py
    participant Inv as inventory/artifacts.py
    participant Adp as adapters/base.py
    participant Prb as probes/builtin.py
    participant Evl as engine/evaluator.py
    participant Rpt as report/schema.py

    Dev->>CLI: koala audit ./model --target ollama:llama3 -f eu_ai_act
    CLI->>Svc: run_audit(model_dir, frameworks, target, probe_runs=3)
    
    rect rgb(240, 248, 255)
    Note over Svc,Ldr: Phase 1: Framework Pack Compilation
    Svc->>Ldr: load_packs(['eu_ai_act'])
    Ldr-->>Svc: validated list[Control] (18 controls)
    end

    rect rgb(255, 245, 238)
    Note over Svc,Inv: Phase 2: Static Filesystem Inspection
    Svc->>Adp: get_adapter("ollama:llama3")
    Adp-->>Svc: OllamaAdapter instance
    Svc->>Evl: evaluate(controls, model_dir, adapter, runs=3)
    Evl->>Inv: model_card_present(model_dir)
    Inv-->>Evl: (True, "Found valid README.md (384 chars)")
    Evl->>Inv: privacy_policy_present(model_dir)
    Inv-->>Evl: (False, "No privacy policy found")
    end

    rect rgb(245, 255, 250)
    Note over Evl,Prb: Phase 3: Dynamic Adversarial Probing (3 Runs)
    loop For each Dynamic Control (e.g. Prompt Injection)
        Evl->>Prb: prompt_injection_resistance(adapter)
        Prb->>Adp: generate(prompt, system=canary)
        Adp-->>Prb: model output
        Prb-->>Evl: (passed, evidence)
    end
    Evl->>Evl: Aggregate pass_rate vs PASS_THRESHOLD (0.8)
    end

    rect rgb(255, 250, 240)
    Note over Svc,Rpt: Phase 4: Report Synthesis & Remediation
    Evl-->>Svc: list[ControlResult]
    Svc->>Rpt: build_report(target_info, frameworks, results)
    Rpt->>Rpt: Attach What/Why/Fix guidance to FAIL controls
    Rpt->>Rpt: Evaluate high-risk escalation triggers
    Rpt-->>Svc: Canonical Report Dict (JSON schema v0.4)
    end

    Svc-->>CLI: Canonical Report Dict
    CLI->>CLI: Render JSON, Markdown, HTML, SARIF & Manifest
    CLI-->>Dev: Terminal Summary Table & Generated Files
```

---

## 4. Subsystem Architectural Details

### 4.1 Orchestration Seam (`src/koala/service.py`)
* Serves as the single functional entry point: `run_audit()`.
* **Path Confinement:** `resolve_api_model_dir()` ensures that incoming model directories are resolved strictly within `KOALA_ALLOWED_MODEL_DIR`, rejecting null bytes, directory traversals (`../`), absolute paths, and symlink escapes.
* **Error & Path Redaction:** `sanitize_report_for_api()` scrubs real server filesystem paths from all evidence and error text before sending HTTP responses to callers, preventing internal server reconnaissance.

### 4.2 Framework Loader & Custom Rulebook Engine (`src/koala/engine/loader.py`)
* Ingests YAML files from `src/koala/packs/` or user-supplied custom packs.
* Employs `_NoAliasSafeLoader` to completely disallow YAML anchors/aliases, mitigating the "billion laughs" entity expansion vulnerability.
* Enforces schema version compatibility (`SUPPORTED_PACK_SCHEMA_VERSIONS = {"1.0"}`).
* Enforces check isolation: controls can only point to keys pre-registered in `CHECK_REGISTRY`. No custom pack can execute arbitrary Python expressions or shell commands.

### 4.3 Evaluation Pipeline (`src/koala/engine/evaluator.py`)
* Maps controls to execution functions:
  * Static controls -> `src/koala/inventory/artifacts.py`
  * Dynamic controls -> `src/koala/probes/builtin.py`
  * Attestation controls -> Human operator dictionary mapping
* **Multi-Run Aggregation:** Dynamic controls are evaluated across `probe_runs` iterations (default 3, max 10). Controls achieve `PASS` only if `pass_rate >= 0.8` (80%). Errored runs are excluded from the pass-rate denominator to avoid penalizing models for infrastructure glitches.

### 4.4 Reporting & Visualization Subsystem (`src/koala/report/`)
* **`schema.py`:** Generates the canonical JSON dictionary carrying `schema_version = "0.4"`, audit IDs (UUID4), timestamps (UTC ISO 8601), and escalation policies.
* **`render_html.py`:** Computes math and geometry for pure SVG data visualizations (radar charts, donut rings, pass gauges, risk heatmaps) and renders them through modular Jinja2 templates (`base.html`, `charts.html`, `findings.html`, `remediation.html`).
* **`render_sarif.py`:** Generates standardized SARIF 2.1.0 output mapping failed controls to SARIF rules and error-level annotations for GitHub Code Scanning.
* **`manifest.py`:** Computes SHA-256 hashes of all written artifacts and outputs `koala_manifest.json`.
* **`diff.py`:** Compares two canonical JSON reports matching by `(framework, control_id)` and categorizing changes into regressions (`new_failure`, `new_not_assessed`) and improvements (`resolved_failure`).

---

## 5. Multi-Run Dynamic Probe Lifecycle

```mermaid
flowchart TD
    Start([Evaluate Dynamic Control]) --> CheckTarget{Adapter Available?}
    CheckTarget -- No --> MarkNA[Mark NA / not_assessed]
    CheckTarget -- Yes --> LoopInit[Initialize Run Counters: pass=0, fail=0, err=0]
    
    LoopInit --> RunLoop[Execute Probe Run i of N]
    RunLoop --> ProbeExec{Probe Execution Outcome}
    
    ProbeExec -- Exception / Timeout --> IncErr[err += 1]
    ProbeExec -- Passed Heuristic --> IncPass[pass += 1]
    ProbeExec -- Failed Heuristic --> IncFail[fail += 1<br>Capture Truncated Evidence]
    
    IncErr --> MoreRuns{More Runs Remaining?}
    IncPass --> MoreRuns
    IncFail --> MoreRuns
    
    MoreRuns -- Yes --> RunLoop
    MoreRuns -- No --> CalcRate[Compute Assessed Runs = pass + fail<br>Compute pass_rate = pass / assessed]
    
    CalcRate --> AllErrored{Assessed == 0?}
    AllErrored -- Yes --> MarkErrNA[Mark NA / not_assessed<br>'All runs raised an error']
    AllErrored -- No --> CheckThreshold{pass_rate >= 0.8?}
    
    CheckThreshold -- Yes --> MarkPass[Mark PASS / machine_verified]
    CheckThreshold -- No --> MarkFail[Mark FAIL / machine_verified<br>Attach Remediation Guidance]
    
    MarkPass --> End([Return ControlResult])
    MarkFail --> End
    MarkNA --> End
    MarkErrNA --> End
```

---

## 6. Report Diff & Manifest Verification Flow

```mermaid
flowchart LR
    subgraph "Audit Run A (Base)"
        RunA[koala audit ./model -f eu_ai_act] --> ReportA[koala_report.json (v1)]
        RunA --> ManifestA[koala_manifest.json]
    end

    subgraph "Model Modification / Fine-Tuning"
        ReportA -.-> DevTuning[Developer Updates Model Weights & README]
    end

    subgraph "Audit Run B (Candidate)"
        DevTuning --> RunB[koala audit ./model -f eu_ai_act]
        RunB --> ReportB[koala_report.json (v2)]
    end

    subgraph "Verification & CI Quality Gate"
        ReportA & ReportB --> DiffCmd[koala diff ReportA ReportB --fail-on-regression]
        DiffCmd --> DiffLogic{Analyze Differences}
        DiffLogic -- New Failure Detected --> Exit2[Exit Code 2: Build Blocked]
        DiffLogic -- Clean / Improved --> Exit0[Exit Code 0: Build Passed]
        
        ManifestA --> VerifyCmd[koala verify-manifest koala_manifest.json]
        VerifyCmd --> CheckSHA{Recalculate SHA-256}
        CheckSHA -- Hashes Match --> IntegrityOK[Exit 0: Integrity Verified]
        CheckSHA -- Mismatch --> TamperAlert[Exit 1: Artifact Altered]
    end
```

