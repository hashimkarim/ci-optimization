# Runner comparison

Data checked 2026-12-17. Prices are USD per minute for Linux list prices.
Speed numbers marked *(vendor)* are the vendor's own claims. No fully
independent cross-provider benchmark exists. The only multi-vendor
benchmark suites are run by vendors (RunsOn, Vitko/CI Bench), and each
ranks itself. — https://runs-on.com/benchmarks/github-actions-cpu-performance/ , https://cibench.com/

Detail and sources for each technique are in the guide files.

## 1. The three families

| | GitHub-hosted | Self-hosted (your hardware or cloud) | Managed third-party (Blacksmith and peers) |
|---|---|---|---|
| Who owns the machine | GitHub | You | Vendor (or your cloud account, for RunsOn) |
| What GitHub sees | Hosted runner | Self-hosted runner | **Self-hosted runner** |
| Per-minute price | $0.006 (2 vCPU x64), $0.005 (arm64). Free on public repos. | $0 to GitHub today. The $0.002/min fee is postponed with no date. | $0.00125–$0.006 for 2 vCPU |
| Isolation | VM per job | Whatever you build | VM or microVM per job (most providers) |
| Secrets risk | Lowest | Highest on persistent runners | Vendor-trusted, ephemeral |
| Ops burden | None | High | Low |

Sources: https://docs.github.com/en/billing/reference/actions-runner-pricing ,
https://docs.github.com/en/billing/concepts/product-billing/github-actions ,
https://github.com/resources/insights/2026-pricing-changes-for-github-actions ,
https://docs.github.com/en/actions/reference/security/secure-use

## 2. Self-hosted: Docker Compose vs ARC vs ephemeral VMs

| Axis | Docker Compose runner stacks (e.g. myoung34 + DinD) | actions-runner-controller (Kubernetes) | Ephemeral VM per job (GARM/Incus, Firecracker, RunsOn, terraform-aws-github-runner) |
|---|---|---|---|
| Price | Hardware + power. No per-minute fee. | Cluster cost + ops. No per-minute fee. | Own hardware: as Compose. Cloud: spot/on-demand EC2 (RunsOn 2 vCPU ≈ $0.0009 spot avg, plus about $36/mo fixed). |
| Speed | Fast when warm: local disk caches persist. Limited by one host, so jobs queue at peak. | Autoscaling pods. Cold caches unless you add volumes. | VM boot adds seconds. RunsOn quotes 14–19 s median queue-to-start *(vendor)*. Caches must be external (S3 etc.). |
| Caching | Free and implicit: whatever persists on disk. That is also the poisoning risk. | External or PV-based. GitHub calls image caching "out of support scope". | External: actions/cache, S3 "magic cache" (RunsOn), registry. |
| ARM | Only if the host is ARM | ARM node pools | ARM instances or hosts |
| Security model | Container per runner. **The privileged DinD or socket mount is host root.** Persistent unless `EPHEMERAL=1`. | Pod per job, ephemeral by design. Containers on shared nodes, not VMs. `dind` mode is privileged. | Kernel-level isolation per job. The strongest self-hosted option. |
| Lock-in | None (plain runner) | Low (GitHub-maintained charts) | Low to medium (orchestrator-specific labels or config) |
| Ops burden | Low to set up, but you own updates (63-day window), disk and cleanup | High. Helm upgrades need uninstall and reinstall because of CRDs. One quoted team spent "a whole quarter on it" *(vendor-published quote)*. | Medium to high |

Sources: https://github.com/myoung34/docker-github-actions-runner ,
https://hub.docker.com/_/docker ,
https://docs.github.com/en/actions/concepts/runners/actions-runner-controller ,
https://docs.github.com/en/actions/concepts/runners/support-for-arc ,
https://docs.github.com/en/actions/tutorials/use-actions-runner-controller/deploy-runner-scale-sets ,
https://github.com/cloudbase/garm ,
https://runs-on.com/ , https://runs-on.com/pricing/ ,
https://github.com/github-aws-runners/terraform-aws-github-runner ,
https://docs.github.com/en/actions/reference/runners/self-hosted-runners ,
https://www.blacksmith.sh/blog/how-much-engineering-time-does-self-hosted-ci-take

## 3. Managed providers

| Provider | 2 vCPU x64 | 2 vCPU arm64 | Billing | Caching | Isolation | Lock-in surface | Personal account? | Status |
|---|---|---|---|---|---|---|---|---|
| **GitHub-hosted** | $0.006 | $0.005 | per job, rounded up to the minute | 10 GB/repo free, more paid | VM per job | none | yes | — |
| **Blacksmith** | $0.004 (flex $0.0024) | $0.0025 | per job, rounded up to the minute. 3,000 free 2-vCPU min/mo per org. | Transparent colocated `actions/cache`: 25 GB/repo free, "4× faster" *(vendor)*. Docker layer cache via sticky disks, $0.50/GB-mo. Free pulled-image cache. Go/Bazel/Turbo build caches. | Firecracker microVM per job on owned bare metal. SOC 2 Type 2. | `blacksmith-*` labels. Optional `useblacksmith/*` actions (Docker builder, stickydisk, checkout, select). Cache data stays on Blacksmith. | **No** (organizations only) | Series C, Oct 2026 |
| **Depot** | $0.006 | $0.006 | tracked per second, billed per minute monthly. Plans $20/$200 per month. | Distributed cache, automatic *(vendor "10×")*. Remote BuildKit with NVMe cache, native multi-arch. | EC2 per job, never reused | `depot-*` labels. `depot/build-push-action` optional. | **No** (organizations only) | — |
| **Namespace** | $0.004 prepaid / $0.006 (2×8 GB) | not confirmed | per minute, 1-min minimum, 15 s grace | NVMe cache volumes, remote Docker builders | VM per job, own hardware | profile labels. Optional `nscloud-*` actions. | conflicting: a 2023 post says "Namespace Runners now support personal GitHub accounts", but current onboarding names an organization. Reconfirm. | — |
| **Ubicloud** | $0.002 premium (default) / $0.00125 standard | $0.00125 | per minute. $2.50/mo credit. | 30 GB/repo free | Ephemeral VM, JIT registration | `ubicloud-*` labels only. AGPL platform. | not confirmed | **Germany-only** regions. Linux only. |
| **WarpBuild** | $0.004 | $0.003 | per minute | Transparent cache, unlimited, $0.20/GB-mo | Ephemeral VM | `warp-*` labels. Optional cache action and snapshots. | **No** ("cannot be installed on a personal account") | Hosted spot removed 2026-06-08 |
| **RunsOn** | ~$0.0009 (your AWS, spot) | ~$0.0010 | AWS per-second + licence $350+/yr | S3 "magic cache", ECR Docker cache | EC2 per job in your account | label syntax. Exit means deleting the stack. | not confirmed (licence is free for personal use with a public backlink) | — |
| **Zipline** | $0.002 | not offered | per millisecond, no minimum, queued time free. 12,000 free vCPU-min/mo. | `actions/cache` works unchanged, 500 GiB/org free, then $0.030/GiB-mo. Optional Docker layer cache, $0.250/GiB-mo. | New VM per job, own kernel, deleted when the job ends | `zipline-*` labels only | yes | Linux x64 only |
| BuildJet | — | — | — | — | — | — | — | **Shut down 2026-03-31** |
| Cirrus Runners | — | — | — | — | — | — | — | **Closed to new customers 2026-04-07** |

Sources:
GitHub — https://docs.github.com/en/billing/reference/actions-runner-pricing ;
Blacksmith — https://www.blacksmith.sh/pricing , https://docs.blacksmith.sh/blacksmith-runners/overview , https://docs.blacksmith.sh/blacksmith-caching/dependencies-actions , https://docs.blacksmith.sh/blacksmith-caching/docker-builds , https://www.blacksmith.sh/security , https://www.blacksmith.sh/blog/what-are-managed-ci-runners-provisioning-patching-autoscaling , https://www.blacksmith.sh/blog/series-c ;
Depot — https://depot.dev/pricing , https://depot.dev/docs/github-actions/overview , https://depot.dev/docs/github-actions/runner-types ;
Namespace — https://namespace.so/blog/completing-the-circle-with-github-runners , https://namespace.so/pricing , https://namespace.so/docs/solutions/github-actions , https://namespace.so/blog/defense-in-depth-how-we-think-about-security ;
Ubicloud — https://www.ubicloud.com/docs/about/pricing , https://www.ubicloud.com/docs/about/regions , https://www.ubicloud.com/docs/github-actions-integration/security ;
WarpBuild — https://www.warpbuild.com/faq , https://www.warpbuild.com/pricing , https://www.warpbuild.com/docs/ci/caching , https://www.warpbuild.com/docs/ci/cloud-runners ;
RunsOn — https://runs-on.com/pricing/ , https://runs-on.com/caching/magic-cache/ ;
Zipline — https://zipline.fast/pricing , https://zipline.fast/docs/sizes , https://zipline.fast/docs/cache , https://zipline.fast/docs/machine , https://zipline.fast/llm.md ;
BuildJet — https://buildjet.com/for-github-actions/blog/we-are-shutting-down ;
Cirrus — https://cirruslabs.org/

## 4. Speed evidence (all vendor-run)

| Source | Finding | Who ran it |
|---|---|---|
| CI Bench (12 workloads, 8,370 jobs, Oct 2026) | vs GitHub 2 vCPU: Blacksmith 1.6×, GitHub 4 vCPU 1.6×, RunsOn 1.2×, Ubicloud 1.1×. Cost per job: Ubicloud −83%. | Vitko (competitor) — https://cibench.com/ |
| RunsOn CPU suite (Nov–Dec 2026) | 2 vCPU single-thread PassMark: Namespace 4,548, RunsOn 4,233, WarpBuild 4,086, Blacksmith 3,660, Ubicloud 3,592, GitHub 2,314. WarpBuild and Ubicloud premium show ~1.0–1.1× multi-thread scaling on 2 vCPU. | RunsOn — https://runs-on.com/benchmarks/github-actions-cpu-performance/ |
| Blacksmith pricing page | "2× faster", "67% savings" vs GitHub | Blacksmith — https://www.blacksmith.sh/pricing |
| Blacksmith sticky-disk doc | 6 GB cache: GitHub ~66 s, Blacksmith cache ~15 s, sticky disk 3 s | Blacksmith — https://docs.blacksmith.sh/blacksmith-caching/dependencies-sticky-disks |
| conda-forge | Moved long jobs to sponsored Namespace, Blacksmith and Depot. Not a benchmark. | Independent — https://conda-forge.org/blog/2026/06/17/large-runners-gha/ |

What follows from this: the single-thread lead of the third-party runners
over GitHub's 2 vCPU looks consistent across vendor suites. The size of
the total speed-up depends heavily on the workload. Run your own A/B test
on the same commit and cache state before committing to a provider.

## 5. Choosing and piloting a runner

1. **Filter candidates first:**
   - account type: personal or organization (see the table)
   - trust: who can see your code and caches
   - architecture and OS
   - private-network needs
   - data residency
   - publishing: npm trusted publishing needs GitHub-hosted runners
   - fixed monthly costs against your job volume
2. **Benchmark representative jobs, not one run.**
   - Use the same commit and cache state.
   - Run several times. Report median and P95, cold and warm separately.
   - Report queue time separately from run time, plus failure rate and net cost per *completed* job.
   - Note that Blacksmith's free size upgrades can make single runs look faster than the size you'll pay for.
   - — https://www.blacksmith.sh/blog/bare-metal-vs-cloud-vm-github-actions-runners , https://docs.blacksmith.sh/blacksmith-runners/overview
3. **Set rollback criteria beforehand.** Ship the label change in its own PR so that reverting it undoes the move. Expect a cold cache on the first run after a revert. — https://www.blacksmith.sh/blog/move-ci-to-managed-runners-without-rewriting-workflows

**Blacksmith specifics worth knowing before a pilot:**

- sccache and Docker `type=gha` are **not** redirected to its cache.
- Its GitHub App asks for read/write on Actions, Contents, Workflows, Pull requests and Checks, plus org self-hosted-runner admin.
- Build-cache branch protection is off by default. When it's on, merge-queue jobs can still write.

— https://docs.blacksmith.sh/blacksmith-caching/dependencies-actions ,
https://docs.blacksmith.sh/blacksmith-administration/github-app ,
https://docs.blacksmith.sh/blacksmith-caching/go-build-caching

## 6. Cross-cutting caveats

- All third-party runners register as **self-hosted**. A revived GitHub self-hosted fee would be added on top of their prices, and npm trusted publishing does not work on them. — https://docs.npmjs.com/trusted-publishers
- **Organizations only** (Blacksmith, Depot): moving personal repos into an organization changes repo URLs. A Free organization also has smaller included Actions storage and compute than personal Pro (see [billing-traps.md](billing-traps.md)).
- **Cache-poisoning settings are off by default** on Blacksmith sticky disks and build caches. Turn on Branch Protection so that only default-branch jobs write. — https://docs.blacksmith.sh/blacksmith-caching/dependencies-sticky-disks
- **Lock-in is mostly labels.** Avoid vendor-specific actions in required paths if you want to be able to revert with one PR. The Docker builder actions are the main exception that people adopt; reverting them means swapping back to `docker/build-push-action` with cache-from/to.
