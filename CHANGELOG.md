# Changelog

All notable changes to this mirror are documented here. The canonical
published history lives in the
[`Capsize-Games/spikeforge`](https://github.com/Capsize-Games/spikeforge)
monorepo (`packages/spikeforge-targets`); PyPI `spikeforge-targets`
builds from there, not from this repository.

## [Unreleased]

- Public-project audit (#11): fixed the red Python 3.10 CI by raising the
  floor to `>=3.11` across `pyproject.toml`, `capsize.json`, `ci.yml`, and
  the README badge (the family core pin `spikeforge~=0.6.3` requires
  `>=3.11`, so no 3.10 job could resolve dependencies); fixed the PRs
  Welcome badge target; added community health files (`CONTRIBUTING.md`,
  `CODE_OF_CONDUCT.md`, `SECURITY.md`, issue/PR templates); added README
  Usage with real CLI output, Features, Community, and Contributing
  sections; documented the PyPI-only release policy; extended PyPI
  `project.urls` and keywords; moved the fleet-audit note to `internal/`.

## [0.1.0] — mirror snapshot

- Source mirror of the monorepo `packages/spikeforge-targets` path at
  `0.1.0`: deployment-target adapters, event-driven energy accounting and
  reporting, sparse/event-driven runtime primitives, quantization, and the
  `spikeforge-targets` / `spikeforge-energy` console scripts.
