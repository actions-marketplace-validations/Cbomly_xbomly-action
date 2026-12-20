# Xbomly CBOM scan

A GitHub Action that runs [Xbomly](https://xbomly.com) on your repository: it inventories the cryptography in your
code, configuration, keys, certificates and dependencies, and writes CycloneDX 1.6 CBOM, SBOM, AI BOM and hardware
BOM files. A summary goes in the job summary and the files are uploaded as a build artifact. The scan runs
on the GitHub runner; nothing is sent to Xbomly.

**What is shared by default.** Everyone who can open a workflow run can read its summary and download its
artifacts. So both hold the *external* copy only: algorithm names, statuses and counts, with no file paths, line
numbers, source code, certificate subjects, hosts or owners. The full results stay on the runner for later steps
of the job (the `output` folder). To put the full evidence in the summary and the artifact, set
`evidence: internal`; do that only where everyone who can open the run may see your source code. Needs Xbomly
1.7.0 or newer: with an older pinned version nothing is shared, rather than sharing the internal files.

## Use

```yaml
name: CBOM
on: [push, pull_request]

jobs:
  cbom:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: Cbomly/xbomly-action@v1
        with:
          rules: pci-dss        # rule packs: https://xbomly.com/regulators/
          fail-on: high         # fail on high or critical issues; leave empty to never fail
```

## Check what a pull request changes

Set `diff-base` to scan the base commit too and compare the two. The job summary then opens with the comparison's
outcome, and the before/after diff follows it. This is the check to put on pull requests written by AI coding
agents.

```yaml
on: pull_request

jobs:
  crypto-diff:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: Cbomly/xbomly-action@v1
        id: xbomly
        with:
          sbom: false
          diff-base: ${{ github.event.pull_request.base.sha }}
          fail-on-new: broken      # or quantum-vulnerable
          on-review: warn          # the default; fail makes it strict
```

A comparison ends in one of four outcomes (Xbomly 1.9.0 or newer):

| Outcome | What it means | What the job does |
|---|---|---|
| Pass | Nothing below applies. "Pass, qualified" when something limits it, for example at-risk crypto that is no longer detected, which is not proof of removal | Continues. The qualifications are in the summary |
| Fail | The change adds crypto at or above `fail-on-new`, or weakens an existing use to it | Stops |
| Review required | Xbomly could not settle part of the change. A person decides | `on-review: warn` (default): continues with a warning. `on-review: fail`: stops |
| Not assessed | No `fail-on-new` level was set, so nothing was judged | Continues, and says so. Stops if a level was set and could not be judged |

An error always stops the job: a scan that did not finish, a base commit that could not be checked out, a results
file that was changed after Xbomly wrote it, or a comparison that could not be made.

**A job that continues is not a clean result.** `on-review` only decides whether the job stops. The outcome is
written as *Review required* in the job summary, in `diff.json` and in the `outcome` output whichever you choose.

**Expect *Review required* often.** Xbomly takes two findings to be the same without a person in one case only: the
file that holds them did not change at all. Any edit, rename or move of a file that holds at-risk crypto
(quantum-vulnerable crypto such as RSA and elliptic curves counts) ends in *Review required*, because Xbomly does not
parse code and cannot tell that the edit left the use as it was. That is why the default is a warning. Use
`on-review: fail` where a person should look at every such change before it merges.

What a comparison does not show is listed in every summary: key sizes other than RSA, values held in constants or
other files, a use rewritten to a different algorithm, new broken crypto in test or documentation files, and files the
scans left out.

### Your own policy

Use the outputs in a later step:

```yaml
      - if: steps.xbomly.outputs.outcome == 'review-required' && github.base_ref == 'main'
        run: |
          echo "Crypto review needed before merging to main" && exit 1
```

| Output | What |
|---|---|
| `outcome` | `pass`, `fail`, `review-required` or `not-assessed`. `unknown` with an Xbomly version before 1.9.0, which reports none. `error` when the comparison could not be made |
| `qualified` | `true` for a pass with stated qualifications |
| `enforcement` | `advisory` or `strict` |
| `new`, `weakened`, `review`, `no-longer-detected` | Counts of at-risk places |
| `output` | The results folder (internal evidence), for later steps |
| `shared` | The folder that was put in the summary and the artifact |

The base commit is scanned with the same name, rule packs, software list setting and `args` as the change.

### If you already use `fail-on-new`

Xbomly 1.9.0 changes what stops your job, in two ways:

- **Stricter.** A change that adds crypto at or above the level always stops the job, as before. So does a use
  that became weaker, and a file renamed together with an edit to its crypto line.
- **Looser by default, in one kind of change.** Until 1.8.0 an edited line of existing at-risk crypto was counted
  as new crypto and stopped the job: for example an RSA key size raised on its line, or one RSA call rewritten
  as another in the same function, at `fail-on-new: quantum-vulnerable`. From 1.9.0 that is *Review required*,
  which the default only warns about. Set `on-review: fail` to keep stopping on it.

If you pin this Action to a commit or to a version tag before 1.9.0 and do not pin `version`, the old Action
runs the new Xbomly and stops on every *Review required* without saying why. Update the Action, or set
`version: 1.8.0`.
Needs Xbomly 1.2.0 or later. With a pinned version before 1.9.0 there are no outcomes: the job stops when the
change adds crypto at or above `fail-on-new`, as before.

## Inputs

| Input | Default | What |
|---|---|---|
| `path` | `.` | Folder, file or container image to scan |
| `rules` | `baseline` | Rule packs, comma-separated, such as `pci-dss,eu` |
| `fail-on` | empty | Fail the job on issues this severe or worse: `critical`, `high`, `medium` or `low` |
| `sbom` | `true` | Also build the software list (SBOM) with Syft |
| `version` | latest | Xbomly version from PyPI |
| `output` | `xbomly-out` | Folder for the results |
| `evidence` | `external` | What the job summary and the artifact contain. `external`: algorithm names, statuses and counts, with no file paths, lines, code, certificate subjects, hosts or owners. `internal`: the full evidence, which quotes your source code |
| `artifact-name` | `xbomly-bom` | Name of the uploaded artifact; empty skips the upload |
| `args` | empty | Extra arguments for `xbomly scan` |
| `diff-base` | empty | Git ref or commit to compare against; writes `diff.md` and `diff.json` |
| `fail-on-new` | empty | With `diff-base`: fail if the change adds `broken` or `quantum-vulnerable` crypto |
| `on-review` | `warn` | With `diff-base`: `warn` lets the job continue with a warning on *Review required*, `fail` stops it. The outcome is never changed |

## What it writes

`cbom.cdx.json` (crypto and software), `aibom.cdx.json`, `hbom.cdx.json`, `summary.md` and `findings.json`, plus
`diff.md` and `diff.json` when `diff-base` is set.
Samples are in [Cbomly/xbomly](https://github.com/Cbomly/xbomly/tree/main/samples).

Xbomly is free to use under its [licence](https://pypi.org/project/xbomly/). This Action's own files are MIT licensed.
Report false positives and missed detections in [Cbomly/xbomly](https://github.com/Cbomly/xbomly/issues).
