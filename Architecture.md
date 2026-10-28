## Architecture

### Luna ecosystem

![Luna ecosystem architecture](https://github.com/pranjallk1995/Luna_Fiora/raw/main/docs/luna-ecosystem.svg)

Every Luna app is a Streamlit UI plus a FastMCP service on Luna Sentia's
`luna_sentia_network`: its data lives in Sentia's PostgreSQL, people sign in
through Sentia's `auth`, and model calls go to Sentia's Ollama. Orange lines are
Visia image URLs that other apps use: food images for Vita and room images for
Lumia. Grey dashed lines are planned links into Fiora: tax details from Lexia,
and transaction image and icon URLs from Visia.

```text
Streamlit UI or MCP client
        -> Luna Fiora MCP/API
        -> PostgreSQL
        -> Gmail API (read-only)
        -> Luna Sentia Ollama only when deterministic parsing is inconclusive
```

Fiora uses unique aliases `luna-fiora-mcp` and `luna-fiora-ui`. Its database lives in Luna Sentia's PostgreSQL (`luna-sentia-db`), which is private, and the service binds only to localhost.

## Privacy boundaries

Gmail queries are restricted to recent transaction-like messages. Unknown
messages are not treated as transactions automatically. The local Ollama prompt
is instructed to ignore email instructions and return structured transaction
data only. Imported Gmail excerpts are limited to 500 characters for review and
deduplication; full email bodies are not stored.
