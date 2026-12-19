# Why ECR?

## What is it?
ECR (Elastic Container Registry) is AWS's private Docker image registry. It stores the Docker images that EKS pulls when starting your FastAPI pods.

## Why not Docker Hub?
| | Docker Hub | ECR |
|--|-----------|-----|
| Privacy | Public by default | Private by default |
| Auth | Separate login | Uses your AWS IAM credentials |
| Network | Traffic leaves AWS | Stays inside AWS (faster, cheaper) |
| Rate limits | Yes (100 pulls/6h free tier) | No |

## How it works
```
1. You build Docker image locally
2. You push image to ECR (docker push)
3. EKS node pulls image from ECR when scheduling a pod
4. Pod starts running your FastAPI app
```

## What we create in Terraform
- One ECR repository named `todo-app-backend`
- Image scanning on push (detects known CVEs in your image)
- Lifecycle policy: keep only the last 10 images (prevents storage bloat)

## How it fits in the architecture
ECR is the bridge between your local development machine and the EKS cluster. Without it, EKS has no place to pull your custom application image from.

## Common mistakes
- Forgetting to authenticate Docker to ECR before pushing (`aws ecr get-login-password`)
- Not tagging images with a version — always use a tag, never rely on `latest` alone in production
- Not attaching `AmazonEC2ContainerRegistryReadOnly` policy to the EKS node IAM role — pods will fail to pull images
