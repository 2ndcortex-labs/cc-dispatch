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

## Quick Workspace Rule for Operators
- **Works Admin + Superintendents (primary machine):** Create and select a dedicated local workspace folder named `cc-dispatch-<works>`, clone `cc-dispatch-works` there, keep one dedicated **Master Works Admin** chat session, and open a separate **Superintendent** chat session per Crew (launched via **`👷 Super`** on each Crew card).
- **Supervision-Only machine (second laptop / teammate):** Clone `cc-dispatch-super` into a clean workspace folder (no Works Admin credentials).
- **Commissioning (voice / mobile):** Configure the Gemini app (or Codex) Connectors + `works-project-commissioner` Skill per `cc-dispatch-commissioners`.
