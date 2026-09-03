A project's `Doxyfile` says what belongs to the project, and includes the shared fragment for the
rest. Ten lines is a normal size for it, and these are the ten:

```
PROJECT_BRIEF          = "What the library does, in one line"
PROJECT_LOGO           = logo.svg

## What to read, and where the @include of a snippet looks for its file
INPUT                  = ../include .
INCLUDE_PATH           = ../include
EXAMPLE_PATH           = ../test .

## How much of a page to unfold
SEPARATE_MEMBER_PAGES  = YES
TOC_INCLUDE_HEADINGS   = 5

## What the fleet shares, last so that it wins over anything above
@INCLUDE               = $(DOXYGEN_ASSETS)/base.doxyfile
```

## The order matters

Doxygen reads a Doxyfile top to bottom and the last value wins, so the `@INCLUDE` goes **after** the
project's own settings: what the fragment names is what a project's value gets overridden by, and that
is deliberate for the settings the theme requires. Anything a project **appends** to a list goes after
the line, with `+=`:

```
@INCLUDE               = $(DOXYGEN_ASSETS)/base.doxyfile

HTML_EXTRA_FILES      += card.png
PREDEFINED            += "MYLIB_ABI=inline"
HTML_EXTRA_STYLESHEET += mine.css
```

`PROJECT_NAME`, `PROJECT_NUMBER`, `OUTPUT_DIRECTORY`, the tagfile and the `PREDEFINED` guard are derived
from the project's name and version through the environment `copa_setup_doxygen` exports, so a
Doxyfile copied from another project documents this one.

## What the fragment decides

`copacabana/cmake/asset/base.doxyfile`, read through `$(DOXYGEN_ASSETS)`:

- **the theme**: doxygen-awesome and its sidebar-only variant, `custom.css`, the generated `color.css`,
  the header generated from `base.html.in` and the footer, plus the four settings the sidebar-only
  layout does not work without, stated even where they are doxygen's defaults so that a Doxyfile
  turning the index off is overridden
- **the colours**: `HTML_COLORSTYLE_HUE`, `_SAT` and `_GAMMA` from the same triplet `color.css` is
  written from, so the widgets doxygen tints and the stylesheet the theme reads cannot drift apart
- **where things go**: `OUTPUT_DIRECTORY` and `HTML_OUTPUT`, the tagfile named after the project,
  `TAGFILES` from what `copa_setup_doxygen` downloaded
- **what a page shows**: undocumented classes and members hidden, inherited members inlined, no include
  lists, no graphs, no bug, test or todo lists, `SHOW_FILES` off
- **the guard**: `PREDEFINED = <PROJECT>_DOXYGEN_INVOKED`, so code can hide an implementation from the
  pages, with `EXPAND_ONLY_PREDEF` and `MACRO_EXPANSION` so that an interface written through macros
  reads as it is written
- **the aliases**: `@godbolt{file}`, `@godbolt_todo{file}`, `@groupheader`, `@subgroupheader`, the
  `@tab_begin` / `@tab{name}` / `@tab_end` markup doxygen-awesome-tabs animates, and the named
  requirement links, `@callable`, `@container`, `@iterator`, `@raiterator`, `@regular`,
  `@semiregular`, `@swappable`, `@nullable`
- **the scripts**: `godbolt.js`, `copacabana.js`, the doxygen-awesome fragment copy button, paragraph
  links and tabs, and `compile-cost.html`, the reader the [compile cost](Compile-Cost) measurement
  opens in
- **MathJax**, from a CDN

The fragment is read through `INPUT_FILTER` as well: `filter.py` runs over every source with the
project's prefix, which is how a doc comment written for another project's guard is caught.
