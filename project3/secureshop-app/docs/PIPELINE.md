# CI and supply-chain pipeline

Defined in [`.github/workflows/ci.yml`](../../../.github/workflows/ci.yml). Runs on pull requests and
pushes to `main`.

```mermaid
flowchart LR
  S[secrets] --> B
  T[sast] --> B
  C[sca] --> B["build-scan: api, web"]
  B -->|main only| P[promote]
```

| Job | Does | Fails when |
|---|---|---|
| `secrets` | Gitleaks over full history | A secret is found |
| `sast` | Semgrep default, OWASP and custom rules; uploads SARIF | Any finding |
| `sca` | Trivy on dependencies, secrets and Dockerfiles | HIGH/CRITICAL |
| `build-scan` | Builds and scans each image | Fixable HIGH/CRITICAL not in `.trivyignore` |
| `build-scan` (main) | Pushes to GHCR, signs, attaches SBOM, records provenance | Any step errors |
| `promote` (main) | Verifies signatures, commits digests to gitops | Signature is not from this workflow on `main` |

Nothing is pushed or signed on pull requests, or on `main` unless the repository variable
`ENABLE_RELEASE` is `true`.

## Required setup

| Item | Why |
|---|---|
| Repository variable `ENABLE_RELEASE` = `true` | Publishing, signing and promotion are skipped without it |
| `<owner>/secureshop-gitops` with `overlays/dev` | Promote target |
| Secret `GITOPS_DEPLOY_KEY` (write, that repo only) | Promote push |
| Ruleset requiring the CI checks on `main` | Otherwise failing PRs can merge |

## Verify an image

```bash
cosign verify "ghcr.io/<owner>/secureshop-api@sha256:<digest>" \
  --certificate-identity "https://github.com/<owner>/<repo>/.github/workflows/ci.yml@refs/heads/main" \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

Verify by digest, never by tag. Renaming the owner, repo or workflow file changes the signing
identity, so update every verifier (including the cluster's Kyverno policy).

## When a gate fails

| Job | First response |
|---|---|
| `secrets` | **Rotate the credential first**, then clean up history |
| `sast` | Fix the code; avoid blanket ignores |
| `sca` / image scan | Update the package or base digest. If unreachable, add a `.trivyignore` entry with a reason and expiry |
| `promote` | Check the deploy key, the gitops repo, and that both images were signed in this run |

**Rollback:** revert the promote commit in the gitops repo; ArgoCD restores the previous digests.
