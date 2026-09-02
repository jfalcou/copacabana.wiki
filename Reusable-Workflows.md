# The reusable workflows

Called from your own `.github/workflows/`, they carry the steps; you keep the triggers and the
matrices.

```yaml
jobs:
  documentation:
    uses: jfalcou/copacabana/.github/workflows/documentation.yml@<sha> # v4
    with:
      project: mylib
```

Every one of them takes `image`, the **full container reference** to run in, defaulting to
`ghcr.io/jfalcou/compilers:v10`. Point it at your own image and nothing here cares:

```yaml
    with:
      project: mylib
      image: ghcr.io/acme/toolchain:2026.03
```

That image has to carry what the job needs — a compiler and CMake for all of them, Doxygen for
the documentation one, `gcovr` for coverage.

`project` is always the **lowercased** project name: CMake options are derived from it in upper
case, targets and paths in lower case.

| workflow | inputs | what it does |
|---|---|---|
| `documentation.yml` | `project`, `coverage` | builds `<project>-doxygen` and deploys to gh-pages |
| `integration.yml` | `project`, `cxx-compiler`, `cxx-flags` | checks the installed, FetchContent and CPM paths |
| `package-standalone.yml` | `project` | regenerates the single header and pushes the `standalone` branch |
| `sanitizers.yml` | `build-targets`, `test-targets` | ASan and UBSan, on gcc and clang |
| `coverage.yml` | `project`, `build-targets` | runs the coverage target and writes a job summary |

What each expects of your repository:

- **`documentation.yml`** — the `<PROJECT>_BUILD_DOCUMENTATION` option and the `<project>-doxygen`
  target, both of which `copa_setup_doxygen` gives you. With `coverage: true` it ships the
  coverage report alongside. Both have to reach gh-pages in a single deployment, or one wipes the
  other out, which is why coverage rides along here rather than deploying on its own.
- **`integration.yml`** — `test/integration/{install,fetch,cpm}-test/`, each a small project
  consuming yours that way.
- **`package-standalone.yml`** — a `<project>-standalone` target and a `standalone` branch.
- **`sanitizers.yml`** — the presets `gcc-sanitize` and `clang-sanitize`.
- **`coverage.yml`** — the preset `gcc-coverage` and the targets `copa_setup_coverage` generates.

**Pin by full commit SHA with the tag in a trailing comment**, not by tag. SonarCloud's
`githubactions:S7637` fails the quality gate on a `uses:` pinned to a tag from outside a trusted
organisation, and any external repository is outside. Add a `.github/dependabot.yml` for
the `github-actions` ecosystem so the SHA and its comment get maintained; pinning by SHA then
costs no more than pinning by tag.

**One trap when writing the integration tests.** Pin what your dependencies read inside those
`CMakeLists.txt`: `CPMAddPackage` carries `OPTIONS`, `FetchContent` carries nothing, so a bare
`FetchContent_MakeAvailable(dep)` leaves the dependency's own test suite registered in your
CTest, and the integration run turns into a full test run of everything you depend on.
