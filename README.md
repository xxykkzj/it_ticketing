# it_ticketing

Demo proving Databricks can replace a ServiceNow-style IT ticketing system and embed Jira-style project tracking — built as a multi-agent collaboration: **Genie Code** (Databricks platform agent), **Claude Code** (Claude subscription via Unity Gateway), and Gemini (Google AI Studio key via Unity Gateway).

## Why this repo exists

It is the single source of truth and the **communication channel between all AI agents**. Plans, decisions, and progress live here — not in chat history that expires with a session or quota.

## Structure

- `databricks.yml` — bundle config (targets: `dev` development-mode, `prod`)
- `resources/` — one YAML per Databricks resource, named `<name>.<type>.yml`
- `src/` — notebooks, app code, pipeline code
- `docs/PLAN.md` — goals, architecture, decisions
- `docs/STATUS.md` — append-only work log shared by all agents — **read this first**
- `CLAUDE.md` — conventions for Claude Code

## Agent workflow

1. Read `docs/STATUS.md` (latest entries) and `docs/PLAN.md`.
2. Work: code in `src/`, resource definitions in `resources/`.
3. Append a session entry to `docs/STATUS.md`, commit, push.

## Deploy

```bash
databricks auth login --host https://dbc-edac7432-9dc6.cloud.databricks.com
databricks bundle validate --strict --target dev   # from repo root
databricks bundle deploy --target dev
```

## AI model access (governed Unity Gateway services)

- `workspace.default.gemini_aistudio` — Gemini 4 (`gemini-4-neon`, `gemini-4-hydrogen`) via the owner's Google AI Studio key
- `workspace.default.claude_subscription` — relayed Anthropic; each caller uses their own Claude subscription

Call patterns are in `CLAUDE.md`.
