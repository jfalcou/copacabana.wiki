Regenerates the single-header form of the library and republishes it on the `standalone` branch.

```yaml
on:
  push: { branches: [main] }

permissions:
  contents: write                      # the push to the standalone branch
  pull-requests: write

jobs:
  standalone:
    uses: jfalcou/copacabana/.github/workflows/package-standalone.yml@<sha> # vN
    with:
      project: mylib
```

**Inputs**

| Name | Default | Effect |
|---|---|---|
| `project` | required | lowercased project name, drives the CMake options and names the header |
| `image` | `ghcr.io/jfalcou/compilers:v10` | container the header is generated in |
| `timeout` | `120` | minutes a job may take, on `main` and not in v8 yet |

**Expects**

- the `<project>-standalone` target, which
  [`copa_setup_standalone`](Packaging-And-Install#copa_setup_standalone) names by default, writing
  `build/<project>.hpp`
- a `standalone` branch that already exists; the workflow checks it out and commits onto it, it does
  not create it. Once, from a clean checkout:

  ```bash
  git checkout --orphan standalone
  git rm -rf --quiet .
  git commit --allow-empty -m "Standalone header"
  git push origin standalone
  ```
- `permissions: contents: write` and `pull-requests: write` on the caller

**Produces**

- one commit on `standalone` per run, `Latest <PROJECT> standalone`, carrying `<project>.hpp` at the
  root of the branch, pushed with the run's token

**Notes**

- The commit is made with `--allow-empty`, so a run whose header did not change still leaves a
  commit: the branch's history is the history of the runs, not of the header.
- The header is generated with tests and documentation off, so a project whose documentation or
  tests fail to configure still publishes.
- Call it on a push to `main` only. Calling it on a pull request would publish code under review.
- The scaffolder writes this call as `.github/workflows/standalone.yml`, and leaves it out with
  `--no-standalone`.
