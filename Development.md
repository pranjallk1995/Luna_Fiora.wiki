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

## Code quality

[Luna Sentia's SonarQube](https://github.com/pranjallk1995/Luna_Sentia/wiki/Operations#sonarqube-code-quality)
analyses this repository as the project `luna-fiora`: each night, and through GitHub Actions on every push to `main`
(`.github/workflows/sonar-scan.yml`, which calls Sentia's shared workflow). Each analysis runs the tests under coverage
in the app's own images first, so the dashboard shows test coverage beside bugs, vulnerabilities and code smells. Run
it by hand from the **Actions** tab, or locally with `./Luna_Sentia/luna.sh sonar fiora`.

