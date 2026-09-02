Four functions turn a source tree into something installable, findable and packaged.

## `copa_project_version`

Settles the version everything else reads, and says where the project lives.

```cmake
copa_project_version([MAJOR <n>] [MINOR <n>] [PATCH <n>] [REPOSITORY <url>] [QUIET])
```

**Parameters**

| | default | |
|---|---|---|
| `MAJOR` | `0` | |
| `MINOR` | `1` | |
| `PATCH` | `0` | a patch level, which need not be a number: `3a` is valid |
| `REPOSITORY` | none | where the project lives |
| `QUIET` | | silence its `message(STATUS ...)` |

**Sets** `PROJECT_VERSION`, `PROJECT_VERSION_MAJOR`, `PROJECT_VERSION_MINOR` and
`PROJECT_VERSION_PATCH` in the calling scope, under the names `project(VERSION)` would have used.
`COPA_PROJECT_REPOSITORY` carries the repository to whoever needs it.

**Notes**

- `project()` accepts digits only, which is why this function exists: a version like `1.2.3a` has to
  come from somewhere.
- `REPOSITORY` is what the GitHub corner of the generated documentation links to. Without it no corner
  is drawn: copacabana knows the project's name, not who owns it.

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

| | default | |
|---|---|---|
| `LIBRARY` | required | target and package name |
| `NAMESPACE` | `LIBRARY` | the alias prefix |
| `FEATURES` | | compile features carried by the interface target |
| `INCLUDE` | | header directories to install |
| `DOC` | | files installed next to the headers, typically the licence |
| `LIB` | | extra files dropped in the library directory |
| `COMPATIBILITY` | `SameMajorVersion` | so 4.0.1 answers a request for 4.0 |
| `ARCH_INDEPENDENT` | `YES` | `share/<name>` rather than `lib/cmake/<name>` |
| `DESTINATION` | derived from the above | overrides that choice outright |
| `CONFIG` | the shared template | another config template |

**Creates**

- the `INTERFACE` target `<LIBRARY>_lib` and the alias `<NAMESPACE>::<LIBRARY>`, which is the name
  everyone links against
- under the install prefix: the headers, `<name>-config.cmake`, `<name>-config-version.cmake` and
  `<name>-targets.cmake`

**Requires** your headers under `<source>/include`, which is what the build interface points at. It
does not complain until install time.

**Notes**

- The package config is generated rather than read from your tree, so it carries `@PACKAGE_INIT@`, the
  `set_and_check` helpers, paths that survive a relocated prefix, and somewhere for `find_dependency`
  to go.
- The target is an `INTERFACE` library, so a compiled one still wants its own `install(TARGETS ...)`.
- `ARCH_INDEPENDENT NO` writes a version file that checks the pointer width, and puts the package
  beside the binaries it has to match. `find_package` searches both trees, so this says what the
  package is rather than where it can be found.

## `copa_setup_standalone`

Adds a target that flattens the library into a single header, inlining its own `#include`s.

```cmake
copa_setup_standalone( FILE <header> SOURCE <dir> ROOT <subdir>
                       [TARGET <name>] [OUTPUT <abs-dir> | DESTINATION <rel-dir>] [QUIET]
                     )
```

**Parameters**

| | default | |
|---|---|---|
| `FILE` | | the root header to flatten |
| `SOURCE` | | the include directory |
| `ROOT` | | the subdirectory inside it |
| `TARGET` | `standalone` | |
| `OUTPUT` | | where to write it, as an absolute directory |
| `DESTINATION` | | the same, relative to the source tree |
| `QUIET` | | silence its `message(STATUS ...)` |

**Creates** the target, which writes `<FILE>` into `OUTPUT` or `DESTINATION`. Give one or the other.

## `copa_setup_cpack`

Configures CPack so `cpack` produces packages from the install tree.

```cmake
copa_setup_cpack( [VENDOR <name>] [DESCRIPTION <text>] [MAINTAINER <who>] [LICENSE_FILE <file>]
                  [DEB_DEPENDENCIES <dep>...] [RPM_DEPENDENCIES <dep>...] [QUIET]
                )
```

**Parameters**

| | default | |
|---|---|---|
| `VENDOR` | `Copacabana User` | |
| `DESCRIPTION` | a generic line | |
| `MAINTAINER` | `VENDOR` | |
| `LICENSE_FILE` | | |
| `DEB_DEPENDENCIES` | | in dpkg's own syntax |
| `RPM_DEPENDENCIES` | | in rpm's own syntax |
| `QUIET` | | silence its `message(STATUS ...)` |

**Sets** `CPACK_GENERATOR` to `TGZ;DEB;RPM`, so one `cpack` run produces all three.
