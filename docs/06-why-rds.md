# Why RDS PostgreSQL?

## What is it?
RDS (Relational Database Service) is a managed database service. We use it to run PostgreSQL without managing the underlying server, OS patches, or backups ourselves.

## Why managed vs self-hosted?
If we ran PostgreSQL ourselves on an EC2 instance:
- We'd be responsible for OS patches
- We'd set up backups manually
- We'd handle failover ourselves

RDS handles all of that. We just connect and query.

## Why PostgreSQL?
- Open source, battle-tested
- Strong support in SQLAlchemy (Python ORM we use in FastAPI)
- JSON support, full-text search, and strong data types

## What we create in Terraform

| Config | Value | Reason |
|--------|-------|--------|
| Engine | postgres 15 | Latest stable |
| Instance | db.t3.micro | Cheap for dev/learning |
| Storage | 20 GB | More than enough for todos |
| Multi-AZ | false | Saves cost in dev |
| Public | false | Never exposed to internet |
| Subnet group | Private subnets | Only EKS nodes can reach it |
| Password | Secrets Manager | Never hardcoded |

## How it fits in the architecture
RDS is Tier 3 — the bottom of the stack. Only FastAPI (Tier 2) talks to it, and only on port 5432. No other resource has access.

## How the password is managed
1. Terraform generates a random password with `random_password`
2. Stores it in AWS Secrets Manager
3. FastAPI reads it at startup via environment variable (injected from K8s Secret)

## Common mistakes
- Setting `publicly_accessible = true` — exposes your DB to the internet
- Hardcoding the password in `variables.tf` — use Secrets Manager
- Not creating a `db_subnet_group` — RDS won't know which subnets to use
- Forgetting to allow port 5432 in the RDS security group from EKS nodes
