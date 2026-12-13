`tools/new-project.py` writes a repository that copacabana builds, tests, documents, and packages.

The tree is a copy of `tools/template`, a working project named `sample`.

A copacabana job scaffolds, configures, and builds a project from this template, so a change that breaks the template
fails CI.

## Synopsis

```bash
tools/new-project.py <directory> --remote <url> [--name <id>] [--brief <text>] [--presets <list>] [--no-standalone]
                     [--copacabana-ref <sha>]
tools/new-project.py <directory> --config <file>
```

## Arguments

| Option | Default | Effect |
|---|---|---|
| `--remote <url>` | required | repository URL, which selects the continuous integration |
| `--name <id>` | directory name | project name, an identifier |
| `--brief <text>` | `A C++20 library` | project description, written to its pages and its README |
| `--presets <list>` | `native` | comma-separated groups and presets, see [Presets](Presets) |
| `--no-standalone` | standalone on | no single-header target and no publisher, for a library that cannot be flattened into one header |
| `--copacabana-ref <sha>` | head of copacabana's `main` | full SHA of the copacabana commit that both pins reference |
| `--config <file>` | none | JSON file of options |

### Remote

`--remote` has no default (a guessed URL would put another account into generated documentation, CI, and README
files).

The remote must be an `https` URL. A trailing `.git` is dropped, since the integration tests append their own.

The URL host selects which continuous integration is generated:

- `github.com`: GitHub Actions workflows
- a host whose name contains `gitlab`: a `.gitlab-ci.yml`
- another host: none

### Name

The project name is used as namespace, CMake target name, and option prefix, so it must be an identifier (lowercase
letters, digits, underscores, starting with a letter) of 50 characters at most.

Longer names produce longer CMake lines, which cmake-format can wrap during scaffolding if installed. Without
cmake-format, wrapping happens at the first `pre-commit run`. The second run passes once these changes are staged.

### Directory

The directory can be absent or empty. A project scaffolded to `.` is named after the current directory.

### Copacabana commit

If `git ls-remote` returns no head within 60 seconds, both pins are set to the commit of the checkout running the
script. Outside a checkout, the script exits with an error.

### Configuration file

A configuration file is a JSON object holding options by name, with presets given as an array.

Options from the file apply wherever the command line omits them. An unknown key is an error.

## Presets

Each value of `--presets` can be a group or an individual preset:

| Group | Presets |
|---|---|
| `native` | `gcc`, `clang`, `clang-macos`, `msvc`, `clangcl`, the `-sanitize` and `-coverage` variants of the first two, and `clang-compile-cost` |
| `cross` | `gcc-aarch64`, `gcc-aarch64-sve`, `gcc-aarch64-sve2`, `gcc-ppc64`, `wasm`, `rvv128` |
| `cuda` | `nvcc`, `clang-cuda` |
| `intel` | `icpx`, `icpx-sycl` |

An unknown name is an error, and nothing is written.

`CMakePresets.json` contains selected presets, the presets they inherit from, and the hidden ones.

Matrix rows and toolchain files are written for selected presets only, with the script through which a toolchain runs
the tests. A matrix file left without rows is not written, nor is the job reading it.

A job that calls a shared copacabana workflow is written only if every preset of that workflow is selected:

- the sanitizer job needs `gcc-sanitize` and `clang-sanitize`
- the coverage job needs `gcc-coverage`, as does the coverage of the documentation

## Examples

### GitHub project

Native presets and the standalone header:

```bash
tools/new-project.py ~/dev/mylib --remote https://github.com/owner/mylib --brief "A matrix library"
```

### GitLab project

Cross-compilation presets, without the standalone header:

```bash
tools/new-project.py ~/dev/mylib --remote https://gitlab.example.org/team/mylib --presets cross --no-standalone
```

### Name distinct from the directory

Native presets plus `nvcc`, for a project named `mylib` in the directory `mylib-repo`:

```bash
tools/new-project.py ~/dev/mylib-repo --name mylib --remote https://github.com/owner/mylib --presets native,nvcc
```

### Options from a file

The GitLab project above, from a configuration file:

```json
{ "name": "mylib", "remote": "https://gitlab.example.org/team/mylib", "standalone": false, "presets": ["cross"] }
```

```bash
tools/new-project.py ~/dev/mylib --config mylib.json
```

## Files written for the CI

For GitHub, the scaffold writes five workflows to `.github/workflows/`:

- `ci.yml`, with the gate and the matrices, for each pull request, every night, and at each dispatch:
  - [hosted pre-commit](Precommit-Workflow) checks, named `Meta Checks`
  - a job that generates the standalone header and compiles against it
  - [sanitizer](Sanitizers-Workflow) and [coverage](Coverage-Workflow) jobs
  - three [hosted matrix](Matrix-Workflow) calls, for the rows of each platform in `.github/matrices/linux.yml`,
    `macos.yml`, and `windows.yml`, which start once the pre-commit, standalone, and sanitizer jobs pass. The row `gcc16`
    of `linux.yml` is the `gcc` preset with `args: "-DCMAKE_CXX_COMPILER=g++-16"`.
- `documentation.yml`, calling the [hosted documentation workflow](Documentation-Workflow) with coverage enabled
- `compile-cost.yml`, calling the [hosted compile cost workflow](Compile-Cost-Workflow) with `clang-compile-cost`
- `integration.yml`, calling the [hosted integration tests](Integration-Workflow) at each push to `main`, with the job
  [`external-dependencies`](Project-Anatomy#dependencies-from-the-environment), which configures the project with the
  dependencies installed in the environment
- `package-standalone.yml`, calling the [hosted publisher](Standalone-Workflow) at each push to `main` (omitted with
  `--no-standalone`)

Dependabot updates the actions of other repositories and the pre-commit hooks every week. `.github/dependabot.yml`
excludes copacabana, whose [pins](#7-pins) move together.

The scaffold also writes the issue templates.

## First day

Scaffolding stops at the tree. Seven configuration steps follow, in this order.

### 1. First pull request

After the initial push, changes should go through pull requests, since pushes to `main` run no matrix.

### 2. Hooks

The hooks must be installed in the clone, since nothing else installs them.

```bash
pre-commit install
```

Until installation, each configure prints a banner, and commits made earlier fail the CI formatting check.

### 3. Standalone branch

The `standalone` branch must be created once, empty, if the standalone is kept, since the publisher commits to an
existing branch only. From a clean checkout:

```bash
git checkout --orphan standalone
git rm -rf --quiet .
git commit --allow-empty -m "Standalone header"
git push origin standalone
```

### 4. Pages

Pages must be enabled after the first push to `main`, with `gh-pages` as source.

Documentation deployment targets that branch, which exists after the first workflow run.

### 5. Ruleset

The ruleset of `main` should require pull requests, plus the checks by context: `Meta Checks / Pre-commit`, and the
matrix names `Linux`, `MacOS`, `Windows`.

Renaming a job changes that list (see [Troubleshooting](Troubleshooting)).

### 6. Card

`head.html` should be filled in beside the `Doxyfile`, and the card drawn, so that links to the pages unfurl into a
preview (see [Cards And Unfurling](Cards-And-Unfurling)).

### 7. Pins

Every `uses:` of the scaffold and the `GIT_TAG` of `CPMAddPackage(NAME COPACABANA ...)` in
`cmake/dependencies.cmake` must reference one commit.

Both pins move to each new copacabana commit in a single pull request, so that project CI runs against that commit
before the merge.
