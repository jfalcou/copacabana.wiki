Measuring what every translation unit costs to compile, and where that cost goes.

Both attach a clang flag to an `INTERFACE` target, so everything linking against it is measured and
nothing else is. Both take that target as their first argument, positionally, and both stop the
configure under any other compiler: GCC has no `-fproc-stat-report` and no `-ftime-trace`.

## `copa_setup_compile_cost`

Records the peak memory and the CPU time of every unit, and adds the targets that measure and report.

```cmake
copa_setup_compile_cost( <target> [PREFIX <name>] [DEPENDS <target>] [BASELINE <csv>] )
```

**Parameters**

| Name | Default | Effect |
|---|---|---|
| `<target>` | required | the interface target carrying the flag |
| `PREFIX` | the lowercased project name | prefix of the generated targets |
| `DEPENDS` | `<prefix>-test` | the target building the units to measure |
| `BASELINE` | `COPA_COMPILE_COST_BASELINE`, else none | an earlier CSV, for a delta column |

**Creates**

- `<prefix>-compile-cost`, which drops the CSV and rebuilds `DEPENDS` from a clean tree
- `<prefix>-compile-cost-report`, which turns the CSV into `compile-cost/summary.md`, written for a job
  summary, and `compile-cost/<prefix>-compile-cost.md`, one row per unit, both under the build tree

**Sets**

- `-fproc-stat-report=<build>/compile-cost/<prefix>-compile-cost.csv` as an `INTERFACE` compile
  option, and the same as an `INTERFACE` link option

**Notes**

- clang appends one line per compiler process, with the wall time, the CPU time and the peak resident
  memory of that process. Being per process, the figures do not move with `-j`, and writing them costs
  nothing measurable.
- The same flag on the link line records the linker too, under its own name in the first column, so a
  line whose program is not the compiler measures an executable rather than a unit. The report keeps
  the two apart: an executable is in neither the unit count nor the totals, and has its own table.
- The measurement rebuilds what it measures. clang appends, so a line left by an earlier build would
  be added to rather than replaced, and a unit the build found up to date writes no line at all. The
  rebuild takes its parallelism from `CMAKE_BUILD_PARALLEL_LEVEL`, as any `cmake --build` does.
- Peak memory is never summed in the report: the peaks belong to processes that do not run at the
  same time, and their total matches no quantity a machine has to hold. What is stated instead is
  the heaviest unit, the median and the ninth decile. CPU time is summed, because compiling two
  units really does cost the sum of the two.
- The delta flags a unit that grew by more than 5 % and 16 MiB. Across two runs of identical code on
  a hosted runner, peak memory repeats to the megabyte where CPU time moves by a fifth: read a
  memory delta as a signal and a time delta of that order as noise.
- `COPA_COMPILE_COST_BASELINE` is how the [workflow](Reusable-Workflows#compile-cost) hands the
  reference it downloaded, so a project has nothing to plumb for the delta.
- The documentation ships `compile-cost.html`, a reader for the CSV a run attaches: drop a
  measurement in, a baseline beside it, and read the distribution, the modules and every unit, with
  each chart saved as a PNG on demand. It reads the file in the tab and sends it nowhere.

## `copa_setup_time_trace`

Breaks the cost of a unit down by phase, template and function, and ranks it across the build.

```cmake
copa_setup_time_trace( <target> [PREFIX <name>] [DEPENDS <target>] [SCAN <dir>] )
```

**Parameters**

| Name | Default | Effect |
|---|---|---|
| `<target>` | required | the interface target carrying the flag |
| `PREFIX` | the lowercased project name | prefix of the generated target |
| `DEPENDS` | `<prefix>-test` | the target building the units to trace |
| `SCAN` | `<build>/test` | the tree the traces are collected from |

**Creates**

- `<prefix>-time-trace`, which drops the traces and objects an earlier build left under `SCAN`,
  rebuilds `DEPENDS`, and writes the ranking to `time-trace/` under the build tree

**Sets**

- `-ftime-trace` as an `INTERFACE` compile option

**Requires**

- [ClangBuildAnalyzer](https://github.com/aras-p/ClangBuildAnalyzer), taken from the path when it is
  there and built from source otherwise, at 1.6.0

**Notes**

- This is the expensive tier, and it answers a different question than the other one: which headers,
  templates and functions the time inside a unit went to. It slows compilation down and writes about
  a megabyte per unit, which is why it is a local target and not something a CI runs.
- `SCAN` defaults to the test tree rather than the whole build directory: ClangBuildAnalyzer built
  from source drops its own sources under `_deps`, and those ship thirty-odd JSON fixtures the
  aggregation would take for traces.
- The cleanup is a step of the target rather than a target of its own: nothing orders a custom
  target before the build of another one, and a tree where half the traces are left from an earlier
  build aggregates two states with nothing saying so.
