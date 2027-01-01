# CC Dispatch — Works Admin Standing Upgrade & Change List (`WORKS_UPGRADES.md`)

> **Purpose:** This is the canonical, standing upgrade registry for **Master Works Admin agents** (and human operators) managing live CC Dispatch Works deployments. Any time a platform change in `cc-dispatch-works` (or a companion repo) requires an action on existing Works — such as a Cloudflare token permission update, a Dashboard Worker redeploy, a GSM variable, a Railway Crew image redeploy, or a Gemini Skill refresh — it is logged here **newest-first** with exact check, apply, and verify instructions.

---

## Protocol for Works Admin Agents

When checking whether an existing Works needs updates (or when asked *"check for Works upgrades"* / *"bring this Works up to date"*):

1. **Fetch this file fresh** (never rely on a stale copy):
   - Raw URL: `https://raw.githubusercontent.com/2ndcortex-labs/cc-dispatch/main/WORKS_UPGRADES.md`
2. **Determine the Works' current local baseline** inside the `cc-dispatch-works` checkout:
   ```bash
   git fetch origin main --quiet
   git rev-parse --short HEAD
   git log --oneline HEAD..origin/main
   ```
   *(If `HEAD` is already at `origin/main`, still check each entry's **How to Check** step — the local repo may have been pulled without running `deploy-dispatch.sh`, updating GSM/tokens, or redeploying existing Railway Crews.)*
3. **Evaluate every entry in the Upgrade Registry below** (oldest-unapplied to newest, or group them):
   - **Shortcut Rule:** Pulling `cc-dispatch-works` `origin/main` and running `./scripts/deploy-dispatch.sh` **once** applies **all** Dashboard Worker, MCP, and idempotent D1 schema migrations up to `HEAD` in a single pass.
   - Prerequisite token/GSM changes (e.g., Cloudflare API Token permissions) must be completed **before** running `deploy-dispatch.sh`.
   - Railway Crew image updates and Gemini Skill refreshes are applied separately only where noted.
4. **Present a concise Upgrade Plan** to the Operator listing which IDs are **Pending** vs. **Already Applied** (and which are **Required** vs. **Optional**), and confirm before running mutating commands.
5. **Apply & Verify** using the exact steps in each entry, and never print raw secret values.

---

## Upgrade Registry (Newest First)

| Upgrade ID | Date | Min Commit (`cc-dispatch-works`) | Scope | Priority | Summary |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **[`UPG-2027-01-01-01`](#upg-2027-01-01-01)** | 2027-01-01 | `3ce1066` | Dashboard Worker | Optional *(Recommended UI improvement)* | Launch Commissioner `Convert Existing Chat` toggle + Specs-grounded prompts + `?` help + plain-English labels, inline AJAX-editable descriptions, & Project-first Day-0 card |
| **[`UPG-2026-12-31-01`](#upg-2026-12-31-01)** | 2026-12-31 | `8e3a953` | Dashboard Worker | Required *(especially on shared CF accounts & new Works)* | Fix brand-new Works zero-tunnel isolation leak (`Unassigned Crews`) & add Day-0 startup card |
| **[`UPG-2026-12-30-05`](#upg-2026-12-30-05)** | 2026-12-30 | `cdd64e5` | Railway Crew Image | Optional *(Recommended for Sub Crews)* | 26-hour idle Claude Sub auto-logout watchdog (`CLAUDE_IDLE_LOGOUT_HOURS=26`) |
| **[`UPG-2026-12-30-04`](#upg-2026-12-30-04)** | 2026-12-30 | `51351c5` | Dashboard Worker · Optional GSM · Gemini Skill | Required *(for Project Guidebooks)* | 3-layer Guidebooks: optional Works-level RO org template ref, Commissioner Project guidebooks, & curated RO Crew sync |
| **[`UPG-2026-12-30-03`](#upg-2026-12-30-03)** | 2026-12-30 | `931dc42` | Dashboard Worker · D1 *(auto-migrated)* | Required | Enforce 1:1 per-Crew Superintendents with auto-replacing shifts & Crew-card Super launcher |
| **[`UPG-2026-12-30-02`](#upg-2026-12-30-02)** | 2026-12-30 | `4ae81ad` | Cloudflare API Token · Dashboard Worker · CF BYOK | Required | Exclusive 1:1 Cloudflare AI Gateway (BYOK) & 3-Tier Model Assignment (`Chief` + `Workers`) |
| **[`UPG-2026-12-28-01`](#upg-2026-12-28-01)** | 2026-12-28 | `7104398` | GitHub Repos · Dashboard Worker · Gemini Connector | Required *(for older pre-12/28 Works)* | Per-Works `cc-dispatch-guidebooks` repo, `COMMISSIONER_NOTES.md`, & canonical `/mcp/project` route |

---

## Detailed Upgrade Instructions

### <a id="upg-2027-01-01-01"></a>`UPG-2027-01-01-01` — Launch Commissioner "Convert Existing Chat" Toggle, `?` Help & Inline-Editable Project Descriptions

- **Date:** 2027-01-01 · **Min Commit:** `3ce1066`
- **Applies To:** Dashboard Worker
- **Priority:** Optional *(Recommended Dashboard UI upgrade)*

#### What Changed
- Added a **`Convert Existing Chat to a Commissioner`** checkbox to the Launch Commissioner dialog (on both **Existing Project** and **New Project** forms, plus a live toggle on the generated Result screen) and grounded all 4 Commissioner kickoff prompts (fresh vs. convert × new/stub vs. existing docs) in the Works Project Commissioner Specs connector (`https://commissioners.cc-dispatch.app/mcp`), canonical output format adaptation, and clarifying questions.
- Added a **`?`** help button (`commissioner-launch`) on the Launch Commissioner modal header, replaced legacy `Revision Stand-Up` jargon with plain-English labels (**Generate Commissioner Prompt**, **Active Tokens**, single required **Starting Context / Notes** textarea), and detected fresh `+ Project` stubs (0 docs yet) so they receive the initial-scoping opener while preserving stub Display Name and description.
- Made each Road Project's description (`div.rp-brief`) **inline AJAX-editable** (click to edit, `Enter` to save via `PATCH /api/projects/:slug`, `Shift+Enter` for newline, `Esc` to cancel, poll-safe draft preservation).
- Updated the Day-0 empty-Works startup card so **`+ Create Project Stub`** is primary/first and cleaned up remaining stale `Project Brief` placeholder copy.

#### How to Check If Already Applied
- Check local repo: `git merge-base --is-ancestor 3ce1066 HEAD && echo OK || echo BEHIND`.
- Open **`🏛️ + Commissioner`** on the Dashboard to verify the **`?`** help button and **`Convert Existing Chat to a Commissioner`** checkbox, and hover/click any Project description to edit inline.

#### Apply Instructions
1. Pull latest `cc-dispatch-works` `main` and redeploy:
   ```bash
   git pull --ff-only origin main
   ./scripts/deploy-dispatch.sh --works <works>
   ```

#### Verify
- `deploy-dispatch.sh` prints `OK` for all post-deploy checks (`Worker & D1`, `Access Gate`, `Access Bypass`, `AI Gateway`).

---

### <a id="upg-2026-12-31-01"></a>`UPG-2026-12-31-01` — Brand-New Works Zero-Tunnel Isolation Fix & Day-0 Startup Card

- **Date:** 2026-12-31 · **Min Commit:** `8e3a953`
- **Applies To:** Dashboard Worker
- **Priority:** Required *(especially for new Works or any Works sharing a Cloudflare account with other Works)*

#### What Changed
- Fixed a multi-Works isolation bug in `listWorkerTunnels()` where a brand-new Works with **0** Crew tunnel CNAMEs in its Cloudflare zone fell back to discovering all `cc-*`/`rw-*` tunnels across the shared Cloudflare account — causing foreign Crews to appear as **`📦 Unassigned Crews`**.
- Replaced the stale empty-Works placeholder (which referenced the retired `📋 + Project Brief` button) with a clean Day-0 **"Ready to Start Your First Project"** startup card offering direct **`🏛️ + Commissioner`** and **`+ Project`** buttons.

#### How to Check If Already Applied
- Check local repo: `git merge-base --is-ancestor 8e3a953 HEAD && echo OK || echo BEHIND`.
- On an empty Works sharing a Cloudflare account, confirm zero foreign Crews appear under `📦 Unassigned Crews` and the Day-0 startup card renders cleanly.

#### Apply Instructions
1. Pull latest `cc-dispatch-works` `main` and redeploy the Works Dashboard:
   ```bash
   git pull --ff-only origin main
   ./scripts/deploy-dispatch.sh --works <works>
   ```

#### Verify
- `deploy-dispatch.sh` prints `OK` for all post-deploy checks (`Worker & D1`, `Access Gate`, `Access Bypass`, `AI Gateway`).
- Reload the Works Dashboard: empty Works show the Day-0 startup card with zero leaked `Unassigned Crews`.

---

### <a id="upg-2026-12-30-05"></a>`UPG-2026-12-30-05` — 26-Hour Idle Claude Sub Auto-Logout Watchdog

- **Date:** 2026-12-30 · **Min Commit:** `cdd64e5`
- **Applies To:** Railway Crew containers (`ghcr.io/2ndcortex-labs/cc-railway-worker`)
- **Priority:** Optional *(Recommended for any Crew using **Claude Sub** mode; automatic on newly provisioned Crews)*

#### What Changed
- `templates/railway-worker/gateway.mjs` now runs a periodic idle watchdog (every 10 minutes) that automatically signs out idle **Claude Sub** (`interactive`) sessions after **`CLAUDE_IDLE_LOGOUT_HOURS=26`** hours of inactivity (measured across Claude turns/replies, Super sends, `/terminal` HTTP/WebSocket activity, and `.credentials.json` mtime).
- Never interrupts an active turn (`claudeActivity === 'working'`) and never touches **Project API Keys (AI Gateway BYOK)** Crews.
- On timeout, sends `/exit` to an idle Claude tmux pane (preserving `lastSessionId`), runs `claude auth logout`, removes `.credentials.json`, and displays an idle sign-out notice on `/terminal` (next open auto-runs `claude auth login && cc-launch` to resume).

#### How to Check If Already Applied
- Newly provisioned Crews after `cdd64e5` have it automatically.
- For existing Railway Crews, check whether the container image was deployed after `2026-12-30T23:05Z` (or check Railway service deployment timestamp / `CLAUDE_IDLE_LOGOUT_HOURS` in the container env).

#### Apply Instructions
1. **No Dashboard redeploy required.** Wait for `Publish Worker Image` on `2ndcortex-labs/cc-dispatch-works` `main` to finish publishing `ghcr.io/2ndcortex-labs/cc-railway-worker:latest`.
2. For each existing Railway Crew that should receive the watchdog, trigger a **Redeploy** of that Crew's Railway service (via Railway Dashboard or CLI).
3. *(Optional per-Crew override)* Set `CLAUDE_IDLE_LOGOUT_HOURS=<hours>` in the Crew's Railway service variables (`0` disables auto-logout for that Crew).

#### Verify
- Confirm the Crew's `/health` returns `{"ok":true,"status":"ok"}` after redeploy and `/terminal` reconnects cleanly.

---

### <a id="upg-2026-12-30-04"></a>`UPG-2026-12-30-04` — 3-Layer Guidebooks, Project-Level Mandated Guidebooks & Curated RO Crew Delivery

- **Date:** 2026-12-30 · **Min Commit:** `51351c5`
- **Applies To:** Dashboard Worker · Optional GSM (`SCL_ORG_GUIDEBOOKS_REPO`) · Gemini Commissioner Skill
- **Priority:** Required *(for Project-level mandated guidebooks & updated Commissioner MCP tools)*

#### What Changed
- Established the **3-tier Guidebook derivation hierarchy** (never a single static repo):
  1. **Tier 1 — Org-Level Templates *(optional, read-only via `SCL_ORG_GUIDEBOOKS_REPO` in GSM → Worker var `ORG_GUIDEBOOKS_REPO`)*:** Broad upstream starting templates above individual Works, readable by Commissioners (`get_works_guidebook(source="org")`) and Dashboard `📚 Guidebooks`, never exposed to Crews. **Separate from Tier 2** — leaving it unset simply omits Tier 1 while Tiers 2 and 3 operate normally.
  2. **Tier 2 — Works-Level Templates (`<org>/cc-dispatch-guidebooks`, auto-discovered per Works):** Per-Works reusable R/W templates drawn upon when scoping Projects.
  3. **Tier 3 — Project-Level Mandated Guidebooks (`projects/<project>/guidebooks/<slug>.md`, Commissioner jurisdiction):** Operative architectural SOPs tailored to a specific Project (derived from Tier 2 and/or Tier 1). `/mcp/project` now exposes **8 tools** (adding `get_project_guidebook` and `upsert_project_guidebook` with secret-leak and membrane-purity guards); updates automatically notify Project Supers and sync read-only (`0444`) copies into online Crews at `/workspace/.project-guidebooks/<slug>.md` (zero Crew git access to `super-docs` or template stores). Dashboard Project headers display `📚 <slug>` preview chips.

#### How to Check If Already Applied
- Check local repo: `git merge-base --is-ancestor 51351c5 HEAD && echo OK || echo BEHIND`.
- On the live Dashboard, open a Project header or invoke `tools/list` on `/mcp/project` — `get_project_guidebook` and `upsert_project_guidebook` should be present (8 tools total).

#### Apply Instructions
1. Pull latest `cc-dispatch-works` `main`:
   ```bash
   git pull --ff-only origin main
   ```
2. *(Optional — Tier 1 Org Template Reference only; completely separate from this Works' Tier 2 `<org>/cc-dispatch-guidebooks` repo)* Only if you want this Works to **also** read upstream starter templates from an external org-wide guidebook template repo (read-only), set `SCL_ORG_GUIDEBOOKS_REPO=<org>/<repo>` in this Works' shared GSM secret before deploying:
   ```bash
   ./scripts/works-setup-gsm.sh --works <works> --set-shared-key SCL_ORG_GUIDEBOOKS_REPO
   ```
   *(If pointing to a private repo in a different GitHub org, ensure this Works' GitHub token has read access to it. Leaving `SCL_ORG_GUIDEBOOKS_REPO` unset only omits Tier 1 — Tier 2 Works templates and Tier 3 Project mandated guidebooks operate normally.)*
3. Redeploy the Works Dashboard (replace `<works>` with your Works slug; pass `--hostname <host>` if using a custom hostname):
   ```bash
   ./scripts/deploy-dispatch.sh --works <works>
   ```
4. *(If using Gemini / Codex Voice Commissioner)* Refresh the `works-project-commissioner` Skill description & instructions from https://github.com/2ndcortex-labs/cc-dispatch-commissioners#readme so the Commissioner knows about Project-level guidebooks and `upsert_project_guidebook`.

#### Verify
- `deploy-dispatch.sh` prints `OK` for all post-deploy checks (`Worker & D1`, `Access Gate`, `Access Bypass`, `AI Gateway`).
- Opening **`📚 Guidebooks`** on the Dashboard loads cleanly; Project headers display any mandated `projects/<project>/guidebooks/*.md` chips.

---

### <a id="upg-2026-12-30-03"></a>`UPG-2026-12-30-03` — 1:1 Per-Crew Superintendents & Auto-Replacing Shifts

- **Date:** 2026-12-30 · **Min Commit:** `931dc42`
- **Applies To:** Dashboard Worker · D1 (`project_supers` auto-migrated)
- **Priority:** Required

#### What Changed
- Enforced strict **1:1 Superintendent-to-Crew ownership** (`project_supers.crew_slug` column + index auto-migrated on first request via `ensureProjectSupersCrewColumn`).
- Launching a new Super shift on a Crew automatically ends any prior active shift on that Crew (eliminating stale shift pile-up).
- Removed top-bar `👷 + New Super` and Project-header `👷 + Super`; each **Crew card** now displays its own **`👷 Super`** badge (with live last Super send time) and launch button, and the Project header shows a read-only **`👷 X/Y Supervised`** rollup.

#### How to Check If Already Applied
- Check local repo: `git merge-base --is-ancestor 931dc42 HEAD && echo OK || echo BEHIND`.
- On the live Dashboard, confirm **`👷 Super`** appears on each Crew card (not in the top bar) and Project headers show **`👷 X/Y Supervised`**.

#### Apply Instructions
1. Pull latest `cc-dispatch-works` `main` and redeploy:
   ```bash
   git pull --ff-only origin main
   ./scripts/deploy-dispatch.sh --works <works>
   ```
   *(D1 migrates `project_supers` automatically — no manual SQL needed.)*

#### Verify
- Reload the Works Dashboard: zero D1 errors, each Crew card shows **`👷 Super`**, and Project headers show **`👷 X/Y Supervised`**.

---

### <a id="upg-2026-12-30-02"></a>`UPG-2026-12-30-02` — Exclusive 1:1 Cloudflare AI Gateway (BYOK) & 3-Tier Model Assignment

- **Date:** 2026-12-30 · **Min Commit:** `4ae81ad`
- **Applies To:** Cloudflare API Token (`SCL_CF_API_TOKEN`) · Dashboard Worker · Cloudflare Dashboard BYOK Keys
- **Priority:** Required

#### What Changed
- Migrated Metered API billing exclusively to a **1:1 per-Works Cloudflare AI Gateway (`cc-dispatch-<works>`)** with **BYOK (Stored Keys)** at Cloudflare's edge (zero raw upstream LLM keys stored in D1, GSM, or Crew containers).
- Aligned Dashboard dialogs around **Project Defaults** (`🔑 API Keys` — multiple enabled providers + default **3-Tier Model Assignment** for **Chief (Main Session Agent)** and **Workers (Sub-Agents)**) and per-Crew **Overrides** (`💳 Billing` — switch between **Claude Sub** and **Project API Keys** without restarting Railway).
- `deploy-dispatch.sh` automatically creates/verifies the authenticated AI Gateway (`cc-dispatch-<works>`) and binds `AI_GATEWAY_ID` + `CF_AI_GATEWAY_TOKEN` on the Worker.

#### How to Check If Already Applied
- Check local repo: `git merge-base --is-ancestor 4ae81ad HEAD && echo OK || echo BEHIND`.
- Check live Works: open **`🔑 API Keys`** on any Project — it should show the **Cloudflare AI Gateway (BYOK)** card with `cc-dispatch-<works>` and a **`?`** help button (not legacy D1 raw key inputs).
- Check token capability: `SCL_CF_API_TOKEN` must be a **User API Token** (or an Account token with AI Gateway scopes) having:
  - `Account → AI Gateway: Edit`
  - `Account → AI Gateway: Run`
  *(in addition to existing Workers, D1, Zero Trust/Access, Tunnel, and Zone DNS permissions).*

#### Apply Instructions
1. **Verify / update Cloudflare API Token permissions** in the Cloudflare Dashboard (*My Profile → API Tokens*):
   - Ensure the token stored in `SCL_CF_API_TOKEN` for this Works has **`Account → AI Gateway: Edit`** and **`Account → AI Gateway: Run`**.
   - If the Works previously used a token that cannot hold AI Gateway permissions, create/update a **User API Token** with all required Works scopes + AI Gateway `Edit` & `Run`, and update `SCL_CF_API_TOKEN` in this Works' GSM vault (never print the token).
2. **Pull & redeploy** `cc-dispatch-works`:
   ```bash
   git pull --ff-only origin main
   ./scripts/deploy-dispatch.sh --works <works>
   ```
3. **Add BYOK provider keys in Cloudflare** *(if using Project API Keys mode)*:
   - Open the Works Dashboard → Project **`🔑 API Keys`** → click the direct link to **Cloudflare AI Gateway (`cc-dispatch-<works>`) → Provider Keys (BYOK)** and add your upstream keys (e.g., Anthropic, OpenRouter), then configure Project Default 3-Tier routes in the dialog.

#### Verify
- `deploy-dispatch.sh` prints **`AI Gateway: OK (cc-dispatch-<works>)`** along with `Worker & D1: OK`, `Access Gate: OK`, and `Access Bypass: OK`.
- Opening **`🔑 API Keys`** shows the AI Gateway BYOK modal and **`?`** help guide.

---

### <a id="upg-2026-12-28-01"></a>`UPG-2026-12-28-01` — Works Guidebooks Repo (`cc-dispatch-guidebooks`), `COMMISSIONER_NOTES.md`, & `/mcp/project`

- **Date:** 2026-12-28 · **Min Commit:** `7104398`
- **Applies To:** GitHub Repos · Dashboard Worker · Gemini/Codex Connectors
- **Priority:** Required *(for Works stood up before 2026-12-28)*

#### What Changed
- Standardized per-Works repositories to `<org>/cc-dispatch-super-docs` and `<org>/cc-dispatch-guidebooks` (auto-created by `scripts/init-works-repos.sh` / `works-setup-gsm.sh`).
- Wired `COMMISSIONER_NOTES.md` into Super hydration (`super-docs.sh hydrate`) and `get_project_standup_context`.
- Removed the legacy `/mcp/standup` alias — the sole Works Project MCP endpoint is now **`https://<works-host>/mcp/project`**.

#### How to Check If Already Applied
- Confirm `<org>/cc-dispatch-guidebooks` exists in the Works' GitHub organization (auto-discovered from the Works' GitHub org) and is reachable by the Dashboard.
- Confirm any Gemini/Codex Works Project Connector points to `https://<works-host>/mcp/project` (not `/mcp/standup`).

#### Apply Instructions
1. Pull `cc-dispatch-works` `main` and ensure `<org>/cc-dispatch-guidebooks` exists (run `./scripts/init-works-repos.sh` if missing).
2. Redeploy the Works Dashboard:
   ```bash
   git pull --ff-only origin main
   ./scripts/deploy-dispatch.sh --works <works>
   ```
3. In Gemini / Codex Connectors, ensure the Works Project Connector URL ends in **`/mcp/project`**.

#### Verify
- `https://<works-host>/mcp/project` responds to authenticated MCP requests and Dashboard **`📚 Guidebooks`** loads `<org>/cc-dispatch-guidebooks`.

---

## Maintainer Rule (Keeping This List Current)

Whenever a change lands in `2ndcortex-labs/cc-dispatch-works`, `2ndcortex-labs/cc-dispatch-super`, or `2ndcortex-labs/cc-dispatch-commissioners` that requires any action on existing live Works (Dashboard redeploy, token scope update, GSM variable, Railway Crew image redeploy, or Gemini/Codex Skill refresh):
1. Add a new row at the **top** of the **Upgrade Registry** table with ID `UPG-YYYY-MM-DD-NN`.
2. Add the matching detail section at the **top** of **Detailed Upgrade Instructions** with **What Changed**, **How to Check If Already Applied**, **Apply Instructions**, and **Verify**.
3. Keep instructions idempotent, safe across multiple Works, and free of raw secrets.
