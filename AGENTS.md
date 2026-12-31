# AGENTS.md — CC Dispatch Implementation Router

This repository (`2ndcortex-labs/cc-dispatch`) is a **read-only documentation and navigation hub** for the CC Dispatch ecosystem.

## Hard Boundary Rules
1. **Never initialize a Works, store secrets, run Works Admin skills, or run Superintendent shifts inside this repository.**
2. **Do not duplicate setup instructions from component repositories.** Always direct the user (or fetch instructions directly) from the owning repository below.

## Intent-to-Repository Routing Table

| User Intent | Owning Repository | Entry Document |
| :--- | :--- | :--- |
| Understand how CC Dispatch works, roles, planes, or repo relationships | `2ndcortex-labs/cc-dispatch` *(this repo)* | [`README.md`](./README.md) |
| Stand up a new Works, rotate secrets, deploy/upgrade the Dashboard, configure Cloudflare AI Gateway (BYOK), or provision/bill Crews | `2ndcortex-labs/cc-dispatch-works` | https://github.com/2ndcortex-labs/cc-dispatch-works#readme |
| Supervise a Crew (1:1 per Crew, in an existing `cc-dispatch-<works>` workspace or on a Supervision-Only machine) | `2ndcortex-labs/cc-dispatch-super` | https://github.com/2ndcortex-labs/cc-dispatch-super#readme |
| Set up a phone/voice Works Project Commissioner in Gemini or Codex, or read the Commissioning Constitution & Skills | `2ndcortex-labs/cc-dispatch-commissioners` | https://github.com/2ndcortex-labs/cc-dispatch-commissioners#readme |
| Browse or author org-wide starter Roadwork guidebook templates (for standalone Roadwork; per-Works templates live in `<org>/cc-dispatch-guidebooks`) | `2ndcortex-labs/organizational-guidebooks` | https://github.com/2ndcortex-labs/organizational-guidebooks#readme |

## Document Ownership & Plane Boundaries (For Agents)

When guiding operators or referencing CC Dispatch docs, preserve these strict plane & membrane boundaries:

| Plane | Repo & Path | Canonical Files | Writer(s) | Crosses Membrane to Crew? |
| :--- | :--- | :--- | :--- | :--- |
| **Works** | `<org>/cc-dispatch-super-docs/shared/` | `PLAYBOOK.md` | Operator / Works Admin | No |
| **Works (Guidebooks)** | `<org>/cc-dispatch-guidebooks/` | `<slug>.md` | Commissioner / Operator / Super | **Yes** *(RO via `ROADWORK_CONFIG`; membrane-pure)* |
| **Project / Commissioning** | `<org>/cc-dispatch-super-docs/projects/<project>/` | `northstar.md`, `manifesto.md`, `geometry.md`, `DECISIONS.md`, `COMMISSIONER_NOTES.md` | Commissioner / Operator *(Supers may append cross-plane rulings to `DECISIONS.md` via `project-save`; `COMMISSIONER_NOTES.md` is Commissioner-only)* | No *(compiled into `charter.md`)* |
| **Crew Supervision (1:1)** | `<org>/cc-dispatch-super-docs/projects/<project>/crews/<crew>/` | `charter.md`, `BRIEF.md`, `PLAYBOOK_local.md`, `HANDOFF.md`, `DECISIONS.md`, `notes/*.md` | `charter.md` & `PLAYBOOK_local.md`: Commissioner/Operator; `BRIEF.md`, `HANDOFF.md`, `DECISIONS.md`, `notes/*`: Crew's Super | **`charter.md` ONLY** *(must be 100% membrane-pure)* |
| **Crew Execution (Build System)** | `<org>/nexus-<crew>` + Target/Reference Repos | `roadwork/charter.md` *(or `/workspace/charter.md`)*, `roadwork/guidebooks/<slug>.md`, Roadwork plans, Target code | Crew (Claude Code) single-writer *(Commissioner has RO `read_project_nexus`)* | Lives inside Crew |

- **Membrane Rule:** Never expose Super/Commissioner/Dispatch filenames (`northstar.md`, `manifesto.md`, `geometry.md`, `BRIEF.md`, `HANDOFF.md`, `PLAYBOOK.md`, `COMMISSIONER_NOTES.md`) or roles to a Crew's Claude Code session.
- **Auto-Hydration:** Every 1:1 Crew Super hydrates **Works** (`shared/PLAYBOOK.md`) + **Project** (all 5 Project files) + **its own Crew folder** at shift start (`super-docs.sh hydrate <crew>`).

## Quick Workspace Rule for Operators
- **Works Admin + Superintendents (primary machine):** Create and select a dedicated local workspace folder named `cc-dispatch-<works>`, clone `cc-dispatch-works` there, keep one dedicated **Master Works Admin** chat session, and open a separate **Superintendent** chat session per Crew (launched via **`👷 Super`** on each Crew card).
- **Supervision-Only machine (second laptop / teammate):** Clone `cc-dispatch-super` into a clean workspace folder (no Works Admin credentials).
- **Commissioning (voice / mobile):** Configure the Gemini app (or Codex) Connectors + `works-project-commissioner` Skill per `cc-dispatch-commissioners`.
