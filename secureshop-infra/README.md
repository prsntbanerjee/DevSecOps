# secureshop-infra

Terraform for SecureShop Lite: a low-cost AWS environment running k3s on one EC2 instance with
a private PostgreSQL database, plus the security gates that check it.

## What it creates

| File (`envs/free/`) | Resources |
|---|---|
| `network.tf` | VPC, one public and three database subnets, security groups (no NAT, no SSH) |
| `compute.tf` | Ubuntu 24.04 `m7i-flex.large`, encrypted 40 GB disk, IMDSv2, least-privilege IAM role |
| `k3s-bootstrap.sh` | First-boot install of k3s with secrets encryption and a tuned audit policy |
| `database.tf` | Private, encrypted PostgreSQL 18; TLS forced; AWS-managed admin password |
| `logging.tf` | CloudWatch log groups (30 days) with append-only access for the box |
| `ssm.tf` | Session Manager settings: logged sessions, 20-minute idle timeout |
| `versions.tf` | Providers and S3 remote state with native locking |
| `variables.tf`, `outputs.tf` | Inputs (`key_name`, `lab_instance_type`) and outputs |

Other folders: `policies/` (custom Checkov rule), `scripts/` (helpers), `docs/`. CI lives in `/.github/workflows/iac.yml` at the repository root.

## Prerequisites

- Terraform >= 1.10, AWS CLI v2 with the Session Manager plugin, short-lived AWS credentials
- An S3 state bucket **you own**: edit `bucket` in `envs/free/versions.tf`
- An EC2 key pair named `secureshop-key` in `ap-south-1`

## Deploy

> Creates billable resources. Review the plan before applying.

```bash
cd envs/free
terraform init          # add -reconfigure if you changed the backend
terraform plan -out=tfplan
terraform apply tfplan
```

Watch for **replacement of `aws_instance.lab`** in a plan: it destroys the node. AMI and
user-data drift are ignored on purpose; a rebuild is a deliberate `-replace`.

Connect (no SSH):

```bash
aws ssm start-session --region ap-south-1 --target "$(terraform output -raw instance_id)"
```

Tear down with `terraform destroy`. The database keeps **no final snapshot**.

## Security checks

| Check | Pre-commit | CI (`iac.yml`) |
|---|---|---|
| Gitleaks | yes | yes, full history |
| terraform fmt / validate | yes | yes |
| TFLint | yes | no |
| Checkov + `CKV2_SECURESHOP_1` (RDS password must be AWS-managed) | yes | yes |
| Trivy config, HIGH/CRITICAL | yes | yes |

These hooks expect this folder to be the repository root (see [known issues](../docs/KNOWN-ISSUES.md)). They also need `git-secrets`, TFLint, Checkov and Trivy.
CI validates only: it holds no AWS credentials and never applies.

## Scripts

| Script | Purpose |
|---|---|
| `bootstrap-box.sh` | Install the pinned toolchain on a fresh box |
| `wait-cluster.sh` | Wait until every pod is ready |
| `pin-actions.sh <workflow>` | Replace action tags with commit SHAs |
| `testpod.sh` | Shell function printing a Pod Security-compliant test pod |

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| `init` fails with AccessDenied / NoSuchBucket | Backend still points at the original bucket |
| SSM document already exists | It is account-wide: import it into state |
| `InsufficientDBInstanceCapacity` | No `db.t4g.micro` in that AZ; change `availability_zone` |
| RDS is running after you stopped it | AWS restarts stopped instances after 7 days |
| k3s unhealthy after boot | Check `systemctl status k3s` before looking at pods |

## More

[Threat model](docs/threat-model.md) ·
[Rebuild runbook](docs/rebuild-runbook.md) ·
[Engineering journal](docs/journal.md) ·
[Toolchain versions](docs/toolchain.txt)
