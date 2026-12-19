# Why AWS Load Balancer Controller?

## What is it?
The AWS Load Balancer Controller is a Kubernetes controller that runs inside your EKS cluster. It watches for Ingress resources and automatically creates and manages AWS Application Load Balancers (ALBs).

## Why do we need it?
Without it, `ingress.yaml` does nothing. Kubernetes by itself doesn't know how to create an AWS ALB — it only knows about its own internal abstractions. The controller is the bridge between Kubernetes Ingress and AWS networking.

## How it works
```
1. You apply ingress.yaml to the cluster
2. ALB Controller sees the new Ingress resource
3. It calls AWS APIs to create an ALB in the public subnets
4. It registers EKS pod IPs as targets in the ALB target group
5. ALB starts forwarding traffic to your FastAPI pods
6. When pods restart/scale, the controller updates ALB targets automatically
```

## Installation overview
The controller runs as a pod inside `kube-system`. It needs:

1. **IAM Policy** — allows the controller to call AWS ALB APIs (create/delete/modify load balancers)
2. **IAM Role with OIDC trust** — the pod assumes this role using EKS IRSA (IAM Roles for Service Accounts)
3. **Helm install** — deploys the controller pod into the cluster

```bash
helm repo add eks https://aws.github.io/eks-charts
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n kube-system \
  --set clusterName=todo-app-eks \
  --set serviceAccount.annotations."eks\.amazonaws\.com/role-arn"=<iam_role_arn>
```

## What is OIDC / IRSA?
Normally AWS IAM roles are for EC2 instances or users. IRSA (IAM Roles for Service Accounts) lets a Kubernetes pod assume an IAM role directly. This is how the controller pod gets permission to call AWS APIs without storing AWS credentials inside the cluster.

## How it fits in the architecture
```
ingress.yaml (Kubernetes)
  → ALB Controller reads it
  → Calls AWS to create ALB (public subnet)
  → ALB forwards to FastAPI pods (private subnet)
```

## Common mistakes
- Not creating the OIDC provider for the EKS cluster — IRSA doesn't work without it
- Wrong cluster name in Helm values — controller cannot find the right cluster
- Not waiting for the controller pod to be `Running` before applying Ingress — ALB won't be created
- Forgetting the subnet tags on VPC subnets — controller cannot discover where to place the ALB
