# Known issues and hardening backlog

From a static review of this repository. Nothing was deployed or executed. Highest impact first.

## Must fix before reuse

| # | Issue | Fix |
|---|---|---|
| 1 | Pre-commit configs sit in project subfolders, so a plain `pre-commit install` at the repository root does not find them | Merge them into a root config with per-project paths; CI still enforces most checks |
| 2 | Terraform backend hard-codes bucket `secureshop-tfstate-212598081822` (`versions.tf`) | Create your own versioned, encrypted bucket; run `terraform init -reconfigure` |
| 3 | Releases are off until `ENABLE_RELEASE=true`; `promote` then needs an `<owner>/secureshop-gitops` repo and a `GITOPS_DEPLOY_KEY` secret | Create both before setting the variable |
| 4 | Per the journal, the Kyverno policy trusts one specific owner's registry and `ci.yml` identity | Update it in gitops when the owner, repo or workflow path changes, or signed images are rejected |
| 5 | `SSM-SessionManagerRunShell` is account- and region-wide; it may already exist and changes all sessions | Import it, or use a dedicated account |
| 6 | Key pair `secureshop-key` must already exist in AWS | Create it or remove `key_name` (this replaces a live instance) |

## Security

| # | Severity | Issue | Fix |
|---|---|---|---|
| 7 | High | `POST /products` is **unauthenticated** and reachable from the internet via `/api/products` | Add authentication, or allow only GET in Nginx |
| 8 | Medium | No rate limiting in the Nginx config, though the threat model (D1) plans it | Add `limit_req`, or a Traefik middleware |
| 9 | Medium | The two Chainguard images in the API Dockerfile must stay on the same Python version, but Dependabot may update only one | Update both digests together, and check that pinned packages have wheels for that version |
| 10 | Medium | `sslmode=require` encrypts but does not verify the database's identity | Use `verify-full` with the RDS CA bundle |
| 11 | Medium | RDS log export is still skipped "until Day 18"; that log pipeline now exists | Enable PostgreSQL log exports, drop the `CKV_AWS_129` skip |
| 12 | Low | FastAPI docs are public at `/api/docs` and `/api/openapi.json` | Disable them in production |
| 13 | Low | `k3s-bootstrap.sh` pins the k3s version but pipes an unverified script to a shell | Verify a checksum |
| 14 | Low | IMDS hop limit 2 relies on every namespace having a NetworkPolicy | IRSA / Pod Identity on EKS, or generated policies |

## Reliability and quality

| # | Issue | Fix |
|---|---|---|
| 15 | No automated tests in either project | Add pytest and an API smoke test |
| 16 | Only `psycopg.OperationalError` is handled; other database errors return 500 | Add a general handler |
| 17 | `/healthz` does not check the database | Add a separate `/readyz` |
| 18 | One connection per request | Use `psycopg_pool` |
| 19 | RDS: single AZ, 1-day backups, no deletion protection, no final snapshot | Acceptable in a lab; change all four for production |
| 20 | Stale docs: threat model mentions React and open SSH; the infra `.trivyignore` still cites SSH | Update at the next review |
