# Deployment targets: shipped vs. spec-only

Shipped targets execute here when their SDK extra is installed;
spec-only targets exist only as declared capability rows so contributors
and readers can see what is (and is not) supported without running code.

The authoritative consumer view is the capability matrix
(`spikeforge_targets/capability_matrix.py`: `classify` and
`compare_targets`), built from the declared specs in
`spikeforge_targets/catalog.py` and resolved against the isolated SDK
probe (`spikeforge_targets/probe.py`). Executable behavior lives in
`spikeforge_targets/backends/` (`BACKENDS` in
`spikeforge_targets/backends/__init__.py`). Items not tested against real
hardware or an installed vendor SDK are marked **unverified**.

This page follows the vocabulary of the core
[Targets-and-interop page](https://github.com/Capsize-Games/spikeforge/blob/main/docs/targets-and-interop.md):
a *shipped* target has an SDK-gated backend adapter, and a *spec-only*
target is a declarative placeholder.

Quick check on any machine (no SDK needed for the matrix itself):

```bash
spikeforge-targets targets          # registry + live availability
spikeforge-targets deploy --topology conv_net --target speck
```

## Shipped targets

### `reference` (always available)

- Kind `reference`, no extra (`extra: None`), so
  `registry.available("reference")` is always `True`.
- Declares support for all 16 emitted primitives
  (`EMITTED_PRIMITIVES` in `spikeforge_targets/primitives.py`): no gaps
  and no substitutions, so `classify` never reports an unsupported node
  and `deployable` is `True`.
- Constraints: `dtype float32`, `timestep_ms 1.0`, `quantization none`.
- Backend: `ReferenceBackend` wraps the core `NirInterpreter`; `compile`
  returns the graph unchanged. This is the CPU-only baseline every other
  backend is compared against, never a hardware measurement.
- Energy: declared cost table
  (`spikeforge_targets/energy/costs/reference.json`, `measured: false`);
  figures are illustrative host estimates, not device measurements.

### `norse` (shipped, `norse` extra)

- Kind `simulator`; available only when the `norse` package imports
  (`probe.EXTRA_MODULES` maps `norse -> ("norse",)`, `BACKEND_MODULES` in
  `backends/api.py` maps `norse -> "norse"`, pip extra `[norse]` = `norse`
  in `pyproject.toml`). Without it, the target reports `available: false`
  and `compile_run` returns `status: "unavailable"` with an install note,
  never a faked result.
- Declared support: 13 of 16 primitives (all except `CubaLIF`, `Delay`,
  and `IF`). `IF` is substituted rather than dropped
  (`substitutions: {"IF": "LIF"}`): `substitute_ops.py` lowers `IF` to a
  near-zero-leak `LIF` approximation and reports any post-rewrite drift.
- Constraints: `dtype float32`, `timestep_ms 1.0`, `quantization none`.
- Backend: `NorseBackend` lowers a single linear chain onto Norse
  `LIF`/`LI` neuron modules (leak `p = 1 - exp(-1/tau)` to match the
  reference zero-order-hold step); stateless nodes reuse the shared torch
  ops. Branching or merging graphs and off-chain nodes are refused with a
  named reason, and every completed run carries the note
  `"executed on the Norse PyTorch simulator"`.
- Energy: declared cost table
  (`spikeforge_targets/energy/costs/norse.json`, `measured: false`);
  host-CPU simulator estimates only.

### `lava_loihi2` (shipped, `lava` extra)

- Kind `hardware`; available only when the `lava` package imports
  (`probe.EXTRA_MODULES` maps `lava -> ("lava",)`, `BACKEND_MODULES` in
  `backends/api.py` maps `lava_loihi2 -> "lava"`, pip extra `[lava]` =
  `lava-nc` in `pyproject.toml`). An absent SDK yields `available: false`
  and `status: "unavailable"`.
- Declared support: 13 of 16 primitives (all except `AvgPool2d`,
  `CubaLIF`, and `IF`). `AvgPool2d` is substituted via
  `substitutions: {"AvgPool2d": "SumPool2d"}` (implemented in
  `substitute_ops.py` as `SumPool2d` followed by a `Scale` of `1/area`).
- Constraints: `dtype float32`, `timestep_ms 1.0`,
  `quantization weight_int8`.
- Backend: `LavaBackend` lowers a linear chain onto Lava processes
  (`Dense` + `LIF`) and runs the Loihi 2 CPU emulator by default. An
  attached device is used only when explicitly opted in via
  `SPIKEFORGE_LAVA_DEVICE` (legacy fallback `SNN_LAVA_DEVICE`); the
  result's `path` and notes always name which path ran
  (`loihi2_emulator` vs. `loihi2_device`), so a simulation is never
  reported as a device measurement. The lowering is deliberately narrower
  than the declared spec: only dense `Affine`/`Linear` plus `LIF`/`LI`
  chains lower to Lava processes; convolution and pooling nodes are
  refused with the offending node named.
- Energy: declared cost table
  (`spikeforge_targets/energy/costs/lava_loihi2.json`, `measured: false`,
  order-of-magnitude figures from Davies et al., IEEE Micro 2018); not
  measured on this machine.

## Vendor simulator targets

`speck` and `xylo` now have executable software-simulator adapters registered
in `BACKENDS` (via `VendorBackend` in
`spikeforge_targets/backends/vendor_backend.py` and isolated runners in
`spikeforge_targets/backends/api/vendors.py`) and optional extras in
`pyproject.toml`:

- **`speck` (`[speck]` = `sinabs`)**: Verified against `sinabs==3.1.3` (which
  pins `nir<=1.0.4`). Runs `sinabs.layers.LIF` (`SingleSpike`, `MembraneReset`,
  `norm_input=False`) over `[batch, time, features]`. Reports
  `path: "speck_simulator"` and `estimate: true`. No physical chip is probed.
- **`xylo` (`[xylo]` = `rockpool[torch]`)**: Verified against
  `rockpool==3.1.0`. Uses `rockpool.nn.modules.torch.LIFNeuronTorch`
  (subtractive reset) over full `[batch, time, features]` tensors so per-item
  batch state is preserved. Reports `path: "xylo_simulator"` and
  `estimate: true`. No physical chip is probed.
- **`spinnaker2` (no PyPI extra)**: `VendorBackend` and capability probing
  remain registered, reporting `status: "unavailable"` when absent.
  `py-spinnaker2` is GitLab-only (`https://gitlab.com/spinnaker2/py-spinnaker2`)
  with `git+` dependencies (`PACMAN2`, `SpiNNMan2`) and `nir<=1.0.4` /
  `numpy<=2.3.4` pins, so it cannot be declared as a PyPI optional extra.

### `spinnaker2` (executable adapter; GitLab-only SDK)

- Matrix entry: kind `hardware`, extra `spinnaker2` (probe module
  `spinnaker2`), supports 15 of 16 emitted primitives (all except
  `CubaLIF`), no substitutions. Constraints: `dtype float32`,
  `timestep_ms 1.0`, `quantization weight_int8`. Energy table:
  `spikeforge_targets/energy/costs/spinnaker2.json` (`measured: false`).
- Implementation requirements: a `spinnaker2` pip extra in
  `pyproject.toml` wired to the SpiNNaker2 toolchain package; a `Backend`
  implementation (`available`, `compile`, `run` per `backends/base.py`)
  lowering target-ready graphs onto that toolchain and gating on its
  availability; verification that every declared non-`CubaLIF` primitive
  (including conv and pooling) executes; and tests pinning the
  unavailable-while-SDK-absent behavior.
- **Unverified**: whether probe module `spinnaker2` matches the current
  vendor toolchain package, and whether the 15-primitive support set
  matches real device behavior.

### `speck` (spec-only: one conv/LIF chain, no pooling)

- Matrix entry: kind `hardware`, extra `speck` (probe module `sinabs`),
  supports 8 of 16 primitives: `Input`, `Output`, `Conv2d`, `Linear`,
  `Flatten`, `LIF`, `Scale`, `Threshold` (`_SPECK_SUPPORTED` in
  `catalog.py`). Unsupported: `Affine`, `AvgPool2d`, `Conv1d`, `CubaLIF`,
  `Delay`, `IF`, `LI`, `SumPool2d`. No substitutions. Constraints:
  `dtype float32`, `timestep_ms 1.0`, `quantization weight_int8`. Energy
  table: `spikeforge_targets/energy/costs/speck.json` (`measured: false`).
- Implementation requirements: a `speck` pip extra wired to the SynSense
  toolchain package; a `Backend` implementation lowering the supported
  conv/LIF chain onto that toolchain; substitution or refusal rules for
  the 8 unsupported primitives; and availability gating with tests
  pinning the skip behavior.
- **Unverified**: whether probe module `sinabs` matches the current
  vendor toolchain package, and whether the 8-primitive support set
  matches real chip behavior.

### `xylo` (spec-only: low-power LIF fabric, no conv)

- Matrix entry: kind `hardware`, extra `xylo` (probe module `rockpool`),
  supports 9 of 16 primitives: `Input`, `Output`, `Affine`, `Linear`,
  `LIF`, `LI`, `Scale`, `Threshold`, `Delay` (`_XYLO_SUPPORTED` in
  `catalog.py`). Unsupported: `AvgPool2d`, `Conv1d`, `Conv2d`, `CubaLIF`,
  `Flatten`, `IF`, `SumPool2d`. No substitutions. Constraints:
  `dtype float32`, `timestep_ms 1.0`, `quantization weight_uint8` (the
  only built-in target declaring unsigned-int8 weights). Energy table:
  `spikeforge_targets/energy/costs/xylo.json` (`measured: false`).
- Implementation requirements: a `xylo` pip extra wired to the SynSense
  toolchain package; a `Backend` implementation lowering the supported
  LIF-fabric chain onto that toolchain; substitution or refusal rules for
  the 7 unsupported primitives (including convolution, which is absent
  here); and availability gating with tests pinning the skip behavior.
- **Unverified**: whether probe module `rockpool` matches the current
  vendor toolchain package, and whether the 9-primitive support set
  matches real chip behavior.

## Contributing a spec-only target

Implementing or validating `spinnaker2`, `speck`, or `xylo` is the main
contribution path here (see [CONTRIBUTING.md](../CONTRIBUTING.md) and the
[backend/target proposal template](../.github/ISSUE_TEMPLATE/target_proposal.md)).
Following the shipped `norse` and `lava_loihi2` adapters, a backend
needs:

1. SDK-gated availability: an optional extra in `pyproject.toml`, module
   mapping in `probe.EXTRA_MODULES` (for any new extra) and
   `backends/api.py` (`BACKEND_MODULES`), and capability probing so an
   installed-but-unrecognized SDK reports unavailable rather than being
   trusted.
2. A `Backend` (`available`, `compile`, `run`) registered in
   `backends/__init__.py` (`BACKENDS`) that lowers target-ready graphs
   and refuses the rest with named reasons.
3. Tests pinning registry availability and unavailable-while-SDK-absent
   skip behavior (see `tests/test_target_registry.py`,
   `tests/test_norse_backend.py`, and `tests/test_lava_backend.py`).
4. An update to this page moving the target from spec-only to shipped
   with the same evidence bar.
