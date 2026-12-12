# 09. Frontend & User Experience Audit

**Scope:** Analysis of all user-facing interfaces across the repository  
**Surfaces Audited:**
1. Interactive Terminal CLI (`typer` + `rich`)
2. Self-Contained HTML Audit Report Dashboard (`src/koala/report/render_html.py` & Jinja2 templates)
3. FastAPI Interactive Swagger / OpenAPI UI
4. Unmerged Next.js 16 / React 19 Web Dashboard (`origin/feature/dashboard`)

---

## 1. Interface 1: The Interactive Terminal CLI

### 1.1 Design & Visual Experience
* **Technology:** Built on `typer` (CLI structure) and `rich` (terminal formatting, tables, color, and spinners).
* **Visual Hierarchy:**
  * Displays a clean summary table with colored status icons:
    * `PASS` (Green bold)
    * `FAIL` (Red bold)
    * `NA` / `NOT ASSESSED` (Dim / Grey)
  * Prints a progress summary, high-risk escalation alerts, and a table of emitted artifact files (`koala_report.json`, `.md`, `.html`, `.sarif`).
* **Command Usability:**
  * Intuitive commands: `koala audit <dir>`, `koala diff <before> <after>`, `koala history`, `koala frameworks`, `koala verify-manifest <file>`, `koala version`.
  * Support for `--formats json,md,html,sarif` and `--output-dir`.
  * Safe handling of Windows terminal encoding: provides actionable advice for PowerShell (`chcp 65001`, `$env:PYTHONUTF8="1"`).

### 1.2 UX Limitations & Opportunities
* **No Real-Time Probe Streaming:** During long-running dynamic audits (e.g., 8 probes × 5 runs = 40 inferences), the CLI prints an animated spinner, but does not display individual attack verdicts as they finish.
* **Opportunity:** Introduce an interactive live progress bar (`rich.live.Live` or `rich.progress.Progress`) showing each probe pass/fail in real time.

---

## 2. Interface 2: The Self-Contained HTML Report Dashboard

### 2.1 Design & Technical Architecture
* **Technology:** Pure SVG, CSS, and Jinja2 templates (`src/koala/report/templates/`).
* **Zero External Dependencies:** Contains **no external JavaScript** or heavy CSS frameworks. Loads only Google Font (Inter) with fallback to system fonts. Opens cleanly offline and in air-gapped enterprise environments.
* **Visual Language:**
  * Dark gradient header with glassmorphism metric cards.
  * Color-coded status badges with high contrast.
  * Print-optimized CSS rules (`@media print`) that automatically format the report for PDF export or paper executive briefings.

### 2.2 Embedded Data Visualizations (Pure SVG)
The HTML report engine includes 9 distinct custom SVG visualizations:
1. **Coverage Donut Ring:** Header gauge showing total percentage of assessed controls.
2. **Status Distribution Donut Chart:** Visual breakdown of passing, failing, and not-assessed controls.
3. **Severity Horizontal Bar Chart:** Risk distribution from Critical to Low.
4. **Evidence Source Breakdown:** Bar chart comparing `machine_verified` vs `self_attested` vs `not_assessed`.
5. **Stacked Progress Bar:** Compact horizontal progress tracker.
6. **Compliance Radar Spider Chart:** Multi-axis polygonal spider chart plotting compliance score across framework Articles.
7. **Risk Heatmap Grid:** 2D matrix mapping Severity (Y-axis) against Status (X-axis).
8. **Pass-Rate Semicircle Gauge:** Analog-style speedometer showing dynamic probe stability.
9. **Remediation Cards:** Accordion-style cards providing step-by-step instructions (What / Why / Fix / Learn More).

### 2.3 UX Assessment & Accessibility
* **Strengths:** Instant page load, zero JavaScript attack surface, excellent visual polish, non-technical executive readability.
* **Limitations:** Being a static HTML file, users cannot filter, search, or toggle frameworks dynamically in the browser without reloading or regenerating the report.

---

## 3. Interface 3: The Unmerged Next.js Dashboard (`feature/dashboard`)

### 3.1 Overview of the Prototype
On branch `origin/feature/dashboard` (commit `14f16ab`), an engineer initiated an advanced, standalone Next.js 16 / React 19 dashboard.

```text
feature/dashboard Component Architecture:
├── app/
│   ├── globals.css              # Custom black & white theme, animations
│   ├── layout.tsx               # Root layout & font loading
│   └── page.tsx                 # Master view switching controller
├── components/
│   ├── overview-page.tsx        # Bento-grid executive summary
│   ├── frameworks-page.tsx      # Interactive framework browser
│   ├── audit-page.tsx           # Control status & manual attestation flow
│   ├── probes-page.tsx          # Cinematic probe attacks visualizer
│   ├── reports-page.tsx         # Report history, diff, and export downloads
│   ├── command-palette.tsx      # Quick search overlay (press '/')
│   ├── sparkline.tsx            # Mini SVG trend lines inside stat cards
│   ├── skeleton-loader.tsx      # Shimmer loading placeholders
│   ├── tilt-card.tsx            # 3D mouse cursor-following tilt
│   └── status-bar.tsx           # Fixed bottom live-system telemetry bar
```

### 3.2 Design Quality & UX Strengths
* **Cinematic Black-and-White Aesthetic:** Preserves a clean, enterprise-grade dark aesthetic reminiscent of Linear, Vercel, and Apple developer dashboards.
* **Micro-Interactions (Framer Motion):**
  * Staggered card entrances on scroll.
  * Radial progress rings with glowing stroke caps.
  * Bento grid layout with asymmetric 2x cards for primary metrics.
  * Attack timeline visualizer rendering adversarial canary attacks step-by-step.
  * Command palette (`/`) for keyboard-first navigation.

### 3.3 The Core Blocker: Accidental Backend Deletion & Mock Data
* **The Blocker:** When this branch was pushed, the author deleted all Python backend code, tests, and configuration from the repository root.
* **Decoupled Mock State:** The dashboard currently displays hardcoded mock data (e.g., `"73 controls"`, `"4 frameworks"`) and does not make HTTP calls to KOALA's FastAPI backend (`GET /v1/frameworks` or `POST /v1/audits`).

---

## 4. Frontend Strategic Reunification Plan

To unlock the full commercial potential of this dashboard without disrupting the Python core, our team proposes a **Monorepo Reunification Plan**:

```mermaid
graph TD
    subgraph "Unified Repository Root"
        Monorepo[KOALA Monorepo]
    end

    subgraph "Core Backend (packages/koala-core)"
        PythonEngine[Python 3.10+ Package<br>src/koala/ & tests/]
        FastAPI[FastAPI Service :8000<br>GET /v1/frameworks<br>POST /v1/audits]
    end

    subgraph "Modern Frontend (apps/web)"
        NextJS[Next.js 16 / React 19 App<br>app/ & components/]
        ClientSDK[Generated TypeScript API Client<br>Fetch / React Query]
    end

    Monorepo --> PythonEngine
    Monorepo --> NextJS
    PythonEngine --> FastAPI
    NextJS --> ClientSDK
    ClientSDK -->|HTTP JSON / SSE| FastAPI
```

### Step-by-Step Execution:
1. **Directory Restructuring:** Move the Python package to `packages/koala-core` (or preserve at root) and extract the Next.js application into `apps/web/`.
2. **Generate TypeScript Client:** Run `openapi-typescript` against KOALA's FastAPI OpenAPI spec (`http://localhost:8000/openapi.json`) to produce 100% type-safe API bindings.
3. **Wire Dynamic State:** Replace hardcoded mock arrays in `overview-page.tsx`, `audit-page.tsx`, and `probes-page.tsx` with React Query hooks fetching live data from the FastAPI REST endpoints.
4. **Unified Docker Compose:** Provide a single `docker-compose.yml` that boots both the FastAPI backend and Next.js frontend with one command (`docker compose up`).

