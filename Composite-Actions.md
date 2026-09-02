For the workflows you keep yourself (the platform matrices) two actions wrap the preset dance:

```yaml
- uses: jfalcou/copacabana/.github/actions/config@<sha> # v6
  with:
    preset: ${{ matrix.compiler.preset }}
    config: ${{ matrix.options }}
    targets: mylib-test            # space-separated; omit to build the preset default
    cmake-args: -DCMAKE_CXX_COMPILER=g++-14   # appended to the configure, overriding the preset
    wrapper: emcmake               # a compiler wrapper to run cmake through
    setup-script: /opt/intel/oneapi/setvars.sh   # sourced before anything else

- uses: jfalcou/copacabana/.github/actions/test@<sha> # v6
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
          - { name: "gcc"      , preset: "gcc"         , image: "v10" }
          - { name: "aarch64"  , preset: "gcc-aarch64" , image: "v10" }
```

That image is [jfalcou/compilers](https://github.com/jfalcou/compilers), which carries:

- GCC 14, Clang 19 and 20
- cross toolchains for aarch64, armhf, powerpc64le and riscv64, with QEMU to run what they build
- Emscripten, for WebAssembly

A preset naming a cross toolchain needs it, or something carrying the same. `gcc` and `clang` alone run
on a bare `ubuntu-latest`.

The [reusable workflows](Reusable-Workflows) do not use these, and inline their steps instead: a
`uses: ./...` reference resolves inside the checked-out tree, which belongs to the calling project
rather than to Copacabana.
