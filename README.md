# spikeforge-targets

[![CI](https://github.com/Capsize-Games/spikeforge-targets/actions/workflows/ci.yml/badge.svg)](https://github.com/Capsize-Games/spikeforge-targets/actions/workflows/ci.yml)
[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://capsizegames.com/discord)
[![Status: pre-1.0](https://img.shields.io/badge/status-pre--1.0-orange.svg)](pyproject.toml)
[![License: BSD-3-Clause](https://img.shields.io/badge/License-BSD_3--Clause-blue.svg)](LICENSE)
[![Python 3.11–3.13](https://img.shields.io/badge/python-3.11%20%7C%203.12%20%7C%203.13-3776AB.svg)](https://www.python.org/downloads/)
[![Ruff](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json)](https://github.com/astral-sh/ruff)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/Capsize-Games/spikeforge-targets/blob/main/CONTRIBUTING.md)

Deployment targets, event-driven energy accounting, and backend execution
adapters for the [spikeforge](https://github.com/Capsize-Games/spikeforge)
spiking-neural-network interpreter.

## Features

- **Deployment targets**: `reference` (in-process, no SDK), `norse` and
  `lava_loihi2` (optional extras), plus declared `spinnaker2`, `speck`,
  and `xylo` entries whose SDK integrations do not exist yet.
  See [`docs/targets.md`](docs/targets.md) for the per-target
  shipped-vs-spec-only reference.
- **Energy accounting**: event-driven op counts with declared cost-table
  energy and latency estimates, and dense-baseline comparison reports.
- **Capability matrix**: per-target supported primitives, constraints,
  and substitutions, reporting targets unavailable when their SDK is absent.
- **Quantization and rewrites**: per-tensor int8 and uint8 weight quantization
  and target-specific substitution passes over emitted graphs.

`spikeforge-targets` owns the `spikeforge_targets` import root:

- `spikeforge_targets.backends`: execution adapters (reference, norse, lava).
- `spikeforge_targets.energy`: event-driven energy cost accounting and reporting.
- `spikeforge_targets.event_runtime`: sparse/event-driven runtime primitives.
- `spikeforge_targets.capability_matrix`: the consumer view of the target
  table (`classify`/`compare_targets`).
- `spikeforge_targets.cli` / `spikeforge_targets.energy.cli`: the
  `spikeforge-targets` and `spikeforge-energy` console scripts.

## Installation

```bash
pip install spikeforge-targets
```

`spikeforge-targets` is pre-1.0 and requires Python 3.11–3.13 (matching
`requires-python >=3.11` in `pyproject.toml`, which follows the
`spikeforge~=0.6.3` core pin).

To install this standalone mirror (`0.1.0`) from source, install the core
dependency first:

```bash
pip install "spikeforge~=0.6.3"
pip install "git+https://github.com/Capsize-Games/spikeforge-targets.git@main"
```

If the PyPI release for core is unavailable, install core from the monorepo
source:

```bash
pip install "git+https://github.com/Capsize-Games/spikeforge.git@main#subdirectory=packages/spikeforge"
```

The optional `norse` and `lava` extras gate the corresponding backend SDKs:

```bash
pip install "spikeforge-targets[norse]"
pip install "spikeforge-targets[lava]"
```

## Release provenance and family compatibility

PyPI `spikeforge-targets` publishes from `packages/spikeforge-targets` in
the [`Capsize-Games/spikeforge`](https://github.com/Capsize-Games/spikeforge)
monorepo, not from this standalone mirror. This repository has no release
workflow and publishes no PyPI artifacts or GitHub releases; the empty
Releases tab here is intentional.

The monorepo `release.yml` workflow publishes `<distribution>-v<version>`
tags through a per-distribution trusted publisher and refuses a tag unless
the tag, `pyproject.toml`, and `compatibility.json` agree and the core pin
is `spikeforge~=<matrix core>`. This mirror tracks that matrix
(currently `spikeforge~=0.6.3`). See
[`docs/release-policy.md`](docs/release-policy.md) for the full ownership,
supported stack (`torch>=2.5`, CI Python 3.11–3.13 with CPU torch wheels,
Ruff/pytest floors), and downstream compatibility policy.

## Usage

Samples below were produced with `spikeforge` core `0.6.3` (the matrix pin),
Python 3.13, and no backend extras installed. Energy figures are declared
cost-table estimates, not device measurements.

List the deployment targets and their availability:

```bash
spikeforge-targets targets
```

Abbreviated (the full output also carries each target's supported primitives,
constraints, and substitutions):

```json
{
  "targets": [
    {
      "name": "reference",
      "kind": "reference",
      "description": "In-process NIR interpreter; no SDK required.",
      "extra": null,
      "available": true,
      "supported_count": 16
    },
    {"name": "lava_loihi2", "kind": "hardware", "extra": "lava", "available": false},
    {"name": "spinnaker2", "kind": "hardware", "extra": "spinnaker2", "available": false},
    {"name": "speck", "kind": "hardware", "extra": "speck", "available": false},
    {"name": "xylo", "kind": "hardware", "extra": "xylo", "available": false},
    {"name": "norse", "kind": "simulator", "extra": "norse", "available": false}
  ]
}
```

Check whether a topology deploys to a target (output abbreviated; the full
report also includes `nodes`, `constraints`, `validation`, `quantization`,
`rewrite`, and `notes`):

```bash
spikeforge-targets deploy --topology fc_small --target reference
```

```json
{
  "target": {"name": "reference", "kind": "reference"},
  "available": true,
  "deployable": true
}
```

Account ops as energy and latency (dense baseline by default; pass `--sparse`
for event-driven SOP counts):

```bash
spikeforge-energy account --topology fc_small --target reference --steps 4 --batch-size 1 --seed 0
```

```json
{
  "target": "reference",
  "estimate": true,
  "basis": "declared cost table",
  "timesteps": 4,
  "ops": {"sop": 101632, "mac": 101632, "ac": 3472},
  "efficiency": {"sop_over_mac": 1.0},
  "energy": {
    "sop_pj": 508160.0,
    "mac_pj": 508160.0,
    "ac_pj": 3472.0,
    "total_pj": 511632.0,
    "dense_pj": 511632.0
  },
  "latency": {"step_ns": 2000.0, "total_ns": 8000.0},
  "measured": null,
  "notes": [
    "estimate only; no device measured",
    "declared cost source: Declared in-repo order-of-magnitude estimate for the in-process x86 host; illustrative only, not measured on any device."
  ]
}
```

Compare against the dense baseline:

```bash
spikeforge-energy report --topology fc_small --target reference --steps 4 --batch-size 1 --seed 0
```

```json
{
  "report": {"target": "reference", "estimate": true, "...": "see account output above"},
  "comparison": {
    "max_abs": 0.0,
    "tolerance": 0.0001,
    "within_tolerance": true,
    "ops": {"sop": 10080, "mac": 101632, "ac": 3472, "timesteps": 4},
    "efficiency": {"sop_over_mac": 0.09918136020151133},
    "density": 0.10044642857142858
  }
}
```

## Community and support

- Chat: [Discord](https://capsizegames.com/discord).
- Bugs, feature requests, and backend/target proposals: use the
  [issue templates](.github/ISSUE_TEMPLATE/). A dedicated
  backend/target-proposal form spells out the SDK and op-coverage
  evidence a new target needs.
- Security reports: see [SECURITY.md](SECURITY.md) (private, not public
  issues).

## Contributing and development

Start with [CONTRIBUTING.md](CONTRIBUTING.md). The main contribution path
here is implementing or testing a spec-only target (`spinnaker2`, `speck`,
`xylo`; see [`docs/targets.md`](docs/targets.md) for what each one needs).
Good first issues are labelled `good first issue` / `help wanted`.

To set up a local development environment and run checks:

```bash
pip install "spikeforge~=0.6.3"
pip install -e ".[dev]"
ruff check .
pytest
```

Changes to release-relevant files are checked by
`tests/test_release_policy.py` (core pin and provenance wording).

## License

BSD-3-Clause. See [`LICENSE`](LICENSE). See [CHANGELOG.md](CHANGELOG.md)
for notable changes.

## Citation

`spikeforge-targets` is an extracted component of the
[spikeforge](https://github.com/Capsize-Games/spikeforge) toolkit and has no
independent research identity of its own. Cite the parent project's
`CITATION.cff` instead of adding a second one here.
