Four functions turn a source tree into something installable, findable and packaged.

## `copa_project_version`

Settles the version everything else reads, and says where the project lives.

```cmake
copa_project_version([MAJOR <n>] [MINOR <n>] [PATCH <n>] [REPOSITORY <url>] [QUIET])
```

**Parameters**

| name | default | effect |
|---|---|---|
| `MAJOR` | `0` | the major number |
| `MINOR` | `1` | the minor number |
| `PATCH` | `0` | a patch level, which need not be a number: `3a` is valid |
| `REPOSITORY` | none | where the project lives |
| `QUIET` | off | silence its `message(STATUS ...)` |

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

| name | default | effect |
|---|---|---|
| `LIBRARY` | required | target and package name |
| `NAMESPACE` | `LIBRARY` | the alias prefix |
| `FEATURES` | none | compile features carried by the interface target |
| `INCLUDE` | none | header directories to install |
| `DOC` | none | files installed next to the headers, typically the licence |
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

| name | default | effect |
|---|---|---|
| `FILE` | required | the root header to flatten |
| `SOURCE` | required | the include directory |
| `ROOT` | required | the subdirectory inside it |
| `TARGET` | `standalone` | the target name |
| `OUTPUT` | none | where to write it, as an absolute directory |
| `DESTINATION` | none | the same, relative to the source tree |
| `QUIET` | off | silence its `message(STATUS ...)` |

**Creates** the target, which writes `<FILE>` into `OUTPUT` or `DESTINATION`. Give one or the other.

## `copa_setup_cpack`

Configures CPack so `cpack` produces packages from the install tree.

```cmake
copa_setup_cpack( [VENDOR <name>] [DESCRIPTION <text>] [MAINTAINER <who>] [LICENSE_FILE <file>]
                  [DEB_DEPENDENCIES <dep>...] [RPM_DEPENDENCIES <dep>...] [QUIET]
                )
```

**Parameters**

| name | default | effect |
|---|---|---|
| `VENDOR` | `Copacabana User` | who packaged it |
| `DESCRIPTION` | a generic line | the package summary |
| `MAINTAINER` | `VENDOR` | who to write to about it |
| `LICENSE_FILE` | none | shipped in the package |
| `DEB_DEPENDENCIES` | none | in dpkg's own syntax |
| `RPM_DEPENDENCIES` | none | in rpm's own syntax |
| `QUIET` | off | silence its `message(STATUS ...)` |

**Sets** `CPACK_GENERATOR` to `TGZ;DEB;RPM`, so one `cpack` run produces all three.
