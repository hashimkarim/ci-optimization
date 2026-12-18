# Only run what changed

Skipping work is cheaper than making it faster. There are three levels:
workflow path filters, job-level change detection, and graph-aware
monorepo tools.

## 1. Workflow-level `paths` / `paths-ignore`

- "When all the path names match patterns in `paths-ignore`, the workflow will not run." — https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax
- Edge cases: a push with more than 1,000 commits always runs. If the diff has more than 3,000 files, only the first 3,000 are checked. (The 3,000 figure comes from a single fetch.) — https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax
- Skip keywords such as `[skip ci]`, `[no ci]` and the `skip-checks: true` trailer work for `push` and `pull_request`. — https://docs.github.com/en/actions/how-tos/manage-workflow-runs/skip-workflow-runs

### The required-check trap

If a workflow is skipped by a path, branch or commit-message filter, its
checks "stay in a "Pending" state and block merging". If only a job is
skipped by `if:`, it "reports "Success"". GitHub's advice is "Avoid
requiring workflows that can be skipped."
— https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/collaborating-on-repositories-with-code-quality-features/troubleshooting-required-status-checks

So **never put `on.paths` on a workflow that holds a required check.**
Filter at the job level instead, and require a single gate job.

## 2. Job-level change detection plus a gate job

- `dorny/paths-filter@v4` reads PR changes through the REST API, which needs `pull-requests: read` but no checkout. For pushes it diffs with git. — https://github.com/dorny/paths-filter
- `re-actors/alls-green` is a gate job with `if: always()` that fails if any needed job failed and lets you declare which jobs may be skipped. "it is a must to have the job always run". — https://github.com/re-actors/alls-green
- `if: always()` matters because a job skipped after an upstream failure "may not block merging". Without it, a plain aggregator job can let a red PR through. — https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/troubleshooting-required-status-checks

```yaml
# Not run here; follows the dorny/paths-filter and alls-green READMEs. Pin third-party actions (see below).
jobs:
  changes:
    runs-on: ubuntu-latest
    permissions: { pull-requests: read }
    outputs:
      backend: ${{ steps.f.outputs.backend }}
      web: ${{ steps.f.outputs.web }}
    steps:
      - uses: dorny/paths-filter@v4
        id: f
        with:
          filters: |
            backend: ['backend/**', 'Cargo.lock']
            web: ['web/**', 'pnpm-lock.yaml']
  backend:
    needs: changes
    if: needs.changes.outputs.backend == 'true'
    runs-on: ubuntu-latest
    steps: [ { run: echo build backend } ]
  web:
    needs: changes
    if: needs.changes.outputs.web == 'true'
    runs-on: ubuntu-latest
    steps: [ { run: echo build web } ]
  ci-ok:                       # the ONLY required status check
    if: always()
    needs: [changes, backend, web]
    runs-on: ubuntu-latest
    steps:
      - uses: re-actors/alls-green@release/v1
        with:
          allowed-skips: backend, web
          jobs: ${{ toJSON(needs) }}
```

### Before switching: protect required checks

1. **Inventory what is required.** Check classic branch protection
   (`gh api repos/{owner}/{repo}/branches/{branch}/protection/required_status_checks`)
   and rulesets (`gh api repos/{owner}/{repo}/rulesets`). Find out whether
   a merge queue is in use. If it is, the workflow also needs the
   `merge_group` trigger.
   — https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/collaborating-on-repositories-with-code-quality-features/troubleshooting-required-status-checks
2. **Keep the old required checks until the gate is proven.** Add `ci-ok`,
   make it required, and only then remove the old required names. Changing
   which checks are required is a settings change, so the repo owner makes
   it.
3. **Test the negative paths, not just the happy one.** Test a relevant
   change (jobs run), an irrelevant change (jobs skipped, gate green), a
   failing job (gate red), and a failing `changes` job (gate red, not
   skipped).

A small change-detection job like this suits `ubuntu-slim`: 1 vCPU, jobs
capped at 15 minutes, aimed at "labeling, lint, and API-call jobs".
— https://blog.github.com/changelog/2026-01-22-1-vcpu-linux-runner-now-generally-available-in-github-actions/

### Supply-chain caveat: pin your change-detection actions

`tj-actions/changed-files` was compromised on 14–15 March 2025
(CVE-2025-30066). Its tags were moved to a commit that dumped runner
memory secrets into the logs, and more than 23,000 repos used it.
— https://github.com/advisories/GHSA-mrrh-fwg8-r2c3

GitHub's guidance is to pin actions to a full commit SHA. It now also
offers workflow lockfiles (`.github/workflows/actions.lock`, made with
`gh actions-lock`, GA since 2026-10-28), which it calls "the strongest
protection available, and supersedes SHA pinning".
— https://docs.github.com/en/actions/reference/security/secure-use , https://blog.github.com/changelog/2026-10-28-github-actions-workflow-lockfiles-are-generally-available/

`gh actions-lock` is a GitHub CLI **extension**, not a built-in
command (`gh extension install github/gh-actions-lock`; it isn't in the
`gh` manual). Installing it is a change to the user's machine, so ask
first. It doesn't pin reusable workflows (`jobs.<id>.uses`); pin those by
full SHA. `gh actions-lock --verify` checks a lockfile in CI. The GA
announcement lists Enterprise Cloud, Team and Free plans and doesn't
mention Pro, so confirm availability on a Pro account before relying on
it. — https://docs.github.com/en/actions/concepts/security/workflow-dependency-lockfiles , https://github.com/github/gh-actions-lock

## 3. Monorepo graph tools

### Turborepo

- `turbo run build test --affected` is equivalent to `--filter=...[main...HEAD]`. — https://turborepo.dev/docs/reference/run
- If the checkout is too shallow, "all packages will be considered changed". Use `fetch-depth: 0` with `filter: blob:none`. — https://turborepo.dev/docs/crafting-your-repository/constructing-ci
- The remote cache (`TURBO_TOKEN`/`TURBO_TEAM`) is free on all Vercel plans, or you can self-host it with an implementation of the Remote Cache API such as `ducktors/turborepo-remote-cache`. Sign cache artifacts with `remoteCache.signature`. — https://turborepo.dev/docs/core-concepts/remote-caching

```yaml
- uses: actions/checkout@v7
  with: { fetch-depth: 0, filter: blob:none }
- run: npx turbo run build test --affected
```

### Nx

- `nx affected -t lint test build`. `nrwl/nx-set-shas@v5` finds the last *successful* run on main to use as the base. — https://nx.dev/docs/features/ci-features/affected , https://github.com/nrwl/nx-set-shas
- **Caveat:** Nx's self-hosted remote cache packages (S3, GCS, Azure, shared-fs) were deprecated on 2026-05-21 because of CVE-2025-36852 ("CREEP"), a cache-poisoning flaw in their design. — https://nx.dev/docs/reference/deprecated/self-hosted-cache-packages

### Vendor option: Blacksmith Selective Execution

- `useblacksmith/select@v1` hashes the files that match `paths`. If the same job already passed on identical hashes, it skips the remaining steps and reports green. On non-Blacksmith runners the job just runs normally. `mode: plan` can skip a job before a runner starts. It is in beta and free. — https://docs.blacksmith.sh/blacksmith-selective-execution/jobs
- Test-selection plugins for Vitest, Jest and Mocha run only the tests whose dependencies touch changed files. Network dependencies have to be declared by hand. — https://docs.blacksmith.sh/blacksmith-selective-execution/tests , https://docs.blacksmith.sh/blacksmith-selective-execution/jest

### Remote caches and trust

Any shared build cache that PR jobs can write to is a poisoning vector.
Let only trusted `main` builds write, and let PRs read. This is the same
rule as for GitHub's own cache (see [caching.md](caching.md)) and the
reason Nx gives for its deprecation above.
