The pages, the precompiled header, and the git hooks.

## `copa_setup_doxygen`

Adds the documentation target, wired to doxygen-awesome-css and to the assets copacabana carries.

```cmake
copa_setup_doxygen( [SOURCE <dir>] [DESTINATION <dir>] [TARGET <name>]
                    [TAGFILES <name>=<url>...] [GODBOLT_LIBRARIES <lib>...]
                    [GODBOLT_COMPILER <id>] [GODBOLT_OPTIONS <flags>]
                    [COLOR_HUE <n>] [COLOR_SATURATION <n>] [COLOR_LIGHTNESS <n>] [COLOR_GAMMA <n>]
                    [QUIET]
                  )
```

**Parameters**

| Name | Default | Effect |
|---|---|---|
| `SOURCE` | `<source>/doc` | where the `Doxyfile` lives, and the working directory of the run |
| `DESTINATION` | `<build>/docs` | where the pages are written |
| `TARGET` | `<project>-doxygen` | the target name |
| `TAGFILES` | none | `<name>=<url>` pairs, one per project to resolve references into |
| `GODBOLT_LIBRARIES` | none | the libraries Compiler Explorer loads, in this order, each at `trunk` or at the version after an `@` |
| `GODBOLT_COMPILER` | `clang1600` | the Compiler Explorer compiler id |
| `GODBOLT_OPTIONS` | `-O3 -std=c++20 -DNDEBUG` | the command line it compiles with |
| `COLOR_HUE` | `220` | the hue of the whole theme, in degrees |
| `COLOR_SATURATION` | `39` | its saturation, as a percentage |
| `COLOR_LIGHTNESS` | `45` | the lightness the shades are derived around |
| `COLOR_GAMMA` | `80` | doxygen's own gamma correction |
| `QUIET` | off | silence its `message(STATUS ...)`, and look for doxygen quietly |

**Creates**

- the target, which runs doxygen on `<SOURCE>/Doxyfile` with everything the shared configuration reads
  in its environment
- `godbolt-config.js` beside the pages, and `color.css` and `base.html` in the build tree
- when `TAGFILES` was given, a post-build pass over the search index

**Sets**

- `PROJECT_DOXYGEN_SOURCE_DIR` and `PROJECT_DOXYGEN_OUTPUT_DIR` in the calling scope

**Requires**

- doxygen, without which the target is not created and a status line says so, rather than the configure
  failing over documentation

**Notes**

- `TARGET` is the one argument to leave alone: the shared documentation workflow looks for
  `<project>-doxygen`.
- The colour is four numbers rather than a stylesheet, so the shades doxygen tints its own widgets with
  and the ones doxygen-awesome reads cannot drift apart. They are doxygen's own defaults, so a project
  that says nothing about colour gets the pages doxygen would have given it.
- `TAGFILES` downloads `<url>/<name>.tag` before the target runs, which is what makes a reference into
  another library resolve, since doxygen fetches nothing itself. It also hands doxygen every symbol that
  library documents, and those land in the search box, so the generated index is trimmed afterwards. A
  URL that does not answer warns rather than failing the configure. On `main`, the copy of an earlier
  configure is kept and still links, and without a copy the links are dead.
- On `main` only, a name of `GODBOLT_LIBRARIES` followed by `@<version>` loads that version,
  `nanobench@4311` for one, and the button loads the libraries of the list alone.
- The GitHub corner is drawn only when `copa_project_version` was told where the project lives. See
  [`REPOSITORY`](Packaging-And-Install#copa_project_version).
- doxygen-awesome-css is fetched here and nowhere else, so a project that never asks for documentation,
  or that has no doxygen to run, downloads nothing.
- A `head.html` beside the `Doxyfile` is copied verbatim into the generated `<head>`, and nothing is
  emitted without it. It holds the Open Graph tags and the social card, as
  [Cards And Unfurling](Cards-And-Unfurling) describes.

## `copa_setup_pch`

Builds a precompiled header the test units reuse.

```cmake
copa_setup_pch( TARGET <name> [INTERFACES <target>...] [HEADERS <file>...]
                [PROPERTIES <prop> <value>...] [AUTONOMOUS]
              )
```

**Parameters**

| Name | Default | Effect |
|---|---|---|
| `TARGET` | required | names the generated target `<TARGET>_pch` |
| `INTERFACES` | none | targets it links against, so the headers are precompiled with those flags |
| `HEADERS` | none | the headers to precompile, relative to the source tree |
| `PROPERTIES` | none | passed to `set_target_properties` on the generated target |
| `AUTONOMOUS` | off | leave the generated translation unit empty rather than giving it a `main` |

**Creates**

- the target `<TARGET>_pch`, out of the default build, which is what `copa_glob_unit` and the others
  take under their own `PCH` keyword

**Sets**

- `PROJECT_PCH_TARGET` in the calling scope, so the units can name it without spelling the suffix

**Notes**

- The precompiled header has to be built the way its consumers are, which is why `INTERFACES` exists: a
  unit reusing a header compiled under different flags gets it recompiled, silently, and the target
  bought nothing.
- It waits for the standalone target when there is one, so a flattened header is regenerated before it
  is precompiled.

## `copa_setup_precommit_hooks`

Adds the target that installs the git hooks.

```cmake
copa_setup_precommit_hooks( [QUIET] )
```

**Parameters**

| Name | Default | Effect |
|---|---|---|
| `QUIET` | off | silence the banner shown when the hooks are not in place |

**Creates**

- `<project>-setup-hooks`, which runs `pre-commit install` in the source tree

**Requires**

- a `.pre-commit-config.yaml` of your own, which says what the hooks do

**Notes**

- It does nothing when the source tree is not a git checkout, or when `pre-commit` is not on the path,
  so it is safe to call unconditionally: a consumer building your library from a tarball is not asked
  to install anything.
- Absent the hooks, it prints how to get them once per configure. That banner is what `QUIET` turns off.
- The banner is also skipped when `CI` is set in the environment, which a GitHub runner always does: nobody
  reads it there and the next job starts from a clean machine. That guard came in v9.
- A nested project, such as a dependency added by CPM, gets neither the banner nor the target, on `main`
  only.
- The path of the hook is the output of `git rev-parse --git-path`: the hook of the main checkout for a
  worktree, and the hook of the directory named by `core.hooksPath` if set, on `main` only.
