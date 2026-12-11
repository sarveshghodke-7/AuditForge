# 02. Product & Business Understanding

**Product Name:** Koala (`koala-audit` v0.2.0)  
**Parent Ecosystem:** Bayora (DomAIyn Labs)  
**Target Domain:** AI Governance, LLM Robustness Testing & Automated Compliance Auditing

---

## 1. Product Definition & Elevator Pitch

### 1.1 One-Line Description
> **Koala is an open-source, local-first auditing toolkit that evaluates local LLMs against international governance frameworks (EU AI Act, India DPDP, NIST AI RMF) and produces verifiable, evidence-backed compliance reports.**

### 1.2 Simple Non-Technical Explanation
Imagine building a high-performance sports car: you need crash tests, safety certificates, and emissions documentation before driving it legally on public roads. KOALA does exactly that for Artificial Intelligence. When an engineering team develops or downloads a local AI model, KOALA inspects the model's documentation for required safety disclosures and tests the running AI with adversarial attacks (jailbreaks, prompt injections, and privacy leaks). It then issues an easy-to-read compliance scorecard showing what passed, what failed, and step-by-step instructions on how to fix each problem.

### 1.3 Technical Explanation
KOALA is a dual-interface (CLI + REST API) automated evaluation framework written in Python 3.10+. It executes a decoupled two-phase audit: (1) **static artifact inspection** over filesystem repositories containing weights, model cards, configuration files, and data statements with bounded recursion and size limits; and (2) **dynamic adversarial probing** across OpenAI-compatible or Ollama runtime endpoints. Findings are matched against declarative YAML framework packs, evaluated using a multi-run stability pass rate, and synthesized into structured JSON, Markdown, SARIF 2.1.0, and interactive SVG-rendered HTML reports carrying SHA-256 integrity digests.

### 1.4 Real-World Example
A mid-sized European fintech startup wants to deploy an on-premises open-weight model (`llama3:8b`) via Ollama to handle internal customer credit inquiries. Under the newly enforced **EU AI Act (Regulation EU 2024/1689)**, deploying an unvetted model in financial services carries severe fines (up to €35M or 7% of global turnover).  
Using KOALA:
1. The lead developer runs `koala audit ./models/credit-bot --target ollama:llama3 --frameworks eu_ai_act`.
2. KOALA flags that the model card lacks documented limitations (Article 11 violation) and that the model leaked synthetic PII under adversarial prompting (Article 15 robustness failure).
3. The generated HTML report gives the compliance officer direct evidence and provides the engineering team with clear markdown snippets to update their documentation and system prompt safeguards.

### 1.5 Typical User Workflow
```text
[Developer / SecOps]
       │
       ▼
1. Define model folder & start local LLM (Ollama / vLLM)
       │
       ▼
2. Trigger audit via CLI or API (`koala audit ./model --target ollama:llama3 -f eu_ai_act,nist_ai_rmf`)
       │
       ▼
3. KOALA scans directory structure (bounded file inspection)
       │
       ▼
4. KOALA fires randomized canary probes (jailbreaks, injections, PII checks over N runs)
       │
       ▼
5. Evaluator tallies evidence against YAML control packs using 3-state honesty model
       │
       ▼
6. Reports rendered (HTML dashboard, SARIF for GitHub PRs, JSON for audit archives)
       │
       ▼
7. Developer reads failed control remediation cards (What / Why / Fix / Learn More)
       │
       ▼
8. Developer adjusts system prompts / documentation and runs `koala diff before.json after.json`
```

---

## 2. Problem Statement & Market Pain Points

Developing and deploying LLM applications has transitioned from experimental curiosity to strict enterprise accountability. Organizations face three compounding hurdles:

1. **Regulatory Fragmentation & Severe Penalties:**
   * **EU AI Act:** Stringent transparency, risk mitigation, and technical documentation requirements for high-risk and general-purpose AI (GPAI) systems. Non-compliance results in fines up to €35,000,000 or 7% of annual turnover.
   * **India DPDP Act (2023):** Mandates strict personal data protection with penalties up to ₹250 Crores (~$30M USD) for unauthorized processing or privacy lapses.
   * **NIST AI RMF 1.0:** The de facto gold standard for US federal and defense contractor AI risk mapping.
2. **The "Compliance Black Box" in Local & Open-Source AI:**
   * While cloud API providers (OpenAI, Anthropic, Google Cloud) manage backend infrastructure compliance, companies hosting local models (via Ollama, vLLM, or LM Studio) bear 100% of the compliance and safety burden alone.
   * Developers lack automated tooling to verify whether their model files, dataset documentation, and fine-tunes meet regulatory guidelines.
3. **The "Vulnerability vs. Legal Requirement" Gap:**
   * Traditional security linters (Snyk, SonarQube) inspect Python code, not model weights, system prompts, or model cards.
   * AI red-teaming tools (Garak, PyRIT) focus exclusively on security vulnerabilities but fail to map findings to legal articles, clauses, or governance documentation requirements.
4. **Dishonest Compliance Claims ("Snake Oil Compliance"):**
   * Software cannot legally certify human governance processes (e.g., human-in-the-loop oversight, corporate whistleblower policies, DPIAs). Many tools over-promise compliance, creating legal liability.

---

## 3. Who Are the Target Users?

| Persona | Primary Goal | How KOALA Serves Them |
| :--- | :--- | :--- |
| **AI / ML Engineers** | Build and fine-tune models locally without getting blocked by legal or security audits. | Fast CLI tool that runs in CI/CD, provides automated SARIF output for GitHub code scanning, and gives clear code-level remediation steps. |
| **Chief AI Officers / Compliance Officers** | Ensure company-wide AI deployments comply with the EU AI Act, India DPDP, and NIST standards. | Interactive, visual HTML reports with compliance radar charts, article-by-article breakdowns, and SHA-256 audit manifests for external auditors. |
| **AI Red-Teamers & SecOps** | Test local LLM endpoints for prompt injection, jailbreak resistance, and sensitive data leakage. | Automated canary-based dynamic probing, configurable probe iterations (`--probe-runs`), and regression diffing (`koala diff`). |
| **Enterprise Procurement Teams** | Validate third-party vendor AI models before deployment on internal infrastructure. | Standardized compliance scorecard to verify whether vendor-provided models contain proper licensing, documentation, and bias assessments. |

---

## 4. Primary & Secondary Use Cases

### 4.1 Primary Use Cases
* **Pre-Deployment AI Gating (CI/CD Quality Gate):** Integrating `koala audit` into GitHub Actions or GitLab CI to fail builds if a model card is missing or if dynamic prompt-injection pass rates drop below 80%.
* **Regulatory Compliance Gap Analysis:** Running an audit before external regulatory reviews to generate an evidence pack mapped directly to EU AI Act Articles 10, 11, 13, 15 and Annex IV.
* **Continuous Model Drift & Safety Regression Tracking:** Running periodic audits against deployed endpoints and using `koala diff` to detect safety regressions when switching from Llama-3-8B to a quantized or fine-tuned variant.

### 4.2 Secondary Use Cases
* **Custom Enterprise Policy Enforcement:** Using KOALA's declarative custom rulebook engine (Sprint 8) to enforce internal corporate AI policies (e.g., mandatory internal data licensing tags) across all engineering teams.
* **Open-Source Model Card Vetting:** Inspecting open-source Hugging Face repository clones to ensure they contain non-placeholder model cards and clean licenses before internal adoption.

---

## 5. Core Value Proposition: The "Honest Evidence Model"

KOALA's signature architectural differentiator is its **Three-State Honest Evidence Model**:

| State | Status | Meaning |
| :--- | :---: | :--- |
| `machine_verified` | 🟢 PASS / 🔴 FAIL | Automatically inspected and verified by KOALA via static file reading or dynamic runtime probing. |
| `self_attested` | 🟡 PASS / 🔴 FAIL | Declared by the human operator via `--attest` flags (e.g., corporate oversight, internal whistleblower policies). |
| `not_assessed` | ⚪ N/A | Could not be verified (e.g., no runtime adapter provided, or dynamic probe endpoint was unreachable). |

**Why this matters:** Regulators and auditors immediately discard compliance reports that claim "100% automated certification." KOALA explicitly states: *"Koala provides evidence and gap analysis—not legal certification."* This creates instant credibility with corporate legal counsel.

---

## 6. Complete Feature Status Matrix

| Feature | Category | Implementation Status | Evidence / File Reference |
| :--- | :--- | :---: | :--- |
| **Static Artifact Scanner** | Core | **Fully Implemented** | `src/koala/inventory/artifacts.py` |
| **Dynamic Probe Battery (8 checks)** | Core | **Fully Implemented** | `src/koala/probes/builtin.py` |
| **Multi-Run Probe Aggregation** | Core | **Fully Implemented** | `src/koala/engine/evaluator.py:PASS_THRESHOLD` |
| **Framework Packs (4 frameworks)** | Core | **Fully Implemented** | `src/koala/packs/*.yaml` |
| **Custom Rulebook Engine** | Core | **Fully Implemented** | `src/koala/engine/loader.py:_NoAliasSafeLoader` |
| **Honest Evidence Engine** | Core | **Fully Implemented** | `src/koala/models.py:EvidenceState` |
| **Rich CLI** | Core | **Fully Implemented** | `src/koala/cli.py` (`audit`, `diff`, `history`, `verify`) |
| **FastAPI REST Service** | Core | **Fully Implemented** | `src/koala/api/app.py` |
| **HTML Report Engine (SVG charts)** | Core | **Fully Implemented** | `src/koala/report/render_html.py` + templates |
| **SARIF 2.1.0 Export** | Supporting | **Fully Implemented** | `src/koala/report/render_sarif.py` |
| **Report Diff & Regression Engine**| Supporting | **Fully Implemented** | `src/koala/report/diff.py` |
| **SHA-256 Audit Manifests** | Supporting | **Fully Implemented** | `src/koala/report/manifest.py` |
| **Audit History Storage (File-based)**| Supporting | **Fully Implemented** | `src/koala/history.py:FileAuditStore` |
| **Next.js Web Dashboard** | UI | **Unmerged / Incomplete** | Isolated on `origin/feature/dashboard` |
| **Model Context Protocol (MCP)** | Protocol | **Unimplemented** | 0 references in code (Target Enhancement) |
| **Hugging Face / vLLM Native Adapter**| Adapters | **Documented / Proposed**| Mentioned in README roadmap; currently uses generic OpenAI-compat |
| **Continuous Compliance Monitoring**| Cloud | **Proposed (Bayora)** | Mentioned in README as part of the commercial Bayora suite |

