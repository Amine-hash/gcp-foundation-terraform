# GCP foundation with Terraform

> Status: work in progress. Built while preparing for the Google Cloud Associate Cloud Engineer exam.

## Problem
A team needs a secure, low-cost GCP starting point: a project, least-privilege IAM, a private network and a budget guardrail, all reproducible from code.

## Architecture
_TODO: diagram (draw.io or Mermaid)_

## What this deploys
- [ ] Project with required APIs enabled
- [ ] Budget alert on the billing account
- [ ] Custom VPC, one subnet, no default network
- [ ] Firewall rules: deny by default, allow IAP SSH only
- [ ] Service account with least privilege
- [ ] Private VM reachable only via IAP (no public IP)
- [ ] Remote state in a GCS bucket with versioning

## Design decisions
See [docs/adr](docs/adr).

## How to run
```bash
gcloud auth application-default login
cd environments/dev
terraform init
terraform plan
terraform apply
```

## Cost
_TODO: estimate per hour and per month._

## Cleanup
```bash
terraform destroy
```

## What I learned
_TODO_
