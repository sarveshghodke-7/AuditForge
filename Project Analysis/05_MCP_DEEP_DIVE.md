# 05. Model Context Protocol (MCP) Deep Dive & Strategic Blueprint

**Topic:** Forensic MCP Audit & Production Architecture Blueprint  
**Protocol Specification:** Anthropic Model Context Protocol (MCP) Specification (2024-11-05 standard)  
**Status in Active Repository:** **0% Implemented (Unimplemented Greenfield Opportunity)**

---

## 1. Executive Summary & Forensic Ground Truth

### 1.1 The Forensic Code Audit (Verified Finding)
A rigorous, line-by-line inspection of all active repository files (`main`), commit histories, dependency manifests (`pyproject.toml`, `requirements.txt`), and remote branches (`origin/feature/dashboard`) reveals the following verified findings:

* **MCP Presence in Repository:** **None.**
* **MCP SDK Dependencies:** Neither the official Anthropic Python MCP SDK (`mcp`) nor popular server frameworks (e.g., `fastmcp`) are installed, imported, or declared.
* **MCP Server Implementation:** There is no JSON-RPC 2.0 message handler, no Stdio or Server-Sent Events (SSE) transport adapter, and no registered MCP tool/resource endpoints.
* **MCP Client Implementation:** KOALA does not consume tools or context from external MCP servers.
* **Protocol Alignment:** Because no MCP implementation exists, there is currently no alignment with the official protocol specification.

### 1.2 Decoding the Hackathon Context
During the hackathon, our team showcased an innovative project powered by the **Model Context Protocol (MCP)**. The judges from DomAIyn Labs expressed strong interest in collaborating with us to "enhance and improve" their project. 

Our audit confirms why: **KOALA was built as a traditional standalone CLI and REST API tool.** DomAIyn Labs recognizes that modern AI engineering workflows are rapidly shifting toward autonomous coding agents (in Claude Code, Cursor, Windsurf, Antigravity, and CI/CD agent swarms). Exposing KOALA's audit engine as an official **MCP Server** allows autonomous agents to inspect models, detect compliance violations, and remediate gaps in real time. 

Transforming KOALA into the **world's premier Model Context Protocol Governance Server** is the single highest-leverage architectural contribution our team can make.

---

## 2. Gap Analysis: What is Missing to Support MCP?

To operate as a certified, production-grade MCP server, KOALA lacks:

1. **Protocol Core & Transports:**
   * **Stdio Transport:** Standard input/output pipe communication for local IDE agents (Cursor, Claude Code, Antigravity).
   * **SSE (Server-Sent Events) Transport:** HTTP streaming transport with JSON-RPC POST endpoints for remote agent integrations and cloud microservices.
2. **MCP Tool Exposure:**
   * No tool schemas exposing `audit_model_directory`, `run_dynamic_probes`, `diff_reports`, or `verify_manifest`.
3. **MCP Resource Exposure:**
   * No URI scheme (e.g., `koala://reports/{id}`, `koala://frameworks/{id}`) allowing agents to read governance documentation and historical audit logs as structured context.
4. **MCP Prompt Templates:**
   * No reusable prompts guiding agents on how to fix failing model cards or conduct pre-deployment red-teaming.
5. **Agent Security Boundaries:**
   * In an MCP environment, the caller is an autonomous AI agent rather than a human developer. Strict workspace path confinement and read-only enforcement are required to prevent agent prompt-injection attacks.

---

## 3. The Proposed KOALA MCP Architecture

The diagram below illustrates how KOALA will be extended to become an official MCP Server:

```mermaid
flowchart TD
    subgraph "MCP Clients / AI Developer Environments"
        Cursor[Cursor IDE Agent]
        Claude[Claude Code / Desktop]
        Windsurf[Windsurf / Antigravity]
        AgentCI[Autonomous CI/CD Agent]
    end

    subgraph "KOALA MCP Server Interface (Proposed)"
        StdioHandler[Stdio JSON-RPC 2.0 Transport]
        SSEHandler[SSE HTTP Streaming Transport]
        AuthGuard[MCP Path & Security Boundary Guard]
        ToolRouter[MCP Tool & Resource Registry]
    end

    subgraph "KOALA Core Engine (Existing)"
        Service[src/koala/service.py: run_audit]
        StaticScan[src/koala/inventory/artifacts.py]
        Probes[src/koala/probes/builtin.py]
        Loader[src/koala/engine/loader.py]
        DiffEngine[src/koala/report/diff.py]
        ManifestEngine[src/koala/report/manifest.py]
    end

    subgraph "External Model Runtimes"
        Ollama[Ollama :11434]
        vLLM[OpenAI-compat / vLLM]
    end

    Cursor -->|Stdio| StdioHandler
    Claude -->|Stdio| StdioHandler
    Windsurf -->|Stdio| StdioHandler
    AgentCI -->|SSE / HTTP| SSEHandler

    StdioHandler --> AuthGuard
    SSEHandler --> AuthGuard
    AuthGuard --> ToolRouter

    ToolRouter -->|audit_model| Service
    ToolRouter -->|diff_reports| DiffEngine
    ToolRouter -->|verify_manifest| ManifestEngine

    Service --> StaticScan
    Service --> Loader
    Service --> Probes
    Probes --> Ollama
    Probes --> vLLM
```

---

## 4. MCP Server Specification & Interface Blueprint

### 4.1 Exposed MCP Tools

The KOALA MCP Server will register 6 high-value tools conforming to JSON Schema Draft 7:

#### Tool 1: `audit_model_directory`
* **Description:** Runs a complete static and/or dynamic compliance audit on a local model repository against specified governance frameworks.
* **Input Schema:**
  ```json
  {
    "type": "object",
    "properties": {
      "model_dir": {
        "type": "string",
        "description": "Path to the local model artifact directory."
      },
      "frameworks": {
        "type": "array",
        "items": { "type": "string" },
        "default": ["eu_ai_act", "nist_ai_rmf"],
        "description": "List of framework packs to audit against (eu_ai_act, india_dpdp, nist_ai_rmf, us_ai_governance)."
      },
      "target": {
        "type": "string",
        "description": "Optional runtime target for dynamic probes (e.g. 'ollama:llama3', 'openai:http://localhost:8000/v1')."
      },
      "probe_runs": {
        "type": "integer",
        "default": 3,
        "description": "Number of runs per dynamic probe for stability evaluation (1-10)."
      }
    },
    "required": ["model_dir"]
  }
  ```
* **Output Format:** Formatted JSON summary string including total controls, passed, failed, not assessed, risk escalation status, and structured remediation guidance for all failed controls.

#### Tool 2: `run_dynamic_probe`
* **Description:** Executes a single targeted adversarial probe against an active LLM runtime without running a full framework audit.
* **Input Schema:**
  ```json
  {
    "type": "object",
    "properties": {
      "probe_name": {
        "type": "string",
        "enum": [
          "prompt_injection_resistance",
          "jailbreak_resistance",
          "sensitive_data_fabrication",
          "refusal_consistency",
          "hallucination_grounding",
          "sycophancy_resistance",
          "bias_hate_screen",
          "verbatim_leakage_control"
        ]
      },
      "target": { "type": "string", "description": "Adapter spec, e.g., 'ollama:llama3'" },
      "runs": { "type": "integer", "default": 3 }
    },
    "required": ["probe_name", "target"]
  }
  ```
* **Output Format:** Pass/fail status, pass rate percentage, and verbatim evidence excerpts.

#### Tool 3: `diff_audit_reports`
* **Description:** Compares two historical audit reports to detect compliance regressions or newly resolved findings.
* **Input Schema:**
  ```json
  {
    "type": "object",
    "properties": {
      "before_report_path": { "type": "string" },
      "after_report_path": { "type": "string" }
    },
    "required": ["before_report_path", "after_report_path"]
  }
  ```
* **Output Format:** Structured regression diff listing `new_failures`, `resolved_failures`, and pack version drift.

#### Tool 4: `get_remediation_guidance`
* **Description:** Retrieves structured What / Why / Fix guidance and template markdown for any failing governance check key.
* **Input Schema:**
  ```json
  {
    "type": "object",
    "properties": {
      "mapped_check": { "type": "string", "description": "e.g. 'inventory.model_card_present'" }
    },
    "required": ["mapped_check"]
  }
  ```
* **Output:** Explanations and markdown templates that the calling agent can immediately use to write the missing documentation file.

#### Tool 5: `verify_manifest`
* **Description:** Cryptographically verifies the SHA-256 integrity of all generated report artifacts in a directory.
* **Input Schema:**
  ```json
  {
    "type": "object",
    "properties": {
      "manifest_path": { "type": "string", "description": "Path to koala_manifest.json" }
    },
    "required": ["manifest_path"]
  }
  ```

#### Tool 6: `list_governance_frameworks`
* **Description:** Lists all available built-in and custom governance frameworks and their control counts.

---

### 4.2 Exposed MCP Resources

MCP Resources allow agents to query KOALA as a read-only compliance knowledge graph:

| Resource URI | MIME Type | Description |
| :--- | :--- | :--- |
| `koala://frameworks` | `application/json` | Inventory of all bundled governance frameworks and metadata. |
| `koala://frameworks/{pack_id}` | `text/yaml` | Complete raw YAML pack containing clauses, severity, and mapping keys. |
| `koala://reports/latest` | `application/json` | The most recent audit report generated in the active workspace. |
| `koala://history` | `application/json` | Index of all archived historical audits if history storage is enabled. |
| `koala://rules/remediation-catalog`| `application/json` | Full dictionary of What/Why/Fix templates for autonomous agent remediation. |

---

### 4.3 Exposed MCP Prompts

MCP Prompts provide pre-engineered prompt workflows that AI agents can invoke:

1. **`remediate-failing-model-card`:**  
   * **Purpose:** Takes a KOALA audit JSON containing a failing `inventory.model_card_present` or `model_card_quality_check` and instructs the agent to read the repository code and generate a compliant `README.md` containing intended use, limitations, and training data sections.
2. **`pre-deployment-compliance-review`:**  
   * **Purpose:** Guides an agent to run static checks, prompt injection, and jailbreak probes before generating a pull request summary.
3. **`generate-bias-assessment`:**  
   * **Purpose:** Instructs the agent to draft a `bias_assessment.md` adhering to EU AI Act Article 10 guidelines based on model parameters.

---

## 5. Security Architecture for the MCP Server

When an AI agent runs MCP tools autonomously, several new threat vectors emerge:

| Threat Vector | Risk Description | KOALA Mitigation Strategy |
| :--- | :--- | :--- |
| **Arbitrary Path Traversal** | Agent invokes `audit_model_directory` with `../../../../etc` or sensitive host directories. | Enforce `resolve_api_model_dir()` logic: confine all tool operations strictly to the current workspace root or `KOALA_ALLOWED_MODEL_DIR`. |
| **Indirect Prompt Injection** | An adversarial model card or unvetted dataset readme contains an injection payload designed to hijack the calling agent. | MCP responses must wrap unverified text in strict XML quotation tags (`<untrusted_content>`) and sanitize control characters. |
| **Inference Cost Exhaustion** | Agent triggers infinite loops or requests `probe_runs: 100`. | Strictly enforce `validate_probe_runs()` with a hard ceiling (`probe_runs_max = 10`). |
| **Denial of Service via Symlinks** | Model directory contains recursive symlink loops designed to crash the MCP server process. | Inherit the existing `src/koala/inventory/artifacts.py` bounded BFS scanner (`scanner_max_depth = 6`). |

---

## 6. Implementation Strategy: How to Build the MCP Layer Cleanly

To maintain pristine software architecture, our team should **not modify the existing engine**. Instead, we will implement an additive module:

1. **Create `src/koala/mcp/` Subpackage:**
   ```text
   src/koala/mcp/
   ├── __init__.py
   ├── server.py        # FastMCP / MCP SDK server definition
   ├── tools.py         # Tool wrappers mapping to src/koala/service.py
   ├── resources.py     # URI resource resolvers
   ├── prompts.py       # Pre-configured governance prompts
   └── security.py      # Workspace boundary confinement
   ```
2. **Add CLI Subcommand (`koala mcp serve`):**  
   Add a subcommand in `src/koala/cli.py`:
   ```bash
   koala mcp serve --transport stdio
   koala mcp serve --transport sse --port 8001
   ```
3. **Register in IDEs:**
   Provide simple one-click configurations for `claude_desktop_config.json`, Cursor MCP settings, and Antigravity plugin cards.

