# DevSecOps lifecycle

How a change travels from laptop to cluster, and which control can stop it at each stage.

```mermaid
flowchart LR
  A[pre-commit] --> B[Pull request]
  B --> C[secrets + SAST + SCA]
  C --> D[Build + image scan]
  D --> E["Push, sign, SBOM, provenance (main only)"]
  E --> F[Verify signature]
  F --> G["Commit digest to gitops"]
  G --> H["ArgoCD + admission policy"]
  H --> I["Falco, audit log, CloudWatch"]
```

## Controls by stage

| Stage | Control | Where | Blocks? |
|---|---|---|---|
| Commit | Gitleaks, git-secrets, private-key check | `.pre-commit-config.yaml` (both) | Yes, locally; bypassable with `--no-verify` |
| Commit | terraform fmt/validate, TFLint, Checkov, Trivy | infra pre-commit | Yes, locally |
| PR | Gitleaks over full history | both workflows | Yes |
| PR | Semgrep: default, OWASP Top Ten, custom CWE-89 rule | app `ci.yml` | Yes |
| PR | Trivy: dependencies, secrets, Dockerfiles | app `ci.yml` | HIGH/CRITICAL |
| PR | Checkov + custom `CKV2_SECURESHOP_1`, Trivy config | infra `iac.yml` | Yes |
| Build | Hash-locked, wheel-only dependencies; digest-pinned bases | Dockerfiles | Yes |
| Build | Trivy image scan | app `ci.yml` | Fixable HIGH/CRITICAL |
| Release | Keyless Cosign signature, CycloneDX SBOM, SLSA provenance | app `ci.yml` | Promote verifies the signature |
| Deploy | Digest-only GitOps; CI never touches the cluster | `promote` job | Yes |
| Admission | Pod Security, Gatekeeper, Kyverno signature check | *(gitops repo)* | Yes |
| Runtime | Falco, Kubernetes audit log, Prometheus alerts | *(gitops repo)*, `k3s-bootstrap.sh` | Detects only |
| Evidence | Append-only CloudWatch logs, recorded SSM sessions | `logging.tf`, `ssm.tf` | Tamper-resistant |

## Design principles

- **Pin everything.** Actions by commit SHA, images by digest, Python packages by hash.
- **No long-lived CI secrets**, except one deploy key scoped to the gitops repo. Signing uses OIDC.
- **Least privilege per job.** Workflows default to `contents: read`; jobs opt in to more.
- **Exceptions are documented.** Every Checkov skip states a reason; CVE exceptions carry a
  reason and an expiry date.
- **Evidence leaves the box.** The host can append logs but cannot delete them or shorten retention.
