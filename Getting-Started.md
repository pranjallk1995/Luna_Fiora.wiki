## Quickstart

On one machine you need no `.env`. Clone Fiora beside [Luna Sentia](https://github.com/pranjallk1995/Luna_Sentia),
which runs its database, models, and sign-in, then start both:

```sh
git clone https://github.com/pranjallk1995/Luna_Sentia.git
git clone https://github.com/pranjallk1995/Luna_Fiora.git
./Luna_Sentia/luna.sh start fiora
```

`start` pulls the release images, starts Sentia and waits until it is healthy, then starts
Fiora. Once both are up, it deletes the images their new ones replaced. Open
<http://localhost:18500> and sign in as Sentia's owner with one click. To run your
local code instead, use `./Luna_Sentia/luna.sh start --build fiora`. Before giving Fiora a
public address, set your own secrets as described in [Start](#start). Every option of
`luna.sh` is in [Start everything](https://github.com/pranjallk1995/Luna_Sentia#start-everything).

<p align="center">
  <a href="https://github.com/pranjallk1995/Luna_Sentia/blob/main/assets/luna-sh-demo.mp4"><img src="https://raw.githubusercontent.com/pranjallk1995/Luna_Sentia/main/assets/luna-sh-demo.webp" alt="A terminal running luna.sh: starting Sentia and every app, showing one app's containers, stopping and starting Lumia alone, listing every app's containers, then watching Lumia while a saved file syncs and restarts its UI" width="900"></a>
</p>

<p align="center"><em>Start everything, check one app, stop and start it alone, list every app, then
develop with <code>--watch</code>. Select it for the sharper video.</em></p>

## Releases

Each release is on the [Releases page](https://github.com/pranjallk1995/Luna_Fiora/releases), with what changed and how to
upgrade. The `docker-compose.yaml` on `main` names the images of the latest release, so
`git pull`, then `./Luna_Sentia/luna.sh start`, updates to it. When a release needs a newer
Luna Sentia, its notes say so: upgrade Sentia first. Its 0.x releases are pre-releases: it is still taking shape, and a release can change how it works. The release of every Luna app is
listed in [Luna Sentia's Releases](https://github.com/pranjallk1995/Luna_Sentia#releases).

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

> **On one machine, no `.env` is needed.** Every password and token has a localhost default
> (`lunafiora-dev`, `lunafiora-dev-token-for-localhost-only`), and with no allowlist only Sentia's
> owner may sign in. Clone this repository beside `Luna_Sentia` and run `./Luna_Sentia/luna.sh start`.
> Set your own values, as below, before reaching Fiora through a tunnel: `luna.sh` refuses a
> public address that still uses a default.

For a tunnel, create a private `.env` from `.env.example`. Gmail and Drive refresh tokens are
encrypted at rest with a key derived from `LUNAFIORA_API_TOKEN`, so changing the token later
means connecting Gmail and Drive again.

Fiora signs people in through Luna Sentia's single sign-on: one Google sign-in at
Sentia opens every Luna app, and **Sign out** in any app signs out of all of them.
The UI needs no Google client of its own. Set `LUNA_SSO_URL` to
Sentia's public sign-on address (`SENTIA_AUTH_PUBLIC_URL` in Sentia's `.env`),
`LUNA_SSO_INTERNAL_URL` to `http://luna-sentia-auth:8000`, and
`LUNAFIORA_ALLOWED_EMAILS` to `*` for everyone with a Luna account, or to a comma-separated list; see
[Single sign-on](https://github.com/pranjallk1995/Luna_Sentia#single-sign-on).

For Gmail import, enable the Gmail API in Google Cloud and add a separate backend callback:

- Hosted: `https://fiora-mcp.lunaapps.fyi/api/gmail/callback`
- Local: `http://localhost:18000/api/gmail/callback`

Set the selected URL as `GMAIL_REDIRECT_URI`. Fiora requests only
`https://www.googleapis.com/auth/gmail.readonly`. OAuth credentials and tokens
remain private and must never be committed.

```sh
docker compose up --build
```

- UI: <http://127.0.0.1:18500>
- Health: <http://127.0.0.1:18000/health>
- MCP: <http://127.0.0.1:18000/mcp> (clients sign in; see Connecting an MCP client)
