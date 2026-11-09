The other pages say what each function takes. This one says what comes out, measured on the example
this repository builds in its own CI.

That example wears two hats: it is a project to copy from, and it is how Copacabana tests itself. The
`copa_expect` calls in it belong to the second, they assert what Copacabana left behind, and come from
`test/assertions.cmake` rather than from anything a consumer includes. Leave them out.

## Test targets

`copa_glob_unit` walks a pattern and makes one executable per source, named after its path with the
separators turned into dots. Every directory on the way gets a target of its own, so any level of the
tree builds on its own:

```
example-test                     everything below, and what ctest runs
├── unit.exe                      every unit test
│   ├── unit.types.exe             one directory of them
│   │   └── unit.types.structure.exe
│   └── unit.values.exe
│       ├── unit.values.clamp.exe
│       ├── unit.values.value.exe
│       └── unit.values.version.exe
├── example-samples               a second glob, with a TARGET of its own
│   └── samples.demo.exe
└── failure.member_on_an_int.exe  sources written not to compile
```

Working on one function means building its own executable (`ninja unit.values.clamp.exe`) rather than
the suite. `<project>-test` is the aggregate `copa_setup_test_targets` names, and it is what the shared
CI builds; the name is in `PROJECT_TEST_TARGET` if you need to read it.

Nothing here is part of `all`: `cmake --build .` with no target builds no test at all. That is deliberate,
and it is why a fresh checkout configures in seconds.

A second `copa_glob_unit` with its own `TARGET` gives that group a parent of its own, `example-samples`
above, while still hanging under the aggregate. `copa_glob_failure_unit` adds sources that must *not*
compile, and whose expected diagnostic is written in the source itself.

## Install tree

`copa_setup_install` produces this, and nothing else has to be written:

```
include/libexample/           the headers, as INCLUDE named them
  example.hpp
  first.hpp
  second.hpp
share/doc/EXAMPLE/            what DOC named, typically the licence
  LICENSE
share/example/                the package, so find_package finds it
  example-config.cmake         generated, with @PACKAGE_INIT@ and its helpers
  example-config-version.cmake generated, SameMajorVersion by default
  example-targets.cmake        the exported INTERFACE target and its alias
```

`share/<name>` is where a package that runs anywhere belongs; `ARCH_INDEPENDENT NO` moves the three
`.cmake` files to `lib/cmake/<name>`, beside the binaries they have to match, and writes a version file
that checks the pointer width. `find_package` searches both, so this is a matter of saying what the
package is rather than of being found.

The config is generated rather than read from your tree. That is what gives it `@PACKAGE_INIT@`, the
`set_and_check` helpers, paths that survive a relocated prefix, and somewhere for `find_dependency` to
go, a hand-written two-liner has none of them.

Downstream, that makes this work with nothing else installed:

```cmake
find_package(example 1.2 REQUIRED)
target_link_libraries(use PRIVATE example::example)
```

## Documentation

`copa_setup_doxygen` adds a `<project>-doxygen` target (the name the shared workflow expects) and
writes into its output directory a `color.css` derived from the colour triplet, a `godbolt-config.js`
holding the Compiler Explorer settings, and the header, generated from a template so the values a
project gives it reach the page.

Your `doc/Doxyfile` keeps what belongs to the project and includes the shared fragment for the rest.
Ten lines is a normal size for it.

## Packages

`copa_setup_cpack` declares `.tar.gz`, `.deb` and `.rpm` generators, so `cpack` produces all three from
the install tree above. `copa_setup_standalone` is a different thing: it flattens the library into a
single header, resolving the internal includes, for a project that wants to be dropped into a tree
rather than installed.

## Dependencies and options

`cmake/dependencies.cmake` runs before the project can declare a single option: `copa_add_option`
arrives with copacabana, which that same file is fetching. A package wanted only under an option is
therefore declared there and fetched later, where the option exists:

```cmake
## cmake/dependencies.cmake, where every version is written
CPMAddPackage(NAME COPACABANA GITHUB_REPOSITORY jfalcou/copacabana GIT_TAG v9.0.0)
CPMDeclarePackage(TTS NAME TTS GITHUB_REPOSITORY jfalcou/tts GIT_TAG main
                      OPTIONS "TTS_BUILD_TEST OFF" "TTS_QUIET ON")

## CMakeLists.txt, after copa_add_option
if(MYLIB_BUILD_TEST)
  CPMGetPackage(TTS)
endif()
```

`CPMDeclarePackage` records the arguments and fetches nothing, so the versions stay in one file while
the fetch moves to where the answer is known. Guarding the `CPMAddPackage` itself in
`dependencies.cmake` is what to avoid: see [Troubleshooting](Troubleshooting).
