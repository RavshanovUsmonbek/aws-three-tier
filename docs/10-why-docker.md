# Why Docker?

## What is it?
Docker packages your application and all its dependencies (Python, libraries, config) into a single portable image. That image runs identically on your laptop, on a colleague's machine, and on EKS in AWS.

## Why containerize FastAPI?
Without Docker, deploying Python to EKS would require:
- Installing Python on every EC2 node
- Installing the right pip packages on every node
- Managing version conflicts if you run multiple apps

With Docker:
- One image contains everything
- EKS just pulls the image and runs it
- No environment setup on the nodes

## The Dockerfile
```dockerfile
FROM python:3.11-slim        # Small base image — no unnecessary tools
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt   # Install deps as a separate layer (caching)
COPY . .
EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

## Why `python:3.11-slim`?
- `python:3.11` full image = ~900 MB
- `python:3.11-slim` = ~130 MB
- Smaller image = faster pull from ECR, smaller attack surface

## Build → Tag → Push flow
```
docker build -t todo-app-backend ./backend
  ↓ creates image locally

docker tag todo-app-backend:latest <ecr_url>:latest
  ↓ gives it the ECR address

docker push <ecr_url>:latest
  ↓ uploads to ECR

EKS pulls <ecr_url>:latest when starting a pod
```

## How it fits in the architecture
Docker is the packaging step between writing code and running it in Kubernetes. Without it, EKS has no artifact to run.

## Common mistakes
- Not using `.dockerignore` — accidentally copying `.env` files or `node_modules` into the image
- Running the app as root inside the container — add a non-root user for security
- Using `latest` tag only — in production always tag with a version or git commit SHA
- Copying all files before installing dependencies — this busts the Docker layer cache on every code change
