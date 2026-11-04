## Start

Start [Luna Sentia](https://github.com/pranjallk1995/Luna_Sentia) first and wait until it is healthy. Sentia runs
the PostgreSQL server that holds Fiora's `lunafiora` database, serves the models,
and creates the shared `luna_sentia_network` every Luna app joins. Fiora has no
database of its own: started before Sentia is healthy, it cannot reach its
data and keeps restarting until it can.

```sh
cd ../Luna_Sentia
docker compose up -d --wait postgres ollama adminer
docker compose run --rm postgres-init   # creates the lunafiora role and database
docker compose ps                       # postgres and ollama must show (healthy)
```

See [Is Sentia healthy?](https://github.com/pranjallk1995/Luna_Sentia#is-sentia-healthy) if they do not.

To start Sentia and every Luna app together, with or without Compose Watch, use
`../luna.sh start [--watch]`; see the
[Sentia README](https://github.com/pranjallk1995/Luna_Sentia#start-everything).

Fiora reaches Ollama at `http://luna-sentia-ollama:11434` (override with
`OLLAMA_URL`). `OLLAMA_MODEL` must be one of the models in Sentia's
`SENTIA_MODELS`.

Create a private `.env` from `.env.example`. Generate a Fernet key for
`FIORA_TOKEN_ENCRYPTION_KEY`; it encrypts Gmail refresh tokens at rest.

Fiora signs people in through Luna Sentia's single sign-on: one Google sign-in at
Sentia opens every Luna app, and **Sign out** in any app signs out of all of them.
The UI needs no Google client of its own. Set `LUNA_SSO_URL` to
Sentia's public sign-on address (`SENTIA_AUTH_PUBLIC_URL` in Sentia's `.env`),
`LUNA_SSO_INTERNAL_URL` to `http://luna-sentia-auth:8000`, and
`LUNAFIORA_ALLOWED_EMAILS` to `*` for everyone with a Luna account, or to a comma-separated list; see
[Single sign-on](https://github.com/pranjallk1995/Luna_Sentia#single-sign-on).

For Gmail import, enable the Gmail API in Google Cloud and add a separate backend callback:

- Hosted: `https://fiora-mcp.lunaapps.fyi/api/gmail/callback`
- Local: `http://localhost:18003/api/gmail/callback`

Set the selected URL as `GMAIL_REDIRECT_URI`. Fiora requests only
`https://www.googleapis.com/auth/gmail.readonly`. OAuth credentials and tokens
remain private and must never be committed.

```sh
docker compose up --build
```

- UI: <http://127.0.0.1:18504>
- Health: <http://127.0.0.1:18003/health>
- MCP: <http://127.0.0.1:18003/mcp> (clients sign in; see Connecting an MCP client)
