# Why Deploy Frontend This Way?

## What is it?
Deploying the React frontend means: build the static files locally, upload them to S3, then invalidate the CloudFront cache so users get the new version.

## The three-step deploy process

### Step 1 — Build
```bash
cd frontend
VITE_API_URL=http://<alb-dns-name> npm run build
```
Vite compiles all React code into the `dist/` folder:
```
dist/
├── index.html
├── assets/
│   ├── index-abc123.js    ← All your React code
│   └── index-abc123.css
```
The `VITE_API_URL` is baked into `bundle.js` at build time — that's how the browser knows where to call the API.

### Step 2 — Upload to S3
```bash
aws s3 sync dist/ s3://<bucket-name>/ --profile myprofile --delete
```
- `sync` only uploads files that changed — fast for small updates
- `--delete` removes files in S3 that no longer exist in `dist/` — keeps S3 clean

### Step 3 — Invalidate CloudFront cache
```bash
aws cloudfront create-invalidation \
  --distribution-id <dist-id> \
  --paths "/*" \
  --profile myprofile
```
CloudFront caches files at edge locations. After uploading new files to S3, you must invalidate the cache — otherwise users still see the old version for up to 24 hours.

## Why do we bake the API URL at build time?
React (Vite) is a static build — there is no server to inject environment variables at runtime. The API URL must be known when you run `npm run build`. This is why we get the ALB DNS from `terraform output` first, then build.

## How it fits in the architecture
This is the final step of Tier 1 deployment. After this:
- Users visit the CloudFront URL
- Browser downloads `index.html` + `bundle.js` from CloudFront/S3
- React app boots in the browser
- React calls the ALB (Tier 2) for todo data

## Common mistakes
- Forgetting to invalidate CloudFront — users see stale files
- Not passing `VITE_API_URL` before the build — API calls fail silently
- Using `aws s3 cp` instead of `aws s3 sync` — `cp` doesn't delete old files
- Uploading `dist/` as a folder (not its contents) — files end up at `s3://bucket/dist/index.html` instead of `s3://bucket/index.html`
