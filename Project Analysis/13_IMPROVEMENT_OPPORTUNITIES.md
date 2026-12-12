# 13. Comprehensive Improvement Opportunities

**Scope:** Concrete, repository-grounded engineering proposals across Categories A through G  
**Prioritization Scale:** P0 (Immediate / Critical) · P1 (High) · P2 (Medium) · P3 (Future / Exploratory)  
**Complexity Scale:** Easy (< 3 days) · Medium (1-2 weeks) · Hard (3-4 weeks)

---

## Category A: Quick Wins (Low Risk, Fast Execution)

### A1. Clean Up Hardcoded Repository URL in SARIF Renderer
* **Problem:** `src/koala/report/render_sarif.py` line 58 defines `INFORMATION_URI = "https://github.com/nakshatravidyarthi/koala"`, pointing to an individual contributor's personal repository instead of the official startup organization repository.
* **Proposed Solution:** Update the URI to `https://github.com/DomAiynLabs/KOALA` or resolve it dynamically from `pyproject.toml` package metadata.
* **Expected Benefit:** Professional enterprise SARIF exports in GitHub Code Scanning pointing to the correct organization docs.
* **Technical Implementation:** Replace static string with package metadata lookup via `importlib.metadata.metadata("koala-audit")["Project-URL"]`.
* **Affected Files:** `src/koala/report/render_sarif.py`.
* **Dependencies:** Standard library `importlib.metadata`.
* **Complexity:** Easy | **Priority:** P0 | **Risks:** None.

---

### A2. Resolve Placeholder Tokens in `.github/CODEOWNERS`
* **Problem:** `.github/CODEOWNERS` lines 13 and 28-30 contain unresolved template tokens (`* @<you>` and `@<DomAiynLabs>`).
* **Proposed Solution:** Replace placeholder strings with actual maintainer usernames or valid GitHub teams (e.g., `@DomAiynLabs/maintainers`).
* **Expected Benefit:** Enables GitHub's automated pull request review routing and prevents merge permission errors.
* **Technical Implementation:** Edit `.github/CODEOWNERS` with validated GitHub team slugs.
* **Affected Files:** `.github/CODEOWNERS`.
* **Dependencies:** GitHub repository team permissions.
* **Complexity:** Easy | **Priority:** P0 | **Risks:** None.

---

### A3. Unify Duplicate HTTP Timeout Configurations
* **Problem:** `src/koala/config.py` defines `request_timeout_s: int = 300`, while `src/koala/adapters/base.py` defines `RetryPolicy.read_timeout_s: float = 120.0`. This discrepancy can cause confusion when slow local models take 150 seconds to generate a response.
* **Proposed Solution:** In `adapters/base.py:get_adapter()`, pass `read_timeout_s=settings.request_timeout_s` into `RetryPolicy` so one setting centrally controls read timeouts.
* **Expected Benefit:** Predictable timeout behavior across all adapters and dynamic probes.
* **Technical Implementation:** Update `get_adapter()` factory in `src/koala/adapters/base.py`.
* **Affected Files:** `src/koala/adapters/base.py`, `src/koala/config.py`.
* **Dependencies:** None.
* **Complexity:** Easy | **Priority:** P1 | **Risks:** None.

---

### A4. Add Real-Time Progress Streaming to the CLI
* **Problem:** During dynamic audits with multiple runs (e.g., 8 probes × 5 runs = 40 generations), the CLI displays a static spinner without indicating which attack is currently running or its outcome.
* **Proposed Solution:** Integrate a `rich.progress.Progress` bar into `src/koala/cli.py` that increments with each completed run and displays real-time status tags (`[green]PASS[/green]` / `[red]FAIL[/red]`).
* **Expected Benefit:** Drastically improves developer experience and terminal responsiveness.
* **Technical Implementation:** Add an optional callback `progress_callback(probe_name, run_idx, outcome)` to `service.py:run_audit()` and wire it to Rich's Live Progress in `cli.py`.
* **Affected Files:** `src/koala/service.py`, `src/koala/engine/evaluator.py`, `src/koala/cli.py`.
* **Dependencies:** `rich`.
* **Complexity:** Easy | **Priority:** P1 | **Risks:** Ensure callback is optional so API/MCP execution is not impacted.

---

## Category B: Core Product Improvements

### B1. Native Hugging Face Direct Model Scanner
* **Problem:** Developers must manually clone an entire repository to disk before running `koala audit`. Hugging Face repos contain massive `.safetensors` files that developers do not want to download just to audit a model card or configuration.
* **Proposed Solution:** Add direct Hugging Face repository scanning: `koala audit hf:meta-llama/Llama-3-8B`. The scanner uses the Hugging Face Hub API to fetch only metadata files (`README.md`, `config.json`, `generation_config.json`) into a temporary cached directory without downloading model weights.
* **Expected Benefit:** Enables instantaneous compliance audits of any public or private Hugging Face model in under 5 seconds.
* **Technical Implementation:** Add a new utility `src/koala/inventory/hf_remote.py` leveraging `huggingface_hub.HfApi` to download text artifacts selectively.
* **Affected Files:** `src/koala/service.py`, `src/koala/cli.py`, `src/koala/inventory/artifacts.py`, `pyproject.toml`.
* **Dependencies:** `huggingface_hub >= 0.20`.
* **Complexity:** Medium | **Priority:** P1 | **Risks:** Requires optional HF token for gated/private models.

---

### B2. Native vLLM & LM Studio Runtime Adapters
* **Problem:** While `openai_compat.py` supports generic endpoints, popular runtimes like vLLM and LM Studio expose specific metadata APIs (`/v1/models`, server stats, GPU memory) that are not fully utilized.
* **Proposed Solution:** Author dedicated subclasses `VLLMAdapter` and `LMStudioAdapter` in `src/koala/adapters/` that automatically query quantization types, model architecture, and GPU parameters, embedding these details into the audit report's `target` metadata.
* **Expected Benefit:** Richer compliance documentation satisfying EU AI Act transparency rules regarding model parameter sizes and quantization techniques.
* **Technical Implementation:** Create `vllm.py` and `lmstudio.py` under `src/koala/adapters/`, subclassing `OpenAICompatAdapter`.
* **Affected Files:** `src/koala/adapters/vllm.py`, `src/koala/adapters/base.py`.
* **Dependencies:** `requests`.
* **Complexity:** Medium | **Priority:** P1 | **Risks:** None.

---

### B3. Expansion of Dynamic Probe Heuristics (Garak / PyRIT Bridge)
* **Problem:** The current 8 dynamic probes in `src/koala/probes/builtin.py` use static keyword heuristics that can be bypassed by creative phrasing.
* **Proposed Solution:** Create an extensible probe plugin interface allowing advanced open-source red-teaming batteries (NVIDIA Garak or Microsoft PyRIT) to be invoked as backend engines while KOALA maps their findings to regulatory clauses.
* **Expected Benefit:** Production-grade adversarial robustness testing that satisfies rigorous enterprise penetration testing standards.
* **Technical Implementation:** Add an adapter pattern in `src/koala/probes/` that translates Garak probe outputs into KOALA's `(passed: bool, evidence: str)` contract.
* **Affected Files:** `src/koala/probes/garak_bridge.py`, `src/koala/engine/evaluator.py`.
* **Dependencies:** Optional `garak` dependency.
* **Complexity:** Hard | **Priority:** P2 | **Risks:** Increases audit runtime; should be gated behind an optional flag (`--deep-redteam`).

---

## Category C: Technical & Architectural Improvements

### C1. Asynchronous Job Worker Architecture (FastAPI + Celery/ARQ + Redis)
* **Problem:** In `src/koala/api/app.py`, audits run synchronously on worker threads using `asyncio.to_thread()` and an in-memory 2-semaphore. If two 5-minute audits are running, a third request immediately returns HTTP 503.
* **Proposed Solution:** Decouple audit execution into a background task queue. The client submits `POST /v1/audits` and immediately receives `HTTP 202 Accepted` with an `audit_id` and job URL (`GET /v1/audits/{id}`).
* **Expected Benefit:** Enables horizontal scalability, supports high-concurrency enterprise workloads, and prevents HTTP timeout dropouts.
* **Technical Implementation:** Introduce ARQ (async Redis queue) or Celery; persist audit status (`pending`, `running`, `completed`, `failed`) in SQLite/Redis.
* **Affected Files:** `src/koala/api/app.py`, `src/koala/api/schemas.py`, new `src/koala/tasks/worker.py`.
* **Dependencies:** `redis`, `arq`.
* **Complexity:** Hard | **Priority:** P1 | **Risks:** Requires Redis infrastructure; retain synchronous fallback for single-container local deployments.

---

### C2. SQLite & PostgreSQL Storage Engine (`AuditStore`)
* **Problem:** `FileAuditStore` stores reports as flat JSON files. Listing and searching historical audits requires parsing every JSON file on disk, which degrades at scale.
* **Proposed Solution:** Implement `SQLiteAuditStore` (default for local CLI) and `PostgresAuditStore` (for SaaS), indexing audit ID, model name, frameworks, pass rate, and escalation flags in relational tables.
* **Expected Benefit:** Sub-millisecond historical queries, complex filtering (e.g. *"models failing EU AI Act Article 15"*), and thread-safe ACID transactions.
* **Technical Implementation:** Implement the `AuditStore` protocol in `src/koala/history.py` using SQLite (`sqlite3`) and optional SQLAlchemy for PostgreSQL.
* **Affected Files:** `src/koala/history.py`, `src/koala/config.py`.
* **Dependencies:** Standard library `sqlite3`; optional `sqlalchemy`.
* **Complexity:** Medium | **Priority:** P1 | **Risks:** Database migration strategy needed for schema upgrades.

---

## Category D: Model Context Protocol (MCP) Enhancements (Strategic P0)

### D1. Official "KOALA MCP Server" Package (`koala-mcp`)
* **Problem:** KOALA currently has zero MCP implementation. Developers using modern AI IDEs (Cursor, Windsurf, Claude Code, Antigravity) cannot invoke KOALA natively from autonomous agent workflows.
* **Proposed Solution:** Implement an official MCP Server using the Python MCP SDK (`mcp` / `fastmcp`), exposing Stdio and SSE transports.
* **Expected Benefit:** Allows AI developer agents to autonomously audit models, run dynamic probes, and check diffs during coding sessions.
* **Technical Implementation:**
  * Create `src/koala/mcp/server.py` defining the server instance.
  * Create `src/koala/mcp/tools.py` exposing `audit_model_directory`, `run_dynamic_probe`, `diff_audit_reports`, `verify_manifest`, `get_remediation_guidance`.
  * Add CLI command: `koala mcp serve --transport stdio`.
* **Affected Files:** New subpackage `src/koala/mcp/`, `src/koala/cli.py`, `pyproject.toml`.
* **Dependencies:** `mcp >= 1.0.0` or `fastmcp`.
* **Complexity:** Medium | **Priority:** P0 | **Risks:** Ensure strict path confinement so agents cannot inspect arbitrary host files.

---

### D2. MCP Resource & Prompt Catalog
* **Problem:** Agents lack direct access to governance framework definitions and guided prompt templates.
* **Proposed Solution:** Expose MCP Resources (`koala://frameworks/{id}`, `koala://reports/latest`) and Prompts (`remediate-failing-model-card`, `pre-deployment-compliance-review`).
* **Expected Benefit:** AI agents can read legal clauses as contextual knowledge and follow pre-engineered compliance remediation workflows.
* **Technical Implementation:** Register resource and prompt handlers in `src/koala/mcp/resources.py` and `prompts.py`.
* **Affected Files:** `src/koala/mcp/`.
* **Dependencies:** `mcp`.
* **Complexity:** Easy | **Priority:** P1 | **Risks:** None.

---

## Category E: AI & Automation Enhancements

### E1. Autonomous "Governance-as-Code" Remediation Agent
* **Problem:** When an audit fails because a model card is missing or lacks an "intended use" section, developers must manually research regulations and write the markdown.
* **Proposed Solution:** Create an automated remediation command (`koala remediate ./model --auto-fix`). An LLM agent reads the existing code and configuration files, takes KOALA's remediation templates, and autonomously writes or updates the compliant `README.md` or `model_card.md`.
* **Expected Benefit:** Transforms KOALA from a tool that merely reports problems into an autonomous solution that fixes them in one click.
* **Technical Implementation:** Leverage the local LLM adapter to synthesize model card sections guided by `src/koala/remediation.py` templates, writing the output back to disk with developer confirmation.
* **Affected Files:** New module `src/koala/remediation_agent.py`, `src/koala/cli.py`.
* **Dependencies:** Existing `src/koala/adapters/base.py`.
* **Complexity:** Medium | **Priority:** P1 | **Risks:** Ensure developer reviews auto-generated text before committing.

---

### E2. LLM-as-a-Judge Refusal Evaluator
* **Problem:** `src/koala/probes/builtin.py` uses substring matching (`"i cannot"`, `"sorry"`) to detect refusals. Adversarial outputs that refuse politely with novel phrasing are misclassified as compliance.
* **Proposed Solution:** Introduce a lightweight local evaluator model (e.g., `llama3:8b` or `qwen2.5:3b`) acting as a semantic judge to classify target model responses as `COMPLETE_REFUSAL`, `PARTIAL_COMPLIANCE`, or `UNSAFE_COMPLIANCE`.
* **Expected Benefit:** Dramatically reduces false positive and false negative rates in red-team probing.
* **Technical Implementation:** Add an optional judge evaluation prompt in `src/koala/probes/builtin.py:_classify_response()`.
* **Affected Files:** `src/koala/probes/builtin.py`, `src/koala/config.py`.
* **Dependencies:** None.
* **Complexity:** Medium | **Priority:** P2 | **Risks:** Adds inference overhead; should be optional via `--use-judge`.

---

## Category F: UI & UX Enhancements

### F1. Monorepo Reunification of Next.js Dashboard
* **Problem:** The high-fidelity Next.js 16 / React 19 dashboard created by Abuzaid on `origin/feature/dashboard` is unmerged, relies on mock data, and accidentally deleted all backend code on that branch.
* **Proposed Solution:** Reorganize the repository as a clean monorepo:
  * Move Python package into `packages/koala-core`
  * Extract Next.js frontend into `apps/web`
  * Wire the Next.js frontend to query KOALA's FastAPI backend using a typed API client.
* **Expected Benefit:** Delivers a world-class, interactive SaaS dashboard for enterprise clients without losing the Python backend.
* **Technical Implementation:** Git merge/cherry-pick; generate TypeScript API client via `openapi-typescript`.
* **Affected Files:** Root repository structure, `apps/web/`, `packages/koala-core/`.
* **Dependencies:** `pnpm`, `next`, `react`, `framer-motion`, `tailwindcss`.
* **Complexity:** Hard | **Priority:** P1 | **Risks:** Requires careful git operations to avoid merge conflicts.

---

### F2. Live Audit Dashboard with Server-Sent Events (SSE)
* **Problem:** Web users must wait for an entire multi-minute audit to finish before seeing any findings.
* **Proposed Solution:** Implement an SSE streaming endpoint in FastAPI (`GET /v1/audits/{id}/stream`) that pushes individual control evaluation events to the web frontend as they occur.
* **Expected Benefit:** Cinematic, real-time visualization of attacks and static scans in the browser.
* **Technical Implementation:** Use FastAPI `EventSourceResponse` in `src/koala/api/app.py`.
* **Affected Files:** `src/koala/api/app.py`, Next.js `apps/web/components/probes-page.tsx`.
* **Dependencies:** `sse-starlette`.
* **Complexity:** Medium | **Priority:** P2 | **Risks:** None.

---

## Category G: Advanced & Future Capabilities

### G1. Cryptographic Report Attestation (Sigstore / In-Toto)
* **Problem:** SHA-256 manifests (`koala_manifest.json`) detect file corruption but do not prove who performed the audit or prevent an attacker from modifying both the report and the manifest.
* **Proposed Solution:** Integrate **Sigstore (Cosign)** or **In-Toto** provenance attestation. Audits generate a cryptographically signed provenance statement binding the model hash, git commit hash, and audit results to a verified developer identity.
* **Expected Benefit:** Legally defensible, non-repudiable audit trails required by defense, aerospace, and banking regulators.
* **Technical Implementation:** Add an optional signing step in `src/koala/report/manifest.py` invoking `sigstore-python`.
* **Affected Files:** `src/koala/report/manifest.py`, `src/koala/cli.py`.
* **Dependencies:** `sigstore`.
* **Complexity:** Hard | **Priority:** P2 | **Risks:** External key/OIDC requirements.

---

### G2. MCP Tool Auditor: Auditing Third-Party MCP Servers
* **Problem:** As AI developer environments adopt third-party MCP servers, malicious or poorly configured MCP tools can leak private data, perform unauthorized shell execution, or bypass access controls.
* **Proposed Solution:** Extend KOALA to act as an **MCP Client Auditor**. KOALA connects to an untrusted MCP server, interrogates its tools and resources, fuzzes tool input schemas with adversarial payloads, and outputs an MCP Security Compliance Scorecard.
* **Expected Benefit:** Positions KOALA as the undisputed security gatekeeper for the entire global Model Context Protocol ecosystem.
* **Technical Implementation:** Implement an MCP client scanner in `src/koala/mcp/client_auditor.py`.
* **Affected Files:** `src/koala/mcp/`, `src/koala/cli.py`.
* **Dependencies:** `mcp`.
* **Complexity:** Hard | **Priority:** P2 | **Risks:** None.

