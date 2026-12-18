# Measuring CI before and after

Get a baseline before changing anything. All commands below are
read-only. Replace `{owner}`, `{repo}` and `$id`. Pick `$id` from a few
representative runs (a typical PR, a push to `main`, a cold-cache run).

These commands were checked against GitHub's docs, and a reviewer
spot-checked them with `gh` 2.97 on 2026-12-17. Results depend on the
token's scopes; see the billing section.

## 0. Whole account or organization

When the audit covers every repo, not one, list the repos first, then
their workflows. Pass `-R {owner}/{repo}` to every `gh run` command.

```bash
# Repos the account owns (use orgs/{org}/repos for an organization)
gh api --paginate 'user/repos?affiliation=owner&per_page=100' --jq '.[] | [.full_name, .private, .default_branch] | @tsv'
# Workflows in each repo, including ones GitHub registers itself (Copilot, Dependabot)
gh api --paginate "repos/{owner}/{repo}/actions/workflows?per_page=100" --jq '.workflows[] | [.path, .state] | @tsv'
# The YAML itself
gh api "repos/{owner}/{repo}/contents/{path}?ref={branch}" --jq '.content' | base64 -d
```

- A workflow that exists only on a non-default branch (for example a
  `dev` branch with its own workflows) returns 404 from the contents API
  unless you pass `?ref=` for that branch. Take the branch from the
  workflow's recent runs (`head_branch`).
- Paths starting `dynamic/` (Copilot code review, Dependabot) have no
  YAML file to fetch, but their runs still use minutes.
- Check self-hosted runners in every repo, not only those whose YAML
  says `self-hosted` (section 2).

## 1. Repo context (before proposing anything)

```bash
gh api repos/{owner}/{repo} --jq '{owner: .owner.type, visibility, default_branch}'
gh api repos/{owner}/{repo}/branches/{branch}/protection/required_status_checks   # 404 = no classic protection
gh api repos/{owner}/{repo}/rulesets
gh api repos/{owner}/{repo}/actions/permissions/artifact-and-log-retention        # repo default retention, e.g. {"days":90}
gh api user --jq '.plan'   # personal plan; null unless the token has the `user` scope
```

Owner type (personal or organization), visibility and plan decide which
runners and billing rules apply. The required checks and rulesets decide
whether path filters or a matrix change can leave merges stuck.
— https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/collaborating-on-repositories-with-code-quality-features/troubleshooting-required-status-checks

- The retention endpoint works on personal repos too. —
  https://docs.github.com/en/rest/actions/permissions
- `gh` has no built-in command for the plan or billing (checked against the `gh` 2.97 manual, https://cli.github.com/manual/). `gh api user` is the only route, and `gh auth status` shows the token's scopes, not the plan.
- If `.plan` comes back `null`, record the plan as unknown. Don't
  guess it from spend. Asking for the scope (`gh auth refresh -s user`)
  is the owner's call.

## 2. Runs, jobs, queue and run time

```bash
gh run list -R {owner}/{repo} --limit 200 --json \
  databaseId,attempt,workflowName,headSha,status,conclusion,createdAt,startedAt,updatedAt,event

gh api --paginate "repos/{owner}/{repo}/actions/runs/$id/jobs?filter=all&per_page=100" \
  --jq '.jobs[] | {id, name, run_attempt, created_at, started_at, completed_at, conclusion, labels, runner_id, runner_name, steps}'
```

- `filter=all` includes earlier attempts of the run. — https://docs.github.com/en/rest/actions/workflow-jobs
- **Queue time** is job `created_at` to `started_at`. This can include time spent waiting on `needs:`. **Run time** is `started_at` to `completed_at`. A long queue is a capacity problem; a slow step is not.
- **Drop jobs that never got a runner** (`runner_name` empty or null) from run-time and cost figures. A self-hosted job that waits 24 h for an offline runner and is then cancelled still has `started_at` set, so it shows up as 1,440 minutes of "run time". Count those jobs separately as a blocker (offline runner). In one audit, leaving them in turned a 32-minute P95 into 46. Self-hosted jobs can queue for up to 24 h. — https://docs.github.com/en/actions/reference/limits
- Keep `id`: it is the job's check-run id (the last part of `check_run_url`), needed for annotations below. Keep `runner_id`: it tells persistent runners from ephemeral ones.

### Failure messages that block whole repos

Quota, spending-limit and payment blocks show up as **annotations** on
the job, not as a failed step you can see in the run list. Scan the
failed and cancelled jobs:

```bash
gh api "repos/{owner}/{repo}/check-runs/$job_id/annotations" \
  --jq '.[] | select(.annotation_level == "failure") | .message'
```

— https://docs.github.com/en/rest/checks/runs

Messages to grep for (case-insensitive):

- `Artifact storage quota has been hit` → artifact storage is over the plan's quota.
- `recent account payments have failed or your spending limit needs to be increased` → the included compute pool or budget is used up, or payment failed. Hosted jobs stop in every private repo until the cycle resets or billing changes.
- `No space left on device` → the runner's disk is full.

### Self-hosted runners: status and persistence

```bash
gh api "repos/{owner}/{repo}/actions/runners" --jq '.runners[] | [.id, .name, .status, .ephemeral, ([.labels[].name] | join(","))] | @tsv'
```

- Run it for **every** repo, private and public. A runner registered to a public repo is a security finding even if no workflow uses it today.
- `status: offline` plus jobs whose `runner_name` is empty and that waited about 24 h = builds silently not happening.
- **Persistent or ephemeral?** The `ephemeral` field can come back empty. A reliable read-only signal: an ephemeral runner re-registers for every job, so jobs get a new `runner_id` each time. The same `runner_id` across many jobs and days means the runner (and its disk) is reused. — https://docs.github.com/en/rest/actions/self-hosted-runners
- `gh run view --json jobs` doesn't return the job's `created_at`, so use the REST call above.
- **Don't use `GET .../runs/{id}/timing`.** GitHub says "This endpoint is in the process of closing down". A reviewer saw it return `total_ms: 0` for a private hosted run. — https://docs.github.com/en/rest/actions/workflow-runs
- Count failed, cancelled and rerun attempts when estimating spend. They bill too.

## 3. Billed usage

```bash
# Personal account (needs a token with the `user` scope: gh auth refresh -s user)
gh api 'users/{owner}/settings/billing/usage/summary?product=Actions&repository={owner}/{repo}'
gh api 'users/{owner}/settings/billing/usage' --jq '.usageItems[] | select(.product == "Actions")'
# Organization
gh api 'organizations/{org}/settings/billing/usage/summary?product=Actions&repository={org}/{repo}'
```

- The summary endpoint is in public preview. — https://docs.github.com/en/rest/billing/usage
- Without billing access, label every cost figure as an **estimate**: rounded job minutes × the per-minute rate from [runner-sizing-and-cost.md](runner-sizing-and-cost.md). Ask the owner for the billing report instead. — https://docs.github.com/en/billing/reference/billing-reports
- Keep gross usage (minutes), included allowance and net charge as separate figures.

## 4. Storage

```bash
# Live (non-expired) artifact bytes, grouped by name
gh api --paginate 'repos/{owner}/{repo}/actions/artifacts?per_page=100' \
  | jq -s '[.[].artifacts[] | select(.expired == false)]
           | group_by(.name) | map({name: .[0].name, count: length, mb: (map(.size_in_bytes) | add / 1048576 | round)})
           | sort_by(-.mb)'

gh api repos/{owner}/{repo}/actions/cache/usage
gh api --paginate 'users/{owner}/packages?package_type=npm'   # non-container packages share the artifact pool
```

GHCR container images are "currently free" and don't use the artifact
pool. — https://docs.github.com/en/billing/concepts/product-billing/github-packages

## 5. Tools

```bash
command -v actionlint || echo "actionlint missing: report that the lint step was skipped"
command -v zizmor     || echo "zizmor missing: report that the audit step was skipped"
```

## 6. Symptom → likely cause → where to look

| Symptom | Likely cause | Reference |
|---|---|---|
| "Artifact storage quota has been hit" persists after deleting artifacts | Usage recalculates every 6–12 h, accrued usage stays on the bill, or a budget is set to stop usage | [artifacts.md](artifacts.md), [billing-traps.md](billing-traps.md) |
| Required check stuck "Pending" / "Waiting for status" | Workflow skipped by `paths:`, a branch filter or `[skip ci]`; or a missing `merge_group` trigger | [affected-only.md](affected-only.md) |
| Cache never hits | Key includes a per-commit value; PR-scoped cache; path or compressor change alters the version; evicted under 10 GB pressure | [caching.md](caching.md) |
| Docker build ignores cache | Several images share one `type=gha` scope; `RUN --mount=type=cache` isn't persisted | [docker-builds.md](docker-builds.md) |
| A job billed hours | No `timeout-minutes` (default 360) | [concurrency.md](concurrency.md) |
| npm publish with OIDC fails after moving runners | Trusted publishing doesn't support self-hosted or third-party runners | [billing-traps.md](billing-traps.md) |
| Jobs queue for minutes | Not enough runners (self-hosted pool size, concurrency limits) | [runner-sizing-and-cost.md](runner-sizing-and-cost.md) |
| Self-hosted job queued about 24 h, then cancelled, with no runner name | The runner is offline or deregistered | Section 2 above, [self-hosted-hardening.md](self-hosted-hardening.md) |
| "The job was not started because recent account payments have failed or your spending limit needs to be increased" | Included compute pool or budget used up, or payment failed; private repos stop, public repos keep running | [billing-traps.md](billing-traps.md) |
| PR runs stuck in `action_required`, PR opened by `github-actions[bot]` | PRs created with `GITHUB_TOKEN` start their `pull_request` runs in an approval-required state | See note below |
| Unexpected `*.dockerbuild` artifacts | `docker/build-push-action` uploads a build record by default | [artifacts.md](artifacts.md) |

**PRs opened by a workflow.** When a workflow creates or updates a PR
with `GITHUB_TOKEN`, the resulting `pull_request` runs wait for someone
with write access to approve them. To have them run automatically,
create the PR with a GitHub App installation token or a personal access
token. — https://docs.github.com/en/actions/concepts/security/github_token
