# PersonalAI Node v3.1 — Full VM/VPS Edition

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

See START-HERE-GUI-STEPS.md. Tests: `npm test` (15 mock tests, no Docker).
