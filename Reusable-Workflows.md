Called from your own `.github/workflows/`, they carry the steps; you keep the triggers and the
matrices.

```yaml
jobs:
  documentation:
    uses: jfalcou/copacabana/.github/workflows/documentation.yml@<sha> # v6
    with:
      project: mylib                          # lowercased, always
      image: ghcr.io/acme/toolchain:2026.03   # defaults to ghcr.io/jfalcou/compilers:v10
      coverage: true                          # ship the coverage report alongside the pages
      min-parsed-files: 40                    # a run parsing fewer than this proves nothing

  precommit:
    name: Meta Checks
    uses: jfalcou/copacabana/.github/workflows/precommit.yml@<sha> # v6
```

`project` is lowercased because CMake options are derived from it in upper case, targets and paths
in lower.

`image` is a full container reference, defaulting to `ghcr.io/jfalcou/compilers:v10` from
[jfalcou/compilers](https://github.com/jfalcou/compilers), which carries:

- GCC 14, Clang 19 and 20
- cross toolchains for aarch64, armhf, powerpc64le and riscv64, with QEMU to run what they build
- Emscripten, for WebAssembly
- CMake, Ninja, Doxygen and `gcovr`

Point the input at your own and nothing here cares, as long as it carries what the job needs:

- a compiler and CMake, for all of them
- Doxygen, for `documentation.yml`
- `gcovr`, for `coverage.yml`

All but `precommit.yml`, which runs on a bare runner, take `image`. Beyond that:

| workflow | its own inputs | what it does |
|---|---|---|
| `documentation.yml` | `project`, `coverage`, `min-parsed-files` | builds `<project>-doxygen`, reports what Doxygen said, deploys to gh-pages |
| `integration.yml` | `project`, `cxx-compiler`, `cxx-flags` | checks the installed, FetchContent and CPM paths |
| `package-standalone.yml` | `project` | regenerates the single header and pushes the `standalone` branch |
| `sanitizers.yml` | `build-targets`, `test-targets` | ASan and UBSan, on gcc and clang |
| `coverage.yml` | `project`, `build-targets` | runs the coverage target and writes a job summary |
| `precommit.yml` | `python-version`, `pre-commit-version` | runs your hooks over every file |
| `compile-cost.yml` | `project`, `preset`, `jobs` | measures what every unit costs to compile, and the delta against `main` |

What each expects of your repository:

- **`documentation.yml`**: the `<PROJECT>_BUILD_DOCUMENTATION` option and the `<project>-doxygen`
  target, both of which `copa_setup_doxygen` gives you. With `coverage: true` it ships the
  coverage report alongside. Both have to reach gh-pages in a single deployment, or one wipes the
  other out, which is why coverage rides along here rather than deploying on its own.
- **`integration.yml`**: `test/integration/{install,fetch,cpm}-test/`, each a small project
  consuming yours that way.
- **`package-standalone.yml`**: a `<project>-standalone` target and a `standalone` branch.
- **`sanitizers.yml`**: the presets `gcc-sanitize` and `clang-sanitize`.
- **`coverage.yml`**: the preset `gcc-coverage` and the targets `copa_setup_coverage` generates.
- **`compile-cost.yml`**: a preset turning the measurement on, `clang-compile-cost` unless `preset`
  says otherwise, the targets `copa_setup_compile_cost` generates, and `permissions: actions: read`
  on the calling job. A push to `main` leaves the reference, kept 90 days; a pull request downloads it
  and reports the delta in its job summary. Reading an artifact off another run is outside the
  `contents` scope the token defaults to, and a called workflow gets no more than its caller grants.
  The preset decides whether the figures mean anything: it has to configure the build the way the
  rest of the CI does, same toolchain, same ISA, same defines. `jobs` defaults to 2, which is what a
  4 core, 15 GiB hosted runner carries for units peaking above 3 GiB.

**Pin by full commit SHA with the tag in a trailing comment**, not by tag. SonarCloud's
`githubactions:S7637` fails the quality gate on a `uses:` pinned to a tag from outside a trusted
organisation, and any external repository is outside. Add a `.github/dependabot.yml` for
the `github-actions` ecosystem so the SHA and its comment get maintained; pinning by SHA then
costs no more than pinning by tag.

**One trap when writing the integration tests.** Pin what your dependencies read inside those
`CMakeLists.txt`: `CPMAddPackage` carries `OPTIONS`, `FetchContent` carries nothing, so a bare
`FetchContent_MakeAvailable(dep)` leaves the dependency's own test suite registered in your
CTest, and the integration run turns into a full test run of everything you depend on.
