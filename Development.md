## Development workflow

Run Compose Watch in the foreground:

```sh
docker compose up --build --watch
```

Changes under `mcp/app/` synchronize and restart the MCP service. UI source
changes synchronize without rebuilding so Streamlit reruns automatically.
Changes to either service's requirements or Dockerfile rebuild that service.
Private Streamlit secrets and generated Python caches are excluded from sync.
