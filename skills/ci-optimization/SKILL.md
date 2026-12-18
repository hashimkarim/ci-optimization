---
name: ci-optimization
description: Audit, speed up, cut the cost of, and harden GitHub Actions workflows and runners. Use for slow or queued CI, high billed minutes, artifact storage quota errors ("Artifact storage quota has been hit"), cache misses, slow Docker or BuildKit builds, test sharding, matrix or path filtering, concurrency, choosing or migrating runners (GitHub-hosted, self-hosted, ARC, ARM, Blacksmith and similar managed runners), and self-hosted runner or workflow security (ephemeral runners, Docker-in-Docker, fork PRs, pull_request_target, SHA pinning). Not for other CI platforms (GitLab CI, Jenkins, CircleCI) or for debugging failing application tests.
---

# CI optimization

Make CI faster and cheaper without making it less safe.

- Measure before you change anything.
- Cite a dated source for every price or limit, and re-check it before acting.
- Before you recommend a change in an area, open the reference for that area.

| Reference | Read when |
|---|---|
| `references/measurement.md` | Always, in step 1. It has the read-only `gh` commands and a symptom→cause table. |
| `references/artifacts.md` | You see artifact uploads, a storage quota error, retention settings, debug symbols, or Packages usage |
| `references/billing-traps.md` | Costs are unexpected, usage is blocked, or the account plan or owner type matters |
| `references/caching.md` | You touch dependency or toolchain caches (npm, pnpm, Cargo, sccache, Gradle, Go, Python) |
| `references/docker-builds.md` | The workflow builds Docker images or multi-arch images |
| `references/affected-only.md` | You add path filters, a gate job, Turborepo or Nx affected, or touch required checks |
| `references/concurrency.md` | You add cancellation, timeouts, or deploy serialization |
| `references/matrix-trimming.md` | A matrix runs more than about 4 jobs, or includes macOS or Windows |
| `references/test-sharding.md` | Tests dominate the critical path, or you consider parallel steps |
| `references/logs-and-cache-limits.md` | You need an exact limit (cache, job time, matrix, reruns) |
| `references/self-hosted-hardening.md` | Any self-hosted runner is involved |
| `references/runner-sizing-and-cost.md` | You compare cost per job or runner sizes |
| `references/spot-and-ephemeral-vms.md` | You consider spot, deferred, or VM-per-job runners |
| `references/arm-runners.md` | You consider arm64 runners or arm64 artifacts |
| `references/runners-comparison.md` | You choose or migrate runner providers; also contains the pilot protocol |

## Facts that change the advice

These were checked on 2026-12-17. Sources and details are in the
references, so re-verify before relying on them.

- **Artifact storage is shared with non-container Packages.** It is billed on GB-hours accrued over the billing cycle. Included storage is Free 500 MB, Pro 1 GB, Team 2 GB. Public repos are free. GHCR container images are "currently free". Deleting artifacts doesn't undo accrued usage, and the docs don't say which figure the quota block checks.
- **Every job is rounded up to a whole minute.** Included compute is a dollar pool: Free $12, Pro and Team $18. Copilot code review and cloud sandboxes also draw on that pool. macOS costs about 10× Linux.
- **Account type limits your options.** Larger runners need a Team or Enterprise organization. Blacksmith, Depot and WarpBuild don't support personal accounts.
- **Third-party runners count as self-hosted.** npm trusted publishing doesn't work on them, and a postponed $0.002/min self-hosted fee may return.
- **The GitHub cache limit is 10 GB per repo by default**, with LRU eviction and entries removed after 7 days unused. PR caches are visible only to that PR. The `setup-*` built-in caches have no `save-if` input.
- **A workflow skipped by `paths:` leaves its required checks pending.** A job skipped by `if:` passes.
- **Environment reviewers can't gate private repos on Pro.** Required reviewers work only in public repos on Free, Pro and Team.
- **`pull_request_target` is blocked by default in public repos since 2026-12-02**, unless an Actions event policy allows it. Private repos aren't affected, so still audit it there, and check whether a public repo's policy re-allows it.
- **Privileged DinD or a mounted `docker.sock` gives every job root on the host.** A restarted container is not a fresh one.

## Procedure

**An audit is read-only.** Ask "audit", "review" or "why is CI slow?"
and you get steps 1–3 and a report. Go on to steps 4–5 only after
implementation has been requested.

### 1. Inventory

- **Scope.** For a whole account or organization, list every repo and its workflows first (`measurement.md` §0). Fetch YAML from the branch the workflow actually runs on, and pass `-R` to every `gh run` command.
- **Repo context.** Record owner type, visibility, plan if known (`null` without the `user` scope means unknown), default retention, required checks, rulesets and merge queue. Commands are in `measurement.md`.
- **Each workflow.** For every workflow, record:
  - triggers
  - each job's `runs-on`
  - `permissions`
  - `concurrency`
  - `timeout-minutes`
  - matrix size
  - caches, and who writes them
  - each `upload-artifact` (path, size, `retention-days`)
  - third-party actions, and whether they are pinned
- **Baseline numbers.** Collect median and P95 for queue time and run time, live artifact bytes by name, cache usage, and billed usage if you have access. Leave jobs that never got a runner (empty `runner_name`) out of run time and cost. Label anything without data as an estimate.
- **Blocking annotations.** Scan the annotations of failed and cancelled jobs for quota, spending-limit and disk-full messages (`measurement.md` §2). These blocks don't show in the run list.
- **Self-hosted runners.** List the runners registered to every repo, including public ones. Record:
  - status (online or offline) and last job
  - persistent or ephemeral: the same `runner_id` across many jobs means persistent
  - isolation: container or VM
  - whether jobs can reach the host Docker daemon
  - where runner data lives
  - which repos use the runners, and whether any is public

### 2. Triage

Check every category below before ranking anything. Rank in this order.

1. **Blockers.** Storage quota hit, compute pool or budget used up (jobs "not started"), runners offline (jobs queued about 24 h then cancelled), disks full or failing, bot-opened PRs whose runs wait in `action_required`.
2. **Security.**
   - Self-hosted runners serving public repos, or untrusted triggers (fork `pull_request`, `issue_comment`, `discussion`) routed to them.
   - `pull_request_target` or `workflow_run` workflows that check out or execute PR code or artifacts, or write shared caches.
   - Attacker-controlled values interpolated into `run:`. This includes `github.head_ref`, PR titles and bodies, and `github.event.*`.
   - Secrets or deploys on persistent self-hosted runners.
   - Credentials in cached paths.
   - Missing `persist-credentials: false` on self-hosted jobs.
   - Write-all `GITHUB_TOKEN`.
   - Unpinned third-party actions.
3. **Low-risk quick wins.** Check the caveat on each before proposing it.
   - Cancel superseded PR runs.
   - Set `timeout-minutes`. Use about 3× the P95, not something tight.
   - Lower `retention-days` to match how long anyone actually looks.
   - Skip debug symbols and source packages in CI uploads.
   - Keep long-lived binaries in Releases.
   - Use `ubuntu-slim` for tiny jobs, or merge jobs that take under a minute.
   - Stop caching `node_modules` alongside `npm ci`.
4. **Skip work.**
   - Job-level path filters plus one `if: always()` gate job. Do this only after inventorying required checks.
   - Turborepo or Nx affected.
   - A smaller matrix on PRs.
5. **Speed up what remains.**
   - Caches per ecosystem, written from the default branch.
   - Docker layer cache with a distinct `scope` per image.
   - Native ARM instead of QEMU.
   - Parallel steps before sharding.
   - Sharding when test time is much larger than setup time.
6. **Change runners last.** Use this order:
   - Public repos: standard GitHub-hosted (free). Never self-hosted.
   - Deploy, secret, or npm-OIDC jobs: GitHub-hosted.
   - Within the included pool and fast enough: stay on GitHub-hosted.
   - Special hardware or private network: isolated VM-per-job self-hosted.
   - Still bottlenecked: filter providers by confirmed account eligibility and fixed cost, then pilot. The protocol is in `runners-comparison.md`.

### 3. Report

Produce: Baseline → Ranked findings → Proposed changes → Unknowns.

| # | Finding (file:line) | Change | Est. saving (show the math) | Risk / blast radius | Effort | Source |
|---|---|---|---|---|---|---|

Label vendor speed numbers as vendor claims. List anything you couldn't
measure under Unknowns.

### 4. Implement (only when asked)

- **Scope.** One concern per commit or PR, so that reverting one change undoes it.
- **Pinning.**
  - **Never guess a commit SHA.** Resolve the tag with `gh api repos/{o}/{r}/git/ref/tags/{tag}`. If it is an annotated tag, dereference `.object.url` to get the commit. Confirm the SHA belongs to the action's own repo and not a fork.
  - Alternatively, a lockfile (`.github/workflows/actions.lock`) generated by the `gh actions-lock` **extension**. It isn't built into `gh`: check `gh extension list`, and ask before installing it (`gh extension install github/gh-actions-lock`). It doesn't cover reusable workflows, and Pro-plan availability is unconfirmed (`affected-only.md`).
  - Check each action's README for its current major version. On GitHub Enterprise Server, confirm the action supports GHES.
- **Concurrency.**
  - PR group: `${{ github.workflow }}-${{ github.event.pull_request.number || github.run_id }}` with `cancel-in-progress: true`.
  - Deploys: never cancel. Use `queue: max` (order not guaranteed) or default serialization.
- **Required checks.** Keep existing required checks until the new gate is proven. Add `merge_group` if a merge queue is used.
- **Ask first.** Get confirmation before any of these:
  - pushing
  - dispatching workflows or opening PRs that trigger paid runs or deploys
  - deleting artifacts or caches
  - changing repo, billing or budget settings
  - signing up for vendors
  - touching runner hosts

### 5. Verify

- Run `actionlint` and `zizmor` if `command -v` finds them. If either is missing, say it was skipped.
- After approval, trigger one run. Check that:
  - it is green
  - the cache restore step shows a hit
  - skipped jobs leave the gate green
  - a failing job turns the gate red
  - no required check is stuck pending
- Re-measure on the same commit and cache state, and report warm and cold runs separately:

| Metric | Before | After | Command |
|---|---|---|---|

## Red flags

- Promising that deleting artifacts clears a quota block right away.
- Putting `on: paths:` on a workflow that provides a required check.
- Keying PR concurrency on `head_ref` (fork PRs with the same branch name collide).
- `cancel-in-progress: true` on a publish or deploy workflow, including one grouped by `github.ref` (a new push to `main` kills a half-finished push or deploy). Cancelling superseded *check* runs on `main` is fine in a repo that pushes straight to `main`.
- Inventing `save-if` on `setup-node`, `setup-python` or `setup-go`.
- Replacing a required inter-job artifact with a best-effort cache.
- Calling a `restart: always` runner container "ephemeral".
- Saying "secure" about a container-per-job runner that has a privileged DinD sidecar.
- Migrating runners to fix an artifact storage problem; that move doesn't touch storage.
- Prices, limits or SHAs from memory.
