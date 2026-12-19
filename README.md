# AWS Three-Tier Todo App

A production-style Todo application built on AWS using a classic three-tier architecture: React frontend, FastAPI backend, and PostgreSQL database. The entire infrastructure is provisioned with Terraform and the backend is deployed to Kubernetes via a Helm chart.

## Architecture

![AWS Architecture](docs/architecture.png)

> To regenerate this image, open `docs/architecture.drawio` at [diagrams.net](https://app.diagrams.net), then File → Export as → PNG → save as `docs/architecture.png`.

## Tech Stack

| Layer | Technology | Hosting |
|-------|-----------|---------|
| Frontend | React (Vite) | S3 + CloudFront |
| Backend | Python FastAPI | EKS (EC2 node group) |
| Database | PostgreSQL 15 | RDS (private subnets) |
| Container registry | Docker + ECR | AWS-managed |
| Secrets | DB password | Secrets Manager |
| IaC | Terraform | Local state |
| K8s deploy | Helm chart | `helm/todo-app/` |

## How It Works

### Tier 1 — Frontend
React is built with Vite into static files and uploaded to a private S3 bucket. CloudFront serves the files globally via an Origin Access Control (OAC), so the bucket is never directly public.

### Tier 2 — Backend
FastAPI runs inside Docker containers pushed to ECR. EKS manages EC2 `t3.medium` nodes across two availability zones. The AWS Load Balancer Controller watches for Kubernetes `Ingress` resources and provisions an Application Load Balancer (ALB) automatically. Requests flow: Internet → IGW → ALB → EKS pods.

### Tier 3 — Data
RDS PostgreSQL 15 sits in private subnets, reachable only from EKS nodes (enforced by security groups). The database password is stored in Secrets Manager and injected into pods at runtime via a Kubernetes Secret.

## Networking

```
VPC: 10.0.0.0/16  (us-east-1)

Public subnets:   10.0.1.0/24 (us-east-1a)  — ALB, NAT Gateway
                  10.0.2.0/24 (us-east-1b)  — ALB, NAT Gateway

Private subnets:  10.0.3.0/24 (us-east-1a)  — EKS nodes, RDS
                  10.0.4.0/24 (us-east-1b)  — EKS nodes, RDS
```

Outbound internet access from private subnets (e.g. pulling ECR images) goes through the NAT Gateways.

## Security Groups

```
sg_alb       — inbound 80/443 from 0.0.0.0/0
sg_eks_nodes — inbound from sg_alb only
sg_rds       — inbound 5432 from sg_eks_nodes only
```

## Project Structure

```
.
├── backend/          # FastAPI application
├── frontend/         # React (Vite) application
├── helm/
│   └── todo-app/     # Helm chart (Chart.yaml, values.yaml, templates/)
├── infra/            # Terraform files (one .tf per concern)
├── docs/             # Explanation docs + architecture diagram
│   ├── architecture.drawio
│   ├── architecture.png
│   └── 01-why-project-structure.md ... 14-why-deploy-frontend.md
└── README.md
```

## Prerequisites

- AWS CLI configured (`profile: myprofile`, region: `us-east-1`)
- Terraform >= 1.5
- Docker
- `kubectl` + `helm`

## Build Order

1. Terraform base (`providers.tf`, `variables.tf`)
2. VPC + subnets + IGW + NAT Gateways
3. Security Groups
4. ECR repository
5. RDS PostgreSQL + Secrets Manager
6. EKS cluster + node group + IRSA
7. S3 bucket + CloudFront distribution
8. FastAPI application code
9. Docker image → push to ECR
10. Helm chart deployment
11. AWS Load Balancer Controller
12. React application code
13. Frontend build → upload to S3
