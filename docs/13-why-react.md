# Why React + Vite?

## What is it?
React is a JavaScript library for building user interfaces. Vite is the build tool that compiles and bundles the React code into static files that browsers can run.

## Why React?
- Component-based — UI is broken into reusable pieces (TodoList, TodoItem, AddTodo)
- Reactive — when state changes (a todo is added), the UI updates automatically without page refresh
- Industry standard — widely used, large ecosystem, easy to find help

## Why Vite over Create React App (CRA)?
| | Vite | CRA |
|--|------|-----|
| Dev server startup | Instant | 10-30 seconds |
| Hot reload | Near instant | Slower |
| Build output | Small, optimized | Larger |
| Maintenance | Actively maintained | Deprecated |

Always use Vite for new React projects.

## Project structure
```
frontend/src/
├── App.jsx              ← Root component, sets up layout
├── api.js               ← All axios HTTP calls to FastAPI backend
└── components/
    ├── TodoList.jsx     ← Renders the list of todos
    ├── TodoItem.jsx     ← Single todo row (complete/delete buttons)
    └── AddTodo.jsx      ← Input form to create a new todo
```

## How the frontend talks to the backend
All API calls go through `api.js` using axios:
```javascript
const API_URL = import.meta.env.VITE_API_URL  // ALB DNS name

export const getTodos = () => axios.get(`${API_URL}/todos`)
export const createTodo = (title) => axios.post(`${API_URL}/todos`, { title })
export const deleteTodo = (id) => axios.delete(`${API_URL}/todos/${id}`)
```

`VITE_API_URL` is set at build time — it becomes the ALB's DNS name from the Terraform output.

## How it fits in the architecture
React is Tier 1. It runs entirely in the user's browser. It has no direct database access. All data operations go through FastAPI (Tier 2) via HTTP.

## Common mistakes
- Hardcoding the API URL (`http://localhost:8000`) — use `VITE_API_URL` env var
- Calling the backend directly from JavaScript without CORS headers on FastAPI — requests will be blocked by the browser
- Forgetting to set `VITE_API_URL` before `npm run build` — API calls go nowhere
