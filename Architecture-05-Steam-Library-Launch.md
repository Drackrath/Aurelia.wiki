# 05. Steam Library & Game Launch

This page documents the `SteamClient` modules that drive library discovery and game launching:

| File | Role |
|------|------|
| [`src/steam_client/library.rs`](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/library.rs) | Owned/Family-Shared game discovery, PICS app metadata, store info, update detection. |
| [`src/steam_client/launch.rs`](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/launch.rs) | The launch *entry point* (`play_game`), launch-entry selection, and the update/verify download driver. |
| [`src/steam_client/anticheat.rs`](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/anticheat.rs) | Pre-launch install of missing Proton anti-cheat runtimes (`ensure_anticheat_runtimes`). |
| [`src/steam_client/linux_runtime.rs`](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/linux_runtime.rs) | Pre-launch install of a missing Steam Linux Runtime (`needed_runtime`, `ensure_linux_runtime`, v0.4.1). |

All four are `impl SteamClient` blocks. The struct and the shared imports they pull in with `use super::*` live in the module root (`src/steam_client/mod.rs`); the DTOs are in `src/steam_client/types.rs` and the PICS/VDF helpers in `src/steam_client/pics.rs` (see [03](Architecture-03-Steam-Client-Core)).

> **Why this page matters for the umu-launcher work:** `launch.rs::play_game` is where the *native vs Proton* decision begins, but it then hands off to a pipeline that ultimately builds the `proton run` command elsewhere. The full call path and every Proton/native decision point are traced in [§3](#3-launchrs-the-launch-entry-point) and [§6](#6-launch-relevant-notes-umu-integration).

---

## 1. Purpose & Role

- **`library.rs`** answers *"what can this account play, and is it up to date?"* It talks to Steam's CM service methods (`Player.GetOwnedGames`, `FamilyGroups.*`, `StoreBrowse.GetItems`) and to the PICS product-info system, then caches results to disk.
- **`launch.rs`** answers *"run this game now."* `play_game` resolves the right launch entry, decides native-Windows vs native-Linux vs Proton, installs a missing Proton anti-cheat runtime and (since v0.4.1) a missing Steam Linux Runtime, performs Cloud sync-down, spawns the process (directly or through the launch pipeline), records the running game, blocks on exit, and syncs the cloud back up. It also hosts the shared download engine used by both `update_game` and `verify_game`.

---

## 2. `library.rs`: Library, Metadata & Ownership

### 2.1 Owned games (`Player.GetOwnedGames`)

`fetch_owned_games` ([library.rs:23](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/library.rs)) calls the `Player.GetOwnedGames` service method (request built by `owned_games_request`) with `include_appinfo`, `include_played_free_games` and `include_free_sub`, so free games claimed into the library count as owned even before they are played. It maps each result into an `OwnedGame` and writes `save_library_cache(&owned, steam_id)` ([library.rs:54](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/library.rs)) so the library is browsable offline. `load_library_cache` (`src/core/config.rs`) reads the cache back.

### 2.2 Family Sharing (`FamilyGroups.*`)

`fetch_family_shared_apps` ([library.rs:61](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/library.rs)) is a two-step CM flow:

1. `FamilyGroups.GetFamilyGroupForUser` → resolves the caller's `family_groupid`. If `0`, the account is in no family group and an **empty list** is returned ([library.rs:77-80](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/library.rs)).
2. `FamilyGroups.GetSharedLibraryApps` with `include_own(false)` → lists apps shared **by other members** (not the caller's own), capped at `max_apps(10_000)`, producing `SharedApp { app_id, name, owner_steamid }`.

The `owner_steamid` is the first entry of `owner_steamids` ([library.rs:109](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/library.rs)). This is the account whose license must authorise the launch, and it is exactly why family-shared launches force Steam integration on (see [§3.1](#31-step-1-steam-integration--family-sharing-gate)).

### 2.3 App metadata via PICS

All raw appinfo flows through `SteamClient::pics_buffer` (`src/steam_client/mod.rs:289`, over `pics_app_buffer` in `src/steam_client/pics.rs`), which issues a `CMsgClientPICSProductInfoRequest` job and returns the app's product-info **buffer** (usually *binary* VDF, occasionally text). Consumers parse it with `find_vdf_in_pics` (`src/steam_client/pics.rs:209`), which reads both forms; a text-only parse of binary appinfo would silently yield no DLC/depots:

| Function | Line | Returns |
|----------|------|---------|
| `get_extended_app_info` | [library.rs:193](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/library.rs) | `ExtendedAppInfo` { name, DLC ids, depots, launch options, active branch } |
| `fetch_ufs_config` | [library.rs:260](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/library.rs) | `UfsConfig`: Cloud auto-cloud save rules (`savefiles`) and per-OS `rootoverrides` |
| `fetch_online_required` | [library.rs:276](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/library.rs) | `bool` derived from `common/category` |
| `fetch_store_apps` | [library.rs:352](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/library.rs) | `StoreAppInfo[]` via `StoreBrowse.GetItems` (over CM, not HTTPS) |
| `fetch_store_art` | [library.rs:306](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/library.rs) | `StoreArt` per app (hashed artwork, app type, `StoreStatus`) via `StoreBrowse.GetItems`, for `list` (v0.4.0) |
| **`get_product_info`** | [library.rs:419](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/library.rs) | **`(Vec<LaunchInfo>, Option<DepotPlatform>)`**: the launch entries that drive `play_game`, and the platform the installed depots pin down |

`get_product_info` is the direct dependency of the launch path: since v0.4.0 it takes the `LibraryGame`, fetches the PICS buffer and, through `product_info_from_buffer`, calls `parse_launch_info_from_vdf(appid, &raw_vdf, host)` ([library.rs:468](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/library.rs), `host` = `DepotPlatform::host()`) and works out the installed platform from the appmanifest's depots (`pics::installed_depot_platform`: the one platform whose selection keeps every installed non-DLC depot). If the request fails with a closed CM connection (`is_closed_connection_text`, typical after a long download), it runs `restore_session()` and retries once.

Free helpers in this file:
- `launch_options_from_section` ([library.rs:553](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/library.rs)): raw `(executable, arguments)` pairs from the PICS `config/launch` section (the data behind the **`launch-options` command**).
- `depots_from_section` ([library.rs:533](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/library.rs)): numeric depot ids/names only.

### 2.4 Ownership & update detection

Ownership is implied: `OwnedGame` comes from `GetOwnedGames`, while `SharedApp` is everything available *not* owned. The actual depot-key check that proves ownership at download time lives in the download driver (`get_depot_key` skips depots that aren't owned, see `run_depot_loop`, `src/steam_client/download.rs:85`).

Update detection compares local vs remote depot manifests:
- `check_for_updates` ([library.rs:118](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/library.rs)) iterates installed games and reads `local_manifest_info` ([library.rs:157](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/library.rs)) from `appmanifest_<id>.acf` (parsed by `crate::core::acf`): the installed depot manifests, the active branch and whether Steam's `StateUpdateRequired` flag is set. Offline, or when no remote manifests come back, the flag alone decides `update_available`. Otherwise it fetches `remote_manifest_ids` and calls `update_state`.
- `update_state` ([library.rs:581](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/library.rs)) returns `(update_available, steam_config_mismatch)`. An update is available when an installed depot is behind, or when the flag is set and no depot is recorded. Since v0.3.0, a set flag with every installed depot already current is **not** an update: it sets `LibraryGame.steam_config_mismatch` instead. Steam sets the flag that way when it wants a different depot set (another language, or the other platform's depots because of a compatibility-tool mapping), and treating it as an update made `update` fetch the same depots again and rewrite the appmanifest, after which Steam set the flag again on its next start. `list` shows such a game as `mismatch`, and `update` without an app id (`cmd_check_updates`, `src/app/commands/install/update.rs`) lists it under `steam_config_mismatch` in its `--json` output.
- `installed_depots_need_update` ([library.rs:591](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/library.rs)): a pure helper that flags an update only when an **installed** depot's manifest differs from remote (non-installed platform depots are ignored). Covered by `src/steam_client/library/tests/update_detection.rs`.

---

## 3. `launch.rs`: The Launch Entry Point

The public entry point is `play_game` ([launch.rs:388-722](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/launch.rs)). It is the orchestrator. It does **not** itself build the Proton command. Since v0.3.0 the launch switches travel in one `LaunchFlags` struct ([launch.rs:12](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/launch.rs)). Signature:

```rust
pub async fn play_game(
    &mut self,
    app: &LibraryGame,
    proton_path: Option<&str>,            // explicit/driver-supplied Proton
    user_config: Option<&UserAppConfig>,  // per-game env / launch options
    launch_option: Option<&str>,          // explicit launch entry id
    on_target_resolved: Option<&TargetCallback>,  // dyn Fn(Option<&str>) + Send + Sync
    flags: LaunchFlags,
) -> Result<LaunchInfo>

pub struct LaunchFlags {
    pub force_windows: bool,              // --windows: run the .exe path
    pub force_native_engine: bool,        // --native-engine: Luxtorpeda etc.
    pub force_umu: bool,                  // --umu: run Proton through umu-run
    pub umu: UmuRequest,                  // --umu-run / --umu-env (v0.4.1)
    pub launch_script_override: Option<PathBuf>,
    pub disable_launch_script: bool,
    pub steam_enabled: bool,              // --steam: bridged launch
    pub prefer_native_target: bool,       // per-game native-build preference
    pub shaders: ShaderLaunch,            // shader pre-cache options
    pub on_runtime: Option<RuntimeEventFn>, // Steam Linux Runtime events (v0.4.1)
}
```

### 3.1 Step 1: Steam integration & Family-Sharing gate

```rust
let steam_enabled = steam_enabled || forced_steam_reason(app).is_some();   // launch.rs:409
// launch.rs:412-420: get_product_info + explicit launch_option check (see 3.2)
#[cfg(any(target_os = "windows", target_os = "macos"))]
if steam_enabled { SteamClient::ensure_host_steam_ready(30 s).await; }        // launch.rs:425-428
#[cfg(target_os = "linux")]
if steam_enabled { ensure_steam_running(); wait_for_steam_logged_on(30 s).await; }  // launch.rs:429-442
```

A family-shared game can only be authorised by a **running host Steam client**, so `forced_steam_reason` ([launch.rs:377](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/launch.rs)) forces `steam_enabled` on for a family-shared app (`family-shared`) and for any other non-owned app (`licence-unconfirmed`), regardless of the `--steam` flag. When enabled, the host Steam client is started silently if it isn't running, and the launch waits up to 30 s for it to sign in (Windows: registry `ActiveProcess\ActiveUser`; Linux and macOS: `logs/connection_log.txt`) so Steamworks/Family-Sharing can initialise. Both are best-effort: on failure or timeout the game launches anyway with a warning.

### 3.2 Step 2: Resolve the launch entry

```rust
let (launch_options, installed) = self.get_product_info(app).await?;   // launch.rs:412
```

This is the bridge into `library.rs::get_product_info` → `parse_launch_info_from_vdf` → `Vec<LaunchInfo>` (the **`launch-options`** data: per-entry executable, arguments, working dir, and a `LaunchTarget` platform tag), plus `installed`, the platform of the installed depots. With an explicit `launch_option` id, `find_launch_option` and `require_launch_option_installed` narrow the list to that one entry and reject it before Steam is started if it doesn't exist or its executable isn't on disk.

The selection is `select_launch_entry` ([launch.rs:42](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/launch.rs)) over `pick_launch_entry` ([launch.rs:327](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/launch.rs)). It is platform-installation-aware. A game commonly advertises Windows, macOS, and Linux entries, but only one platform's depot is on disk:

- `exe_exists(o)`: does this entry's executable exist under `install_path`? The check goes through `on_disk_path` ([launch.rs:199](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/launch.rs)), which resolves the path case-insensitively (`resolve_path_ignore_case`, `\` or `/`), and the chosen entry's `executable`/`workingdir` are rewritten to the on-disk spelling.
- The *installed platform* is `installed` from `get_product_info` (since v0.4.0; before, `app.platform`), so after a platform switch with the old build's files still on disk the entry of the installed build wins.
- `prefer_windows_target = force_windows || proton_path.is_some()` ([launch.rs:444](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/launch.rs)): whenever we intend to run through Wine/Proton.
- **`prefer_native_target`** (per-game preference) first takes an installed `NativeLinux` entry, if any.
- **If preferring Windows**: an *installed* `WindowsProton` entry, else an installed entry of the installed platform, else any *installed* entry (a Linux-only game can't honour a `--proton` request against a non-existent `.exe`), else any `WindowsProton` entry, else the first.
- **Otherwise**: an installed entry of the installed platform, else any installed entry, else the first.

This guards against the `game_executable_not_found` failure mode.

### 3.3 Step 3: Native vs Proton decision (FIRST decision point)

```rust
let native_windows = force_windows
    || (cfg!(target_os = "windows") && launch_info.target == LaunchTarget::WindowsProton);  // launch.rs:458-459

let chosen_proton_path = if native_windows {
    None
} else {
    match launch_info.target {
        LaunchTarget::NativeLinux | LaunchTarget::NativeMacos => None,
        LaunchTarget::WindowsProton => proton_path.or(Some(launcher_config.proton_version.as_str())),
    }
};   // launch.rs:499-508
```

Two outcomes are decided here:

| Condition | `native_windows` | `chosen_proton_path` | Spawn path |
|-----------|------------------|----------------------|------------|
| `--windows`, or Windows host running a Windows entry | `true` | `None` | `spawn_windows_native` |
| Linux entry (`NativeLinux`), or since v0.4.0 a macOS entry (`NativeMacos`) | `false` | `None` | `spawn_game_process` (NativeRunner) |
| Windows entry on Linux | `false` | `proton_path` ?? `launcher_config.proton_version` | `spawn_game_process` (WineTkgRunner) |

`launcher_config` is loaded at [launch.rs:454](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/launch.rs). `proton_version` is the global default fallback. The resolved platform is logged, and `on_target_resolved` (if given) receives the Proton runner name or `None` for a native launch.

> Proton/Wine only exists on Linux. On a Windows host, a Windows game runs natively, so the `.exe` is executed directly rather than routed through the Proton pipeline.

**Anti-cheat runtimes.** For a Proton launch with `anticheat_auto_install` on (the default), `ensure_anticheat_runtimes` (`src/steam_client/anticheat.rs`, called at [launch.rs:510-512](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/launch.rs)) scans the install dir with `crate::compat::anticheat::detect` (up to 4 levels deep and 20,000 entries; markers are an `EasyAntiCheat` folder or `start_protected_game.exe` for EAC, a `BattlEye` folder or `beclient_x64.dll` for BattlEye). For each detected anti-cheat whose Proton runtime (Proton EasyAntiCheat Runtime, app 1826330; Proton BattlEye Runtime, app 1161040) is not installed in a Linux Steam library (`installed_runtimes`), it installs it with `install_game(.., DepotPlatform::Linux, ..)` and waits for completion, capped at 10 minutes. Offline or on failure it logs a warning and launches anyway. The runtime path then reaches Proton as `PROTON_EAC_RUNTIME` / `PROTON_BATTLEYE_RUNTIME`, set by `ResolveGameFixupsStage` ([09](Architecture-09-Launch-Pipeline)).

**Steam Linux Runtime (v0.4.1).** With `linux_runtime_auto_install` on (the default) and no native Windows launch, `play_game` builds a `RuntimeNeed` ([launch.rs:514-536](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/launch.rs)) and asks `needed_runtime` (`src/steam_client/linux_runtime.rs`) which container the launch will use: on Linux only, and never when umu brings its own (`own_container`: `--umu`, a configured umu, or the `Umu` per-game runner). A luxtorpeda launch (`RuntimeNeed.luxtorpeda`: `--native-engine`, or the `Luxtorpeda` runner with the plugin enabled) gets the runtime its `toolmanifest.vdf` requires, after fetching the plugin. A native Linux game gets the runtime `linux_runtime::native_pick` chooses (per-game choice, else Steam's mappings, else scout); a Proton launch gets the one the Proton build's `toolmanifest.vdf` requires, unless `linux_runtime` is off, the game's choice is `none`, or the launch uses the in-Wine Steam runtime. `ensure_linux_runtime` then installs each missing runtime the container needs (scout also needs soldier) through `install_tool_app`, capped at 15 minutes each, and reports `RuntimeEvent`s (`Installing`, `Progress`, `Installed`, `InstallFailed`) through `LaunchFlags.on_runtime`. Offline or on failure it warns and the launch goes on; the container is then skipped (see [09](Architecture-09-Launch-Pipeline), [11](Architecture-11-Proton-Runners)).

### 3.4 Step 4: Cloud sync-down (best effort)

If cloud sync is on for the game (`LauncherConfig::cloud_sync_enabled(app_id)`: the per-game `cloud_sync` switch if set, else the global `enable_cloud_sync`) and the client is online ([launch.rs:538-620](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/launch.rs)): build a `CloudClient`, resolve the remote root, fetch the app's `UfsConfig` (best effort), build a `CloudPathResolver` (Proton save prefix from `game_save_prefix` only for a Proton launch, UFS root overrides for the target OS, which since v0.4.0 is the entry's platform, `macos` included, Steam ID placeholders), `sync_down`. Divergent saves are left untouched (never clobbered) and the game launches with whatever is on disk; saves that couldn't be placed (unmapped root tokens) or failed to download are logged as warnings/errors. The UFS save rules are kept for the later upload. See [12](Architecture-12-Cloud-Relocate#26-cloud-path--local-path-mapping).

### 3.5 Step 5: Spawn (SECOND decision point / pipeline hand-off)

```rust
let mut child = if native_windows {
    self.spawn_windows_native(app, &launch_info, user_config).await?            // launch.rs:624
} else {
    self.spawn_game_process(app, &launch_info, chosen_proton_path,
        &launcher_config, user_config, LaunchFlags { .. }).await?
        .into()                                                                    // launch.rs:627
};
```

`child` is a `crate::launch::game_process::GameProcess`: either a normal `std::process::Child` or, on Windows, an elevated process started through UAC.

- **`spawn_windows_native`** ([`process.rs:581-629`](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/process.rs)): direct, no compat layer. `resolve_exec_plan` builds the exe path, args (VDF args + user `launch_options`) and working dir with `LaunchInfo::command` (since v0.4.0: VDF `workingdir`, else the install dir, like Steam), and the working dir is created if missing. It then writes `steam_appid.txt` only if the game doesn't ship one (`ensure_steam_appid_logged`), sets `SteamAppId` + user `env_variables`, and calls `Command::spawn()`. If Windows refuses with `ERROR_ELEVATION_REQUIRED` (740), the game needs administrator rights (typical for kernel anti-cheat titles), and `spawn_windows_elevated` ([`process.rs:633`](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/process.rs)) retries through the UAC prompt (`ShellExecuteExW` with `runas`, `src/launch/game_process.rs`); `SteamAppId` and per-game env vars don't reach an elevated game, so it relies on `steam_appid.txt`. **This path bypasses the launch pipeline entirely.**
- **`spawn_game_process`** ([`process.rs:666-718`](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/process.rs)): the Linux compat path. It is a *thin shim*: it builds a `PipelineContext` (`src/launch/context.rs`; copying in `app`, `launch_info`, `launcher_config`, `user_config`, `proton_path` and, from `LaunchFlags`, `force_native_engine`, `force_umu`, the launch-script override/disable, `steam_enabled` and the shader options), attaches a logging session, then runs `LaunchPipeline::with_default_stages()`. **All command/env construction and the actual Proton invocation happen inside the pipeline, not here.** It returns `ctx.child`.

### 3.6 Step 6: Track, wait, sync-up

A `RunningGame` record is written ([launch.rs:666-676](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/launch.rs)) so `aurelia stop <app_id>` can find and kill the process. For the Proton path it also records the game's own wineprefix: a per-game `compatdata` prefix, resolved in the game's own library from `app.install_path`, or the custom prefix set with `config game --prefix` (`LauncherConfig::prefix_dir`, since v0.3.0). The shared master prefix is never recorded: sweeping it on stop would also kill the bridged Steam client ([launch.rs:652-665](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/launch.rs)). Then it waits for the child on the blocking pool (`spawn_blocking`, so a long game doesn't stall the daemon's runtime), keeps waiting while processes carrying the app id survive a wrapper that exited (`running::processes_for_app`, re-recording the surviving PID), clears the running record ([launch.rs:695](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/launch.rs)), and finally `sync_up`s the cloud (failures logged, never surfaced as a launch error: the game already ran, [launch.rs:698-719](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/launch.rs)).

### 3.7 `--steam` bridged launch and the master runtime

The **`--steam` bridged launch** is threaded as the `steam_enabled` boolean from `play_game` ([§3.1](#31-step-1-steam-integration--family-sharing-gate)) into `PipelineContext.steam_enabled`. The behavioural difference is realised downstream in `WineTkgRunner::build_env` (`src/launch/runners/wine_tkg/env.rs`), through `resolve_steam_mode_for` (`src/launch/runners/wine_tkg/steam_mode.rs`) (`HostBridge` / `InWineRuntime` / `Standalone`):

- **Bridged (`steam_enabled`):** `STEAM_COMPAT_CLIENT_INSTALL_PATH` points at the **real host Steam** (`steam_host::host_steam_client_path()`, `None` unless a Steam client is actually installed), and the steam-client DLL overrides are left empty so Proton's builtin `lsteamclient` bridges to the running client.
- **Standalone:** `STEAM_COMPAT_CLIENT_INSTALL_PATH` points at a **fake steam trap** (`steam_host::setup_fake_steam_trap`: dummy `steam`/`steam.sh` scripts that `exit 0`), and the steam DLLs are neutralised (`steamclient=n;…`).

Distinct from the host bridge is the **master Windows Steam runtime**: when enabled, `WineTkgRunner::prepare_prefix` (`src/launch/runners/wine_tkg/prefix.rs`) spawns a background Windows `steam.exe` *inside the wineprefix* (`<proton> run …\steam.exe -silent …`) and waits for readiness. It is provisioned by `install_master_steam()` in [`src/launch/mod.rs`](https://github.com/Drackrath/Aurelia/blob/main/src/launch/mod.rs).

### 3.8 Download driver (`update_game` / `verify_game`)

`update_game` ([launch.rs:724](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/launch.rs)) and `verify_game` ([launch.rs:733](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/launch.rs)) both call `start_manifest_download(appid, verify_mode, shared_state)` ([launch.rs:742-968](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/launch.rs)). It resolves the install root + appmanifest (since v0.4.1 a game with no appmanifest is refused with a typed `not_found` error that points at `install` or `import`, instead of being created) and resolves the depots with `depots::fetch` (`src/steam_client/depots.rs`), limited to the depots recorded in the appmanifest's `InstalledDepots`, then builds `ManifestSelection`s with `ResolvedDepots::download_selections` (remote manifests for update, the local ones for verify). Depots the appmanifest tags with a `dlcappid` are marked optional (`mark_dlc_optional`), so a DLC depot whose key Steam refuses (no licence) is skipped with a warning instead of failing the whole verify or update. It then fetches content servers and runs the shared `run_depot_loop` (`src/steam_client/download.rs:85`: per-depot key via `get_depot_key`, manifest request code, CDN auth token, same HTTPS preference and download limit as an install) on a spawned Tokio task while `spawn_progress_reporter` forwards `DownloadProgress` every 250 ms over an mpsc channel. On success it writes a fresh `appmanifest` through `write_appmanifest`, keeping the name Steam recorded and the Steam-owned fields of the old file (see [04](Architecture-04-Steam-Content-Install)). `download_aborted` (`src/steam_client/download.rs:8`) checks the abort signal (poison-safe). This path is independent of game launching.

**Update-loop guard (since v0.3.0).** When an update (not a verify) finds Steam's `StateUpdateRequired` flag set but the selections equal the installed depots (`depots::selections_match_installed`), there is nothing to download: Steam wants a different depot set. The task then fails with the typed `ErrorKind::SteamConfigMismatch` (`steam_config_mismatch`, exit code 87, `src/core/error.rs`) and leaves the appmanifest unchanged, instead of rewriting it and letting Steam flag it again on its next start.

---

## 4. Key Types & Functions

### Types (defined in `src/steam_client/types.rs`)

| Type | Location | Notes |
|------|----------|-------|
| `LaunchTarget` (enum `NativeLinux` / `WindowsProton` / `NativeMacos`) | `types.rs:6-31` | The platform tag that drives the native-vs-Proton branch. |
| `LaunchInfo` { app_id, id, description, executable, arguments, workingdir, target } | `types.rs:34-42` | One resolved launch entry. |
| `RawLaunchOption` { executable, arguments } | `types.rs:86-89` | Raw PICS `config/launch` pair (the `launch-options` command output). |
| `LaunchFlags` | `launch.rs:12` | The launch switches `play_game` and `spawn_game_process` take. |
| `OwnedGame`, `SharedApp`, `LibraryGame`, `ExtendedAppInfo`, `StoreAppInfo` | `types.rs`, `store_mapping.rs`, `src/core/models.rs` | Library/metadata DTOs. `LibraryGame` carries `update_available` and `steam_config_mismatch`. |
| `GameProcess` (`Child` / Windows `Elevated`) | `src/launch/game_process.rs` | What `play_game` waits on: `id()` and `wait()` over a normal child or a UAC-elevated process. |
| `AntiCheat` (`EasyAntiCheat` / `BattlEye`) | `src/compat/anticheat.rs` | Runtime app id, name, `PROTON_*_RUNTIME` variable and install markers per anti-cheat. |

`parse_launch_info_from_vdf` (`src/steam_client/pics.rs:111-199`) is the platform classifier. Since v0.4.0 it takes the host platform. Decision order (`pics.rs:136-155`):
1. VDF `config/oslist`: on a macOS host, contains `"macos"` → `NativeMacos`; else contains `"linux"` → `NativeLinux`, `"windows"` → `WindowsProton`, `"macos"` → `NativeMacos`, anything else → `WindowsProton`.
2. Else executable extension: `.exe`/`.bat` → `WindowsProton`, `.sh`/contains `"linux"` → `NativeLinux`.
3. Else the host's own target (`LaunchTarget::from(host)`).
Entries the host can't run are dropped (`pics.rs:157-165`): `NativeMacos` only on macOS, `NativeLinux` only on Linux, `WindowsProton` everywhere (on macOS through the in-Wine Steam runtime). Entries sorted to prefer key `"0"`.

### Functions (this page's two files)

| Function | File:line | Role |
|----------|-----------|------|
| `play_game` | `launch.rs:388` | Launch orchestrator, native/Proton decision, anti-cheat and Steam Linux Runtime installs, cloud, wait. |
| `select_launch_entry` / `find_launch_option` / `launch_targets` | `launch.rs:42 / 74 / 242` | Launch-entry selection and the `launch-targets` listing. |
| `ensure_anticheat_runtimes` | `anticheat.rs:10` | Installs missing Proton EAC/BattlEye runtimes before a Proton launch. |
| `needed_runtime` / `ensure_linux_runtime` | `linux_runtime.rs:22 / 65` | Which Steam Linux Runtime a launch will use; installs it when missing (v0.4.1). |
| `update_game` / `verify_game` / `start_manifest_download` | `launch.rs:724 / 733 / 742` | Depot download/verify engine. |
| `fetch_owned_games` / `fetch_family_shared_apps` | `library.rs:23 / 61` | Library discovery. |
| `get_product_info` | `library.rs:419` | PICS → `Vec<LaunchInfo>` plus the installed platform for the launcher. |
| `get_extended_app_info` / `fetch_store_apps` / `fetch_ufs_config` / `fetch_online_required` / `fetch_store_art` | `library.rs:193 / 352 / 260 / 276 / 306` | App/store metadata. |
| `check_for_updates` / `update_state` / `installed_depots_need_update` | `library.rs:118 / 581 / 591` | Update detection and `steam_config_mismatch`. |

---

## 5. Cross-Module Interactions

```
play_game (steam_client/launch.rs:388)
 ├─ get_product_info (steam_client/library.rs:419)
 │    └─ parse_launch_info_from_vdf (steam_client/pics.rs:111)  → Vec<LaunchInfo>
 ├─ [Proton] ensure_anticheat_runtimes (steam_client/anticheat.rs:10)  → install_game for a missing runtime
 ├─ [Linux]  ensure_linux_runtime (steam_client/linux_runtime.rs:65)  → install_tool_app for a missing SLR
 ├─ [native_windows] spawn_windows_native (steam_client/process.rs:581)  → Command::spawn  (NO pipeline, NO Proton)
 │                    └─ on ERROR_ELEVATION_REQUIRED: spawn_windows_elevated (process.rs:633) → UAC runas
 └─ [else]           spawn_game_process  (steam_client/process.rs:666)
        └─ LaunchPipeline::with_default_stages().run()   (src/launch/pipeline.rs)
             1. ResolveGameStage          (src/launch/stages/resolve_game.rs)
             2. ResolveProfileStage       (src/launch/stages/resolve_profile.rs)
             3. ResolveGameFixupsStage    (src/launch/stages/resolve_game_fixups.rs)  ← per-game fixups, anti-cheat runtime env
             4. ResolveComponentsStage    (src/launch/stages/resolve_components.rs)   ← picks Runner (+ umu)
             5. ResolveLinuxRuntimeStage  (src/launch/stages/linux_runtime.rs)        ← native game's SLR
             6. ResolveDllProvidersStage  (src/launch/stages/resolve_dll_providers.rs)
             7. PreparePrefixStage        (src/launch/stages/prepare_prefix.rs)       → runner.prepare_prefix
             8. BuildEnvironmentStage     (src/launch/stages/build_environment.rs)
             9. BuildCommandStage         (src/launch/stages/build_command.rs)        → runner.build_command → CommandSpec
            10. PrecacheShadersStage      (src/launch/stages/precache_shaders.rs)
            11. PreflightStage            (src/launch/stages/preflight.rs)
            12. ApplyLinuxRuntimeStage    (src/launch/stages/linux_runtime.rs)        → wraps CommandSpec in the SLR
            13. UserLaunchOptionsStage    (src/launch/stages/user_launch_options.rs)
            14. ApplyLaunchScriptStage    (src/launch/stages/apply_launch_script.rs)
            15. SpawnProcessStage         (src/launch/stages/spawn_process.rs)        → runner.launch → Child
            16. FinalizeStage             (src/launch/stages/finalize.rs)
```

| Module | Path | Relationship to launch.rs |
|--------|------|---------------------------|
| Launch pipeline | [`src/launch/pipeline.rs`](https://github.com/Drackrath/Aurelia/blob/main/src/launch/pipeline.rs) | `spawn_game_process` constructs a `PipelineContext` (`src/launch/context.rs`) and runs the default stages. Carries `proton_path`, `force_native_engine`, `steam_enabled`. Proton is *invoked here* only indirectly, via `runner.build_command()` (BuildCommandStage) and `runner.launch()` (SpawnProcessStage). |
| Runner selection | `src/launch/stages/resolve_components.rs:385-445` | **Second native/Proton decision.** Linux + `wants_luxtorpeda` (force `--native-engine` / pinned) → `LuxtorpedaRunner`. Else, if `wants_umu` (Linux), `umu-run` is resolved and `ctx.use_umu` set, then by `launch_info.target`: `NativeLinux` and (since v0.4.0) `NativeMacos` → `NativeRunner`, `WindowsProton → WineTkgRunner`. |
| Wine/Proton runner | `src/launch/runners/wine_tkg/mod.rs` (`env.rs`, `prefix.rs`, `steam_mode.rs`) | `build_env` (env: `STEAM_COMPAT_*`, `WINEPREFIX`, `WINEDLLOVERRIDES`, GPU PRIME, host-vs-fake-steam bridge), `build_command` (assembles the full argv), `prepare_prefix` (compatdata + master Steam), `launch` (spawn). |
| Runner command builder | `src/core/runner.rs:7-43` (`build_runner_command`) | **The single chokepoint that emits `proton run` vs bare `wine`.** `WineTkgRunner::build_command` calls it, then appends the game exe + args. |
| Proton manager | [`src/compat/proton.rs`](https://github.com/Drackrath/Aurelia/blob/main/src/compat/proton.rs) | **Download/list/remove runtimes only**: it does *not* build or run any launch command. `compat_tools_dir`, `list_installed`, `install_github_package`, `VALVE_PROTONS`. `launch.rs` references it only indirectly (the chosen `proton_version` name is later resolved by `crate::core::runner::resolve_runner`). |
| Steam host helpers | `src/core/steam_host.rs` | `ensure_steam_running`, `wait_for_steam_logged_on`, `is_steam_running`, `host_steam_client_path`, `setup_fake_steam_trap`. |
| Path and file helpers | `src/core/paths.rs`, `src/core/fsutil.rs` | `steam_wineprefix_for_game`, `game_save_prefix`, `resolve_path_ignore_case`; `ensure_steam_appid_logged`. |
| Anti-cheat | `src/compat/anticheat.rs` | `detect`, `installed_runtimes`, `runtime_env`. |
| Game process | `src/launch/game_process.rs` | `GameProcess`, `needs_elevation`, `elevated::spawn`. |
| Running registry | `src/compat/running.rs` | `record_launch` / `processes_for_app` / `clear` for `aurelia stop`. |
| Cloud sync | `src/library/cloud_sync/mod.rs` (`types.rs`, `paths.rs`, `transfer.rs`) | `CloudClient`, `CloudPathResolver`, `UfsSaveSpec`, `UfsRootOverride`, `UfsConfig`. |

---

## 6. Launch-Relevant Notes (umu integration)

`umu-launcher` replaces direct `proton run` invocation with a unified runtime launcher (`umu-run`, configured via `GAMEID`/`PROTONPATH`/`STORE`/`WINEPREFIX` env). Below is **every decision point where Proton/Wine vs native is chosen** and **every place the command + environment is assembled**, in call order.

### 6.1 Native-vs-Proton decision points (in order)

1. **`play_game` native gate**: `native_windows` at [launch.rs:458-459](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/launch.rs) and `chosen_proton_path` at [launch.rs:499-508](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/launch.rs). If `native_windows` is true the **entire pipeline (and thus umu) is bypassed** via `spawn_windows_native`. umu only matters for the `else` branch. `chosen_proton_path` (`proton_path` ?? global `proton_version`) is the Proton runtime that umu would receive as `PROTONPATH`.
2. **`play_game` spawn branch** ([launch.rs:623-648](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/launch.rs)): `native_windows ? spawn_windows_native : spawn_game_process`. The wineprefix-recording branch at [launch.rs:652-665](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/launch.rs) also assumes Proton semantics (per-game `compatdata`). umu uses the same compatdata layout, so this should remain valid.
3. **`ResolveComponentsStage`** (`src/launch/stages/resolve_components.rs:385-445`) is the canonical runner selection: `NativeRunner` / `WineTkgRunner` / `LuxtorpedaRunner`. umu is wired in here: when `wants_umu`, the stage keeps `WineTkgRunner` but resolves `umu-run` (`crate::compat::umu::ensure_installed`) and sets `ctx.use_umu`/`ctx.umu_run`, so the runner spawns the game through umu (see [17](Architecture-17-umu-Runner)).
4. **VDF platform classifier** (`src/steam_client/pics.rs:136-155`): produces the `LaunchTarget` (`NativeLinux`/`WindowsProton`/`NativeMacos`) that decisions 1–3 read. Not a Proton-invocation site, but the upstream source of truth.

### 6.2 Command + environment assembly points (where umu slots in)

| Concern | Location | What umu changes |
|---------|----------|------------------|
| **Runner binary → command** | `src/core/runner.rs:7-43` `build_runner_command` | The one place emitting `<proton> run` (lines 23-27) vs bare `wine` (28-30). Replace with `umu-run` construction. |
| **Full argv assembly** | `WineTkgRunner::build_command` (`src/launch/runners/wine_tkg/mod.rs`) | Calls `build_runner_command`, appends game exe + VDF args + user launch options → `CommandSpec`. umu wants `umu-run <exe> <args>`. |
| **Environment** | `WineTkgRunner::build_env` (`src/launch/runners/wine_tkg/env.rs`) | Sets `STEAM_COMPAT_APP_ID`, `STEAM_COMPAT_DATA_PATH`, `WINEPREFIX`, `STEAM_COMPAT_CLIENT_INSTALL_PATH` (host bridge vs fake trap), `WINEDLLOVERRIDES`, `WINEDLLPATH`/`WINEPATH`, GPU PRIME, MangoHud, `WINEDEBUG`. umu expects `GAMEID`, `PROTONPATH`, `STORE`, `WINEPREFIX`. Map them here. |
| **Prefix / compatdata creation** | `WineTkgRunner::prepare_prefix` (`src/launch/runners/wine_tkg/prefix.rs`) | Creates `steamapps/compatdata/<appid>` in the game's own library (umu/Proton both require it) and optionally the background Windows Steam runtime. |
| **Final spawn** | `WineTkgRunner::launch` (`src/launch/runners/wine_tkg/mod.rs`) + `SpawnProcessStage` | Spawns the `CommandSpec`. Unchanged conceptually for umu. |
| **Runtime resolution** | `src/core/runner.rs` `resolve_runner` / `src/compat/proton.rs` `compat_tools_dir`/`list_installed` | How the Proton runtime named by `chosen_proton_path` is located on disk: `steamapps/common` of the configured library and of every other Steam library (`runner_library_roots`, from the Steam roots and their `libraryfolders.vdf`), every Steam root's `compatibilitytools.d`, Lutris, then a fuzzy name match. umu would consume the resolved path as `PROTONPATH`. |

### 6.3 Bridged-Steam env interaction (must be preserved under umu)

The `--steam`/Family-Sharing bridge ([§3.7](#37---steam-bridged-launch-and-the-master-runtime)) is enforced via `steam_enabled` and realised in `build_env` (host `STEAM_COMPAT_CLIENT_INSTALL_PATH` + empty steam-DLL overrides vs fake trap + neutralised overrides). Since umu reuses `STEAM_COMPAT_CLIENT_INSTALL_PATH`, the bridged-vs-standalone branch should carry over unchanged, but the steam-DLL-override neutralisation and the in-prefix master Steam runtime (`prepare_prefix`) must be re-applied in whatever umu-based runner replaces `WineTkgRunner`.

> **Key takeaway:** `launch.rs` decides *whether* Proton is used (`native_windows` / `chosen_proton_path`) but never *how*. The actual Proton command is `build_runner_command` (`src/core/runner.rs:7`) wrapped by `WineTkgRunner::build_command`/`build_env`/`launch`. `src/compat/proton.rs` is download-only. umu integration touches `runner::build_runner_command` and the `WineTkgRunner` builders, plus the runner selection in `resolve_components.rs`, not `play_game`'s decision logic.
