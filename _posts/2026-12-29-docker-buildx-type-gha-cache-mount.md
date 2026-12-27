---
date: 2026-12-29 10:17:44 +0900
layout: post
title: "Speeding Up Docker CI Builds with Buildx type=gha Cache"
category: Cloud & DevOps
tags: [Docker, Buildx, BuildKit, GitHub Actions, CI/CD, Caching, Troubleshooting]
pair_id: "pair_20261229"
fact_check_sources:
  - "https://docs.docker.com/build/cache/backends/gha/"
  - "https://docs.docker.com/build/cache/optimize/"
verification_date: "2026-12-23"
---

A multi-stage `Dockerfile` builds in 12 seconds on a developer's laptop, yet takes 11 minutes on every single GitHub Actions pull request. Inspecting the workflow logs reveals that `npm ci`, `pip install`, or `go mod download` re-downloads hundreds of megabytes of packages from scratch on every ephemeral runner, even when `package-lock.json` did not change.

> Reference: Docker Official Docs `GitHub Actions cache` and `Optimize cache usage in builds` (https://docs.docker.com/build/cache/backends/gha/)

```text
#12 [builder 4/6] RUN npm ci
#12 0.412 Error: cache miss on layer sha256:9b2e... — downloading 842 packages from registry.npmjs.org
#12 394.812 added 842 packages in 6m 34s
```

## 1. Root Cause Analysis: Ephemeral Runners + `mode=min` Default

GitHub-hosted runners (`ubuntu-latest`) start with a completely empty local Docker BuildKit cache on every job. Even if you enable `docker/build-push-action` with `cache-to: type=gha`, two defaults quietly sabotage your cache hit rate:

1. **Default `mode=min` drops intermediate builder stages**: By default, `cache-to: type=gha` exports only the layers present in the **final** stage (`FROM node:20-alpine-slim`). In a multi-stage `Dockerfile`, the `builder` stage containing compilers, `node_modules` build artifacts, and package caches is discarded from the exported cache—guaranteeing a cold build next time.
2. **Standard `RUN npm ci` invalidates the entire layer on any lockfile bump**: Whenever a single dependency version updates in `package-lock.json`, `COPY package*.json ./` invalidates the `RUN npm ci` layer, forcing BuildKit to re-fetch all 842 packages instead of reusing the unchanged tarballs in `/root/.npm`.

## 2. Why Naive Fixes Fail (Wrong Fix)

When CI Docker builds crawl, two common workarounds backfire:

1. **Running `actions/cache@v4` on `/var/lib/docker`**: Archiving raw `/var/lib/docker` overlay2 directories into a tarball frequently corrupts BuildKit metadata, hits GitHub's 10 GB cache eviction limit rapidly, and wastes minutes compressing/decompressing gigabytes on every run.
2. **Collapsing multi-stage builds into a single stage just to keep layers**: Merging builder tools into the runtime image bloats production container size from `140 MB` to `1.2 GB` and introduces compiler/CVE attack surface.

## 3. Production Fix: `mode=max` + `scope` + `RUN --mount=type=cache`

### Step 1: Configure `docker/setup-buildx-action` and `type=gha,mode=max`

Use `docker/setup-buildx-action` (which provisions the `docker-container` BuildKit driver required by `type=gha`) and set `cache-to: type=gha,mode=max` so intermediate multi-stage layers and cache mounts are exported to GitHub Actions Cache. Add `scope` when building multiple images in one repo so jobs do not overwrite each other's cache:

```diff
--- a/.github/workflows/docker.yml
+++ b/.github/workflows/docker.yml
@@ -1,6 +1,8 @@
       - name: Build and push Docker image
         uses: docker/build-push-action@v5
         with:
           context: .
           push: true
           tags: ghcr.io/acme/api:latest
+          cache-from: type=gha,scope=${{ github.job }}-api
+          cache-to: type=gha,scope=${{ github.job }}-api,mode=max
```

### Step 2: Persist Package Manager Caches with `RUN --mount=type=cache`

Add `# syntax=docker/dockerfile:1` at line 1 of your `Dockerfile` and mount `/root/.npm` (or `/go/pkg/mod`, `/root/.cache/pip`) via `--mount=type=cache` so even when `package-lock.json` changes, unchanged packages are served straight from cache. Also keep an eye on GitHub's 10 GB repository cache limit—if concurrent branches churn `mode=max` layers heavily, older cache entries are evicted automatically unless scoped cleanly per branch or workflow.

```dockerfile
# syntax=docker/dockerfile:1
FROM node:20-alpine AS builder
WORKDIR /app

COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm \
    npm ci

COPY . .
RUN npm run build

FROM node:20-alpine-slim
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
CMD ["node", "dist/index.js"]
```

### Verification Commands

Inspect BuildKit layer timing (`CACHED`) and verify GitHub Actions cache entries via `gh` CLI:

```bash
docker buildx build --progress=plain --cache-from=type=gha,scope=build-api .
docker buildx du --verbose
gh cache list --limit 10
```

## 4. When NOT to Use `type=gha,mode=max` (Failure Conditions & Trade-offs)

- **10 GB included cache thrashing**: `mode=max` exports every intermediate build stage and cache mount. In monorepos with many concurrent feature branches, exceeding the 10 GB included repository cache triggers LRU eviction (unless pay-as-you-go extra cache storage is configured)—add `scope=` or switch heavy multi-service repos to a registry cache (`type=registry,mode=max`).
- **Large ephemeral artifacts in cache mounts**: Avoid caching build outputs that change on every commit inside `RUN --mount=type=cache` without strict cleanup; cache mounts are intended for immutable package tarballs (`/root/.npm`, `/go/pkg/mod`, `/root/.cache/pip`).
- **Cross-architecture builds without scoping**: Mixing `linux/amd64` and `linux/arm64` jobs under the same `scope` causes cache misses and overwrites.

*(Note: Configuration flags reflect Docker Buildx `type=gha` and GitHub Actions Cache official documentation.)*

## 5. Summary

1. Multi-stage `Dockerfile` builds lose their `builder` stage cache unless `cache-to: type=gha,mode=max` is explicitly set.
2. Pair `mode=max` with `scope=` per image and `RUN --mount=type=cache` (with `# syntax=docker/dockerfile:1`) so dependency updates reuse cached package archives instead of re-downloading everything.
3. Never archive `/var/lib/docker` manually via `actions/cache`; rely on BuildKit's native `type=gha` backend.

---

## Related Troubleshooting Guides

- [Fixing Docker /dev/shm Exhaustion: Python PyTorch DataLoader Bus Error (SIGBUS)](https://dev.ideaspot360.com/cloud%20&%20devops/2026/11/11/docker-dev-shm-exhaustion-pytorch-dataloader-sigbus.html)
- [Fixing Elasticsearch CircuitBreakingException: Data Too Large & Fielddata Cache OOM](https://dev.ideaspot360.com/database%20&%20storage/2026/11/13/elasticsearch-circuitbreakingexception-fielddata-cache-oom.html)
- [Resolving Docker & Kubernetes Exit Code 137 (OOMKilled): Root Cause & JVM Memory Tuning](https://dev.ideaspot360.com/cloud%20&%20devops/2026/11/03/resolving-docker-exit-code-137-oomkilled.html)
