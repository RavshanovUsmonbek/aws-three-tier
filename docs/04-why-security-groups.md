# Why Security Groups?

## What is it?
A Security Group is a virtual firewall attached to AWS resources. It controls what traffic is allowed in (inbound) and out (outbound) at the resource level.

## Why do we need them?
Without security groups, every resource can talk to every other resource. We want strict boundaries:
- The internet should only reach the ALB
- The ALB should only reach EKS nodes
- EKS nodes should only reach RDS on the database port

## The three security groups we create

### sg_alb (Application Load Balancer)
| Direction | Port | Source | Reason |
|-----------|------|--------|--------|
| Inbound | 80 | 0.0.0.0/0 | Accept HTTP from internet |
| Inbound | 443 | 0.0.0.0/0 | Accept HTTPS from internet |
| Outbound | All | sg_eks_nodes | Forward to EKS pods |

### sg_eks_nodes (EKS Worker Nodes)
| Direction | Port | Source | Reason |
|-----------|------|--------|--------|
| Inbound | All | sg_alb | Accept traffic from ALB only |
| Inbound | All | sg_eks_nodes | Nodes talk to each other (K8s internals) |
| Outbound | All | 0.0.0.0/0 | Pull images, call AWS APIs |

### sg_rds (Database)
| Direction | Port | Source | Reason |
|-----------|------|--------|--------|
| Inbound | 5432 | sg_eks_nodes | Accept Postgres only from EKS nodes |
| Outbound | None | — | DB never initiates connections |

## How it fits in the architecture
Security groups form concentric rings of protection. Each layer only opens the minimum required port to the layer directly above it.

## Common mistakes
- Using `0.0.0.0/0` as the source for RDS — exposes your database to the entire internet
- Forgetting node-to-node rules in `sg_eks_nodes` — Kubernetes pod networking breaks without it
- Blocking outbound on EKS nodes — they need outbound access to pull Docker images from ECR
