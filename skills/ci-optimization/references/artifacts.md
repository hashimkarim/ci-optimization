# Artifact hygiene

Artifacts are the cheapest thing to fix and the easiest to get wrong on a
private repo. They share one small storage pool with GitHub Packages, and
running out of that pool can stop unrelated work, deploys included.

## How artifact storage is billed

- **Shared with Packages.** "The artifact storage amounts shown are **shared** with GitHub Packages." The cache is billed separately. — https://docs.github.com/en/billing/concepts/product-billing/github-actions
- **Included storage:** Free 500 MB, **Pro 1 GB**, Team 2 GB, Enterprise Cloud 50 GB. "GitHub Support cannot increase storage limits." — https://docs.github.com/en/actions/reference/limits
  - Inconsistency in GitHub's docs: the Packages billing page lists Pro storage as 2 GB, while the Actions page says 1 GB. Plan around 1 GB. — https://docs.github.com/en/billing/concepts/product-billing/github-packages
- **Public repos are free.** Artifact storage and standard-runner minutes cost nothing on public repos. — https://docs.github.com/en/billing/concepts/product-billing/github-actions
- **Storage is *billed* as accrued GB-hours.** "Storage charges accumulate throughout the month based on hourly usage, and your accrued storage charges reset to zero at the start of each billing cycle." Your bill "reflects the total storage used throughout the month, measured in GB-Hours". — https://docs.github.com/en/billing/concepts/product-billing/github-actions
- **Deleting artifacts doesn't undo what has already accrued.** "Deleting artifacts frees up space for current storage, but does not reduce your accrued storage usage." — https://docs.github.com/en/billing/concepts/product-billing/github-actions
- **Open question: what does the quota block check?** The docs don't say whether the block that stops uploads compares against current storage or accrued storage. After deleting artifacts, allow 6–12 hours for usage to be recalculated, and be prepared for the block to last longer than that. If it persists, check your budgets (see [billing-traps.md](billing-traps.md)).
- **Usage is recalculated with a lag:** "GitHub updates your artifact storage usage within 6 to 12 hours." — https://docs.github.com/en/billing/concepts/product-billing/github-actions
- **Without a payment method, usage stops at the quota:** "If your account does not have a valid payment method on file, usage is blocked once you use up your quota." Overage costs $0.25 per GB-month. — https://docs.github.com/en/billing/concepts/product-billing/github-actions
- **What failure looks like.** Upload jobs fail with "Artifact storage quota has been hit…". Community threads report that the error can last 12–36 hours after artifacts are deleted, and GitHub staff suggest a support ticket after 24 hours. These reports are anecdotal, not documented behavior. — https://github.com/orgs/community/discussions/162223 , https://github.com/orgs/community/discussions/169789
- **Logs don't count toward artifact storage.** "these files do not count towards the repository owner's artifact storage allowance". — https://docs.github.com/en/billing/concepts/product-billing/github-actions

### Worked example: a 1 GB pool is about two large builds

The figures below are my own arithmetic from the GB-hour rule above, not a quote.

- One 510 MB artifact kept for a whole 30-day month uses about 0.5 GB-month. Two of them use the entire Pro allowance.
- One 510 MB build a day kept for 7 days averages about 3.5 GB stored, so about 3.5 GB-months a month. That is 3.5× the quota.
- Suppose the same build were cut to about 60 MB (binary RPM only, no debuginfo or src.rpm) and kept for 3 days. This 60 MB is an illustration, not a measured size. It would average about 0.18 GB.

Retention and per-build size multiply each other. Fix both.

## Techniques

| Technique | Saves | Costs / caveats |
|---|---|---|
| Set `retention-days` on every upload | Storage that accrues at a rate proportional to retention | Old artifacts can't be downloaded after expiry, which includes test reports and crash dumps you may need for debugging. Match retention to how long someone really looks. Range is 1–90 (0 = repo default). — https://github.com/actions/upload-artifact |
| Lower the repo or account default retention | Covers workflows that forget `retention-days` | The new default doesn't apply to artifacts that already exist. Private repos allow 1–400 days. — https://docs.github.com/en/organizations/managing-organization-settings/configuring-the-retention-period-for-github-actions-artifacts-and-logs-in-your-organization |
| Upload only what the next job or a human actually needs | Storage | Needs a deliberate `path:` list. Watch out for `include-hidden-files` (default false). — https://github.com/actions/upload-artifact |
| Skip debug symbols and source packages in CI builds | Often most of the size (see the RPM section) | You lose post-mortem symbols. Keep them in a release flow if you need them. |
| `compression-level: 0` for files that are already compressed (`.rpm`, `.apk`, `.zst`) | Upload time | No size gain. "For large files that are not easily compressed, a value of `0` is recommended". — https://github.com/actions/upload-artifact |
| For *optional* intermediate data, rebuild instead of passing artifacts between jobs | Storage | Don't replace a **required** build output with a cache. Caches can be evicted at any time (LRU, or 7 days unused) and are best-effort. For required outputs, keep the artifact with `retention-days: 1`. — https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching |
| Publish keep-for-months builds as **GitHub Release assets** | Takes long-lived binaries out of the 1 GB pool. Release assets aren't listed in the artifacts/Packages billing docs; that they're free comes from GitHub's large-files page. | "We don't limit the total size of the binary files in the release or the bandwidth used to deliver them. However, each individual file must be smaller than 2 GiB." Releases are versioned objects, so you have to clean them up yourself. — https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github |
| Delete artifacts after a successful deploy (`DELETE /repos/{owner}/{repo}/actions/artifacts/{id}`, or `geekyeggo/delete-artifact`) | Current storage, from that point on | Doesn't refund storage already accrued. — https://docs.github.com/en/actions/how-tos/manage-workflow-runs/remove-workflow-artifacts |
| Deleting a workflow run deletes its artifacts | One-off cleanup | — https://docs.github.com/en/actions/concepts/workflows-and-actions/workflow-artifacts |

Other limits: v4+ artifacts are immutable (`overwrite: true` replaces the artifact under a new ID), and a single job can create at most 500 artifacts. — https://github.com/actions/upload-artifact

```yaml
# Not run here; shape per the upload-artifact README (v7 at time of writing)
- uses: actions/upload-artifact@v7
  with:
    name: rpms
    path: rpmbuild/RPMS/**/*.rpm      # binary RPMs only
    retention-days: 3
    compression-level: 0              # RPM payloads are already compressed
    if-no-files-found: error
```

## Skipping debug symbols and source packages

### Fedora RPMs

- `rpmbuild -bb` builds only the binary packages. `-ba` also writes the `.src.rpm`. — https://rpm-software-management.github.io/rpm/man/rpmbuild.1
- `--nodebuginfo` means "Do not generate debuginfo packages". A spec file can set `%global debug_package %{nil}` instead; Fedora asks for a comment explaining why. — https://rpm-software-management.github.io/rpm/man/rpmbuild.1 , https://fedoraproject.org/wiki/Packaging:Debuginfo
- Fedora's macros turn on `-debuginfo` and `-debugsource` subpackages by default (checked locally in `/usr/lib/rpm/redhat/macros`, RPM 6.0.2). With debuginfo turned off, binaries aren't split out, so strip them yourself if size matters. — https://fedoraproject.org/wiki/Packaging:Debuginfo

```bash
# CI build: binary RPMs only, no debuginfo/debugsource, no src.rpm (not run here)
rpmbuild -bb --nodebuginfo --define "_topdir $PWD/rpmbuild" app.spec
```

If you need symbols for releases, build them in the release workflow and
attach them to the GitHub Release, not to the per-PR artifact.

### Rust, Tauri and Android

- Since Rust 1.77, profiles that don't enable debuginfo strip it by default (`strip = "debuginfo"`). `strip = true` removes symbols as well. — https://blog.rust-lang.org/2024/03/21/Rust-1.77.0/ , https://doc.rust-lang.org/cargo/reference/profiles.html
- Tauri's size guide sets `strip = true`, `lto = true`, `codegen-units = 1` and `opt-level = "s"`. LTO and a single codegen unit slow down compilation, so use them for release builds only. — https://v2.tauri.app/concept/size/
- Android release builds strip native libraries by default. Symbols go into a separate `native-debug-symbols.zip` when `debugSymbolLevel` is set, so don't upload that zip in PR CI. — https://developer.android.com/build/include-native-symbols

## Artifacts you didn't ask for: Docker build records

`docker/build-push-action` uploads a build record (`*.dockerbuild`) as
an artifact on every build by default. It is kept for the repo's default
retention period unless you set otherwise. Each record is small, but the
artifacts show up in storage listings and count toward the pool.

```yaml
env:
  DOCKER_BUILD_RECORD_RETENTION_DAYS: 1   # or DOCKER_BUILD_RECORD_UPLOAD: false
```

`DOCKER_BUILD_SUMMARY: false` turns off the job summary as well.
— https://github.com/docker/build-push-action#environment-variables

## Packages share the pool, but container images don't count

The shared pool covers **non-container** GitHub Packages (npm, Maven,
NuGet, RubyGems) from private repos. Container images are exempt for now:
"Container image storage and bandwidth for the Container registry is
currently free. If you use Container registry, you'll be informed at least
one month in advance of any change to this policy."
— https://docs.github.com/en/billing/concepts/product-billing/github-packages

So Docker `type=registry` build caches on GHCR don't use up the artifact
quota today. They still need tag cleanup, and the exemption depends on a
policy that GitHub can change.
