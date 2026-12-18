# Spot and ephemeral VM runners

Two separate ideas often get mixed up here:

- **Ephemeral:** each job gets a fresh machine that is destroyed afterwards.
  This is a *security and reproducibility* property.
- **Spot / preemptible / deferrable:** you use cheap spare capacity that
  can be reclaimed or delayed. This is a *cost* property.

Managed providers sell ephemeral by default. Spot is something you run in
your own cloud account, or you buy a deferred-start product such as
Blacksmith flex instead.

## Ephemeral VM options

| Option | Isolation | Where it runs | Notes |
|---|---|---|---|
| GitHub-hosted | VM per job | GitHub/Azure | Baseline. — https://docs.github.com/en/actions/reference/security/secure-use |
| Blacksmith | Firecracker microVM per job, "jobs never share kernels" | Blacksmith bare metal (US/EU) | — https://www.blacksmith.sh/security |
| Namespace | VM per job, discarded after | Namespace-owned hardware | — https://namespace.so/blog/defense-in-depth-how-we-think-about-security |
| Depot | EC2 instance per job, "never reused" | AWS | Organizations only. — https://depot.dev/docs/github-actions/overview |
| Ubicloud | Ephemeral VM per job | Germany only (Hetzner/Leaseweb) | — https://www.ubicloud.com/docs/github-actions-integration/security , https://www.ubicloud.com/docs/about/regions |
| RunsOn | Fresh EC2 per job | **Your** AWS account | — https://runs-on.com/ |
| ARC (Kubernetes) | Pod per job, deleted afterwards. Containers on shared nodes, **not VMs** | Your cluster | `dind` mode is privileged. — https://docs.github.com/en/actions/concepts/runners/actions-runner-controller , https://docs.github.com/en/actions/tutorials/use-actions-runner-controller/deploy-runner-scale-sets |
| GARM | Ephemeral runners on LXD, Incus, OpenStack, cloud, k8s | Your hardware or cloud | Apache-2.0. Good fit for Incus/LXD VMs on a home server. — https://github.com/cloudbase/garm |
| incus-gh-runner | Fresh Incus VM per job, registered with JIT | Your hardware | Taken from a search snippet only. — https://pkg.go.dev/github.com/meigma/incus-gh-runner |
| actuated | Firecracker microVM per job | Your servers | $150/month for the first server. The site shows © 2024, so its current status is unconfirmed. — https://actuated.com/pricing |
| AWS Lambda MicroVMs | Firecracker, one JIT job per VM | AWS | AWS reference pattern. — https://docs.aws.amazon.com/lambda/latest/dg/microvms-integrations-github-workflows.html |
| Tart / Tartelet (macOS) | VM per job on Apple Silicon | Your Macs | Apple limits each host to 2 VMs. — https://github.com/shapehq/tartelet |

A new container per job gives you a clean filesystem. That means ARC pods, or myoung34 with `EPHEMERAL=1` under `docker run --rm`; a restarted container doesn't qualify. It is **not** a security boundary when the container is
privileged or can reach the host's Docker daemon. See
[self-hosted-hardening.md](self-hosted-hardening.md).

## Spot

### RunsOn (your AWS account)

- It tries spot capacity first and falls back to on-demand. Flex and Fleet modes can re-run a workflow interrupted by spot reclaim up to 2 times. A circuit breaker pauses spot for an instance family after repeated interruptions. — https://runs-on.com/configuration/spot-instances/
- Turn spot off for deploys, migrations, release signing and long jobs. Merge queues need `runs-on/spot-retry-gate`. — https://runs-on.com/configuration/spot-instances/
- It has a fixed cost of about $36/month (licence plus control plane). CI Bench (run by Vitko, a competing vendor) measured RunsOn at **43% more** per job than GitHub at 1,000 jobs/month, 75% less at 10,000, and 88% less at 100,000. — https://cibench.com/ , https://runs-on.com/pricing/

### terraform-aws-github-runner

- Defaults to spot instances, and ephemeral mode is **opt-in** (`enable_ephemeral_runners` defaults to false). On-demand failover is opt-in. The spot-termination watcher is in beta and job retry is "Experimental!". Without extra setup, a spot interruption fails the job. — https://github.com/github-aws-runners/terraform-aws-github-runner

### Deferrable capacity without running your own cloud

- **Blacksmith flex:** add `;scheduling=flex` to the label for 40% off list price. The job starts within 24 hours and is never preempted once running. Runs are capped at 8 hours. Don't use it for required checks or as a dependency of standard jobs. Good fits are nightly suites, benchmarks, scans and release artifacts. — https://docs.blacksmith.sh/blacksmith-runners/flex-scheduling
- **WarpBuild** removed hosted spot runners on 2026-06-08. Spot is now available only through bring-your-own-cloud. — https://www.warpbuild.com/docs/ci/cloud-runners

## When ephemeral VMs on your own hardware make sense

Use them when you already own the hardware, have private-network needs,
and can live with running a control plane. The cost is mostly engineering
time: one quoted ARC user was "spending a whole quarter on it" (from a
vendor-published guide).
— https://www.blacksmith.sh/blog/how-much-engineering-time-does-self-hosted-ci-take
