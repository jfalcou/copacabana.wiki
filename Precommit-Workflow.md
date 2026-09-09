Runs your hooks over every file, on a bare runner, the way `pre-commit run --all-files` does.

```yaml
jobs:
  precommit:
    name: Meta Checks
    uses: jfalcou/copacabana/.github/workflows/precommit.yml@<sha> # vN
```

**Inputs**

| Name | Default | Effect |
|---|---|---|
| `python-version` | `3.x` | the Python the hooks run under |
| `pre-commit-version` | `4.6.2` | the `pre-commit` release installed, pinned rather than floating |
| `timeout` | `120` | minutes a job may take, on `main` and not in v8 yet |

**Expects**

- a `.pre-commit-config.yaml` at the root, which
  [`copa_setup_precommit_hooks`](Documentation-And-Tooling#copa_setup_precommit_hooks) and the
  scaffolder both assume

**Produces**

- one job, `Pre-commit`, failing on the first hook that rewrote a file and showing the diff it wanted

**Notes**

- Name the calling job `Meta Checks`: the check then reads `Meta Checks / Pre-commit`, which is the
  context every project in the fleet requires in its ruleset. A job renamed here changes that
  context, and a required check that no longer exists blocks every merge while staying invisible.
- `pre-commit` is installed with `pip install --only-binary ":all:"`, so no dependency gets to run a
  setup script during install.
- The scaffolder writes this call into `ci.yml`, as the first job of the gate the matrices wait on.
- A hook that passes here but not on a laptop, or the reverse, is almost always the cache: the runner
  installs every hook's environment from scratch on each run.
