What a link to the documentation unfurls into, on GitHub, Slack, Mastodon or a chat: a title, a line
of prose and an image. None of it can be worked out by copacabana, so it comes from two files a
project keeps beside its `Doxyfile`.

## `head.html`

Copied verbatim into the generated `<head>` by [`copa_setup_doxygen`](Documentation-And-Tooling#copa_setup_doxygen),
and nothing is emitted without it:

```html
<meta name="description" content="What the library does, in one line" />
<link rel="canonical" href="https://example.org/mylib/" />
<meta property="og:title" content="MYLIB - What it is" />
<meta property="og:description" content="What the library does, in one line" />
<meta property="og:type" content="website" />
<meta property="og:url" content="https://example.org/mylib/" />
<meta property="og:image" content="https://example.org/mylib/card.png" />
<meta name="twitter:card" content="summary_large_image" />
<meta name="twitter:image" content="https://example.org/mylib/card.png" />
```

The URLs are absolute, the image included: the sites that read these tags fetch them from elsewhere,
and a relative path resolves to nothing there.

## `card.png`

The image is the logo with the project's name beside it, written in the dark shade of the theme, the
colour `copa_setup_doxygen` derives for `--primary-dark-color`. `tools/make-card.py` draws it from the
logo and the same colour triplet the `CMakeLists.txt` declares:

```bash
tools/make-card.py doc/logo.svg MYLIB --hue 189 --saturation 48 --lightness 48 --output doc/card.svg
```

Writing the SVG needs nothing installed. The PNG the unfurlers want comes from a converter, run by the
script when one is on the path, `rsvg-convert`, `resvg` or `inkscape`, and by hand otherwise:

```bash
npx @resvg/resvg-js-cli doc/card.svg doc/card.png
```

ImageMagick's own SVG renderer mangles text, keeping the first letter of a name; use one of the above.

The PNG is committed beside the `Doxyfile` and published with the pages by adding it after the
`@INCLUDE` line:

```
HTML_EXTRA_FILES      += card.png
```

Nothing regenerates it at build time: the card changes when you ask for it.
