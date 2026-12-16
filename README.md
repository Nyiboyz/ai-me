# PersonalAI Node v3.3 — Full VM/VPS Edition

Private, multi-user AI workspace for a local VM or cloud VPS. Local Ollama
models and/or cloud API keys; model installed later, after first setup.
Access via localhost/Tailscale only — never public.

Features: themed app shell (Chat, Personas, Memory, Knowledge/Library,
Images, Tasks, Reminders, Prompts, Tools, Custom Tools, Connectors,
Sandbox, Models, Users, Usage, Audit, Settings), unified tools framework
with auto/ask/never approval policies, custom webhook + sandboxed JS tools,
MCP connectors/plugins, Playwright browser/screenshot tools, coding sandbox
(files/shell/git/ZIP), image generation (ComfyUI local or cloud), knowledge
search (Myanmar keyword + optional Ollama embeddings), scheduled tasks +
reminders with optional Telegram delivery, backup/restore, audit log.

Wake bridge (v3.2+, optional): with `WORKER_URL` + `NODE_PAIRING_SECRET`
set, this Node polls the always-on Cloudflare Worker
(`GET /api/node/claim`, header `x-node-secret`), executes queued
chat/browser/screenshot/code/custom jobs with the chat/tools engine,
reports `POST /api/node/result`, and heartbeats. After
`NODE_IDLE_STOP_MINUTES` (default 10) with no jobs it stops polling
(no keepalive) so an InstaBox/VM can auto-pause; optional
`INSTABOX_API_KEY` + `INSTABOX_MACHINE_ID` adds a best-effort suspend
call. Status (env names only, never secret values): Settings → Wake
bridge. See INSTABOX-SETUP.md.

See START-HERE-GUI-STEPS.md. Tests: `npm test` (mock tests, no Docker).

Fleet identity/declaration (v3.3): every install is a fleet node with
a stable `NODE_ID` (env slug, or generated once + persisted in the
app-data volume), `NODE_NAME` and `NODE_KIND`
(proxmox/instabox/oracle/modal/vps/other). Heartbeat/claim/result
requests carry `x-node-id`; heartbeats declare
`{nodeId,name,kind,models,capabilities}` (installed Ollama models,
refreshed periodically, + cloud provider models; capabilities from
enabled tools as actually available). The Node double-checks claimed
jobs and releases/reports `not-for-this-node` for mismatched
node/model/capability without executing; results report `nodeId` +
`modelUsed`. Always-on nodes set `NODE_IDLE_STOP_MINUTES=0` (never
idle-stop); InstaBox keeps 10. Settings → Node identity shows
id/name/kind + declaration (no secrets). Registering
Proxmox/InstaBox/Oracle/Modal nodes: FLEET-SETUP.md (Modal template:
docs/modal_app.py, untested example).
