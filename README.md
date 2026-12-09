# AEGIS-TRAP-PRO

<p align="left">
  <img alt="Platform" src="https://img.shields.io/badge/Platform-AWS-orange">
  <img alt="IaC" src="https://img.shields.io/badge/IaC-Terraform-7B42BC?logo=terraform&logoColor=white">
  <img alt="Automation" src="https://img.shields.io/badge/Automation-Python%20Lambda-3776AB?logo=python&logoColor=white">
  <img alt="CI/CD" src="https://img.shields.io/badge/CI%2FCD-Jenkins%20%2B%20GitHub%20Actions-D24939?logo=jenkins&logoColor=white">
  <img alt="AI backend" src="https://img.shields.io/badge/AI%20Backend-Claude%20Sonnet%204.6-D97757">
</p>

> **AEGIS-TRAP** is a defense-in-depth AWS security project built around **DocuMind** — an AI-powered document summarization app. It demonstrates a complete blue-team loop on a real workload: hardened infrastructure as code, managed threat detection, deception with honeypots and canaries, automated incident response, and forensics-ready evidence handling.

## Overview

AEGIS-TRAP answers one question: **when an attacker hits a real workload on AWS, can we detect them, trick them into revealing themselves, and stop them automatically — with evidence that holds up afterwards?**

The workload being protected is **DocuMind**, a document-summarization application that calls **Claude Sonnet 4.6** (`claude-sonnet-4-6-free`) through an Anthropic-compatible API (APMIX.AI). The app runs on EC2 Auto Scaling behind an Application Load Balancer, and its releases are built and shipped by a Jenkins pipeline triggered from GitHub Actions. Everything — network, compute and security tooling — is provisioned with **Terraform**.

Around the workload the project layers four security capabilities:

| Layer | What it does | Where to look |
|---|---|---|
| **Detect** | GuardDuty, Security Hub, Detective, Inspector, Macie, Trusted Advisor, AWS Config + a centralized log pipeline queried with Athena | [`screenshots/`](screenshots/) |
| **Deceive** | Honeypot VPC with a Cowrie SSH honeypot, decoy S3 "backups" bucket, canary IAM credentials and canary API keys planted on the servers | [`simulations/`](simulations/) |
| **Respond** | EventBridge-routed Lambda playbooks: quarantine, ASG detach, key revocation, forensic snapshots — no human in the loop | [`security-remediation/`](security-remediation/) |
| **Prove** | Object Lock evidence bucket with SHA-256 hashing and chain-of-custody records for every artifact | [`security-remediation/playbooks.tf`](security-remediation/playbooks.tf) |

## Protected workload: DocuMind

- **App**: DocuMind — AI document summarization; the application code lives in the separate [Documind-app repository](https://github.com/BaraaMohamed2311/Documind-app) and is also seeded from [`compute/documind-app/`](compute/documind-app/).
- **Compute**: app Auto Scaling group (min 2 / desired 2 / max 4) in **private subnets**; AMI configurable (hardened AMI recommended).
- **Serving**: Application Load Balancer with HTTPS, plus **decoy paths that always answer 404 and get logged** — anyone poking around the wrong URL is announcing themselves.
- **AI**: summarization via **Claude Sonnet 4.6** (`claude-sonnet-4-6-free`) through an Anthropic-compatible API (APMIX.AI); the API key is stored in SSM Parameter Store and the model is Terraform-configurable via `apmix_model`.
- **CI/CD**: Jenkins in its own ASG (1/1/1) behind the same ALB at `/jenkins`; Jenkins home persisted on EFS so the job survives instance replacement.

## Architecture

```
GitHub Actions ──build trigger──► Application Load Balancer ──/jenkins──► Jenkins (ASG 1/1/1, EFS home)
                                       │
                                       └──app targets──► DocuMind app (ASG 2/2/4, private subnets)
                                                              │
                                                              ▼
                                                   APMIX.AI · Claude Sonnet 4.6 (Anthropic-compatible API)

Security planes (all Terraform-managed):
  Detection : GuardDuty · Security Hub · Detective · Inspector · Macie · Config ·
              Trusted Advisor · CloudTrail (incl. data events)
  Logs      : VPC Flow Logs · ALB access logs · S3 access logs → log archive → Athena
  Deception : honeypot VPC (Cowrie) · decoy S3 bucket · canary IAM user ·
              canary key planted at /opt/documind/.env.bak
  Response  : EventBridge (custom.security.automation) → finding translator →
              quarantine · ASG detach · key revoke · EBS snapshot · alert
  Evidence  : S3 evidence bucket (versioning, Object Lock GOVERNANCE, TLS-only)
```

**Production network** ([`prod-network/`](prod-network/)): VPC `10.0.0.0/16` in `us-east-1` across two AZs — public subnets `10.0.1.0/24` / `10.0.2.0/24`, private subnets `10.0.10.0/24` / `10.0.20.0/24`, NAT gateway and an S3 gateway endpoint. Security logs are archived to the `proj-prod-log-archive` bucket (versioning, KMS, Object Lock governance mode).

## Security layers

### Detection & monitoring

| Service | Role |
|---|---|
| Amazon GuardDuty | Managed threat detection on CloudTrail, VPC Flow Logs and DNS activity |
| AWS Security Hub | Consolidated findings + CIS benchmark score (a "before" baseline is captured first) |
| Amazon Detective | Investigation and root-cause analysis of GuardDuty / Security Hub findings |
| Amazon Inspector | Vulnerability scanning of EC2 instances and installed software |
| Amazon Macie | Sensitive-data discovery in the `proj-prod-documents` bucket |
| AWS Trusted Advisor | Configuration best-practice checks |
| AWS Config | Config rules that flag drift and misconfiguration |

**Log analytics**: CloudTrail, VPC Flow Logs, ALB access logs and S3 server access logs all land in S3 (`proj-prod-log-archive`, `proj-prod-logging-bucket`) and are queried on demand with **Athena** (saved queries, output in `proj-prod-athena-results`). Exported GuardDuty / Security Hub / Macie findings go to `proj-prod-security-findings` for the same workflow — see the query screenshots in [`screenshots/`](screenshots/).

### Deception: honeypots & canaries

- **Honeypot VPC + Cowrie** — a dedicated honeypot network running a [Cowrie](https://github.com/cowrie/cowrie) SSH honeypot. Red-team simulations ([`simulations/ssh_guessing.sh`](simulations/ssh_guessing.sh)) generate SSH brute-force traffic; captured sessions are kept in [`simulations/crowie_results.txt`](simulations/crowie_results.txt) and used to build attacker profiles.
- **Decoy S3 bucket** (`proj-honeypot-decoy` / `documind-backups-prod`) — fake backup files, tagged `Purpose=canary`, with CloudTrail **data events on every `GetObject`**: any read is an incident by definition.
- **Canary IAM user** — a user with no legitimate purpose; any use of its keys (secret exposed only as a sensitive Terraform output) triggers detection.
- **Canary API key on the app servers** — `/opt/documind/.env.bak` (root, mode 600) holds a second canary key; if it ever shows up in attacker traffic, the host is compromised.
- **ALB decoy paths** — requests to decoy URLs return 404 and are logged as canary hits.

Every canary alert names the canary that triggered it and is delivered to the SNS topic (`prod-security-incident-alerts`, email subscription).

### Automated incident response (Lambda playbooks)

Findings flow into EventBridge with source `custom.security.automation`. A **finding translator** Lambda ([`finding_translator.py`](security-remediation/finding_translator.py)) classifies each event into a risk type and routes it to the right playbook:

| Playbook | Triggered by (risk types) | Action |
|---|---|---|
| `quarantine-swap` | compromised instance | Swaps the instance's security groups to an empty **isolation SG** (no inbound, no outbound) |
| `asg-detach` | `COMPROMISED_INSTANCE`, `UNHEALTHY_INSTANCE` | Detaches the instance from the Auto Scaling group (or puts it in Standby) so it stops serving traffic |
| `key-disable-revoke` | `COMPROMISED_CREDENTIALS`, `CREDENTIAL_EXFILTRATION` | Disables leaked IAM access keys and attaches a deny policy, with protected principals exempted |
| `ebs-snapshot` | `COMPROMISED_INSTANCE`, `FORENSIC_SNAPSHOT_REQUEST` | Takes EBS snapshots; on snapshot completion it reads the blocks, computes **SHA-256 hashes** and writes chain-of-custody records to the evidence bucket |
| `generic-alert` | any unmapped GuardDuty / Security Hub / general event | SNS notification only |

Design rules: one **least-privilege IAM role per playbook**, every playbook runs in dry-run before live mode, and every action notifies the SNS topic so the team sees exactly what the automation did.

### Forensics & evidence protection

- **Evidence bucket** with S3 **Object Lock in governance mode**, versioning enabled, a default retention period, and a **TLS-only bucket policy**; no human write access — only the playbook role can write.
- Snapshot block hashes plus collector metadata (item, who collected it, UTC time, location, notes) produce a chain of custody for every artifact.
- The S3 baseline across the project: versioning, KMS encryption where the service supports it, Object Lock (governance mode only, never compliance) on archive/evidence buckets, and public access blocked everywhere — full bucket matrix in [`documentation.pdf`](documentation.pdf).

## CI/CD and deployment flow

1. A push to the app repo has GitHub Actions trigger Jenkins remotely: `curl "https://<alb_dns_name>/jenkins/job/<job_name>/build?token=<secret>"`. The token lives in SSM (`jenkins_trigger_token_param`) and is re-applied to Jenkins on every boot by `init.groovy.d/sync-trigger-token.groovy`, so it always matches the GitHub Actions secret.
2. Jenkins builds the app and publishes artifacts to the `proj-prod-build-artifacts` bucket.
3. Terraform also uploads a seed artifact (`documind/latest.tar.gz`) from [`compute/documind-app/`](compute/documind-app/), so the app boots and deploys **even before Jenkins is configured**.
4. Jenkins home is on EFS, so jobs survive instance replacement; EC2 + ALB health checks launch replacements automatically. Console access uses **SSM port forwarding** instead of SSH.
5. GitHub-to-AWS automation uses **OIDC federation** (no long-lived AWS keys).

## Repository layout

```
.
├── documentation.pdf                     # project guide: team areas, S3 bucket matrix, phases 1–7, key rules
├── AEGIS-TRAP Roadmap Infographic.html   # visual roadmap of the whole project
├── compute/                              # Terraform stack: app + Jenkins compute, ALB, AI model config
│   ├── modules/compute/                  # IAM, SGs, launch templates, ASGs, ALB, EFS, SSM, OIDC, canary alerts
│   ├── documind-app/                     # Jenkinsfile + app payload (seed artifact source)
│   └── terraform.tfvars.example
├── prod-network/
│   ├── environments/00-network/          # prod VPC, subnets, NAT, S3 gateway endpoint
│   ├── environments/01-security/         # plugs security-remediation into the prod VPC
│   └── modules/network/
├── modules/security-remediation/         # standalone quarantine Lambda module (isolation SG + SNS + EventBridge)
├── security-remediation/                 # Lambda playbooks (Python 3.11) + Terraform wiring
│   ├── finding_translator.py             # classifies findings → picks the playbook
│   ├── quarantine_swap.py · asg_detach.py · key_disable_revoke.py · ebs_snapshot.py · generic_alert.py
│   └── playbooks.tf                      # playbook definitions, least-privilege IAM, EventBridge rules, evidence bucket
├── simulations/                          # red-team artifacts: SSH guessing script + Cowrie session capture
├── diagrams/                             # architecture flow diagrams (HTML) + project report (PDF)
├── screenshots/                          # evidence: alerts, findings, Athena and log queries
└── videos/                               # demo recordings (deployment, Athena, remediation, final demo)
```

## Project phases

The project is organized in seven phases — full guide in [`documentation.pdf`](documentation.pdf):

| Phase | Goal |
|---|---|
| 1 | Enable every detection service, finish the log pipeline, build Athena queries, plant and test all canaries |
| 2 | Build alerting + automatic response: EventBridge rules, Lambda playbooks, rules of engagement, red-team kit |
| 3 | Run attack scenarios, collect honeypot data, build attacker profiles, triage findings |
| 4 | Build the forensics case end to end, verify backups, prove forbidden actions are blocked, finalize the audit-log inventory |
| 5 | Demo run-of-show, dashboards, reset runbook, first rehearsal, report draft |
| 6 | Second rehearsal including the no-live-attacker fallback, freeze the environment, finish the report |
| 7 | Deliver the live demo, update the report with final numbers, close out |

## Getting started

Prerequisites (from the other modules): a VPC with public/private subnets, a NAT gateway, an S3 gateway endpoint, a KMS key, and the S3 buckets (`documents`, `build-artifacts`, `logging`). The logging bucket policy must allow the regional ELB principal to write ALB access logs, and the KMS key policy must allow the app/Jenkins roles (or set `create_asg_kms_grant = true`).

```bash
cd compute
cp terraform.tfvars.example terraform.tfvars   # edit: region, vpc_id, subnet ids, bucket names, ami
terraform init
terraform plan
terraform apply
```

If the app/Jenkins IAM roles already exist in the account, import them before applying (see [`compute/README.md`](compute/README.md)).

## Cost estimate

The full environment is priced in the AWS Pricing Calculator:
https://calculator.aws/#/estimate?id=fdca4c571ad5413e7462a4d2d4688d55d7ecf8a0

## Demo artifacts

- `videos/` — final demo (`Aegis-Trap_final_v2.mp4`), automated deployment, Athena log queries, and the security-remediation chain in action
- `screenshots/` — canary & honeypot alerts, GuardDuty / Security Hub / Inspector / Macie consoles, Athena and VPC log queries, and the DocuMind summarize screen
- `diagrams/` — architecture flow diagrams (HTML) and the project report PDF
- `documentation.pdf` — phases, team areas, S3 bucket matrix and key rules

## Team and contributions

| Member | Area |
|---|---|
| Baraa | AWS Organization, IAM, SCPs, production compute, Jenkins CI/CD |
| Mahmoud | Production networking, S3 buckets, EventBridge rules, Lambda response playbooks |
| Ahmed | Detection services: GuardDuty, Security Hub, Detective, Inspector, Macie, Trusted Advisor; reports and metrics |
| Maysoon | Honeypot VPC, Cowrie, decoy S3, red-team simulations and demo content |
| Bareen | AWS Config rules, Athena queries, S3 configuration (Object Lock, versioning, lifecycle, encryption) |

## Related repositories

- [Documind-app](https://github.com/BaraaMohamed2311/Documind-app) — the application being protected.

## Disclaimer

This is an educational, defensive-security project. The honeypot and canaries are deliberate decoys deployed in a controlled AWS environment, and the simulation scripts generate benign traffic against our own infrastructure only. Nothing here is intended for use against systems you do not own. If you deploy something similar, get written rules of engagement approved first.
