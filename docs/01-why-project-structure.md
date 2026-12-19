# Why This Project Structure?

## What is it?
We separate the project into four top-level folders: `frontend/`, `backend/`, `infra/`, and `helm/`. Each folder owns one concern and nothing else.

## Why do we need it?
When a project grows, mixing concerns creates confusion — a developer fixing a React bug should not need to scroll past Terraform files. Clear separation means:
- Different team members can own different folders
- CI/CD pipelines can trigger only on relevant changes (e.g. only rebuild Docker image if `backend/` changed)
- Easier to understand what changed in a code review

## How it fits in the architecture
```
frontend/   → Tier 1 (Presentation)
backend/    → Tier 2 (Application)
infra/      → Provisions all AWS resources for all tiers
helm/       → Tells Kubernetes how to run Tier 2 inside EKS
docs/       → Explains why decisions were made
```

## Common mistakes
- Putting Kubernetes manifests inside `backend/` — Helm/K8s config is infrastructure, not application code
- Putting Terraform outputs directly in `frontend/` — use environment variables at build time instead
- One giant folder with everything — works for demos, breaks for teams
