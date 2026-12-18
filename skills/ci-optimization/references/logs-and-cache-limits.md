# Log and cache limits

Reference for the GitHub Actions limits that most often cause surprise
failures or bills. Data checked 2026-12-17. Re-check before relying on any
number.

## Cache

| Limit | Value | Source |
|---|---|---|
| Free cache per repo | 10 GB | https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching |
| Raised cache size | Up to 10,000 GB per repo at $0.07/GB-month above 10 GB (since 2025-11-20). Becomes read-only for the rest of the cycle if the budget is hit. | https://blog.github.com/changelog/2025-11-20-github-actions-cache-size-can-now-exceed-10-gb-per-repository/ |
| Retention | Default 7 days unused. Configurable up to 90 days (public) or 365 days (private). | https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository |
| Eviction | Least recently used first, once over the size limit. Can thrash. | https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching |
| Rate limits | 200 uploads/min, 1,500 downloads/min, 400 deletes/min per repo | https://docs.github.com/en/actions/reference/limits |
| Billing pool | Separate from artifacts and Packages | https://docs.github.com/en/billing/concepts/product-billing/github-actions |

Blacksmith's colocated cache is 25 GB per repo per week, at no extra cost,
evicted after 7 days unused. —
https://docs.blacksmith.sh/blacksmith-caching/dependencies-actions

## Logs

- Logs and job summaries **don't count** toward artifact storage. — https://docs.github.com/en/billing/concepts/product-billing/github-actions
- Logs share the artifact retention setting (default 90 days; 1–400 days for private repos). Since 2026-10-01, that setting also applies to checks, workflow runs and commit statuses. — https://docs.github.com/en/organizations/managing-organization-settings/configuring-the-retention-period-for-github-actions-artifacts-and-logs-in-your-organization
- The maximum log size per job or step was **not found** on GitHub's limits page. Treat any number you see quoted as unverified.
- Logs are free to store, but long logs slow down the UI and make secrets easier to leak. The tj-actions payload printed secrets into logs. — https://github.com/advisories/GHSA-mrrh-fwg8-r2c3
- Ephemeral self-hosted runners should forward their own diagnostic logs before the runner is torn down. — https://docs.github.com/en/actions/reference/runners/self-hosted-runners

### Self-hosted hosts: Docker's own logs

Docker's `json-file` log driver defaults to `max-size: -1`, which means
unlimited. Changes apply only to containers created afterwards. Runner and
DinD containers that live a long time can fill a disk.
— https://docs.docker.com/engine/logging/drivers/json-file/

```json
{ "log-driver": "json-file", "log-opts": { "max-size": "10m", "max-file": "3" } }
```

## Jobs and workflows

| Limit | Value | Source |
|---|---|---|
| Job timeout (hosted) | 6 h. `timeout-minutes` defaults to 360. | https://docs.github.com/en/actions/reference/limits |
| Job timeout (self-hosted) | 5 days. Queue limit 24 h. | https://docs.github.com/en/actions/reference/limits |
| Workflow run | 35 days | https://docs.github.com/en/actions/reference/limits |
| Matrix | 256 jobs | https://docs.github.com/en/actions/reference/limits |
| Concurrent hosted jobs | Free 20, Pro 40, Team 60 (macOS 5) | https://docs.github.com/en/actions/reference/limits |
| Reruns | 50 per workflow run (since 2026-04-10) | https://blog.github.com/changelog/2026-04-10-actions-workflows-are-limited-to-50-reruns/ |
| Artifacts per job | 500 | https://github.com/actions/upload-artifact |
| `ubuntu-slim` job | 15 min max | https://blog.github.com/changelog/2026-01-22-1-vcpu-linux-runner-now-generally-available-in-github-actions/ |
