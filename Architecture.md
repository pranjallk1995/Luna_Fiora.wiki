## Architecture

### Luna ecosystem

![Luna ecosystem architecture](https://github.com/pranjallk1995/Luna_Fiora/raw/main/docs/luna-ecosystem.svg)

Every Luna app but Luna Socia is a React UI plus a FastMCP service on Luna Sentia's
`luna_sentia_network`; Socia, the owner's chat with Luna, is one service with no MCP
server. Each app's data lives in Sentia's PostgreSQL, people sign in through Sentia's
`auth`, and model calls go through Sentia's model monitor, which times each one, samples
the GPU and keeps Socia's chat model resident, to its Ollama. Socia's pictures come from
Sentia's ComfyUI, which takes turns with Ollama on the GPU. Visia's SigLIP 2, Vibia's CLAP
and Lexia's Docling run inside those apps instead, each in a process that exits when idle.
Orange lines are Visia image URLs that other apps use: food images for Vita, room images
for Lumia, and cover art for Vibia. Grey dashed lines are planned: links into Fiora (tax
details from Lexia, transaction image and icon URLs from Visia). Luna Unia is the one home
for the other apps, on port 42069: it checks which Luna stacks are running and opens each
one with the shared sign-in. The purple line is the mood and beats of the track Vibia
plays, which Lumia's lights follow.

```text
React UI (through its gateway) or MCP client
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

## Models

| Part | Model | Where it runs | Before changing it |
| --- | --- | --- | --- |
| Reading bank emails its rules cannot parse, and statement rows from Drive | `OLLAMA_MODEL` (default `qwen3-vl:8b-instruct`), 16k context | Sentia's Ollama, on the GPU | Sentia's `model_checks/check_model.py`, then a few emails and statements by hand; there is no automated evaluation |

`OLLAMA_MODEL` must be in Sentia's `SENTIA_MODELS`; Sentia's
[Changing a model](https://github.com/pranjallk1995/Luna_Sentia#changing-a-model) lists every check.

## Users and separate storage

Each person signs in with Google and has their own space in Luna Fiora: the schema `u_<id>` in the `lunafiora` database. It is created the first time they use the app. The owner adds, disables, and deletes people at Luna Sentia's `/admin`, and can hide this app from everyone else there; see [Users and separate storage](https://github.com/pranjallk1995/Luna_Sentia#users-and-separate-storage).

### Connecting an MCP client

Add `https://<your fiora MCP host>/mcp` to your client, such as Claude or ChatGPT, as a custom connector using OAuth. The client signs you in with Google and shows an approval page; check the return address, then allow it. Its tools then act only on your data. A request without a valid token gets 401.

Each person connects their own Gmail, and imports go to their own data. Gmail's read-only access needs Google's approval: while the Google client's consent screen is in Testing, add each person as a test user. Deleting someone removes their stored Gmail token here; they revoke the access itself in their Google account.

In the code, `mcp/app/core/tenancy.py` holds who the current request or job acts for, `mcp/app/data/tenants.py` creates and removes each person's schema, and `mcp/app/transport/luna_mcp.py` checks connector tokens and the private token on `/api/` routes. Code that does not say who it acts for raises `NoUserError` rather than reading anyone's data.
