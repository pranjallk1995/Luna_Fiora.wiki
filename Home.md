![Status: not yet usable](https://img.shields.io/badge/Status-not_yet_usable-D73A49)

> **Work in progress:** Luna Fiora is a private, local-first and desktop-first personal finance tracker.

Luna Fiora follows the Luna Visia, Vita, and Lumia architecture: React UI,
FastMCP/Python service, a database in Luna Sentia's shared PostgreSQL, single sign-on through Luna Sentia, and the shared
`luna_sentia_network` created by [Luna Sentia](https://github.com/pranjallk1995/Luna_Sentia).

> **Requires Luna Sentia, running and healthy:** Luna Fiora keeps its data in Luna Sentia's PostgreSQL (`luna-sentia-db`) and joins Sentia's `luna_sentia_network`; it has no database of its own. Start [Luna Sentia](https://github.com/pranjallk1995/Luna_Sentia) first and wait until its `postgres` and `ollama` services report healthy, as described under [Start](https://github.com/pranjallk1995/Luna_Fiora/wiki/Getting-Started#start).

## Features

- Monthly income, expenditure, net savings, category, and cash-flow analytics.
- Custom date ranges, defaulting to the current month.
- Manual and Gmail-imported income and expense transactions.
- EMI and SIP tracking, reminders, and financial goals.
- Required monthly-saving estimates for goals.
- Read-only Gmail OAuth with periodic filtered transaction searches.
- Read-only Google Drive import of statements from a folder, as transactions.
- Deterministic bank-message parsing first; ambiguous messages use the local
  `huihui_ai/qwen3-vl-abliterated:8b-instruct` Ollama model served by Luna Sentia. Each message runs through a
  LangGraph graph (`mcp/app/services/import_graph.py`): already imported →
  skip; otherwise parse, ask the model only if parsing fails, then import or
  record for review.
- MCP tools for transactions, EMIs, SIPs, goals, reminders, analytics, and Gmail sync.

## UI

The UI is a React and TypeScript app built with Vite, served by a small Starlette
gateway in `ui/gateway.py`. The gateway checks the shared Luna session and
`LUNAFIORA_ALLOWED_EMAILS` on every data request, and forwards only the backend
routes the UI uses, adding the private API token, which never reaches the browser.
Gateway tests run with `python -m unittest discover -s tests` in `ui/`, and browser
tests with `npm test` in `ui/web/`.

## In this wiki

- [Getting Started](https://github.com/pranjallk1995/Luna_Fiora/wiki/Getting-Started)
- [Architecture](https://github.com/pranjallk1995/Luna_Fiora/wiki/Architecture)
- [MCP tools](https://github.com/pranjallk1995/Luna_Fiora/wiki/MCP-Tools)
- [Operations](https://github.com/pranjallk1995/Luna_Fiora/wiki/Operations)
- [Development](https://github.com/pranjallk1995/Luna_Fiora/wiki/Development)
