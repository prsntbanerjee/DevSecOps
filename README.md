# SecureShop: a DevSecOps platform on AWS

SecureShop is a deliberately small three-tier web shop wrapped in a full DevSecOps
lifecycle. The app is simple so that the security engineering is the interesting part:
policy-checked infrastructure, gated CI, signed images, GitOps delivery and off-box audit logs.

## Repository layout

| Path | What it is | Start here |
|---|---|---|
| `secureshop-infra/` | Terraform for AWS (VPC, EC2/k3s, RDS, logging, SSM) and IaC security gates | [README](secureshop-infra/README.md) |
| `project3/secureshop-app/` | FastAPI + Nginx services and the CI/supply-chain pipeline | [README](project3/secureshop-app/README.md) |
| `.github/` | CI workflows and Dependabot for both projects | [pipeline](project3/secureshop-app/docs/PIPELINE.md) |
| `docs/` | Cross-project docs: [architecture](docs/ARCHITECTURE.md), [DevSecOps lifecycle](docs/DEVSECOPS.md), [known issues](docs/KNOWN-ISSUES.md) | |

A third component, the **`secureshop-gitops`** repo (Kubernetes manifests, ArgoCD, Gatekeeper,
Kyverno, Falco, monitoring), is referenced by CI and the docs but is **not in this repository**.

## Architecture at a glance

```mermaid
flowchart LR
  U[User] -->|HTTPS 443| T[Traefik ingress]
  subgraph EC2["EC2 lab box: k3s, public subnet"]
    T --> W["web: Nginx, uid 101"]
    W -->|"/api/ to :8080"| A["api: FastAPI, uid 65532"]
  end
  subgraph Data["Private subnets"]
    D[(RDS PostgreSQL 18)]
  end
  A -->|"5432, TLS"| D
  P[SSM Parameter Store] -->|External Secrets Operator| A
  EC2 -->|append-only logs| CW[CloudWatch Logs]
  OP[Operator] -->|Session Manager, no SSH| EC2
```

## Run the app locally

No AWS account needed. See the [app README](project3/secureshop-app/README.md#run-locally).

## Read before reusing

1. **Releases are off by default.** Set the repository variable `ENABLE_RELEASE` to `true` to publish,
   sign and promote images. This needs a `secureshop-gitops` repo and a deploy key.
2. **Terraform state points at a specific AWS account.** Change the S3 backend first.
3. **Applying the Terraform creates billable AWS resources.**

Details and fixes: [docs/KNOWN-ISSUES.md](docs/KNOWN-ISSUES.md).
