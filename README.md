# courant-action

**Courant in a GitHub workflow: an independent, deterministic `accept`, `reject` or
`insufficient` for each simulation run a repository names, and the evidence for it.**

Courant reads an OpenFOAM run (the case directory and the solver's log) and decides whether it is
valid, and, against the task specification it was asked to meet, whether it is the problem that
was asked. Deterministic code decides every verdict; no language model is in the verdict's path.
This action installs the published Courant binary, runs `courant gate` on the runs you name,
writes one row per run to the job summary, keeps each run's evidence pack as a workflow artefact,
and, by default, fails the check unless every run is accepted.

Courant itself, its documents and its releases: [github.com/courantdev/courant](https://github.com/courantdev/courant)
and [courant.dev](https://courant.dev).

## Usage

```yaml
- uses: courantdev/courant-action@v1
  with:
    paths: runs/*
```

Each match of `paths` is a case directory or a solver log. Repositories rarely commit solver
output, so a workflow usually runs or fetches the case in one job, keeps its output as an
artefact, and verifies it in the next. [`examples/courant.yml`](examples/courant.yml) is that
workflow, ready to copy to `.github/workflows/courant.yml`: replace its stand-in step with the
one that runs your case.

With a task specification locked before the run (`courant spec lock`):

```yaml
- uses: courantdev/courant-action@v1
  with:
    paths: runs/*
    spec: specs/task.json
    spec-sha256: <the hash the specification was locked at>
```

A `courant.toml` at the repository root can name the runs, outputs, specifications and settings
instead; an input adds to it and overrides its top-level keys.

## Inputs

| Input | Default | What it is |
|---|---|---|
| `paths` | | Case globs, one per line or comma-separated, relative to `working-directory`: case directories or solver logs (`.log`, `.log.gz`). Optional when `courant.toml` names them |
| `outputs` | | Where each run's log and results are when they are not in the case: a directory with one entry per run name, such as a downloaded artefact. A run with no output there fails the check |
| `spec` | | The task specification (`courant.spec/1`) the runs were asked to meet |
| `spec-sha256` | | The hash the specification was locked at. Required with `spec` |
| `log` | | The solver log of the one case `paths` names, whatever it is called (a scheduler's `slurm-*.out`). This action always writes evidence packs, so the log must lie inside the case: a log outside it is refused and the check exits `4` |
| `fail-on` | `not-accept` | `not-accept` fails on anything but accept; `reject` lets an insufficient run pass, and the summary says so. A void or invalid specification, a run with no output and an unreadable input fail the check either way |
| `pack-store` | | A path in the repository where each evidence pack is also kept. Without it the packs are only workflow artefacts, which expire |
| `courant-version` | this tag's release | The Courant release to install, such as `1.0.0`, or `latest`. A release named here is also required: the check refuses any other `courant`, with `install: false` too. Left at the default, this tag's release is installed and none is required |
| `config` | `courant.toml` | The settings file, when it is not at the repository root |
| `working-directory` | `.` | The directory the globs are relative to |
| `install` | `true` | `false` uses the `courant` already on `PATH`, whatever its version unless `courant-version` names one |
| `checks` | `default` | `next` also runs the checks that ship behind a flag for one minor release before they are on by default; each verdict records which |
| `timeout` | Courant's | Seconds to read one run before it is stopped (`0`: no limit); a stopped run has no verdict and the check exits `4`. Each run's HTML report is drawn after its verdict within a limit of its own, the same number of seconds, so a run can take up to twice `timeout`; a report not drawn in time is missing alone, and its verdict stands. A value that is not a number of seconds, 0 or more, is a usage error: the check exits `64` and nothing is judged |

## Outputs

| Output | What it is |
|---|---|
| `exit-code` | `0` the check passes; `1` a run fails it; `4` something could not be judged; `64` an input the command cannot take (a `timeout` that is not a number of seconds) |
| `document` | The path of the gate's document, `courant.gate/1` (JSON): the counts and each run's verdict, tier and zone |
| `accept`, `reject` | The number of runs accepted, rejected |
| `insufficient` | The number of runs judged insufficient, apart from `insufficient-tier2` |
| `insufficient-tier2` | The number of runs insufficient only because Courant reads their OpenFOAM version and has not measured it (tier 2); a tier 2 run insufficient for another reason is counted in `insufficient` |
| `unjudged` | The number of runs that could not be judged |
| `total` | The number of runs named |
| `packs` | The directory the evidence packs were written to |
| `artefact` | The name of the workflow artefact this use uploaded, unique in the workflow run |

`courant gate` writes `document` and the counts itself, from Courant 1.0.0; under an older
`courant-version` they are empty. `exit-code`, `packs` and `artefact` are set under every version.
The Markdown summary is in the step's log as well as the job summary.

## What it leaves

- **The job summary**: one row per run with its verdict, the rule that decided it and its basis.
  With `checks: next`, each row also gives the run's tier (1 a measured OpenFOAM version, 2 read
  and not measured, 3 not supported) and zone (1 a measured kind of case, 2 read whole and its
  kind not measured, 3 not read whole), and the summary lists every reason of every run, each
  path in it written relative to the repository rather than the runner. Then why the check
  failed, run by run.
- **One artefact per use**, named `courant-<job>-` and six characters (the `artefact` output),
  unique in the workflow run: a second use in the same job, a matrix leg or a re-run never
  overwrites it. It holds each run's evidence pack (`packs/`), its HTML report (`reports/`) and
  the gate's document (`courant-gate.json`). A run whose report could not be drawn keeps its
  verdict and its pack and has no report: the step's log says why, and a note at the foot of the
  job summary names the run.
- **Annotations** on the workflow run: an error for each rejected run, a warning for each other run
  that fails the check, each naming the run, its verdict and every reason.

```yaml
- uses: courantdev/courant-action@v1
  id: courant
  with:
    paths: runs/*
- if: always()
  run: echo "${{ steps.courant.outputs.accept }} of ${{ steps.courant.outputs.total }} accepted"
```

## Versions and tags

- Each Courant 1.x release `X.Y.Z` gets the tag `vX.Y.Z` here, on a commit whose `action.yml`
  installs Courant `X.Y.Z` unless `courant-version` says otherwise. A `vX.Y.Z` tag is never moved
  or deleted.
- `v1` is moved to that commit at each 1.x release, so `@v1` follows the newest 1.x.
- A Courant 2.0 starts `v2`; `v1` stays at the last 1.x.
- To pin, use the full commit a release tag points at, with the tag as a comment. The commit fixes
  both the action and the Courant release it installs:

  ```yaml
  - uses: courantdev/courant-action@<the full commit SHA of vX.Y.Z>  # vX.Y.Z
  ```

The same action is also published inside Courant's own repository, as
`courantdev/courant/.github/actions/courant-gate@vX.Y.Z`; there `courant-version` defaults to
`latest`.

## What it needs, and what it touches

- No account, no token and no secret. `permissions: contents: read` is enough: the annotations
  and the artefact need no permission beyond it. Declare it in the workflow that uses the action
  (an action cannot declare its own), as `examples/courant.yml` does.
- The network is used twice: to download the release from
  [github.com/courantdev/courant](https://github.com/courantdev/courant/releases), which the
  installer checks against the release's `SHA256SUMS` and that file's Ed25519 signature before it
  runs anything, and to upload the artefact. The check itself uses no network. The one action it
  uses, `actions/upload-artifact`, is pinned by commit.
- It reads the repository and writes only the job summary, the step outputs, the annotations, the
  artefact's directory under the runner's temporary directory, and `pack-store` when you name
  one.

## Licence

Apache-2.0 (see [LICENSE](LICENSE) and [NOTICE](NOTICE)).
