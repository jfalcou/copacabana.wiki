Builds the Doxygen site, reports what Doxygen said on a pull request, and deploys the site on a push or a dispatch.

```yaml
on:
  push:         { branches: [main] }   # builds and deploys
  pull_request: { branches: [main] }   # reports what Doxygen said, deploys nothing
  workflow_dispatch:                   # builds and deploys without a commit

permissions:
  contents: write                      # the deployment writes gh-pages

jobs:
  documentation:
    uses: jfalcou/copacabana/.github/workflows/documentation.yml@<sha> # vN
    with:
      project: mylib
      coverage: true                   # ship the coverage report alongside the pages
```

**Inputs**

| Name | Default | Effect |
|---|---|---|
| `project` | required | lowercased project name, drives the CMake options and the `<project>-doxygen` target |
| `image` | required | container the site is built in |
| `directory` | `.` | source directory of the CMake project, relative to the repository root |
| `deploy-options` | none | `-D` options separated by spaces, added to the configure of a deployment only |
| `coverage` | `false` | build the coverage report too and ship it under `coverage/` |
| `min-parsed-files` | `10` | fewest headers and Markdown pages read, each counted once, under which `Doxygen warnings` fails |
| `timeout` | `120` | minutes a job may take |

**Expects**

- the `<PROJECT>_BUILD_DOCUMENTATION` option and the `<project>-doxygen` target, both of which
  [`copa_setup_doxygen`](Documentation-And-Tooling#copa_setup_doxygen) gives you
- with `coverage: true`, the `gcc-coverage` preset and the targets
  [`copa_setup_coverage`](Sanitizers-And-Coverage#copa_setup_coverage) generates, both in the CMake
  project of the repository root, whatever `directory` is
- `permissions: contents: write` on the caller, for the deployment

**Produces**

- on a push or a dispatch, the site deployed to `gh-pages` from `build/doc` of the repository root,
  whatever `directory` is, with `coverage/index.html` and `coverage/badge.json` beside it when asked
  for. The badge is a [shields.io endpoint](https://shields.io/badges/endpoint-badge) carrying the
  line rate and a color from red to bright green
- on a pull request, a job named `Doxygen warnings` that fails when Doxygen warned, with one inline
  annotation per warning where Doxygen said it was, ten at most, which is the limit of GitHub, the
  first fifty lines in the job summary, and the whole log as a `doxygen-log` artifact kept seven days

**Notes**

- Deploying and reporting are two jobs, and a pull request only runs the second: a warning can never
  cost a deployment, and a deployment never hides a warning.
- A log that parsed fewer files than `min-parsed-files` fails the job as a run that did not happen.
  Reporting zero warnings from a Doxygen that read nothing would be a green light nobody earned.
  Raise the floor to what your tree actually holds.
- Two shapes of warning are read. The first names a file and a line, and is what the annotations
  are made of. The second is what Doxygen says about the configuration itself, an unknown tag, an
  unreadable input path, a file it cannot copy, written with nothing in front and sometimes glued to
  whatever it was printing. Both count.
- The annotations read `WARN_FORMAT` as `$file:$line: $text`, which is the default. A project
  overriding it still gets the summary, just not the annotations.
- Coverage rides along here rather than deploying on its own because both have to reach `gh-pages`
  in a single deployment, or one wipes the other out.
