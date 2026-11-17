Builds and publishes on GHCR a Docker image of a project, on `main` only: a base image, the project installed
from its checkout, and two optional scripts of the project.

```yaml
name: Docker Image
on:
  push:
    branches: [main]
  workflow_dispatch:

concurrency:
  group: image-${{ github.ref }}
  cancel-in-progress: true

permissions:
  contents: read
  packages: write

jobs:
  image:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: jfalcou/copacabana/.github/actions/image@<sha> # vN
        with:
          project: mylib
          setup: docker/setup.sh
          finish: docker/finish.sh
```

**Inputs**

| Name | Default | Effect |
|---|---|---|
| `project` | required | lowercased project name, which names the user of the image and drives the CMake options |
| `image` | `ghcr.io/<owner>/<project>` | image to publish |
| `base` | `ghcr.io/jfalcou/compilers:v11` | image to start from |
| `directory` | `.` | root of the project in the checkout, the build context |
| `setup` | none | script run as root before the sources arrive, relative to `directory` |
| `finish` | none | script run from the sources after the install, relative to `directory` |
| `cmake-args` | none | extra arguments of the configure |
| `push` | `true` | `false` builds the image without publishing it |

**Produces**

- tags `YYYY.MM.DD` for the day of the build and the short commit, and `latest` on a build of the default
  branch, on `main` only
- a user `<project>`, with `/home/<project>` as working directory
- an install by `cmake --install`, with `<PROJECT>_BUILD_TEST` and `<PROJECT>_BUILD_DOCUMENTATION` off

**Notes**

- A setup script reaches the build alone, ahead of the sources, so its layer stays cached across commits. It
  installs what a base image lacks, such as a tool to download and verify.
- A finish script runs as root in a copy of the sources, with `COPA_HOME` naming the home directory of that user. It
  copies files an image ships beyond its install, and runs a smoke test. When it fails, the build fails and nothing
  is pushed.
- The sources and the setup script are mounted for their step and never copied, so no layer of the pushed
  image holds them, `.git` included, on `main` only. The home directory then belongs to the user.
- Layers are cached in the Actions cache: a cache tag in GHCR would show as its newest image.
- An `org.opencontainers.image.source` label names the repository, so `GITHUB_TOKEN` can push the image.
