Runs the suite under ASan and UBSan, once on gcc and once on clang.

```yaml
jobs:
  sanitizers:
    uses: jfalcou/copacabana/.github/workflows/sanitizers.yml@<sha> # vN
    with:
      build-targets: mylib-test        # optional, the preset default target otherwise
      test-targets: unit               # optional, a ctest -R rule
```

**Inputs**

| Name | Default | Effect |
|---|---|---|
| `image` | `ghcr.io/jfalcou/compilers:v10` | container both jobs run in |
| `build-targets` | the preset's default | space-separated targets handed to `cmake --build` |
| `test-targets` | every registered test | a `ctest -R` rule selecting what to run |
| `timeout` | `120` | minutes a job may take, on `main` and not in v8 yet |

**Expects**

- the presets `gcc-sanitize` and `clang-sanitize`, each turning on the option that reaches
  [`copa_setup_sanitizers`](Sanitizers-And-Coverage#copa_setup_sanitizers) with `ENABLE_ASAN` and
  `ENABLE_UBSAN`

**Produces**

- two jobs, `gcc (ASan+UBSan)` and `clang (ASan+UBSan)`, each configuring its preset in `Debug`,
  building at `--parallel 2` and running `ctest -j 2 --output-on-failure`

**Notes**

- Debug is what the suite runs in here, so that a report names a line. The presets decide the
  rest, and a preset built for the sanitizers rather than for speed is the point.
- TSan and MSan are not run here: ASan combines with neither, and a job for each would double the
  matrix for what a project rarely needs on every pull request. Keep those in your own matrix.
