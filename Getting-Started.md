## Quickstart

On one machine you need no `.env`. Clone Fiora beside [Luna Sentia](https://github.com/pranjallk1995/Luna_Sentia),
which runs its database, models, and sign-in, then start both:

```sh
git clone https://github.com/pranjallk1995/Luna_Sentia.git
git clone https://github.com/pranjallk1995/Luna_Fiora.git
./Luna_Sentia/luna.sh start fiora
```

`start` pulls the latest images, starts Sentia and waits until it is healthy, then starts
Fiora. Once both are up, it deletes the images their new ones replaced. Open
<http://localhost:18500> and sign in as Sentia's owner with one click. To run your
local code instead, use `./Luna_Sentia/luna.sh start --build fiora`. Before giving Fiora a
public address, set your own secrets as described in [Start](https://github.com/pranjallk1995/Luna_Fiora/wiki/Getting-Started#start). Every option of
`luna.sh` is in [Start everything](https://github.com/pranjallk1995/Luna_Sentia/wiki/Getting-Started#start-everything).

<p align="center">
  <a href="https://github.com/pranjallk1995/Luna_Sentia/blob/main/assets/luna-sh-demo.mp4"><img src="https://raw.githubusercontent.com/pranjallk1995/Luna_Sentia/main/assets/luna-sh-demo.webp" alt="A terminal running luna.sh: starting Sentia and every app, showing one app's containers, stopping and starting Lumia alone, listing every app's containers, then watching Lumia while a saved file syncs and restarts its UI" width="900"></a>
</p>

<p align="center"><em>Start everything, check one app, stop and start it alone, list every app, then
develop with <code>--watch</code>. Select it for the sharper video.</em></p>

## Releases

Fiora is in early access: it is still taking shape and has no releases yet. Its
`docker-compose.yaml` uses the `latest` images, built from `main` on every push, so
`git pull`, then `./Luna_Sentia/luna.sh start`, updates to the newest code; any change can
change how it works. Its first release will be listed in
[Luna Sentia's Releases](https://github.com/pranjallk1995/Luna_Sentia#releases).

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

See [Is Sentia healthy?](https://github.com/pranjallk1995/Luna_Sentia/wiki/Getting-Started#is-sentia-healthy) if they do not.

To start Sentia and every Luna app together, with or without Compose Watch, use
`../luna.sh start [--watch]`; see the
[Sentia README](https://github.com/pranjallk1995/Luna_Sentia/wiki/Getting-Started#start-everything).

Fiora reaches Ollama at `http://luna-sentia-ollama:11434` (override with
`OLLAMA_URL`). `OLLAMA_MODEL` must be one of the models in Sentia's
`SENTIA_MODELS`.

A fresh clone needs no `.env`: `luna.sh start` runs Fiora with localhost defaults, where only Luna Sentia's owner may use it and the UI-to-backend token is `lunafiora-dev-token-for-localhost-only`. Set your own values before giving it a public (https) address; `luna.sh start` refuses a public app that still uses the default token. Fiora encrypts Gmail and Drive tokens with a key derived from that token, so changing it later means reconnecting them.

To change them, create a private `.env` from `.env.example`.

Fiora signs people in through Luna Sentia's single sign-on: one Google sign-in at
Sentia opens every Luna app, and **Sign out** in any app signs out of all of them.
The UI needs no Google client of its own. Set `LUNA_SSO_URL` to
Sentia's public sign-on address (`SENTIA_AUTH_PUBLIC_URL` in Sentia's `.env`),
`LUNA_SSO_INTERNAL_URL` to `http://luna-sentia-auth:8000`, and
`LUNAFIORA_ALLOWED_EMAILS` to `*` for everyone with a Luna account, to a comma-separated list, or blank (the default) for Sentia's owner only; see
[Single sign-on](https://github.com/pranjallk1995/Luna_Sentia/wiki/Architecture#single-sign-on).
- Hosted: `https://fiora-mcp.lunaapps.fyi/api/gmail/callback`
- Local: `http://localhost:18000/api/gmail/callback`
- UI: <http://127.0.0.1:18500>
- Health: <http://127.0.0.1:18000/health>
- MCP: <http://127.0.0.1:18000/mcp> (clients sign in; see Connecting an MCP client)

For Gmail import, enable the Gmail API in Google Cloud and add a separate backend callback:

Set the selected URL as `GMAIL_REDIRECT_URI`. Fiora requests only
`https://www.googleapis.com/auth/gmail.readonly`. OAuth credentials and tokens
remain private and must never be committed.

### Gmail import

Gmail import needs a Google OAuth client, set as `GOOGLE_CLIENT_ID` and
`GOOGLE_CLIENT_SECRET` in `.env`; Sentia's sign-on client works. In Google Cloud,

1. Enable the **Gmail API**.
2. Add `<MCP_PUBLIC_URL>/api/gmail/callback` to the client's redirect URIs.
3. Set the consent screen to **In production** (in *Testing*, Google expires the token after 7 days).

Then choose **Overview → Connect Gmail**. If Google later ends the sign-in, Fiora says so
and offers **Reconnect Gmail**; your transactions stay. Refresh tokens are encrypted at
rest with a key derived from `LUNAFIORA_API_TOKEN`, so changing that token means
reconnecting Gmail. Fiora requests only `https://www.googleapis.com/auth/gmail.readonly`.
OAuth credentials and tokens remain private and must never be committed.

### Google Drive import

Drive import uses the same Google client, with a separate sign-in that asks only for
`drive.readonly`. On that client's project, enable the **Google Drive API** and add
`<MCP_PUBLIC_URL>/api/drive/callback` to the redirect URIs. Then choose
**Overview → Connect Google Drive**, pick a folder, and import it.

Fiora reads PDFs with text, CSV, plain text, and Google Sheets; scans and Excel files are
reported, not read. The local model lists each statement's transactions, and a file's rows
are added together or not at all. Running a folder again skips files imported unchanged and
retries the rest. Balances, totals, and card bill payments are left out by name. A row with the same day, amount, and direction as one Fiora already has is
counted as **matched** and left out, so a statement does not double what Gmail imported, but
a genuine second payment of the same amount that day is left out too. A Gmail alert arriving
after its statement was imported is not matched. A locked PDF needs the password
given on the import, which stays in memory for the job and is not stored. Model-read rows can be wrong, so check an
import's first few transactions against the statement.

```sh
docker compose up --build
```

- UI: <http://127.0.0.1:18500>
- Health: <http://127.0.0.1:18000/health>
- MCP: <http://127.0.0.1:18000/mcp> (clients sign in; see Connecting an MCP client)

