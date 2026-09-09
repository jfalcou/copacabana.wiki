Checks the three ways a project gets consumed: installed, through FetchContent and through CPM.

```yaml
jobs:
  integration:
    uses: jfalcou/copacabana/.github/workflows/integration.yml@<sha> # vN
    with:
      project: mylib
      cxx-compiler: g++-14             # optional, left to CMake otherwise
```

**Inputs**

| Name | Default | Effect |
|---|---|---|
| `project` | required | lowercased project name, drives the CMake options |
| `image` | `ghcr.io/jfalcou/compilers:v10` | container the three jobs run in |
| `cxx-compiler` | CMake's choice | `CMAKE_CXX_COMPILER` for every configure |
| `cxx-flags` | none | `CMAKE_CXX_FLAGS` handed to every configure |
| `timeout` | `120` | minutes a job may take, on `main` and not in v8 yet |

**Expects**

- `test/integration/install-test/`, a small project finding yours through `find_package` once it is
  installed
- `test/integration/fetch-test/`, the same through `FetchContent`, reading `GIT_BRANCH`
- `test/integration/cpm-test/`, the same through `CPMAddPackage`, reading `GIT_BRANCH`

The scaffolder writes all three; see [Starting A Project](Starting-A-Project).

**Produces**

- three jobs, `install`, `fetch-content` and `cpm`, each configuring its consumer, building it and
  running its tests through `ctest --verbose`

**Notes**

- `install` builds your project with `<PROJECT>_BUILD_TEST=OFF`, installs it into the container, then
  configures the consumer against that installation.
- `fetch-content` and `cpm` hand `GIT_BRANCH` to the consumer, set to the branch under test, so the
  consumer fetches the code being reviewed and not `main`. A consumer ignoring the variable tests
  the wrong thing and stays green while doing it.
- **One trap when writing those consumers.** Pin what your dependencies read inside their
  `CMakeLists.txt`: `CPMAddPackage` carries `OPTIONS`, `FetchContent` carries nothing, so a bare
  `FetchContent_MakeAvailable(dep)` leaves the dependency's own test suite registered in your CTest,
  and the integration run turns into a full test run of everything you depend on.
