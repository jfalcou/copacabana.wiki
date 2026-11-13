Everything copacabana adds to CMake, in five pages.

**[Packaging and install](Packaging-And-Install).**

- [`copa_project_version`](Packaging-And-Install#copa_project_version): version numbers, and where the project lives
- [`copa_add_option`](Packaging-And-Install#copa_add_option-and-copa_show_options): an option the summary cannot forget, and `copa_show_options` to print it
- [`copa_setup_install`](Packaging-And-Install#copa_setup_install): interface target, install rules, package config
- [`copa_setup_standalone`](Packaging-And-Install#copa_setup_standalone): flatten the library into one header
- [`copa_setup_cpack`](Packaging-And-Install#copa_setup_cpack): `.tar.gz`, `.deb` and `.rpm` packages

**[Test targets](Test-Targets).**

- [`copa_setup_test_targets`](Test-Targets#copa_setup_test_targets): declare the aggregate everything gathers under
- [`copa_glob_unit`](Test-Targets#copa_glob_unit): one executable per source file, from a glob
- [`copa_make_unit`](Test-Targets#copa_make_unit): the same, from an explicit list
- [`copa_make_single_unit`](Test-Targets#copa_make_single_unit): several sources into one executable
- [`copa_glob_failure_unit`](Test-Targets#copa_glob_failure_unit-and-copa_make_failure_unit): one test per source that has to be rejected, from a glob
- [`copa_make_failure_unit`](Test-Targets#copa_glob_failure_unit-and-copa_make_failure_unit): the same, for a named source

**[Sanitizers and coverage](Sanitizers-And-Coverage).**

- [`copa_setup_sanitizers`](Sanitizers-And-Coverage#copa_setup_sanitizers): ASan, UBSan, TSan, MSan
- [`copa_setup_coverage`](Sanitizers-And-Coverage#copa_setup_coverage): instrumentation, HTML report and JSON summary

**[Compile cost](Compile-Cost).**

- [`copa_setup_compile_cost`](Compile-Cost#copa_setup_compile_cost): peak memory and CPU time of every unit, with a delta
- [`copa_setup_time_trace`](Compile-Cost#copa_setup_time_trace): where that cost goes, by template and function
- [`copa_setup_heavy_pool`](Compile-Cost#copa_setup_heavy_pool): the heaviest units held in a Ninja pool, on `main` only

**[Documentation and tooling](Documentation-And-Tooling).**

- [`copa_setup_doxygen`](Documentation-And-Tooling#copa_setup_doxygen): documentation target, styled
- [`copa_setup_pch`](Documentation-And-Tooling#copa_setup_pch): precompiled header
- [`copa_setup_precommit_hooks`](Documentation-And-Tooling#copa_setup_precommit_hooks): install the git hooks

None of them is mandatory and none depends on the others being used, except for four orderings. Take
`copa_glob_unit` alone if that is all you want.

What is not listed here is internal. `copacabana/cmake/` defines a dozen more `copa_` functions and
macros, `copa_check_arguments`, `copa_aggregate_target`, `copa_sanitizer_flags`,
`copa_find_coverage_tools` and the `copa_doxygen_*` family among them; they are what the ones above
are made of, they can change without notice, and a trace naming one of them is a trace through a
function on this page.

## Shared behaviour

Every `copa_*` function refuses an argument it does not know, naming the function and what it was given:
a misspelled `DESTINATON` fails where it was written rather than taking a default in silence.

The ones that have something to say take `QUIET` to silence their own `message(STATUS ...)` lines:
`copa_project_version`, `copa_setup_doxygen`, `copa_setup_standalone`, `copa_setup_precommit_hooks`,
`copa_setup_cpack`, `copa_glob_unit`, `copa_make_unit` and the two failure-unit functions. The usual
idiom is to derive one variable from a project-wide option and pass it to all of them:

```cmake
if(NOT MYLIB_QUIET)
  set(QUIET_OPTION "")
else()
  set(QUIET_OPTION "QUIET")
endif()
```

## Ordering

Four calls depend on when they run, and the failure when they are wrong does not say so:

1. `copa_setup_test_targets()` **before** any `copa_glob_unit` / `copa_make_unit`.
2. `copa_setup_sanitizers()` **before** `add_subdirectory(test)`, so the units are created with the flags.
3. `copa_setup_coverage()` **after** `add_subdirectory(test)`, so the test targets it depends on exist.
4. `copa_setup_compile_cost()` and `copa_setup_time_trace()` **after** it as well, for the same reason.
