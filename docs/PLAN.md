# PLAN — it_ticketing demo

## Goal

Prove Databricks can replace a ServiceNow-style IT ticketing system, and embed Jira-style project tracking when ticket work grows into a project. The story: one platform = ticketing OLTP + lakehouse analytics + governed AI + dashboards/Genie.

## Architecture sketch (DRAFT — review with gemini-4-hydrogen before building)

- **OLTP**: Databricks App (FastAPI + React) on Lakebase Postgres — tickets, state transitions, SLA clocks, comments, plus projects/epics/issues/sprints for the Jira layer. Pattern proven by the water-incident-desk demo in the same workspace.
- **Analytics**: Unity Catalog tables + AI/BI dashboards — SLA breaches, backlog age, reopen rate; burndown/velocity for projects.
- **AI**: Unity Gateway services — `gemini-4-neon` for triage/classification/summarization, `gemini-4-hydrogen` as planning advisor; Genie agent for natural-language Q&A over ticket data.
- **Data**: synthetic ticket generator (planted signals: SLA breaches, reopen storms, project overruns) so dashboards and AI have a story.

## Milestones

1. Scaffold + communication channel (this repo) — done 2026-12-07
2. Data model + synthetic ticket generator
3. Lakebase schema + app skeleton
4. Ticketing UI + workflow engine (queues, states, SLA clocks)
5. AI triage agent (intake -> classify/prioritize/route)
6. Jira layer (projects, epics, sprints, burndown)
7. Dashboards + Genie agent
8. Demo script / walkthrough

## Decisions

- 2026-12-07: repo is the AI communication channel; DABs for all deploys; `dev` target runs in development mode (user-prefixed resources).
- 2026-12-07: models via Unity Gateway — `workspace.default.gemini_aistudio` (neon default, hydrogen for planning), `workspace.default.claude_subscription` for Claude Code.

## Open questions

- Exact ticket schema (fields, states, SLA policies) — draft next, hydrogen-reviewed
- Scale of synthetic data (volume vs free-tier limits)
- Jira layer: shares the ticket table or separate project_issues tables?
