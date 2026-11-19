Every workflow and both composite actions drive CMake through `CMakePresets.json`. This page is the
contract: which names are expected, by whom, and what each has to turn on.

## What the workflows expect

| Preset | Expected by | Has to |
|---|---|---|
| `gcc-sanitize`, `clang-sanitize` | [`sanitizers.yml`](Sanitizers-Workflow) | reach `copa_setup_sanitizers` with `ENABLE_ASAN` and `ENABLE_UBSAN` |
| `gcc-coverage` | [`coverage.yml`](Coverage-Workflow), [`documentation.yml`](Documentation-Workflow) with `coverage: true` | reach `copa_setup_coverage`, in `Debug` |
| `clang-compile-cost` | [`compile-cost.yml`](Compile-Cost-Workflow), unless `preset` says otherwise | reach `copa_setup_compile_cost`, configured like the rest of the CI |
| whatever the matrices name | [`matrix.yml`](Matrix-Workflow), reading your `.github/matrices/*.yml` | exist as both a configure and a build preset |

`documentation.yml`, `integration.yml` and `package-standalone.yml` use no preset: they configure with
`-D<PROJECT>_BUILD_TEST=OFF` and build one target.

## What the scaffolder writes

The template carries twenty-five configure presets, and [`tools/new-project.py`](Starting-A-Project)
keeps the groups asked for, hidden ones always included:

| Group | Presets |
|---|---|
| `native` | `gcc`, `clang`, `clang-macos`, `msvc`, `clangcl`, and `gcc-sanitize`, `gcc-coverage`, `clang-sanitize`, `clang-coverage` |
| `cross` | `gcc-aarch64`, `gcc-aarch64-sve`, `gcc-aarch64-sve2`, `gcc-ppc64`, `wasm`, `rvv128` |
| `cuda` | `nvcc`, `clang-cuda` |
| `intel` | `icpx`, `icpx-sycl` |

They inherit from a few hidden ones that carry what every build shares:

- `base`: `<PROJECT>_BUILD_TEST=ON`, `Debug;Release` as the configuration types, module scanning off
- `unix-base`, `windows-base`, `nvidia-base`: the platform, the CUDA compiler for the last
- `sanitize`: `<PROJECT>_ENABLE_SANITIZERS=ON`, mixed into `gcc-sanitize` and `clang-sanitize`
- `coverage`: `<PROJECT>_ENABLE_COVERAGE=ON` and `Debug`, mixed into the two `-coverage` presets

A cross preset names a toolchain file under `test/toolchain/`, which the scaffolder writes only when
the preset is kept, and which needs the [image](Reusable-Workflows#what-they-share) or something
carrying the same toolchains.

On `main` only, `gcc` and `clang` set `CMAKE_CXX_COMPILER` to `g++` and `clang++` rather than naming a
toolchain file. `wasm` and `rvv128` run their tests through `run_wasm.sh` and `run_rvv128.sh` beside
their toolchain file, which the scaffolder writes with it.

`clang-compile-cost` is **not** written by the scaffolder. Add it when you adopt the measurement, as
`clang` plus an option reaching `copa_setup_compile_cost`, the way `sanitize` and `coverage` are mixed
in:

```json
{ "name": "compile-cost", "hidden": true, "cacheVariables": { "MYLIB_COMPILE_COST": "ON" } },
{ "name": "clang-compile-cost", "inherits": ["clang", "compile-cost"] }
```

## The one rule

A preset is the whole configuration, not a compiler name. The measurement pages say why in numbers:
naming the compiler alone left `CMAKE_CXX_FLAGS` empty in one project, dropped a define every other job
carried, and six units out of seven hundred were enough to exhaust a runner that builds all of them in
the hour. Whatever the CI configures with, the preset has to configure the same way.
