The CMake and CI infrastructure a C++ library needs, written once.

## Reference

- [CMake Functions](CMake-Functions): the `copa_*` functions, what each takes and what it writes
  - [Packaging And Install](Packaging-And-Install): version, install rules, package config, standalone header, CPack
  - [Test Targets](Test-Targets): the aggregates, the units, and the sources that have to be rejected
  - [Sanitizers And Coverage](Sanitizers-And-Coverage): the instrumentation and what reports on it
  - [Compile Cost](Compile-Cost): what every unit costs to compile, and where that cost goes
  - [Documentation And Tooling](Documentation-And-Tooling): doxygen, the precompiled header, the git hooks
- [Reusable Workflows](Reusable-Workflows): the workflows a consumer calls by `uses:`
- [Composite Actions](Composite-Actions): `config` and `test`, for the matrices a project keeps
- [Project Anatomy](Project-Anatomy): the targets, the install tree and the packages a project ends up with

## Guides

- [Starting A Project](Starting-A-Project): the scaffolder, for a repository that does not exist yet
- [Return Of Experiments](Return-Of-Experiments): what six libraries adopting this measured
