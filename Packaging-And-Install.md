Turning a source tree into something installable, findable and packaged.

## `copa_project_version`

Settles the version everything else reads, and says where the project lives.

```cmake
copa_project_version([MAJOR <n>] [MINOR <n>] [PATCH <n>] [REPOSITORY <url>] [QUIET])
```

**Parameters**

| Name | Default | Effect |
|---|---|---|
| `MAJOR` | `0` | the major number |
| `MINOR` | `1` | the minor number |
| `PATCH` | `0` | a patch level, which need not be a number: `3a` is valid |
| `REPOSITORY` | none | where the project lives |
| `QUIET` | off | silence its `message(STATUS ...)` |

**Sets**

- `PROJECT_VERSION` and its `_MAJOR`, `_MINOR` and `_PATCH` parts, under the names `project(VERSION)`
  would have used
- `COPA_PROJECT_REPOSITORY`, which carries the repository to whoever needs it

**Notes**

- `project()` accepts digits only, which is why this function exists: a version like `1.2.3a` has to
  come from somewhere.
- `REPOSITORY` is what the GitHub corner of the generated documentation links to. Without it no corner
  is drawn: copacabana knows the project's name, not who owns it.

## `copa_add_option` and `copa_show_options`

Declares an option and remembers it, so that the summary a configure prints cannot miss one.

```cmake
copa_add_option( <name> <help> <default> [LABEL <text>] )
copa_show_options( [QUIET] )
```

**Parameters**

| Name | Default | Effect |
|---|---|---|
| `<name>`, `<help>`, `<default>` | required | the three arguments of `option()`, and that is what is called |
| `LABEL` | the name without the project's prefix, as words | what the summary calls it: `MYLIB_COMPILE_COST` reads `Compile cost` |
| `QUIET` | off | print nothing, as the project's own `<PROJECT>_QUIET` does without being passed |

**Sets**

- the option, exactly as `option()` would
- a per-project list of what was declared, in order, and the label of each
- `<PROJECT>_QUIET`, declared by `copa_show_options` since that is what reads it: one switch for the
  whole configure output, existing whether or not the project thought of it, and absent from the
  summary it silences

**Creates**

- with `copa_show_options`, the block a configure prints, the build type first when there is one,
  then one aligned line per option:

  ```
  -- [MYLIB] - Building in Debug mode
  -- [MYLIB] - Unit tests   : ON (via MYLIB_BUILD_TEST)
  -- [MYLIB] - Compile cost : OFF (via MYLIB_COMPILE_COST)
  ```

**Notes**

- A call converts from `option()` by changing the word. The point is the memory: the summary used to be
  written by hand, one `message()` per option, and the last option added was the one it forgot.
- The list is kept per project, so a build holding two consumers, a library and the test framework it
  pulls, prints each one's options under its own name.
- Declare the options after `copacabana.cmake` is included, since the function comes from there, and
  read them after: a `SAMPLE_BUILD_TEST` tested before its declaration is undefined outside a preset.

## `copa_setup_install`

Declares the library as a package: an interface target, its alias, the install rules, and the CMake
config that makes `find_package` work downstream.

```cmake
copa_setup_install( LIBRARY <name>
                    [NAMESPACE <ns>] [FEATURES <feature>...] [INCLUDE <dir>...] [DOC <file>...]
                    [LIB <file>...] [COMPATIBILITY <mode>] [ARCH_INDEPENDENT <YES|NO>]
                    [DESTINATION <dir>] [CONFIG <template>]
                  )
```

**Parameters**

| Name | Default | Effect |
|---|---|---|
| `LIBRARY` | required | target and package name |
| `NAMESPACE` | `LIBRARY` | the alias prefix |
| `FEATURES` | none | compile features carried by the interface target |
| `INCLUDE` | none | header directories to install |
| `DOC` | none | files installed into `CMAKE_INSTALL_DOCDIR`, typically the license |
| `LIB` | none | extra files dropped in the library directory |
| `COMPATIBILITY` | `SameMajorVersion` | so 4.0.1 answers a request for 4.0 |
| `ARCH_INDEPENDENT` | `YES` | `share/<name>` rather than `lib/cmake/<name>` |
| `DESTINATION` | derived from the above | overrides that choice outright |
| `CONFIG` | the shared template | another config template |

**Creates**

- the `INTERFACE` target `<LIBRARY>_lib` and the alias `<NAMESPACE>::<LIBRARY>`, which is the name
  everyone links against
- under the install prefix: the headers, `<name>-config.cmake`, `<name>-config-version.cmake` and
  `<name>-targets.cmake`

**Requires**

- your headers under `<source>/include`, which is what the build interface points at, and which is not
  complained about until install time

**Notes**

- The package config is generated rather than read from your tree, so it carries `@PACKAGE_INIT@`, the
  `set_and_check` helpers, paths that survive a relocated prefix, and somewhere for `find_dependency`
  to go.
- The target is an `INTERFACE` library, so a compiled one still wants its own `install(TARGETS ...)`.
- `ARCH_INDEPENDENT NO` writes a version file that checks the pointer width, and puts the package
  beside the binaries it has to match. `find_package` searches both trees, so this says what the
  package is rather than where it can be found.
- A nested project, such as a dependency added by CPM, installs its `DOC` files into
  `share/doc/<PROJECT_NAME>`, since the `CMAKE_INSTALL_DOCDIR` it inherits names the directory of the
  outer project, on `main` only.

## `copa_setup_standalone`

Adds a target that flattens the library into a single header, inlining its own `#include`s.

```cmake
copa_setup_standalone( FILE <header> SOURCE <dir> ROOT <subdir>
                       [TARGET <name>] [OUTPUT <abs-dir> | DESTINATION <rel-dir>] [QUIET]
                     )
```

**Parameters**

| Name | Default | Effect |
|---|---|---|
| `FILE` | required | the root header to flatten |
| `SOURCE` | required | the include directory |
| `ROOT` | required | the subdirectory inside it |
| `TARGET` | `<project>-standalone` | the target name, lowercased project |
| `OUTPUT` | none | where to write it, as an absolute directory |
| `DESTINATION` | none | the same, relative to the source tree |
| `QUIET` | off | silence its `message(STATUS ...)` |

**Creates**

- the target, which writes `<FILE>` into `OUTPUT` or `DESTINATION`, one or the other being given, and
  lists it among what `clean` removes

**Requires**

- a Python interpreter, `embed.py` being what does the flattening. Without one the target is not
  created and a status line says so

**Notes**

- `OUTPUT` is an absolute directory and `DESTINATION` a directory relative to the source tree, under
  which `ROOT` is appended. The two exclude each other. `OUTPUT "${PROJECT_BINARY_DIR}"` keeps the
  header out of the tree, `DESTINATION standalone` publishes it in it.
- Leave `TARGET` alone: `<project>-standalone` is what the
  [standalone workflow](Standalone-Workflow) builds, and the shape the doxygen and test targets take.
- Only the includes under `ROOT` are inlined, `--include-match` seeing nothing else. A dependency's
  headers stay as includes, which is what a single-header library that depends on another wants.
- On `main` only, the header keeps the comments above the first preprocessor line of `FILE`, its
  license, and drops every other comment. String and character literals pass whole, raw strings
  included.

## `copa_setup_cpack`

Configures CPack so `cpack` produces packages from the install tree.

```cmake
copa_setup_cpack( [VENDOR <name>] [DESCRIPTION <text>] [MAINTAINER <who>] [LICENSE_FILE <file>]
                  [DEB_DEPENDENCIES <dep>...] [RPM_DEPENDENCIES <dep>...] [QUIET]
                )
```

**Parameters**

| Name | Default | Effect |
|---|---|---|
| `VENDOR` | `Copacabana User` | who packaged it |
| `DESCRIPTION` | a generic line | the package summary |
| `MAINTAINER` | `VENDOR` | who to write to about it |
| `LICENSE_FILE` | none | shipped in the package |
| `DEB_DEPENDENCIES` | none | in dpkg's own syntax |
| `RPM_DEPENDENCIES` | none | in rpm's own syntax |
| `QUIET` | off | silence its `message(STATUS ...)` |

**Sets**

- `CPACK_PACKAGE_NAME` to the project's name, and the version, vendor, description, maintainer and
  licence from what was given
- `CPACK_GENERATOR` for the platform: `TGZ;DEB;RPM` on Linux, `TGZ;DragNDrop` on macOS, `ZIP` on
  Windows, so one `cpack` run in the build tree produces every package the host can make

**Notes**

- The packages are built from the install tree [`copa_setup_install`](#copa_setup_install) declares,
  so a file that is not installed is not packaged either.
- The dependency lists are handed to dpkg and rpm as written, in their own syntax: `libc6 (>= 2.28)`
  for one, `glibc >= 2.28` for the other.
- The generator list is fixed before CPack is included, because including it rewrites
  `CPACK_GENERATOR` with the list it derives on its own.
