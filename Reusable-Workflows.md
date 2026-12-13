Called from your own `.github/workflows/`, they carry the steps; you keep the triggers and the
matrices. One page per workflow, each with the call, its inputs, what it expects of your repository
and what it leaves behind.

| Workflow | Does | Page |
|---|---|---|
| `documentation.yml` | builds the Doxygen site, reports what Doxygen said on a pull request, deploys it on a push | [Documentation](Documentation-Workflow) |
| `integration.yml` | checks that the project is consumable installed, through FetchContent and through CPM | [Integration](Integration-Workflow) |
| `package-standalone.yml` | regenerates the single header and pushes it to the `standalone` branch | [Standalone](Standalone-Workflow) |
| `sanitizers.yml` | runs the suite under ASan and UBSan, on gcc and on clang | [Sanitizers](Sanitizers-Workflow) |
| `coverage.yml` | runs the suite under coverage and writes the rates in the job summary | [Coverage](Coverage-Workflow) |
| `precommit.yml` | runs your hooks over every file, on a bare runner | [Pre-commit](Precommit-Workflow) |
| `compile-cost.yml` | measures what every unit costs to compile, and the delta against `main` | [Compile Cost](Compile-Cost-Workflow) |
| `matrix.yml` | runs a platform matrix, the rows staying in a file of yours | [Matrix](Matrix-Workflow) |
| `architectures.yml` | runs platform matrices as one job per architecture, with one comment of results | [Architectures](Architectures-Workflow) |

## Common inputs

**`project` is lowercased**, always. CMake options are derived from it in upper case, `MYLIB_BUILD_TEST`,
and targets and paths in lower, `mylib-doxygen`, `build/mylib.hpp`.

**`image`** is a full container reference, required since v9, such as `ghcr.io/jfalcou/compilers:v11`
from [jfalcou/compilers](https://github.com/jfalcou/compilers), which carries:

- GCC 16, Clang 22
- cross toolchains for aarch64, armhf, powerpc64, powerpc64le and riscv64, with QEMU to run what
  they build
- Emscripten, for WebAssembly
- CMake, Ninja, Doxygen and `gcovr`

Point the input at your own and nothing here cares, as long as it carries what the job needs: a
compiler and CMake for all of them, Doxygen for the documentation, `gcovr` for the coverage. Only
`precommit.yml` takes no image, since it runs on a bare runner.

**A called workflow gets no more permissions than its caller grants.** Two of them need more than the
read-only default: the documentation deploys and the standalone pushes, both with `contents: write`,
and the compile cost reads an artifact off another run, with `actions: read`. Each page says what
to put on the calling job.

## Stacked pull requests

In a stack of pull requests, the workflows below do their work on the top one alone, whose branch contains the commits of
all the others. The label `ci:full` on a pull request gives it the full runs as well, from its next push.

- `architectures.yml`, `matrix.yml`, `precommit.yml`, and `sanitizers.yml` start their jobs and skip the steps, so that
  the contexts of a ruleset are reported.
- `compile-cost.yml`, `coverage.yml`, and the warnings job of `documentation.yml` are skipped.

## Pinning

**Pin by full commit SHA with the tag in a trailing comment**, not by tag:

```yaml
uses: jfalcou/copacabana/.github/workflows/coverage.yml@468da45ac73a026a4bca4510840ebe635aa66c2c # v6
```

`vN` in every example on these pages stands for the reference you pin. The scaffolder writes `main`,
which is what lets a change here be tried by the projects it serves before it is released; a project
that wants a fixed ground replaces it with a tag, and the shape of the line is the same either way.

That pin is one of two. The other is the `GIT_TAG` of `CPMAddPackage(NAME COPACABANA ...)` in your
`cmake/dependencies.cmake`. Keep the two on the same reference: a workflow written for one release
calling CMake functions of another is how they drift apart unnoticed.

Pinning by SHA rather than by tag has its own reason: SonarCloud's `githubactions:S7637` fails the
quality gate on a `uses:` pinned to a tag from outside a trusted organisation, and any external
repository is outside. A `.github/dependabot.yml` for the `github-actions` ecosystem then maintains
the SHA and the comment beside it.

## Place of the matrices

The platform matrices name your compilers, presets and images, and they stay in your repository,
as files under `.github/matrices/` that [`matrix.yml`](Matrix-Workflow) reads. A project keeping its
own matrix workflows instead has the two [composite actions](Composite-Actions), `config` and
`test`, for what every job of theirs shares.
