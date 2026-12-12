# 10. Database & REST API Analysis

**Product:** Koala (`koala-audit` v0.2.0)  
**Backend:** FastAPI 0.111+ & Pydantic v2  
**Storage Architecture:** Abstract Protocol with Local JSON Filesystem Implementation

---

## 1. Storage & Database Architecture Analysis

### 1.1 Current Implementation: `FileAuditStore`
In KOALA v0.2.0, data persistence is handled by `src/koala/history.py`. The system defines an abstract Python Protocol:

```python
@runtime_checkable
class AuditStore(Protocol):
    def save(self, report: dict) -> str: ...
    def load(self, audit_id: str) -> dict: ...
    def list_audits(self, limit: int = 50) -> list[dict]: ...
```

The sole concrete implementation provided is `FileAuditStore`:
* **Storage Location:** Controlled by `KOALA_HISTORY_DIR` (or `--history-dir` in the CLI). If unset, history storage is completely disabled.
* **Mechanism:** Saves each audit as an individual JSON file: `history_dir / f"{audit_id}.json"`.
* **Metadata Indexing:** `list_audits()` discovers audits by iterating over `history_dir.glob("*.json")`, opening every file, parsing the JSON, extracting summary fields (`audit_id`, `created_at`, `frameworks`, `summary`), and sorting them in reverse chronological order in memory.

### 1.2 Storage Limitations & Risks
1. **Unindexed O(N) Disk Reads:** As the number of audits grows to hundreds or thousands, running `koala history` or calling a listing API forces the server to open and parse every single JSON file on disk. This will degrade performance and cause high disk I/O.
2. **Lack of Relational Queries:** Operators cannot easily run aggregate queries such as *"Show all models that failed EU AI Act Article 15 over the last 90 days"* without loading all historical files.
3. **No Concurrency Controls / ACID Guarantees:** File writing relies on standard `path.write_text()`. Concurrent writes during simultaneous audits could theoretically cause file write collisions or partial file reads.
4. **Data Retention & Privacy Obligations:** Storing model evaluation outputs can accumulate sensitive PII. Although KOALA redacts raw model responses by default (`redact_sensitive_evidence()`), long-term retention policies must be formalized.

### 1.3 Recommended Database Evolution Strategy
To support enterprise production, KOALA should adopt a dual-database adapter strategy:
* **Tier 1 (Local / CLI / Developer):** Implement an `SQLiteAuditStore` (single-file SQLite database with WAL mode enabled). This provides indexing, fast search, and zero-configuration local persistence.
* **Tier 2 (Enterprise / Cloud SaaS):** Implement a `PostgreSqlAuditStore` (using SQLAlchemy / asyncpg) storing structured audit records, control results, and vector embeddings for semantic search across compliance findings.

---

## 2. REST API Specification & Inventory

KOALA exposes an OpenAPI 3.0-compliant REST service defined in `src/koala/api/app.py`.

```mermaid
graph LR
    Client[HTTP Client / Frontend]
    
    subgraph "FastAPI Middleware Pipeline"
        SizeFilter[Request Size Limit: max 5MB]
        CORSFilter[CORS Middleware]
        AuthFilter[HMAC API Key Validator]
        Semaphore[Asyncio Semaphore: max 2 audits]
    end

    subgraph "Endpoints"
        Health["GET /healthz<br>(Unversioned Infrastructure)"]
        Version["GET /v1/version<br>(Compatibility & Deprecation)"]
        Frameworks["GET /v1/frameworks<br>(Pack Discovery)"]
        Audits["POST /v1/audits<br>(Execute Audit Engine)"]
    end

    Client --> SizeFilter --> CORSFilter
    CORSFilter --> Health
    CORSFilter --> Version
    CORSFilter --> Frameworks
    CORSFilter --> AuthFilter --> Semaphore --> Audits
```

---

## 3. Comprehensive Endpoint Inventory

### Endpoint 1: Health Check
* **Route:** `GET /healthz`
* **Versioned:** No (Deliberately unversioned for load balancer probes, Kubernetes liveness/readiness).
* **Authentication:** None required.
* **Response (200 OK):**
  ```json
  {
    "status": "ok",
    "version": "0.2.0"
  }
  ```

---

### Endpoint 2: API Version & Compatibility Discovery
* **Route:** `GET /v1/version`
* **Purpose:** Allows API consumers to discover supported API versions, deprecation policies, and report schema versions before submitting requests.
* **Authentication:** None required.
* **Response (200 OK):**
  ```json
  {
    "api_version": "v1",
    "supported_versions": ["v1"],
    "deprecated_versions": [],
    "tool_version": "0.2.0",
    "report_schema_version": "0.4",
    "deprecation_policy": "Koala API versions are additive within a version: new response fields may be added at any time and clients must ignore unknown fields..."
  }
  ```

---

### Endpoint 3: Governance Frameworks List
* **Route:** `GET /v1/frameworks`
* **Purpose:** Returns all available built-in governance framework packs.
* **Authentication:** None required.
* **Response (200 OK):**
  ```json
  {
    "frameworks": [
      "eu_ai_act",
      "india_dpdp",
      "nist_ai_rmf",
      "us_ai_governance"
    ]
  }
  ```

---

### Endpoint 4: Run Compliance Audit
* **Route:** `POST /v1/audits`
* **Purpose:** Triggers a full static and/or dynamic compliance audit.
* **Authentication:** Header `X-API-Key: <token>` (Enforced if `KOALA_API_KEY` is configured).
* **Request Schema (`AuditRequest`):**
  ```json
  {
    "model_dir": "sample_model",
    "frameworks": ["eu_ai_act", "nist_ai_rmf"],
    "target": "ollama:llama3",
    "attestations": {
      "eu-ai-act-art14-human-oversight": true
    },
    "system_types": ["healthcare"],
    "probe_runs": 3,
    "custom_pack": {
      "filename": "corp_policy.yaml",
      "content": "pack_id: corp_policy\nname: Corp Policy\n..."
    }
  }
  ```
* **Validation Rules:**
  * `model_dir`: Must be a relative path strictly within `KOALA_ALLOWED_MODEL_DIR`. Absolute paths, null bytes, and symlinks are rejected.
  * `frameworks`: Min 1, max 20 strings.
  * `probe_runs`: Min 1, max 10 (enforced via `validate_probe_runs()`).
  * `custom_pack.content`: Max 256 KB.
* **Response Status Codes:**
  * `200 OK`: Returns the full canonical report dictionary (all host paths sanitized).
  * `400 Bad Request`: Invalid framework name, path traversal attempt, or malformed YAML custom pack.
  * `401 Unauthorized`: Missing or invalid `X-API-Key`.
  * `413 Request Entity Too Large`: Body exceeds 5 MB.
  * `503 Service Unavailable`: More than 2 concurrent audits running (`audit_semaphore`).
  * `504 Gateway Timeout`: Total audit duration exceeded `audit_timeout_s` (300s).

---

## 4. API Error Contract & Versioning Policy

### Standardized Error Contract (`ErrorResponse`)
Every non-2xx response follows a strictly typed contract:
```json
{
  "detail": "Unknown framework 'unsupported_framework'.",
  "api_version": "v1"
}
```
* `detail` is guaranteed to be a plain string (never a nested dict or list) so clients can log or display it directly.
* Real server paths are scrubbed from error strings via `sanitize_for_api()`.

### Versioning Decoupling (Sprint 10)
KOALA enforces a strict architectural boundary: **The API Version (`v1`) is decoupled from the Tool Version (`0.2.0`) and Report Schema Version (`0.4`)**.
* New report fields may be added without bumping the API version.
* Unversioned routes (`/audits`, `/frameworks`) return `404 Not Found`. All functional endpoints reside strictly under `/v1/`.

