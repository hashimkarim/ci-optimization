# Self-hosted runner hardening

A self-hosted runner is a machine that executes whatever code a workflow
tells it to. The cost savings are real. So is the attack surface. This page
covers what to change on a typical home or office setup: persistent runner
containers, a Docker-in-Docker sidecar, and private personal repos.

Snippets marked *assembled* combine documented options that no single doc
shows together. None of them were run while writing this.

## Threat model in one paragraph

GitHub-hosted runners give each job a clean, isolated VM. Self-hosted
runners "can be persistently compromised by untrusted code in a workflow",
and GitHub says they "should almost never be used for public repositories".
— https://docs.github.com/en/actions/reference/security/secure-use

Environment protection rules don't isolate a self-hosted runner. Any job
on the box can see whatever earlier jobs left behind, and can leave things
for later jobs. — https://docs.github.com/en/actions/reference/security/secure-use

## 1. Keep untrusted code off the box

- **Never attach self-hosted runners to public repos.** That is GitHub's position (link above). It is also how the published runner attacks worked: Praetorian in 2022, the actions/runner-images attack in 2023, and PyTorch in 2024. Each used fork PRs or leaked tokens to reach non-ephemeral self-hosted runners. — https://praetorian.com/blog/self-hosted-github-runners-are-backdoors/ , https://adnanthekhan.com/2023/12/20/one-supply-chain-attack-to-rule-them-all/ , https://johnstawinski.com/2024/01/11/playing-with-fire-how-we-executed-a-critical-supply-chain-attack-on-pytorch/
- **Private repos: leave "Run workflows from fork pull requests" off.** Never turn on "Send write tokens…" or "Send secrets…". GitHub warns that on self-hosted runners, once approval is granted or bypassed, "potentially malicious user-controlled workflow code will execute automatically". — https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository
- **Approval gates are weak.** The "first-time contributor" policies stop applying after one merged PR. In the runner-images and PyTorch attacks, a typo fix was enough to become a contributor. — https://adnanthekhan.com/2023/12/20/one-supply-chain-attack-to-rule-them-all/
- **Route by label, not by default.** Have untrusted triggers (`pull_request` from forks, `issue_comment`, `discussion`) run only on GitHub-hosted labels. The Sha1-Hulud worm (2025-11-24) added a workflow on `self-hosted` that ran on `discussion` events, so opening a discussion gave remote code execution. — https://www.sysdig.com/blog/how-threat-actors-are-using-self-hosted-github-actions-runners-as-backdoors
- **`pull_request_target`.** Never check out PR code inside it. Since 2026-06-18, `actions/checkout` v7 refuses to do so by default. Since 2026-12-02, the trigger is blocked by default in *public* repos only. — https://blog.github.com/changelog/2026-06-18-safer-pull_request_target-defaults-for-github-actions-checkout/ , https://blog.github.com/changelog/2026-11-02-pull_request_target-blocked-by-default-december-2/
- **Runner scope is your isolation boundary on a personal account.** Runner groups are an organization feature. A runner registered at **repo** scope serves only that repo, so one stack per repo is a reasonable boundary. — https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners/managing-access-to-self-hosted-runners-using-groups , https://github.com/myoung34/docker-github-actions-runner

## 2. Make runners ephemeral

- GitHub "recommends implementing autoscaling with ephemeral self-hosted runners". `config.sh --ephemeral` de-registers the runner after one job. JIT configs (`generate-jitconfig`) do the same without a registration token sitting on the host. — https://docs.github.com/en/actions/reference/runners/self-hosted-runners , https://docs.github.com/en/rest/actions/self-hosted-runners
- **A fresh runner means a new container, not a restarted one.** `EPHEMERAL=1` only de-registers the runner after one job. A Docker or Compose restart policy (`restart: always`) restarts the *same* container: "You can restart a stopped container with all its previous changes intact". The writable layer is removed only "When the container is deleted". The myoung34 wiki recipe is to "run the container with `--rm`" and "wrap the container execution in a system service that restarts (to start a fresh container after each job)". `--restart` and `--rm` can't be combined, so a supervisor such as systemd does the restarting. Don't bind-mount a host work dir. — https://github.com/myoung34/docker-github-actions-runner/wiki/Usage , https://docs.docker.com/reference/cli/docker/container/run/ , https://docs.docker.com/engine/storage/drivers/
- What a persistent runner leaks between jobs:
  - Checkout credentials: `persist-credentials` defaults to true, and the token sits in git config or under `$RUNNER_TEMP` until the post step runs. — https://github.com/actions/checkout
  - Registry logins: a killed job, or a bare `docker login`, leaves credentials in `~/.docker/config.json`. — https://github.com/docker/login-action
  - Background processes: `RUNNER_TRACKING_ID=0` and detached containers outlive the job. — https://praetorian.com/blog/self-hosted-github-runners-are-backdoors/
  - Caches, Docker layers, `~/.cargo`, the pnpm store and so on. A malicious PR job can poison all of these for the next `main` build.
- **Ephemeral is not the same as isolated.** If every ephemeral container shares a privileged DinD daemon or a host socket, a job can still reach the host. Do §3 as well.
- If you can't go ephemeral yet, add cleanup hooks. `ACTIONS_RUNNER_HOOK_JOB_STARTED` and `_COMPLETED` run scripts before and after each job. The scripts have no built-in timeout, and a non-zero exit from the start hook fails the job. — https://docs.github.com/en/actions/how-tos/manage-runners/self-hosted-runners/run-scripts

```ini
# /etc/systemd/system/gha-runner-REPO.service  (assembled; not run)
# A new container per job: docker run --rm + EPHEMERAL=1, restarted by systemd.
# No docker.sock mount, no host work dir. Pair with sysbox (section 3) for Docker-in-job.
[Service]
Restart=always
ExecStart=/usr/bin/docker run --rm --name gha-REPO \
  --runtime=sysbox-runc \
  -e REPO_URL=https://github.com/OWNER/REPO -e RUNNER_SCOPE=repo \
  -e EPHEMERAL=1 -e START_DOCKER_SERVICE=true \
  --env-file /etc/gha/REPO.env \
  myoung34/github-runner:latest
ExecStop=/usr/bin/docker stop gha-REPO
```

`/etc/gha/REPO.env` holds the runner's GitHub credential, using the
variable name from the image README. Keep it readable only by root. The
credential stays on the host, but it is a registration credential, not a
deploy secret.

```bash
#!/usr/bin/env bash
# job-completed hook for hosts that can't go ephemeral yet (assembled; prune flags per Docker docs).
# Only on a host dedicated to CI: system-wide prune removes every unused image and container.
timeout 300 docker system prune -f --filter "until=24h"
timeout 300 docker buildx prune -f --filter "until=72h" || true
rm -f "${HOME}/.docker/config.json"
```

## 3. Docker-in-Docker is root on the host

- `--privileged` "Enables all Linux kernel capabilities" and "Containers in this mode can get a root shell on the host". — https://docs.docker.com/reference/cli/docker/container/run/
- `docker:dind` requires `--privileged`, which "provides full access to the host environment". Never run it with `--network=host`. TLS has been on by default since Docker 19.03. — https://hub.docker.com/_/docker
- Mounting `/var/run/docker.sock` (as the myoung34 example does) also gives every job root on the host. OWASP Rule #1 is "Do not expose the Docker daemon socket". — https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html
- Alternatives, from strongest to weakest:
  1. **A VM per job.** Firecracker, Incus or LXD VMs, or a managed provider. See [spot-and-ephemeral-vms.md](spot-and-ephemeral-vms.md).
  2. **Sysbox (`runtime: sysbox-runc`).** Runs Docker inside the container without `--privileged` or the host socket, with root mapped to an unprivileged user. Support is best-effort, not official Docker support. — https://github.com/nestybox/sysbox
  3. **Rootless Docker or rootless BuildKit.** The daemon runs as an unprivileged user. Rootless BuildKit needs relaxed seccomp and AppArmor settings, not `--privileged`. — https://docs.docker.com/engine/security/rootless/ , https://github.com/moby/buildkit/blob/master/docs/rootless.md
  4. Avoid Kaniko for new setups. It was archived on 2025-06-03. — https://github.com/GoogleContainerTools/kaniko

The systemd unit in section 2 already uses Sysbox
(`--runtime=sysbox-runc` with `START_DOCKER_SERVICE=true`). Don't use a
Compose `restart:` policy for ephemeral runners, because it reuses the same
container.

## 4. Keep secrets off persistent hosts

- **Deploy and secret-bearing jobs go on GitHub-hosted runners.** GitHub-hosted runners give you clean VMs, and environment protection doesn't isolate a self-hosted runner. — https://docs.github.com/en/actions/reference/security/secure-use
- **Use OIDC instead of long-lived cloud keys.** The token is short-lived and "only valid for a single job". The job needs `permissions: id-token: write`. — https://docs.github.com/en/actions/concepts/security/openid-connect
- **Plan caveat.** On Free, Pro and Team, required reviewers and wait timers on environments work **only in public repos**. Deployment branch rules work in private repos on Pro and Team. A personal Pro private repo therefore can't rely on a reviewer gate for deploy secrets. Keep deploys on GitHub-hosted runners and restrict them by branch. — https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments
- **Default `GITHUB_TOKEN` to read-only.** Start from `permissions: {}` and grant per job. Once any permission is listed, the unlisted ones become `none`. Personal-account repos already default to read-only. — https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax , https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository
- **Pin actions.** Use a full commit SHA, or the workflow lockfile `.github/workflows/actions.lock` (generally available since 2026-10-28; GitHub says it "supersedes SHA pinning"). It is generated by the `gh actions-lock` CLI extension, which has to be installed first; see [affected-only.md](affected-only.md) for caveats. — https://docs.github.com/en/actions/reference/security/secure-use , https://blog.github.com/changelog/2026-10-28-github-actions-workflow-lockfiles-are-generally-available/
- **Don't interpolate `${{ github.event.* }}` into `run:`.** Pass it through `env:` instead. The Ultralytics (2024) and nx "s1ngularity" (2025) compromises both started with this kind of injection. — https://docs.github.com/en/actions/reference/security/secure-use , https://snyk.io/blog/ultralytics-ai-pwn-request-supply-chain-attack/ , https://github.com/nrwl/nx/security/advisories/GHSA-cxm3-wv7p-598c
- **Lint workflows.** `zizmor` covers dangerous triggers, template injection, excessive permissions, unpinned uses, persisted checkout credentials and cache poisoning. `actionlint` handles syntax and runner labels. Declare custom labels in `.github/actionlint.yaml`. — https://docs.zizmor.sh/audits/ , https://github.com/rhysd/actionlint/blob/main/docs/config.md
- **StepSecurity Harden-Runner** does nothing on self-hosted runners unless you have an Enterprise subscription. — https://github.com/step-security/harden-runner

```yaml
permissions: {}
jobs:
  build:
    runs-on: [self-hosted, linux]
    permissions: { contents: read }
    steps:
      - uses: actions/checkout@<full-sha>   # v7.x
        with: { persist-credentials: false }
  deploy:
    needs: build
    runs-on: ubuntu-latest                  # GitHub-hosted for secrets
    permissions: { contents: read, id-token: write }
```

## 5. Operate it

- **Updates.** Runners auto-update by default. If you turn that off (myoung34 `DISABLE_AUTO_UPDATE`), you must update "within 63 days" of a new release, or jobs stop being assigned. Critical security updates block jobs immediately. — https://docs.github.com/en/actions/reference/runners/self-hosted-runners
- **Watch for rogue runners.** Look for unexpected entries in Settings → Actions → Runners, the audit-log event `repo.register_self_hosted_runner`, and processes with `RUNNER_TRACKING_ID=0`. — https://www.sysdig.com/blog/how-threat-actors-are-using-self-hosted-github-actions-runners-as-backdoors
- **Disk space.** `docker system prune` keeps volumes unless you pass `--volumes`, and keeps tagged images unless you pass `-a`. `--filter until=` limits pruning by age. Cap Docker log size too (see [logs-and-cache-limits.md](logs-and-cache-limits.md)). — https://docs.docker.com/engine/manage-resources/pruning/
- **Storage reliability.** USB-attached disks under sustained I/O are a known source of UAS resets. The usual causes are an underpowered enclosure or a weak bridge chip. One workaround is `usb-storage.quirks=VID:PID:u`, which trades speed for stability. No authoritative study exists; the evidence is bug reports. — https://bugs.launchpad.net/ubuntu/+source/linux/+bug/1789589 , https://raw.githubusercontent.com/torvalds/linux/master/Documentation/admin-guide/kernel-parameters.txt
- **Flushes and power loss.** If a device doesn't honour write flushes, a crash or power cut can leave btrfs "in an inconsistent state". — https://btrfs.readthedocs.io/en/latest/Hardware.html
- **Engineering time is part of the cost.** Blacksmith's self-hosting worksheet suggests logging hours on images, capacity, debugging and on-call for a month. It is a vendor framing but a useful exercise. — https://www.blacksmith.sh/blog/self-hosted-github-actions-cost-worksheet
