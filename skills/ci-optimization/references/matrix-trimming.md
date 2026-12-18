# Matrix trimming

Every matrix cell is a separate job, and each job is rounded up to a whole
minute. "GitHub rounds the minutes and partial minutes each job uses up to
the nearest whole minute."
— https://docs.github.com/en/billing/reference/actions-runner-pricing

For example, a 3-OS × 3-version matrix is 9 jobs on every push. With
macOS at roughly 10× the Linux rate ($0.062 vs $0.006 per minute), each
macOS cell costs as much as about ten Linux cells.
— https://docs.github.com/en/billing/reference/actions-runner-pricing

## Techniques

| Technique | Saves | Costs / caveats |
|---|---|---|
| Run a small matrix on PRs and the full one on `main`, nightly or `merge_group` | Most of the matrix cost | Breakage on less common cells shows up later. — https://docs.github.com/en/actions/reference/workflows-and-actions/expressions |
| `exclude` combinations that don't matter, and use `include` to add a single extra cell | Cells | `include` is processed after `exclude`. — https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax |
| Keep `fail-fast: true` (the default) | Remaining cells after the first failure | You only see the first failure. — https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax |
| `max-parallel` | Doesn't reduce minutes. It limits how many cells run at once, for example to fit a small self-hosted pool | Longer wall time. — https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax |
| Run lint, format and typecheck once, not in every matrix cell | (cells − 1) × lint time | — |
| Merge tiny cells into a single job (loop inside one step) | Minute round-up per job | Logs are less readable. |
| Put macOS and Windows cells behind a label or a nightly schedule | Expensive OS minutes | — |

Limit: at most 256 jobs per matrix per run.
— https://docs.github.com/en/actions/reference/limits

## Dynamic matrix

```yaml
# Not run here; uses the documented fromJSON mechanism
jobs:
  plan:
    runs-on: ubuntu-latest
    outputs:
      matrix: ${{ steps.m.outputs.matrix }}
    steps:
      - id: m
        run: |
          if [ "${{ github.event_name }}" = "pull_request" ]; then
            echo 'matrix={"os":["ubuntu-24.04"],"node":[24]}' >> "$GITHUB_OUTPUT"
          else
            echo 'matrix={"os":["ubuntu-24.04","ubuntu-24.04-arm","macos-latest","windows-latest"],"node":[22,24]}' >> "$GITHUB_OUTPUT"
          fi
  test:
    needs: plan
    strategy:
      matrix: ${{ fromJSON(needs.plan.outputs.matrix) }}
    runs-on: ${{ matrix.os }}
    steps: [ { run: echo test } ]
```

Source for the `fromJSON` matrix pattern:
https://docs.github.com/en/actions/reference/workflows-and-actions/expressions

If matrix jobs are required checks, cells that disappear on PRs leave
pending checks. Use the gate-job pattern from
[affected-only.md](affected-only.md).
