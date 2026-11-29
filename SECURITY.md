# Security policy

## Supported versions

`spikeforge-targets` is pre-1.0. Only the latest `main` (and the latest
monorepo-published PyPI release, built from `packages/spikeforge-targets`
in [`Capsize-Games/spikeforge`](https://github.com/Capsize-Games/spikeforge))
receives security fixes.

## Reporting a vulnerability

Email `contact@capsizegames.com` with a description of the issue, the
affected version or commit, and reproduction steps if you have them.

- Do **not** open a public issue for a suspected vulnerability.
- Expect an acknowledgement within 5 business days.
- We will coordinate a fix and disclosure timeline with you before any
  public mention.

## Scope notes

Energy figures from `spikeforge_targets.energy` and the `spikeforge-energy`
console script are declared cost-table estimates, not device measurements —
an estimation error is a bug report, not a vulnerability, unless it bypasses
a stated safety check. Reports about backend availability probing (an
installed-but-unrecognized SDK trusted as available), cache-path handling,
or malicious data reaching the optional Norse/Lava SDKs are particularly
welcome. Upstream SDK flaws themselves should be reported to their own
publishers as well.
