Builds and publishes on GHCR a Docker image of a project: a base image, the project installed from its
checkout, and two optional scripts of the project. The action exists on `main` only.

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
| `keep-on-runner` | `false` | `true` also keeps the image in the Docker of the runner, under its tags, so that a later step of the same job runs or opens it without pulling it, a build with `push: false` included |

**Produces**

- the tag of the short commit, and on a build of the default branch the tags `YYYY.MM.DD`, the day of the
  build, and `latest`
- a user `<project>`, with `/home/<project>` as working directory
- an install by `cmake --install`, with `<PROJECT>_BUILD_TEST` and `<PROJECT>_BUILD_DOCUMENTATION` off

**Notes**

- A setup script reaches the build alone, ahead of the sources, so its layer stays cached across commits. It
  installs what a base image lacks, such as a tool to download and verify.
- A finish script runs as root in a writable mount of the sources, whose changes are discarded, with
  `COPA_HOME` naming the home directory of that user. It copies files an image ships beyond its install,
  and runs a smoke test. When it fails, the build fails and nothing is pushed.
- The sources and the setup script are mounted for their step and never copied, so no layer of the pushed
  image holds them, `.git` included. The home directory then belongs to the user.
- Layers are cached in the Actions cache: a cache tag in GHCR would show as its newest image.
- An `org.opencontainers.image.source` label names the repository, so `GITHUB_TOKEN` can push the image.
