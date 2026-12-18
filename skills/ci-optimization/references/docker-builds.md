# Docker build speed

Snippets follow Docker's docs. None were run while writing this page.

## Order of impact

1. **Make the Dockerfile cacheable.** Put stable, expensive steps
   (installing dependencies) before `COPY . .`, keep the build context
   small with `.dockerignore`, and use multi-stage builds.
   — https://docs.docker.com/build/cache/optimize/
2. **Keep layer cache between CI runs** with a BuildKit cache backend or a
   persistent builder.
3. **Keep package-manager caches** with `RUN --mount=type=cache`. On
   ephemeral runners this also needs extra plumbing (see below).
4. **Build each architecture natively**, not under QEMU.

## Cache backends

| Backend | Where it lives | Notes |
|---|---|---|
| `type=gha` | GitHub Actions cache, so it shares the repo's 10 GB, 7-day, LRU limits | `scope` defaults to `buildkit`, so **give each image or platform its own scope** or builds overwrite each other's cache. Requires cache service v2 (Buildx ≥ 0.21) since 2025-04-15. Docker labels the backend "beta". — https://docs.docker.com/build/cache/backends/gha/ , https://docs.docker.com/build/ci/github-actions/cache/ |
| `type=registry` | A tag in a container registry, e.g. `ref=ghcr.io/me/app:buildcache` | Not limited by the Actions cache. GHCR container storage "is currently free", with one month's notice before any change, so it doesn't count against the artifacts pool today. Prune old cache tags. — https://docs.docker.com/build/ci/github-actions/cache/ , https://docs.github.com/en/billing/concepts/product-billing/github-packages |
| `type=local` + `actions/cache` | A directory you cache yourself | It grows on every run. `reset=true` (Buildx ≥ 0.35) deletes old blobs. — https://docs.docker.com/build/ci/github-actions/cache/ |
| `type=inline` | Inside the image itself | `mode=min` only. — https://docs.docker.com/build/cache/backends/ |
| `type=s3` / `azblob` | Object storage | Docker labels both "experimental". — https://docs.docker.com/build/cache/backends/ |
| Persistent builder (local Docker daemon on a self-hosted runner, Depot, Blacksmith sticky disks, Namespace remote builders) | The builder's disk | No export or import step, so it is usually fastest. Vendor numbers are vendor claims. — https://depot.dev/docs/container-builds/overview , https://docs.blacksmith.sh/blacksmith-caching/docker-builds |

- `mode=min` (the default) caches only the layers that end up in the final image. `mode=max` also caches the intermediate stages of a multi-stage build. That gives more hits but a bigger, slower export. — https://docs.docker.com/build/cache/backends/
- The default `docker` driver supports `gha` only with the containerd image store. `docker/setup-buildx-action` creates a `docker-container` builder that supports every backend. — https://docs.docker.com/build/cache/backends/

```yaml
- uses: docker/setup-buildx-action@v4
- uses: docker/build-push-action@v7
  with:
    push: ${{ github.event_name != 'pull_request' }}
    tags: ghcr.io/OWNER/app:${{ github.sha }}
    cache-from: type=gha,scope=app-amd64
    cache-to: type=gha,scope=app-amd64,mode=max
```

## Cache mounts

- `RUN --mount=type=cache,target=/root/.npm npm ci` keeps the package-manager cache across builds **on the same builder**. — https://docs.docker.com/build/cache/optimize/
- "BuildKit doesn't preserve cache mounts in the GitHub Actions cache by default." To keep them on ephemeral runners, use `reproducible-containers/buildkit-cache-dance@v3`. — https://docs.docker.com/build/ci/github-actions/cache/ , https://github.com/reproducible-containers/buildkit-cache-dance
- On a persistent self-hosted builder, cache mounts persist without help. A malicious job can poison them for later jobs too. See [self-hosted-hardening.md](self-hosted-hardening.md).

```dockerfile
FROM node:24 AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci
FROM deps AS build
COPY . .
RUN npm run build
```

Ecosystem patterns: use `pnpm fetch` with `pnpm install --offline` for pnpm
(https://pnpm.io/cli/fetch), and `cargo-chef` for Rust
(https://corrode.dev/blog/tips-for-faster-ci-builds/).

## Multi-architecture builds

- "Emulation with QEMU can be much slower than native builds", especially for compiling and compressing. The alternatives are native nodes, or cross-compiling with `BUILDPLATFORM`/`TARGETPLATFORM`. Docker gives no multiplier, so treat any "N× slower" figure as anecdotal unless you benchmark it yourself. — https://docs.docker.com/build/building/multi-platform/
- Docker's reusable workflow `docker/github-builder` fans the build out to one runner per platform, and by default it picks GitHub's native Arm runners. — https://docs.docker.com/build/ci/github-actions/multi-platform/
- GitHub's arm64 standard runners have worked in private repos since 2026-01-29, with 2 vCPU. See [arm-runners.md](arm-runners.md).

## Docker-in-Docker on self-hosted runners

A DinD sidecar needs `--privileged`. A mounted `docker.sock` gives every job
root on the host. Before you rely on either, read
[self-hosted-hardening.md](self-hosted-hardening.md).

## Lock-in note

`depot/build-push-action` and `useblacksmith/build-push-action` replace
`docker/build-push-action` in place. To leave either vendor, swap back to
`docker/build-push-action` and add a `cache-from`/`cache-to` pair.
— https://depot.dev/docs/container-builds/overview , https://docs.blacksmith.sh/blacksmith-caching/docker-builds
