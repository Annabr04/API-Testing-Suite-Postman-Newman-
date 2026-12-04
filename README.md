# API-Testing-Suite-Postman-Newman-

A Postman collection and Newman run against the public [ReqRes](https://reqres.in) API, with a generated HTML report.

This is a small portfolio project for API test automation. It does not test a private service and the checked-in environment file has no secrets — only the public base URL and dummy names. The collection already includes ReqRes's documented free-plan `x-api-key` header. Runs need network access to `reqres.in`.

## Layout

- `Postman_API_Testing/collections/reqres_collection.json` — the collection
- `Postman_API_Testing/environments/reqres_environment.json` — environment (public ReqRes base URL)
- `Postman_API_Testing/data/users.csv` — synthetic names for data-driven tests
- `Postman_API_Testing/reports/` and `Postman_API_Testing/newman/` — generated HTML reports (gitignored; not committed)
- `Postman_API_Testing/Dockerfile` and `docker-compose.yml` — Newman in a container
- `.github/workflows/newman.yml` — draft CI workflow that runs the collection with Newman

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

## License

MIT. See [LICENSE](LICENSE).
