Turning a test tree into executables, aggregates and ctest entries.

## `copa_setup_test_targets`

Declares the aggregate every unit gathers under.

```cmake
copa_setup_test_targets()
```

**Creates**

- the custom target `<project>-test`, lowercased, which builds every unit gathered under it

**Sets**

- `PROJECT_TEST_TARGET` in the calling scope, named whether or not this call is the one that created
  the target, so a second directory calling in still learns what the aggregate is called

**Notes**

- Call it before any `copa_glob_unit` or `copa_make_unit`. Those resolve their aggregate through
  `PROJECT_TEST_TARGET`, and a call that cannot see it attaches the unit to a target that does not exist.

## `copa_glob_unit`

Turns every source matching a pattern into its own executable, registered with ctest.

```cmake
copa_glob_unit( [PATTERN <glob>] [RELATIVE <dir>] [INTERFACE <target>] [TARGET <name>]
                [EXTENSION <suffix>] [DESTINATION <subdir>] [PCH <target>]
                [DEPENDENCIES <target>...] [EXTERNALS <lib>...] [PROPERTIES <prop> <value>...]
                [IMPLICIT] [QUIET]
              )
```

**Parameters**

| Name | Default | Effect |
|---|---|---|
| `PATTERN` | `*.cpp` | glob, relative to `RELATIVE` unless it is an absolute path |
| `RELATIVE` | the current source directory | the base the glob, the sources, and the target names are read from |
| `INTERFACE` | none | target every unit links against, typically the one carrying your test framework |
| `TARGET` | `<project>-test` | the aggregate to gather under |
| `EXTENSION` | `exe` | the target name suffix |
| `DESTINATION` | `unit` | output subdirectory under the build tree |
| `PCH` | none | precompiled header target to reuse |
| `DEPENDENCIES` | none | targets each unit waits for |
| `EXTERNALS` | none | extra libraries to link |
| `PROPERTIES` | none | passed to `set_target_properties` on every target generated |
| `IMPLICIT` | off | leave the units in the default build |
| `QUIET` | off | silence its `message(STATUS ...)` |

**Creates**

- one executable per matching source, named after its path with dots for slashes, so
  `unit/tuple/apply.cpp` becomes `unit.tuple.apply.exe`
- the intermediate targets `unit.tuple.exe` and `unit.exe`, so a whole subtree builds by name
- a ctest entry per executable, when the aggregate is the project's test target

**Notes**

- It is test-framework agnostic. It compiles and registers executables, and does not care what they are
  written against: `INTERFACE` names the target carrying your framework.
- `TARGET` is what keeps benchmarks and samples out of the test run. A unit gathered under another
  aggregate is not registered with ctest, because the test target never builds it and ctest would then
  ask for an executable that does not exist:

  ```cmake
  copa_glob_unit(QUIET PATTERN "benchmarks/*.cpp" INTERFACE mylib_bench TARGET mylib-bench)
  ```

- Units are kept out of the default build, so building everything does not compile the test tree by
  accident. Name the aggregate, or an intermediate target, or pass `IMPLICIT`.
- Under a toolchain setting `CMAKE_CROSSCOMPILING_CMD`, the ctest entry runs the executable through it,
  which is how the QEMU presets run what they build. A command with arguments is a CMake list,
  `qemu-aarch64;-L;/usr/aarch64-linux-gnu`, which ctest receives word by word.
- `RELATIVE` defaults to the current source directory on `main`, where it was `<top-level source>/test`,
  which a project nested in another build could not use.

## `copa_make_unit`

The same machinery driven by an explicit list rather than a glob.

```cmake
copa_make_unit( FILES <file>... [INTERFACE <target>] [TARGET <name>] [EXTENSION <suffix>]
                [ROOT <dir>] [DESTINATION <subdir>] [PCH <target>] [IMPLICIT <0|1>]
                [DEPENDENCIES <target>...] [EXTERNALS <lib>...] [PROPERTIES <prop> <value>...]
                [QUIET]
              )
```

**Parameters**

| Name | Default | Effect |
|---|---|---|
| `FILES` | required | the sources, one executable each |
| `INTERFACE` | none | target every unit links against |
| `TARGET` | `<project>-test` | the aggregate to gather under |
| `EXTENSION` | `exe` | the target name suffix |
| `ROOT` | none | absolute, the directory `FILES` are read from, relative, a label in the status message |
| `DESTINATION` | `unit` | output subdirectory under the build tree |
| `PCH` | none | precompiled header target to reuse |
| `IMPLICIT` | `0` | `1` leaves the units in the default build |
| `DEPENDENCIES` | none | targets each unit waits for |
| `EXTERNALS` | none | extra libraries to link |
| `PROPERTIES` | none | passed to `set_target_properties` on every target generated |
| `QUIET` | off | silence its `message(STATUS ...)` |

**Creates**

- one executable per entry of `FILES`, named after its path with dots for slashes and `EXTENSION`
  appended, plus the intermediate targets of every directory on the way
- a ctest entry per executable, when the aggregate is the project's test target

**Notes**

- This is the layer `copa_glob_unit` calls once it has expanded its glob. On `main`, it defaults
  `EXTENSION` to `exe` and `DESTINATION` to `unit`, where a direct call without them got targets named
  `unit.foo.` written to the build root.
- `IMPLICIT` takes a value here rather than being a flag, because the glob forwards the state of its own.

## `copa_make_single_unit`

Compiles several sources into one executable, for a suite that has to link as a whole.

```cmake
copa_make_single_unit( NAME <name> FILES <file>... [INTERFACE <target>] [TARGET <name>]
                       [EXTENSION <suffix>] [ROOT <dir>] [DESTINATION <subdir>] [PCH <target>]
                       [DEPENDENCIES <target>...] [EXTERNALS <lib>...] [PROPERTIES <prop> <value>...]
                     )
```

**Parameters**

| Name | Default | Effect |
|---|---|---|
| `NAME` | required | the executable, named as a path so the same dotting applies |
| `FILES` | required | the sources, linked together |
| `INTERFACE` | none | target the executable links against |
| `TARGET` | `<project>-test` | the aggregate to gather under |
| `EXTENSION` | `exe` | the target name suffix |
| `ROOT` | none | as for `copa_make_unit`: absolute, the directory `FILES` are read from |
| `DESTINATION` | `unit` | output subdirectory under the build tree |
| `PCH` | none | precompiled header target to reuse |
| `DEPENDENCIES` | none | targets the executable waits for |
| `EXTERNALS` | none | extra libraries to link |
| `PROPERTIES` | none | passed to `set_target_properties` on the target |

**Creates**

- one executable, `<NAME>.<EXTENSION>`, linking every entry of `FILES`, gathered under the aggregate
- its ctest entry, when the aggregate is the project's test target

**Notes**

- It takes no `QUIET`, having nothing to say: there is one target and its name was given.
- On `main`, the executable stays out of the default build, as the ones the other two generate do.

## `copa_glob_failure_unit` and `copa_make_failure_unit`

Declares sources the compiler has to reject, each naming what it must say.

```cmake
copa_glob_failure_unit( [PATTERN <glob>] [RELATIVE <dir>] [INTERFACE <target>] [QUIET] )
copa_make_failure_unit( FILE <file> [ROOT <dir>] [NAME <target>] [INTERFACE <target>] [QUIET] )
```

**Parameters**

| Name | Default | Effect |
|---|---|---|
| `PATTERN` | `failure/*.cpp` | glob, relative to `RELATIVE` unless it is an absolute path |
| `RELATIVE` | the current source directory | the base the glob and the target names are read from |
| `FILE` | required | the single source, relative to `ROOT` |
| `ROOT` | the current source directory | the base that source sits under |
| `NAME` | derived from the path | the target name |
| `INTERFACE` | none | target the source links against |
| `QUIET` | off | silence its `message(STATUS ...)` |

**Creates**

- one target per source, excluded from every aggregate, since building it is what the test does
- one ctest entry per target, which builds it and reads what the compiler said

**Notes**

- Some of what a library promises is that certain code will not compile. A `static_assert` guarding an
  interface, a concept refusing a type: nothing exercises those, and a refactor that disarms one is silent.
- The test passes only when the compiler rejects the source and says what the source declared it would
  say, one line per diagnostic:

  ```cpp
  // build error: Duplicate fields in record definition

  #include <mylib/mylib.hpp>
  auto bad = mylib::record{ "x"_f = 1, "x"_f = 2 };
  ```

- The second half is the point. A check that only asks whether the build failed goes green on a typo, a
  missing header or a renamed include, and proves nothing about the diagnostic it exists to pin. The
  expected text lives in the source rather than in the `CMakeLists.txt` so that editing one does not
  silently outdate the other.
- A `static_assert` carries a message you wrote, so it reads the same everywhere. A diagnostic the
  compiler words itself does not, and such a line names the compiler it belongs to:

  ```cpp
  // build error-gcc: which is of non-class type
  // build error-clang: is not a structure or union

  int main() { int i = 1; i.clear(); }
  ```

- Lines naming another compiler than the one in use are ignored, and a source left with none reports the
  test skipped rather than passing on nothing. A source naming no diagnostic at all is an error rather
  than a pass: there is nothing to check.
