`tools/new-project.py` writes a repository copacabana can build, test, document and package:

```bash
tools/new-project.py path/to/mylib             \
     --remote  https://github.com/you/mylib    `# required: where it will live` \
     --name    mylib                           `# when it differs from the directory` \
     --brief   "What it does"                  `# one line, and it reaches the pages` \
     --presets native,cross                    `# default native` \
     --no-standalone                           `# --standalone is the default`
```

Everything can come from a file instead:

```bash
tools/new-project.py path/to/mylib --config mylib.json
```

`--remote` has no default: where a repository will live is not something the script can work out, and
a guess would put someone else's account in the generated project's documentation, CI and README. It
also decides which continuous integration is written — GitHub Actions on GitHub, a `.gitlab-ci.yml` on
GitLab, none elsewhere.

`--presets` picks among the groups `native`, `cross`, `cuda` and `intel`, rather than shipping the whole
matrix to a project that needs one row of it. `--no-standalone` leaves out the single-header target for
a library that cannot be flattened into one.

The name reaches a namespace, a CMake target and an option prefix, so it has to be an identifier
everywhere: lowercase, starting with a letter.

What it copies is `tools/template`, a working project named sample. A job in this repository scaffolds
one, configures it and builds what it declares, so the template cannot drift from what copacabana
expects without saying so.
