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

Set `diff-base` to scan the base commit too and add a before/after diff to the job summary. With `fail-on-new`, the
job fails when the pull request adds broken (or quantum-vulnerable) crypto. This is the check to put on pull requests
written by AI coding agents.

```yaml
on: pull_request

jobs:
  crypto-diff:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: Cbomly/xbomly-action@v1
        with:
          sbom: false
          diff-base: ${{ github.event.pull_request.base.sha }}
          fail-on-new: broken
```

Needs Xbomly 1.2.0 or later.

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

The `output` output is the results folder, for later steps.

## What it writes

`cbom.cdx.json` (crypto and software), `aibom.cdx.json`, `hbom.cdx.json`, `summary.md` and `findings.json`, plus
`diff.md` and `diff.json` when `diff-base` is set.
Samples are in [Cbomly/xbomly](https://github.com/Cbomly/xbomly/tree/main/samples).

Xbomly is free to use under its [licence](https://pypi.org/project/xbomly/). This Action's own files are MIT licensed.
Report false positives and missed detections in [Cbomly/xbomly](https://github.com/Cbomly/xbomly/issues).
