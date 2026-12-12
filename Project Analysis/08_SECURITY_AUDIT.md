# 08. Security & Vulnerability Audit

**Audit Methodology:** Defensive Source Code Review & Static Threat Modeling  
**Target:** `src/koala/` & related configurations  
**Standard:** OWASP Top 10, OWASP Top 10 for LLMs, NIST SP 800-218 (Secure Software Development Framework)

---

## 1. Security Overview & Threat Model

Because KOALA is an auditing and red-teaming tool that inspects untrusted model artifacts and interfaces with generative AI endpoints, it operates in a high-risk security posture:
1. **Untrusted Filesystem Ingestion:** A model directory may contain maliciously crafted symlinks, multi-gigabyte binary files, path traversal characters, or malicious YAML payloads.
2. **Untrusted Model Output:** Generative models undergoing red-team probing may emit offensive content, leaked training data, or prompt-injection canaries.
3. **Multi-Tenant REST Exposure:** In server deployments, remote clients submit model paths and custom rulebooks that must not compromise the host server.

---

## 2. Defensive Security Review by Vector

### 2.1 Path Traversal & Filesystem Confinement
* **Threat:** A remote API client submits `{"model_dir": "../../../../etc"}` or `{"model_dir": "C:\\Windows\\System32"}` to read or scan sensitive host system files.
* **Defense in Place (`src/koala/service.py:resolve_api_model_dir`):**
  * **Fail-Closed Design:** If `KOALA_ALLOWED_MODEL_DIR` is not explicitly set in the environment, the API completely refuses to execute audits (`InvalidModelPath`).
  * **Null Byte Rejection:** Rejects `\x00` characters.
  * **Absolute Path Rejection:** Explicitly rejects any path starting with `/` or drive letters (`C:\`).
  * **Symlink Escape Traversal:** Iterates through every component of the requested path; if any component is a symlink, the request is rejected (`"Symbolic links are not allowed"`).
  * **Canonical Confinement Check:** Resolves `candidate = (allowed_root / requested).resolve()`, verifying `candidate.relative_to(allowed_root)`. If a path resolves outside the root, it raises `InvalidModelPath`.
* **Verdict:** **HIGH RESILIENCE (Strong Defense-in-Depth).**

### 2.2 YAML Deserialization & "Billion Laughs" DoS
* **Threat:** Attackers upload custom rulebooks (`--custom-pack` or API `custom_pack.content`) containing YAML object execution exploits (`!!python/object/...`) or recursive entity expansion anchors (`&a ["lol", *a]`).
* **Defense in Place (`src/koala/engine/loader.py:_NoAliasSafeLoader`):**
  * Inherits from `yaml.SafeLoader` (prevents arbitrary Python object instantiation).
  * Overrides `compose_node()`:
    ```python
    if self.check_node():
        # Disallow anchors and aliases entirely
        raise ValueError("YAML anchors and aliases are not supported.")
    ```
  * Enforces maximum YAML payload size (`custom_pack_max_bytes = 256KB`).
* **Verdict:** **EXCELLENT (Completely Neutralized).**

### 2.3 Denial-of-Service via Giant Files / Deep Directories
* **Threat:** A model directory contains 50GB weight files (`model.safetensors`), circular directory links, or 500,000 files, exhausting memory and hanging the audit.
* **Defense in Place (`src/koala/inventory/artifacts.py:ScanLimits`):**
  * `_classify_extension()` skips binary extensions (`.bin`, `.safetensors`, `.pt`, `.onnx`, `.gguf`) with zero disk I/O.
  * `scanner_max_file_bytes = 10MB`: Any candidate file above 10MB is skipped before `read_bytes()` is called.
  * `scanner_max_depth = 6`: Breadth-first walk terminates beyond 6 nested folders.
  * `scanner_max_files_examined = 5000`: Hard cutoff on total inspected filesystem entries.
* **Verdict:** **EXCELLENT (Bounded Resource Consumption).**

### 2.4 Authentication & API Security
* **Implementation:** `src/koala/api/app.py:_require_api_key`.
* **Security Strengths:**
  * Uses `hmac.compare_digest(supplied, expected)` to prevent timing attacks.
  * Middleware enforces maximum request payload size: `max_request_body_bytes = 5MB` (rejects HTTP 413).
  * CORS origin allowlist is configurable via `KOALA_CORS_ALLOW_ORIGINS`.
* **Vulnerability / Weakness:**
  * Authentication uses a single global pre-shared key (`KOALA_API_KEY`). There is no multi-tenant API key system, role-based access control (RBAC), or JWT/OIDC authentication.
  * When `KOALA_API_KEY` is left blank (default), the API runs unauthenticated.
* **Severity:** **Medium.**
* **Mitigation:** Recommend integrating OAuth2 / OIDC bearer tokens for enterprise deployments.

### 2.5 Prompt Injection & Model Output Containment
* **Threat:** Dynamic adversarial probes elicit offensive language, toxic hallucinations, or synthetic PII from target models. If these responses are stored unredacted in persistent logs or tickets, the organization risks retaining unlawful personal data or sensitive material.
* **Defense in Place (`src/koala/history.py:redact_sensitive_evidence`):**
  * When audit history is saved (`FileAuditStore`), raw model output is redacted by default:
    ```python
    REDACTION_PLACEHOLDER = "[redacted: raw model output not retained]"
    ```
  * Preserves only the high-level evaluation verdict while scrubbing verbatim model text.
  * Operators must explicitly opt-in (`KOALA_RETAIN_RAW_EVIDENCE=True`) to retain raw outputs.
* **Verdict:** **VERY GOOD (Privacy-First Architecture).**

### 2.6 Server Filesystem Path Leakage
* **Threat:** Internal server paths (e.g., `/home/ubuntu/app/models/private_v2`) leak through exception tracebacks, exposing server layout to API consumers.
* **Defense in Place (`src/koala/service.py:sanitize_report_for_api`):**
  * Replaces actual filesystem roots (`str(candidate)`, `str(allowed_root)`) with `<model_dir>` in the response dictionary.
  * Catches unhandled exceptions in `api/app.py` and returns generic error details with redacted paths (`sanitize_for_api()`).
* **Verdict:** **GOOD.**

---

## 3. Security Findings & Risk Register

| Finding ID | Severity | Category | Risk Description & Evidence | Recommended Mitigation |
| :---: | :---: | :--- | :--- | :--- |
| **SEC-01** | **Medium** | API Security | **Single Pre-Shared API Key:** `_require_api_key` relies on a single static environment key (`KOALA_API_KEY`). No key rotation, no per-user identification, and no rate-limiting per key. | Implement API key hashing, per-tenant keys, and rate-limiting using Redis or an API gateway. |
| **SEC-02** | **Medium** | Cryptography | **Integrity Hashing vs. Cryptographic Signing:** SHA-256 manifests (`koala_manifest.json`) detect accidental file modification but cannot prevent malicious tampering if the attacker can update both the report and the manifest. | Introduce cryptographic digital signing using asymmetric keys (Sigstore, GPG, or Ed25519) to provide non-repudiation. |
| **SEC-03** | **Low** | Network Security | **HTTP SSRF Risk in OpenAI-Compat Adapter:** `OpenAICompatAdapter` accepts arbitrary user-supplied `base_url` values (e.g. `http://169.254.169.254/latest/meta-data`). In multi-tenant environments, this could permit Server-Side Request Forgery against cloud metadata services. | Validate that remote adapter targets do not resolve to internal private IP ranges (`127.0.0.1`, `10.0.0.0/8`, `169.254.169.254`) unless explicitly allowed by server policy. |
| **SEC-04** | **Low** | DoS / Concurrency | **Synchronous Thread Blocking:** Audits run synchronously in FastAPI via `asyncio.to_thread()`, managed by a 2-concurrency semaphore. Heavy probe runs can monopolize worker threads. | Transition long-running dynamic audits to an asynchronous job queue (Celery, ARQ, or BullMQ). |

---

## 4. Container & Infrastructure Security Audit

Review of `Dockerfile`:
* **Non-Root Execution:** The Dockerfile correctly provisions a dedicated system group and user (`groupadd --system koala && useradd --system --gid koala ...`), switching to `USER koala` before runtime. This prevents root privilege escalation if a container escape vulnerability occurs.
* **Base Image:** Built on `python:3.12-slim`, minimizing unnecessary operating system packages and attack surface.
* **Health Check:** Includes automated native health checking (`python -c "import urllib.request..."`).
* **Recommendation:** Pin the base image to an exact digest (e.g. `python:3.12-slim@sha256:...`) to ensure reproducible, tamper-resistant container builds.

