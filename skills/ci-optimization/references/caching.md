# Dependency and toolchain caching

Caching gives the biggest speed-up for the least effort on most pipelines.
It is also where most of the subtle waste hides: caches that thrash,
caches nobody restores, and caches that save work which then gets thrown
away (`node_modules` with `npm ci`).

Snippets on this page follow the cited docs and README files. None of
them were run while writing it.

## How the GitHub Actions cache behaves

- **Size and price.** The default limit is 10 GB per repo. Since 2025-11-20 admins can raise it as high as 10,000 GB per repo, billed at $0.07 per GB-month above 10 GB. When a budget is hit, the extra cache becomes **read-only until the next billing cycle**. This cache is billed separately from artifacts and Packages. — https://blog.github.com/changelog/2025-11-20-github-actions-cache-size-can-now-exceed-10-gb-per-repository/ , https://docs.github.com/en/billing/concepts/product-billing/github-actions
- **Eviction.** Entries not used for 7 days are removed. At the size limit, entries go in least-recently-used order. Saving a new entry while the repo is over the limit evicts others, which can cause **cache thrashing**. Retention can be raised to 90 days on public repos or 365 on private ones. — https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching , https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository
- **Scope.** A run can restore caches from its own branch or the default branch. Caches saved by a PR run are scoped to `refs/pull/N/merge`, so no other PR can use them, and neither can the base branch. **Write caches from `main`, and let PRs read them.** — https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching
- **Rate limits.** Each repo gets 200 uploads/min and 1,500 downloads/min. Big matrices and sccache can hit these. — https://docs.github.com/en/actions/reference/limits
- **Version stamp.** The `path` and the compressor are part of a cache's version, so changing either gives a miss even when the key matches. — https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching
- **Built-in caching.** The `setup-*` actions can cache npm, Yarn, pnpm, pip, Gradle, Maven, Go and NuGet. — https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching
- **Action versions.** The current `actions/cache` major is v6. v5 needs runner 2.327.1 or newer. v1 and v2 stopped working when the cache service v2 rollout began (2025-02-01). — https://github.com/actions/cache

```yaml
# Restore everywhere, save only from main (split restore/save sub-actions)
- uses: actions/cache/restore@v6
  id: cache
  with:
    path: ~/.cache/tool
    key: tool-${{ runner.os }}-${{ hashFiles('**/lockfile') }}
    restore-keys: tool-${{ runner.os }}-
# ... build ...
- if: github.ref == 'refs/heads/main' && steps.cache.outputs.cache-hit != 'true'
  uses: actions/cache/save@v6
  with:
    path: ~/.cache/tool
    key: tool-${{ runner.os }}-${{ hashFiles('**/lockfile') }}
```

### Which tools can skip saving on PRs

Only some tools let you write the cache from `main` alone:

| Tool | How |
|---|---|
| `actions/cache` | Split `actions/cache/restore` and `actions/cache/save`, with `if:` on the save step |
| `Swatinem/rust-cache` | `save-if:` |
| sccache | `SCCACHE_GHA_RW_MODE=READ_ONLY` on PRs |
| `gradle/actions/setup-gradle` | Read-only off the default branch by default |
| Docker `type=gha` | Omit `cache-to` on PRs |

The built-in caches in `setup-node`, `setup-python` and `setup-go` have **no
`save-if` input**. Each action.yml declares a post step with `post-if:
success()`. If PR writes cause eviction pressure, switch to the split
restore/save actions. Otherwise PR-scoped caches are harmless, and they
speed up reruns.
— https://github.com/actions/setup-node/blob/main/action.yml ,
https://github.com/actions/setup-python/blob/main/action.yml ,
https://github.com/actions/setup-go/blob/main/action.yml ,
https://github.com/actions/cache

**Never put credentials in a cached path** (for example `~/.docker`,
`~/.npmrc` with a token, or `.git/config`). Caches can be restored by
other workflows on the same branch scope.
— https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching

## pnpm

- pnpm's CI page now uses the `pnpm/setup` action, pinned there at v3.1.2. It installs Node itself (`runtime:`), caches the pnpm store (`cache: true`) and runs `pnpm install` unless you set `install: false`. — https://pnpm.io/continuous-integration
- `pnpm/action-setup` is at v6. Its `cache: true` caches the store under a key built from the lockfile, and its post step prunes the store. — https://github.com/pnpm/action-setup
- `--frozen-lockfile` is already the default on CI when a lockfile exists. — https://pnpm.io/cli/install
- In Docker builds, `pnpm fetch` needs only `pnpm-lock.yaml`. The dependency layer is then rebuilt only when the lockfile changes. — https://pnpm.io/cli/fetch

```yaml
- uses: actions/checkout@v7
- uses: pnpm/setup@fa36a5ef7dcdefc3a7cb25655c122e00cf6e636e # v3.1.2 (SHA as shown on pnpm.io)
  with:
    runtime: node@24
    cache: true
```

Or keep `setup-node`:

```yaml
- uses: pnpm/action-setup@v6
- uses: actions/setup-node@v7
  with: { node-version: 24, cache: pnpm }
- run: pnpm install
```

## npm

- `setup-node` is at v7. Its `cache:` input caches the **global package cache**: "The action does not cache `node_modules`". In v7, npm caching switches on automatically when `package.json` declares `packageManager`. — https://github.com/actions/setup-node
- `npm ci` deletes `node_modules` before installing, so restoring a `node_modules` cache and then running `npm ci` wastes the restore. — https://docs.npmjs.com/cli/v11/commands/npm-ci
- The actions/cache examples say: "It is not recommended to cache `node_modules`, as it can break across Node versions and won't work with `npm ci`." — https://github.com/actions/cache/blob/main/examples.md

```yaml
- uses: actions/setup-node@v7
  with: { node-version: 24, cache: npm }
- run: npm ci
```

## Rust: rust-cache, sccache and build settings

| Technique | Saves | Costs and caveats |
|---|---|---|
| `Swatinem/rust-cache@v2` | Rebuilding dependencies. Corrode calls it the "most important recommendation". — https://corrode.dev/blog/tips-for-faster-ci-builds/ | Caches `~/.cargo` and the dependency artifacts in `./target`, not your workspace crates. Each matrix job gets its own key, so large matrices fill the 10 GB limit. Use `shared-key` and `save-if`. — https://github.com/Swatinem/rust-cache |
| `save-if: ${{ github.ref == 'refs/heads/main' }}` | Cache churn from PRs | PRs still read main's cache. — https://github.com/Swatinem/rust-cache |
| `CARGO_INCREMENTAL=0` | Target size; incremental gives no benefit on fresh CI checkouts | rust-cache already sets it. — https://github.com/Swatinem/rust-cache , https://matklad.github.io/2021/09/04/fast-rust-builds.html |
| `CARGO_PROFILE_DEV_DEBUG=line-tables-only` (or `0`) | 20–40% of dev build time, plus a smaller `target/` and cache | Backtraces show less detail. `line-tables-only` "still gives most of the compile time benefits". — https://nnethercote.github.io/perf-book/build-configuration.html |
| sccache (`mozilla-actions/sccache-action@v0.0.11`, `SCCACHE_GHA_ENABLED`, `RUSTC_WRAPPER=sccache`) | Per-crate compile caching across branches | Can't cache crates that call the linker (bin, dylib, cdylib, proc-macro). Incompatible with incremental builds. Absolute paths must match. Subject to cache rate limits. `SCCACHE_GHA_RW_MODE=READ_ONLY` suits PRs. — https://github.com/mozilla/sccache , https://github.com/mozilla/sccache/blob/main/docs/GHA.md |
| Faster linker | Link time | LLD is the default on x86_64 Linux since Rust 1.90. mold is "often faster than lld" but newer. — https://blog.rust-lang.org/2025/09/18/Rust-1.90.0/ , https://nnethercote.github.io/perf-book/build-configuration.html |
| `cargo-chef` in Dockerfiles | Rebuilding dependencies in image builds | Adds an extra build stage. — https://corrode.dev/blog/tips-for-faster-ci-builds/ |
| `cargo nextest` | Test wall time. Corrode's author saw about 40% faster, not the claimed 3×. | Its output format differs from `cargo test`. — https://corrode.dev/blog/tips-for-faster-ci-builds/ |

```yaml
env:
  CARGO_INCREMENTAL: 0
  CARGO_PROFILE_DEV_DEBUG: line-tables-only
  CARGO_PROFILE_TEST_DEBUG: line-tables-only
steps:
  - uses: actions/checkout@v7
  - uses: Swatinem/rust-cache@v2
    with:
      save-if: ${{ github.ref == 'refs/heads/main' }}
  - run: cargo test --locked
```

Pick **either** rust-cache **or** sccache as the main mechanism for a
given job. Running both stores the same compiled output twice in the
cache.

On long-lived self-hosted runners, set `cache-bin: "false"` so the action
doesn't fight with binaries that persist on the host. — https://github.com/Swatinem/rust-cache

## Gradle

- `gradle/actions/setup-gradle@v6` only saves state from the default branch. Other branches restore it read-only. `cache-cleanup` defaults to `on-success`. — https://github.com/gradle/actions/blob/main/docs/setup-gradle.md
- **Licensing:** the default `cache-provider: enhanced` uses a proprietary library. It is free for public repos and in "Free Preview" for private ones. `cache-provider: basic` is MIT-licensed. — https://github.com/gradle/actions/blob/main/docs/setup-gradle.md
- The configuration cache is saved only when you pass `cache-encryption-key`, and the build must also enable it. The build cache needs `org.gradle.caching=true` or `--build-cache`. — https://github.com/gradle/actions/blob/main/docs/setup-gradle.md
- Remote build cache: "your continuous integration server populates it from clean builds while developers only load from it." — https://docs.gradle.org/current/userguide/build_cache.html

```yaml
- uses: gradle/actions/setup-gradle@v6
  with:
    cache-encryption-key: ${{ secrets.GRADLE_ENCRYPTION_KEY }}
    # cache-provider: basic   # if you want to avoid the proprietary provider
- run: ./gradlew build --build-cache --configuration-cache
```

## Go and Python

- `actions/setup-go@v7` caches Go modules and build outputs by default, keyed on `go.mod` by default (`cache-dependency-path` for others). — https://github.com/actions/setup-go
- `actions/setup-python` supports `cache: pip|pipenv|poetry` and has caching off by default. — https://github.com/actions/setup-python

## Docker layer cache

See [docker-builds.md](docker-builds.md).

## On hosted alternatives and self-hosted runners

- Most third-party runners redirect `actions/cache` to their own storage that sits next to the runner, with a larger or unlimited size. Examples: Blacksmith's colocated cache, Namespace cache volumes, WarpBuild's transparent cache and RunsOn's S3 "magic cache". See [runners-comparison.md](runners-comparison.md). Their speed claims are vendor claims.
- On a **persistent** self-hosted runner, a warm local disk acts as a free cache: `~/.cargo`, the pnpm store and Docker layers all survive between jobs. That is real speed. It is also the same persistence that [self-hosted-hardening.md](self-hosted-hardening.md) warns about. Anything a job can write, a later job will read.
