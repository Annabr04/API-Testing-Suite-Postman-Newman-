# API-Testing-Suite-Postman-Newman-

A Postman collection and Newman run against the public [ReqRes](https://reqres.in) API, with a generated HTML report.

This is a small portfolio project for API test automation. It does not test a private service and the checked-in environment file has no secrets — only the public base URL and dummy names. The collection already includes ReqRes's documented free-plan `x-api-key` header. Runs need network access to `reqres.in`.

## Layout

- `Postman_API_Testing/collections/reqres_collection.json` — the collection
- `Postman_API_Testing/environments/reqres_environment.json` — environment (public ReqRes base URL)
- `Postman_API_Testing/data/users.csv` — synthetic names for data-driven tests
- `Postman_API_Testing/reports/` and `Postman_API_Testing/newman/` — generated HTML reports (gitignored; not committed)
- `Postman_API_Testing/Dockerfile` and `docker-compose.yml` — Newman in a container
- `.github/workflows/newman.yml` — draft CI workflow (manual `workflow_dispatch` and a weekly Monday schedule; not on push or pull request)

## Run with Newman

```bash
npm install -g newman newman-reporter-htmlextra
cd Postman_API_Testing
mkdir -p reports
newman run collections/reqres_collection.json \
  -e environments/reqres_environment.json \
  -d data/users.csv \
  -r htmlextra --reporter-htmlextra-export reports/report.html
```

Or, from `Postman_API_Testing/`:

```bash
docker compose run --rm node bash
# then the same newman command inside the container, with the repo mounted at /app
```

## Latency check

The collection includes a "Response time under 1500ms" test on every request. Local Newman and Postman runs enforce it by default (`ENFORCE_LATENCY` is `true` in the environment file, and an unset or empty value is treated as true).

In CI the same test is advisory: the workflow passes `--env-var ENFORCE_LATENCY=false`, so a slow response is logged and that assertion still passes. That keeps a public third-party API from failing the scheduled run on latency alone. Status, body, and header assertions still fail the run when they fail.

To run locally with the CI-style advisory check:

```bash
newman run collections/reqres_collection.json \
  -e environments/reqres_environment.json \
  -d data/users.csv \
  --env-var ENFORCE_LATENCY=false \
  -r htmlextra --reporter-htmlextra-export reports/report.html
```

## License

MIT. See [LICENSE](LICENSE).
