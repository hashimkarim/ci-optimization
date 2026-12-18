# Concurrency and cancel-in-progress

When you push twice to a PR, the first run is wasted. A `concurrency` group
with `cancel-in-progress` stops it. This costs nothing to add and saves
minutes in proportion to how often you push again during a run.

## Rules

- With `cancel-in-progress: true`, a new run cancels running jobs in the same group. Even without it, by default "any existing `pending` job or workflow in the same concurrency group will be canceled" in favour of the new one. — https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency
- **New on 2026-05-07: `queue: max`.** This allows up to 100 pending runs in a group instead of 1. Once the queue is full, further runs are cancelled. It can't be combined with `cancel-in-progress: true`, and "ordering is not guaranteed". Use it for deploys that must each run, and don't rely on it for ordering. — https://blog.github.com/changelog/2026-05-07-github-actions-concurrency-groups-now-allow-larger-queues/
- **Key PR groups on the PR number, not the branch name.** GitHub's docs show `github.head_ref || github.run_id`. However, `head_ref` is just the source branch name, so two fork PRs that both come from a branch called `main` or `fix` share a group and cancel each other. `github.event.pull_request.number || github.run_id` is unique per PR. Pushes to `main`, schedules and dispatches fall back to `run_id`, so they are never cancelled. — https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency

```yaml
# CI: cancel superseded PR runs, never cancel main
concurrency:
  group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.run_id }}
  cancel-in-progress: true
```

```yaml
# Deploy: one at a time, never cancel mid-deploy. The default (no queue:) keeps only the
# newest pending run and cancels older pending ones; queue: max keeps up to 100 (order not guaranteed).
concurrency:
  group: production-deploy
  queue: max
```

Snippets follow the docs and were not run.

## Related settings

- **`timeout-minutes`.** Jobs default to 360 minutes, the maximum on hosted runners. A hung job on a paid runner bills up to 6 hours, so set a realistic timeout on every job. — https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax , https://docs.github.com/en/actions/reference/limits
- Self-hosted jobs can run for up to 5 days, and a self-hosted job can wait in the queue for up to 24 hours. — https://docs.github.com/en/actions/reference/limits
- **`fail-fast`** (default `true`) cancels the rest of a matrix when one job fails. — https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax
- Concurrent hosted jobs: Free 20, Pro 40, Team 60. — https://docs.github.com/en/actions/reference/limits
- Reruns are capped at 50 per workflow run, counting both full and partial reruns (since 2026-04-10). — https://blog.github.com/changelog/2026-04-10-actions-workflows-are-limited-to-50-reruns/

## Caveats

- Don't put `cancel-in-progress` on deploy or migration jobs. A deploy cancelled halfway can leave the system half-deployed. Use `queue: max`, or plain serialization with the default `queue: single` behaviour.
- On self-hosted runners, a cancelled job may leave its containers running. GitHub sends the runner a cancel signal, and the job's processes and containers are cleaned up only as far as the runner manages it. This is one more reason to prefer ephemeral runners. See [self-hosted-hardening.md](self-hosted-hardening.md). (This is an inference, not a documented guarantee.)
