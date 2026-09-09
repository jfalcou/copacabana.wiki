Measures what every translation unit costs to compile, on a pull request and on `main`, so that the
two can be subtracted.

```yaml
on:
  push:         { branches: [main] }   # leaves the reference
  pull_request: { branches: [main] }   # reports the delta against it

jobs:
  compile-cost:
    uses: jfalcou/copacabana/.github/workflows/compile-cost.yml@<sha> # vN
    permissions:
      actions: read                    # reading the reference off another run
      contents: read
    with:
      project: mylib
```

**Inputs**

| Name | Default | Effect |
|---|---|---|
| `project` | required | lowercased project name, drives the report target |
| `preset` | `clang-compile-cost` | the configure and build preset, the one that turns the measurement on |
| `image` | `ghcr.io/jfalcou/compilers:v10` | container the measurement runs in |
| `jobs` | `2` | parallel compilations |
| `timeout` | `120` | minutes a job may take, on `main` and not in v8 yet |

**Expects**

- a preset turning on the option that reaches
  [`copa_setup_compile_cost`](Compile-Cost#copa_setup_compile_cost), and the
  `<project>-compile-cost-report` target it generates
- `permissions: actions: read` on the calling job

**Produces**

- a job summary with the count of units, the CPU in all, the heaviest unit, the median and the ninth
  decile of peak memory, and the three heaviest units of every module; on a pull request, what grew
  against `main` comes first
- on a push to `main`, a `<project>-compile-cost-reference` artifact holding
  `<project>-compile-cost.csv` and `<project>-compile-cost.md`, kept 90 days; on a pull request, a
  `<project>-compile-cost` artifact with the same two files, kept 14 days, named so that a file
  downloaded from a run says whose it is

**Notes**

- The reference is the artifact of the last successful run of the calling workflow on `main`. Until
  the first merge there is none, and the report says so and carries on without a delta.
- Reading an artifact off another run is outside the `contents` scope the token defaults to, hence
  `actions: read`. A called workflow gets no more than its caller grants, so the permission goes on
  your job, not here.
- The preset decides whether the figures mean anything. It has to configure the build the way the
  rest of your CI does, same toolchain, same ISA, same defines: a measurement that dropped a define
  the other jobs carry measures another library.
- `jobs` is 2 because that is what a 4 core, 15 GiB hosted runner carries for units peaking above
  3 GiB. Raise it only against a measurement, and never move the job to a shared machine: a peak
  recorded beside other builds belongs to them as much as to the code.
- Peak memory repeats to the megabyte across two runs of identical code, CPU time moves by a fifth.
  Read a memory delta as a signal and a time delta of that order as noise.
- The CSV a run attaches opens in `compile-cost.html`, published beside your documentation, with the
  reference in the second slot for the delta column.
