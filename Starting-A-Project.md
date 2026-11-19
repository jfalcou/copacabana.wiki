`tools/new-project.py` writes a repository copacabana can build, test, document and package:

```bash
tools/new-project.py path/to/mylib --remote https://github.com/you/mylib --brief "What it does"
```

| Option | Default | Effect |
|---|---|---|
| `--remote <url>` | required | where the repository will live, an `https` url, which also decides which CI is written |
| `--name <id>` | the directory's name | the project's name, an identifier: lowercase, starting with a letter |
| `--brief <text>` | none | one line, and it reaches the pages and the README |
| `--presets <list>` | `native` | groups or names, comma-separated, see [Presets](Presets) |
| `--no-standalone` | standalone on | leave the single-header target and its publisher out |
| `--copacabana-ref <sha>` | the head of copacabana's `main` | the commit both pins of copacabana name, on `main` only |
| `--config <file>` | none | every option above, read from a JSON file, which the command line overrides |

Everything can come from a file instead:

```bash
tools/new-project.py path/to/mylib --config mylib.json
```

`--remote` has no default: where a repository will live is not something the script can work out, and
a guess would put someone else's account in the generated project's documentation, CI and README. It
also decides which continuous integration is written, GitHub Actions on GitHub, a `.gitlab-ci.yml` on
GitLab, none elsewhere. A trailing `.git` is dropped, since the integration tests append one.

`--presets` takes groups or individual names, comma-separated, rather than shipping the whole matrix to
a project that needs one row of it:

| group | presets |
|---|---|
| `native` | `gcc`, `clang`, `clang-macos`, `msvc`, `clangcl`, and the `-sanitize` and `-coverage` variants of the first two |
| `cross` | `gcc-aarch64`, `gcc-aarch64-sve`, `gcc-aarch64-sve2`, `gcc-ppc64`, `wasm`, `rvv128` |
| `cuda` | `nvcc`, `clang-cuda` |
| `intel` | `icpx`, `icpx-sycl` |

A name that is not a group is taken as a preset of its own, so `--presets native,nvcc` writes the native
row plus `nvcc`. A name that is neither stops the script. What lands in `CMakePresets.json` is what you
asked for, and the presets it inherits from. A shared workflow that builds with a preset left out is not
called: without `gcc-sanitize` and `clang-sanitize` there is no sanitizer job, and without `gcc-coverage`
no coverage job and no coverage on the pages.

`--no-standalone` leaves out the single-header target for a library that cannot be flattened into one.

The name reaches a namespace, a CMake target and an option prefix, so it has to be an identifier
everywhere: lowercase, starting with a letter. A long name lengthens the CMake lines. The script lays
them out with cmake-format when it is on the `PATH`, and otherwise the first `pre-commit run` does, the
next one passing once its changes are staged.

What it copies is `tools/template`, a working project named sample. A job in this repository scaffolds
one, configures it and builds what it declares, so the template cannot drift from what copacabana
expects without saying so.

## Files it writes for the CI

On GitHub, `.github/workflows/` holds:

- `ci.yml`, the gate and the matrices: the [hosted pre-commit](Precommit-Workflow) named `Meta Checks`,
  a job that generates the standalone header and compiles against it, the
  [sanitizers](Sanitizers-Workflow) and the [coverage](Coverage-Workflow), and then three calls to
  the [hosted matrix](Matrix-Workflow), which wait on the first three and read
  `.github/matrices/linux.yml`, `macos.yml` and `windows.yml`, the rows of each platform
- `documentation.yml`, calling the [hosted one](Documentation-Workflow) with `coverage: true`
- `integration.yml`, calling the [hosted one](Integration-Workflow) on a push to `main`, and, from
  `main`, the job [`external-dependencies`](Project-Anatomy#dependencies-from-the-environment), which
  configures with the dependencies taken from the environment
- `standalone.yml`, calling the [hosted publisher](Standalone-Workflow) on a push to `main`, left out
  with `--no-standalone`

plus `.github/dependabot.yml`, which keeps every `uses:` SHA and its `# vN` comment maintained, and the
issue templates. A preset left out takes its matrix rows and its toolchain file with it, and a matrix
file with no row left goes too, along with the job that read it.

On `main` only, `linux.yml` also holds a `gcc16` row, the `gcc` preset built with GCC 16, which
`.github/scripts/g++-16.sh` puts on the `PATH` as `g++`. A script goes when no file left names it, the
runner of a toolchain with its toolchain file and the setup of a row with its row.

## First day

The script stops at the tree. What follows is what a new repository still needs, in the order it
blocks:

1. **Push it**, and open the first pull request rather than pushing to `main`: the matrices only run
   on pull requests.
2. **Install the hooks** in your clone, `pre-commit install`. The configure prints a banner until you
   do, and nothing else installs them; commits made before that will be refused by the CI for
   formatting.
3. **Create the `standalone` branch**, once, empty, if you kept the standalone: the publisher commits
   onto it and does not create it. The command is on the [Standalone](Standalone-Workflow) page.
4. **Turn on Pages** after the first push to `main`, with `gh-pages` as the source: the documentation
   workflow deploys there and the branch exists once it has run.
5. **Write the ruleset** for `main`: require a pull request, and require the checks by their contexts,
   `Meta Checks / Pre-commit` and the names the matrices declare, `Linux`, `MacOS`, `Windows`. Reread
   that list whenever a job is renamed; see [Troubleshooting](Troubleshooting).
6. **Fill in `head.html`** beside the `Doxyfile` and draw the card, so that a link to the pages unfurls
   into something; see [Cards And Unfurling](Cards-And-Unfurling).
7. **Keep both pins on one commit**: every `uses:` the scaffold wrote, and the `GIT_TAG` of
   `CPMAddPackage(NAME COPACABANA ...)` in `cmake/dependencies.cmake`. On `main`, the scaffold writes
   the head of copacabana's `main` into both. A bot moving the two together in one pull request keeps the
   project current, its CI running on the change before it lands.
