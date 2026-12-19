# Why S3 + CloudFront for the Frontend?

## What is it?
- **S3** stores the built React app as static files (HTML, JS, CSS)
- **CloudFront** is AWS's CDN — it caches and serves those files from edge locations worldwide

## Why not run React in a container?
React (with Vite, plain CRA) compiles down to static files at build time. There is no server-side code that needs to run. Serving static files from a container would waste compute and cost more.

> If you used **Next.js with server-side rendering**, you would need a running server. For plain React, you don't.

## Why CloudFront in front of S3?
| Without CloudFront | With CloudFront |
|-------------------|----------------|
| S3 URL only (not custom domain easily) | Custom domain + HTTPS via ACM |
| Served from one region | Served from 400+ edge locations globally |
| Every request hits S3 | Cached at edge — faster + cheaper |
| No HTTPS on S3 static website | HTTPS by default |

## Security: S3 is NOT public
We block all public access to S3. Only CloudFront can read from it via **Origin Access Control (OAC)**. Users cannot access S3 directly — they must go through CloudFront.

```
User → CloudFront (HTTPS) → S3 (private, OAC only)
```

## React Router support
React apps use client-side routing (`/todos/1`, `/about`). S3 doesn't know about these routes — it would return a 404. We configure CloudFront to redirect all 404 errors back to `index.html`, letting React Router handle them.

## How it fits in the architecture
S3 + CloudFront is Tier 1. It delivers the React app to the browser. The browser then makes API calls to the ALB (Tier 2) for data.

## Common mistakes
- Making S3 bucket public instead of using OAC — security risk
- Forgetting the 404 → index.html custom error response — React Router breaks on page refresh
- Not running CloudFront invalidation after deploying new files — users get stale cached version
