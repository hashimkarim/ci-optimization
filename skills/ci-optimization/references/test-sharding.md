# Test splitting and sharding

Sharding cuts **wall-clock time**, not compute. Four shards of 5 minutes
each bill at least 4 × 5 minutes, plus a setup cost and a round-up to a
whole minute for every shard. On GitHub-hosted runners, every job is
"rounded up to the nearest whole minute".
— https://docs.github.com/en/billing/reference/actions-runner-pricing

Shard when the critical path is the bottleneck and per-shard setup is
small compared with test time. If the bottleneck is CPU inside one job,
try in-process parallelism or a bigger runner first.

## Tools

| Runner | Command | Notes |
|---|---|---|
| Jest | `jest --shard=1/3` | Shards are numbered from 1. Use `--maxWorkers=50%` on variable-CPU runners. — https://jestjs.io/docs/cli |
| Vitest | `vitest run --reporter=blob --shard=1/3` then `vitest run --merge-reports` | Shards by *file*. Upload `.vitest/blob` with `include-hidden-files: true`. — https://vitest.dev/guide/improving-performance |
| Playwright | `npx playwright test --shard=1/4` then `npx playwright merge-reports` | Without `fullyParallel: true` it shards per file, so shards can be uneven. — https://playwright.dev/docs/test-sharding |
| pytest | `pytest-split`: `--store-durations` once, then `--splits N --group i` | `least_duration` gives better balance. — https://github.com/jerry-git/pytest-split |
| pytest (in one job) | `pytest -n auto` with pytest-xdist | Doesn't add jobs, so no extra minute rounding. — https://pytest-xdist.readthedocs.io/en/stable/distribution.html |
| Rust | `cargo nextest run --partition slice:i/N` | Build once with `cargo nextest archive`, then run that archive in each shard. `count:` is deprecated. — https://nexte.st/docs/ci-features/partitioning/ , https://nexte.st/docs/ci-features/archiving/ |
| Go | No built-in sharding. Split `go list ./...` across a matrix, or use JUnit timings. | Not verified against a primary doc. `go test` caches passing packages unless you pass `-count=1`. — https://pkg.go.dev/cmd/go |
| Any JUnit producer | `split_tests -junit ...` | Splits by timing. Probably unmaintained (last activity 2020). — https://github.com/leonid-shevtsov/split_tests |

```yaml
# Vitest: 4 shards, then merge. Follows the Vitest docs; not run.
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix: { shard: [1, 2, 3, 4] }
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with: { node-version: 24, cache: npm }
      - run: npm ci
      - run: npx vitest run --reporter=blob --shard=${{ matrix.shard }}/4
      - uses: actions/upload-artifact@v7
        with:
          name: blob-${{ matrix.shard }}
          path: .vitest/blob
          include-hidden-files: true
          retention-days: 1          # shard reports are only for the merge job
  merge:
    needs: test
    if: ${{ !cancelled() }}          # merge reports even when a shard failed
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with: { node-version: 24, cache: npm }
      - run: npm ci
      - uses: actions/download-artifact@v7   # major version not verified; check the README
        with: { pattern: blob-*, path: .vitest/blob, merge-multiple: true }
      - run: npx vitest run --merge-reports
```

Give shard report artifacts `retention-days: 1`. Otherwise they eat into
the shared artifact pool (see [artifacts.md](artifacts.md)).

## Parallel steps instead of shards (new in 2026)

Since 2026-06-25, steps inside one job can run concurrently with
`background: true`, `wait`, `wait-all` and `parallel:`. A job can have at
most 10 background steps. One job means one round-up instead of N, and the
checkout and install run once.
— https://blog.github.com/changelog/2026-06-25-actions-steps-can-now-be-run-in-parallel/

```yaml
# Fragment (not run). A long-lived server never finishes on its own, so
# `wait: server` would hang. Cancel it once the tests are done.
steps:
  - id: server
    run: npm start
    background: true
  - run: npx wait-on http://localhost:3000 && npm test   # readiness check first
  - cancel: server
```

Use `wait`/`wait-all` only for background steps that finish on their own,
such as running lint, typecheck and unit tests side by side.

## Vendor test tooling

Depot offers timing-balanced splitting (`depot/tests-run-action`), but only
on Depot runners. — https://depot.dev/docs/ci/how-to-guides/split-tests
Blacksmith's guides and test analytics are covered in
[runners-comparison.md](runners-comparison.md).
