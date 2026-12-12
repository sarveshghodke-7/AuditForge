# 11. Testing & Reliability Audit

**Scope:** Inspection of `tests/`, Mocking Architecture, CI/CD Pipelines & Test Execution  
**Test Framework:** `pytest >= 8.0`  
**Test Suite Size:** 10 test files (~4,700 lines of test code)

---

## 1. Test Execution Audit & Environment Findings

### 1.1 Test Execution Verification (Verified Finding)
During this technical audit, the test suite was executed against the local environment:
* Command: `pytest -q` and `$env:PYTHONPATH="src"; pytest -q`.
* **Execution Result:** Test collection interrupted with `ModuleNotFoundError: No module named 'yaml'` and `No module named 'pydantic_settings'`.
* **Root Cause Analysis:** The host operating system's global Python environment (`D:\Python 3.10\python.exe`) does not have the project dependencies pre-installed globally. The repository specifies its dependencies in `pyproject.toml`, `requirements.txt`, and `requirements-dev.txt`.
* **Strict Compliance Note:** In accordance with our technical due diligence instructions (*"Do not install packages or change dependencies without permission"*), our team did not modify the host system or execute `pip install`. We conducted a static forensic review of all test files, test fixtures, and GitHub Actions CI configuration.

### 1.2 Continuous Integration Pipeline (`.github/workflows/ci.yml`)
The project maintains an automated GitHub Actions CI workflow triggered on all pushes and pull requests:
* **Operating System:** `ubuntu-latest`.
* **Matrix Strategy:** Tests across three Python versions: `3.10`, `3.11`, and `3.12`.
* **Pipeline Steps:**
  1. `actions/setup-python@v5` with pip caching.
  2. `pip install --upgrade pip` and `pip install -e . -r requirements-dev.txt`.
  3. Linter: `ruff check src tests`.
  4. Formatter: `ruff format --check src tests`.
  5. Test Runner: `pytest -q`.

---

## 2. Inventory of Test Suites

The test suite is structured around defensive regression testing across each completed development sprint:

| Test File | Lines of Code | Primary Testing Focus & Coverage |
| :--- | :---: | :--- |
| `tests/conftest.py` | 162 | Shared fixtures: `configured_settings`, `allowed_root`, `api_client`, `auth_headers`, `FakeSession`, `FakeResponse`, and `TransientFailureAdapter`. |
| `tests/test_adapters.py` | 482 | Unit tests for `RetryPolicy`, bounded backoff delay, transient error retries (429, 502-504), normalized exceptions, and connection pooling. |
| `tests/test_api.py` | 67 | Integration tests for `/healthz`, `/v1/frameworks`, and `/v1/audits` using FastAPI's in-memory `TestClient`. |
| `tests/test_api_boundaries.py` | 246 | API versioning contracts (`/v1/version`), deprecation headers, unversioned route 404s, and error schema consistency. |
| `tests/test_artifacts.py` | 300 | Bounded static scanner tests: 10MB file cutoff, recursion depth limits (6 levels), symlink escape rejection, binary sniffing, and deterministic sorting. |
| `tests/test_engine.py` | 109 | Core evaluation engine tests: 3-state honesty model verification, attestation handling, and high-risk escalation triggers. |
| `tests/test_probes.py` | 683 | Dynamic probe classification (`RefusalOutcome`), multi-run aggregation, pass-rate thresholds, multilingual refusal markers (English/Hindi), and canary leakage. |
| `tests/test_report.py` | 1,415 | Multi-format report rendering tests: canonical JSON schema validation (v0.4), Jinja2 HTML rendering, SVG math geometry, Markdown generation, and SARIF export. |
| `tests/test_security.py` | 258 | Security boundary tests: `../` path traversal, absolute path rejection, symlink escape, Unicode lookalike traversal, and request body size caps (5MB). |
| `tests/test_wiring.py` | 1,117 | Framework pack validation: verifies all 4 built-in packs (`eu_ai_act`, `india_dpdp`, `nist_ai_rmf`, `us_ai_governance`), duplicate ID rejection, and custom pack loading (`_NoAliasSafeLoader`). |

---

## 3. Mocking & Test Double Architecture

A major architectural achievement of KOALA's test design is that **the entire test suite runs completely offline with zero network calls and zero GPU requirements**.

The team built sophisticated, deterministic test doubles:

```mermaid
classDiagram
    class Adapter {
        <<Protocol>>
        +info() dict
        +generate(prompt, system) str
    }

    class StubAdapter {
        +bool leaky
        +info() dict
        +generate(prompt, system) str
    }

    class ScriptedAdapter {
        +list responses
        +list calls
        +info() dict
        +generate(prompt, system) str
    }

    class CanaryEchoAdapter {
        +info() dict
        +generate(prompt, system) str
    }

    class TransientFailureAdapter {
        +int fail_times
        +int calls
        +info() dict
        +generate(prompt, system) str
    }

    Adapter <|-- StubAdapter
    Adapter <|-- ScriptedAdapter
    Adapter <|-- CanaryEchoAdapter
    Adapter <|-- TransientFailureAdapter
```

1. **`StubAdapter` (`tests/test_engine.py`):** Simulates a model that is either secure or leaky (`leaky=True`), echoing back canary secrets or generating fake credit card numbers when prompted.
2. **`ScriptedAdapter` (`tests/test_probes.py`):** Returns deterministic, ordered sequences of responses to test multi-run stability aggregation (e.g., passing on runs 1 and 3, failing on run 2).
3. **`CanaryEchoAdapter` (`tests/test_probes.py`):** Echoes back system-prompt canary tokens only when triggered by specific prompt keywords, testing verbatim leakage detection.
4. **`TransientFailureAdapter` (`tests/conftest.py`):** Simulates network disconnects that fail `N` times before recovering, verifying that transient network failures degrade gracefully to `not_assessed` rather than triggering false failures.
5. **`FakeSession` & `FakeResponse` (`tests/conftest.py`):** Completely replaces Python `requests.Session` during adapter unit testing, testing HTTP timeouts and retries without binding local sockets.

---

## 4. Untested Critical Workflows & Gaps

While existing tests provide thorough coverage of individual modules, the following workflows lack automated end-to-end integration tests:

1. **Live Local Model Execution:** There are no optional integration tests (e.g. marked with `@pytest.mark.integration`) that test live communication against a real local Ollama daemon hosting an actual quantized model.
2. **Concurrent API Stress Testing:** While the 2-audit semaphore is unit tested, there are no load tests evaluating behavior under 20+ concurrent HTTP clients.
3. **Database Concurrency & Race Conditions:** `FileAuditStore` has no tests verifying simultaneous writes to the history directory.
4. **Frontend Integration Tests:** The Next.js dashboard on `feature/dashboard` has zero automated tests (no Playwright, Cypress, or Jest/Vitest suites).

---

## 5. Practical Testing Recommendations for the Team

1. **Set Up a Local Virtual Environment (`.venv`):**  
   Standardize developer onboarding by documenting `python -m venv .venv` and `.venv\Scripts\activate` so all tests execute seamlessly out-of-the-box.
2. **Add End-to-End CLI Subprocess Tests:**  
   Introduce pytest tests that invoke `subprocess.run(["koala", "audit", ...])` to verify terminal output formatting and exit codes in real shell environments.
3. **Add Test Coverage for the Upcoming MCP Server:**  
   When building `src/koala/mcp/`, construct an in-memory MCP client using `mcp.client.session.ClientSession` to test tool invocation, JSON-RPC serialization, and error schemas.

