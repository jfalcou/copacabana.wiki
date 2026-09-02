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

Migration is a reading pass over things nobody had read in a while. None of these were regressions: all
had been in production for months, under a warning count that was switched off, or that read only the
warnings naming a file and ignored everything Doxygen says about the configuration itself.

| | what it was | what settles it |
|---|---|---|
| 16 | `@addtogroup` commands turned into `@agmtogroup`, `@subtogroup` and their like, each header made from a copy of another with the function name replaced everywhere | `documentation.yml`, which reports what Doxygen said on every pull request |
| 4 | unclosed backticks and `@code` blocks swallowing the rest of their own comment | the same |
| 1 | Doxygen group declared inside itself | the same |
| 91 | `@godbolt` directives naming an example file nobody ever wrote | `@godbolt_todo`, which renders the name of the missing file rather than asking Doxygen for it |
| 4 | doc blocks behind a `PREDEFINED` guard belonging to another project, in a Doxyfile copied and never adapted | the shared fragment, which derives the guard from the project's own name |
| 1 | Godbolt button sending every example to another library's dependencies | `GODBOLT_LIBRARIES`, declared in CMake rather than buried in a copied HTML header |
| 3 | projects passing `-DNEDBUG` to Compiler Explorer, a typo for `NDEBUG` that defines nothing | `GODBOLT_OPTIONS`, same reason — one place to read rather than six |
| 9 | `@var` blocks naming a different function than the one they document, so the function is absent from the published documentation | nothing. Doxygen does not complain: the name exists, it is just not theirs |
| 2 | aliases pointing into a library the project does not depend on | nothing. Reading found them |

## What is left

The platform matrices. 904 lines across the six, of which **176 are the matrices themselves** — each
project's compilers, presets and images, which have to stay — and **658 are scaffolding**, the same job
declaration and two action calls written six times.

Hosting it runs into a GitHub constraint: a reusable workflow's `inputs` accept only string, number and
boolean, never an array. A shared `linux.yml` would take its matrix as a JSON string and `fromJSON` it,
trading six readable YAML matrices for six JSON blobs. Whether that is a gain is not obvious, which is
why it has not been done. It is tracked as
[#19](https://github.com/jfalcou/copacabana/issues/19).
