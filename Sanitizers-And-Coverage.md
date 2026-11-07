Instrumenting what the tests build, and reporting on what they reached.

Both attach their flags to an `INTERFACE` target rather than to the executables, so everything linking
against it is instrumented. Both take that target as their first argument, positionally.

## `copa_setup_sanitizers`

Adds the sanitizer flags to an interface target.

```cmake
copa_setup_sanitizers( <target> [ENABLE_ASAN] [ENABLE_UBSAN] [ENABLE_TSAN] [ENABLE_MSAN] )
```

**Parameters**

| Name | Default | Effect |
|---|---|---|
| `<target>` | required | the interface target carrying the flags |
| `ENABLE_ASAN` | off | `-fsanitize=address` |
| `ENABLE_UBSAN` | off | `-fsanitize=undefined` |
| `ENABLE_TSAN` | off | `-fsanitize=thread` |
| `ENABLE_MSAN` | off | `-fsanitize=memory` |

**Sets**

- the flags as `INTERFACE` compile and link options, so a unit linking the target is built and linked
  with them
- `/INCREMENTAL:NO` instead of the link flag under MSVC, which is what its ASan needs

**Notes**

- Attach it to the interface your test units already link against, and call it before the
  `add_subdirectory` that creates them, so they are created with the flags in place.
- ASan combines with neither TSan nor MSan. Either pairing stops the configure, rather than producing a
  binary that dies on its first allocation.
- MSan is only fully supported by Clang, and asking for it under GCC warns.
- MSVC takes ASan alone, and says so when asked for the other three. A compiler that is none of GCC,
  Clang or MSVC gets no flags and no complaint: the build stays valid, uninstrumented.

## `copa_setup_coverage`

Instruments a target and adds the targets that run the suite and report on it.

```cmake
copa_setup_coverage( <target> [PREFIX <name>] [FILTER <path>] [DEPENDS <target>] )
```

**Parameters**

| Name | Default | Effect |
|---|---|---|
| `<target>` | required | the interface target carrying the instrumentation |
| `PREFIX` | the lowercased project name | prefix of the generated targets |
| `FILTER` | `<source>/include/<prefix>/` | what to report on |
| `DEPENDS` | `<prefix>-test` | the target building the tests |

**Creates**

- `<prefix>-coverage`, which resets the counters then runs the suite through ctest
- `<prefix>-coverage-report`, which turns those counters into `coverage/index.html` and
  `coverage/summary.json` under the build tree

**Sets**

- `--coverage` as `INTERFACE` compile and link options, `-fprofile-update=atomic` as an `INTERFACE`
  compile option, and `-fprofile-abs-path` as well under GCC

**Requires**

- `gcovr`, and a `gcov` or `llvm-cov` whose major matches the compiler's

**Notes**

- Both requirements are checked at configure time, and each names the package to install. The pairing is
  the one that fails obscurely otherwise: `gcov-14` cannot read notes written by g++-15, and gcovr
  reports that as `could not infer a working directory`, naming neither the tool nor the version.
- gcovr 8 sums a header's lines once per translation unit including it instead of taking their union,
  which on a header-only template library reports totals larger than the files themselves. Configuring
  under it warns, and 7.x is what the numbers should come from.
- `-fprofile-abs-path` is not an optimisation. Without it GCC stores the notes' paths relative to the
  object file, gcov resolves none of the library headers, and for a header-only library that is the
  entire report.
- `-fprofile-update=atomic` makes every increment of a counter atomic. Without it, the threads of a test
  race on the counters, gcov reports negative hits ([GCC bug 68080](https://gcc.gnu.org/bugzilla/show_bug.cgi?id=68080)),
  and gcovr stops on the first one.
- The report covers the library rather than the tests exercising it, which is what `FILTER` selects.
  Its search path stays on this build tree, because `--root` alone lets gcovr wander into a sibling
  build made by another compiler, whose notes the local gcov refuses to read.
- It needs GCC or Clang. Any other compiler stops the configure rather than producing an empty report.
