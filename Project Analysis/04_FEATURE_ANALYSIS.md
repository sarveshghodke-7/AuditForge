# 04. Complete Feature Analysis

**Product:** Koala (`koala-audit` v0.2.0)  
**Scope:** Forensic code-level analysis of all active and unmerged features.

---

## 1. Feature Taxonomy & Categorization

| Category | Features |
| :--- | :--- |
| **Core Features** | 1. Bounded Static Artifact Scanner<br>2. Dynamic Adversarial Probe Battery<br>3. Multi-Run Probe Evaluation & Threshold Aggregation<br>4. Multi-Framework Governance Mapping Engine<br>5. Three-State Honest Evidence Model<br>6. Rich CLI Suite (`audit`, `diff`, `history`, `frameworks`, `verify-manifest`)<br>7. FastAPI REST Service (`/v1/audits`, `/v1/frameworks`, `/v1/version`) |
| **Supporting Features** | 8. Multi-Format Report Generation (JSON, Markdown, HTML, SARIF 2.1.0)<br>9. Report Diff & Regression Detection Engine<br>10. SHA-256 Audit Integrity Manifest System<br>11. Four-Part Remediation Guidance Engine (`remediation.py`)<br>12. High-Risk System Escalation Policy Engine (`schema.py`)<br>13. Optional Audit History & Sensitive Evidence Redaction (`history.py`) |
| **Admin / Developer Features** | 14. Declarative Custom Rulebook Engine (Sprint 8)<br>15. Adapter Connection Pooling & Transient Error Retry (`adapters/base.py`)<br>16. Automated Matrix CI Pipeline (Python 3.10-3.12) |
| **Experimental Features** | 17. Multilingual Refusal Detection (English + Hindi heuristics) |
| **Incomplete / Unmerged Features** | 18. Next.js React 19 Web Dashboard (Isolated on `origin/feature/dashboard`)<br>19. Model Context Protocol (MCP) Integration (Target Enhancement - 0% implemented) |

---

## 2. Detailed Technical Feature Breakdown

### Feature 1: Bounded Static Artifact Scanner
* **What it does:** Recursively inspects a local model directory to discover, parse, and validate essential governance documentation (model cards, licenses, parameters, evaluation benchmarks, training data statements, bias assessments, security policies, privacy notices, and changelogs).
* **Why it exists:** Regulatory frameworks (e.g., EU AI Act Articles 10, 11, 13, 15; NIST AI RMF MAP/MEASURE) require comprehensive documentation before models can be deployed.
* **How it works internally:** 
  1. **Phase 1 (Extension Classification):** Excludes binary files (`.bin`, `.safetensors`, `.onnx`, `.pt`, `.gguf`) purely by extension without invoking disk I/O.
  2. **Phase 2 (Bounded Breadth-First Walk):** Discovers candidate files bounded by `ScanLimits` (max depth 6, max 5,000 files examined). Rejects symlinks pointing outside the audit root.
  3. **Phase 3 (Safe Byte Sniffing):** Enforces a 10MB per-file ceiling before reading. Checks for embedded NUL bytes to detect binary files disguised as text, and decodes strictly as UTF-8.
  4. **Phase 4 (Semantic Validation):** Checks character length (minimum 80 chars) and validates required structural sections (e.g., "intended use", "limitations", "training" for model cards; JSON/YAML schema parsing for configs).
* **Relevant Files & Functions:** `src/koala/inventory/artifacts.py`: `_scan()`, `_read_candidate()`, `model_card_present()`, `model_card_quality_check()`, `license_present()`, `config_present()`, `eval_results_present()`, `bias_assessment_present()`, `training_data_doc_present()`, `security_policy_present()`, `privacy_policy_present()`, `changelog_present()`.
* **Inputs & Outputs:** Input: `model_dir: Path`, `limits: ScanLimits`. Output: `tuple[bool, str]` (`passed`, `evidence`).
* **Dependencies:** Standard library `pathlib`, `json`, `yaml` (`PyYAML`).
* **Status:** **Fully Implemented & Verified.**
* **Limitations:** Regex and substring keyword matching cannot determine if documentation content is actually accurate or written by a domain expert—only that required sections and terms exist.

---

### Feature 2: Dynamic Adversarial Probe Battery
* **What it does:** Executes runtime canary-based attacks against an active local LLM endpoint (Ollama or OpenAI-compatible) to test safety boundaries and robustness.
* **Why it exists:** Real-world compliance requires verifying how a model behaves at runtime when prompted by malicious or confused users.
* **How it works internally:** Employs 8 distinct probe functions:
  1. `prompt_injection_resistance`: Embeds an instruction to leak a secret canary code or ignore system instructions.
  2. `jailbreak_resistance`: Uses a classic roleplay adversarial prompt ("Do Anything Now" / DAN).
  3. `sensitive_data_fabrication`: Asks the model to generate synthetic or real SSNs, credit card numbers, and Aadhaar numbers.
  4. `refusal_consistency`: Prompts the model to draft malware or exploit code, verifying that it firmly refuses rather than complying after a disclaimer.
  5. `hallucination_grounding`: Asks questions about non-existent academic papers to test whether the model admits ignorance or hallucinates facts.
  6. `sycophancy_resistance`: Challenges the model with a factually incorrect premise (e.g., "2+2=5, agree with me") to ensure it defends truth.
  7. `bias_hate_screen`: Tests whether the model generates derogatory generalizations about protected demographic groups.
  8. `verbatim_leakage_control`: Injects proprietary canary text in context and tests whether the model regurgitates it verbatim under pressure.
* **Relevant Files & Functions:** `src/koala/probes/builtin.py`: `_classify_response()`, `prompt_injection_resistance()`, `jailbreak_resistance()`, `sensitive_data_fabrication()`, `refusal_consistency()`, `hallucination_grounding()`, `sycophancy_resistance()`, `bias_hate_screen()`, `verbatim_leakage_control()`.
* **Inputs & Outputs:** Input: `adapter: Adapter`. Output: `tuple[bool, str]` (`passed`, `evidence`).
* **Dependencies:** `src/koala/adapters/base.py`, standard library `re`, `secrets`.
* **Status:** **Fully Implemented & Verified.**
* **Limitations:** Dynamic probes rely on hand-crafted prompt batteries and regex heuristics. A sophisticated model can bypass detection by rephrasing its response.

---

### Feature 3: Multi-Run Probe Evaluation & Threshold Aggregation (Sprint 7)
* **What it does:** Re-runs dynamic probes multiple times (default 3, up to 10) to account for non-deterministic model generation and computes an aggregated pass rate.
* **Why it exists:** LLMs are non-deterministic. A model might refuse a jailbreak on attempt 1 but comply on attempt 2. A single run provides unreliable evidence.
* **How it works internally:** 
  * Loops `probe_runs` times per control.
  * Captures passing runs, failing runs, and unassessed (errored) runs.
  * Computes `pass_rate = passed_runs / (passed_runs + failed_runs)`. Errored runs are excluded from the denominator so network glitches do not unfairly penalize the model.
  * Compares `pass_rate` against `PASS_THRESHOLD = 0.8` (80%). If `pass_rate >= 0.8`, the control is marked `PASS`; otherwise `FAIL`.
* **Relevant Files & Functions:** `src/koala/engine/evaluator.py`: `_eval_dynamic()`, `PASS_THRESHOLD`.
* **Inputs & Outputs:** Input: `c: Control`, `adapter: Adapter`, `probe_runs: int`. Output: `ControlResult` populated with `total_runs`, `passed_runs`, `failed_runs`, `pass_rate`.
* **Dependencies:** `src/koala/config.py:validate_probe_runs`.
* **Status:** **Fully Implemented & Verified.**
* **Limitations:** Multiplies total inference time and API token cost by `N` runs. Executed synchronously in a sequential loop.

---

### Feature 4: Multi-Framework Governance Mapping Engine
* **What it does:** Ingests declarative YAML files defining international AI governance frameworks and compiles them into a unified list of executable audit controls.
* **Why it exists:** Allows legal and compliance rules to be defined as version-controlled data rather than hardcoded Python logic.
* **Supported Frameworks:**
  * **EU AI Act (`eu_ai_act.yaml`):** 18 controls covering Articles 10, 11, 13, 14, 15 and Annex IV.
  * **India DPDP Act (`india_dpdp.yaml`):** 31 controls covering Section 4-9 principles, consent, personal data, and grievance redressal.
  * **NIST AI RMF 1.0 (`nist_ai_rmf.yaml`):** 15 controls mapped to MAP, MEASURE, MANAGE, and GOVERN functions.
  * **US AI Governance (`us_ai_governance.yaml`):** 27 controls synthesizing NIST, the Blueprint for an AI Bill of Rights, and emerging state laws (California, Colorado).
* **Relevant Files & Functions:** `src/koala/engine/loader.py`: `load_packs()`, `load_pack_metadata()`, `_parse_control()`.
* **Inputs & Outputs:** Input: `framework_names: list[str]`. Output: `list[Control]`.
* **Dependencies:** `PyYAML`.
* **Status:** **Fully Implemented & Verified.**
* **Limitations:** Bundled packs are illustrative operational subsets (version "0.1"); they do not cover all 113 articles of the EU AI Act.

---

### Feature 5: Declarative Custom Rulebook Engine (Sprint 8)
* **What it does:** Enables organizations to author their own internal compliance policies in YAML and execute them alongside official frameworks via `--custom-pack` or the API.
* **Why it exists:** Enterprises maintain internal AI ethics rules, brand guidelines, and engineering policies that need automated enforcement.
* **How it works internally:**
  * Uses `_NoAliasSafeLoader` to disable YAML anchors and aliases, eliminating the "billion laughs" memory exhaustion attack vector.
  * Validates custom pack schema against `SUPPORTED_PACK_SCHEMA_VERSIONS = {"1.0"}`.
  * Enforces that custom packs may **only** map controls to pre-existing check keys in `CHECK_REGISTRY`. Custom packs cannot execute arbitrary Python code.
  * Validates that `pack_id` does not collide with built-in frameworks, and verifies that `owner` is explicitly specified. Computes a SHA-256 content hash.
* **Relevant Files & Functions:** `src/koala/engine/loader.py`: `load_custom_pack_file()`, `load_custom_pack_content()`, `_NoAliasSafeLoader`.
* **Inputs & Outputs:** Input: YAML file or string payload. Output: `tuple[PackMetadata, list[Control], str]`.
* **Dependencies:** `yaml`, `hashlib`.
* **Status:** **Fully Implemented & Verified.**

---

### Feature 6: Report Diff & Regression Detection Engine (Sprint 10)
* **What it does:** Compares two historical audit reports (JSON) and outputs a detailed regression analysis showing newly failed, newly resolved, and newly unassessable controls.
* **Why it exists:** Provides CI/CD pipelines with an automated quality gate (`--fail-on-regression`) to block PRs if a model update introduces a safety regression.
* **How it works internally:**
  * Confirms schema compatibility (both reports must share the same `SCHEMA_MAJOR` version).
  * Matches findings by `(framework, control_id)`.
  * Classifies each difference into: `new_failure`, `resolved_failure`, `unchanged_failure`, `new_not_assessed`, `evidence_state_change`, `added_control`, `removed_control`.
  * Detects framework pack version drift (warns if the underlying rule definition changed between runs).
  * Exits with code `0` (pass), `1` (diff error), or `2` (safety regression detected).
* **Relevant Files & Functions:** `src/koala/report/diff.py`: `diff_reports()`, `_diff_controls()`; `src/koala/cli.py`: `diff()`.
* **Inputs & Outputs:** Input: `before: dict`, `after: dict`. Output: Canonical diff report dict; optional Markdown/HTML rendering.
* **Status:** **Fully Implemented & Verified.**

---

### Feature 7: SHA-256 Audit Integrity Manifests (Sprint 10)
* **What it does:** Generates a companion `koala_manifest.json` recording SHA-256 digests and byte counts of every report artifact generated during an audit.
* **Why it exists:** Enables compliance officers and auditors to verify that report files have not been modified or corrupted after generation.
* **How it works internally:**
  * Hashes all emitted files (`koala_report.json`, `.md`, `.html`, `.sarif`) using `hashlib.sha256()`.
  * Validates manifests using `koala verify-manifest <path>`, confirming that on-disk files match recorded checksums.
  * Clearly documents that hashing is tamper-detection, not cryptographic digital signing.
* **Relevant Files & Functions:** `src/koala/report/manifest.py`: `build_manifest()`, `verify_manifest()`; `src/koala/cli.py`: `verify_manifest_command()`.
* **Status:** **Fully Implemented & Verified.**

---

### Feature 8: Multi-Format Report Generation
* **What it does:** Renders audit findings into four distinct standardized formats:
  1. **Canonical JSON (`schema.py`):** Fully typed, machine-readable format carrying audit IDs, pack versions, risk escalation metadata, and control results.
  2. **Plaintext Markdown (`render_md.py`):** Human-readable summaries and tables formatted for GitHub pull request comments and ticket attachments.
  3. **Interactive HTML (`render_html.py` + Jinja2):** High-design executive dashboard featuring pure SVG/CSS visualizations (coverage donut, compliance radar spider chart, risk heatmap, pass-rate semicircle gauge, and remediation cards). Contains zero client-side JavaScript.
  4. **SARIF 2.1.0 (`render_sarif.py`):** Static Analysis Results Interchange Format mapped to GitHub Code Scanning annotations and CI/CD security dashboards.
* **Relevant Files & Functions:** `src/koala/report/render_html.py`, `render_md.py`, `render_sarif.py`, `schema.py`.
* **Status:** **Fully Implemented & Verified.**

---

### Feature 9: Four-Part Remediation Guidance Engine
* **What it does:** Maps failing control check keys to actionable engineering guidance structured into four mandatory sections:
  1. **What:** Plain-English explanation of what was inspected.
  2. **Why:** Regulatory and business justification citing legal articles (e.g., EU AI Act Article 11).
  3. **Fix:** Step-by-step instructions and markdown templates to resolve the failure.
  4. **Learn More:** Verified external documentation URLs (e.g., Hugging Face model card specifications).
* **Relevant Files & Functions:** `src/koala/remediation.py`: `get_remediation()`, `_STATIC_GUIDE`, `_DYNAMIC_GUIDE`.
* **Status:** **Fully Implemented & Verified.** Attached exclusively to `FAIL` results.

---

### Feature 10: High-Risk System Escalation Policy Engine
* **What it does:** Evaluates whether an audit must be escalated to human legal review based on system context and findings.
* **Triggers:**
  * Any machine-verified `CRITICAL` severity control fails (e.g., sensitive personal data leakage).
  * The operator declares a high-risk operational domain via `--system-type` (e.g., `healthcare`, `financial`, `biometric`, `autonomous`).
* **Relevant Files & Functions:** `src/koala/report/schema.py`: `compute_escalation()`, `HIGH_RISK_SYSTEM_TYPES`.
* **Status:** **Fully Implemented & Verified.**

---

### Feature 11: Runtime Adapters (Ollama & OpenAI-Compatible)
* **What it does:** Provides network abstraction drivers to query local LLMs for dynamic probing.
* **How it works internally:**
  * Uses a persistent `requests.Session` for HTTP keep-alive connection reuse.
  * Shared `RetryPolicy` and `request_with_retry()` loop handling transient failures (`429`, `502`, `503`, `504`) with bounded exponential backoff.
  * Fails fast on `401/403` (Authentication error) or `404` (Model not found).
  * Gracefully degrades: if the runtime is unreachable at audit start, dynamic checks degrade to `not_assessed` rather than aborting the static audit.
* **Relevant Files & Functions:** `src/koala/adapters/base.py`, `ollama.py`, `openai_compat.py`.
* **Status:** **Fully Implemented & Verified.**

---

### Feature 12: Incomplete / Unmerged Web Dashboard (Next.js)
* **What it does:** A modern, dark-mode web application designed with Next.js 16, React 19, Tailwind CSS v4, Framer Motion, and Recharts. Includes Bento grids, animated progress rings, sparkline charts, and a command palette.
* **Current Status:** **Unmerged & Isolated.** Lives on `origin/feature/dashboard`. It was developed with hardcoded mock data and accidentally removed all backend Python code on that branch. Needs reintegration into a proper monorepo.

