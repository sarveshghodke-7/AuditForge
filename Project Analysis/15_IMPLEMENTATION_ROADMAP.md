# 15. Prioritized Implementation Roadmap

**Execution Plan:** 5-Phase Technical Roadmap for Engineering Ownership & Partnership  
**Timeline:** 18-Week Staged Rollout  
**Philosophy:** Incremental, non-destructive enhancement preserving existing stability

---

## 1. Roadmap Overview & Timeline

```text
Weeks 1 - 2       Weeks 3 - 6          Weeks 7 - 10         Weeks 11 - 14        Weeks 15 - 18
┌─────────────┐   ┌────────────────┐   ┌────────────────┐   ┌────────────────┐   ┌────────────────┐
│   Phase 1   │   │    Phase 2     │   │    Phase 3     │   │    Phase 4     │   │    Phase 5     │
│  Critical   │──▶│ Foundation &   │──▶│  Core Product  │──▶│    Frontend    │──▶│   Production   │
│ Fixes & Git │   │   MCP Server   │   │  Expansion &   │   │ Reunification  │   │   Readiness &  │
│   Hygiene   │   │  Integration   │   │    Adapters    │   │  & Dashboard   │   │  Bayora Bridge │
└─────────────┘   └────────────────┘   └────────────────┘   └────────────────┘   └────────────────┘
```

---

## 2. Phase 1: Critical Fixes, Security & Repository Hygiene (Weeks 1 - 2)

* **Objective:** Eliminate code smells, fix repository metadata errors, address API path SSRF risks, and resolve git branch fragmentation.

| Task ID | Task Description | Priority | Dependencies | Effort | Expected Outcome | Acceptance Criteria |
| :---: | :--- | :---: | :---: | :---: | :--- | :--- |
| **P1-1** | Fix hardcoded personal URL in SARIF renderer | P0 | None | 1 day | SARIF reports point to official DomAIynLabs org repository. | `src/koala/report/render_sarif.py:INFORMATION_URI` resolves official repo URL. |
| **P1-2** | Resolve template placeholders in `.github/CODEOWNERS` | P0 | None | 0.5 day | Valid GitHub team code owners assigned automatically. | PRs automatically request reviews from designated maintainer teams; no `@<you>`. |
| **P1-3** | Address SSRF risk in `OpenAICompatAdapter` | P1 | None | 2 days | Target endpoints restricted from accessing cloud metadata addresses (`169.254.169.254`). | Submitting metadata IP in `--target` raises normalized `AdapterError`. |
| **P1-4** | Unify timeout configurations in `config.py` & `adapters/base.py` | P1 | None | 1 day | Unified `read_timeout_s` and `request_timeout_s`. | Both adapter retry loop and FastAPI use single configured read timeout. |
| **P1-5** | Git Branch Quarantine / Monorepo Staging | P0 | None | 2 days | Preserve Next.js dashboard from `origin/feature/dashboard` into `apps/web/` branch without overwriting `main`. | `main` branch remains stable; frontend staged cleanly in isolated subdirectory. |

---

## 3. Phase 2: Foundation & MCP Server Integration (Weeks 3 - 6)

* **Objective:** Build the official Model Context Protocol (MCP) server, enabling AI developer agents (Cursor, Claude Code, Windsurf) to execute KOALA governance tools natively.

| Task ID | Task Description | Priority | Dependencies | Effort | Expected Outcome | Acceptance Criteria |
| :---: | :--- | :---: | :---: | :---: | :--- | :--- |
| **P2-1** | Install and configure Python MCP SDK (`mcp` / `fastmcp`) | P0 | None | 2 days | Core MCP package dependencies integrated cleanly into `pyproject.toml`. | `pip install -e ".[mcp]"` succeeds; zero conflicts with core dependencies. |
| **P2-2** | Build `src/koala/mcp/server.py` & Stdio Transport | P0 | P2-1 | 4 days | Local AI IDEs can boot KOALA as an MCP server via Stdio. | Claude Desktop and Cursor connect to `koala mcp serve` and discover tools. |
| **P2-3** | Implement Core MCP Tools | P0 | P2-2 | 5 days | Expose `audit_model_directory`, `run_dynamic_probe`, `diff_audit_reports`, `get_remediation`. | Calling `audit_model_directory` from Cursor returns validated JSON summary. |
| **P2-4** | Implement MCP Resources & Prompts | P1 | P2-3 | 3 days | Expose `koala://frameworks/{id}` and pre-engineered remediation prompts. | Agents can query framework definitions as read-only context. |
| **P2-5** | Implement Agent Path Confinement Guard | P0 | P2-3 | 2 days | Prevents agent prompt injection from traversing outside active workspace. | Attempting to audit `/etc` or parent folders returns an error without process crash. |

---

## 4. Phase 3: Core Feature Expansion & Pluggable Runtimes (Weeks 7 - 10)

* **Objective:** Expand runtime adapters to Hugging Face, vLLM, and LM Studio, and upgrade dynamic probing with canary mutation.

| Task ID | Task Description | Priority | Dependencies | Effort | Expected Outcome | Acceptance Criteria |
| :---: | :--- | :---: | :---: | :---: | :--- | :--- |
| **P3-1** | Implement Direct Hugging Face Scanner (`hf:repo/model`) | P1 | None | 5 days | Scan HF model cards and configs directly without downloading weights. | `koala audit hf:meta-llama/Llama-3-8B` audits remote repo in < 5 seconds. |
| **P3-2** | Implement Dedicated vLLM & LM Studio Adapters | P1 | None | 3 days | Auto-detect model architecture, quantization, and GPU parameters. | Reports include vLLM server specs and quantization metadata in `target`. |
| **P3-3** | Real-Time Live Terminal Progress Streaming | P1 | None | 3 days | Multi-run dynamic probes display real-time progress bars in terminal. | Rich CLI renders animated probe progress updating after each individual run. |
| **P3-4** | Dynamic Canary Mutation & Paraphrasing | P2 | None | 5 days | Injects paraphrased/encoded canary strings to test advanced leakage. | Probe detects verbatim leaks even when model rephrases injection canaries. |
| **P3-5** | SQLite History Store Implementation | P1 | None | 4 days | Fast, indexed local audit queries and search replacing flat JSON files. | `koala history` lists 1,000 audits in < 50ms via local SQLite database. |

---

## 5. Phase 4: Frontend Reunification & Interactive Dashboard (Weeks 11 - 14)

* **Objective:** Reunite the Next.js 16 / React 19 dashboard with the FastAPI backend into a production-grade monorepo.

| Task ID | Task Description | Priority | Dependencies | Effort | Expected Outcome | Acceptance Criteria |
| :---: | :--- | :---: | :---: | :---: | :--- | :--- |
| **P4-1** | Monorepo Structure Setup (`packages/core` + `apps/web`) | P1 | P1-5 | 3 days | Clean monorepo managed with pnpm workspaces. | Both Python backend and Next.js frontend build and run in parallel. |
| **P4-2** | Generate Type-Safe TypeScript API Client | P1 | P4-1 | 2 days | Auto-generated TypeScript types matching FastAPI Pydantic schemas. | Zero `any` types in Next.js API client; full typing on report models. |
| **P4-3** | Wire Dynamic State in Next.js Dashboard | P1 | P4-2 | 5 days | Replace hardcoded mock data in `overview-page`, `audit-page`, `probes-page`. | Web UI displays live data fetched from `http://localhost:8000/v1/audits`. |
| **P4-4** | Implement SSE Real-Time Audit Streaming | P2 | P4-3 | 4 days | Live probe execution visualized in browser via Server-Sent Events. | Web dashboard shows attacks executing in real time with cinematic timelines. |
| **P4-5** | Interactive Remediation Modal in UI | P2 | P4-3 | 3 days | One-click copyable markdown snippets and step-by-step fix guides. | Clicking "Fix" in UI displays copyable markdown template for missing sections. |

---

## 6. Phase 5: Production Readiness & Enterprise Cloud Bridge (Weeks 15 - 18)

* **Objective:** Prepare KOALA for enterprise multi-tenant deployments and seamless integration into the commercial Bayora cloud platform.

| Task ID | Task Description | Priority | Dependencies | Effort | Expected Outcome | Acceptance Criteria |
| :---: | :--- | :---: | :---: | :---: | :--- | :--- |
| **P5-1** | Turnkey GitHub Action (`DomAiynLabs/koala-action`) | P0 | P3-1 | 4 days | Automated CI/CD compliance gate with PR annotations. | Action fails PR builds when pass rate < 80% and posts SARIF annotations. |
| **P5-2** | Asynchronous Task Queue (FastAPI + Redis + Celery/ARQ) | P1 | None | 6 days | Non-blocking background audit execution with job polling. | `POST /v1/audits` returns HTTP 202; handles 50+ concurrent requests gracefully. |
| **P5-3** | Cryptographic Sigstore Digital Attestation | P2 | None | 4 days | Reports cryptographically signed with developer OIDC identity. | Generated manifest verifiable with `cosign verify-blob`. |
| **P5-4** | Commercial Bayora Cloud Export Webhook | P1 | None | 3 days | One-click export of local audit evidence to Bayora Cloud platform. | Audit report automatically synchronizes to user's Bayora tenant via API. |
| **P5-5** | Multi-Architecture Docker Compose & Helm Charts | P2 | P4-1 | 3 days | One-command enterprise deployment recipe. | `docker compose up` boots FastAPI backend, Next.js web UI, and Redis. |

---

## 7. What NOT to Implement Yet (Deprioritized & Out-of-Scope)

To maintain focus and avoid over-engineering, the following items should **explicitly NOT be built yet**:

| Deprioritized Feature | Justification & Rationale |
| :--- | :--- |
| **Full 113-Article EU AI Act Pack** | The EU AI Act includes dozens of articles regarding notified bodies, member state governance, and post-market monitoring that cannot be evaluated by software. Expanding the pack prematurely would dilute the "Honest Evidence Model" with dozens of unassessable controls. |
| **Heavy Cloud SaaS Multi-Tenancy inside KOALA** | Multi-tenancy, billing, team management, and organization hierarchies belong in the commercial **Bayora** ecosystem, not in open-source KOALA. KOALA must remain lightweight, local-first, and developer-friendly. |
| **Custom Deep-Learning Weight Inspection (Decompilation)** | Scanning raw neural network tensor weights for backdoors requires massive GPU memory and specialized AST decompilers. It would destroy KOALA's ability to run on lightweight developer laptops. |
| **Replacing Jinja2 HTML Reports with React SSR** | The standalone single-file HTML reports generated by `render_html.py` are a beloved, zero-dependency feature. Executives can open them in any browser offline. Never replace them with an app that requires a Node.js server to view. |

