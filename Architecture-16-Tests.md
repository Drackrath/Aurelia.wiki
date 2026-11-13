# 16 - Integration Test Suite

## 1. Purpose & Role

The `tests/` directory holds Aurelia's **black-box integration tests**: they link against the crate via its public API (`use aurelia::...`) rather than reaching into private modules, so they exercise the same surface a real launch would. The suite is heavily weighted toward the **launch / Proton path**: the staged launch pipeline (`src/launch/pipeline.rs`), DLL override and DLL provider resolution (`src/core/utils.rs`, `src/launch/dll_provider_resolver.rs`), runner/component discovery (`src/core/utils.rs`), prefix preparation, process spawning, and the diagnostic artifacts written per launch session (`src/infra/logging/`).

These tests are the contract that any new runner (notably a **umu** runner) must keep green. Several of them assert behaviour that is runner-agnostic by design (the `Runner` trait, pipeline staging, runner-root derivation, launch summaries), so they would either directly cover or need extension for umu. See [Section 4](#4-umu-integration-notes).

Most tests use `tempfile::tempdir()` to fabricate on-disk layouts (Proton runner trees, Wine prefixes, Steam libraries) and assert on the resulting data structures or written files. Tests touching the async pipeline use `#[tokio::test]`.

A second group drives the **real binary** as a subprocess (`env!("CARGO_BIN_EXE_aurelia")`) against a throwaway config directory: `config_game_steam_runtime.rs`, `config_load_errors.rs`, `login_warning.rs`, `session_encryption.rs` and `steam_runtime_runner_config.rs`. Each sets `AURELIA_CONFIG_DIR` to a temp dir and `AURELIA_NO_DAEMON=1`, so the command neither forwards to a session daemon nor touches the user's config. None of them contacts Steam: they stop at config/session errors before any network call. `session_encryption.rs` additionally holds a Unix-only `daemon_e2e` module that spawns `aurelia daemon` with `AURELIA_DAEMON_SOCKET` pointing into the temp dir, waits for its socket and identity marker, and kills it on drop.

Unit tests live next to the code they cover, as `#[path = "<name>_tests.rs"]` modules (see [Section 5](#5-in-crate-unit-test-modules)).

---

## 2. Per-File Breakdown

### `tests/compat_discovery.rs`
**Subsystem:** runner component discovery & version parsing (`src/core/utils.rs`).

- `test_version_parsing` (`compat_discovery.rs:2`): verifies `parse_short_version` (`src/core/utils.rs:1377`) normalises DXVK / VKD3D-Proton version strings (`"dxvk (v2.7.1-404-g0bf876eb)"` → `"2.7.1-404"`, empty → `"unknown"`).
- `test_path_discovery_roots` (`compat_discovery.rs:20`): builds a Proton-style runner tree (`files/lib/wine/dxvk`, `files/share/dxvk/version`, and the critical `files/lib/wine/vkd3d` layout) and asserts `detect_runner_components` (`src/core/utils.rs:1054`) finds both DXVK and VKD3D, parses their versions, and tags them `ComponentSource::BundledWithRunner`.
- `test_unified_layout_detection` (`:63`): the same detection on the arch-split `files/lib/wine/<component>/<arch>` layout.
- `test_arch_specific_resolution_excludes_64bit_for_32bit_game` (`:104`): a 32-bit game never resolves a 64-bit component directory (neither the `x86_64-windows` arch subdir nor a legacy `lib64` dir).

### `tests/config_game_steam_runtime.rs`
**Subsystem:** the `config game <appid> --steam-runtime <auto|on|off>` setter and `user_apps.json` load hardening (binary-driven).

- `enabling_writes_a_complete_valid_user_apps_entry` (`:42`): the setter writes a full `UserAppConfig` entry (every non-defaulted field present) that reads back through the CLI.
- `prefix_mode_round_trips` (`:65`) / `off_and_auto_are_distinct` (`:76`): the per-game values persist and stay distinguishable.
- `corrupt_user_apps_errors_instead_of_resetting` (`:97`) / `setter_refuses_to_overwrite_a_corrupt_file` (`:113`): a corrupt `user_apps.json` fails loudly, and the setter loads first, so it never overwrites the broken file.

### `tests/config_load_errors.rs`
**Subsystem:** `config.json` load errors (binary-driven). A missing file yields defaults; an existing file that fails to parse is an error and must never be replaced by defaults.

- `corrupt_config_is_not_overwritten_by_a_saving_command` (`:50`), `corrupt_config_reports_a_parse_error_not_a_missing_runner` (`:67`), `corrupt_config_error_names_the_file_and_location` (`:79`), `corrupt_config_fails_every_reading_command` (`:92`).
- `missing_config_still_yields_defaults` (`:112`) / `missing_config_can_still_be_written` (`:126`).

### `tests/compatibility_validator_tests.rs`
**Subsystem:** launch validators (`src/launch/validators/overrides.rs`) over `PipelineContext`.

- Exercises `OverrideConflictValidator` (`src/launch/validators/overrides.rs:5`) via the `LaunchValidator` trait (`src/launch/validators/mod.rs:6`).
- `test_validator_detects_dxvk_conflict` (`:7`) / `test_validator_detects_vkd3d_conflict` (`:25`): when a graphics layer is enabled and the user sets a conflicting `WINEDLLOVERRIDES`, the validator emits exactly one warning with code `OVERRIDE_CONFLICT_DXVK` / `OVERRIDE_CONFLICT_VKD3D`.
- `test_validator_no_conflict_when_layers_disabled` (`:42`): no warning when the layer is off.
- `test_validator_detects_contradiction` (`:58`): self-contradicting overrides (`d3d11=b;d3d11=n`) yield `OVERRIDE_CONTRADICTION`.

### `tests/dll_override_tests.rs`
**Subsystem:** `WINEDLLOVERRIDES` string construction (`build_dll_overrides`, `src/core/utils.rs:1587`).

- `test_build_dll_overrides_baseline` (`:4`): default build keeps Steam integration DLLs (`vstdlib_s=n`, `steamclient=n`) and omits unsafe D3D/DXGI defaults and overlay disabling.
- `test_build_dll_overrides_dxvk_active` (`:23`) / `_vkd3d_active` (`:36`): correct D3D keys appear per active layer. Overlay gets disabled when DXVK is active.
- `test_build_dll_overrides_local_dll_skip` (`:47`): a locally present `d3d11.dll` suppresses its override entry.
- `test_build_dll_overrides_steam_enabled_omits_steam_overrides` (`:70`): with Steam integration on, Steam client DLLs are NOT neutralised (so Steamworks/Family-Sharing can init) while graphics overrides still apply.
- `test_build_dll_overrides_strict_dxvk` (`:86`) / `_strict_dxvk_ignores_local` (`:102`): strict mode emits `=n` (native-only, not `n,b`) and ignores local DLL presence.

### `tests/dll_resolution_report.rs`
**Subsystem:** DLL provider resolution & diagnostic report (`src/launch/dll_provider_resolver.rs`).

- `test_dll_resolution_report_includes_runner_candidates` (`:9`): constructs a Proton tree with a bundled DXVK component, runs `DllProviderResolver::resolve` (`src/launch/dll_provider_resolver.rs:97`) with `D3D12ProviderPolicy::Auto` for an x86_64 target, and asserts the `d3d11` resolution lists a `DllProvider::Runner` candidate that `exists`, and that the report's `scan_roots` and `components_found` are populated.

### `tests/dxvk_evidence_tests.rs`
**Subsystem:** runtime log classification (`classify_graphics_evidence`, `src/infra/logging/wine_capture.rs:82`).

- `test_new_dxvk_patterns` (`:4`): asserts that DXVK runtime log lines (game banner, `D3D11InternalCreateDevice`, `Presenter` swapchain, `Vulkan: Found vkGetInstanceProcAddr`) are recognised as `"DXVK Detected"` evidence. This proves at runtime which graphics translation layer actually engaged.

### `tests/launch_summary_tests.rs`
**Subsystem:** pipeline orchestration + per-session launch summary (`src/launch/pipeline.rs`, `src/infra/logging/session.rs`).

- Defines `MockSuccessStage` / `MockFailStage` implementing `PipelineStage` (`src/launch/pipeline.rs:478`) and runs them through `LaunchPipeline` (`:483`).
- `test_summary_written_on_success` (`:30`): on success the summary (`load_launch_summary`) records `LaunchResult::Success`, no failing stage, a positive total duration, and per-stage durations.
- `test_summary_written_on_failure` (`:50`): on failure it records `LaunchResult::Failure` and the name of the failing stage.

### `tests/login_warning.rs`
**Subsystem:** interactive `login` (`cmd_login`, `src/commands/auth.rs`) up to the username prompt (binary-driven, null stdin, `AURELIA_DISABLE_KEYRING=1`, `AURELIA_PASSWORD` removed).

- `plaintext_session_prefers_the_persona_name` (`:26`), `plaintext_session_falls_back_to_the_account_name` (`:42`), `locked_session_with_a_name_hint_warns_with_the_name` (`:57`), `locked_hintless_session_warns_without_a_name` (`:84`): the "already logged in" warning names the stored persona, else the account, else the encrypted envelope's `display_name` hint.
- `no_session_prints_no_warning` (`:104`) / `empty_session_prints_no_warning` (`:121`).
- `empty_username_stops_before_password` (`:112`): with closed stdin the username reads as empty and `login` fails with `no Steam username given`, before the tty password prompt.

### `tests/path_resolution.rs`
**Subsystem:** Steam executable/install-dir path resolution & sanitisation (`src/steam_client/process.rs`, `src/steam_client.rs`).

- `test_batman_path_resolution` (`:9`): builds a fake Steam library (manifest + nested `Win32/BatmanOrigins.exe`), deliberately corrupts `install_path`, then calls `internal_legacy_launch_adhoc` (`src/steam_client/process.rs:586`) and asserts the resolver still *finds* the exe (failure must not be "not found").
- `test_colon_preservation_on_linux` (`:87`): `sanitize_install_dir` (`src/steam_client.rs:662`) preserves `:` on Linux (sanitises on Windows). For an unknown id, `resolve_install_game_info` (`src/steam_client/manifests.rs:223`) returns the display name `App <id>` and no PICS `installdir`.

### `tests/preflight_integration_tests.rs`
**Subsystem:** preflight + spawn stages and their diagnostic artifacts (`src/launch/stages/preflight.rs`, `src/launch/stages/spawn_process.rs`).

- `test_pipeline_preflight_prevents_spawn` (`:7`): `PreflightStage` (`src/launch/stages/preflight.rs:20`) failing on a nonexistent program aborts the pipeline before a later spawn stage runs (the spawn stage panics if reached). The error's `stage_name == "Preflight"`.
- `test_spawn_process_failure_diagnostics` (`:39`): a `SpawnProcessStage` with a custom `Runner` whose `launch` fails on a missing binary maps a `NotFound` IO error to `LaunchErrorKind::GameData` and records `io_kind == "NotFound"`.
- `test_spawn_failure_with_synthetic_lock_shows_hint` (`:108`): a `.aurelia_launch.lock` file present in cwd causes a generic spawn failure to surface a duplicate-instance hint (`duplicate_instance_detected == "true"`, source `lockfile`).
- `test_launch_artifacts_generation` (`:193`): a preflight failure (missing `WINEPREFIX`) still writes the session artifacts: `preflight_report.json`, `effective_env.txt` (sorted), `command.txt`, `dll_resolution.json`.

### `tests/runner_root_derivation.rs`
**Subsystem:** runner root inference (`derive_runner_root`, `src/core/utils.rs:1039`).

- `test_derive_runner_root_from_wine_bin` (`:6`): a `bin/wine` path resolves to the runner root (two levels up).
- `test_derive_runner_root_from_proton_script` (`:18`): a top-level `proton` script resolves to its directory.
- `test_derive_runner_root_from_dir` (`:28`): a directory resolves to itself.

### `tests/session_encryption.rs`
**Subsystem:** encrypted `session.json` error surfacing and `logout` (binary-driven, `AURELIA_DISABLE_KEYRING=1`).

- `keyring_mode_without_a_keyring_names_the_keyring` (`:41`): a keyring-keyed envelope with no keyring fails naming the OS keyring, not as "not logged in".
- `logout_removes_an_unreadable_session` (`:57`): `logout --json` on an unreadable (legacy) envelope still succeeds, deletes `session.json` and reports `"token": "not_revoked"`.
- `legacy_password_envelope_points_at_relogin` (`:69`): a legacy password-keyed envelope points at `aurelia login`.
- `daemon_e2e` (Unix): `logged_out_stays_a_plain_not_logged_in` and `daemon_surfaces_the_restore_error`, the same checks through a forwarded command.

### `tests/staged_launch_failure_tests.rs`
**Subsystem:** early pipeline stages' validation/error semantics (`src/launch/stages/resolve_game.rs`, `resolve_profile.rs`, `spawn_process.rs`).

- `test_stage_resolution_failure` (`:9`): `ResolveGameStage` with no `app` fails with `LaunchErrorKind::Validation` and stage `ResolveGame`.
- `test_stage_validation_failure_launch_info` (`:25`): `ResolveProfileStage` without `launch_info` fails with `Validation`.
- `test_stage_execution_failure_adhoc` (`:56`): `SpawnProcessStage` with an invalid install/exe fails at stage `SpawnProcess` with kind `Process | Environment | GameData`.

### `tests/steam_runtime_install.rs`
**Subsystem:** Windows Steam runtime installer wiring (`src/core/utils.rs`: `build_runner_command`, `resolve_runner_opt`, `resolve_steam_runtime_wine`, `find_steam_exe_in_prefix`, `steam_runtime_runner_unset_msg`; `aurelia::launch::is_valid_setup_exe`).

- Runner resolution for the installer (`:43`–`:143`): a Proton tree resolves to its bundled bare `files/bin/wine64` rather than `proton run`, while `build_runner_command` still yields `proton run` for games. Bare Wine trees and absolute wine paths are accepted; empty, unknown or non-Wine runners fail with an actionable error.
- `SteamSetup.exe` cache validation (`:172`–`:196`): a PE file is accepted; an HTML error page, a truncated download, an empty or a missing file are rejected.
- `steam.exe` lookup in the prefix (`:218`–`:230`), the unset-runner message (`:244`) and the quiet fuzzy resolver (`:252`–`:272`).

### `tests/steam_runtime_runner_config.rs`
**Subsystem:** the `config steam-runtime-runner` setter (binary-driven).

- `setting_an_installed_runner_persists_and_reports_resolved_wine` (`:52`), `setting_an_uninstalled_runner_saves_but_warns_cleanly` (`:71`), `viewing_when_unset_explains_how_to_set_it` (`:95`), `empty_value_clears_the_runner` (`:106`), `install_without_a_runner_gives_actionable_guidance` (`:122`).

### `tests/symlink_deployment.rs`
**Subsystem:** DLL symlink deployment into the Wine prefix (`deploy_dll_symlinks` / `cleanup_dll_symlinks`, `src/core/utils.rs:1911` / `:2009`).

- `test_symlink_deployment_and_cleanup` (`:8`): deploys a resolved `d3d11` (`DllProvider::Runner`) into `drive_c/windows/system32`, backing up the original builtin to `.bak`. Cleanup restores the builtin and removes the backup.
- `test_symlink_deployment_dual_arch` (`:54`): given sibling `x86_64-windows` / `i386-windows` source dirs, deploys to both `system32` and `syswow64`. Cleanup removes both (no backups existed).

---

## 3. Test File → Subsystem Map

| Test file | Subsystem under test | Primary production code |
| --- | --- | --- |
| `compat_discovery.rs` | Runner component discovery & version parsing | `src/core/utils.rs:1054`, `:1377` |
| `config_game_steam_runtime.rs` | `config game --steam-runtime`, `user_apps.json` hardening | `src/commands/config.rs`, `src/core/config.rs` |
| `config_load_errors.rs` | Corrupt vs missing `config.json` | `src/core/config.rs` |
| `compatibility_validator_tests.rs` | Launch override-conflict validators | `src/launch/validators/overrides.rs`, `src/launch/pipeline.rs` |
| `dll_override_tests.rs` | `WINEDLLOVERRIDES` construction | `src/core/utils.rs:1587` |
| `dll_resolution_report.rs` | DLL provider resolution + report | `src/launch/dll_provider_resolver.rs:97` |
| `dxvk_evidence_tests.rs` | Runtime graphics-layer log classification | `src/infra/logging/wine_capture.rs:82` |
| `launch_summary_tests.rs` | Pipeline orchestration + launch summary | `src/launch/pipeline.rs`, `src/infra/logging/session.rs` |
| `login_warning.rs` | `login` session warning, empty username | `src/commands/auth.rs` |
| `path_resolution.rs` | Steam exe/install-dir resolution & sanitisation | `src/steam_client/process.rs:586`, `src/steam_client.rs:662` |
| `preflight_integration_tests.rs` | Preflight + spawn stages, session artifacts | `src/launch/stages/preflight.rs`, `spawn_process.rs` |
| `runner_root_derivation.rs` | Runner root inference | `src/core/utils.rs:1039` |
| `session_encryption.rs` | Encrypted-session errors, `logout`, daemon surfacing | `src/core/config.rs`, `src/core/session_crypto.rs`, `src/commands/auth.rs` |
| `staged_launch_failure_tests.rs` | Early pipeline stage error semantics | `src/launch/stages/resolve_game.rs`, `resolve_profile.rs`, `spawn_process.rs` |
| `steam_runtime_install.rs` | Steam runtime installer runner + setup cache | `src/core/utils.rs`, `src/launch/` (`is_valid_setup_exe`) |
| `steam_runtime_runner_config.rs` | `config steam-runtime-runner` setter | `src/commands/config.rs` |
| `symlink_deployment.rs` | DLL symlink deploy/cleanup into prefix | `src/core/utils.rs:1911`, `:2009` |

---

## 4. umu Integration Notes

The umu integration landed as a wrapper rather than a separate `impl Runner`: `ResolveComponentsStage` (`wants_umu`, `src/launch/stages/resolve_components.rs`) sets `ctx.use_umu` and `ctx.umu_run`, and `WineTkgRunner` (`src/infra/runners/wine_tkg.rs`) then spawns through `umu-run` instead of Proton directly. The `Runner` trait (`src/infra/runners/trait.rs:109`) still has only `LuxtorpedaRunner` and `WineTkgRunner`, plugged into the pipeline via `ctx.runner`. The following existing tests bound umu's behaviour:

### Tests that would be directly affected / must stay green

- **`runner_root_derivation.rs`**: `derive_runner_root` (`src/core/utils.rs:1039`) currently understands `bin/wine` and top-level `proton` scripts. umu invokes Proton through `umu-run`, so the runner-root passed downstream may be a umu launcher path rather than a `proton` script. If umu changes how the root is derived, add a `test_derive_runner_root_from_umu_*` case here mirroring the existing three.

- **`staged_launch_failure_tests.rs`**: these assert the staged failure contract (`ResolveGame` → `ResolveProfile` → `SpawnProcess`, with `stage_name` / `LaunchErrorKind`). A umu runner must produce the *same* error semantics from `SpawnProcessStage`. Adding a umu runner that returns a different error kind would break `test_stage_execution_failure_adhoc` (`:56`). Keep it within `Process | Environment | GameData`.

- **`launch_summary_tests.rs`**: runner-agnostic by construction (uses mock stages), but it locks the summary schema (`LaunchResult`, `failing_stage`, `stage_durations_ms`). A umu launch must still flow through `LaunchPipeline::run` so its stages appear in the summary. Good place to add a umu-named-stage assertion if umu introduces a dedicated stage.

- **`compat_discovery.rs`**: `detect_runner_components` (`src/core/utils.rs:1054`) scans the Proton `files/lib/wine/{dxvk,vkd3d}` layout. umu typically delegates to a Proton/GE runner whose tree matches this layout, so discovery should keep working, but if umu manages its own runtime store (e.g. `~/.local/share/umu`), a new test fixture for that root would be needed.

### Tests with indirect exposure

- **`preflight_integration_tests.rs`**: `PreflightStage` validates the program path and `WINEPREFIX`. umu manages prefixes itself (`UMU_ID`, auto-created `pfx`), so preflight expectations (and `test_launch_artifacts_generation`'s `WINEPREFIX`-must-exist assumption at `:193`) may need a umu-aware variant.
- **`dll_override_tests.rs` / `dll_resolution_report.rs` / `symlink_deployment.rs`**: graphics-layer plumbing is shared regardless of runner, and is only affected if umu's bundled-DXVK location differs from the standard Proton tree.

### Where new umu-specific tests fit

1. A new `tests/umu_runner_tests.rs` (mirroring `src/infra/runners/tests.rs`) exercising the umu `Runner` impl's `build_env` (UMU_ID, store/prefix env), `build_command` (`umu-run` invocation), and `launch`.
2. New cases in **`runner_root_derivation.rs`** for umu launcher paths.
3. New cases in **`compat_discovery.rs`** if umu introduces its own runtime store layout.
4. An optional end-to-end case in **`launch_summary_tests.rs`** asserting a umu-stage name appears in `stage_durations_ms`.

---

## 5. In-crate unit test modules

Most unit tests sit beside their module as `#[cfg(test)] #[path = "<name>_tests.rs"] mod …;` files under `src/`. The modules added since v0.2.0:

| Module | Covers | Added in |
| --- | --- | --- |
| `src/compat/anticheat_tests.rs` | EAC/BattlEye marker detection in an install dir (depth limit, case, Unreal layout), runtime ids and env vars | `ea4cf6d` |
| `src/core/output_tests.rs` | Shared stdin line reader (cancel-safe, EOF), `user_path` against the client cwd, client stdin inside a daemon scope, TTY prompts without the idle pump | `5d39dff`, `0ea21e1`, `82803c4`, `3c7f1e7` |
| `src/core/utils_dll_overrides_tests.rs` | `WINEDLLOVERRIDES` merging by DLL name (comma groups, case, last entry wins, fill-only) | `a25f77d`, `5736d27` |
| `src/core/utils_game_library_tests.rs` | Library holding a game (manifest in any library, `install_path` first), `compatdata` and save prefix in that library | `c60ca8e`, `df379a2` |
| `src/core/utils_steam_appid_tests.rs` | `steam_appid.txt`: existing file kept, partial file removed on write failure | `dcb26ba`, `e6fdf6e` |
| `src/core/utils_steam_client_tests.rs` | Whether a real Steam client is installed (root files, `PATH`, Flatpak app dir) | `54e0219` |
| `src/core/utils_steam_launcher_tests.rs` | Steam launcher choice (`PATH` → `steam.sh`, never from Flatpak/Snap roots, Flatpak run), zombie-aware running check | `cbdbf39`, `d61c2e8` |
| `src/core/utils_wait_until_tests.rs` | `wait_until` polling and timeout | `dcc3587` |
| `src/daemon/transport_tests.rs` | Socket dir created/tightened owner-only, symlinked dir refused, endpoint keyed by config dir | `40ec699`, `93712c0` |
| `src/launch/game_process_tests.rs` | `windows_command_line` quoting for the UAC (`runas`) relaunch, `needs_elevation` (error 740) | `828b341` |
| `src/steam_client/workshop_tests.rs` | Only file type 2 is a Workshop collection | `45213d4` |
| `src/web/web_session_tests.rs` | Cookie parsing/merging, market eligibility error typing | `ada6df9` |

Existing modules extended in the same range include `src/main_tests.rs` (path absolutizing, `config download-limit`, `config anticheat-auto-install`), `src/core/config_tests.rs` (Steam root by newest sign-in, new config fields), `src/steam_client_tests.rs` (install-dir choice, HTTPS content servers, depot browser CDN servers, UFS overrides, Guard-code reader), `src/library/cloud_sync_tests.rs` (unzip caps, transfer retry, UFS root overrides), `src/library/collections_tests.rs` (pending edits, legacy migration, push guard), `src/commands/common_tests.rs` (Steam restart after guarded operations, push guard), `src/daemon/daemon_tests.rs`, `src/compat/proc_admin_tests.rs` (clap-parsed daemon detection), `src/compat/proton_tests.rs`, `src/core/utils_resolve_runner_tests.rs` (runners across all Steam libraries) and `src/infra/runners/tests.rs` (DLL override merging, `compatdata` in the game's library).
