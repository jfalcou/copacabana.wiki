Runs the suite under coverage and writes the rates in the job summary.

```yaml
jobs:
  coverage:
    uses: jfalcou/copacabana/.github/workflows/coverage.yml@<sha> # vN
    with:
      project: mylib
      build-targets: mylib-test        # optional, the preset default target otherwise
```

**Inputs**

| Name | Default | Effect |
|---|---|---|
| `project` | required | lowercased project name, drives the report target and the header path |
| `image` | `ghcr.io/jfalcou/compilers:v10` | container the run happens in |
| `build-targets` | the preset's default | space-separated targets handed to `cmake --build` |
| `timeout` | `120` | minutes a job may take, on `main` and not in v8 yet |
| `runs-on` | `ubuntu-latest` | the runner label, or a JSON list of labels, on `main` and not in v8 yet |
| `parallel` | `2` | compilations the build runs at once, on `main` and not in v8 yet |

**Expects**

- the `gcc-coverage` preset, turning on the option that reaches
  [`copa_setup_coverage`](Sanitizers-And-Coverage#copa_setup_coverage), and the
  `<project>-coverage-report` target it generates

**Produces**

- a job summary with the line, function and branch rates of `include/<project>`, each with a bar,
  and a per-header breakdown folded under it, worst first
- a `coverage-report` artifact holding the HTML report gcovr wrote

**Notes**

- gcc only. The image pairs clang 19 with llvm-cov 20, and llvm-cov reads no notes written by another
  major; gcc and its gcov travel together.
- A metric a header has no instance of reads `n/a` rather than `0%`: a branchless header is not zero
  percent covered, it has nothing to say on that metric.
- To publish the report beside the documentation, ask the [documentation workflow](Documentation-Workflow)
  for `coverage: true` instead of deploying from here: both have to reach `gh-pages` in one
  deployment.
