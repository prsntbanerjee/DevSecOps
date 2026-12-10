# secureshop-app

The SecureShop application: an Nginx web tier, a FastAPI service and a PostgreSQL schema, with a
CI pipeline that scans, signs and promotes container images. Pipeline details: [docs/PIPELINE.md](docs/PIPELINE.md).

## Layout

| Path | Purpose |
|---|---|
| `services/api/` | FastAPI + psycopg on a minimal Chainguard image |
| `services/web/` | Static page and Nginx reverse proxy with security headers |
| `db/schema.sql` | Schema and least-privilege grants for `app_user` |
| `/.github/workflows/ci.yml` (repository root) | CI and supply-chain pipeline |
| `.semgrep.yml` | Custom rule blocking string-built SQL (CWE-89) |
| `.trivyignore`, `.zap/rules.tsv` | Documented scanner exceptions |

## API

Paths are as seen by the API; through Nginx, prefix them with `/api`.

| Method | Path | Result |
|---|---|---|
| GET | `/healthz` | `200 {"status":"ok"}` (does not check the database) |
| GET | `/products` | List products; `503` if the database is unavailable |
| POST | `/products` | `201`; body `{"name": 1-100 chars, "price_inr": above 0, below 1000000}`; `422` if invalid |

**There is no authentication**, including on `POST`.

## Configuration

| Variable | Service | Default |
|---|---|---|
| `DB_HOST` / `DB_NAME` / `DB_USER` | api | `localhost` / `secureshop` / `app_user` |
| `DB_PASSWORD` | api | empty; injected from a Kubernetes Secret in the cluster |
| `API_UPSTREAM` | web | `http://api:8080` |

The API requires database TLS (`sslmode=require`), so a plain local PostgreSQL will be refused.

## Run locally

Runs both containers without a database; the page loads and product calls return `503`.

```bash
docker network create secureshop
docker build -t secureshop-api services/api
docker build -t secureshop-web services/web
docker run -d --name api --network secureshop secureshop-api
docker run -d --name web --network secureshop -p 8080:8080 secureshop-web

curl http://localhost:8080/healthz        # ok
curl http://localhost:8080/api/healthz    # {"status":"ok"}

docker rm -f web api && docker network rm secureshop
```

For real data, use a TLS-enabled PostgreSQL: as `db_admin` create `app_user`, apply
`db/schema.sql`, then set the `DB_*` variables.

## Update dependencies

Edit `services/api/requirements.in`, then regenerate the hash-locked file:

```bash
cd services/api
pip-compile --generate-hashes requirements.in
```

Run this on Linux with the Python version used by the base image.

## Security features

- Containers run as non-root (api 65532, web 101); the API runtime image has no shell or pip.
- Base images pinned by digest; Python dependencies pinned by hash, wheels only.
- Parameterised SQL, input validation, generic client errors, DOM updates via `textContent`.
- CSP, HSTS, COOP/COEP/CORP and Permissions-Policy headers.
- `app_user` may only SELECT and INSERT.
