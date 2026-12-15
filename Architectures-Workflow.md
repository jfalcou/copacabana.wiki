Runs platform matrices with a single job per architecture. Rows of an architecture are built and tested concurrently on
the same runner, and all results are written in a pull request comment.

```yaml
jobs:
  unit:
    name: Unit
    permissions:
      contents: read
      pull-requests: write
    uses: jfalcou/copacabana/.github/workflows/architectures.yml@<sha> # vN
    with:
      files: |
        .github/matrices/linux.yml
        .github/matrices/nvidia.yml
```

**Inputs**

| Name | Default | Effect |
|---|---|---|
| `files` | required | matrix files, relative to the repository root, each on its own line |
| `runs-on` | `ubuntu-latest` | runner of `Plan` and `Report`, as a label or as a JSON list of labels |

**The file**

Keys are those of a [matrix file](Matrix-Workflow), except `parallel`, which is ignored. Two keys are added:

| Key | Default | Effect |
|---|---|---|
| `slots` | number of cores of the runner | maximum number of concurrent processes in each job, over all its rows |
| `valgrind-job` | `true` | `false` runs valgrind after the tests, within the same job, instead of creating another job |

Two keys are also added to rows:

| Key | Default | Effect |
|---|---|---|
| `job` | file name, without its extension | name of the job that builds this row |
| `runs-on` | value given by the file | runner of this row |

Three jobs are created from the following `linux.yml`, named `linux`, `arm`, and `linux valgrind`:

```yaml
runs-on: [self-hosted, avx512]
image: v11
slots: 16
memcheck: true
build-targets: mylib-test
rows:
  - { name: "gcc"    , preset: "gcc"   }
  - { name: "clang"  , preset: "clang" }
  - { name: "aarch64", preset: "gcc-aarch64", job: "arm", runs-on: ubuntu-latest, memcheck: false }
```

**Expects**

- both permissions shown above, granted by the calling job
- a configure preset for each row. If `configs` contains several configurations, this preset must select a
  multi-config generator, for example `Ninja Multi-Config`.
- in the container image of each job, or on its runner if no image is given:
  - Python 3 and curl
  - CMake 3.29 or later
  - Ninja 1.13 or GNU make 4.4, or later versions
- on the runner of `Plan` and `Report`, Python 3 and curl, with either PyYAML or pip
- for self-hosted runners, a repository owned by the same user or organization as the called workflow, which is a
  [restriction of GitHub](https://docs.github.com/en/actions/reference/workflows-and-actions/reusing-workflow-configurations)

**Produces**

- jobs named after `job`, which run between `Plan` and `Report`. Rulesets can require contexts such as `Unit / linux` and
  `Unit / Report`, prefixed by the name of the calling job.
- additional jobs named `<job> valgrind`, for rows with `memcheck`, unless `valgrind-job` is `false`
- a comment on the pull request, replaced by each run, which contains:
  - the number of successful variants (each variant is a row in a given configuration)
  - a table per job, with rows as lines and configurations as columns
  - a list of distinct failures, each with affected variants, compiler or test output, and commands that reproduce it
- an identical report in the run summary
- an artifact `arch-job-<job>` per job, containing the log of each variant

**Notes**

- Each row is configured by `cmake --preset <preset> -B build/jobs/<row>`, then built and tested in that directory. Test
  presets are not read. In version 10.0.0, build presets are not read either, so targets must be given by
  `build-targets`. On `main`, a row without `build-targets` builds the targets of the build preset of its name.
- Processes are limited by a GNU make jobserver with `slots` tokens, shared by Ninja, make, and ctest.
- Rows of the same job share their source tree. If a build writes into its sources, `slots` must be `1`.
- Rows of the same job must have identical images and runners. Otherwise, `Plan` fails, and both values are printed.
- All files should be given in the same call, since another call would replace the comment.
- No comment is written for pull requests opened from forks, because their token is read-only. Results are still
  available in the run summary.
- Windows rows require [`matrix.yml`](Matrix-Workflow), since this jobserver is only available on POSIX systems.
- Jobs can be reproduced locally by `tools/arch_job.py` of copacabana, called from the root directory of a project:

```sh
<copacabana>/tools/arch_job.py run --file .github/matrices/linux.yml --job linux
```
