# CLAUDE.md — conventions for working in this repo (any coding agent)

## Project

`it_ticketing`: demo proving Databricks can replace a ServiceNow-style ticketing system and embed Jira-style project tracking. Multi-agent project: Genie Code (Databricks platform agent, quota-limited), Claude Code (you), Gemini via the workspace gateway.

## Workspace

- Host: `https://dbc-edac7432-9dc6.cloud.databricks.com` (Databricks Free Edition)
- Auth: `databricks auth login --host https://dbc-edac7432-9dc6.cloud.databricks.com`, then verify with `databricks current-user me`
- SQL warehouse (for queries): `Serverless Starter Warehouse`
- Catalog for demo tables: `workspace` (schema per target: `it_ticketing_dev` / `it_ticketing`)

## Repo workflow — the AI communication channel

1. **Read first, every session:** `docs/STATUS.md` (append-only log), then `docs/PLAN.md`.
2. **Before ending a session:** append an entry to `docs/STATUS.md` — date, agent, what you did, what's next, blockers.
3. **Never edit or delete prior STATUS entries.** Change plans only by adding a new `## Decisions` entry in PLAN.md.
4. Commit with meaningful messages; push to `main` (or a feature branch if the human asks).

## Databricks commands (from repo root)

- Validate: `databricks bundle validate --strict --target dev`
- Deploy dev: `databricks bundle deploy --target dev` (development mode — your resources get a user prefix; safe)
- Run smoke job: `databricks bundle run smoke --target dev`
- Prod (`--target prod`): ask the human first.

## Conventions

- One resource per file in `resources/`, named `<name>.<type>.yml`.
- Notebooks live under `src/notebooks/` as real notebooks, not plain `.py` files.
- App code will live in `src/app/` (DABs `apps` resource, FastAPI + React).
- **No secrets in this repo.** Keys live in Unity Gateway services.
- The Gemini key is free-tier rate-capped: no large batch loops against it.

## AI model access (Unity Gateway, Databricks-authenticated — no API keys)

Gemini, from Python:

```python
from databricks.sdk import WorkspaceClient

w = WorkspaceClient()
resp = w.api_client.do(
    "POST", "/ai-gateway/openai/v1/chat/completions",
    headers={"Databricks-Model-Provider-Service": "workspace.default.gemini_aistudio"},
    body={
        "model": "gemini-4-hydrogen",  # or gemini-4-neon for fast/cheap tasks
        "messages": [{"role": "user", "content": "..."}],
    },
)
print(resp["choices"][0]["message"]["content"])
```

Claude Code (this repo's workspace) is routed through the relayed Anthropic service `workspace.default.claude_subscription` — see `docs/PLAN.md` decisions and the Unity Gateway docs for the `ANTHROPIC_BASE_URL` / `ANTHROPIC_CUSTOM_HEADERS` setup.

## Planning protocol

Major plans and architecture changes are reviewed by `gemini-4-hydrogen` (the agreed high-intelligence advisor) before being committed to `docs/PLAN.md`. Genie Code does this automatically; Claude Code should follow the same rule.
