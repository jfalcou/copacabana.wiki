# Return Of Experiments

Six libraries moved onto this repository between v4 and v6:
[TTS](https://github.com/jfalcou/tts), [SPY](https://github.com/jfalcou/spy),
[KUMI](https://github.com/jfalcou/kumi), [KYOSU](https://github.com/jfalcou/kyosu),
[RABERU](https://github.com/jfalcou/raberu) and [POLYFLOAT](https://github.com/jfalcou/polyfloat).

What follows is measured, not estimated: the numbers come from the repositories themselves, before and
after.

## What it removed

The headline is the wrong number to quote. Infrastructure across the six went from **16 849 lines to
2 344**, but 96% of that reduction is Doxyfiles, which were mostly Doxygen's own commented defaults —
text nobody read and nobody maintained.

The number that says something is what each project still *declares*:

| | Doxyfile settings, before | after |
|---|---:|---:|
| TTS | 279 | 11 |
| SPY | 299 | 10 |
| KUMI | 303 | 12 |
| KYOSU | 301 | 10 |
| POLYFLOAT | 297 | 10 |
| RABERU | 143 | 11 |
| **total** | **1 622** | **64** |

A setting is a decision someone can make differently from their neighbour. Each project used to carry
about three hundred; it carries ten, and they are the ten that belong to it — its name, its logo, where
to read, what to exclude.

The file count follows: **32 infrastructure files down to 18**, and — more useful — **exactly three per
project**, where the shape used to differ from one to the next.

## What divergence actually looked like

Colour is the case worth telling. Each project carried six hand-written `hsl()` values in a `color.css`
and three `HTML_COLORSTYLE_*` in its Doxyfile: nine numbers that could disagree.

**Three of the six disagreed.** RABERU served red pages while its Doxyfile asked for cyan, SPY served
green against purple, TTS had a saturation of 48 where the Doxyfile said 28. The stylesheet won every
time, being loaded last — so the number in the build was never the number on the site, and nobody had
noticed.

Three numbers in one place now, six CSS variables derived from them. The disagreement is not fixed; it
is unrepresentable.

## What adopting it turned up

Migration is a reading pass over things nobody had read in a while.

**POLYFLOAT** had the most, its Doxyfile being KYOSU's copied and never adapted: `PREDEFINED` named
`KYOSU_DOXYGEN_INVOKED` where the code writes `POLYFLOAT_DOXYGEN_INVOKED`, so four blocks documented
nothing, and the Godbolt button sent every example to KYOSU's libraries. Sixteen `@addtogroup` commands
had become `@agmtogroup`, `@subtogroup` and their like, each header made from a copy of `add.hpp` with
the function name replaced everywhere — inside the Doxygen command as well. Seven `@var` blocks named a
different function than the one they documented: `hi`, `md` and `lo` all declared as `real`, four
predicates all declaring themselves `is_eqz`. And 91 `@godbolt` directives named an example file nobody
ever wrote. 162 warnings in all, none of them reported before.

**KUMI** had `inner_product` and `reverse` both opening with `@var apply`. Neither appeared in its
published tagfile, so neither was documented on the site, while `apply` carried three descriptions of
which two were about something else.

**SPY** credited its contributors with a bare `@name`, which Doxygen reads as a command, and wrote
"implementation defined" as markdown bold inside a C++ declaration — which `clang-format` had long since
read as operators and reformatted into stray asterisks.

**RABERU** declared a Doxygen group inside itself, and carried two aliases pointing at a `kwk::view`
belonging to another library entirely.

Three of them passed `-DNEDBUG` to Compiler Explorer, a typo for `NDEBUG` that defines nothing, so every
example had been running with assertions on since the option was written.

None of these were regressions. They had been in production for months, and the warning count that would
have reported them was switched off — or, in one case, was reading only the warnings that name a file,
and silently ignoring everything Doxygen says about the configuration itself.

## What it cost

Two things, worth knowing before starting.

**A shared fragment is only as good as the check that reads its output.** Three defects in Copacabana
itself survived because they produced no warning: a header whose one substituted value reached the page
as the literal `$(DOXYGEN_PROJECT_URL)` on every published site for two months, a stylesheet copied onto
itself on every run, and a copy button drawn on top of another. Reading the generated page, rather than
the configuration that made it, is what found all three.

**Two pins per consumer, and only one is maintained.** The CI pin — the `uses:` SHA — is rewritten by
Dependabot, `github-actions` being an ecosystem it knows. The CMake pin — `GIT_TAG` in `CPMAddPackage`
— is moved by nothing, no ecosystem knowing about CPM. TTS, KUMI and SPY sat two major versions behind
on the CMake side while their workflows kept up, and nobody saw it. They are changed together or they
drift.

One more, learned the hard way: **a file that looks dead may only be dead under the version you read
it with.** Removing a hand-written `<name>-config.cmake` from TTS was correct against v5, which generates
one — and broke the install of five consumers still pinning v4, which copies it. CPM keeps the first
declaration it sees, so a migrated project runs under whatever Copacabana its consumer pins, not its own.

## What is left

The platform matrices. 904 lines across the six, of which **176 are the matrices themselves** — each
project's compilers, presets and images, which have to stay — and **658 are scaffolding**, the same job
declaration and two action calls written six times.

Hosting it runs into a GitHub constraint: a reusable workflow's `inputs` accept only string, number and
boolean, never an array. A shared `linux.yml` would take its matrix as a JSON string and `fromJSON` it,
trading six readable YAML matrices for six JSON blobs. Whether that is a gain is not obvious, which is
why it has not been done. It is tracked as
[#19](https://github.com/jfalcou/copacabana/issues/19).
