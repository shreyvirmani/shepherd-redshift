<div align="center">

# 🛡️ SHEPHERD — Women's Safety Intelligence & Early Response Network

**Proactive Transit Monitoring · Tamper-Evident SHA-256 Evidence Vault · Explainable Threat Intelligence · Zero-App Rescue Relay**

[![Live Deployment](https://img.shields.io/badge/Live%20App-getshepherd.vercel.app-C65D89?style=for-the-badge&logo=vercel&logoColor=white)](https://getshepherd.vercel.app/)
[![CI](https://img.shields.io/github/actions/workflow/status/shreyvirmani/shepherd-redshift/ci.yml?branch=main&style=for-the-badge&logo=githubactions&logoColor=white&label=CI)](https://github.com/shreyvirmani/shepherd-redshift/actions/workflows/ci.yml)
[![GitHub Repo](https://img.shields.io/badge/GitHub-shreyvirmani%2Fshepherd--redshift-38202F?style=for-the-badge&logo=github&logoColor=white)](https://github.com/shreyvirmani/shepherd-redshift)
[![License: MIT](https://img.shields.io/badge/License-MIT-36866B?style=for-the-badge)](LICENSE)

![Next.js 16](https://img.shields.io/badge/Next.js-16.4%20Turbopack-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React 19](https://img.shields.io/badge/React-19%20%2B%20TypeScript-3178C6?style=flat-square&logo=react&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Core%20%2B%20Intelligence-009688?style=flat-square&logo=fastapi&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL%20%2B%20RLS-3ECF8E?style=flat-square&logo=supabase&logoColor=white)
![Leaflet](https://img.shields.io/badge/Maps-Leaflet%20%2B%20CARTO-199900?style=flat-square&logo=leaflet&logoColor=white)
![Tests](https://img.shields.io/badge/Tests-130%2F130%20Passing-36866B?style=flat-square&logo=pytest&logoColor=white)

### 👉 **[Launch Live Deployed App → `getshepherd.vercel.app`](https://getshepherd.vercel.app/)** · **[Interactive Overview](https://getshepherd.vercel.app/presentation)**

[Before · During · After](#-why-shepherd--three-stages-of-protection) · [Product Walkthrough](#-product-walkthrough) · [Engineering Highlights](#-key-engineering-highlights) · [Architecture](#%EF%B8%8F-system-architecture) · [Verification](#-verified-testing--security) · [Quick Start](#-quick-start)

*(Live production runs on Vercel + Render Core API + Supabase Auth. For zero-setup evaluation with pre-seeded synthetic incidents, 1-Click Demo Login, and interactive `/relay/demo-rescue`, run locally with `NEXT_PUBLIC_USE_MOCK_API=true` as shown in [Quick Start](#-quick-start).)*

</div>

---

## 💡 Why SHEPHERD — Three Stages of Protection

Most safety apps assume an emergency gives a person time to unlock their screen, open an app, hold a panic button, and persuade responders to install a companion client. **SHEPHERD** bridges the entire lifecycle around safety incidents — **before** travel begins, **during** real-time transit or distress, and **after** when building a verifiable record:

| Stage | Modules | Capabilities Delivered |
| :--- | :--- | :--- |
| **1. Before** *(Prevention & Prep)* | **SafeRoute Intelligence · SafeCircle** | Side-by-side route corridor comparison (illuminated corridors, historical hazard markers, 24/7 safe havens), consent-confirmed trusted contacts, and deadline-driven safety check-ins. |
| **2. During** *(Active Transit & Response)* | **Sentinel · Silent Assist · Rescue Relay** | Cross-track route deviation & speed-anomaly checks (`rules.py`), calm timed safety verification checks, discreet `1200ms` hold-to-confirm triggers, and tokenized web responder portals (`/relay/[token]`) requiring **0 app installs**. |
| **3. After** *(Evidence & Justice)* | **EvidenceVault · ThreatLens · PatternGraph · JusticeBridge** | Magic-byte validated media uploads with SHA-256 integrity verification, OCR (`pytesseract` + Gemini Vision fallback) & 8-category classification, 5-factor weighted priority scoring, `@xyflow/react` relationship graphs, and ReportLab PDF dossiers. |

> **Important Scope Note:** SHEPHERD is an informational documentation, evidence-organization, and trusted-contact coordination workspace. It is not an official 112/911 dispatch service, law-enforcement authority, or legal filing substitute.

---

## 📸 Product Walkthrough

> Captures `01–02` were verified directly against the live hosted Vercel deployment (**[`getshepherd.vercel.app`](https://getshepherd.vercel.app/)**, backed by `shepherd-staging-api-ritikj17.onrender.com/health` returning HTTP `200`). Captures `03–08` were rendered from the workspace in Demo Mode at **`1440×900`** with `0` console errors and `0` failed local requests.

<table>
  <tr>
    <td width="50%" align="center">
      <strong>1. Live Production Hero (<code>getshepherd.vercel.app</code>)</strong><br />
      <img src="docs/screenshots/01-landing-hero.png" alt="SHEPHERD Live Deployment Hero on Vercel" width="100%" />
      <sub>Hosted landing page featuring live Core API health telemetry (<code>Workspace online</code>) and direct routing into the authenticated workspace and presentation overview.</sub>
    </td>
    <td width="50%" align="center">
      <strong>2. Live Product Overview (<code>/presentation</code>)</strong><br />
      <img src="docs/screenshots/02-live-presentation.png" alt="SHEPHERD Live Presentation Overview on Vercel" width="100%" />
      <sub>Public product narrative detailing Record creation, SHA-256 byte verification, AI-assisted ThreatLens review, Sentinel journeys, Consent rules, and Privacy isolation.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <strong>3. Workspace Dashboard &amp; SafeRoute Intelligence</strong><br />
      <img src="docs/screenshots/03-workspace-dashboard.png" alt="SHEPHERD Workspace Dashboard and SafeRoute Leaflet Map" width="100%" />
      <sub>Pink/Rose executive workspace with live incident/evidence telemetry, active SafeCircle countdowns, and Leaflet + CARTO corridor vs. shortest-route comparison (<code>96/100</code> vs <code>52/100</code>).</sub>
    </td>
    <td width="50%" align="center">
      <strong>4. Sentinel Active Transit Monitoring</strong><br />
      <img src="docs/screenshots/04-sentinel-monitoring.png" alt="SHEPHERD Sentinel Live Safety Monitoring" width="100%" />
      <sub>Foreground GPS monitoring with configurable corridor tolerance (<code>200m</code>), speed/accuracy cards, CARTO map viewport, pause/complete controls, and discreet <code>Hold to Get Help</code> Silent Assist trigger.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <strong>5. PatternGraph Visual Relationship Detective</strong><br />
      <img src="docs/screenshots/05-patterngraph.png" alt="SHEPHERD PatternGraph Interactive Network Graph" width="100%" />
      <sub><code>@xyflow/react</code> + NetworkX graph linking related harassment incidents across channels via explicit user links (solid) and suggested content/contact overlaps (dashed).</sub>
    </td>
    <td width="50%" align="center">
      <strong>6. ThreatLens Explainable AI Intelligence</strong><br />
      <img src="docs/screenshots/06-threatlens-ai.png" alt="SHEPHERD ThreatLens Explainable Classification and Review Priority" width="100%" />
      <sub>Structured 8-taxonomy classification with transparent model rationale, extracted evidence indicators, OCR separation, weighted 5-factor Review Priority score (<code>46/100</code>), and limitations notice.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <strong>7. EvidenceVault Cryptographic Proof Store</strong><br />
      <img src="docs/screenshots/07-evidence-vault.png" alt="SHEPHERD EvidenceVault SHA-256 Digests" width="100%" />
      <sub>Private bucket storage metadata displaying full 64-character SHA-256 fingerprints, magic-byte MIME enforcement (JPEG/PNG/WebP), zero exposed public URLs, and 1-click re-hash verification.</sub>
    </td>
    <td width="50%" align="center">
      <strong>8. JusticeBridge Structured Report Builder</strong><br />
      <img src="docs/screenshots/08-justicebridge-dossier.png" alt="SHEPHERD JusticeBridge Structured Incident Report Builder" width="100%" />
      <sub>Assembles chronological incident timelines, SHA-256 evidence indices, and ThreatLens disclosures into downloadable ReportLab PDF dossiers.</sub>
    </td>
  </tr>
</table>

<details>
<summary><b>Interactive 7-Slide Pitch Deck &amp; Plain-Language Guide Included</b></summary>

- **Full Interactive Next.js Deck**: [`apps/web/app/page.tsx`](apps/web/app/page.tsx) · [`apps/web/app/presentation.css`](apps/web/app/presentation.css) — Keyboard-navigable (`←`/`→`/`F`) interactive pitch slides covering Vision, The Gap, 3-Tier Solution, System Architecture, Competitive Matrix, Interactive Module Sandbox, and Roadmap.
- **Exported PowerPoint Deck**: [`deliverables/SHEPHERD_7_Slide_Presentation.pptx`](deliverables/SHEPHERD_7_Slide_Presentation.pptx) — 7-slide stakeholder & hackathon presentation ready for download.
- **Plain-Language Project Guide**: [`SHEPHERD_EXPLAINED.md`](SHEPHERD_EXPLAINED.md) — Glossary of terms, concrete scenarios, and ethical guardrails written for non-technical readers.

</details>

---

## ⚡ Key Engineering Highlights

| Pillar | Architectural Decision | Source Implementation |
| :--- | :--- | :--- |
| **Geospatial Anomaly Engine** | Computes great-circle `haversine_distance_meters` and `cross_track_distance_meters` against planned transit corridors, ignores GPS cloud drift (`accuracy > 150m`), enforces travel-mode velocity ceilings (`walking: 14 km/h`), and escalates across `normal` → `critical`. | [`services/api/app/sentinel/rules.py`](services/api/app/sentinel/rules.py) |
| **Zero-App Tokenized Rescue Relay** | Generates expiring, unauthenticated-by-design emergency relay portals (`/relay/[token]`) allowing trusted contacts to acknowledge alerts, inspect last coordinates, and launch 1-tap navigation without creating an account. | [`services/api/app/sentinel/router.py`](services/api/app/sentinel/router.py) · [`apps/web/app/relay/[token]/page.tsx`](apps/web/app/relay/[token]/page.tsx) · [`apps/web/proxy.ts`](apps/web/proxy.ts) |
| **Magic-Byte Guarded EvidenceVault** | Inspects binary headers (`FF D8 FF` JPEG, `89 50 4E 47` PNG, `RIFF...WEBP` WebP) to reject spoofed `Content-Type` uploads (`415`), enforces 10 MB payload caps (`413`), hashes bytes via SHA-256, and serves zero public storage URLs. | [`services/api/app/models/evidence.py`](services/api/app/models/evidence.py) · [`services/api/app/evidence/router.py`](services/api/app/evidence/router.py) |
| **Dual OCR + Explainable AI Pipeline** | Core API orchestrates private evidence bytes via authenticated server-to-server `Authorization: Bearer` calls (`IntelligenceClient`). Runs `pytesseract` + Pillow (with Gemini Vision fallback), structured 8-category classification (Gemini + deterministic regex baseline), and transparent 5-factor Review Priority scoring (`0.30*T + 0.25*F + 0.20*E + 0.15*D + 0.10*P`), never fabricating data on upstream errors. | [`services/api/app/core/intelligence_client.py`](services/api/app/core/intelligence_client.py) · [`services/intelligence/app/ocr/ocr.py`](services/intelligence/app/ocr/ocr.py) · [`services/intelligence/app/risk/compute.py`](services/intelligence/app/risk/compute.py) |
| **PatternGraph Network Analysis** | Combines explicit `incident_links` with `NetworkX` content-similarity heuristics (`_significant_word_overlap`) while distinguishing user-reported links from algorithmic suggestions. | [`services/intelligence/app/graph/builder.py`](services/intelligence/app/graph/builder.py) · [`apps/web/components/patterns/pattern-graph-view.tsx`](apps/web/components/patterns/pattern-graph-view.tsx) |
| **Fail-Closed Auth & Supabase RLS** | Supports Supabase `HS256`/`RS256`/`ES256` JWKS JWT verification, strips `none`-alg tokens, derives owner ID exclusively from verified claims, isolates every table with PostgreSQL RLS policies, and sets `X-Frame-Options: DENY` + `no-store` cache headers. | [`services/api/app/auth/verifier.py`](services/api/app/auth/verifier.py) · [`supabase/migrations/0002_rls_policies.sql`](supabase/migrations/0002_rls_policies.sql) · [`apps/web/next.config.ts`](apps/web/next.config.ts) |
| **ReportLab JusticeBridge Dossiers** | Compiles chronological PDF packages with XML-escaped user strings (`xml.sax.saxutils.escape`), verified evidence SHA-256 hashes, explicit AI-assistance disclosures, and private download caching headers. | [`services/api/app/reports/pdf_builder.py`](services/api/app/reports/pdf_builder.py) · [`services/api/app/reports/router.py`](services/api/app/reports/router.py) |
| **Pink/Rose Design System & Isolation** | Cohesive Dark Plum (`#38202F`), Primary Rose (`#C65D89`), and Blush (`#FFF9FB`) token architecture with scoped `@custom-variant dark` class rules in Tailwind v4 so system dark mode never leaks contrast bugs into light-mode views. | [`apps/web/app/globals.css`](apps/web/app/globals.css) |

---

## 🏗️ System Architecture

```mermaid
flowchart LR
    User(["User Browser / PWA<br/>Next.js 16 + Leaflet/CARTO + @xyflow/react"]) -->|"HTTPS + Supabase JWT"| Proxy["apps/web/proxy.ts<br/>Auth Gate & Public /relay/* Route"]
    Proxy --> Core["Core FastAPI Service (:8000)<br/>Incidents · EvidenceVault · Sentinel · SafeCircle · Reports"]

    Core <-->|"Service Role / RLS Policies"| PG[("Supabase PostgreSQL<br/>9 Isolated User Tables")]
    Core <-->|"Private Byte Upload & Verify"| Bucket[("Supabase Storage<br/>Private Buckets Only")]
    Core -->|"Cross-Track & Speed Rules"| Sentinel["Sentinel Anomaly Engine<br/>(rules.py + Dispatch)"]
    Core -->|"Chronological ReportLab PDF"| Reports["JusticeBridge Builder<br/>(pdf_builder.py)"]

    Core -->|"Server-to-Server Bearer Token"| Intel["Intelligence FastAPI Service (:8001)"]
    subgraph Intel ["Intelligence Microservice (services/intelligence)"]
        OCR["Tesseract OCR / Gemini Vision"]
        Cls["Gemini + Deterministic Classifier"]
        Risk["5-Factor Priority Scorer"]
        Graph["NetworkX PatternGraph"]
    end

    Responder(["Trusted Contact / Responder<br/>Any Mobile Browser · 0 App Installs"]) -->|"GET/POST /relay/{token}"| Core
```

### 📂 Repository Structure

```text
shepherd-redshift/
├── .github/
│   ├── workflows/ci.yml              # GitHub Actions CI: Web Vitest/Typecheck/Build + API & Intelligence Pytest
│   └── pull_request_template.md      # Team ownership & security review PR checklist
├── apps/web/                         # Next.js 16 (App Router + Turbopack) PWA Frontend
│   ├── app/
│   │   ├── (app)/                    # Dashboard, Incidents, EvidenceVault, ThreatLens, PatternGraph, Sentinel, SafeCircle, JusticeBridge, Settings
│   │   ├── (auth)/                   # Sign-in (/login) & Sign-up (/signup) with 1-Click Demo Testing Account
│   │   ├── relay/[token]/            # Zero-auth public Rescue Relay responder portal
│   │   └── presentation.css / page.tsx
│   ├── components/                   # Modular UI views (Sentinel, SafeRouteMap, PatternGraph, EvidenceVault, ThreatLens, JusticeBridge)
│   ├── lib/api/                      # Typed Core API client + isolated Demo Mode mock adapter (seed, sentinel, safety, analysis)
│   ├── proxy.ts                      # Next.js 16 route gate + /relay/* public dispatch pass-through
│   └── tests/                        # Vitest suite (54 unit & adapter tests)
├── services/
│   ├── api/                          # Core FastAPI Backend (:8000)
│   │   ├── app/auth/                 # Supabase HS256/RS256/ES256 JWKS JWT verification & owner dependencies
│   │   ├── app/incidents/ & evidence/# Incident CRUD + magic-byte SHA-256 EvidenceVault endpoints
│   │   ├── app/sentinel/             # Monitoring lifecycle, Haversine/cross-track rules engine, Silent Assist & /relay routes
│   │   ├── app/safety/ & notifications/# SafeCircle contacts, check-in deadlines & notification dispatch
│   │   ├── app/reports/              # JusticeBridge ReportLab PDF builder & download routes
│   │   └── tests/                    # Core API Pytest suite (60 tests covering auth, E2E, Sentinel, SSRF/MIME & RBAC)
│   └── intelligence/                 # Intelligence Microservice (:8001)
│       ├── app/ocr/                  # pytesseract + Pillow + Gemini Vision fallback
│       ├── app/classifiers/          # Google Gemini JSON structured taxonomy + regex baseline classifier
│       ├── app/risk/ & graph/        # 5-factor weighted priority scoring & NetworkX PatternGraph builder
│       └── tests/                    # Intelligence Pytest suite (16 tests)
├── supabase/
│   ├── migrations/                   # Versioned PostgreSQL tables, RLS policies, private storage buckets & Sentinel schema
│   └── seed.sql                      # Clearly labelled synthetic demonstration records
├── deliverables/
│   └── SHEPHERD_7_Slide_Presentation.pptx
├── docs/
│   ├── screenshots/                  # 8 verified 1440x900 live & local workspace captures
│   ├── PRD.md · ARCHITECTURE.md · API_CONTRACTS.md · DATABASE.md · AI_DISCLOSURE.md
│   └── reviews/                      # Team member audit & integration reports
├── SHEPHERD_EXPLAINED.md             # Plain-language walkthrough, term glossary & real-world scenarios
├── LICENSE                           # MIT License
└── .env.example                      # Safe reference environment template (zero committed secrets)
```

---

## 🧪 Verified Testing & Security

Every check below was executed locally or observed live against the deployed infrastructure after the final visual and configuration updates:

| Layer | Verification Command / Target | Observed Result | Verified Coverage |
| :--- | :--- | :--- | :--- |
| **Web Unit & Adapter Tests** | `cd apps/web && pnpm test` (`vitest run`) | **54 / 54 Passing** (`6` files) | Mock seed integrity, Sentinel session/relay flow, ReportLab download guards, evidence/auth Zod validation, formatting & SHA-256 utilities |
| **TypeScript Static Check** | `cd apps/web && pnpm typecheck` (`tsc --noEmit`) | **Passed (`0` errors)** | Full strict App Router, API client & UI component type safety |
| **Production Web Build** | `cd apps/web && NEXT_PUBLIC_USE_MOCK_API=true pnpm build` | **18 / 18 Static Pages + 5 Dynamic Routes** | Turbopack compilation, proxy route gating, and route bundle verification *(run `pnpm lint` separately to inspect legacy hook lint notes)* |
| **Core API Pytest Suite** | `cd services/api && pytest -v` | **60 / 60 Passing** | HS256/none-alg JWT rejection, cross-user tenant isolation (`403`/`404`), magic-byte MIME spoofing rejection, SHA-256 verification, Sentinel relay, SafeCircle check-ins, PDF generation, and live E2E flow |
| **Intelligence API Suite** | `cd services/intelligence && pytest -v` | **16 / 16 Passing** | Server-to-server Bearer auth, malformed base64/MIME rejection, risk-factor weightings, and NetworkX incident graph generation |
| **Live Production Deployment** | [`getshepherd.vercel.app`](https://getshepherd.vercel.app/) | **HTTP `200`** (`0` console errors) | Landing hero, `/presentation` overview, `/login` Supabase Auth flow, and live Render Core API `/health` (`{"status":"ok","service":"core-api"}`) |

> **Security Hygiene Guarantee:** Real `.env` files remain strictly excluded via [`.gitignore`](.gitignore). Zero secrets, service-role keys, or real victim evidence exist in version control.

---

## 🚀 Quick Start

### Option 1 — Explore Live Production Deployment
Visit **[`https://getshepherd.vercel.app/`](https://getshepherd.vercel.app/)** for the live Vercel deployment connected to Render Core API and Supabase Auth (or browse the public overview at **[`https://getshepherd.vercel.app/presentation`](https://getshepherd.vercel.app/presentation)**).

---

### Option 2 — Run Locally (Instant Demo Mode — No Supabase Required)

```bash
git clone https://github.com/shreyvirmani/shepherd-redshift.git
cd shepherd-redshift/apps/web
npm install

# Run with synthetic mock adapter enabled (unlocks 1-Click Demo Login & /relay/demo-rescue)
cp .env.example .env.local
# Ensure NEXT_PUBLIC_USE_MOCK_API=true is set in apps/web/.env.local
npm run dev
```

Open **[`http://localhost:3000/login`](http://localhost:3000/login)** and click **`1-Click Demo Login`**, or open **[`http://localhost:3000/relay/demo-rescue`](http://localhost:3000/relay/demo-rescue)** directly to test the responder dispatch portal.

---

### Option 3 — Run Full 3-Service Stack Locally

1. **Configure Environment:** Copy `.env.example` to `.env` at root (or service-level `.env` files inside `apps/web/`, `services/api/`, and `services/intelligence/`). Set `AI_SERVICE_TOKEN` identically in `services/api` and `services/intelligence`, and leave `USE_IN_MEMORY_ADAPTER=true` for zero-DB local testing (or supply Supabase credentials).
2. **Start Intelligence Microservice (`:8001`):**
   ```bash
   python -m venv .venv && source .venv/bin/activate   # On Windows: .venv\Scripts\activate
   pip install -r services/intelligence/requirements.txt
   cd services/intelligence && uvicorn app.main:app --reload --port 8001
   ```
3. **Start Core FastAPI Backend (`:8000`):**
   ```bash
   pip install -r services/api/requirements.txt
   cd services/api && uvicorn app.main:app --reload --port 8000
   ```
4. **Start Next.js Web App (`:3000`):**
   ```bash
   cd apps/web && npm run dev
   ```

Run all 130 automated tests locally:

```bash
cd apps/web && npm test
cd ../../services/api && pytest -v
cd ../intelligence && pytest -v
```

---

## 📚 Documentation Index

| Document | Description |
| :--- | :--- |
| [`SHEPHERD_EXPLAINED.md`](SHEPHERD_EXPLAINED.md) | Plain-language deep dive covering every module, safety philosophy, glossary of terms, and real-life scenarios |
| [`docs/PRD.md`](docs/PRD.md) | Locked Product Requirements Document & safety guardrails |
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | 3-tier Next.js + Core FastAPI + Intelligence FastAPI service boundaries & ownership |
| [`docs/API_CONTRACTS.md`](docs/API_CONTRACTS.md) | REST contract specification, error envelopes & Pydantic schema definitions |
| [`docs/DATABASE.md`](docs/DATABASE.md) | PostgreSQL table relationships, UUID/TIMESTAMPTZ rules & Row-Level Security design |
| [`docs/AI_DISCLOSURE.md`](docs/AI_DISCLOSURE.md) | OCR/classification transparency rules, taxonomy definitions & limitation guarantees |
| [`deliverables/SHEPHERD_7_Slide_Presentation.pptx`](deliverables/SHEPHERD_7_Slide_Presentation.pptx) | Exported 7-slide presentation deck (`Introduction` → `Future Scope`) |

---

## 📄 License & Contributors

Released under the **[MIT License](LICENSE)**.  
Engineered collaboratively for the **[`shreyvirmani/shepherd-redshift`](https://github.com/shreyvirmani/shepherd-redshift)** repository (`shreyvirmani` & `FL4K1`).

<div align="center">

<sub>Built with privacy-first cryptography, explainable intelligence, and calm typography for real-world safety workflows.</sub>

</div>
