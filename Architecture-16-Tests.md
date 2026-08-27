# 16 - Integration Test Suite

## 1. Purpose & Role

The `tests/` directory holds Aurelia's **black-box integration tests**: they link against the crate via its public API (`use aurelia::...`) rather than reaching into private modules, so they exercise the same surface a real launch would. The suite is heavily weighted toward the **launch / Proton path**: the staged launch pipeline (`src/launch/pipeline.rs`), DLL override and DLL provider resolution (`src/utils.rs`, `src/launch/dll_provider_resolver.rs`), runner/component discovery (`src/utils.rs`), prefix preparation, process spawning, and the diagnostic artifacts written per launch session (`src/infra/logging/`).

These tests are the contract that any new runner (notably a **umu** runner) must keep green. Several of them assert behaviour that is runner-agnostic by design (the `Runner` trait, pipeline staging, runner-root derivation, launch summaries), so they would either directly cover or need extension for umu. See [Section 4](#4-umu-integration-notes).

Most tests use `tempfile::tempdir()` to fabricate on-disk layouts (Proton runner trees, Wine prefixes, Steam libraries) and assert on the resulting data structures or written files. Tests touching the async pipeline use `#[tokio::test]`.

---

## 2. Per-File Breakdown

### `tests/compat_discovery.rs`
**Subsystem:** runner component discovery & version parsing (`src/utils.rs`).

- `test_version_parsing` (`compat_discovery.rs:1`): verifies `parse_short_version` (`src/utils.rs:656`) normalises DXVK / VKD3D-Proton version strings (`"dxvk (v2.7.1-404-g0bf876eb)"` → `"2.7.1-404"`, empty → `"unknown"`).
- `test_path_discovery_roots` (`compat_discovery.rs:13`): builds a Proton-style runner tree (`files/lib/wine/dxvk`, `files/share/dxvk/version`, and the critical `files/lib/wine/vkd3d` layout) and asserts `detect_runner_components` (`src/utils.rs:287`) finds both DXVK and VKD3D, parses their versions, and tags them `ComponentSource::BundledWithRunner`.

### `tests/compatibility_validator_tests.rs`
**Subsystem:** launch validators (`src/launch/validators/overrides.rs`) over `PipelineContext`.

- Exercises `OverrideConflictValidator` (`src/launch/validators/overrides.rs:5`) via the `LaunchValidator` trait (`src/launch/validators/mod.rs:6`).
- `test_validator_detects_dxvk_conflict` (`:6`) / `test_validator_detects_vkd3d_conflict` (`:25`): when a graphics layer is enabled and the user sets a conflicting `WINEDLLOVERRIDES`, the validator emits exactly one warning with code `OVERRIDE_CONFLICT_DXVK` / `OVERRIDE_CONFLICT_VKD3D`.
- `test_validator_no_conflict_when_layers_disabled` (`:43`): no warning when the layer is off.
- `test_validator_detects_contradiction` (`:60`): self-contradicting overrides (`d3d11=b;d3d11=n`) yield `OVERRIDE_CONTRADICTION`.

### `tests/dll_override_tests.rs`
**Subsystem:** `WINEDLLOVERRIDES` string construction (`build_dll_overrides`, `src/utils.rs:771`).

- `test_build_dll_overrides_baseline` (`:3`): default build keeps Steam integration DLLs (`vstdlib_s=n`, `steamclient=n`) and omits unsafe D3D/DXGI defaults and overlay disabling.
- `test_build_dll_overrides_dxvk_active` (`:22`) / `_vkd3d_active` (`:35`): correct D3D keys appear per active layer. Overlay gets disabled when DXVK is active.
- `test_build_dll_overrides_local_dll_skip` (`:46`): a locally present `d3d11.dll` suppresses its override entry.
- `test_build_dll_overrides_steam_enabled_omits_steam_overrides` (`:60`): with Steam integration on, Steam client DLLs are NOT neutralised (so Steamworks/Family-Sharing can init) while graphics overrides still apply.
- `test_build_dll_overrides_strict_dxvk` (`:76`) / `_strict_dxvk_ignores_local` (`:92`): strict mode emits `=n` (native-only, not `n,b`) and ignores local DLL presence.

### `tests/dll_resolution_report.rs`
**Subsystem:** DLL provider resolution & diagnostic report (`src/launch/dll_provider_resolver.rs`).

- `test_dll_resolution_report_includes_runner_candidates` (`:7`): constructs a Proton tree with a bundled DXVK component, runs `DllProviderResolver::resolve` (`src/launch/dll_provider_resolver.rs:72`) with `D3D12ProviderPolicy::Auto` for an x86_64 target, and asserts the `d3d11` resolution lists a `DllProvider::Runner` candidate that `exists`, and that the report's `scan_roots` and `components_found` are populated.

### `tests/dxvk_evidence_tests.rs`
**Subsystem:** runtime log classification (`classify_graphics_evidence`, `src/infra/logging/wine_capture.rs:69`).

- `test_new_dxvk_patterns` (`:3`): asserts that DXVK runtime log lines (game banner, `D3D11InternalCreateDevice`, `Presenter` swapchain, `Vulkan: Found vkGetInstanceProcAddr`) are recognised as `"DXVK Detected"` evidence. This proves at runtime which graphics translation layer actually engaged.

### `tests/launch_summary_tests.rs`
**Subsystem:** pipeline orchestration + per-session launch summary (`src/launch/pipeline.rs`, `src/infra/logging/session.rs`).

- Defines `MockSuccessStage` / `MockFailStage` implementing `PipelineStage` (`src/launch/pipeline.rs:350`) and runs them through `LaunchPipeline` (`:355`).
- `test_summary_written_on_success` (`:25`): on success the summary (`load_launch_summary`) records `LaunchResult::Success`, no failing stage, a positive total duration, and per-stage durations.
- `test_summary_written_on_failure` (`:45`): on failure it records `LaunchResult::Failure` and the name of the failing stage.

### `tests/path_resolution.rs`
**Subsystem:** Steam executable/install-dir path resolution & sanitisation (`src/steam_client/process.rs`, `src/steam_client.rs`).

- `test_batman_path_resolution` (`:8`): builds a fake Steam library (manifest + nested `Win32/BatmanOrigins.exe`), deliberately corrupts `install_path`, then calls `internal_legacy_launch_adhoc` (`src/steam_client/process.rs:384`) and asserts the resolver still *finds* the exe (failure must not be "not found").
- `test_colon_preservation_on_linux` (`:83`): `sanitize_install_dir` (`src/steam_client.rs:390`) preserves `:` on Linux (sanitises on Windows). `resolve_install_game_info` (`src/steam_client/manifests.rs:272`) falls back to `App <id>` for unknown ids.

### `tests/preflight_integration_tests.rs`
**Subsystem:** preflight + spawn stages and their diagnostic artifacts (`src/launch/stages/preflight.rs`, `src/launch/stages/spawn_process.rs`).

- `test_pipeline_preflight_prevents_spawn` (`:6`): `PreflightStage` (`src/launch/stages/preflight.rs:20`) failing on a nonexistent program aborts the pipeline before a later spawn stage runs (the spawn stage panics if reached). The error's `stage_name == "Preflight"`.
- `test_spawn_process_failure_diagnostics` (`:33`): a `SpawnProcessStage` with a custom `Runner` whose `launch` fails on a missing binary maps a `NotFound` IO error to `LaunchErrorKind::GameData` and records `io_kind == "NotFound"`.
- `test_spawn_failure_with_synthetic_lock_shows_hint` (`:77`): a `.aurelia_launch.lock` file present in cwd causes a generic spawn failure to surface a duplicate-instance hint (`duplicate_instance_detected == "true"`, source `lockfile`).
- `test_launch_artifacts_generation` (`:122`): a preflight failure (missing `WINEPREFIX`) still writes the session artifacts: `preflight_report.json`, `effective_env.txt` (sorted), `command.txt`, `dll_resolution.json`.

### `tests/runner_root_derivation.rs`
**Subsystem:** runner root inference (`derive_runner_root`, `src/utils.rs:272`).

- `test_derive_runner_root_from_wine_bin` (`:5`): a `bin/wine` path resolves to the runner root (two levels up).
- `test_derive_runner_root_from_proton_script` (`:17`): a top-level `proton` script resolves to its directory.
- `test_derive_runner_root_from_dir` (`:27`): a directory resolves to itself.

### `tests/staged_launch_failure_tests.rs`
**Subsystem:** early pipeline stages' validation/error semantics (`src/launch/stages/resolve_game.rs`, `resolve_profile.rs`, `spawn_process.rs`).

- `test_stage_resolution_failure` (`:8`): `ResolveGameStage` with no `app` fails with `LaunchErrorKind::Validation` and stage `ResolveGame`.
- `test_stage_validation_failure_launch_info` (`:24`): `ResolveProfileStage` without `launch_info` fails with `Validation`.
- `test_stage_execution_failure_adhoc` (`:54`): `SpawnProcessStage` with an invalid install/exe fails at stage `SpawnProcess` with kind `Process | Environment | GameData`.

### `tests/symlink_deployment.rs`
**Subsystem:** DLL symlink deployment into the Wine prefix (`deploy_dll_symlinks` / `cleanup_dll_symlinks`, `src/utils.rs:1082` / `:1190`).

- `test_symlink_deployment_and_cleanup` (`:7`): deploys a resolved `d3d11` (`DllProvider::Runner`) into `drive_c/windows/system32`, backing up the original builtin to `.bak`. Cleanup restores the builtin and removes the backup.
- `test_symlink_deployment_dual_arch` (`:54`): given sibling `x86_64-windows` / `i386-windows` source dirs, deploys to both `system32` and `syswow64`. Cleanup removes both (no backups existed).

---

## 3. Test File → Subsystem Map

| Test file | Subsystem under test | Primary production code |
| --- | --- | --- |
| `compat_discovery.rs` | Runner component discovery & version parsing | `src/utils.rs:287`, `:656` |
| `compatibility_validator_tests.rs` | Launch override-conflict validators | `src/launch/validators/overrides.rs`, `src/launch/pipeline.rs` |
| `dll_override_tests.rs` | `WINEDLLOVERRIDES` construction | `src/utils.rs:771` |
| `dll_resolution_report.rs` | DLL provider resolution + report | `src/launch/dll_provider_resolver.rs:72` |
| `dxvk_evidence_tests.rs` | Runtime graphics-layer log classification | `src/infra/logging/wine_capture.rs:69` |
| `launch_summary_tests.rs` | Pipeline orchestration + launch summary | `src/launch/pipeline.rs`, `src/infra/logging/session.rs` |
| `path_resolution.rs` | Steam exe/install-dir resolution & sanitisation | `src/steam_client/process.rs:384`, `src/steam_client.rs:390` |
| `preflight_integration_tests.rs` | Preflight + spawn stages, session artifacts | `src/launch/stages/preflight.rs`, `spawn_process.rs` |
| `runner_root_derivation.rs` | Runner root inference | `src/utils.rs:272` |
| `staged_launch_failure_tests.rs` | Early pipeline stage error semantics | `src/launch/stages/resolve_game.rs`, `resolve_profile.rs`, `spawn_process.rs` |
| `symlink_deployment.rs` | DLL symlink deploy/cleanup into prefix | `src/utils.rs:1082`, `:1190` |

---

## 4. umu Integration Notes

A umu runner would be a new `impl Runner` (the trait lives at `src/infra/runners/trait.rs:33`, alongside existing `LuxtorpedaRunner` and `WineTkgRunner`) plugged into the pipeline via `ctx.runner`. The following existing tests bound its behaviour:

### Tests that would be directly affected / must stay green

- **`runner_root_derivation.rs`**: `derive_runner_root` (`src/utils.rs:272`) currently understands `bin/wine` and top-level `proton` scripts. umu invokes Proton through `umu-run`, so the runner-root passed downstream may be a umu launcher path rather than a `proton` script. If umu changes how the root is derived, add a `test_derive_runner_root_from_umu_*` case here mirroring the existing three.

- **`staged_launch_failure_tests.rs`**: these assert the staged failure contract (`ResolveGame` → `ResolveProfile` → `SpawnProcess`, with `stage_name` / `LaunchErrorKind`). A umu runner must produce the *same* error semantics from `SpawnProcessStage`. Adding a umu runner that returns a different error kind would break `test_stage_execution_failure_adhoc` (`:54`). Keep it within `Process | Environment | GameData`.

- **`launch_summary_tests.rs`**: runner-agnostic by construction (uses mock stages), but it locks the summary schema (`LaunchResult`, `failing_stage`, `stage_durations_ms`). A umu launch must still flow through `LaunchPipeline::run` so its stages appear in the summary. Good place to add a umu-named-stage assertion if umu introduces a dedicated stage.

- **`compat_discovery.rs`**: `detect_runner_components` (`src/utils.rs:287`) scans the Proton `files/lib/wine/{dxvk,vkd3d}` layout. umu typically delegates to a Proton/GE runner whose tree matches this layout, so discovery should keep working, but if umu manages its own runtime store (e.g. `~/.local/share/umu`), a new test fixture for that root would be needed.

### Tests with indirect exposure

- **`preflight_integration_tests.rs`**: `PreflightStage` validates the program path and `WINEPREFIX`. umu manages prefixes itself (`UMU_ID`, auto-created `pfx`), so preflight expectations (and `test_launch_artifacts_generation`'s `WINEPREFIX`-must-exist assumption at `:122`) may need a umu-aware variant.
- **`dll_override_tests.rs` / `dll_resolution_report.rs` / `symlink_deployment.rs`**: graphics-layer plumbing is shared regardless of runner, and is only affected if umu's bundled-DXVK location differs from the standard Proton tree.

### Where new umu-specific tests fit

1. A new `tests/umu_runner_tests.rs` (mirroring `src/infra/runners/tests.rs`) exercising the umu `Runner` impl's `build_env` (UMU_ID, store/prefix env), `build_command` (`umu-run` invocation), and `launch`.
2. New cases in **`runner_root_derivation.rs`** for umu launcher paths.
3. New cases in **`compat_discovery.rs`** if umu introduces its own runtime store layout.
4. An optional end-to-end case in **`launch_summary_tests.rs`** asserting a umu-stage name appears in `stage_durations_ms`.
