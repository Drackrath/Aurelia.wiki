# 16 - Integration Test Suite

## 1. Purpose & Role

The `tests/` directory holds Aurelia's **black-box integration tests**: they link against the crate via its public API (`use aurelia::...`) rather than reaching into private modules, so they exercise the same surface a real launch would. The suite is heavily weighted toward the **launch / Proton path**: the staged launch pipeline (`src/launch/pipeline.rs`), DLL override and DLL provider resolution (`src/core/dll_overrides.rs`, `src/launch/dll_provider_resolver.rs`), runner/component discovery (`src/core/components.rs`, `src/core/runner.rs`), prefix preparation, process spawning, and the diagnostic artifacts written per launch session (`src/logging/`).

These tests are the contract that any new runner (notably a **umu** runner) must keep green. Several of them assert behaviour that is runner-agnostic by design (the `Runner` trait, pipeline staging, runner-root derivation, launch summaries), so they would either directly cover or need extension for umu. See [Section 4](#4-umu-integration-notes).

Most tests use `tempfile::tempdir()` to fabricate on-disk layouts (Proton runner trees, Wine prefixes, Steam libraries) and assert on the resulting data structures or written files. Tests touching the async pipeline use `#[tokio::test]`.

A second group drives the **real binary** as a subprocess (`env!("CARGO_BIN_EXE_aurelia")`) against a throwaway config directory: `cli_json_shapes.rs`, `config_game_linux_runtime.rs`, `config_game_prefix.rs`, `config_game_steam_runtime.rs`, `config_load_errors.rs`, `config_steam_runtime_runner.rs`, `login_warning.rs` and `session_encryption.rs`. Each sets `AURELIA_CONFIG_DIR` to a temp dir and `AURELIA_NO_DAEMON=1`, so the command neither forwards to a session daemon nor touches the user's config. None of them contacts Steam: they stop at config/session errors before any network call. `session_encryption.rs` additionally holds a Unix-only `daemon_e2e` module that spawns `aurelia daemon` with `AURELIA_DAEMON_SOCKET` pointing into the temp dir, waits for its socket and identity marker, and kills it on drop.

Files are prefixed by area (`cli_*`, `compat_*`, `config_*`, `launch_*`). Helpers shared between them live in `tests/common/mod.rs`, pulled in with `mod common;`: `aurelia(config_dir, args)` runs the binary with `AURELIA_CONFIG_DIR` and `AURELIA_NO_DAEMON=1` set, `stderr` and `out` turn captured output into text, and `json_path` / `vdf_path` escape a path for a JSON or VDF fixture so the fixtures also work with Windows backslashes.

Two snapshot files live in `tests/snapshots/`: `cli_json_shapes.txt` (checked by `tests/cli_json_shapes.rs`) and `cli_help.txt` (every `--help` text, checked by the unit test `cli_help_matches_snapshot` in `src/app/run/tests/snapshots.rs`). Running the tests with `AURELIA_UPDATE_SNAPSHOTS` set rewrites them instead of comparing. `.gitattributes` keeps them LF so the byte-for-byte comparison holds on Windows checkouts.

The suite passes on Linux, Windows and (since v0.4.0) macOS. `tests/launch_symlink_deployment.rs` is `#![cfg(unix)]` and the `daemon_e2e` module is `#[cfg(unix)]`. The rest runs on both.

Unit tests live next to the code they cover, in `<module>/tests/<topic>.rs` (see [Section 5](#5-in-crate-unit-test-modules)). CI runs everything on each push and pull request (see [Section 6](#6-ci-checks)).

---

## 2. Per-File Breakdown

### `tests/cli_json_shapes.rs`
**Subsystem:** offline `--json` output shapes (binary-driven). The sandbox is a fake `HOME` with a Steam root (`libraryfolders.vdf`, `appmanifest_570.acf`, a game directory), a `config.json` and a `library_cache.json`. The binary runs with a cleared environment plus `AURELIA_DISABLE_KEYRING=1`.

- `json_shapes_match_snapshot` (`:175`): runs 15 commands (`collections create/add/list/show`, `list`, `list -i`, `libraries`, `config show`, `config game 570`, `scripts list`, `launch-targets 570`, `launch-options 570`, `cloud sync 570`, `info 570`, `install 570 --dry-run`) and reduces each output to a type skeleton (keys kept, values replaced by their JSON type). One line per command, with its exit code, must match `tests/snapshots/cli_json_shapes.txt`.
- `list_reports_installed_game_from_fake_steam_root` (`:202`): `list` reports app 570 as installed, with its name, canonical install path and store URL.
- `v025_bare_array_cache_lists_the_same_games` (`:222`): a v0.2.5 bare-array `library_cache.json` lists the same games as the current object form.
- `auth_required_error_is_typed` (`:239`): `launch-options 570` without a session fails with a JSON error of type `auth_required`.

### `tests/compat_discovery.rs`
**Subsystem:** runner component discovery & version parsing (`src/core/components.rs`).

- `test_version_parsing` (`compat_discovery.rs:2`): verifies `parse_short_version` (`src/core/components.rs:361`) normalises DXVK / VKD3D-Proton version strings (`"dxvk (v2.7.1-404-g0bf876eb)"` → `"2.7.1-404"`, empty → `"unknown"`).
- `test_path_discovery_roots` (`compat_discovery.rs:20`): builds a Proton-style runner tree (`files/lib/wine/dxvk`, `files/share/dxvk/version`, and the critical `files/lib/wine/vkd3d` layout) and asserts `detect_runner_components` (`src/core/components.rs:40`) finds both DXVK and VKD3D, parses their versions, and tags them `ComponentSource::BundledWithRunner`.
- `test_unified_layout_detection` (`:63`): the same detection on the arch-split `files/lib/wine/<component>/<arch>` layout.
- `test_arch_specific_resolution_excludes_64bit_for_32bit_game` (`:104`): a 32-bit game never resolves a 64-bit component directory (neither the `x86_64-windows` arch subdir nor a legacy `lib64` dir).

### `tests/compat_runner_root.rs`
**Subsystem:** runner root inference (`derive_runner_root`, `src/core/runner.rs:497`).

- `test_derive_runner_root_from_wine_bin` (`:6`): a `bin/wine` path resolves to the runner root (two levels up).
- `test_derive_runner_root_from_proton_script` (`:18`): a top-level `proton` script resolves to its directory.
- `test_derive_runner_root_from_dir` (`:28`): a directory resolves to itself.

### `tests/compat_steam_runtime_install.rs`
**Subsystem:** Windows Steam runtime installer wiring (`src/core/runner.rs`: `build_runner_command`, `resolve_runner_opt`, `resolve_steam_runtime_wine`, `steam_runtime_runner_unset_msg`; `src/core/steam_host.rs`: `find_steam_exe_in_prefix`; `aurelia::launch::is_valid_setup_exe`).

- Runner resolution for the installer (`:46`–`:146`): a Proton tree resolves to its bundled bare `files/bin/wine64` rather than `proton run`, while `build_runner_command` still yields `proton run` for games. Bare Wine trees and absolute wine paths are accepted; empty, unknown or non-Wine runners fail with an actionable error.
- `SteamSetup.exe` cache validation (`:175`–`:199`): a PE file is accepted; an HTML error page, a truncated download, an empty or a missing file are rejected.
- `steam.exe` lookup in the prefix (`:221`–`:233`), the unset-runner message (`:247`) and the quiet fuzzy resolver (`:255`–`:275`).

### `tests/config_game_linux_runtime.rs`
**Subsystem:** `config game <appid> --linux-runtime` (binary-driven, v0.4.1).

- `effective_runtime_matches_the_host` (`:10`): `--json config game 570 --linux-runtime sniper` stores `linux_runtime: "sniper"` and reports `linux_runtime_effective` as `sniper` on Linux and `none` elsewhere (containers are Linux-only).

### `tests/config_game_prefix.rs`
**Subsystem:** the per-game custom Wine prefix setter, `config game <appid> --prefix DIR` / `--no-prefix` (binary-driven).

- `prefix_sets_and_clears_the_game_prefix` (`:34`): `--prefix` reports `prefix_dir` and a `wine_prefix` of `<dir>/pfx`; `--no-prefix` nulls `prefix_dir` and returns `wine_prefix` to the library's `compatdata/<appid>/pfx`.
- `prefix_conflicts_with_no_prefix` (`:50`): giving both flags fails.
- `clearing_unset_values_writes_nothing` (`:60`): clearing values that were never set leaves `config.json` untouched and creates no `user_apps.json`.
- `set_then_clear_leaves_no_entry` (`:69`): setting then clearing leaves no `game_configs` entry for the app in `config.json`.

### `tests/config_game_steam_runtime.rs`
**Subsystem:** the `config game <appid> --steam-runtime <auto|on|off>` setter, `--launch-options`, and `user_apps.json` load hardening (binary-driven).

- `enabling_writes_a_complete_valid_user_apps_entry` (`:26`): the setter writes a full `UserAppConfig` entry (every non-defaulted field present) that reads back through the CLI.
- `prefix_mode_round_trips` (`:49`) / `off_and_auto_are_distinct` (`:60`): the per-game values persist and stay distinguishable.
- `corrupt_user_apps_errors_instead_of_resetting` (`:81`) / `setter_refuses_to_overwrite_a_corrupt_file` (`:97`): a corrupt `user_apps.json` fails loudly, and the setter loads first, so it never overwrites the broken file.
- `launch_options_set_validate_and_clear` (`:115`): `--launch-options` stores the line verbatim and takes a value with a leading dash; an invalid line (unterminated quote) fails and keeps the previous one; `--no-launch-options` clears it.

### `tests/config_load_errors.rs`
**Subsystem:** `config.json` load errors (binary-driven). A missing file yields defaults; an existing file that fails to parse is an error and must never be replaced by defaults.

- `corrupt_config_is_not_overwritten_by_a_saving_command` (`:38`), `corrupt_config_reports_a_parse_error_not_a_missing_runner` (`:55`), `corrupt_config_error_names_the_file_and_location` (`:67`), `corrupt_config_fails_every_reading_command` (`:80`).
- `missing_config_still_yields_defaults` (`:100`) / `missing_config_can_still_be_written` (`:114`).

### `tests/config_path_resolution.rs`
**Subsystem:** Steam executable/install-dir path resolution & sanitisation (`src/steam_client/process.rs`, `src/steam_client/mod.rs`).

- `test_batman_path_resolution` (`:9`): builds a fake Steam library (manifest + nested `Win32/BatmanOrigins.exe`), deliberately corrupts `install_path`, then calls `internal_legacy_launch_adhoc` (`src/steam_client/process.rs:722`) and asserts the resolver still *finds* the exe (failure must not be "not found").
- `test_colon_preservation_on_linux` (`:89`): `sanitize_install_dir` (`src/steam_client/mod.rs:207`) preserves `:` on Linux (sanitises on Windows). For an unknown id, `resolve_install_game_info` (`src/steam_client/manifests.rs:235`) returns the display name `App <id>` and no PICS `installdir`.

### `tests/config_steam_runtime_runner.rs`
**Subsystem:** the `config steam-runtime-runner` setter (binary-driven).

- `setting_an_installed_runner_persists_and_reports_resolved_wine` (`:36`), `setting_an_uninstalled_runner_saves_but_warns_cleanly` (`:55`), `viewing_when_unset_explains_how_to_set_it` (`:79`), `empty_value_clears_the_runner` (`:90`), `install_without_a_runner_gives_actionable_guidance` (`:106`; on Linux and macOS it names `aurelia proton list` and `config steam-runtime-runner`, elsewhere the "only supported on Linux and macOS" error comes first).

### `tests/launch_dll_overrides.rs`
**Subsystem:** `WINEDLLOVERRIDES` string construction (`build_dll_overrides`, `src/core/dll_overrides.rs:125`, called with a `DllOverrideInputs` struct).

- `test_build_dll_overrides_baseline` (`:4`): default build keeps Steam integration DLLs (`vstdlib_s=n`, `steamclient=n`) and omits unsafe D3D/DXGI defaults and overlay disabling.
- `test_build_dll_overrides_dxvk_active` (`:25`) / `_vkd3d_active` (`:42`): correct D3D keys appear per active layer. Overlay gets disabled when DXVK is active.
- `test_build_dll_overrides_local_dll_skip` (`:57`): a locally present `d3d11.dll` suppresses its override entry.
- `test_build_dll_overrides_steam_enabled_omits_steam_overrides` (`:76`): with Steam integration on, Steam client DLLs are NOT neutralised (so Steamworks/Family-Sharing can init) while graphics overrides still apply.
- `test_build_dll_overrides_strict_dxvk` (`:97`) / `_strict_dxvk_ignores_local` (`:118`): strict mode emits `=n` (native-only, not `n,b`) and ignores local DLL presence.

### `tests/launch_dll_resolution.rs`
**Subsystem:** DLL provider resolution & diagnostic report (`src/launch/dll_provider_resolver.rs`).

- `test_dll_resolution_report_includes_runner_candidates` (`:9`): constructs a Proton tree with a bundled DXVK component, runs `DllProviderResolver::resolve` (`src/launch/dll_provider_resolver.rs:103`) with `D3D12ProviderPolicy::Auto` for an x86_64 target, and asserts the `d3d11` resolution lists a `DllProvider::Runner` candidate that `exists`, and that the report's `scan_roots` and `components_found` are populated.

### `tests/launch_dxvk_evidence.rs`
**Subsystem:** runtime log classification (`classify_graphics_evidence`, `src/logging/wine_capture.rs:82`).

- `test_new_dxvk_patterns` (`:4`): asserts that DXVK runtime log lines (game banner, `D3D11InternalCreateDevice`, `Presenter` swapchain, `Vulkan: Found vkGetInstanceProcAddr`) are recognised as `"DXVK Detected"` evidence. This proves at runtime which graphics translation layer actually engaged.

### `tests/launch_preflight.rs`
**Subsystem:** preflight + spawn stages and their diagnostic artifacts (`src/launch/stages/preflight.rs`, `src/launch/stages/spawn_process.rs`).

- `test_pipeline_preflight_prevents_spawn` (`:7`): `PreflightStage` (`src/launch/stages/preflight.rs:24`) failing on a nonexistent program aborts the pipeline before a later spawn stage runs (the spawn stage panics if reached). The error's `stage_name == "Preflight"`.
- `test_spawn_process_failure_diagnostics` (`:41`): a `SpawnProcessStage` with a custom `Runner` whose `launch` fails on a missing binary maps a `NotFound` IO error to `LaunchErrorKind::GameData` and records `io_kind == "NotFound"`.
- `test_spawn_failure_with_synthetic_lock_shows_hint` (`:114`): a `.aurelia_launch.lock` file present in cwd causes a generic spawn failure to surface a duplicate-instance hint (`duplicate_instance_detected == "true"`, source `lockfile`).
- `test_launch_artifacts_generation` (`:203`): a preflight failure (missing `WINEPREFIX`) still writes the session artifacts: `preflight_report.json`, `effective_env.txt` (sorted), `command.txt`, `dll_resolution.json`.

### `tests/launch_staged_failure.rs`
**Subsystem:** early pipeline stages' validation/error semantics (`src/launch/stages/resolve_game.rs`, `resolve_profile.rs`, `spawn_process.rs`).

- `test_stage_resolution_failure` (`:9`): `ResolveGameStage` with no `app` fails with `LaunchErrorKind::Validation` and stage `ResolveGame`.
- `test_stage_validation_failure_launch_info` (`:25`): `ResolveProfileStage` without `launch_info` fails with `Validation`.
- `test_stage_execution_failure_adhoc` (`:58`): `SpawnProcessStage` with an invalid install/exe fails at stage `SpawnProcess` with kind `Process | Environment | GameData`.

### `tests/launch_summary.rs`
**Subsystem:** pipeline orchestration + per-session launch summary (`src/launch/pipeline.rs`, `src/logging/session.rs`).

- Defines `MockSuccessStage` / `MockFailStage` implementing `PipelineStage` (`src/launch/pipeline.rs:8`) and runs them through `LaunchPipeline` (`:13`).
- `test_summary_written_on_success` (`:34`): on success the summary (`load_launch_summary`) records `LaunchResult::Success`, no failing stage, a positive total duration, and per-stage durations.
- `test_summary_written_on_failure` (`:54`): on failure it records `LaunchResult::Failure` and the name of the failing stage.

### `tests/launch_symlink_deployment.rs`
**Subsystem:** DLL symlink deployment into the Wine prefix (`deploy_dll_symlinks` / `cleanup_dll_symlinks`, `src/core/dll_symlinks.rs:49` / `:147`). Unix only (`#![cfg(unix)]`).

- `test_symlink_deployment_and_cleanup` (`:10`): deploys a resolved `d3d11` (`DllProvider::Runner`) into `drive_c/windows/system32`, backing up the original builtin to `.bak`. Cleanup restores the builtin and removes the backup.
- `test_symlink_deployment_dual_arch` (`:56`): given sibling `x86_64-windows` / `i386-windows` source dirs, deploys to both `system32` and `syswow64`. Cleanup removes both (no backups existed).

### `tests/launch_validators.rs`
**Subsystem:** launch validators (`src/launch/validators/overrides.rs`) over `PipelineContext`.

- Exercises `OverrideConflictValidator` (`src/launch/validators/overrides.rs:5`) via the `LaunchValidator` trait (`src/launch/validators/mod.rs:6`).
- `test_validator_detects_dxvk_conflict` (`:7`) / `test_validator_detects_vkd3d_conflict` (`:25`): when a graphics layer is enabled and the user sets a conflicting `WINEDLLOVERRIDES`, the validator emits exactly one warning with code `OVERRIDE_CONFLICT_DXVK` / `OVERRIDE_CONFLICT_VKD3D`.
- `test_validator_no_conflict_when_layers_disabled` (`:42`): no warning when the layer is off.
- `test_validator_detects_contradiction` (`:58`): self-contradicting overrides (`d3d11=b;d3d11=n`) yield `OVERRIDE_CONTRADICTION`.

### `tests/login_warning.rs`
**Subsystem:** interactive `login` (`cmd_login`, `src/app/commands/auth.rs`) up to the username prompt (binary-driven, null stdin, `AURELIA_DISABLE_KEYRING=1`, `AURELIA_PASSWORD` removed).

- `plaintext_session_prefers_the_persona_name` (`:25`), `plaintext_session_falls_back_to_the_account_name` (`:41`), `locked_session_with_a_name_hint_warns_with_the_name` (`:56`), `locked_hintless_session_warns_without_a_name` (`:83`): the "already logged in" warning names the stored persona, else the account, else the encrypted envelope's `display_name` hint.
- `no_session_prints_no_warning` (`:103`) / `empty_session_prints_no_warning` (`:120`).
- `empty_username_stops_before_password` (`:111`): with closed stdin the username reads as empty and `login` fails with `no Steam username given`, before the tty password prompt.

### `tests/session_encryption.rs`
**Subsystem:** encrypted `session.json` error surfacing and `logout` (binary-driven, `AURELIA_DISABLE_KEYRING=1`).

- `keyring_mode_without_a_keyring_names_the_keyring` (`:40`): a keyring-keyed envelope with no keyring fails naming the OS keyring and `aurelia logout`, not as "not logged in".
- `logout_removes_an_unreadable_session` (`:60`): `logout --json` on an unreadable (legacy) envelope still succeeds, deletes `session.json` and reports `"token": "not_revoked"`.
- `legacy_password_envelope_is_unreadable` (`:76`): a legacy password-keyed envelope fails pointing at `aurelia logout`, not as "not logged in".
- `daemon_e2e` (Unix): `logged_out_stays_a_plain_not_logged_in` and `daemon_surfaces_the_restore_error`, the same checks through a forwarded command.

---

## 3. Test File → Subsystem Map

| Test file | Subsystem under test | Primary production code |
| --- | --- | --- |
| `cli_json_shapes.rs` | Offline `--json` output shapes, bare-array library cache | `src/app/commands/`, `tests/snapshots/cli_json_shapes.txt` |
| `compat_discovery.rs` | Runner component discovery & version parsing | `src/core/components.rs:40`, `:361` |
| `compat_runner_root.rs` | Runner root inference | `src/core/runner.rs:497` |
| `compat_steam_runtime_install.rs` | Steam runtime installer runner + setup cache | `src/core/runner.rs`, `src/core/steam_host.rs`, `src/launch/` (`is_valid_setup_exe`) |
| `config_game_linux_runtime.rs` | `config game --linux-runtime` | `src/app/commands/config.rs`, `src/launch/linux_runtime.rs` |
| `config_game_prefix.rs` | `config game --prefix` / `--no-prefix` | `src/app/commands/config.rs`, `src/core/paths.rs` |
| `config_game_steam_runtime.rs` | `config game --steam-runtime`, `--launch-options`, `user_apps.json` hardening | `src/app/commands/config.rs`, `src/core/config.rs` |
| `config_load_errors.rs` | Corrupt vs missing `config.json` | `src/core/config.rs` |
| `config_path_resolution.rs` | Steam exe/install-dir resolution & sanitisation | `src/steam_client/process.rs:722`, `src/steam_client/mod.rs:207` |
| `config_steam_runtime_runner.rs` | `config steam-runtime-runner` setter | `src/app/commands/config.rs` |
| `launch_dll_overrides.rs` | `WINEDLLOVERRIDES` construction | `src/core/dll_overrides.rs:125` |
| `launch_dll_resolution.rs` | DLL provider resolution + report | `src/launch/dll_provider_resolver.rs:103` |
| `launch_dxvk_evidence.rs` | Runtime graphics-layer log classification | `src/logging/wine_capture.rs:82` |
| `launch_preflight.rs` | Preflight + spawn stages, session artifacts | `src/launch/stages/preflight.rs`, `spawn_process.rs` |
| `launch_staged_failure.rs` | Early pipeline stage error semantics | `src/launch/stages/resolve_game.rs`, `resolve_profile.rs`, `spawn_process.rs` |
| `launch_summary.rs` | Pipeline orchestration + launch summary | `src/launch/pipeline.rs`, `src/logging/session.rs` |
| `launch_symlink_deployment.rs` | DLL symlink deploy/cleanup into prefix (Unix) | `src/core/dll_symlinks.rs:49`, `:147` |
| `launch_validators.rs` | Launch override-conflict validators | `src/launch/validators/overrides.rs`, `src/launch/pipeline.rs` |
| `login_warning.rs` | `login` session warning, empty username | `src/app/commands/auth.rs` |
| `session_encryption.rs` | Encrypted-session errors, `logout`, daemon surfacing | `src/core/config.rs`, `src/core/session_crypto.rs`, `src/app/commands/auth.rs` |

---

## 4. umu Integration Notes

The umu integration landed as a wrapper rather than a separate `impl Runner`: `ResolveComponentsStage` (`wants_umu`, `src/launch/stages/resolve_components.rs`) sets `ctx.use_umu` and `ctx.umu_run`, and `WineTkgRunner` (`src/launch/runners/wine_tkg/mod.rs`) then spawns through `umu-run` instead of Proton directly. The `Runner` trait (`src/launch/runners/runner.rs:94`) is implemented by `LuxtorpedaRunner`, `WineTkgRunner` and the private `NativeRunner` in `src/launch/stages/resolve_components.rs`, plugged into the pipeline via `ctx.runner`. The following existing tests bound umu's behaviour:

### Tests that would be directly affected / must stay green

- **`compat_runner_root.rs`**: `derive_runner_root` (`src/core/runner.rs:497`) currently understands `bin/wine` and top-level `proton` scripts. umu invokes Proton through `umu-run`, so the runner-root passed downstream may be a umu launcher path rather than a `proton` script. If umu changes how the root is derived, add a `test_derive_runner_root_from_umu_*` case here mirroring the existing three.

- **`launch_staged_failure.rs`**: these assert the staged failure contract (`ResolveGame` → `ResolveProfile` → `SpawnProcess`, with `stage_name` / `LaunchErrorKind`). A umu runner must produce the *same* error semantics from `SpawnProcessStage`. Adding a umu runner that returns a different error kind would break `test_stage_execution_failure_adhoc` (`:58`). Keep it within `Process | Environment | GameData`.

- **`launch_summary.rs`**: runner-agnostic by construction (uses mock stages), but it locks the summary schema (`LaunchResult`, `failing_stage`, `stage_durations_ms`). A umu launch must still flow through `LaunchPipeline::run` so its stages appear in the summary. Good place to add a umu-named-stage assertion if umu introduces a dedicated stage.

- **`compat_discovery.rs`**: `detect_runner_components` (`src/core/components.rs:40`) scans the Proton `files/lib/wine/{dxvk,vkd3d}` layout. umu typically delegates to a Proton/GE runner whose tree matches this layout, so discovery should keep working, but if umu manages its own runtime store (e.g. `~/.local/share/umu`), a new test fixture for that root would be needed.

### Tests with indirect exposure

- **`launch_preflight.rs`**: `PreflightStage` validates the program path and `WINEPREFIX`. umu manages prefixes itself (`UMU_ID`, auto-created `pfx`), so preflight expectations (and `test_launch_artifacts_generation`'s `WINEPREFIX`-must-exist assumption at `:203`) may need a umu-aware variant.
- **`launch_dll_overrides.rs` / `launch_dll_resolution.rs` / `launch_symlink_deployment.rs`**: graphics-layer plumbing is shared regardless of runner, and is only affected if umu's bundled-DXVK location differs from the standard Proton tree.

### Where new umu-specific tests fit

1. A new `launch_umu_runner.rs` in `tests/` (mirroring `src/launch/runners/wine_tkg/tests/build_env.rs`) exercising the umu `Runner` impl's `build_env` (UMU_ID, store/prefix env), `build_command` (`umu-run` invocation), and `launch`.
2. New cases in **`compat_runner_root.rs`** for umu launcher paths.
3. New cases in **`compat_discovery.rs`** if umu introduces its own runtime store layout.
4. An optional end-to-end case in **`launch_summary.rs`** asserting a umu-stage name appears in `stage_durations_ms`.

---

## 5. In-crate unit test modules

Unit tests are not inline. A module `foo.rs` (or `foo/mod.rs`) ends with `#[cfg(test)] mod tests;`, and the tests sit in `foo/tests/`: a `mod.rs` that lists the topics, plus one `<topic>.rs` file per topic. `CONTRIBUTING.md` states the layout; its purpose is to keep source files small. There are 78 such `tests/` directories under `src/`. The larger ones are `src/steam_client/tests/` (20 topic files, from `achievements.rs` to `ufs.rs`, plus binary package fixtures in `fixtures/`), `src/library/cloud_sync/tests/` (6), `src/core/paths/tests/` (5) and `src/app/run/tests/` (4).

Shared helpers are in `src/test_support.rs` (compiled only under `cfg(test)`): `ENV_LOCK`, a process-wide mutex for tests that change environment variables; `EnvGuard::set`, which takes that lock, sets or unsets the given variables and restores them on drop; `write_libraryfolders`, which writes a `steamapps/libraryfolders.vdf` listing the given libraries; and `make_exec`, which creates an executable shell stub.

In lib unit tests `config_dir()` (`src/core/config.rs`) returns a throwaway temp directory unless `AURELIA_CONFIG_DIR` is set, so they never read or write the user's config (`src/core/config/tests/test_dir.rs` asserts this). Tests under `src/app/` belong to the binary crate and do not get that directory, so they must not load or save config.

The modules added since v0.2.0:

| Module | Covers | Added in |
| --- | --- | --- |
| `src/compat/anticheat/tests/detect.rs` | EAC/BattlEye marker detection in an install dir (depth limit, case, Unreal layout), runtime ids and env vars | `ea4cf6d` |
| `src/app/output/tests/input_pump.rs` | Shared stdin line reader (cancel-safe, EOF), `user_path` against the client cwd, client stdin inside a daemon scope, TTY prompts without the idle pump | `5d39dff`, `0ea21e1`, `82803c4`, `3c7f1e7` |
| `src/core/dll_overrides/tests/parse.rs` | `WINEDLLOVERRIDES` merging by DLL name (comma groups, case, last entry wins, fill-only) | `a25f77d`, `5736d27` |
| `src/core/paths/tests/game_library.rs` | Library holding a game (manifest in any library, `install_path` first), `compatdata` and save prefix in that library | `c60ca8e`, `df379a2` |
| `src/core/fsutil/tests/steam_appid.rs` | `steam_appid.txt`: existing file kept, partial file removed on write failure | `dcb26ba`, `e6fdf6e` |
| `src/core/steam_host/tests/client_install.rs` | Whether a real Steam client is installed (root files, `PATH`, Flatpak app dir) | `54e0219` |
| `src/core/steam_host/tests/launcher.rs` | Steam launcher choice (`PATH` → `steam.sh`, never from Flatpak/Snap roots, Flatpak run), zombie-aware running check | `cbdbf39`, `d61c2e8` |
| `src/core/time/tests/wait_until.rs` | `wait_until` polling and timeout | `dcc3587` |
| `src/app/daemon/transport/tests/endpoint.rs` | Socket dir created/tightened owner-only, symlinked dir refused, endpoint keyed by config dir | `40ec699`, `93712c0` |
| `src/launch/game_process/tests/quoting.rs` | `windows_command_line` quoting for the UAC (`runas`) relaunch, `needs_elevation` (error 740) | `828b341` |
| `src/steam_client/workshop/tests/collections.rs` | Only file type 2 is a Workshop collection | `45213d4` |
| `src/web/web_session/tests/cookies.rs` | Cookie parsing/merging, market eligibility error typing | `ada6df9` |
| `src/core/paths/tests/custom_prefix.rs` | Per-game custom prefix dir replaces `compatdata`, `WINEPREFIX` and saves follow it, other games keep `compatdata` | `01365eb` |
| `src/app/commands/config/tests/prefix_dir.rs` | `--prefix` dir tidied, empty dir rejected, relative dir resolved against the client cwd | `10ef582` |
| `src/app/commands/config/tests/settle_entry.rs` | Per-game config entry saved only when it changes, default entries dropped, unknown-only entries kept | `b8a1fb0` |
| `src/core/config/tests/unknown_keys.rs` | Unknown keys in `config.json` and `user_apps.json` kept on save | `4ad9dee` |
| `src/core/config/tests/test_dir.rs` | Unit tests never use the real config dir | `10d1b2a` |
| `src/steam_client/language/tests/choices.rs` | Install language choices (base and DLC language depots, platform filter), `--language` normalised, unknown language typed with the choices listed | `21fbc58` |
| `src/app/commands/install/tests/dry_run.rs` | Language fields in `install --dry-run` JSON, `--language` parsing | `21fbc58` |
| `src/steam_client/depots/tests/shared.rs` | Shared-install depot resolved through its owner app, error names the owner app | `dd813e2` |
| `src/steam_client/depot_files/tests/failures.rs` | Depot file download: disk full and other local IO errors stop, network errors try the next pool | `dd813e2` |
| `src/app/commands/depot/tests/format.rs` | `depots files` entry lines and JSON (`sha1`, chunks) | `dcb20d8` |
| `src/core/models/tests/depot_platform.rs` | `DepotPlatform::ALL` lists every platform once (macOS included), names round-trip | `3e4d068` |
| `src/app/commands/install/tests/auto_select.rs` | Platform auto-selection per host (macOS depots on macOS) | `fd84ee7` |
| `src/app/commands/library/tests/installed_platform.rs` | Installed platform from the install dir (`.app` bundle, `.exe`, neither) | `414b82c` |
| `src/steam_client/tests/launch_command.rs` | `LaunchInfo::command`: install-relative paths, leading separators, `workingdir` else install dir | `47b66b8` |
| `src/launch/stages/resolve_components/tests/app_bundle.rs` | macOS `.app` bundles run their `CFBundleExecutable` | `8f6ebac` |
| `src/core/steam_host/tests/detection.rs` | Running Steam on macOS (`steam_osx` of this user only) | `6a3cfd9` |
| `src/compat/running/tests/app_processes.rs`, `src/compat/proc_admin/tests/tree.rs` | A process carrying the app id is found; a process tree includes its spawned child (shared by the `/proc` and macOS process-list paths) | `647f64f` |
| `src/core/steam_host/tests/exit_sync.rs` | Waiting for Steam's own exit cloud upload from its logs | `a6d88e8` |
| `src/steam_client/tests/licence_list.rs` | Licence list: inactive and borrowed licences, fingerprint, package app ids (fixtures `package-660700.bin`, `package-799655.bin`), family DLC rule | `c6d295d` |
| `src/core/config/tests/dlc_cache.rs` | DLC cache refresh rules, account and licence binding, throttling pause | `0364890` |
| `src/app/commands/info/tests/dlc.rs` | Retired DLC hidden unless owned, installed, disabled or `--all`; DLC image URLs | `89f9f85` |
| `src/core/config/tests/art_cache.rs`, `src/app/commands/library/tests/art.rs` | Library art cache staleness and layout version, hashed art URLs, app types and store status labels | `3963d71` |
| `src/library/tests/install_dir.rs` | Installs under `steamapps/music/` | `4c506f3` |
| `src/app/output/tests/table.rs` | `Table` layout and last-column wrapping | `ab6b352` |
| `src/core/version/tests/display.rs` | `--version` text: number and codename | `698d948` |
| `src/app/commands/auth/tests/confirmation.rs` | `confirmation_methods` event of `login --json` | `1523be6` |
| `src/steam_client/tests/platform_switch.rs` | Reusing the installed build in a platform switch: links, rebuilds from old chunks, free-space refusal | `ae82572` |
| `src/compat/mapping/tests/edit.rs`, `src/app/commands/install/tests/windows_build.rs` | Adding and removing a `CompatToolMapping` entry in `config.vdf` text; when an install sets or removes the Steam Play tool | `1d4a969` |
| `src/library/relocate/tests/plan.rs` | Move planning: where the Proton prefix goes (symlink-less libraries, main library, custom prefix), refused destinations, rollback of a failed step, duplicates and `--unify` | `8ba1223` |
| `src/compat/umu/tests/external.rs` | External `umu-run` under any name, `PATH` lookup, `parse_env` | `7efa130` |
| `src/launch/linux_runtime/tests/picks.rs`, `src/launch/stages/linux_runtime/tests/stages.rs` | Steam Linux Runtime picks (tool names, Steam's mappings, Proton `toolmanifest.vdf`), location, command wrapping, stage skips | `1040485` |

Tests that existed before the move now sit in `src/app/run/tests/` (`parse.rs`: path absolutizing, `config download-limit`, `config anticheat-auto-install`; `snapshots.rs`: the `--help` snapshot and the `launch-targets` / `launch-options` JSON shapes), `src/core/config/tests/round_trip.rs` (Steam root by newest sign-in, config fields), `src/steam_client/tests/` (install-dir choice, HTTPS content servers, UFS overrides, Guard-code reader), `src/library/cloud_sync/tests/` (unzip caps, transfer retry, UFS root overrides), `src/library/collections/tests/merge.rs` (pending edits, legacy migration, push guard), `src/app/commands/common/tests/ops.rs` (Steam restart after guarded operations, push guard), `src/app/daemon/tests/session_restore.rs`, `src/compat/proc_admin/tests/names.rs` (clap-parsed daemon detection), `src/compat/proton/tests/releases.rs`, `src/core/runner/tests/resolve.rs` (runners across all Steam libraries) and `src/launch/runners/wine_tkg/tests/build_env.rs` (DLL override merging, `compatdata` in the game's library).

---

## 6. CI checks

`.github/workflows/ci.yml` runs on every push and pull request, with the toolchain pinned to Rust 1.100.0 (also in `rust-toolchain.toml`):

| Job | Runs on | Command |
| --- | --- | --- |
| `fmt` | Ubuntu | `cargo fmt --all -- --check` |
| `clippy` | Ubuntu, Windows, macOS | `cargo clippy --all-targets -- -D warnings`. On Linux it also fails if `too_many_arguments` appears anywhere in `src`, `tests` or `build.rs` (the lint is denied in `Cargo.toml`) |
| `test` | Ubuntu, Windows, macOS | `cargo test --no-fail-fast` |
| `doc` | Ubuntu | `cargo doc --no-deps` with `RUSTDOCFLAGS=-D warnings` |
| `typos` | Ubuntu | `crate-ci/typos` spell check, configured by `.typos.toml` |

`.github/workflows/deny.yml` runs `cargo deny` (configured by `deny.toml`) on every push and pull request and weekly: `check advisories` and `check bans licenses sources` as separate matrix entries. The advisories entry does not fail a push or pull request, only the scheduled run.
