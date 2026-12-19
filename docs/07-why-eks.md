# Why EKS?

## What is it?
EKS (Elastic Kubernetes Service) is AWS's managed Kubernetes service. It runs the Kubernetes control plane (API server, scheduler, etcd) for you, and you manage the worker nodes where your pods run.

## Why Kubernetes over plain EC2?
If we ran FastAPI on plain EC2:
- We'd manually SSH in to deploy new versions
- We'd write custom scripts for health checks and restarts
- Scaling would mean manually adding EC2 instances

Kubernetes gives us:
- **Self-healing** — if a pod crashes, K8s restarts it automatically
- **Rolling deployments** — new version deployed with zero downtime
- **Declarative config** — describe desired state, K8s figures out how to get there
- **Horizontal scaling** — add replicas with one command

## Why EC2 nodes over Fargate?
| | EC2 Node Group | Fargate |
|--|---------------|---------|
| Cost | Cheaper at scale | Pay per pod |
| Control | Full OS access | No node access |
| Startup | Fast | Slower cold start |
| Use case | Steady workloads | Bursty/variable |

For a persistent web API, EC2 nodes are more cost-effective.

## What we create in Terraform

**EKS Cluster:**
- Kubernetes version `1.31`
- Control plane in private subnets
- IAM role with `AmazonEKSClusterPolicy`

**Node Group:**
- Instance type: `t3.medium` (2 vCPU, 4 GB RAM — enough for learning)
- Desired: 2 nodes, Min: 1, Max: 3
- Nodes in private subnets
- IAM role with: `AmazonEKSWorkerNodePolicy`, `AmazonEKS_CNI_Policy`, `AmazonEC2ContainerRegistryReadOnly`

## How it fits in the architecture
```
ALB (public subnet)
  → routes HTTP to →
EKS Node (private subnet)
  → pod running FastAPI
  → connects to RDS
```

## Common mistakes
- Placing EKS nodes in public subnets — they should be private; ALB handles public traffic
- Forgetting the CNI policy on the node role — pod networking breaks
- Not tagging subnets with `kubernetes.io/cluster/<name>` — ALB controller cannot discover subnets
