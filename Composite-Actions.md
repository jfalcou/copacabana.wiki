For the workflows you keep yourself — the platform matrices — two actions wrap the preset dance:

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
Neither action assumes a container, so both work on a bare runner.

These are not used by the reusable workflows above, which inline their steps: a `uses: ./...`
reference resolves inside the checked-out tree, which belongs to the calling project rather than
to Copacabana.
