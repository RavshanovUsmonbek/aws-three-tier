# Why VPC & Networking?

## What is it?
A VPC (Virtual Private Cloud) is your own isolated network inside AWS. Everything we build lives inside it. Think of it as a private data center in the cloud that only you control.

## Core components we create

| Resource | Purpose |
|----------|---------|
| VPC (10.0.0.0/16) | The network boundary — up to 65,536 IP addresses |
| Public Subnets x2 | Reachable from internet — ALB and NAT Gateways live here |
| Private Subnets x2 | No direct internet access — EKS nodes and RDS live here |
| Internet Gateway | The front door — allows public subnets to reach the internet |
| NAT Gateway x2 | One-way door — allows private subnets to reach the internet (for pulling Docker images), but internet cannot reach them |
| Route Tables | Rules that say "to reach X, go through Y" |

## Why two AZs?
If one AWS Availability Zone goes down (hardware failure, power outage), the other keeps serving traffic. We spread resources across `us-east-1a` and `us-east-1b` for this reason.

## Why are EKS and RDS in private subnets?
They should never be directly reachable from the internet. Only the ALB (in the public subnet) talks to EKS nodes. Only EKS nodes talk to RDS. This is defense-in-depth.

## How it fits in the architecture
```
Internet → IGW → Public Subnet (ALB) → Private Subnet (EKS) → Private Subnet (RDS)
                                ↑
                          NAT Gateway
                          (lets EKS nodes pull images outbound)
```

## Common mistakes
- Forgetting the EKS subnet tags (`kubernetes.io/role/elb`) — the AWS Load Balancer Controller needs these to know which subnets to place ALBs in
- Using only one AZ — saves money but kills availability
- Making RDS publicly accessible — never do this in production
