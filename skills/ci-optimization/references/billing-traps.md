# Billing traps

These are the ways CI costs or failures catch people out. Checked on
2026-12-17. GitHub changed its billing model several times in 2025–2026,
so re-check anything you plan to rely on.

## GitHub

1. **Artifact storage is shared with Packages and is billed on what accrues
   over the month, not on what you hold now.** On Pro you get 1 GB per month,
   counted in GB-hours. Deleting artifacts "does not reduce your accrued
   storage usage". Without a payment method on file, usage "is blocked once
   you use up your quota". Public repos are free.
   — https://docs.github.com/en/billing/concepts/product-billing/github-actions
   See [artifacts.md](artifacts.md) for the arithmetic. The docs don't say
   whether the block checks current or accrued storage. A budget set to
   "Stop usage when budget limit is reached" also halts metered usage.
   — https://docs.github.com/en/billing/concepts/budgets-and-alerts
2. **When storage runs out, unrelated workflows break.** Once the pool is
   full, any job that uploads an artifact fails. Deploy jobs that pass
   builds along as artifacts fail too. Community reports say the error can
   persist for 12–36 hours after cleanup (anecdotal).
   — https://github.com/orgs/community/discussions/162223
3. **Each job is rounded up to a whole minute.** A matrix of 10 jobs that
   each take 5 seconds bills 10 minutes.
   — https://docs.github.com/en/billing/reference/actions-runner-pricing
4. **macOS costs about 10× Linux and Windows about 1.7×** ($0.062 and
   $0.010 against $0.006 per minute).
   — https://docs.github.com/en/billing/reference/actions-runner-pricing
5. **Included usage is now a dollar amount ($18/month on Pro), not minutes.**
   Since 2026-10-28 it is one shared pool. Cloud sandboxes (billed from
   2026-11-23) and, on Team and Enterprise, larger runners all draw from
   it. Expensive compute uses it up faster. github.com/pricing still
   advertises minutes.
   — https://docs.github.com/en/billing/concepts/product-billing/github-actions ,
   https://blog.github.com/changelog/2026-10-28-work-from-anywhere-with-a-new-connected-copilot-cloud-experience/
6. **Copilot code review uses Actions compute on private repos** from
   2026-06-01.
   — https://blog.github.com/changelog/2026-04-27-github-copilot-code-review-will-start-consuming-github-actions-minutes-on-june-1-2026/
7. **Larger runners are billed even on public repos**, need a payment
   method, and are only available on Team and Enterprise Cloud. A personal
   Pro account can't use them.
   — https://docs.github.com/en/billing/concepts/product-billing/github-actions ,
   https://docs.github.com/en/billing/reference/actions-runner-pricing
8. **Raising the cache limit costs money.** Above 10 GB it is $0.07 per
   GB-month. If the budget runs out, the cache becomes read-only until
   the next cycle.
   — https://blog.github.com/changelog/2025-11-20-github-actions-cache-size-can-now-exceed-10-gb-per-repository/
9. **Hung jobs bill up to 6 hours.** The default `timeout-minutes` is 360.
   — https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax
10. **The self-hosted runner fee was postponed, not cancelled.** A
    $0.002/min "cloud platform charge" for self-hosted runners was
    announced for 2026-03-01, then postponed "to re-evaluate our approach"
    with no new date. Every third-party runner (Blacksmith, Depot,
    Namespace and others) counts as self-hosted to GitHub, so a revived fee
    would be added on top of their prices.
    — https://github.com/resources/insights/2026-pricing-changes-for-github-actions ,
    https://blog.github.com/changelog/2025-12-16-coming-soon-simpler-pricing-and-a-better-experience-for-github-actions/
11. **A runner update window that slips stops jobs.** If auto-update is
    turned off, a self-hosted runner that isn't updated within 63 days
    stops receiving jobs.
    — https://docs.github.com/en/actions/reference/runners/self-hosted-runners
12. **Moving repos to a free organization shrinks the pool.** Some
    providers need an organization (see below). A Free org gets 500 MB of
    artifact storage and $12 of compute, against 1 GB and $18 on personal
    Pro. This is my inference from the plan table; check it before moving.
    — https://docs.github.com/en/actions/reference/limits ,
    https://docs.github.com/en/billing/concepts/product-billing/github-actions
13. **Private non-container Packages (npm, Maven, NuGet, RubyGems) use the
    same storage pool as artifacts.** GHCR container images are exempt:
    "Container image storage and bandwidth for the Container registry is
    currently free", with one month's notice before any change.
    — https://docs.github.com/en/billing/concepts/product-billing/github-packages

## Third-party runners

- **Some providers require a GitHub organization.** Blacksmith ("GitHub organizations only; personal repos are not supported") and Depot both do. — https://www.blacksmith.sh/blog/what-are-managed-ci-runners-provisioning-patching-autoscaling , https://depot.dev/docs/github-actions/overview
- **Storage add-ons are billed per GB-month.** Blacksmith charges $0.50/GB/month for the Docker layer cache, sticky disks and git mirrors; its Actions cache is free up to 25 GB. Depot storage is $0.20/GB/month. Namespace registry caches are $0.20/GB/month. — https://www.blacksmith.sh/pricing , https://depot.dev/pricing , https://namespace.so/pricing
- **Free upgrades make benchmarks noisy.** Blacksmith may silently run a job on the next size up. — https://docs.blacksmith.sh/blacksmith-runners/overview
- **New spend limits only notify by default.** On Blacksmith, a new spend limit notifies until you switch it to "Block new work". — https://docs.blacksmith.sh/blacksmith-administration/spend-limits
- **npm trusted publishing doesn't work** from self-hosted or third-party runners. Keep npm publish jobs on GitHub-hosted runners. — https://docs.npmjs.com/trusted-publishers
- **Fixed costs dominate at low volume.** For example, RunsOn has a licence plus a control plane (about $36/month). See [spot-and-ephemeral-vms.md](spot-and-ephemeral-vms.md). — https://cibench.com/
- **Providers shut down.** BuildJet closed on 2026-03-31 and Cirrus Runners closed to new customers in 2026. Only migrate in ways that let you revert with a single label change. — https://buildjet.com/for-github-actions/blog/we-are-shutting-down , https://cirruslabs.org/

## Self-hosted runners at home

- Power, disks and your time aren't free. Blacksmith's worksheet is a useful template: active compute + idle + storage + network + orchestration + engineering hours, divided by completed jobs. It is a vendor framing. — https://www.blacksmith.sh/blog/self-hosted-github-actions-cost-worksheet
- Disk failure is a cost too. A CI box whose data disk drops off the bus fails jobs and needs manual recovery. See [self-hosted-hardening.md](self-hosted-hardening.md).
