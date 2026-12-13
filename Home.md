The CMake and CI infrastructure a C++ library needs, written once.

## Reference

- [CMake Functions](CMake-Functions): the `copa_*` functions, what each takes and what it writes
  - [Packaging And Install](Packaging-And-Install): version, install rules, package config, standalone header, CPack
  - [Test Targets](Test-Targets): the aggregates, the units, and the sources that have to be rejected
  - [Sanitizers And Coverage](Sanitizers-And-Coverage): the instrumentation and what reports on it
  - [Compile Cost](Compile-Cost): what every unit costs to compile, and where that cost goes
  - [Documentation And Tooling](Documentation-And-Tooling): doxygen, the precompiled header, the git hooks
- [Reusable Workflows](Reusable-Workflows): the workflows a consumer calls by `uses:`
  - [Documentation](Documentation-Workflow), [Integration](Integration-Workflow), [Standalone](Standalone-Workflow)
  - [Sanitizers](Sanitizers-Workflow), [Coverage](Coverage-Workflow), [Pre-commit](Precommit-Workflow), [Compile Cost](Compile-Cost-Workflow), [Matrix](Matrix-Workflow), [Architectures](Architectures-Workflow)
- [Composite Actions](Composite-Actions): `config` and `test`, for the matrices a project keeps
  - [CI Cycle](CI-Cycle-Action): the wall time of the CI cycle of a commit, on its pull request
  - [Image](Image-Action): the Docker image of a project, published on GHCR
- [Presets](Presets): the names the workflows expect, and what each has to turn on
- [The Doxyfile](The-Doxyfile): the ten lines a project keeps, and what the shared fragment decides
- [Cards And Unfurling](Cards-And-Unfurling): what a link to the pages turns into, and the image behind it
- [Project Anatomy](Project-Anatomy): the targets, the install tree and the packages a project ends up with

## Guides

- [Starting A Project](Starting-A-Project): the scaffolder, for a repository that does not exist yet, and the first day after
- [Troubleshooting](Troubleshooting): what breaks, what it looks like, and what settles it
- [What Adopting It Measured](What-Adopting-It-Measured): six libraries, before and after
