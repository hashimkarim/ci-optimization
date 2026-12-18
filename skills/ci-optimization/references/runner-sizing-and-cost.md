# Runner sizing and cost per minute

All prices are USD list prices per minute for Linux, checked 2026-12-17.
Prices change, so re-check before you decide anything. Vendor speed claims
are labelled as such.

## The formula that matters

Per-minute price is only part of the cost. What you actually pay per job is:

> cost per job = price/min × billed minutes (rounded per job)
>              + storage/cache add-ons
>              + (self-hosted) idle capacity + power/hardware + engineering time

- **GitHub rounds every job up to a whole minute.** "GitHub rounds the minutes and partial minutes each job uses up to the nearest whole minute." — https://docs.github.com/en/billing/reference/actions-runner-pricing
- **Blacksmith rounds the same way.** — https://www.blacksmith.sh/blog/runner-pricing-models-for-bursty-ci
- **Depot** tracks time per second and bills whole minutes once a month. — https://depot.dev/docs/github-actions/overview
- **Namespace** charges a 1-minute minimum per job and gives a 15-second grace period on each started minute. — https://namespace.so/pricing
- **A machine twice as fast at twice the price costs the same per job and finishes sooner.** If a 2× bigger runner gives less than a 2× speedup, it costs more per job. Blacksmith's Jest example (2024 prices, vendor data) shows this. Moving from 2 to 16 vCPU cut runtime from 18m16s to 3m34s, while cost went from $0.076 to $0.128. — https://www.blacksmith.sh/blog/how-to-run-jest-tests-faster-in-github-actions
- **Single-thread speed often matters more than core count.** Node and Python CI is largely single-threaded. If average CPU use is well below the core count, a faster core helps more than extra cores. (Blacksmith guide.) — https://www.blacksmith.sh/blog/bare-metal-vs-cloud-vm-github-actions-runners
- **Measure fairly.** Use the same commit and the same cache state. Report the median and P95. Measure cold and warm runs separately. Report queue time separately from run time. — https://www.blacksmith.sh/blog/bare-metal-vs-cloud-vm-github-actions-runners

## Price table (Linux, per minute)

| Provider | 2 vCPU x64 | 4 vCPU x64 | 2 vCPU arm64 | 16 vCPU x64 | Source |
|---|---|---|---|---|---|
| GitHub standard | $0.006 | — (larger runners only) | $0.005 | — | https://docs.github.com/en/billing/reference/actions-runner-pricing |
| GitHub larger (Team/Enterprise orgs only) | $0.006 | $0.012 | $0.005 | $0.042 | https://docs.github.com/en/billing/reference/actions-runner-pricing |
| GitHub `ubuntu-slim` (1 vCPU, 15 min cap) | $0.002 (Linux 1-core rate; the slim price is inferred) | — | — | — | https://docs.github.com/en/billing/reference/actions-runner-pricing |
| Blacksmith | $0.004 | $0.008 | $0.0025 | $0.032 | https://www.blacksmith.sh/pricing |
| Blacksmith flex (starts within 24 h) | $0.0024 | $0.0048 | $0.0015 | $0.0192 | https://docs.blacksmith.sh/blacksmith-runners/flex-scheduling |
| Depot | $0.006 | $0.012 | $0.006 | $0.048 | https://depot.dev/docs/github-actions/runner-types |
| Namespace (prepaid / overage, 2×8 GB shape) | $0.004 / $0.006 | $0.008 / $0.012 | not confirmed | $0.032 / $0.048 | https://namespace.so/pricing |
| Ubicloud (premium default / standard) | $0.002 / $0.00125 | $0.004 / $0.0025 | $0.00125 | $0.016 / $0.010 | https://www.ubicloud.com/docs/about/pricing |
| WarpBuild | $0.004 | $0.008 | $0.003 | $0.032 | https://www.warpbuild.com/pricing |
| RunsOn (your AWS, spot avg; plus licence about $36/mo fixed) | ~$0.0009 | ~$0.0017 | ~$0.0010 | ~$0.0048 | https://runs-on.com/pricing/ |
| Own hardware (home server) | $0 per minute; you pay for power, disks and your time | | | | — |

Services that no longer exist: **BuildJet** shut down on 2026-03-31
(https://buildjet.com/for-github-actions/blog/we-are-shutting-down).
**Cirrus Runners** stopped taking new customers on 2026-04-07
(https://cirruslabs.org/).

## Included allowances

- **GitHub:** included compute is now a dollar amount. Free gets $12/month and Pro and Team get $18/month, which is about 2,000 and 3,000 Linux 2-core minutes. Standard runners on public repos are free. — https://docs.github.com/en/billing/concepts/product-billing/github-actions
- **Blacksmith:** 3,000 x64 2-vCPU minutes per month per organization, consumed in proportion to vCPU count. One ARM minute counts as 0.625. — https://docs.blacksmith.sh/blacksmith-runners/overview
- **Ubicloud:** $2.50/month in credit, which is about 1,250 standard minutes. A credit card is required. — https://www.ubicloud.com/docs/about/pricing

## Sizing rules of thumb

1. Start with the queue. If jobs wait, more capacity helps and a bigger
   machine doesn't. — https://www.blacksmith.sh/blog/why-is-github-actions-ci-slow
2. Look at CPU use per job: Blacksmith shows per-job metrics, and you
   can add a telemetry action on GitHub. Size up only if CPU is saturated.
   — https://docs.blacksmith.sh/blacksmith-observability/metrics ,
   https://www.blacksmith.sh/blog/how-to-reduce-spend-in-github-actions
3. Put tiny jobs (labelling, lint, API calls) on the smallest runner
   available, such as `ubuntu-slim`.
4. Group several sub-minute jobs into one job to avoid paying a rounded-up
   minute for each. — https://www.blacksmith.sh/blog/how-to-reduce-spend-in-github-actions
5. Defer anything nobody waits on (nightly jobs, benchmarks, release
   builds) to cheaper capacity: Blacksmith flex, spot instances, or your
   own server overnight.
