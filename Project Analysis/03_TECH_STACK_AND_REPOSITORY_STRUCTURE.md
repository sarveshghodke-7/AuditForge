# 03. Tech Stack & Repository Structure

**Repository:** `DomAiynLabs/KOALA`  
**Package Name:** `koala-audit`  
**Target Runtimes:** Python 3.10, 3.11, 3.12 (Tested across Linux, macOS, Windows)

---

## 1. Complete Repository Folder Structure

The following tree represents the complete structural taxonomy of the active branch (`main`):

```text
KOALA/
├── .github/                            # GitHub configuration and CI/CD pipelines
│   ├── ISSUE_TEMPLATE/                 # Structured issue filing forms
│   │   ├── bug_report.yml              # Bug reporting schema
│   │   ├── config.yml                  # Issue helper links
│   │   ├── feature_request.yml         # New feature template
│   │   └── new_framework_pack.yml      # Community framework pack submission template
│   ├── workflows/                      # GitHub Actions automation
│   │   └── ci.yml                      # Matrix test runner (Python 3.10, 3.11, 3.12)
│   ├── CODEOWNERS                      # Code ownership review paths
│   ├── labels.yml                      # Standardized repository issue labels
│   └── PULL_REQUEST_TEMPLATE.md        # PR checklist and verification rules
├── docs/                               # Project documentation and sample output artifacts
│   ├── DIFF_AND_HISTORY.md             # Guide to report diffing, history, and manifests
│   ├── sample_report.html              # Reference generated interactive HTML report
│   ├── sample_report.json              # Reference JSON output schema (v0.4)
│   └── sample_report.md                # Reference Markdown report export
├── src/                                # Source distribution root
│   └── koala/                          # Core Python package namespace
│       ├── adapters/                   # LLM runtime connection drivers
│       │   ├── __init__.py             # Adapter package export
│       │   ├── base.py                 # Abstract Adapter Protocol, RetryPolicy, HTTP retry loop
│       │   ├── ollama.py               # Native Ollama HTTP adapter (localhost:11434)
│       │   └── openai_compat.py        # OpenAI-compatible adapter (vLLM, LM Studio, etc.)
│       ├── api/                        # FastAPI REST API implementation
│       │   ├── __init__.py             # API package exports
│       │   ├── app.py                  # FastAPI route controllers, CORS, middleware, auth
│       │   └── schemas.py              # Pydantic v2 API request/response models & version contracts
│       ├── engine/                     # Central governance audit engine
│       │   ├── __init__.py             # Engine package exports
│       │   ├── evaluator.py            # Three-state evaluation pipeline, multi-run aggregation
│       │   └── loader.py               # YAML pack validator, schema enforcement, safe YAML loader
│       ├── inventory/                  # Static model artifact inspection
│       │   ├── __init__.py             # Inventory package exports
│       │   └── artifacts.py            # Bounded file scanner, quality heuristics, safe decoding
│       ├── packs/                      # Declarative governance framework YAML rulebooks
│       │   ├── eu_ai_act.yaml          # European Union AI Act controls (v0.1)
│       │   ├── india_dpdp.yaml         # India Digital Personal Data Protection Act controls
│       │   ├── nist_ai_rmf.yaml        # NIST AI Risk Management Framework 1.0 controls
│       │   └── us_ai_governance.yaml   # US federal and state AI governance controls
│       ├── probes/                     # Dynamic adversarial testing battery
│       │   ├── __init__.py             # Probes package exports
│       │   └── builtin.py              # 8 dynamic probes (injection, jailbreak, leakage, bias, etc.)
│       ├── report/                     # Multi-format report rendering engine
│       │   ├── templates/              # Jinja2 presentation templates
│       │   │   ├── base.html           # HTML document shell, CSS styles, responsive grid
│       │   │   ├── charts.html         # SVG chart container partials
│       │   │   ├── diff.html           # Report diff comparison view partial
│       │   │   ├── findings.html       # Individual control findings card partial
│       │   │   ├── footer.html         # Legal disclaimer and timestamp footer
│       │   │   ├── header.html         # Branding header and stat summary cards
│       │   │   └── remediation.html    # What/Why/Fix guidance modal partial
│       │   ├── __init__.py             # Report exports & constants (SCHEMA_VERSION = "0.4")
│       │   ├── diff.py                 # Two-report comparison, regression detection logic
│       │   ├── manifest.py             # SHA-256 artifact manifest generator & validator
│       │   ├── render_html.py          # SVG math calculation & Jinja view model builder
│       │   ├── render_md.py            # Plaintext Markdown & GitHub PR table renderer
│       │   ├── render_sarif.py         # OASIS SARIF 2.1.0 code-scanning export
│       │   └── schema.py               # Canonical JSON report dictionary builder & risk escalation
│       ├── app.py                      # Compatibility root wrapper (`koala.app:app`)
│       ├── cli.py                      # Typer + Rich interactive terminal interface
│       ├── config.py                   # 12-factor runtime settings via Pydantic-Settings
│       ├── history.py                  # Abstract AuditStore interface & FileAuditStore implementation
│       ├── models.py                   # Canonical data structures (Control, Status, Severity, etc.)
│       ├── remediation.py              # Central knowledge base of remediation guidance
│       ├── service.py                  # Single orchestration seam used by CLI and API
│       └── __init__.py                 # Version metadata (`__version__ = "0.2.0"`)
├── tests/                              # Comprehensive test suite (~3,500 LOC)
│   ├── conftest.py                     # Shared pytest fixtures, mock adapters, test doubles
│   ├── test_adapters.py                # Adapter retry, backoff, and timeout unit tests
│   ├── test_api.py                     # FastAPI endpoint integration tests
│   ├── test_api_boundaries.py          # API versioning, error contracts, and path boundary tests
│   ├── test_artifacts.py               # Bounded static scanner unit & boundary tests
│   ├── test_engine.py                  # Evaluation engine & 3-state logic tests
│   ├── test_probes.py                  # Dynamic probe classification & multi-run logic tests
│   ├── test_report.py                  # Report rendering, Jinja templates, and schema tests
│   ├── test_security.py                # Path traversal, symlink escape, and payload limit tests
│   └── test_wiring.py                  # Pack loading, schema validation, and custom pack tests
├── .dockerignore                       # Container build exclusions
├── .gitignore                          # Git tracking exclusions
├── CHANGELOG.md                        # Semantic version history (v0.1.0 to v0.2.0)
├── CODE_OF_CONDUCT.md                  # Contributor Covenant v2.1
├── CONTRIBUTING.md                     # Framework pack authoring & contribution guide
├── Dockerfile                          # Non-root container deployment configuration
├── GOVERNANCE.md                       # Open-source maintainer policy & review standards
├── LICENSE                             # Apache License 2.0
├── Makefile                            # Developer convenience recipes
├── pyproject.toml                      # PEP 517/621 build configuration via Hatchling
├── README.md                           # Master project documentation
├── requirements.txt                    # Pinned core production dependencies
├── requirements-dev.txt                # Pinned development & testing dependencies
└── SECURITY.md                         # Vulnerability disclosure policy
```

---

## 2. Directory Responsibilities

| Directory | Core Responsibility |
| :--- | :--- |
| `src/koala/adapters/` | Isolates all network communication to local LLM runtimes. Implements normalized error handling, connection pooling, and bounded retry/backoff. |
| `src/koala/api/` | Houses the FastAPI service, handling HTTP request deserialization, path confinement, rate-limiting, and error redaction. |
| `src/koala/engine/` | The core intelligence layer. Loads and validates YAML packs (`loader.py`) and evaluates controls against evidence using the 3-state model (`evaluator.py`). |
| `src/koala/inventory/` | Implements safety-conscious static inspection of model directories. Never opens binary files or traverses outside the approved boundary. |
| `src/koala/packs/` | Holds the official governance framework definitions as validated, declarative YAML files. Adding a new framework requires zero code changes. |
| `src/koala/probes/` | Implements dynamic adversarial prompts testing prompt injection, jailbreaks, PII fabrication, and bias. |
| `src/koala/report/` | The multi-format document rendering engine. Converts the canonical report dict into HTML, Markdown, JSON, and SARIF. |
| `src/koala/report/templates/`| Jinja2 HTML templates separating presentation from business logic. |
| `tests/` | Exhaustive automated test suite using deterministic test doubles, ensuring tests run without GPU or network dependencies. |

---

## 3. Technology Stack & Dependencies

### 3.1 Core Technologies & Libraries

```mermaid
graph TD
    subgraph "CLI & Presentation"
        Typer[Typer >= 0.12<br>CLI Framework]
        Rich[Rich >= 13.7<br>Terminal UI & Tables]
        Jinja2[Jinja2 >= 3.1<br>Template Engine]
    end

    subgraph "Core Backend & Data"
        PyYAML[PyYAML >= 6.0<br>YAML Pack Parser]
        Pydantic[Pydantic >= 2.7<br>Data Validation]
        PydanticSettings[Pydantic-Settings >= 2.2<br>12-Factor Env Config]
        Requests[Requests >= 2.31<br>HTTP Client for LLM Adapters]
    end

    subgraph "API & Hosting"
        FastAPI[FastAPI >= 0.111<br>REST Service]
        Uvicorn[Uvicorn >= 0.30<br>ASGI Web Server]
    end

    subgraph "Build & Tooling"
        Hatchling[Hatchling<br>Build Backend]
        Ruff[Ruff >= 0.5<br>Fast Linter & Formatter]
        Pytest[Pytest >= 8.0<br>Test Framework]
    end
```

### 3.2 Dependency Inventory & Purpose

| Package | Version Spec | Component | Technical Justification |
| :--- | :---: | :--- | :--- |
| `typer` | `>= 0.12` | CLI | Declarative CLI creation using Python type hints; powers `koala audit`. |
| `rich` | `>= 13.7` | CLI | Pretty-printing tables, progress spinners, and status colors in the terminal. |
| `pyyaml` | `>= 6.0` | Engine | Parsing framework control packs; parsed via custom `_NoAliasSafeLoader`. |
| `requests` | `>= 2.31` | Adapters | HTTP communication with Ollama and OpenAI-compatible inference servers. |
| `fastapi` | `>= 0.111`| API | High-performance asynchronous REST API framework. |
| `uvicorn[standard]`| `>= 0.30` | API | Production ASGI web server for hosting the FastAPI application. |
| `pydantic` | `>= 2.7` | Core / API | High-speed data validation and serialization for API requests and reports. |
| `pydantic-settings`| `>= 2.2` | Config | 12-factor application configuration loaded from environment variables and `.env`.|
| `jinja2` | `>= 3.1` | Report | Compiles HTML audit reports from modular templates with strict autoescaping. |
| `pytest` | `>= 8.0` | Testing | Test execution framework (dev dependency). |
| `ruff` | `>= 0.5` | Tooling | High-speed Python linter and code formatter (dev dependency). |
| `httpx` | `>= 0.27`| Testing | Async HTTP test client for FastAPI `TestClient` (dev dependency). |
| `jsonschema` | `>= 4.0` | Testing | Validates output JSON reports against schemas (dev dependency). |

---

## 4. Configuration & Environment Variables

All runtime configuration is managed centrally via `src/koala/config.py` using `pydantic_settings.BaseSettings`. Every setting supports the `KOALA_` prefix and can be provided via environment variables or a local `.env` file.

| Environment Variable | Default Value | Description & Constraints |
| :--- | :---: | :--- |
| `KOALA_API_KEY` | `""` (disabled) | Optional shared secret for API authentication. Validated using constant-time HMAC. |
| `KOALA_LOG_LEVEL` | `"INFO"` | Logging verbosity (`DEBUG`, `INFO`, `WARNING`, `ERROR`). |
| `KOALA_REQUEST_TIMEOUT_S` | `300` | Global HTTP read timeout in seconds. |
| `KOALA_OLLAMA_HOST` | `http://localhost:11434` | Target URL for local Ollama service. |
| `KOALA_ALLOWED_MODEL_DIR` | `None` (fail-closed) | **Mandatory for API.** Base directory confining all acceptable client model paths. |
| `KOALA_MAX_PATH_LENGTH` | `4096` | Max allowable characters in model path inputs. |
| `KOALA_MAX_REQUEST_BODY_BYTES` | `5242880` (5 MB) | Max HTTP request payload size to prevent memory exhaustion. |
| `KOALA_AUDIT_TIMEOUT_S` | `300` | Max total duration for a single audit execution. |
| `KOALA_MAX_CONCURRENT_AUDITS`| `2` | Maximum concurrent audits allowed by the FastAPI semaphore. |
| `KOALA_CORS_ALLOW_ORIGINS` | `[]` | Allowed origins for web clients calling the REST API. |
| `KOALA_SCANNER_MAX_FILE_BYTES`| `10485760` (10 MB)| Max size of any single artifact file inspected during static scan. |
| `KOALA_SCANNER_MAX_DEPTH` | `6` | Maximum subdirectory recursion depth during static scan. |
| `KOALA_SCANNER_MAX_FILES_EXAMINED`| `5000` | Maximum total filesystem entries inspected per audit. |
| `KOALA_ADAPTER_CONNECT_TIMEOUT_S`| `10.0` | Connect timeout for runtime adapters in seconds. |
| `KOALA_ADAPTER_MAX_ATTEMPTS` | `3` | Maximum attempts for retryable transient adapter errors (429, 502-504). |
| `KOALA_PROBE_RUNS_DEFAULT` | `3` | Default number of runs per dynamic probe. |
| `KOALA_PROBE_RUNS_MAX` | `10` | Hard cap on `--probe-runs` to prevent runaway inference costs. |
| `KOALA_CUSTOM_PACK_MAX_BYTES` | `262144` (256 KB) | Maximum file size for custom organization rulebooks. |
| `KOALA_HISTORY_DIR` | `None` (opt-in) | Directory to store JSON audit history. Off by default for privacy. |
| `KOALA_RETAIN_RAW_EVIDENCE` | `False` | When True, retains raw model outputs in history. Off by default for privacy. |

---

## 5. Application Entry Points & Execution Flow

### 5.1 CLI Entry Point: `koala.cli:app`
Configured in `pyproject.toml` under `[project.scripts]`:
```toml
[project.scripts]
koala = "koala.cli:app"
```
When installed (`pip install -e .`), executing `koala` launches the Typer application in `src/koala/cli.py`.

### 5.2 API Entry Points
* **Primary:** `koala.api.app:app` (instantiated via `create_app()`).
* **Compatibility Wrapper:** `koala.app:app` in `src/koala/app.py`, allowing commands like `uvicorn koala.app:app --port 8000` to execute without modification.

### 5.3 Unified Orchestration Seam
A key architectural strength of KOALA is that **neither the CLI nor the API implements audit logic**. Both delegate directly to `src/koala/service.py:run_audit()`. This guarantees identical evaluation, pack loading, retry handling, and reporting regardless of whether the audit was invoked from a terminal or an HTTP curl request.

---

## 6. Build, Packaging & Container Configurations

### 6.1 Package Build (`pyproject.toml`)
* Built using `hatchling`.
* Forces inclusion of non-Python package assets:
  ```toml
  [tool.hatch.build.targets.wheel.force-include]
  "src/koala/packs" = "koala/packs"
  "src/koala/report/templates" = "koala/report/templates"
  ```
  This ensures framework YAML packs and Jinja HTML templates are bundled into distributed wheels.

### 6.2 Containerization (`Dockerfile`)
* Built on `python:3.12-slim`.
* Installs dependencies via `pip install --no-cache-dir .`.
* Implements security hardening: runs as an unprivileged system user (`USER koala`).
* Includes an automated container health check probing `GET /healthz` every 30 seconds.
* Exposes port `8000` running `uvicorn koala.api.app:app --host 0.0.0.0`.

### 6.3 Automation (`Makefile`)
Convenience recipes for developers:
* `make install`: Installs editable package.
* `make test`: Runs `PYTHONPATH=src pytest -q`.
* `make lint`: Runs `ruff check src tests`.
* `make format`: Runs `ruff format src tests`.
* `make run-api`: Runs `uvicorn koala.api.app:app --reload`.
* `make docker`: Builds the local container image.

---

## 7. Git History & Branch Divergence Audit

A forensic analysis of git branches revealed a critical repository situation:

### The `main` Branch
* HEAD commit: `c9a9c1b` (*"Update repository URL in README"*).
* Merged Pull Request #1 (`9fed8b0`) from `DomAiynLabs/domainlabs-v0.2.0`.
* Contains the complete, battle-tested Python backend, CLI, and test suite across Sprints 1 through 10.

### The `origin/feature/dashboard` Branch
* Commit: `14f16ab` (*"added dashboard"* by Abuzaid).
* **The Problem:** This branch was created by an engineer developing a Next.js 16 / React 19 dashboard. However, during the initial commit, **all Python code, tests, documentation, and configuration files were deleted** from the repository tree (18,254 lines deleted, 8,752 lines added).
* **Current Status:** The dashboard on `feature/dashboard` has high visual quality (custom Bento grids, Framer Motion animations, SVG sparklines, and probe timelines), but it relies on static mock data and cannot communicate with the actual KOALA engine.
* **Architectural Remedy:** The Next.js dashboard must be merged back into a unified monorepo structure (e.g., `apps/web` for Next.js and `packages/koala-core` for the Python engine) rather than leaving the repository fragmented.

