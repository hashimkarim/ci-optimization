# ARM runners

ARM runners are usually cheaper per minute. They are also the fast way to
build arm64 artifacts: emulating ARM on x64 with QEMU "can be much slower
than native builds".
— https://docs.docker.com/build/building/multi-platform/

## Availability and price (checked 2026-12-17)

| Provider | arm64 2 vCPU price/min | vs x64 | Notes | Source |
|---|---|---|---|---|
| GitHub standard | $0.005 | ~17% cheaper than $0.006 | Private repos have been supported since **2026-01-29**, with 2 vCPU. Public repos get 4 vCPU, free. Labels: `ubuntu-24.04-arm`, `ubuntu-22.04-arm`, `windows-11-arm`. Usage counts toward the plan's included compute. | https://blog.github.com/changelog/2026-01-29-arm64-standard-runners-are-now-available-in-private-repositories/ , https://docs.github.com/en/billing/reference/actions-runner-pricing |
| GitHub larger arm64 | 4c $0.008 … 64c $0.098 | ~33–40% cheaper | Team and Enterprise orgs only. | https://docs.github.com/en/billing/reference/actions-runner-pricing |
| Blacksmith | $0.0025 | 37.5% cheaper than its $0.004 | Less RAM: 6 GB per 2 vCPU, vs 8 GB on x64. No nested virtualization. Label suffix `-arm`. | https://docs.blacksmith.sh/blacksmith-runners/overview |
| Ubicloud | $0.00125 | same as standard x64 | Ampere Altra, one physical core per vCPU. | https://www.ubicloud.com/docs/about/pricing |
| WarpBuild | $0.003 | 25% cheaper | — | https://www.warpbuild.com/pricing |
| Depot | $0.006 | same | Graviton4. | https://depot.dev/docs/github-actions/runner-types |
| RunsOn | ~$0.0010 (m8g.large spot avg) | about equal | Your AWS account. | https://runs-on.com/pricing/ |

## Use ARM for

- **Native arm64 artifacts.** Docker images, RPMs and binaries. Run one job per architecture and merge the manifests, which is what Docker's reusable `github-builder` workflow does by default. — https://docs.docker.com/build/ci/github-actions/multi-platform/
- **Architecture-neutral work** (lint, JS/TS tests, docs builds) when your toolchain supports arm64. The per-minute saving applies with no code changes.

## Caveats

- Check every tool your workflow downloads for an arm64 build, especially third-party actions that ship binaries.
- Smaller RAM per vCPU on some providers (Blacksmith 6 GB vs 8 GB) can cause out-of-memory failures in heavy builds. — https://docs.blacksmith.sh/blacksmith-runners/overview
- In GitHub private repos, arm64 standard runners have 2 vCPU, versus 4 in public repos. — https://blog.github.com/changelog/2026-01-29-arm64-standard-runners-are-now-available-in-private-repositories/
- GitHub's standard Windows arm64 runner costs the same as x64 ($0.010/min), so it saves nothing there. — https://docs.github.com/en/billing/reference/actions-runner-pricing
- Caches are architecture-specific. Include `runner.arch` in cache keys, or give Docker cache scopes an architecture suffix (`scope=app-arm64`); the gha backend overwrites a shared scope. — https://docs.docker.com/build/cache/backends/gha/
- The ARM speed figure in Blacksmith's multi-arch guide is a vendor claim with an unspecified workload: 12 minutes native vs 1h42m under QEMU ("8.5× faster"). — https://www.blacksmith.sh/blog/building-multi-platform-docker-images-for-arm64-in-github-actions

```yaml
# Native per-arch build (not run here)
strategy:
  matrix:
    include:
      - { arch: amd64, runner: ubuntu-24.04 }
      - { arch: arm64, runner: ubuntu-24.04-arm }
runs-on: ${{ matrix.runner }}
steps:
  - uses: docker/setup-buildx-action@v4
  - uses: docker/build-push-action@v7
    with:
      platforms: linux/${{ matrix.arch }}
      cache-from: type=gha,scope=app-${{ matrix.arch }}
      cache-to: type=gha,scope=app-${{ matrix.arch }},mode=max
```
