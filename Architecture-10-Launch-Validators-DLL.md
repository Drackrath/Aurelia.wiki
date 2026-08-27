# Launch Validation & DLL Provider Resolution

This page documents two tightly related parts of Aurelia's launch pipeline:

1. **Launch validators** (`src/launch/validators/`): sanity checks that the
   resolved launch is internally consistent (the requested graphics stack
   matches what was actually wired up, no contradictory DLL overrides, the
   process actually started and produced evidence of the expected backend).
2. **DLL provider resolution** (`src/launch/dll_provider_resolver.rs`): the
   logic that decides *which* `d3d*.dll` / `vkd3d` / `nvapi` binary will be used
   for a given game, from which source (game directory, custom path, runner
   bundle, or system), and records that decision for later deployment and
   validation.

Together they answer: *"For this launch, which translation-layer DLLs win, and
is the resulting command line actually going to do what the user asked?"*

---

## 1. Purpose & Role

A Proton/Wine launch in Aurelia depends on a stack of Vulkan-based D3D
translation layers: **DXVK** (D3D8/9/10/11 → Vulkan), **VKD3D-Proton** and
**plain VKD3D** (D3D12 → Vulkan), and **NVAPI** (NVIDIA feature shim). For any
given game and runner there can be several copies of `d3d11.dll`, `d3d12.dll`,
etc. on disk. The launch must:

1. **Resolve** each translation DLL to exactly one source/path
   (`DllProviderResolver`).
2. **Deploy** the chosen DLLs into the prefix (symlinks into `system32`, done by
   `prepare_prefix`) and/or set `WINEDLLOVERRIDES` so Wine loads native DLLs
   instead of its builtins (`build_dll_overrides`).
3. **Validate** that the effective stack matches what the user requested, that
   overrides aren't self-contradictory, and (post-launch) that runtime logs show
   evidence of the expected backend.

The resolver is the *decision*. The validators are the *audit*.

---

## 2. `validators/`

### Module layout

| File | Type | Responsibility |
| --- | --- | --- |
| `src/launch/validators/mod.rs` | `LaunchValidator` trait | Common interface: `name()` + `validate(&mut PipelineContext)` |
| `src/launch/validators/invariants.rs` | `LaunchInvariantValidator` | Cross-checks effective graphics stack vs. env/overrides/resolutions, plus post-launch evidence checks |
| `src/launch/validators/overrides.rs` | `OverrideConflictValidator` | Checks the *user-supplied* `WINEDLLOVERRIDES` for conflicts/contradictions |

### The `LaunchValidator` trait

```rust
pub trait LaunchValidator: Send + Sync {
    fn name(&self) -> &str;
    fn validate(&self, ctx: &mut PipelineContext);
}
```

Defined at `src/launch/validators/mod.rs:6`. Validators do not fail the launch:
they push diagnostic warnings into the `PipelineContext` via
`ctx.add_warning(code, message)` (`src/launch/pipeline.rs:132`). Each warning has
a stable machine-readable **code** (e.g. `INVARIANT_B_VIOLATION`) and a
human-readable message.

### When validation runs in the pipeline

Validators are registered in `LaunchPipeline::with_default_stages()`
(`src/launch/pipeline.rs:495-496`), after all ten launch stages:

```
ResolveGame → ResolveProfile → ResolveComponents → ResolveDllProviders
  → PreparePrefix → BuildEnvironment → BuildCommand → Preflight
  → SpawnProcess → Finalize
[then validators]
  OverrideConflictValidator
  LaunchInvariantValidator
```

Order matters: by the time validators run, `ResolveDllProvidersStage` has
populated `ctx.dll_resolutions`, `BuildCommandStage` has populated
`ctx.command_spec` (including the final `WINEDLLOVERRIDES`/`WINEDLLPATH`), and
`SpawnProcessStage` + verification have populated `ctx.verification` and
`ctx.graphics_stack.runtime_evidence`. This is why the invariant validator can do
both *pre-launch consistency* and *post-launch evidence* checks in one pass.

### `OverrideConflictValidator`: user override validation

Source: `src/launch/validators/overrides.rs`. Operates on
`ctx.user_config.env_variables["WINEDLLOVERRIDES"]`, the user's manually
configured overrides, **not** the ones Aurelia generates. The override string is
parsed as `;`-separated `dll=mode` pairs. It raises:

| Code | Condition |
| --- | --- |
| `OVERRIDE_CONFLICT_DXVK` | DXVK layer enabled, yet user forces a DXVK D3D DLL (`d3d9`, `d3d10core`, `d3d11`, `dxgi`) to builtin (mode contains `b`), see `overrides.rs:37` |
| `OVERRIDE_CONFLICT_VKD3D` | VKD3D-Proton enabled, yet user forces `d3d12`/`d3d12core` to builtin (`overrides.rs:43`) |
| `OVERRIDE_CONTRADICTION` | The same DLL appears twice in the string with different modes (`overrides.rs:50-64`) |

The `b` (builtin) check is the key heuristic: forcing builtin on a DLL that a
translation layer wants to own native means the layer silently won't load.

### `LaunchInvariantValidator`: invariants & evidence

Source: `src/launch/validators/invariants.rs`. This is the larger validator. It
reads `ctx.graphics_stack` (requested vs. effective backend, D3D12 provider,
GPU), `ctx.command_spec.env`, `ctx.dll_resolutions`, and `ctx.verification`.

**Pre-launch consistency invariants:**

| Invariant | Code | Meaning | Ref |
| --- | --- | --- | --- |
| A | `INVARIANT_A_VIOLATION` | Effective GPU unset, but GPU-forcing env vars present (`DRI_PRIME`, `__NV_PRIME_RENDER_OFFLOAD`, `__GLX_VENDOR_LIBRARY_NAME`, etc.) | `invariants.rs:40-58` |
| B | `INVARIANT_B_VIOLATION` | Effective backend ≠ DXVK, but a DXVK DLL (`d3d8/9/10core/11/dxgi`) has a native (`n`) override, or `WINEDLLPATH` contains `dxvk` | `invariants.rs:60-79` |
| C | `INVARIANT_C_VIOLATION` | Effective D3D12 provider is `None`, but `d3d12`/`d3d12core` has a native override, or `WINEDLLPATH` contains `vkd3d` | `invariants.rs:81-100` |
| C (mismatch) | `INVARIANT_C_MISMATCH` | Effective provider is `vkd3d-proton` but the resolved `d3d12` path is plain `vkd3d` (or vice-versa). Cross-checks `ctx.dll_resolutions` paths | `invariants.rs:102-125` |
| D | `INVARIANT_D_BACKEND_MISMATCH` / `STRICT_POLICY_VIOLATION` | Requested backend ≠ effective backend (when requested is not `Auto`). `STRICT_*` when the user explicitly asked for `DXVK`/`WineD3D` | `invariants.rs:127-149` |
| D | `INVARIANT_D_D3D12_MISMATCH` | Requested D3D12 provider ≠ effective (non-`Auto`) | `invariants.rs:151-162` |
| D | `INVARIANT_D_GPU_MISMATCH` | Requested GPU not contained in effective GPU (partial / NVIDIA-family match) | `invariants.rs:164-178` |

Invariants A–C verify the env/override/path output is consistent with the
chosen stack. Invariant D verifies the chosen stack honors the user's explicit
request and, if not, surfaces the `fallback_reasons` recorded earlier in the
pipeline.

**Post-launch evidence invariants** (depend on `ctx.verification` and
`runtime_evidence` scanned from the Wine log):

| Code | Meaning | Ref |
| --- | --- | --- |
| `STRICT_DXVK_EVIDENCE_MISSING` / `DIAGNOSTICS_MISSING_DXVK_EVIDENCE` | DXVK effective but no DXVK evidence in logs (possible silent fallback to WineD3D). `STRICT_*` if DXVK was *requested* | `invariants.rs:180-197` |
| `LAUNCH_EARLY_EXIT` | Process exited immediately after spawn (`status == "failed_after_spawn"`) | `invariants.rs:199-205` |
| `LAUNCH_UNCERTAIN` | Process running but no log growth / graphics evidence in the verification window | `invariants.rs:206-211` |
| `STRICT_DXVK_POLICY_VIOLATION` | DXVK requested but WineD3D usage observed in logs | `invariants.rs:213-219` |
| `STRICT_DXVK_LOAD_FAILURE` / `STRICT_POLICY_LOAD_FAILURE` | A required native DLL failed to load (with a noise filter for `winemac.drv`/`steam_api`), enriched with the matching `DllResolution` provider/path | `invariants.rs:221-254` |
| `DIAGNOSTICS_MISSING_VKD3D_PROTON_EVIDENCE` | VKD3D-Proton effective but no evidence in logs | `invariants.rs:256-262` |

The `evidence_missing_suffix` helper (`invariants.rs:22-30`) annotates these
with `(Wine log missing)` / `(Wine log empty)` when the scan metadata shows the
log itself was absent or empty, so a missing-evidence warning isn't mistaken for
a real fallback when there was simply nothing to scan.

---

## 3. dll_provider_resolver.rs (DETAILED)

Source: `src/launch/dll_provider_resolver.rs` (~587 lines). This module decides,
per DLL, which copy on disk will be used.

### Target DLL set

`DllProviderResolver::new()` (`dll_provider_resolver.rs:53`) seeds the set of
DLLs it tries to resolve:

```
d3d8, d3d9, dxgi, d3d10core, d3d11        (DXVK)
d3d12, d3d12core, libvkd3d-1, libvkd3d-shader-1  (VKD3D / VKD3D-Proton)
nvapi, nvapi64, nvofapi64                  (NVAPI / Optical-Flow)
```

### Provider tiers (priority order)

`DllProvider` (`dll_provider_resolver.rs:22-30`) enumerates the sources, and
`resolve_single` (`dll_provider_resolver.rs:196`) probes them **in this order**,
picking the first candidate whose file exists:

| # | Provider | Where it looks | Ref |
| --- | --- | --- | --- |
| 1 | `GameLocal` | `<game_exe_dir>/<dll>` and `<game_exe_dir>/bin/<dll>` | `:211-225` |
| 2 | `Custom` | User-configured custom DXVK/VKD3D/VKD3D-Proton dir (arch-filtered) | `:227-240`, `get_custom_dll_path :294` |
| 3 | `Runner` | Translation layers bundled inside the Proton/Wine runner | `:242-249`, `get_runner_dll_path :377` |
| 4 | `System` | Distro paths (`/usr/lib/dxvk/x64`, `/usr/lib/vkd3d-proton/x64`, `/usr/lib/x86_64-linux-gnu/...`, etc.) | `:251-278` |

Two additional `DllProvider` variants exist: `Internal` (capability satisfied by
another layer, e.g. DXVK providing D3D10 core) and `None` (nothing found). When
no candidate exists, `chosen_provider = None` and a `fallback_reason` string is
recorded (`:280-291`).

### Where runner-bundled DLLs come from

`get_runner_dll_path` (`:377`) first derives the runner root via
`crate::utils::derive_runner_root(runner_path)` (`src/utils.rs:272`), then
matches the DLL to a *component family* and scans a long list of layout-specific
subdirs under that root. The candidate roots are collected up-front into
`report.scan_roots` (`dll_provider_resolver.rs:97-133`) and cover the many Proton
layouts seen in the wild:

```
files/lib/wine/dxvk/x86_64-windows, files/lib/wine/vkd3d-proton/x86_64-windows,
dist/lib/wine/..., lib/wine/..., lib64/wine/...   (and i386-windows variants)
```

Component presence is gated by `crate::utils::RunnerComponents` (detected by
`detect_runner_components` in the resolve stage): a DXVK DLL is only searched in
the runner if `components.dxvk.is_some()`, NVAPI only if `components.nvapi`, etc.
(`:391`, `:411`, `:434`).

### D3D12 provider selection (VKD3D-Proton vs. plain VKD3D)

For the `d3d12` / `d3d12core` / `libvkd3d-*` DLLs, selection is governed by
`crate::models::D3D12ProviderPolicy` (`:427-471`):

| Policy | Behaviour |
| --- | --- |
| `Auto` | Prefer **VKD3D-Proton** if present, else fall back to plain **VKD3D** |
| `Vkd3dProton` | Only VKD3D-Proton |
| `Vkd3dWine` (plain) | Skip Proton and use plain VKD3D only |

This is locked in by `test_d3d12_provider_selection`
(`dll_provider_resolver.rs:525-569`).

### Architecture filtering

Both the custom and runner lookups filter candidate subdirs by
`crate::models::ExecutableArchitecture` (detected from the PE header by
`detect_exe_architecture`). `X86` keeps `i386`/`x32`/non-windows paths. `X86_64`
keeps `x86_64`/`x64`/non-windows paths (`get_custom_dll_path :326-335`,
`find_in_runner_paths :356-365`). This prevents wiring a 64-bit DLL into a 32-bit
game.

### Output: `DllResolution` and `ComponentScanReport`

`resolve()` (`:72`) returns `(Vec<DllResolution>, ComponentScanReport)`.

- **`DllResolution`** (`:32-39`): per-DLL `name`, `chosen_provider`,
  `chosen_path`, `fallback_reason`, and the full `candidates` list (each with
  `exists`).
- **`ComponentScanReport`** (`:5-12`): runner binary/root, all scan roots,
  detected component versions/sources (`components_found`), and warnings. After
  resolution, runner-provided DLLs are matched back to their component family so
  the report shows *which* bundled DLL satisfied each layer (`:166-191`). The
  report is serialized to `<session>/component_scan.json`
  (`resolve_dll_providers.rs:163-168`).

### How the decisions become real overrides / deployments

The resolver only *decides*. Two downstream mechanisms enact the decision:

1. **`build_dll_overrides`** (`src/utils.rs:771`) constructs the
   `WINEDLLOVERRIDES` string set in the launch env. Highlights:
   - DXVK DLLs get `n,b` normally, or `n` in **strict DXVK** mode
     (`utils.rs:839`). If the game ships its own copy locally and we're not
     strict, the override is **skipped** so Wine's exe-dir-first search naturally
     wins (`utils.rs:823-846`).
   - `force_builtin_d3d` forces every D3D DLL to `=b` (builtin), used to undo a
     stale native DLL left in `system32` (`utils.rs:805-820`).
   - In **standalone** (non-Steam) mode it neutralises Steam client DLLs
     (`steamclient=n`, `lsteamclient=`, etc.). When Steam is enabled these are
     left to Proton's defaults so Steamworks init succeeds (`utils.rs:786-798`).
2. **`deploy_dll_symlinks`** (`src/utils.rs:1082`) symlinks each resolved DLL
   into `drive_c/windows/system32` (and the sibling arch dir when applicable).
   Invoked by `PreparePrefixStage` in symlink mode
   (`src/launch/stages/prepare_prefix.rs:48-56`).

The runner (e.g. `wine_tkg.rs:413,446`) finally inserts the computed
`WINEDLLOVERRIDES` into the process env.

---

## 4. verification_tests.rs

Source: `src/launch/verification_tests.rs`. These are end-to-end pipeline tests
using a `MockRunner` that either exits immediately (`exit 0`) or sleeps
(`sleep 10`). They run a minimal pipeline containing only `SpawnProcessStage`
and assert on the resulting `ctx.verification` state and the written summary
JSON.

| Test | What it locks in | Ref |
| --- | --- | --- |
| `test_launch_verification_early_exit` | A process that exits at once yields `status == "failed_after_spawn"`, records `process_lifetime_ms` and `exit_code == Some(0)`, and the session summary contains `"result": "Failure"` / `"status": "failed_after_spawn"` | `verification_tests.rs:67-80` |
| `test_launch_verification_success` | A long-lived process yields `status == "verified"`, records a lifetime, and writes `"result": "Success"` / `"status": "verified"` | `verification_tests.rs:82-99` |

These guarantee the post-launch verification signals that
`LaunchInvariantValidator` later keys off (`failed_after_spawn`, `verified`,
`uncertain`) are produced correctly and persisted to the summary file.

---

## 5. Key Types & Functions / Cross-module Interactions

| Symbol | File | Role |
| --- | --- | --- |
| `LaunchValidator` (trait) | `src/launch/validators/mod.rs:6` | Validator interface |
| `LaunchInvariantValidator` | `src/launch/validators/invariants.rs:32` | Consistency + evidence checks |
| `OverrideConflictValidator` | `src/launch/validators/overrides.rs:5` | User override conflict checks |
| `DllProviderResolver` | `src/launch/dll_provider_resolver.rs:48` | Per-DLL source resolution |
| `DllProvider` (enum) | `dll_provider_resolver.rs:22` | Provider tiers |
| `DllResolution`, `DllCandidate` | `dll_provider_resolver.rs:32,41` | Resolution result + candidate |
| `ComponentScanReport` | `dll_provider_resolver.rs:5` | Scan diagnostics → `component_scan.json` |
| `ResolveDllProvidersStage` | `src/launch/stages/resolve_dll_providers.rs:6` | Pipeline stage that calls the resolver, applies NVAPI toggle, enforces strict DXVK capability check, populates `ctx.dll_resolutions` |
| `build_dll_overrides` | `src/utils.rs:771` | Builds `WINEDLLOVERRIDES` |
| `deploy_dll_symlinks` | `src/utils.rs:1082` | Symlinks resolved DLLs into `system32` |
| `derive_runner_root` | `src/utils.rs:272` | Runner-root derivation used by resolver |
| `detect_runner_components` / `RunnerComponents` | `src/utils.rs` | Detects which layers a runner bundles |
| `add_warning` | `src/launch/pipeline.rs:132` | Sink for validator warnings |

**Data flow:**

```
ResolveComponentsStage          → ctx.runner_components (DXVK/VKD3D/NVAPI presence)
ResolveDllProvidersStage        → DllProviderResolver.resolve(...)
                                  → ctx.dll_resolutions + component_scan.json
PreparePrefixStage              → deploy_dll_symlinks(ctx.dll_resolutions, ...)
BuildEnvironment/BuildCommand   → build_dll_overrides(...) → ctx.command_spec.env[WINEDLLOVERRIDES]
SpawnProcess + verification     → ctx.verification, ctx.graphics_stack.runtime_evidence
OverrideConflictValidator       → reads ctx.user_config overrides
LaunchInvariantValidator        → reads ctx.graphics_stack + command_spec + dll_resolutions + verification
```

The invariant validator is the integration point: it is the only place that
cross-references the *resolution decision* (`ctx.dll_resolutions`), the
*generated env* (`ctx.command_spec.env`), and the *runtime outcome*
(`ctx.verification`) to detect drift between intent and reality.

---

## 6. umu Integration Notes

> Context: umu-launcher runs Proton standalone and uses **protonfixes**, which
> can apply per-game fixes (including its own DLL installs, prefix tweaks, and
> environment/`WINEDLLOVERRIDES` adjustments) *outside* Aurelia's control.

As of this codebase there is **no direct umu/protonfixes integration** in the
launch path. Aurelia performs DLL resolution, symlink deployment, and override
construction itself. That makes the following overlaps important if/when an umu
runner is added:

1. **Double ownership of `WINEDLLOVERRIDES`.** Aurelia builds the override
   string in `build_dll_overrides` (`src/utils.rs:771`) and the runner injects it
   (`wine_tkg.rs:446`). umu/protonfixes may *also* set or append
   `WINEDLLOVERRIDES`. If umu wins last, Aurelia's `INVARIANT_B`/`INVARIANT_C`
   checks could fire (or, worse, *not* fire) because the env the validator reads
   (`ctx.command_spec.env`) may not be the env that actually reaches the game.
   The validators read Aurelia's computed spec, not the runner-mutated final
   environment.

2. **Double DLL deployment into `system32`.** Aurelia symlinks resolved DLLs
   into `drive_c/windows/system32` (`deploy_dll_symlinks`, `src/utils.rs:1082`).
   protonfixes can *copy* its own DXVK/VKD3D builds into the same prefix. Last
   writer wins on disk, which can mean the file the game loads differs from
   `DllResolution.chosen_path`. This is exactly the situation
   `INVARIANT_C_MISMATCH` (`invariants.rs:102-125`) and the
   `STRICT_DXVK_LOAD_FAILURE` evidence check (`invariants.rs:221-254`) are
   designed to catch, but only if Aurelia's recorded resolution stays the source
   of truth.

3. **Component detection blind spot.** The resolver only searches runner subdirs
   gated by `RunnerComponents` and the fixed Proton layouts in
   `dll_provider_resolver.rs:97-133`. umu/protonfixes DLLs installed into the
   prefix (rather than the runner tree) would be picked up by the resolver only
   via the `System`/`GameLocal` tiers, not as `Runner` components, so the
   `component_scan.json` provenance would under-report them.

4. **Recommended posture for an umu runner.** Either (a) let umu/protonfixes
   fully own DLL management and have Aurelia *skip* `deploy_dll_symlinks` and the
   D3D portion of `build_dll_overrides`, treating its own resolution as
   *advisory/diagnostic only*, or (b) keep Aurelia authoritative and disable
   protonfixes DLL fixes (`PROTONFIXES_DISABLE` / store=none style flags) so a
   single owner avoids the conflicts above. Running both authoritatively will
   produce contradictory overrides and trip the `OVERRIDE_*` / `INVARIANT_*`
   warnings without a clear culprit.
