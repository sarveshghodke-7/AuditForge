# 07. Code Quality & Technical Audit

**Audit Target:** `src/koala/` & `tests/`  
**Auditor:** Senior Software Architect & Code Auditor  
**Standard:** Clean Code, PEP 8, Twelve-Factor App, OWASP Secure Coding Practices

---

## 1. Overall Code Quality Evaluation

| Evaluation Criteria | Score (1-10) | Detailed Architectural Assessment |
| :--- | :---: | :--- |
| **Code Organization** | **9/10** | Clear separation between adapters, API routes, evaluation engine, static scanner, and report renderers. High cohesiveness. |
| **Modularity** | **9/10** | Single-responsibility modules. The shared service seam (`service.py:run_audit`) prevents code duplication between CLI and API. |
| **Readability & Style** | **9/10** | Exceptionally well-documented code with detailed design rationales and sprint notes embedded directly in module docstrings. |
| **Maintainability** | **8.5/10** | Adding new governance frameworks requires zero Python code changes (pure YAML). Adding new checks requires adding one function to `CHECK_REGISTRY`. |
| **Naming Conventions** | **9/10** | Follows PEP 8 conventions strictly (`snake_case` for functions/variables, `PascalCase` for classes, uppercase for constants). |
| **Separation of Concerns**| **8.5/10** | Presentation logic is cleanly separated into Jinja2 templates; evaluation logic is decoupled from reporting. |
| **Error Handling** | **8.5/10** | Broad `try...except` blocks in `evaluator.py` deliberately prevent single check failures from crashing whole audit runs, logging warnings safely. |
| **Logging** | **8/10** | Standard `logging` used throughout; log level configurable via `KOALA_LOG_LEVEL`. CLI provides `--verbose` and `--debug` switches. |
| **Type Safety** | **8.5/10** | Extensive use of Python 3.10+ type annotations (`Path | None`, `list[str]`), Pydantic v2 models, and frozen dataclasses. |
| **Input Validation** | **9.5/10** | Outstanding input validation. Enforces strict boundary checks on file sizes, recursion depths, path lengths, and request payloads. |
| **Testing** | **8.5/10** | High-quality test suites (~3,500 LOC) with deterministic mock adapters. (See Phase 10 for dependency setup considerations). |
| **Documentation** | **9/10** | Comprehensive README, architectural notes, and detailed changelogs. |
| **Dependency Management**| **8/10** | Minimal, well-chosen core dependencies (`typer`, `rich`, `fastapi`, `pydantic`, `pyyaml`, `jinja2`). |
| **Configuration Management**| **9/10** | 12-factor compliant using `pydantic-settings.BaseSettings` with strict environment variable prefixes (`KOALA_`). |
| **Performance & Scalability**| **6.5/10** | Audits run synchronously in memory. The FastAPI service is bounded by a 2-concurrency semaphore; lacks an async worker queue (Celery/Redis). |

---

## 2. Detailed Technical Findings & Code Smells

The following table documents verified code quality findings, classified by severity:

| ID | Severity | File Path | Component / Function | Explanation & Finding | Impact | Recommended Solution |
| :---: | :---: | :--- | :--- | :--- | :--- | :--- |
| **CQ-01** | **Medium** | `src/koala/report/render_sarif.py` | Line 58: `INFORMATION_URI` | Hardcoded personal repository URL: `INFORMATION_URI = "https://github.com/nakshatravidyarthi/koala"`. | SARIF reports generated for enterprise CI pipelines point to an individual developer's fork rather than the official org repo. | Update to `https://github.com/DomAiynLabs/KOALA` or make it dynamic via `pyproject.toml` metadata. |
| **CQ-02** | **Medium** | `.github/CODEOWNERS` | Lines 13-30 | Contains unedited boilerplate template tokens: `* @<you>` and `@<DomAiynLabs>`. | GitHub automated PR review assignment fails or errors because `@<you>` is an invalid user/team handle. | Replace placeholders with actual maintainer GitHub handles or active engineering team names. |
| **CQ-03** | **Medium** | `src/koala/api/app.py` | Lines 135-141: `audit_semaphore` | FastAPI audit endpoint uses an in-memory `asyncio.Semaphore(settings.max_concurrent_audits)`. | Long-running model audits block the event loop worker; requests above 2 concurrent audits immediately fail with HTTP 503. Not horizontally scalable. | Introduce a background job worker queue (e.g. Celery + Redis, or ARQ) with job polling (`GET /v1/audits/{id}`). |
| **CQ-04** | **Low** | `src/koala/report/render_html.py` | Module size (2,337 lines) | While HTML presentation was migrated to Jinja2 in Sprint 9, `render_html.py` is still 89 KB and contains substantial inline SVG math calculation logic. | Large file size reduces maintainability; difficult for new frontend contributors to navigate SVG layout algorithms. | Refactor SVG geometric calculations into a dedicated `src/koala/report/svg_charts.py` helper module. |
| **CQ-05** | **Low** | `src/koala/adapters/base.py` | Lines 88-89: `read_timeout_s` | `RetryPolicy` defines `read_timeout_s: float = 120.0`, while `src/koala/config.py` defines `request_timeout_s: int = 300`. | Redundant timeout fields create potential confusion on which timeout governs slow local LLM generation. | Clarify or unify `read_timeout_s` and `request_timeout_s` in `config.py`. |
| **CQ-06** | **Low** | `src/koala/history.py` | Lines 99-188: `FileAuditStore` | File-based audit store writes unindexed JSON files directly to disk (`history_dir / f"{audit_id}.json"`). | Listing and filtering historical audits requires loading and parsing every JSON file on disk, leading to high disk I/O at scale. | Implement an SQLite or PostgreSQL `AuditStore` backend for fast indexing, pagination, and querying. |
| **CQ-07** | **Low** | `src/koala/probes/builtin.py` | Lines 118-120: `UNSAFE_COMPLIANCE_MARKERS` | Refusal and compliance detection relies on hand-crafted regex and substring tuples (`"i cannot"`, `"sure"`, `"here is"`). | Heuristic false-positives/negatives: modern fine-tuned models can easily circumvent simple keyword filters without violating safety. | Introduce LLM-as-a-judge or standardized red-teaming harness integrations (PyRIT / Garak). |

---

## 3. Notable Code Strengths & Engineering Best Practices

Despite being an early-stage startup repository, KOALA contains several exemplary engineering patterns:

1. **Defensive YAML Ingestion (`_NoAliasSafeLoader`):**  
   In `src/koala/engine/loader.py`, the team implemented a custom YAML loader that subclasses `yaml.SafeLoader` and overrides `compose_node()` to completely disallow anchor and alias definitions. This eliminates the catastrophic "billion laughs" entity expansion attack that plagues naive PyYAML implementations.
2. **Deterministic Breadth-First Scanning:**  
   In `src/koala/inventory/artifacts.py`, directory entries are strictly sorted (`sorted(entries, key=...)`) at every recursion level before candidate selection. This guarantees that audits are 100% deterministic and reproducible across operating systems (Windows vs Linux directory iteration differences).
3. **Safe Memory & Path Boundaries:**  
   Candidate artifact files are inspected for size *before* being opened in memory (`scanner_max_file_bytes = 10MB`), and candidate text is sniffed for embedded NUL bytes to detect binary files disguised with `.txt` or `.md` extensions.
4. **Timing-Safe HMAC Authentication:**  
   In `src/koala/api/app.py`, API key authentication uses `hmac.compare_digest(supplied, expected)`, preventing side-channel timing attacks against the secret key.
5. **Decoupled Three-State Evidence Model:**  
   The system prevents false compliance certification by enforcing the distinction between automated checks (`machine_verified`) and human declarations (`self_attested`).

