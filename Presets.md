Every workflow and both composite actions drive CMake through `CMakePresets.json`. They expect presets
by name, each with what it has to turn on.

## Presets the workflows expect

| Preset | Expected by | Has to |
|---|---|---|
| `gcc-sanitize`, `clang-sanitize` | [`sanitizers.yml`](Sanitizers-Workflow) | reach `copa_setup_sanitizers` with `ENABLE_ASAN` and `ENABLE_UBSAN` |
| `gcc-coverage` | [`coverage.yml`](Coverage-Workflow), [`documentation.yml`](Documentation-Workflow) with `coverage: true` | reach `copa_setup_coverage`, in `Debug` |
| `clang-compile-cost` | [`compile-cost.yml`](Compile-Cost-Workflow), unless `preset` says otherwise | reach `copa_setup_compile_cost`, configured like the rest of the CI |
| whatever the matrices name | [`matrix.yml`](Matrix-Workflow), reading your `.github/matrices/*.yml` | exist as both a configure and a build preset |
| whatever the matrices name | [`architectures.yml`](Architectures-Workflow), reading the same files | exist as a configure preset |

`documentation.yml`, `integration.yml` and `package-standalone.yml` use no preset: they configure with
`-D<PROJECT>_BUILD_TEST=OFF` and build one target.

## Presets the scaffolder writes

The template carries twenty-seven configure presets, and [`tools/new-project.py`](Starting-A-Project)
keeps the groups asked for, hidden ones always included:

| Group | Presets |
|---|---|
| `native` | `gcc`, `clang`, `clang-macos`, `msvc`, `clangcl`, `gcc-sanitize`, `gcc-coverage`, `clang-sanitize`, `clang-coverage`, and `clang-compile-cost` |
| `cross` | `gcc-aarch64`, `gcc-aarch64-sve`, `gcc-aarch64-sve2`, `gcc-ppc64`, `wasm`, `rvv128` |
| `cuda` | `nvcc`, `clang-cuda` |
| `intel` | `icpx`, `icpx-sycl` |

They inherit from a few hidden ones that carry what every build shares:

- `base`: `<PROJECT>_BUILD_TEST=ON`, `Debug;Release` as the configuration types, module scanning off
- `unix-base`, `windows-base`, `nvidia-base`: the platform, the CUDA compiler for the last
- `sanitize`: `<PROJECT>_ENABLE_SANITIZERS=ON`, mixed into `gcc-sanitize` and `clang-sanitize`
- `coverage`: `<PROJECT>_ENABLE_COVERAGE=ON` and `Debug`, mixed into the two `-coverage` presets
- `compile-cost`: `<PROJECT>_COMPILE_COST=ON`, mixed into `clang-compile-cost`

A cross preset names a toolchain file under `test/toolchain/`, which the scaffolder writes only when
the preset is kept, and which needs the [image](Reusable-Workflows#common-inputs) or something
carrying the same toolchains.

The presets `gcc` and `clang` set `CMAKE_CXX_COMPILER` to `g++` and `clang++` rather than naming a
toolchain file. `wasm` and `rvv128` run their tests through `run_wasm.sh` and `run_rvv128.sh` beside
their toolchain file, which the scaffolder writes with it.

A project scaffolded before v10 lacks the two compile cost presets, and can add them:

```json
{ "name": "compile-cost", "hidden": true, "cacheVariables": { "MYLIB_COMPILE_COST": "ON" } },
{ "name": "clang-compile-cost", "inherits": ["clang", "compile-cost"] }
```

## Single rule

A preset is the whole configuration, not a compiler name. The measurement pages say why in numbers:
naming the compiler alone left `CMAKE_CXX_FLAGS` empty in one project, dropped a define every other job
carried, and six units out of seven hundred were enough to exhaust a runner that builds all of them in
the hour. Whatever the CI configures with, the preset has to configure the same way.
