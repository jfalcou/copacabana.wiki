What breaks, what it looks like, and what settles it. Each symptom below is misleading on purpose:
the thing that failed is not the thing that says so.

## Hooks that never run on a commit

The hook is per clone, `.git/hooks/pre-commit`, never versioned, and
[`copa_setup_precommit_hooks`](Documentation-And-Tooling#copa_setup_precommit_hooks) does not install
it: it prints a banner at configure time, easy to miss in CMake's output, and offers a target. Run
`pre-commit install` once in the clone, or `cmake --build . --target <project>-setup-hooks`. Commits
made before that carry unformatted files, which the CI then refuses: `pre-commit run --all-files`
once, and commit the result.

## Green pull request that cannot be merged

A required check names a job that no longer exists. Renaming a job, moving it to another workflow, or
calling it through a reusable workflow under another `name:` changes the context the ruleset requires,
and GitHub waits forever for the old one while showing every check green. Reread the required
contexts in the ruleset after any such change; `Meta Checks / Pre-commit` is the one every project
requires.

## CMake behaving differently from the CI

Two pins, and only one is maintained. The `uses:` in the workflows is a SHA Dependabot rewrites; the
`GIT_TAG` of `CPMAddPackage(NAME COPACABANA ...)` is moved by nothing. When they name different
references, the workflows call CMake functions of another release. Keep both on the same one, and
recheck by hand whenever either moves.

## `pip: not found`, `python3: No module named pip`

The build image carries compilers, not pip. A step installing a Python tool runs on a bare runner with
`actions/setup-python`, which is how [`precommit.yml`](Precommit-Workflow) does it, or the tool is in
the image already.

## Integration run testing my dependency's suite

`FetchContent_MakeAvailable(dep)` registers everything the dependency's `CMakeLists.txt` declares,
its tests included, and nothing in `FetchContent` takes options. Set what the dependency reads before
the call, `set(DEP_BUILD_TEST OFF CACHE BOOL "")`, or fetch it through `CPMAddPackage`, which takes
`OPTIONS`.

## Doxygen job saying the run did not happen

Fewer files were parsed than `min-parsed-files` allows, ten by default. Either `INPUT` in the Doxyfile
no longer points at the sources, or the tree really is that small: raise the floor to what it holds.
Reporting zero warnings from a Doxygen that read nothing would be a green light nobody earned.

## `gcovr` unable to infer a working directory

The `gcov` reading the notes is not the major that wrote them: `gcov-14` reads nothing written by
g++-15, and under clang `llvm-cov` has to match the same way. `copa_setup_coverage` checks the pair at
configure time and names the package to install; a CI hitting this configured with another compiler
than the one the preset names.

## Standalone job failing at `git checkout standalone`

The branch does not exist. [`package-standalone.yml`](Standalone-Workflow) commits onto it and does not
create it; create it once, empty, and push it.

## Scaffolded `ci.yml` that never starts

A `needs:` names a job that is not declared, and GitHub refuses the file before a single job runs,
showing a run with zero jobs and no log. The scaffolder prunes those references itself; a hand edit
that removes a job has to remove its name from every `needs:` list too.

## No GitHub corner on the pages

`copa_project_version` was not told `REPOSITORY`. Without it no corner is drawn: copacabana knows the
project's name, not who owns it.

## Silently ignored Doxygen commands

A command Doxygen does not know is a warning, never an error, and the page renders without it:
`@agmtogroup` for `@addtogroup` produced headers with no group for months. What makes them visible is
the count `documentation.yml` reports on every pull request, and it only means something when the
whole log is read: the warnings about the configuration itself carry no file name, so a job matching
only `file:line:` shapes reports zero and proves nothing.

## Half a comment missing from the page

An unclosed backtick or `@code` block swallows the rest of its own comment, and a group declared
inside itself takes its contents with it. Both render as a shorter page rather than as a failure, and
both are in the warning count above.

## Godbolt button pointing at the wrong thing

`@godbolt{file}` asks Doxygen for a file that has to exist; `@godbolt_todo{file}` is for the example
still to write, and renders its name instead. What the button loads and compiles with comes from
`GODBOLT_LIBRARIES` and `GODBOLT_OPTIONS`, declared in the `copa_setup_doxygen` call. A Doxyfile or an
HTML header copied from a neighbour carries that neighbour's libraries, its `PREDEFINED` guard, and
its typos: `-DNEDBUG` defines nothing, and nothing says so.

## First configure of a fresh clone missing a dependency

A `CPMAddPackage` guarded on a project option inside `cmake/dependencies.cmake` never runs on a cold
tree: that file is read before `copa_add_option` declares anything, so the option is undefined and the
guard is false. The second configure reads the cache and succeeds, and a preset hides it for good, its
`cacheVariables` landing before the `CMakeLists.txt` is read. Declare the package there and fetch it
after the options with `CPMGetPackage`; see [Project Anatomy](Project-Anatomy).
