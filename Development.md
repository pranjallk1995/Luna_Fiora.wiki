## Development workflow

Run Compose Watch in the foreground:

```sh
docker compose up --build --watch
```

Changes under `mcp/app/` synchronize and restart the MCP service. Changes to
`ui/gateway.py` and the other gateway files synchronize and restart the gateway.
Changes under `ui/web/src` rebuild the UI image, because the browser app is built
into it; for hot reload, run `npm run dev` in `ui/web`. Changes to either service's
requirements or Dockerfile rebuild that service. Generated Python caches are
excluded from sync.

