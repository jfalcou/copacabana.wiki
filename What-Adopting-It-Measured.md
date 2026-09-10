Six libraries moved onto this repository between v4 and v6:
[TTS](https://github.com/jfalcou/tts), [SPY](https://github.com/jfalcou/spy),
[KUMI](https://github.com/jfalcou/kumi), [KYOSU](https://github.com/jfalcou/kyosu),
[RABERU](https://github.com/jfalcou/raberu) and [POLYFLOAT](https://github.com/jfalcou/polyfloat).

What follows is measured, not estimated: the numbers come from the repositories themselves, before and
after.

## Infrastructure removed

The headline is the wrong number to quote. Infrastructure across the six went from **16 849 lines to
2 344**, but 96% of that reduction is Doxyfiles, which were mostly Doxygen's own commented defaults, text
nobody read and nobody maintained.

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
about three hundred; it carries ten, and they are the ten that belong to it, its name, its logo, where
to read, what to exclude.

The file count follows: **32 infrastructure files down to 18**, and, more to the point, **exactly three per
project**, where the shape used to differ from one to the next.

## Shape of the divergence

Colour is the case worth telling. Each project carried six hand-written `hsl()` values in a `color.css`
and three `HTML_COLORSTYLE_*` in its Doxyfile: nine numbers that could disagree.

**Three of the six disagreed.** RABERU served red pages while its Doxyfile asked for cyan, SPY served
green against purple, TTS had a saturation of 48 where the Doxyfile said 28. The stylesheet won every
time, being loaded last, so the number in the build was never the number on the site, and nobody had
noticed.

Three numbers in one place now, six CSS variables derived from them. The disagreement is not fixed; it
is unrepresentable.

## Defects it turned up

Migration is a reading pass over things nobody had read in a while. **120 defects across the six**,
none of them a regression: all had been in production for months, under a warning count that was
switched off, or that read only the warnings naming a file and ignored everything Doxygen says about
the configuration itself. Ninety-one were `@godbolt` directives naming an example nobody ever wrote;
the rest were misspelled commands, comments left unclosed, and Doxyfile settings inherited from a
neighbour along with its typos.

None of them needed a fix so much as a place they could not hide in. What each one runs into now is in
[Troubleshooting](Troubleshooting): the warning count `documentation.yml` reports on every pull
request, and the Godbolt libraries and options declared in the `copa_setup_doxygen` call rather than
buried in a copied HTML header.

## Platform matrices

The platform matrices, `linux`, `macos`, `windows` and `nvidia`: 904 lines across the six, most of it
the same job written six times. Hosting them ran into a GitHub constraint, a reusable workflow taking
no array as input. The answer was not to pass the matrix but to read it: [`matrix.yml`](Matrix-Workflow)
takes the path of a file the calling repository keeps, and the rows stay exactly as they were written,
comments included. What each project keeps is its rows; the job around them is written once.
