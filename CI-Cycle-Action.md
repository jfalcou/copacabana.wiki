Reports the CI cycle of a commit on its pull request, once every unit workflow of the commit has ended.

This action is on `main` and not in v8 yet.

```yaml
name: CI Cycle
on:
  workflow_run:
    workflows: [Unit Tests]
    types: [completed]

concurrency:
  group: ci-cycle-${{ github.event.workflow_run.head_sha }}
  cancel-in-progress: true

permissions:
  actions: read
  contents: write
  pull-requests: write

jobs:
  cycle:
    if: github.event.workflow_run.conclusion != 'cancelled'
    runs-on: ubuntu-latest
    steps:
      - uses: jfalcou/copacabana/.github/actions/ci-cycle@<sha> # vN
        with:
          sha: ${{ github.event.workflow_run.head_sha }}
          pr: ${{ github.event.workflow_run.pull_requests[0].number }}
```

**Inputs**

| Name | Default | Effect |
|---|---|---|
| `sha` | required | commit whose cycle is reported |
| `pr` | empty | pull request the report comments, none when empty |
| `workflow` | `Unit Tests` | text the name of every unit workflow contains |
| `token` | `github.token` | token reading the runs, pushing the chart, and writing the comment |

**Produces**

- a job summary: wall time of the cycle, from its first unit job to its last, and end and longest job of
  each unit workflow
- a chart of every job grouped by runner, `<sha>.svg` in the `ci-cycle` branch of the project, and
  `<sha>-rerun-<k>.svg` for the k-th rerun
- a comment on the pull request, with a table of the same figures and the chart of each cycle

**Notes**

- The trigger is kept in the project, since `workflow_run` names the project's workflows.
- `workflow_run` is read from the default branch alone, so a caller added in a pull request
  reports nothing before its merge.
- Each unit workflow that ends starts the caller, and the report is written by the run after the last
  of them.
- If a newer push cancelled a run of the cycle, the cycle has no report.
- A rerun is a cycle of its own, reported after the original cycle, which keeps its figures.
- Reruns that overlap in time form one rerun.
- The jobs a partial rerun carries over count in the cycle they ran in.
- Every later report edits the comment, whose image links go through the `ci-cycle` commit holding each
  chart, so a report after a rerun changes those URLs.
- The comment names each workflow by what follows the `workflow` text in its name, `x86` for
  `EVE - Unit Tests x86`.
- If the job container has no `gh`, as with the `compilers` images, the action fetches it into
  `/usr/local`, and the container must run as root, `options: -u root`.
- With a `workflow_dispatch` trigger declaring `sha` and `pr` inputs, the caller reports a cycle again,
  passing `github.event.workflow_run.head_sha || inputs.sha` as `sha`, and the same for `pr`.
- `tools/ci_cycle.py kumi 160 --svg cycle.svg` prints the cycle of a pull request and draws its chart,
  with an authenticated `gh` and Python 3.10.
