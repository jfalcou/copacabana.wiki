Fifteen functions, covering four things a library ends up needing whatever it does.

Every `copa_*` function refuses an argument it does not know, naming the function and what it was given:
a misspelled `DESTINATON` fails where it was written rather than taking a default in silence.

**[Shipping it](#shipping-it).**

- [`copa_project_version`](#copa_project_version) — version numbers and the version file
- [`copa_setup_install`](#copa_setup_install) — interface target, install rules, package config
- [`copa_setup_standalone`](#copa_setup_standalone) — flatten the library into one header
- [`copa_setup_cpack`](#copa_setup_cpack) — `.deb`, `.rpm` and `.zip` packages

**[Testing it](#testing-it).**

- [`copa_setup_test_targets`](#copa_setup_test_targets) — declare the aggregate everything gathers under
- [`copa_glob_unit`](#copa_glob_unit) — one executable per source file, from a glob
- [`copa_make_unit`](#copa_make_unit-and-copa_make_single_unit) — the same, from an explicit list
- [`copa_make_single_unit`](#copa_make_unit-and-copa_make_single_unit) — several sources into one executable
- [`copa_glob_failure_unit`](#copa_glob_failure_unit-copa_make_failure_unit) — one test per source that has to be rejected, from a glob
- [`copa_make_failure_unit`](#copa_glob_failure_unit-copa_make_failure_unit) — the same, for a named source

**[Checking it](#checking-it).**

- [`copa_setup_sanitizers`](#copa_setup_sanitizers) — ASan, UBSan, TSan, MSan
- [`copa_setup_coverage`](#copa_setup_coverage) — instrumentation, HTML report and JSON summary

**[Living with it](#living-with-it).**

- [`copa_setup_doxygen`](#copa_setup_doxygen) — documentation target, styled
- [`copa_setup_pch`](#copa_setup_pch) — precompiled header
- [`copa_setup_precommit_hooks`](#copa_setup_precommit_hooks) — install the git hooks

None of them is mandatory and none depends on the others being used, except for three orderings. Take `copa_glob_unit` alone if that is all you want.

The ones that have something to say take `QUIET` to silence their own `message(STATUS ...)`
lines: `copa_project_version`, `copa_setup_doxygen`, `copa_setup_standalone`,
`copa_setup_precommit_hooks`, `copa_setup_cpack`, `copa_glob_unit` and `copa_make_unit`. The
usual idiom is to derive one variable from a project-wide option and pass it to all of them:

```cmake
if(NOT MYLIB_QUIET)
  set(QUIET_OPTION "")
else()
  set(QUIET_OPTION "QUIET")
endif()
```


## Shipping it


### `copa_project_version`

```cmake
copa_project_version(MAJOR 1 MINOR 2 PATCH 0 REPOSITORY https://github.com/you/mylib)
```

`REPOSITORY` says where the project lives. It is what the GitHub corner in the generated documentation
links to, and without it no corner is drawn — copacabana knows the project's name, not who owns it.

Sets `PROJECT_VERSION` and friends, and defines the version file the install rules ship. Missing
components default to `0.1.0`.

### `copa_setup_install`

```cmake
copa_setup_install( LIBRARY   mylib                                # required: target and package name
                    NAMESPACE mylib                                # the alias prefix, defaults to LIBRARY
                    FEATURES  cxx_std_20                           # carried by the interface target
                    INCLUDE   ${PROJECT_SOURCE_DIR}/include/mylib  # header directories to install
                    DOC       ${PROJECT_SOURCE_DIR}/LICENSE.md     # installed next to the headers
                    LIB       ${PROJECT_SOURCE_DIR}/cmake/extra.cmake  # dropped in the library directory
                    COMPATIBILITY SameMajorVersion                 # so 4.0.1 answers a request for 4.0
                    ARCH_INDEPENDENT YES                           # share/<name> rather than lib/cmake/<name>
                    DESTINATION share/mylib                        # overrides that choice outright
                    CONFIG    ${PROJECT_SOURCE_DIR}/cmake/my.cmake.in   # another config template
                  )
```

Creates the interface target `<LIBRARY>_lib`, its `NAMESPACE::LIBRARY` alias — `mylib::mylib`
here, which is the name everyone links against — the install rules, and the CMake package config
that makes `find_package(mylib CONFIG REQUIRED)` work downstream.

One thing it needs from you, and it does not complain until install time: your headers must sit under
`<source>/include`, which is what the build interface points at.

The package config is generated, not read from your tree, so it gets `@PACKAGE_INIT@` and its
`set_and_check` helpers, paths that survive a relocated install prefix, and somewhere for
`find_dependency` to go. `CONFIG` names another template for a package needing more than an include
path and an alias.

The target is an `INTERFACE` library, so a compiled one still wants its own `install(TARGETS ...)`.
`ARCH_INDEPENDENT` puts the package in `share/<name>`; saying `NO` writes a version file that checks the
pointer width and puts it in `lib/cmake/<name>`, beside the binaries it has to match. `DESTINATION`
overrides that choice outright.

### `copa_setup_standalone`

```cmake
copa_setup_standalone( QUIET
                       FILE mylib.hpp SOURCE include ROOT mylib TARGET mylib-standalone
                       OUTPUT "${PROJECT_BINARY_DIR}"
                     )
```

Adds a target that flattens the library into a single header by inlining its own `#include`s.
`FILE` is the root header, `SOURCE` the include directory, `ROOT` the subdirectory inside it.
Give either `OUTPUT` (an absolute directory) or `DESTINATION` (relative to the source tree).

### `copa_setup_cpack`

```cmake
copa_setup_cpack(VENDOR "..." DESCRIPTION "..." LICENSE_FILE ... MAINTAINER ...)
```

Configures CPack for `.deb`, `.rpm` and `.zip`. `DEB_DEPENDENCIES` and `RPM_DEPENDENCIES` take
lists in each packager's own syntax.


## Testing it


### `copa_setup_test_targets`

```cmake
copa_setup_test_targets()
```

Declares the `<project>-test` aggregate that every unit gathers under. **Call it before any
`copa_glob_unit` or `copa_make_unit`**, or those calls will attach to a target that does not
exist yet.

### `copa_glob_unit`

```cmake
copa_glob_unit( QUIET
                PATTERN "unit/*.cpp" INTERFACE mylib_test
                RELATIVE ${CMAKE_CURRENT_SOURCE_DIR}
              )
```

Globs the sources matching `PATTERN` and turns each into its own executable, named after its
path with dots instead of slashes — `unit/tuple/apply.cpp` becomes `unit.tuple.apply.exe`. The
intermediate targets `unit.tuple.exe` and `unit.exe` are created too, so you can build a whole
subtree by name. Each executable is registered with CTest and hung off the project's test
aggregate.

| argument | | |
|---|---|---|
| `PATTERN` | required | glob, relative to `RELATIVE` |
| `RELATIVE` | | base directory the target names are derived from |
| `INTERFACE` | | interface target every unit links against |
| `TARGET` | | aggregate to gather under, instead of `<project>-test` |
| `EXTENSION` | | target suffix, defaults to `exe` |
| `DESTINATION` | | output subdirectory under the build tree |
| `PCH` | | precompiled header target to reuse |
| `DEPENDENCIES` | | targets each unit must wait for |
| `EXTERNALS` | | extra libraries to link |
| `IMPLICIT` | | one executable per source, without a `main` of its own |

This is test-framework agnostic: it compiles and registers executables, and does not care what
they are written against. `INTERFACE` names the target carrying your framework.

**`TARGET` is what keeps benchmarks and samples out of the test run.** A unit gathered under
another aggregate is not registered with CTest, because the test target never builds it and
`ctest` would then ask for an executable that does not exist:

```cmake
copa_glob_unit(QUIET PATTERN "benchmarks/*.cpp" INTERFACE mylib_bench TARGET mylib-bench ...)
```

### `PROPERTIES`

`copa_glob_unit`, `copa_make_unit`, `copa_make_single_unit` and `copa_setup_pch` all take a
`PROPERTIES` list, passed straight to `set_target_properties` on every target they generate:

```cmake
copa_glob_unit(QUIET PATTERN "unit/*.cpp" INTERFACE mylib_test
               PROPERTIES FOLDER "tests" CXX_SCAN_FOR_MODULES OFF)
```

### `copa_make_unit` and `copa_make_single_unit`

The same machinery driven by an explicit `FILES` list rather than a glob. `copa_make_single_unit`
compiles several sources into **one** executable named by `NAME`, for a suite that has to link
as a whole.

### `copa_glob_failure_unit`, `copa_make_failure_unit`

Some of what a library promises is that certain code will **not** compile. A `static_assert`
guarding an interface, a concept refusing a type: nothing exercises those, and a refactor that
disarms one is silent.

```cmake
copa_glob_failure_unit(PATTERN "failure/*.cpp" RELATIVE ${root} INTERFACE mylib_test)
```

Each source becomes a target excluded from every aggregate and a ctest that builds it. The test
passes only when the compiler rejects the source **and** says what the source declared it would
say, one line per diagnostic:

```cpp
// build error: Duplicate fields in record definition

#include <mylib/mylib.hpp>
auto bad = mylib::record{ "x"_f = 1, "x"_f = 2 };
```

The second half is the point. A check that only asks whether the build failed goes green on a
typo, a missing header or a renamed include, and proves nothing about the diagnostic it exists
to pin. The expected text lives in the source rather than in the `CMakeLists.txt` so that
editing one does not silently outdate the other.

A `static_assert` carries a message you wrote, so it reads the same everywhere. A diagnostic the
compiler words itself does not, and such a line names the compiler it belongs to:

```cpp
// build error-gcc: which is of non-class type
// build error-clang: is not a structure or union

int main() { int i = 1; i.clear(); }
```

Lines naming another compiler than the one in use are ignored, and a source left with none
reports the test skipped rather than passing on nothing.

A source that names no diagnostic at all is an error rather than a pass: there is nothing to
check.


## Checking it


### `copa_setup_sanitizers`

```cmake
copa_setup_sanitizers(mylib_test ENABLE_ASAN ENABLE_UBSAN)
```

Adds the sanitizer flags to an **interface** target, so everything linking against it is
instrumented. Options are `ENABLE_ASAN`, `ENABLE_UBSAN`, `ENABLE_TSAN`, `ENABLE_MSAN`. GCC and
Clang only; another compiler gets nothing rather than an error. Attach it to the interface your
test units already link against, and call it *before* `add_subdirectory` so the units are created
with the flags in place.

### `copa_setup_coverage`

```cmake
copa_setup_coverage(mylib_test)
```

Instruments a target and adds `<prefix>-coverage`, which runs the suite under instrumentation,
and `<prefix>-coverage-report`, which turns the counters into an HTML report and a JSON summary.
Needs `gcovr`, and `gcov` or `llvm-cov`.

| argument | | |
|---|---|---|
| `PREFIX` | | target name prefix, defaults to the lowercased project name |
| `FILTER` | | what to report on, defaults to `<source>/include/<prefix>/` |
| `DEPENDS` | | target building the tests, defaults to `<prefix>-test` |

Two constraints it enforces for you, rather than letting them fail obscurely later:

- The coverage reader must match the compiler major. `gcov-14` cannot read notes written by
  g++-15, and gcovr reports that as `could not infer a working directory`, naming neither the
  tool nor the version. Copacabana checks the pairing at configure time and tells you which
  package to install.
- gcovr 8 sums a header's lines once per translation unit including it, instead of taking their
  union, which on a header-only template library reports totals larger than the files
  themselves. Copacabana warns; **use gcovr 7.x**.


## Living with it


### `copa_setup_doxygen`

```cmake
copa_setup_doxygen( ${QUIET_OPTION}
                    DESTINATION "${PROJECT_BINARY_DIR}/doc"  # where the pages are written
                    SOURCE      "${PROJECT_SOURCE_DIR}/doc"  # where the Doxyfile lives
                    TARGET      mylib-doxygen                # the name the shared workflow expects
                    TAGFILES    other=https://example.org/other
                    GODBOLT_LIBRARIES mylib other            # loaded in this order
                    GODBOLT_COMPILER  clang1600
                    GODBOLT_OPTIONS   "-O3 -std=c++20 -DNDEBUG"
                    COLOR_HUE 189 COLOR_SATURATION 48 COLOR_LIGHTNESS 48 COLOR_GAMMA 80
                  )
```

Adds the Doxygen target, wired to doxygen-awesome-css and to the styling assets Copacabana carries.
Every argument above has a default, and `TARGET` is the one to leave alone: the shared documentation
workflow looks for `<project>-doxygen`.

The colour is four numbers rather than a stylesheet, so the shades doxygen tints its own widgets with
and the ones doxygen-awesome reads cannot drift apart.

`TAGFILES` downloads `<url>/<name>.tag` before the target runs, which is what makes references into
another library resolve — Doxygen fetches nothing itself. It also hands Doxygen every symbol that
library documents, and those land in the search box, so the generated index is trimmed afterwards. A
URL that does not answer warns and leaves the links dead rather than failing the configure.

A `head.html` beside the Doxyfile is copied verbatim into the generated `<head>`, and nothing is
emitted without it. It is where the Open Graph and Twitter tags go: what a link to the pages
unfurls into is prose about the project and absolute URLs to where it is published, neither of
which can be worked out from here:

```html
<meta name="description" content="What the library does, in one line" />
<link rel="canonical" href="https://example.org/mylib/" />
<meta property="og:title" content="MYLIB - What it is" />
<meta property="og:description" content="What the library does, in one line" />
<meta property="og:type" content="website" />
<meta property="og:url" content="https://example.org/mylib/" />
<meta property="og:image" content="https://example.org/mylib/card.png" />
<meta name="twitter:card" content="summary_large_image" />
<meta name="twitter:image" content="https://example.org/mylib/card.png" />
```

The image has to be listed in `HTML_EXTRA_FILES` to be published beside the pages, and both it and
the URLs have to be absolute: the sites that read these tags fetch them from elsewhere.

### `copa_setup_pch`

```cmake
copa_setup_pch(TARGET mylib INTERFACES mylib_test HEADERS include/mylib/mylib.hpp)
```

Builds a precompiled header from `HEADERS` and attaches it to every interface listed in
`INTERFACES`. Pass `AUTONOMOUS` when the generated translation unit must not carry a `main`.

### `copa_setup_precommit_hooks`

```cmake
copa_setup_precommit_hooks(${QUIET_OPTION})
```

Adds `<project>-setup-hooks`, which runs `pre-commit install`. Silently does nothing when the
source tree is not a git checkout or `pre-commit` is not on the path, so it is safe to call
unconditionally. Needs a `.pre-commit-config.yaml` of your own.

## Ordering

Three calls depend on when they run, and the failure when they are wrong does not say so:

1. `copa_setup_test_targets()` **before** any `copa_glob_unit` / `copa_make_unit`.
2. `copa_setup_sanitizers()` **before** `add_subdirectory(test)`, so the units are created with
   the flags.
3. `copa_setup_coverage()` **after** `add_subdirectory(test)`, so the test targets it depends on
   exist.
