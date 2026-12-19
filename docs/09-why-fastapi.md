# Why FastAPI?

## What is it?
FastAPI is a modern Python web framework for building APIs. It is fast, easy to write, and automatically generates OpenAPI documentation.

## Why FastAPI over Flask or Django?
| | FastAPI | Flask | Django |
|--|---------|-------|--------|
| Speed | Very fast (async) | Moderate | Moderate |
| Auto docs | Yes (Swagger UI) | No | No |
| Type hints | Built-in validation | Manual | Manual |
| Learning curve | Low | Low | High |
| Best for | APIs | Small apps | Full web apps |

For a backend that only serves a JSON API (no HTML rendering), FastAPI is the right tool.

## Project structure
```
backend/
├── main.py        ← Creates FastAPI app, registers routes
├── models.py      ← SQLAlchemy ORM model for the Todo table
├── database.py    ← Creates DB engine and session from env vars
├── schemas.py     ← Pydantic models for request/response validation
└── requirements.txt
```

## API endpoints
| Method | Path | What it does |
|--------|------|-------------|
| GET | /health | Returns `{"status": "ok"}` — used by K8s health probes |
| GET | /todos | Returns all todos from DB |
| POST | /todos | Creates a new todo |
| PUT | /todos/{id} | Updates a todo (mark complete, change title) |
| DELETE | /todos/{id} | Deletes a todo |

## Why environment variables for DB config?
The database host, port, name, user, and password differ between:
- Local development
- EKS in AWS

We read them from environment variables at startup (`os.getenv`). In Kubernetes, these are injected via a Secret. This way the same Docker image works in all environments.

## How it fits in the architecture
FastAPI is Tier 2 — the brain. It receives HTTP requests from React (via ALB), runs business logic, and reads/writes data to RDS.

## Common mistakes
- Hardcoding DB connection string in `database.py` — always use env vars
- Not adding a `/health` endpoint — Kubernetes readiness/liveness probes will fail
- Opening a new DB connection per request — use SQLAlchemy session management properly
