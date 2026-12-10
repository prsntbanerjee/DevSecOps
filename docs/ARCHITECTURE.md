# Architecture

Items marked *(gitops)* live in the separate `secureshop-gitops` repo. They are described
from the [engineering journal](../secureshop-infra/docs/journal.md), not from code here.

## Tiers

| Tier | Runs on | Implementation | Isolation |
|---|---|---|---|
| Web | k3s namespace `web` | Nginx unprivileged, static HTML/JS | uid 101, security headers, GET/POST only on `/api/` |
| App | k3s namespace `app` | FastAPI + psycopg on a Chainguard image | uid 65532, no shell, no pip at runtime |
| Data | RDS `db.t4g.micro` | PostgreSQL 18 | Private subnets, security group admits only the lab box, TLS forced |

## Network (`ap-south-1`, VPC `10.30.0.0/16`)

| Subnet | CIDR | Use |
|---|---|---|
| Public | `10.30.1.0/24` | Lab box |
| Database | `10.30.21.0/24`, `10.30.22.0/24`, `10.30.23.0/24` | RDS, three AZs |

- Inbound: 80 (ACME challenge and redirect) and 443 only. Port 22 is closed.
- No NAT gateway, to save cost; the database subnets have no internet route.

## Request flow

1. The browser loads the static page, then calls `GET /api/products`.
2. Nginx strips the `/api/` prefix and proxies to `http://api:8080/products`.
3. FastAPI validates input with Pydantic and runs a parameterised query as `app_user`.
4. If the database is down the client gets a generic `503`; the cause is only logged server-side.

## Secrets flow

Parameter Store (`/secureshop/*`) -> External Secrets Operator *(gitops)* -> Kubernetes Secret
(encrypted at rest by k3s) -> `DB_PASSWORD` env var. The RDS **admin** password is managed by
AWS, so it is not in code or state, and the lab role is not granted access to it.

## Trust boundaries

The [threat model](../secureshop-infra/docs/threat-model.md) defines six boundaries with a STRIDE
analysis. Identity is the one to watch: the EC2 instance role is reachable via IMDS with hop
limit 2, so pods are kept away from it by NetworkPolicy *(gitops)*, not by AWS itself.

## Availability

One node, one AZ, one database instance, one day of backups. Recovery is by rebuild: tested at
**33 minutes** ([runbook](../secureshop-infra/docs/rebuild-runbook.md)).
