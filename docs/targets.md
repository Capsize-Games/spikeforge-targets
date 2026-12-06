# Deployment targets — shipped vs spec-only

Shipped targets execute here when their SDK extra is installed;
spec-only targets exist only as declared capability rows so a
contributor — or a reader — can see exactly what is (and is not)
claimed without running any code.

The authoritative consumer view is the capability matrix
(`spikeforge_targets/capability_matrix.py`: `classify` /
`compare_targets`), built from the declared specs in
`spikeforge_targets/catalog.py` and resolved against the isolated
SDK probe (`spikeforge_targets/probe.py`). Executable behavior
lives in `spikeforge_targets/backends` (`BACKENDS` in
`spikeforge_targets/backends/__init__.py`). Everything below is
derived from those files; anything not verified against real
hardware or an installed SDK is marked **unverified**.

This page follows the vocabulary of the core
[Targets-and-interop page](https://github.com/Capsize-Games/spikeforge/blob/main/docs/targets-and-interop.md):
a *shipped* target has an SDK-gated backend adapter, a
*spec-only* target is a declarative placeholder.

Quick check on any machine (no SDK needed for the matrix itself):

```bash
spikeforge-targets targets          # registry + live availability
spikeforge-targets deploy --topology conv_net --target speck
```

## Shipped targets

### `reference` — always available

- Kind `reference`, no extra (`extra: None`), so
  `registry.available("reference")` is always `True`.
- Declares support for every one of the 16 emitted primitives
  (`EMITTED_PRIMITIVES` in `spikeforge_targets/primitives.py`):
  no gaps, no substitutions, so `classify` never reports an
  unsupported node and `deployable` is `True`.
- Constraints: `dtype float32`, `timestep_ms 1.0`,
  `quantization none`.
- Backend: `ReferenceBackend` wraps the core `NirInterpreter`;
  `compile` returns the graph unchanged. This is the CPU-only
  baseline every other backend is compared against — never a
  hardware measurement.
- Energy: declared cost table
  (`energy/costs/reference.json`, `measured: false`); figures
  are illustrative host estimates, not device measurements.

### `norse` — shipped, gated on the `norse` extra

- Kind `simulator`; available only when the `norse` package
  imports (`BACKEND_MODULES`/probe mapping `norse -> norse`,
  pip extra `[norse]` in `pyproject.toml`). Without it the
  target reports `available: false` and `compile_run` returns
  `status: "unavailable"` with an install-the-extra note —
  never a faked result.
- Declared support: everything except `CubaLIF`, `Delay`, and
  `IF` (13 of 16). `IF` is substituted, not dropped:
  `substitutions {"IF": "LIF"}` — a `beta=0` LIF reproduces
  `IF`, per the catalog docstring.
- Constraints: `dtype float32`, `timestep_ms 1.0`,
  `quantization none`.
- Backend: `NorseBackend` lowers a single linear chain onto
  Norse `LIF`/`LI` neuron modules (leak `p = 1 - exp(-1/tau)`
  to match the reference zero-order-hold step); stateless
  nodes reuse the shared torch ops. Branching/merging graphs
  and off-chain nodes are refused with a named reason, and
  every completed run carries the note `"executed on the Norse
  PyTorch simulator"`.
- Energy: declared cost table (`energy/costs/norse.json`,
  `measured: false`); host-CPU simulator estimates only.

### `lava_loihi2` — shipped, gated on the `lava` extra

- Kind `hardware`; available only when the `lava` package
  imports (probe mapping `lava_loihi2 -> lava`, pip extra
  `[lava]` = `lava-nc` in `pyproject.toml`). Absent SDK
  means `available: false` / `status: "unavailable"`.
- Declared support: everything except `AvgPool2d`, `CubaLIF`,
  and `IF` (13 of 16). `AvgPool2d` is substituted by
  `SumPool2d` plus a `Scale` of `1/k` (both supported
  primitives), per the catalog docstring.
- Constraints: `dtype float32`, `timestep_ms 1.0`,
  `quantization weight_int8`.
- Backend: `LavaBackend` lowers a linear chain onto Lava
  processes (`Dense` + `LIF`) and runs the Loihi 2 CPU
  emulator by default. An attached device is used only when
  explicitly opted in via `SPIKEFORGE_LAVA_DEVICE` (legacy
  fallback `SNN_LAVA_DEVICE`); the result's `path` and notes
  always name which path ran (`loihi2_emulator` vs
  `loihi2_device`), so a simulation is never reported as a
  device measurement. Note the lowering is deliberately
  narrower than the declared spec: only dense
  `Affine`/`Linear` plus `LIF`/`LI` chains lower to Lava
  processes — convolution and pooling nodes are refused with
  the offending node named.
- Energy: declared cost table
  (`energy/costs/lava_loihi2.json`, `measured: false`,
  order-of-magnitude from published Loihi figures, Davies et
  al., IEEE Micro 2018); not measured on this machine.

## Spec-only targets

These three have a declared `TargetSpec` and a probe/energy
row but **no entry in `BACKENDS`**, so `backend_for(name)`
returns `None` and `compile_run` returns `status: "error"`
with `"no executable backend is registered for <name>"`.
They also have **no installable extra**: `pyproject.toml`
ships only `[norse]` and `[lava]`, so e.g.
`pip install spikeforge-targets[spinnaker2]` resolves to
nothing today. On a machine with no optional SDKs all three
report `available: false` (as do `norse`/`lava_loihi2`;
only `reference` is available).

### `spinnaker2` — spec-only (no third-order neuron)

- What the matrix reports: kind `hardware`, extra
  `spinnaker2` (probe module `spinnaker2`), supports 15 of
  16 emitted primitives — everything except `CubaLIF`. No
  substitutions declared. Constraints: `dtype float32`,
  `timestep_ms 1.0`, `quantization weight_int8`.
- What an implementation would need: a `spinnaker2` pip
  extra in `pyproject.toml` wired to the real SpiNNaker2
  toolchain package; a `Backend` implementation (`available`
  / `compile` / `run` per `backends/base.py`) lowering
  target-ready graphs onto that toolchain and gating on its
  availability; verification of the declared support set
  (notably that every non-`CubaLIF` primitive, including
  conv/pooling recurrences, genuinely executes); and tests
  pinning the unavailable-while-SDK-absent behavior, as the
  `norse`/`lava` backends do.
- Explicitly not claimed: no SDK integration, no executable
  runs, no device measurements. The bundled energy row
  (`energy/costs/spinnaker2.json`, `measured: false`) is a
  declared order-of-magnitude estimate, illustrative only.
  **Unverified**: whether the probe module name matches the
  vendor's current toolchain package, and whether the
  15-of-16 support set matches real device behavior — no
  SDK or hardware was exercised here.

### `speck` — spec-only (one conv/LIF chain, no pooling)

- What the matrix reports: kind `hardware`, extra `speck`
  (probe module `sinabs`), supports 8 of 16 primitives:
  `Input`, `Output`, `Conv2d`, `Linear`, `Flatten`, `LIF`,
  `Scale`, `Threshold`. Unsupported: `Affine`, `AvgPool2d`,
  `Conv1d`, `CubaLIF`, `Delay`, `IF`, `LI`, `SumPool2d`
  (derived from `_SPECK_SUPPORTED` in `catalog.py`). No
  substitutions declared. Constraints: `dtype float32`,
  `timestep_ms 1.0`, `quantization weight_int8`.
- What an implementation would need: a `speck` pip extra
  wired to the real SynSense toolchain package; a `Backend`
  implementation lowering the supported conv/LIF chain
  (the only declared topology shape) onto that toolchain;
  decisions — with substitution or refusal semantics — for
  each of the 8 unsupported primitives; availability gating
  plus tests pinning the skip behavior.
- Explicitly not claimed: no SDK integration, no executable
  runs, no device measurements. The bundled energy row
  (`energy/costs/speck.json`, `measured: false`) is a
  declared order-of-magnitude estimate, illustrative only.
  **Unverified**: whether the probe module name matches the
  vendor's current toolchain package, and whether the
  8-primitive support set matches real chip behavior — no
  SDK or hardware was exercised here.

### `xylo` — spec-only (low-power LIF fabric, no conv)

- What the matrix reports: kind `hardware`, extra `xylo`
  (probe module `rockpool`), supports 9 of 16 primitives:
  `Input`, `Output`, `Affine`, `Linear`, `LIF`, `LI`,
  `Scale`, `Threshold`, `Delay`. Unsupported: `AvgPool2d`,
  `Conv1d`, `Conv2d`, `CubaLIF`, `Flatten`, `IF`,
  `SumPool2d` (derived from `_XYLO_SUPPORTED` in
  `catalog.py`). No substitutions declared. Constraints:
  `dtype float32`, `timestep_ms 1.0`,
  `quantization weight_uint8` — the only built-in target
  declaring unsigned-int8 weights.
- What an implementation would need: a `xylo` pip extra
  wired to the real SynSense toolchain package; a `Backend`
  implementation lowering the supported LIF-fabric chain
  onto that toolchain; decisions for each of the 7
  unsupported primitives (notably conv support, which
  unlike `speck` is entirely absent here); availability
  gating plus tests pinning the skip behavior.
- Explicitly not claimed: no SDK integration, no executable
  runs, no device measurements. The bundled energy row
  (`energy/costs/xylo.json`, `measured: false`) is a
  declared order-of-magnitude estimate, illustrative only.
  **Unverified**: whether the probe module name matches the
  vendor's current toolchain package, and whether the
  9-primitive support set matches real chip behavior — no
  SDK or hardware was exercised here.

## Contributing a spec-only target

Documenting or implementing `spinnaker2`, `speck`, or
`xylo` is the natural first contribution here (see
`CONTRIBUTING.md` and the backend/target-proposal issue
template). The expected shape, following the shipped
`norse`/`lava_loihi2` adapters:

1. SDK-gated availability: extra in `pyproject.toml`,
   module mapping in `probe.EXTRA_MODULES`, and
   installed-but-unrecognized SDKs reporting unavailable,
   never trusted.
2. A `Backend` (`available` / `compile` / `run`) that
   lowers target-ready graphs and refuses the rest with
   named reasons.
3. Tests pinning the unavailable-while-SDK-absent behavior
   (see `tests/test_target_registry.py`).
4. This page updated so the target moves from spec-only to
   shipped with the same evidence bar.
