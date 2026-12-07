# Contributing to spikeforge-targets

Thanks for helping with the SpikeForge deployment targets and energy
accounting. This repository owns the `spikeforge_targets` import root:
deployment-target adapters, event-driven energy accounting, quantization,
and the optional Norse/Lava backend integrations.

## Ground rules

- The canonical publisher is the
  [`Capsize-Games/spikeforge`](https://github.com/Capsize-Games/spikeforge)
  monorepo: PyPI `spikeforge-targets` builds from
  `packages/spikeforge-targets` there. This repository is a source mirror;
  it has no release workflow and publishes nothing itself. See
  [`docs/release-policy.md`](docs/release-policy.md).
- Keep the targets-to-core dependency direction: targets may depend on
  `spikeforge` core, core never depends on targets.
- Keep backend SDKs (`norse`, `lava-nc`) optional extras with explicit
  skip/availability behavior. The CPU-only reference path is the
  supported default. Never claim a hardware backend result from the
  CPU-only baseline, and label energy numbers as estimates unless they
  were measured on a device.
- The Python floor (`>=3.11`) follows the family core pin
  (`spikeforge~=0.6.3` requires `>=3.11`); never re-add a version the
  core pin cannot install on. `tests/test_release_policy.py` guards the
  pin; if you touch `pyproject.toml` or `ci.yml`, it will check agreement.
- Be kind. The [code of conduct](CODE_OF_CONDUCT.md) applies everywhere.

## Setup

```bash
pip install "spikeforge~=0.6.3"
pip install -e ".[dev]"
```

Python 3.11–3.13. If the PyPI window for core is paused, install core
from the monorepo source as shown in the [README](README.md#installation).

## Checks before you push

```bash
ruff check .
pytest
```

Docs-only commits still run CI, and CI watches `main`: do not leave
`main` red. If CI fails on a version the core pin cannot install on,
fix the floor everywhere (`pyproject.toml`, `capsize.json`, `ci.yml`,
README badge) instead of working around one job.

## The main contributor path: spec-only targets

`spikeforge_targets/catalog.py` declares `spinnaker2`, `speck`, and
`xylo` as spec-only targets with no installable SDK integration yet (see
[`docs/targets.md`](docs/targets.md) for the per-target shipped-vs-spec-only
breakdown). Implementing or validating one of them is the most useful
contribution here:

1. Read [`docs/targets.md`](docs/targets.md) and the
   [core Targets-and-interop page](https://github.com/Capsize-Games/spikeforge/blob/main/docs/targets-and-interop.md)
   for what each target needs (SDK, op coverage, and what stays a
   declarative placeholder).
2. Derive every statement from `spikeforge_targets/backends/`,
   `spikeforge_targets/catalog.py`, and `spikeforge_targets/capability_matrix.py`;
   mark anything not tested against an SDK or hardware as unverified.
3. A new backend needs SDK-gated availability reporting, capability
   probing (an installed-but-unrecognized SDK reports unavailable,
   never trusted), tests that pin the skip behavior, and an update to
   [`docs/targets.md`](docs/targets.md).

Open a pull request with the change and its verification notes; the
[PR template](.github/pull_request_template.md) asks for both.

## Filing issues

Use the [issue templates](.github/ISSUE_TEMPLATE/): bug report, feature
request, or backend/target proposal. One problem per issue, with
reproduction steps or the candidate SDK and op coverage spelled out.

## Security

Do not file public issues for vulnerabilities; see [SECURITY.md](SECURITY.md).
