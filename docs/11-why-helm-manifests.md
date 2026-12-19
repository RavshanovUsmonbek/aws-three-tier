# Why Helm Charts?

## What is it?
Helm is the package manager for Kubernetes. Instead of applying plain YAML files directly, you define a **chart** — a templated, versioned, reusable package that describes how your application runs in Kubernetes.

## Why Helm over plain kubectl manifests?

| Plain kubectl | Helm |
|--------------|------|
| Hardcoded values in every YAML | Variables in `values.yaml` |
| `kubectl apply -f` each file | One `helm install` command |
| No rollback | `helm rollback todo-app 1` |
| No version history | Full release history |
| Must manually track what's deployed | `helm list` shows all releases |

## Helm chart structure

```
helm/
└── todo-app/
    ├── Chart.yaml              ← Chart metadata (name, version)
    ├── values.yaml             ← Default configurable values
    └── templates/
        ├── namespace.yaml      ← Isolated namespace for all our resources
        ├── secret.yaml         ← DB credentials injected as env vars into pods
        ├── deployment.yaml     ← Defines how FastAPI pods run
        ├── service.yaml        ← Stable internal address routing to healthy pods
        └── ingress.yaml        ← Tells ALB controller to create a public ALB
```

## How templating works
Instead of hardcoding values, templates reference `values.yaml`:

```yaml
# templates/deployment.yaml
image: {{ .Values.image.repository }}:{{ .Values.image.tag }}
replicas: {{ .Values.replicaCount }}
```

```yaml
# values.yaml
image:
  repository: 830325870084.dkr.ecr.us-east-1.amazonaws.com/todo-app-backend
  tag: latest
replicaCount: 2
```

You override values at deploy time without changing any files:
```bash
helm upgrade todo-app ./helm/todo-app --set image.tag=v2
```

## The five templates explained

### namespace.yaml
Creates an isolated namespace `todo-app`. All our resources live here, separate from system resources in `kube-system`.

### secret.yaml
Stores DB credentials (host, port, name, user, password) as a Kubernetes Secret. Values come from `values.yaml` or `--set` flags at deploy time. Pods read these as environment variables.

### deployment.yaml
Tells Kubernetes:
- How many replicas to run (`replicaCount` from values)
- Which ECR image to pull
- Which secrets to inject as env vars
- Health check: `GET /health` (readinessProbe + livenessProbe)
- CPU/memory resource limits

### service.yaml
Creates a `ClusterIP` service — a stable internal DNS name that routes traffic to whichever pods are healthy. Pods restart and get new IPs; the Service address never changes.

### ingress.yaml
Tells the AWS Load Balancer Controller to create an internet-facing ALB. The ALB routes external HTTP traffic to the Service.

```yaml
annotations:
  kubernetes.io/ingress.class: alb
  alb.ingress.kubernetes.io/scheme: {{ .Values.ingress.scheme }}
  alb.ingress.kubernetes.io/target-type: {{ .Values.ingress.targetType }}
```

## Key Helm commands
```bash
# First deploy
helm install todo-app ./helm/todo-app --namespace todo-app --create-namespace

# Deploy with overrides
helm install todo-app ./helm/todo-app \
  --set image.repository=<ecr_url> \
  --set database.host=<rds_endpoint>

# Update after changes
helm upgrade todo-app ./helm/todo-app --reuse-values --set image.tag=v2

# Rollback to previous version
helm rollback todo-app 1

# See release history
helm history todo-app

# Remove everything
helm uninstall todo-app
```

## How it fits in the architecture
```
Internet
  → ALB (created by ingress.yaml template)
  → Service (service.yaml routes to healthy pods)
  → Pod (deployment.yaml defines the pod)
  → reads secrets (secret.yaml injects DB creds)
  → connects to RDS
```

## Common mistakes
- Forgetting `target-type: ip` annotation — traffic won't reach pods with EKS CNI networking
- Storing real secrets in `values.yaml` and committing to Git — use `--set` flags or external secret management
- Not setting resource limits — one pod can consume all node resources
- No readinessProbe — Kubernetes sends traffic to pods before they're ready, causing errors
- Running `helm install` twice — use `helm upgrade --install` to handle both cases
