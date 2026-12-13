For a matrix workflow you keep yourself, two actions wrap the preset dance. The hosted
[`matrix.yml`](Matrix-Workflow) does the same from a file of rows, and is the shorter way. These two
are for a job it does not cover.

```yaml
- uses: jfalcou/copacabana/.github/actions/config@<sha> # vN
  with:
    preset: ${{ matrix.compiler.preset }}
    config: ${{ matrix.options }}
    targets: mylib-test            # space-separated; omit to build the preset default
    cmake-args: -DCMAKE_CXX_COMPILER=g++-14   # appended to the configure, overriding the preset
    wrapper: emcmake               # a compiler wrapper to run cmake through
    setup-script: /opt/intel/oneapi/setvars.sh   # sourced before anything else

- uses: jfalcou/copacabana/.github/actions/test@<sha> # vN
  with:
    preset: ${{ matrix.compiler.preset }}
    config: ${{ matrix.options }}
    targets: unit                  # a ctest -R filter here; omit to run everything
    memcheck: true                 # a valgrind pass over the same tests
```

`targets` reads differently in each: a build target list for `config`, a `ctest -R` rule for `test`.

Neither action assumes a container: the job around them declares one, or none. The matrices in the
scaffolded template put the image in the matrix row, so a line can ask for a different one:

```yaml
    runs-on: ubuntu-latest
    container:
      image: ghcr.io/jfalcou/compilers:${{ matrix.compiler.image }}
    strategy:
      matrix:
        compiler:
          - { name: "gcc"      , preset: "gcc"         , image: "v11" }
          - { name: "aarch64"  , preset: "gcc-aarch64" , image: "v11" }
```

That image is the one the [reusable workflows](Reusable-Workflows#common-inputs) name as an example,
and what it carries is listed there. A preset naming a cross toolchain needs it, or something carrying the
same. `gcc` and `clang` alone run on a bare `ubuntu-latest`.

The [reusable workflows](Reusable-Workflows) do not use these, and inline their steps instead: a
`uses: ./...` reference resolves inside the checked-out tree, which belongs to the calling project
rather than to Copacabana.

Two more actions have their own page: [`ci-cycle`](CI-Cycle-Action) reports the CI cycle of a commit on its
pull request, and [`image`](Image-Action) publishes the Docker image of a project.
