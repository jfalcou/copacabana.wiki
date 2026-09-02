# The composite actions

For the workflows you keep yourself — the platform matrices — two actions wrap the preset dance:

```yaml
- uses: jfalcou/copacabana/.github/actions/config@<sha> # v4
  with:
    preset: ${{ matrix.compiler.preset }}
    config: ${{ matrix.options }}
    targets: mylib-test          # omit to build the preset default target

- uses: jfalcou/copacabana/.github/actions/test@<sha> # v4
  with:
    preset: ${{ matrix.compiler.preset }}
    config: ${{ matrix.options }}
    memcheck: true               # optional valgrind pass
```

`config` also takes `wrapper`, for a compiler wrapper such as `emcmake`, and `setup-script`, for
an environment script to source such as oneAPI's `setvars.sh`. `targets` is a space-separated
build target list on `config`, and a ctest `-R` filtering rule on `test`; both run everything
when left out. Neither assumes a container, so they work on any runner.

These are not used by the reusable workflows above, which inline their steps: a `uses: ./...`
reference resolves inside the checked-out tree, which belongs to the calling project rather than
to Copacabana.
