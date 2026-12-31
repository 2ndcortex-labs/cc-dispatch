# CC Dispatch

**CC Dispatch** is an isolated, multi-Crew AI engineering system that lets you commission, supervise, and run containerized **Claude Code Crews** across multiple projects — without mixing secrets, billing, or codebases between organizations.

> **How to use this repository:** This repo is the **system map and implementation reference hub** for both humans and AI agents. It explains how every piece of CC Dispatch fits together and routes you to the exact component repository that owns each setup or workflow. **Do not clone this repo as a Works Admin or Superintendent workspace.**

---

## System Overview (How the Pieces Connect)

```mermaid
flowchart TB
  subgraph Planes["3 Operating Planes (Where You Work)"]
    WA["Master Works Admin\n(1 per Works · Desktop)\nBackend, Vault, Crews, Billing"]
    COM["Works Project Commissioner\n(1 per Project · Gemini Voice / Mobile)\nScoping, Guidebooks, Day 30+ Reviews"]
    SUP["Superintendent\n(1 per Crew · Desktop)\nDedicated Crew Steering"]
  end

  subgraph Control["Works Control Plane (Cloudflare + GCP)"]
    DASH["Works Dashboard\nCloudflare Worker + D1 Orderbook\n(Cloudflare Access Protected)"]
    AIG["1:1 Cloudflare AI Gateway (BYOK)\ncc-dispatch-<works>\nEdge LLM Keys · Logs · 3-Tier Routing"]
    GSM["Isolated GCP Secret Manager Vault\nPer-Works Credentials"]
  end

  subgraph Repos["Per-Works GitHub Repositories"]
    SD["cc-dispatch-super-docs\nProject Strategy, Mandated Guidebooks,\nCharters, Briefs, Handoffs, Notes"]
    GB["cc-dispatch-guidebooks\nWorks-Level Reusable\nGuidebook Templates"]
    TR["Target & Reference Repos\nYour Application Codebases"]
    NX["nexus-<crew>\nPer-Crew Working Memory"]
  end

  subgraph Runtime["Isolated Execution (Dedicated Railway Workspace)"]
    CREW["Crew Container(s) — 1..N per Project\nClaude Code (Chief + Workers) · /workspace\nRO .project-guidebooks/ · /terminal & -preview"]
  end

  WA -->|"provisions & deploys"| DASH
  WA -->|"populates"| GSM
  WA -->|"provisions"| CREW
  COM -->|"voice/text via /mcp/project"| DASH
  COM -->|"edits docs & project guidebooks"| SD
  COM -->|"curates works templates"| GB
  SUP -->|"reads/writes Orderbook & hydrates"| DASH
  SUP -->|"steers over Tunnel MCP"| CREW
  DASH -->|"routes API-mode Crews"| AIG
  DASH -->|"syncs repos & RO project guidebooks"| CREW
  CREW -->|"builds & commits"| TR
  CREW -->|"maintains state"| NX
```

---

## Core Building Blocks & Relationships

| Component | Cardinality | Purpose & Isolation Boundary |
| :--- | :--- | :--- |
| **Works** | **1 per Org / Environment** *(Preferred SOP: `1 GitHub Org → 1 Works → 1 Railway Workspace → 1 Cloudflare AI Gateway` + 1 GCP Secret Manager vault)* | The top-level isolated deployment unit. Owns one Cloudflare Worker + D1 Dashboard, one Zero Trust Access roster, one dedicated Railway Workspace, one 1:1 Cloudflare AI Gateway (`cc-dispatch-<works>`), and one GCP Secret Manager vault. |
| **Project** | **1..N per Works** | A product or initiative inside a Works. Holds strategic docs in `cc-dispatch-super-docs/projects/<project>/`, Work Orders, Target (R/W) and Reference (RO) repos, and Project Default 3-Tier API routing. |
| **Crew** | **1..N per Project** *(1 per architectural plane)* | An isolated Railway container running Claude Code on a persistent `/workspace` volume behind Cloudflare Tunnel & Access. Comes in two types: **Roadwork** (full structured Chief + Workers framework in `nexus-<crew>`) or **Utility** (lightweight Claude Code workspace). |
| **Guidebooks** | **3-Tier Derivation Hierarchy:**<br>1. Org Templates *(optional RO)*<br>2. Works Templates<br>3. Project Mandates | Architectural & technical SOPs that flow downward by derivation (never a single static repo):<br>• **Tier 1 — Org Templates *(optional, RO via `SCL_ORG_GUIDEBOOKS_REPO`)*:** Broad upstream starting-point templates above any single Works; drawn upon to derive lower-tier guidebooks, never applied directly to Projects or Crews.<br>• **Tier 2 — Works Templates (`<org>/cc-dispatch-guidebooks`, auto-discovered per Works):** Works-scoped reusable templates (R/W for Commissioners & Operators; drawn upon when scoping Projects).<br>• **Tier 3 — Project Mandates (`projects/<project>/guidebooks/<slug>.md`, Commissioner jurisdiction):** Operative, mandated architectural SOPs for a specific Project — auto-hydrated & enforced by every 1:1 Crew Super and synced read-only (membrane-pure) to Crews at `/workspace/.project-guidebooks/`. |

---

## The 3 Operating Planes (Roles & Tools)

CC Dispatch separates **infrastructure administration**, **day-to-day execution leadership**, and **strategic voice commissioning** into three distinct session roles so they never step on each other:

| Plane | Session Role | Count | Preferred Tool | Where It Lives |
| :--- | :--- | :--- | :--- | :--- |
| **1. Works Admin** | **Master Works Admin** — stand up or rotate a Works (GCP vault, Dashboard deploy, Cloudflare Access & AI Gateway) and provision, bill, or retire Crews | **1 per Works** | **Antigravity** *(preferred)*, Codex, Claude Desktop (Code), or CLI | Inside your **`cc-dispatch-<works>`** desktop workspace *(never runs Superintendent shifts)* |
| **2. Commissioning** | **Works Project Commissioner** — brainstorm ideas, commission new Projects, curate Works Guidebooks, and run Day 30+ ongoing reviews hands-free | **1 per Project** *(1:1)* | **Gemini app** *(preferred for Live phone voice)*, Codex, Claude, or ChatGPT | Connected via two interactive connectors (once per Gemini account + once per Works) |
| **3. Supervision** | **Superintendent ("Super")** — lead a single Crew day-to-day, steer its Chief & Workers over Tunnel MCP, verify live previews, and manage Work Orders & handoffs | **1 per Crew** *(1:1)* | **Antigravity** *(preferred)*, Codex, Claude Desktop (Code), or CLI | A dedicated chat session per Crew in **`cc-dispatch-<works>`**, **or** a **Supervision-Only workspace** on another machine (no admin credentials) |

### Key Rules That Keep the Roles Clean
- **Clear 3-level ownership:** **1 Master Works Admin per Works** → **1 Commissioner per Project** → **1 Superintendent per Crew** (each Crew has at most 1 active Super shift at a time; launching a new shift automatically ends the prior shift on that Crew).
- **Automatic Project-wide alignment across Crew Supers:** At shift start, every 1:1 Crew Super automatically hydrates its parent Project's shared alignment docs (`northstar.md`, `manifesto.md`, `geometry.md`, cross-plane `DECISIONS.md`, `COMMISSIONER_NOTES.md`, and mandated Project guidebooks in `projects/<project>/guidebooks/*.md`) alongside its own Crew docs (`BRIEF.md`, `HANDOFF.md`, `PLAYBOOK_local.md`, `charter.md`). Supers enforce mandated Project guidebooks and coordinate cross-plane rulings via `projects/<project>/DECISIONS.md` and Super-to-Super Dispatch orders (`/api/orders/super`).
- **Zero-collision communication:** The Commissioner writes strategic Project docs, `COMMISSIONER_NOTES.md`, and Work Orders through the Works Dashboard; each Crew's Superintendent hydrates Project + Crew docs at shift start and drives that single Crew without blocking on other Crews; Crews build in Target repos and report status back to the Orderbook.
- **Zero raw LLM keys on Crews:** Metered API Crews route exclusively through the Works' **1:1 Cloudflare AI Gateway (BYOK)** with **3-Tier Model Assignment** (`opus` / `sonnet` / `haiku` slots for **Chief (Main Session Agent)** and **Workers (Sub-Agents)**). Raw provider keys live only at Cloudflare's edge — never in D1, GSM, or Crew containers.

---

## Documents by Plane & Membrane Boundary

CC Dispatch keeps strategic, supervisory, and build-system documents strictly separated across **four planes**. Only **`charter.md`** and **mandated Project guidebooks (`projects/<project>/guidebooks/<slug>.md`)** ever cross the membrane into a Crew's Claude Code session — every other Super/Commissioner document and template store stays strictly outside the Crew.

### 1. Works Plane *(Works-Wide Standards & Templates)*

| Document & Location | Purpose | Written By | Read By | Crosses to Crew? |
| :--- | :--- | :--- | :--- | :--- |
| **`shared/PLAYBOOK.md`** *(in `<org>/cc-dispatch-super-docs`)* | Works-wide Superintendent governance, safety invariants, and Decision Rubric | Operator / Works Admin | All Crew Supers (auto-hydrated first) | No |
| **`<slug>.md`** *(Tier 2 — Works Templates in `<org>/cc-dispatch-guidebooks`, auto-discovered per Works)* | Works-scoped reusable architectural & SOP templates (authored directly or derived from Tier 1; drawn upon to derive Tier 3 Project guidebooks) | Commissioner / Operator / Super | Commissioners, Operators, Supers | No *(derived into Project guidebooks)* |
| **Optional Org Template Ref** *(Tier 1 — Works config `SCL_ORG_GUIDEBOOKS_REPO`, unset by default)* | Optional read-only upstream org-level starting templates above individual Works (omitting Tier 1 leaves Tiers 2 & 3 operating normally) | External / Org Maintainers | Commissioners & Operators (RO only) | No *(never exposed to Crews)* |

### 2. Project / Commissioning Plane *(Shared Across All 1:1 Crew Supers on a Project)*

Stored in **`<org>/cc-dispatch-super-docs/projects/<project>/`** — automatically hydrated at shift start by every Crew Super on that Project so sibling Crews stay aligned:

| Document | Purpose | Written By | Read By | Crosses to Crew? |
| :--- | :--- | :--- | :--- | :--- |
| **`northstar.md`** | Enduring purpose, measurable outcomes, and explicit non-goals | Commissioner / Operator | All Project Crew Supers (RO) | No *(compiled into `charter.md`)* |
| **`manifesto.md`** | Craft convictions, ranked trade-offs, and hard red lines | Commissioner / Operator | All Project Crew Supers (RO) | No *(compiled into `charter.md`)* |
| **`geometry.md`** | Decomposition into independent planes (= Crews), ownership boundaries, inter-plane contracts, Crew Types (`Roadwork` vs. `Utility`), and per-plane tech stacks | Commissioner / Operator | All Project Crew Supers (RO) | No *(relevant plane compiled into `charter.md`)* |
| **`guidebooks/<slug>.md`** | **Mandated Project Guidebooks** — architectural & technical SOPs tailored to this Project (derived from Works/Org templates) | Commissioner / Operator *(Commissioner jurisdiction)* | All Project Crew Supers (enforced as mandated architecture) + **synced read-only to Crews** | **Yes** *(must be 100% membrane-pure; synced RO to `/workspace/.project-guidebooks/`)* |
| **`DECISIONS.md`** | Project-wide and cross-plane rulings (shared API/schema contracts, auth/error formats, vendor rulings affecting >1 Crew) | Commissioner / Operator / Supers (`project-save`) | Commissioner & all Project Crew Supers | No |
| **`COMMISSIONER_NOTES.md`** | Asynchronous Commissioner-owned quick notes, course corrections, and nudges for Supers | Commissioner only *(single-writer)* | All Project Crew Supers (RO, auto-hydrated) | No |

### 3. Crew Supervision Plane *(Scoped 1:1 to One Crew's Superintendent)*

Stored in **`<org>/cc-dispatch-super-docs/projects/<project>/crews/<crew>/`** — sparse-checked out only for that Crew's Super (sibling Crews' private folders are isolated):

| Document | Purpose | Written By | Read By | Crosses to Crew? |
| :--- | :--- | :--- | :--- | :--- |
| **`charter.md`** | Self-contained Build-System contract compiled from Project `northstar.md`, `manifesto.md`, and this Crew's plane/stack in `geometry.md` | Commissioner / Operator *(Charter Guard protects live Crews)* | Crew's Super + **seeded into Crew** | **Yes** *(must be 100% membrane-pure)* |
| **`BRIEF.md`** | Concrete operational reality for this Crew (attached repos, environments, current horizon, required tooling secret *key names* — zero values, hard constraints) | Commissioner / Operator / Crew's Super | Crew's Super | No |
| **`PLAYBOOK_local.md`** | Delta-only Super overrides to `shared/PLAYBOOK.md` (autonomy vs. escalation, preview gates, pacing) | Operator / Commissioner | Crew's Super (RO) | No |
| **`HANDOFF.md`** | Rolling shift-to-shift state log (completed work, active Work Order, blockers, preview URLs, next 1–3 steps) | Crew's Super *(every milestone & end of shift)* | Next Super shift & Commissioner | No |
| **`DECISIONS.md`** | Crew-local settled rulings affecting only this Crew's plane | Crew's Super | Next Super shift & Commissioner | No |
| **`notes/*.md`** | Optional Crew-specific working specs or reference notes | Crew's Super | Crew's Super | No |

### 4. Crew Execution / Build-System Plane *(Inside the Crew Container & Its Repos)*

Owned directly by the Crew's Claude Code session (**Chief** + **Workers**) — Supers never write directly to `nexus-<crew>`:

| Artifact & Location | Purpose | Written By | Read By |
| :--- | :--- | :--- | :--- |
| **`nexus-<crew>/roadwork/charter.md`** *(Roadwork)* or **`/workspace/charter.md`** *(Utility)* | Seeded Build-System copy of `charter.md` (sole strategic doc crossing the membrane) | Seeded via Crew at stand-up | Crew (Chief & Workers) |
| **`/workspace/.project-guidebooks/<slug>.md`** | Read-only synced copies of the Project's mandated guidebooks (zero Crew git access to `super-docs` or template repos) | Synced by Dispatch Worker | Crew (Chief & Workers, RO) |
| **`nexus-<crew>/`** *(working memory & plans)* | Crew's internal engineering plans and working memory | Crew only *(single-writer)* | Crew (R/W) · Commissioner (RO via `read_project_nexus`) |
| **Target Repos (R/W) & Reference Repos (RO)** | Versioned application codebases attached via the Dashboard FGT Vault | Crew *(Target repos only)* | Crew · Operator |

---

## The 2 Web Surfaces (What You Open in a Browser)

1. **Works Dashboard (`https://<works-host>`):** Live fleet status across every Project and Crew, Work Orders & Suggestion Box, `🏛️ + Commissioner` launcher, `🔑 API Keys` (Project Defaults + Cloudflare AI Gateway BYOK link), per-Crew `💳 Billing` (switch between **Claude Sub** and **Project API Keys** with zero Railway restarts), Target/Reference repo vault, and native `👥 Access` (**Operator** vs. **Preview Only** team sharing).
2. **Per-Crew Browser Terminals & Live Previews (`https://<crew>.<domain>/terminal`):** Watch any Crew's Claude Code session live or take over directly (typing auto-pauses the Superintendent so you never collide), enter per-Crew dev keys via masked `/tooling-secrets`, and open shareable app (`https://<crew>-preview.<domain>`) or Roadwork doc previews (`/__roadwork/`).

---

## Implementation Path ("Start Here")

Follow these repositories in order — each owning README contains the complete, up-to-date step-by-step instructions for its plane:

1. **Stand up a Works (Day 0 — Required First):**
   Go to **[`cc-dispatch-works`](https://github.com/2ndcortex-labs/cc-dispatch-works#readme)** to create your `cc-dispatch-<works>` workspace, configure your isolated GCP Secret Manager vault, deploy the Cloudflare Worker + D1 Dashboard + 1:1 AI Gateway (BYOK), and provision Crews.
2. **Connect Voice / Mobile Commissioning *(recommended — or add anytime after your Dashboard is live)*:**
   Go to **[`cc-dispatch-commissioners`](https://github.com/2ndcortex-labs/cc-dispatch-commissioners#readme)** to add the one-time Gemini/Codex Commissioner Specs connector + `/works-project-commissioner` Skill, connect your deployed Works, and launch voice-driven Project scoping or ongoing reviews.
3. **Run Superintendent Shifts (1 per Crew — Same Machine or Supervision-Only Machine):**
   Go to **[`cc-dispatch-super`](https://github.com/2ndcortex-labs/cc-dispatch-super#readme)** (or click **`👷 Super`** directly on any Crew card in your Works Dashboard) to launch a 1:1 Superintendent session for a Crew in your existing `cc-dispatch-<works>` workspace — or set up a lightweight Supervision-Only machine for a teammate or second laptop without Works Admin credentials.

---

## Repository Directory

### Platform Repositories (`2ndcortex-labs`)

| Repository | Purpose | Primary Audience | Guide |
| :--- | :--- | :--- | :--- |
| **`cc-dispatch`** *(this repo)* | System architecture map, component relationships, standing Works upgrade registry, and implementation router | Humans & AI Agents | [README.md](./README.md) · [WORKS_UPGRADES.md](./WORKS_UPGRADES.md) · [AGENTS.md](./AGENTS.md) |
| **`cc-dispatch-works`** | Control plane & backend infrastructure (Dashboard Worker, D1 Orderbook, Railway Crew image, GSM & deploy scripts, Works Admin skills) | Master Works Admin | [README.md](https://github.com/2ndcortex-labs/cc-dispatch-works#readme) |
| **`cc-dispatch-super`** | Lightweight runtime-only workspace for running Superintendent sessions (no admin infra or secrets) | Superintendents (Desktop / Team) | [README.md](https://github.com/2ndcortex-labs/cc-dispatch-super#readme) |
| **`cc-dispatch-commissioners`** | Public Commissioner Constitution, Voice Stand-Up Skill, Guidebook Skill, and Gemini/Codex connector setup | Commissioners (Voice / Mobile) | [README.md](https://github.com/2ndcortex-labs/cc-dispatch-commissioners#readme) |

### Per-Works Repositories *(Auto-Created During Setup & Provisioning)*

You do not clone or create these manually — `cc-dispatch-works` creates and wires them automatically inside your target GitHub Organization:

| Repository Pattern | Created By | Purpose |
| :--- | :--- | :--- |
| **`<org>/cc-dispatch-super-docs`** | `works-setup-gsm.sh` | Per-Works strategic & operational docs for every Project (`northstar.md`, `manifesto.md`, `geometry.md`, mandated `guidebooks/<slug>.md`, `BRIEF.md`, `PLAYBOOK_local.md`, `HANDOFF.md`, `COMMISSIONER_NOTES.md`, `charter.md`). |
| **`<org>/cc-dispatch-guidebooks`** | `works-setup-gsm.sh` | Works-level reusable guidebook template store (R/W for Commissioners & Operators; drawn upon to derive mandated Project guidebooks). |
| **`<org>/nexus-<crew>`** | Crew provisioning (`Dashboard` / `bootstrap`) | Per-Crew engineering plans and working memory (R/W for the Crew, RO for Commissioners via `read_project_nexus`). |
| **Target & Reference Repos** | Your existing product repos | Application codebases attached to a Project via the Dashboard (`Target` = R/W for Crews; `Reference` = RO context). |

---

## Standing Works Upgrade List (For Existing Works)

Running one or more live Works? Check **[`WORKS_UPGRADES.md`](./WORKS_UPGRADES.md)** — the standing change list for **Master Works Admin agents** (and operators) detailing every platform update that requires a token update, Dashboard redeploy, GSM setting, Railway Crew redeploy, or Gemini Skill refresh, with exact check and apply instructions.

---

## For AI Agents

If you are an AI agent reading this repository to help an operator implement or use CC Dispatch, see **[`AGENTS.md`](./AGENTS.md)** for the exact intent-to-repository routing table.
