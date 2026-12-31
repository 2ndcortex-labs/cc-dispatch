# AGENTS.md — CC Dispatch Implementation Router

This repository (`2ndcortex-labs/cc-dispatch`) is a **read-only documentation and navigation hub** for the CC Dispatch ecosystem.

## Hard Boundary Rules
1. **Never initialize a Works, store secrets, run Works Admin skills, or run Superintendent shifts inside this repository.**
2. **Do not duplicate setup instructions from component repositories.** Always direct the user (or fetch instructions directly) from the owning repository below.

## Intent-to-Repository Routing Table

| User Intent | Owning Repository | Entry Document |
| :--- | :--- | :--- |
| Understand how CC Dispatch works, roles, planes, or repo relationships | `2ndcortex-labs/cc-dispatch` *(this repo)* | [`README.md`](./README.md) |
| Check whether an existing Works needs platform updates (Dashboard redeploy, token scopes, Railway Crew image, Gemini Skill) | `2ndcortex-labs/cc-dispatch` *(this repo)* | [`WORKS_UPGRADES.md`](./WORKS_UPGRADES.md) |
| Stand up a new Works, rotate secrets, deploy/upgrade the Dashboard, configure Cloudflare AI Gateway (BYOK), or provision/bill Crews | `2ndcortex-labs/cc-dispatch-works` | https://github.com/2ndcortex-labs/cc-dispatch-works#readme |
| Supervise a Crew (1:1 per Crew, in an existing `cc-dispatch-<works>` workspace or on a Supervision-Only machine) | `2ndcortex-labs/cc-dispatch-super` | https://github.com/2ndcortex-labs/cc-dispatch-super#readme |
| Set up a phone/voice Works Project Commissioner in Gemini or Codex, or read the Commissioning Constitution & Skills | `2ndcortex-labs/cc-dispatch-commissioners` | https://github.com/2ndcortex-labs/cc-dispatch-commissioners#readme |

## Document Ownership & Plane Boundaries (For Agents)

When guiding operators or referencing CC Dispatch docs, preserve these strict plane & membrane boundaries:

| Plane | Repo & Path | Canonical Files | Writer(s) | Crosses Membrane to Crew? |
| :--- | :--- | :--- | :--- | :--- |
| **Works** | `<org>/cc-dispatch-super-docs/shared/` | `PLAYBOOK.md` | Operator / Works Admin | No |
| **Org Templates *(Tier 1, Optional RO)*** | External repo configured on Works via `SCL_ORG_GUIDEBOOKS_REPO` *(unset by default)* | `<slug>.md` | External / Org Maintainers *(Works reads RO only)* | No *(upstream starting templates only; never exposed to Crews)* |
| **Works Templates *(Tier 2, Per-Works R/W)*** | `<org>/cc-dispatch-guidebooks/` *(auto-discovered per Works)* | `<slug>.md` | Commissioner / Operator / Super | No *(drawn upon to derive Tier 3 Project guidebooks)* |
| **Project / Commissioning *(Tier 3 Mandates)*** | `<org>/cc-dispatch-super-docs/projects/<project>/` | `northstar.md`, `manifesto.md`, `geometry.md`, `guidebooks/<slug>.md`, `DECISIONS.md`, `COMMISSIONER_NOTES.md` | Commissioner / Operator *(Supers may append cross-plane rulings to `DECISIONS.md` via `project-save`; `COMMISSIONER_NOTES.md` & `guidebooks/*.md` are Commissioner-owned)* | **`guidebooks/<slug>.md` ONLY** *(synced RO to `/workspace/.project-guidebooks/`; must be 100% membrane-pure)* |
| **Crew Supervision (1:1)** | `<org>/cc-dispatch-super-docs/projects/<project>/crews/<crew>/` | `charter.md`, `BRIEF.md`, `PLAYBOOK_local.md`, `HANDOFF.md`, `DECISIONS.md`, `notes/*.md` | `charter.md` & `PLAYBOOK_local.md`: Commissioner/Operator; `BRIEF.md`, `HANDOFF.md`, `DECISIONS.md`, `notes/*`: Crew's Super | **`charter.md` ONLY** *(must be 100% membrane-pure)* |
| **Crew Execution (Build System)** | `/workspace/.project-guidebooks/` + `<org>/nexus-<crew>` + Target/Reference Repos | Seeded `charter.md`, RO `.project-guidebooks/*.md`, Crew plans, Target code | Crew (Claude Code) single-writer on `nexus-<crew>` & Target repos *(Commissioner has RO `read_project_nexus`)* | Lives inside Crew |

- **Membrane Rule:** Never expose Super/Commissioner/Dispatch filenames (`northstar.md`, `manifesto.md`, `geometry.md`, `BRIEF.md`, `HANDOFF.md`, `PLAYBOOK.md`, `COMMISSIONER_NOTES.md`) or roles to a Crew's Claude Code session.
- **Auto-Hydration & Mandate:** Every 1:1 Crew Super hydrates **Works** (`shared/PLAYBOOK.md`) + **Project** (all Project docs + `projects/<project>/guidebooks/*.md`) + **its own Crew folder** at shift start (`super-docs.sh hydrate <crew>`) and enforces mandated Project guidebooks.

## Quick Workspace Rule for Operators
- **Works Admin + Superintendents (primary machine):** Create and select a dedicated local workspace folder named `cc-dispatch-<works>`, clone `cc-dispatch-works` there, keep one dedicated **Master Works Admin** chat session, and open a separate **Superintendent** chat session per Crew (launched via **`👷 Super`** on each Crew card).
- **Supervision-Only machine (second laptop / teammate):** Clone `cc-dispatch-super` into a clean workspace folder (no Works Admin credentials).
- **Commissioning (voice / mobile):** Configure the Gemini app (or Codex) Connectors + `works-project-commissioner` Skill per `cc-dispatch-commissioners`.
