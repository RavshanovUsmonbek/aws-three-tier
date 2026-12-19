# Why This Terraform Layout?

## What is it?
We use a flat file structure inside `infra/` — one `.tf` file per AWS concern (vpc.tf, eks.tf, rds.tf, etc.) rather than nested modules.

## Why do we need it?
Terraform modules are powerful but add indirection. For a learning project or a small team:
- Flat files are easier to read top-to-bottom
- You always know exactly which file to open (`rds.tf` = everything about RDS)
- No jumping between module caller and module definition to understand what's happening

## File layout
```
infra/
├── providers.tf        ← AWS provider config, Terraform version
├── variables.tf        ← All input variables in one place
├── outputs.tf          ← Values exported after apply (VPC ID, EKS endpoint, etc.)
├── vpc.tf              ← VPC, subnets, IGW, NAT, route tables
├── security_groups.tf  ← All security groups
├── ecr.tf              ← ECR repository
├── rds.tf              ← RDS instance + subnet group + secret
├── eks.tf              ← EKS cluster + IAM roles + node group
└── s3_cloudfront.tf    ← S3 bucket + CloudFront distribution
```

## How it fits in the architecture
Terraform is the blueprint. It creates every AWS resource before any application code is deployed. Think of it as building the house before moving furniture in.

## Common mistakes
- Hardcoding account IDs, region, or passwords directly in `.tf` files — use `variables.tf` and `terraform.tfvars`
- Running `terraform apply` without `terraform plan` first — always review the plan
- Not storing Terraform state remotely — for teams, state must be in S3 + DynamoDB, not local
