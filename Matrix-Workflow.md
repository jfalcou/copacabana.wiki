Runs a platform matrix, the rows staying in a file of your repository.

```yaml
jobs:
  linux:
    name: Linux
    needs: [precommit, sanitizers]
    uses: jfalcou/copacabana/.github/workflows/matrix.yml@<sha> # vN
    with:
      file: .github/matrices/linux.yml
```

**Inputs**

| Name | Default | Effect |
|---|---|---|
| `file` | required | the matrix file, relative to the root of your repository, YAML or JSON |

**The file**

| Key | Default | Effect |
|---|---|---|
| `rows` | required | the rows, one job each per configuration |
| `configs` | `[Debug, Release]` | the build configurations |
| `runs-on` | `ubuntu-latest` | the runner label |
| `image` | none | image tag for the rows naming none; with none at all, the job runs on the host |
| `registry` | `ghcr.io/jfalcou/compilers` | where an image tag is looked up |
| `container-options` | none | handed to docker, when there is a container |
| `build-targets` | the preset's default | space-separated targets handed to `cmake --build` |
| `test-targets` | every registered test | a `ctest -R` rule |
| `memcheck` | `false` | run the tests under valgrind as well |
| `directory` | the repository root | where the presets are, for a project whose `CMakePresets.json` sits deeper |

And a row:

| Key | Default | Effect |
|---|---|---|
| `preset` | required | the configure and build preset |
| `name` | the preset | what the job is called |
| `image` | the file's | its own image tag |
| `setup` | none | a script sourced before anything else, `/opt/intel/oneapi/setvars.sh` |
| `wrapper` | none | a wrapper cmake runs through, `emcmake` |
| `args` | none | extra configure arguments, appended after the preset; quotes are honoured, so `-G "Visual Studio 17 2022"` reaches cmake as one argument |
| `test` | `true` | `false` builds and stops, for executables made for another machine |
| `memcheck` | the file's | `false` keeps this row out of valgrind |

```yaml
runs-on: ubuntu-latest
memcheck: true
rows:
  - { name: "gcc"   , preset: "gcc"   , image: "v10" }
  - { name: "clang" , preset: "clang" , image: "v10" }
  - { name: "icpx"  , preset: "icpx"  , image: "sycl-v1", setup: "/opt/intel/oneapi/setvars.sh", memcheck: false }
  - { name: "wasm"  , preset: "wasm"  , image: "v10"    , wrapper: "emcmake" }
```

**Expects**

- every preset a row names, as both a configure and a build preset; see [Presets](Presets)
- the image, or something carrying the same toolchains, for a row naming a cross compiler

**Produces**

- a job per row and configuration, named `<name> (<config>)`, which with the calling job's name gives
  the context a ruleset requires: `Linux / gcc (Debug)`
- a first job, `Read <file>`, of a few seconds, which is what turns the file into the matrix

**Notes**

- `directory` and the quoting of `args` are on `main` and not in v7 yet. A caller needing them before
  the next tag pins the commit that carries them, `matrix.yml@<sha> # main`, never `@main` itself: a
  name outside your own organisation fails SonarCloud's `githubactions:S7637`, and a branch would
  change under the caller's feet. Dependabot will offer to move that pin to the next release, which is
  the moment to write `# vN` in the comment again.

- A reusable workflow takes no list as input, only strings, numbers and booleans. The matrix cannot be
  passed, so it is read: a first job checks the file out of your repository and hands the rows to the
  matrix job as outputs. That is why the rows keep the shape they always had, comments included,
  where passing them would have meant a JSON string.
- The steps are those of the [composite actions](Composite-Actions), inlined. A reusable workflow
  resolves a relative `uses:` in the caller's tree, and pinning its own repository from inside would
  name a release.
- Renaming a row renames its context. Reread the ruleset when you do; see
  [Troubleshooting](Troubleshooting).
- `args` is where a row that differs from its preset by a flag says so, `-DCMAKE_CXX_FLAGS=-stdlib=libc++`,
  rather than in a preset of its own.
- One file per platform is the natural cut, the runner and the image being per file, but nothing
  stops a file per anything: a single row for a job that only builds the documentation examples, a
  `configs: [Release]` file for the benchmarks.
