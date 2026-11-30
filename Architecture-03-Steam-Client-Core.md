# 03. Steam Client Core (`steam_client`)

> The core Steam connection, authentication, and session layer of Aurelia.
> Everything that touches Steam (login, PICS appinfo, ownership tickets,
> downloads, cloud saves, friends, market, launching) flows through one
> `SteamClient` value built on the [`aurelia-steam-vent`](https://crates.io/crates/aurelia-steam-vent)
> crate (since v0.2.0; imported as `steam_vent`), Aurelia's fork of
> [`steam-vent`](https://crates.io/crates/steam-vent) with per-session logon IDs and `Send`
> login futures.

| | |
|---|---|
| Parent module | `src/steam_client/mod.rs` (~330 lines) |
| Core methods | `src/steam_client/client.rs` |
| Connection helpers | `src/steam_client/connection.rs` |
| Process control | `src/steam_client/process.rs` |
| The type | `SteamClient` at `src/steam_client/mod.rs:93` |

---

## 1. Purpose & role

`steam_client` is the **session layer**. It owns the single live `steam_vent::connection::Connection` to a Steam Connection-Manager (CM) server and exposes a high-level `SteamClient` API that every other subsystem calls. There is no HTTPS storefront/Web-API dependency for the core data paths: store metadata, ownership, depots, achievements, cloud saves and friends are all fetched over the CM connection using `steam-vent` protobuf service methods and jobs.

The module root `src/steam_client/mod.rs` holds:
- the shared imports that every submodule pulls in with `use super::*`,
- the `SteamClient` struct (`src/steam_client/mod.rs:93`) and the `mod` declarations for all submodules (`src/steam_client/mod.rs:69` and `:107`),
- a few free helpers (`sanitize_install_dir`, `choose_install_dir`, `update_libraryfolders_for`) and the `require_connection`, `require_connection_owned`, `pics_buffer` and `find_mangohud_lib` methods.

Since v0.3.0 the rest of the former single-file module root lives in topical submodules whose items the root re-exports or globs back in:
- `types.rs`: public DTOs (`LaunchInfo`, `LaunchTarget`, `DepotInfo`, `InstallPreview`, `GameAchievement`, `AccountData`, `SharedApp`, …),
- `store_mapping.rs`: `StoreAppInfo`, `StoreAppAssets` and the `StoreBrowse` item mapping, and
  since v0.4.0 `StoreArt` / `StoreStatus` (`store_mapping.rs:498`, `:510`): the store item's raw
  status fields (`success`, `visible`, `unlisted`, `appid`, `name`, …), with
  `availability_label()` giving `Removed` (EResult 15, app id 0 and no name) or `Delisted`
  (not visible), shown as the app type in `list`,
- `connection.rs`: `LoginState`, logon IDs, `access_with_retry`, `map_confirmation`, the CM timeouts,
- `pics.rs`: PICS/VDF parsing and the PICS request helpers,
- `download.rs`: the shared depot loop and progress events,
- `dlc.rs`, `achievements.rs`, `ufs.rs`, `registry.rs`: DLC enable/disable text edits, achievement-schema parsing, Cloud (UFS) config parsing, Windows registry lookups.

Appmanifest (`.acf`) parsing and branch rewriting moved to `src/core/acf.rs`, `unix_to_ymd` to `src/core/time.rs` and `kill_process_tree` to `src/compat/proc_admin.rs`.

The `impl SteamClient` block is **split across submodules** (each does `use super::*;`), so the type's API surface is the union of methods defined in `client.rs`, `process.rs`, `launch.rs`, `anticheat.rs`, `install.rs`, `content.rs`, `depots.rs`, `depot_files.rs`, `language.rs`, `library.rs`, `manage.rs`, `manifests.rs`, `workshop.rs`, `chat.rs`, `friends.rs`, `market.rs` (plus the store/collections/profile modules listed in §5).

### The `SteamClient` struct

```rust
pub struct SteamClient {
    connection: Option<Connection>,          // live steam-vent CM connection
    state: LoginState,                        // Connected / Awaiting* / Complete / Offline
    connected_at: Option<Instant>,
    active_cm: Option<SocketAddr>,
    server_list: Option<ServerList>,          // discovered/bootstrapped CM list
    pending_confirmations: Vec<ConfirmationPrompt>,  // Steam Guard prompts to surface
    confirmation_hook: Option<ConfirmationHook>,     // told the allowed Guard methods (v0.4.0)
    restore_error: Option<Arc<anyhow::Error>>,       // why the last restore failed
}
```
`SteamClient` is `#[derive(Clone)]`. Cloning is cheap because `steam_vent::Connection` is `Arc`-backed and multiplexes jobs. The daemon relies on this to hand each request a clone-backed client over **one** shared session (see §6).

`LoginState` (`src/steam_client/connection.rs:131`) is an internal state machine: `Connected → AwaitingCredentialSession → AwaitingGuardConfirmation → AwaitingPollResult → AwaitingAccessTokenLogon → Complete`, plus `Offline`.

---

## 2. Connection & authentication

All connection/auth logic lives in `src/steam_client/client.rs`, with the logon-ID, retry and timeout helpers in `src/steam_client/connection.rs`.

### CM discovery & server list

`resolve_server_list()` (`client.rs:314`) memoizes a `ServerList`:
1. `ServerList::discover()` (steam-vent's CM directory),
2. on failure, falls back to bootstrap endpoints via `crate::web::cm_list::get_cm_endpoints()` and `ServerList::new(...)`.

`connect()` (`client.rs:295`) resolves the list, picks an active CM, sets `connected_at`/`state`, and, if the network is unavailable, attempts **offline mode** (`try_enter_offline_mode()`, `client.rs:348`) which succeeds only when a `library_cache_path()` exists, flipping `state = Offline` with no connection.

### Robustness: `access_with_retry`

The refresh-token logon (`Connection::login_with_refresh_token_and_logon_id` since v0.2.0, `Connection::access` before) has **no timeout**: a stalled CM hangs the whole command. `access_with_retry()` (`src/steam_client/connection.rs:63`) parses the stored token into a `RefreshToken` and wraps the logon with a `CM_CONNECT_TIMEOUT` (10 s) per attempt and `CM_CONNECT_ATTEMPTS` (3) round-robin failovers. Since v0.4.0 it also subscribes to the
licence list Steam pushes right after logon (`licence_list::subscribe` on the
unauthenticated connection, so the first push isn't missed) and hands the stream to
`licence_list::watch` once the logon succeeds (`connection.rs:84`, `:93`); DLC ownership is
read from it (see [04](Architecture-04-Steam-Content-Install)).

### Logon IDs

Steam ends an earlier session of the same account when a new one logs on with the same logon ID (`obfuscated_private_ip`) from the same public IP (`LogonSessionReplaced`, EResult 34). Upstream steam-vent always sends 0. Since v0.2.0 every logon sends `logon_id()` (`src/steam_client/connection.rs:43`): the daemon calls `use_stable_logon_id(key)` at startup with its config folder and socket path (an FNV-1a hash, never 0), and every other process draws a random non-zero ID once. Both the refresh-token logon and password login send it.

### Login flows

| Flow | Method | steam-vent entry | Notes |
|---|---|---|---|
| Stored refresh token | `restore_session()` `client.rs:358` | `access_with_retry` → `Connection::login_with_refresh_token_and_logon_id` | Reads persisted `account_name`+`refresh_token` from `load_session()`. This is the daemon's normal path. |
| Password + Steam Guard | `login()` `client.rs:405` | `Connection::login_with_logon_id(..., &ClientInfo::default(), logon_id())` | The password arrives as a `crate::core::secret::Secret` (see below). Three sub-paths: (a) `guard_code` provided up front (piped into `UserProvidedAuthConfirmationHandler` via an in-memory `duplex`), (b) `interactive_pin: Option<CodeReader>` (`login --code`/`--pin`): the caller passes a future that reads one line, and `feed_code_while` (`client.rs:36`) runs the login and feeds that line into the handler through a `duplex` pipe in the same task, so steam-vent never reads the process stdin itself, (c) default `DeviceConfirmationHandler` (mobile-app approve). Guard data persisted via `FileGuardDataStore::user_cache()`. |
| Mobile confirm fallback | every `login()` path | `(handler, DeviceConfirmationHandler)` (0.7 tuple combinator) | If the account only allows mobile approval, the handler chain falls through to it. |
| QR code | `login_qr()` `client.rs:531` | `Authentication.BeginAuthSessionViaQR` / `PollAuthSessionStatus` over `Connection::anonymous` | Calls `on_event` with `QrEvent::Challenge(url)` to render the QR (initially + on Steam's rotation) and once with `QrEvent::Scanned`, polls until the caller's `timeout` (600 s default in `cmd_login_qr`), then exchanges the issued refresh token via `access_with_retry`. |

`CodeReader` (`client.rs:32`, re-exported from `steam_client`) is a boxed future resolving to `io::Result<Option<String>>` (`None` at EOF). `cmd_login` passes `crate::app::output::read_line_opt()`, so a code typed into a forwarded client's terminal reaches the login through the daemon's client stdin, and a standalone run uses the shared real-stdin reader (see [15, output.rs](Architecture-15-Utils-and-Misc#outputrs-outputinput-routing)). In interactive (non-`--json`) mode `cmd_login` stops with `no Steam username given` before the password prompt when the username is empty (for example a closed stdin at the username prompt), so no login is attempted with an empty account name.

When `login()` hits `ConnectionError::UnsupportedConfirmationAction(methods)`, the methods are mapped via `map_confirmation()` (`src/steam_client/connection.rs:141`) into `pending_confirmations` (`SteamGuardReq::EmailCode`/`DeviceCode`/`DeviceConfirmation`) and surfaced to the caller. `pending_confirmations()` (`client.rs:279`) exposes them. A successful login or restore clears the list.

### Session persistence

A successful login builds a `SessionState { account_name, persona_name, steam_id, refresh_token, client_instance_id, web_token }` (`src/core/models.rs`) via `session_from_connection()` (`client.rs:691`, pulling `connection.refresh_token().token()`) and writes it through `crate::core::config::save_session()`. Since v0.2.0 `restore_session()` only writes when the token, account name or SteamID changed, and keeps the stored persona, `client_instance_id` and web token. A rewrite would make the daemon log on again.

`refresh_token` and `web_token` are `Secret` values (`src/core/secret.rs`), and so is the login password. `Secret` wraps a `String`, prints as `Secret(<redacted>)` in `Debug` output, zeroizes its buffer on drop, and serializes as a plain string so `session.json` keeps its format. Code reads the raw value only through `expose()` when sending it to Steam.

`logout()` (`client.rs:176`) drops the connection and calls `delete_session()`. The `logout` command (`cmd_logout`, `src/app/commands/auth.rs`) does not use it: it loads the stored session, revokes the refresh token at Steam with `revoke_refresh_token()` (`client.rs:148`, `Authentication.RevokeToken` with `k_EAuthTokenRevokePermanent`, over the live connection or an anonymous one), bounded by `REVOKE_TIMEOUT` (20 s), then always deletes `session.json`. A failed or timed-out revocation is only a warning (`--json` reports `token: "not_revoked"` plus `token_error`), so logout always succeeds. The daemon drops a dead connection in memory through its own `invalidate()` (`src/app/daemon/mod.rs:419`), leaving the persisted token alone.

### Liveness

`probe_alive()` (`client.rs:122`) does a cheap `CFamilyGroups_GetFamilyGroupForUser` round-trip bounded by `PROBE_TIMEOUT` (20 s). This exists because steam-vent keeps a `Connection` *looking* alive after its socket dies (its heartbeat task only logs failures). The daemon probes proactively (see §6).

---

## 3. The `SteamClient` type: public API surface

Grouped by capability. Methods are split across submodules but all hang off the one `SteamClient`.

### Lifecycle & connection (`client.rs`)
| Method | Purpose |
|---|---|
| `new()` `client.rs:58` | Empty, unconnected client. |
| `from_shared(Connection)` `client.rs:76` | **Reuse an already-authenticated connection**: no CM connect, no logon. The daemon's hot path. |
| `connect()` / `resolve_server_list()` | Establish/cache CM server list. |
| `is_authenticated()` / `is_offline()` / `connection()` / `steam_id()` | State accessors. |
| `set_restore_error()` / `restore_error()` | Diagnostics. The daemon records why a restore failed so commands can report it typed. |
| `probe_alive()` | Liveness check. |
| `logout()` / `revoke_refresh_token()` | Tear down (see *Session persistence*). |

### Auth (`client.rs`)
`login()`, `login_qr()`, `restore_session()`, `pending_confirmations()`, `is_closed_connection_text()` (`client.rs:287`, detects a dropped CM connection in an error message so a caller can restore and retry once).

### Account & ownership (`client.rs`)
| Method | Purpose |
|---|---|
| `get_account_data()` `client.rs:202` | `AccountData` (steam id, country, account name). |
| `get_app_ticket(appid)` `client.rs:183` | **App-ownership ticket** via `CMsgClientGetAppOwnershipTicket` job. Launch/ownership relevant (see §7). |
| `cloud_client()` `client.rs:135` | Builds a `crate::library::cloud_sync::CloudClient` over the connection. |

### Apps, metadata & library (`content.rs`, `depots.rs`, `depot_files.rs`, `language.rs`, `library.rs`, `manifests.rs`, `manage.rs`)
PICS product info, `StoreBrowse.GetItems` store metadata (`StoreAppInfo`/`StoreAppAssets`), owned/shared/family games, achievements, depot/manifest resolution, depot file listing and single-file download, install-size estimates and install languages, DLC management. Documented in the **content / library / manifests / manage** wiki pages.

### Install / download / verify (`install.rs`, `launch.rs`)
`update_game()`, verify, and the download driver: see the **install** and **launch** wiki pages.

### Launch & process (`launch.rs`, `process.rs`)
`play_game()`, `ensure_anticheat_runtimes()` (`anticheat.rs`), ad-hoc spawn helpers, plus the host-Steam control and process-kill helpers covered in §4 and §7.

### Social & market (`friends.rs`, `chat.rs`, `market.rs`)
Friends roster/watcher, chat, market price/search/inventory (separate wiki pages).

---

## 4. `process.rs`: Steam process & game-process lifecycle

`src/steam_client/process.rs` manages **OS-level processes**, both the host desktop Steam client and the games Aurelia launches. It does *not* manage the steam-vent network session (that's `client.rs`).

### Host desktop Steam control (Windows, Linux, macOS)
| Method | Purpose |
|---|---|
| `steam_is_running()` `process.rs:19`, `:85` | Windows: reads `HKCU\Software\Valve\Steam\ActiveProcess\pid` (falling back to `SteamPID`) and checks that the PID is a live `steam.exe`. Linux and macOS: `crate::core::steam_host::is_steam_running()` (Linux: `steam.pid`, then a `/proc` scan that ignores zombies; macOS: a `sysinfo` process scan for a `steam_osx` owned by this user, since `SteamPID` in `registry.vdf` lags startup). |
| `shutdown_steam()` `process.rs:93`, `:128` | Windows: `steam.exe -shutdown`, waits ≤30 s. Linux: returns at once if Steam isn't running (a `-shutdown` would otherwise start it), else runs the Steam launcher with `-shutdown` (`start_steam_detached`) and polls `steam_is_running` with `wait_until` for up to 30 s, failing if it is still up. macOS: `open -g steam://exit` (`open_in_background`, `:165`), with the same wait. Editing `.acf` appmanifests is only reliable while Steam is stopped (Steam flushes app state on exit). |
| `start_steam()` `process.rs:117`, `:152` | `-silent` (tray, no foreground window): `steam.exe` on Windows, `start_steam_detached(&["-silent"])` on Linux (`steam_launcher` picks `flatpak run com.valvesoftware.Steam` for a Flatpak root, else `steam` on `PATH`, else a native root's `steam.sh`, else an installed Flatpak; Flatpak/Snap roots never run their `steam.sh`; see [15](Architecture-15-Utils-and-Misc#steam_compat--steam-client-helpers)); on macOS (`:158`) `open -g -b com.valvesoftware.steam --args -silent`. |
| `steam_is_logged_on()` / `ensure_host_steam_ready()` `process.rs:44`, `:51`, `:60` | Windows: `ActiveProcess\ActiveUser` is non-zero; macOS (`:51`): `crate::core::steam_host::steam_is_logged_on`, the last `[Logged On`/`[Logged Off` line of `logs/connection_log.txt`. `ensure_host_steam_ready` (Windows and macOS) is the `--steam` pre-launch step that starts Steam if needed and waits (30 s from `play_game`) for it to sign in. Linux uses `crate::core::steam_host::wait_for_steam_logged_on` instead. |
| `write_headless_steam_cfg()` `process.rs:535` | Writes a minimal-UI `steam.cfg`, atomically (`crate::core::atomic::write_atomic`, since v0.3.1). |

Rationale: the running Steam client caches each game's appmanifest at startup, so on-disk changes (e.g. enabling a DLC, moving a game) aren't seen until Steam re-reads them, hence shutdown/start around manifest edits.

The CLI wraps these in `steam_guard_stop` / `steam_guard_stop_optional` / `steam_guard_restart` (`src/app/commands/common.rs`). `with_steam_stopped(managed, json, op)` runs the guarded operation and always restarts Steam afterwards, through `settle_with_restart`: if the operation failed its error is returned (a restart failure is only logged), otherwise a restart failure is returned. `move`, `relink`/`import` and `enable`/`disable --restart-steam` use it, and a DLC install calls `settle_with_restart` directly, so a failed operation no longer leaves Steam stopped. A DLC install stops Steam only after its `InstallGuard` is registered, so the earlier `?` returns can't leave Steam stopped either.

### Wine-prefix / Proton bridging helpers (Linux, macOS)
These scan `/proc` (`scan_proc_pids()` `process.rs:268`, `sweep_proc_pids()` `:301`) to find and control Steam/Proton processes by environment. On macOS (since v0.4.0) the same helpers walk `crate::compat::proc_admin::macos_process_list()` (`sysinfo`: command line, environment and working directory per process) instead, matching a prefix by environment or working directory:
| Method | Purpose |
|---|---|
| `is_steam_running_in_prefix()` `process.rs:432` | Detects `steam.exe` running inside a given `WINEPREFIX`. |
| `kill_steam_in_prefix()` `process.rs:345` | Kills `steam.exe`/`steamwebhelper.exe` in a prefix. |
| `kill_wine_processes_in_prefix()` `process.rs:320` | Kills all wine procs in a per-game prefix (never the shared master prefix). |
| `kill_processes_for_app(app_id, force)` `process.rs:236` | Kills every process carrying `STEAM_COMPAT_APP_ID=<app_id>`. This catches Proton-reparented game/`steam.exe`/`wineserver` processes the spawned runner tree misses. |

### Stopping a launched game
`stop_game(app_id, force)` (`process.rs:194`) loads the launch record (`crate::compat::running::load`), reconciles it (a stale record is cleared and the call fails; a recorded PID now owned by another process is never signalled), sweeps the per-game prefix and `STEAM_COMPAT_APP_ID` processes, kills the recorded PID tree (`kill_process_tree`, `src/compat/proc_admin.rs:70`: `taskkill /T` on Windows, SIGTERM→SIGKILL on Unix), and clears the record.

### Game spawn helpers
- `spawn_game_process()` (`process.rs:666`): the **canonical** path, which builds a `PipelineContext` (`src/launch/context.rs`) and runs `crate::launch::pipeline::LaunchPipeline::with_default_stages()`. This is where `proton_path` and the `LaunchFlags` fields (`force_native_engine`, `force_umu`, the launch-script override, shader options and **`steam_enabled`**) are threaded into the launch pipeline.
- `spawn_windows_native()` (`process.rs:581`): runs a Windows `.exe` directly on a Windows host (no Proton) and returns a `crate::launch::game_process::GameProcess`. `resolve_exec_plan()` (`:551`) supplies the exe, args and working dir through `LaunchInfo::command` (`src/steam_client/types.rs:58`, v0.4.0), Steam's rule: every path is relative to the install dir, even with a leading `/` or `\`, and the game starts in its `workingdir`, else in the install dir (no longer the executable's folder). A missing working dir is created first, as Steam does (`process.rs:596`; on the pipeline path the Preflight stage does it).
  - **Elevation retry (Windows):** if `Command::spawn` fails with `ERROR_ELEVATION_REQUIRED` (740, `game_process::needs_elevation`), the game's manifest demands administrator rights (kernel anti-cheat titles). `spawn_windows_elevated()` (`:633`) then retries like Steam does, through `game_process::elevated::spawn`: `ShellExecuteExW` with the `runas` verb shows the UAC prompt (on a blocking thread) and returns an `ElevatedProcess` that owns the process handle (`wait` via `WaitForSingleObject` + `GetExitCodeProcess`). A declined prompt becomes a `PermissionDenied` error. The elevated process does not inherit the environment Aurelia set, so `SteamAppId` and per-game env vars are lost (a warning says so) and the game relies on `steam_appid.txt`. Arguments are quoted with `windows_command_line` (MSVC CRT rules).
- `internal_legacy_launch_adhoc()` (`process.rs:722`): legacy direct-spawn path. It **deliberately rejects `WindowsProton` and `NativeMacos` targets** (`process.rs:784`) to force all Proton and macOS launches through the pipeline.
- `find_mangohud_lib()` (`src/steam_client/mod.rs:297`): locates `libMangoHud.so`.

Both direct spawn paths call `crate::core::fsutil::ensure_steam_appid_logged` in the working directory: it creates `steam_appid.txt` only if the file does not exist yet (`create_new`), keeps a game-shipped one, and removes a partly written file if the write fails.

---

## 5. Module layout of `steam_client/`

Declared in `src/steam_client/mod.rs` (`:69` for the helper modules, `:107` onwards for the `impl SteamClient` modules). Each of the latter extends `impl SteamClient` (or, for `friends`/`market`/`chat`/`collections`, also exports free items re-exported from `src/steam_client/mod.rs`). Unit tests sit in `src/steam_client/tests/` and in `<module>/tests/` folders next to the module file.

| Submodule | Responsibility | Wiki page |
|---|---|---|
| `client.rs` | **Lifecycle, connection, auth, account** | this page (§2–§3) |
| `process.rs` | **Steam/game process lifecycle, prefix bridging** | this page (§4) |
| `connection.rs` | `LoginState`, logon IDs, `access_with_retry`, CM timeouts, `map_confirmation` | this page (§2) |
| `types.rs`, `store_mapping.rs` | Public DTOs; `StoreBrowse` item → `StoreAppInfo` mapping | this page (§1) |
| `pics.rs` | PICS request helpers, binary/text VDF parsing, launch-entry classifier (`parse_launch_info_from_vdf`) | [04](Architecture-04-Steam-Content-Install), [05](Architecture-05-Steam-Library-Launch) |
| `registry.rs` | Windows registry reads (`read_steam_registry`, `steam_exe_path`) | this page (§4) |
| `ufs.rs`, `achievements.rs`, `dlc.rs` | Cloud (UFS) config, achievement schema and DLC list parsing | [04](Architecture-04-Steam-Content-Install), [05](Architecture-05-Steam-Library-Launch) |
| `content.rs` | Content servers, CDN pools and auth tokens, launch options, achievements | content page |
| `depots.rs` | Depot resolution (platform, language, DLC, shared depots), depot list, install-size estimate and preview, depot keys | content page |
| `depot_files.rs` | Depot manifest file listing and single-file download (`depots files` / `depots download`) | content page |
| `download.rs` | Shared per-depot download loop and progress events | install page |
| `install.rs` | Install/download driver | install page |
| `language.rs` | Install languages and `set-language` depot swapping | install page |
| `library.rs` | Owned/family library, roots | library page |
| `launch.rs` | `play_game` orchestration, launch-entry selection, update/verify driver | launch page |
| `anticheat.rs` | `ensure_anticheat_runtimes`: installs a missing Proton EAC/BattlEye runtime before a Proton launch | launch page |
| `linux_runtime.rs` | `needed_runtime` / `ensure_linux_runtime`: installs a missing Steam Linux Runtime before a launch (v0.4.1) | [05](Architecture-05-Steam-Library-Launch), [11](Architecture-11-Proton-Runners) |
| `platform_switch.rs` | Reuses an installed build's files when a game switches platform (v0.4.0) | [04](Architecture-04-Steam-Content-Install) |
| `licence_list.rs` | DLC ownership from the Steam licence list (package `appitems`), the ticket fallback (v0.4.0) | [04](Architecture-04-Steam-Content-Install) |
| `manifests.rs` | Appmanifest paths, `appmanifest_<appid>.acf` writing, DLC state | manifests page |
| `manage.rs` | DLC, branches, move/relocate | manage page |
| `workshop.rs`, `workshop_manifest.rs` | Workshop items | workshop page |
| `friends.rs` | Friends roster + watcher (`resolve_steam_id`, `Friend`, `Roster`, …) | friends page |
| `chat.rs` | Chat messaging | chat page |
| `market.rs` | Community Market (`market_price`, `InventoryItem`, `WalletBalance`, …) | market page |
| `collections.rs`, `cloudconfig.rs` | Library collections over `CloudConfigStore` | library page |
| `storequery.rs`, `tags.rs`, `tags_table.rs`, `genres_table.rs`, `categories.rs`, `events.rs`, `players.rs`, `wishlist.rs`, `ident.rs`, `profile.rs` | Store queries, tags/genres/categories, events, player counts, wishlists, identifiers, profiles | overview (module table) |

The parent `src/steam_client/mod.rs` itself is shared infrastructure: the imports, the struct, the re-exports and a few helper functions used by all submodules.

---

## 6. Cross-module interactions

| Consumer | What it uses | Path |
|---|---|---|
| **Daemon** (shared session) | `SteamClient::new()` → `restore_session()` in `ensure_session()`, then hands each request a `from_shared(connection)` clone | `src/app/daemon/mod.rs:273`, `:485` (`shared_restored_client`) |
| Daemon logon ID | `use_stable_logon_id(key)` at startup | `src/app/daemon/server.rs:166` |
| Daemon liveness loop | `probe_alive()` in `probe_once()`, `invalidate()`/`ensure_session()` | `src/app/daemon/mod.rs:441`, `:465`, `:419` |
| Daemon friends watcher | `run_friends_watcher()` (friends.rs) over the shared connection, from `spawn_watcher()` | `src/app/daemon/mod.rs:340` |
| **CLI** (`src/app/commands/`) | `restore_session()` (`restored_client`), `login()`/`login_qr()`, `revoke_refresh_token()`, `cloud_client()` | `src/app/commands/common.rs:62`, `src/app/commands/auth.rs`, `src/app/commands/cloud.rs` |
| Config | `load_session`/`save_session`/`delete_session`, `library_cache_path` | `src/core/config.rs` (imported at the top of `src/steam_client/mod.rs`) |
| Cloud sync | `cloud_client()` → `crate::library::cloud_sync::{CloudClient, CloudPathResolver, UfsSaveSpec, UfsConfig}` | `src/library/cloud_sync/mod.rs` (`types.rs`, `paths.rs`, `transfer.rs`) |
| Launch pipeline | `spawn_game_process()` builds `PipelineContext`, runs stages | `src/launch/context.rs`, `src/launch/pipeline.rs`, `src/launch/stages/*` |
| Game process handle | `GameProcess` (child or elevated process), `needs_elevation`, `elevated::spawn` | `src/launch/game_process.rs` |
| Anti-cheat runtimes | `crate::compat::anticheat::{detect, installed_runtimes}` | `src/compat/anticheat.rs` |
| Running-game registry | `crate::compat::running::{record_launch, load, reconcile, clear}` | `src/compat/running.rs` |
| Process-tree kill | `crate::compat::proc_admin::kill_process_tree` (from `stop_game`) | `src/compat/proc_admin.rs` |
| Relocate / library | `crate::library::relocate::*`, `crate::library::all_library_roots` | `src/library/relocate.rs`, `src/library/mod.rs` |
| Proton runners | `steam_enabled` flag consumed in the `wine_tkg` runner (`resolve_steam_mode_for`) | `src/launch/runners/wine_tkg/steam_mode.rs`, `src/launch/runners/wine_tkg/env.rs` |

**Daemon connection-reuse pattern (important):** the daemon holds exactly one authenticated `Connection`. `ensure_session()` restores it once, and every command gets a `from_shared()` clone over the same socket. This avoids per-invocation re-logon, which would trip Steam's rate limits. The liveness loop double-checks with `probe_alive()` before paying for a reconnect (because steam-vent hides dead sockets).

---

## 7. Launch-relevant notes (for the `umu-launcher` integration plan)

This section feeds the umu integration plan. `launch.rs` is documented separately, but here is how it hooks into this client.

### The `--steam` bridged-launch mode (`steam_enabled`)
A boolean flag (`steam_enabled`) flows: CLI/play → `play_game()` (`launch.rs:388`, in `LaunchFlags`) → `spawn_game_process()` (`process.rs:666`) → `PipelineContext.steam_enabled` → launch stages and runners.

- **Forced on for borrowed or unconfirmed licences:** `play_game()` sets `steam_enabled = steam_enabled || forced_steam_reason(app).is_some()`. `forced_steam_reason` (`src/steam_client/launch.rs:377`) returns `family-shared` for a **Family-Shared** game, which can only be authorized by a *running host Steam client*, and `licence-unconfirmed` for a game that isn't owned and whose family status is unknown. `cmd_launch_targets` uses the same rule. When the user asked for no Steam, `cmd_play` logs a warning and adds `steam_forced: <reason>` to its `--json` result.
- **Linux:** when enabled, `crate::core::steam_host::ensure_steam_running()` is invoked (`launch.rs:431`) so the host client is up for Steamworks/Family-Sharing init, then `wait_for_steam_logged_on` waits up to 30 s for `logs/connection_log.txt` to report a logon (the launch proceeds with a warning on timeout). `ensure_steam_running` starts Steam via `start_steam_detached(&["-silent"])`, which runs it in its own session and reaps the child on a background thread so a long-lived daemon collects no zombies.
- **Windows and macOS:** when enabled, `SteamClient::ensure_host_steam_ready(30 s)` (`launch.rs:427`) does the same with the checks from §4 (registry on Windows, the connection log on macOS).
- **DLL overrides differ by mode** (`build_dll_overrides`, `src/core/dll_overrides.rs:125`):
  - *standalone* (`steam_enabled = false`): Aurelia **neutralizes** Steam DLLs (`steamclient=n`, `steam_api=n`, `lsteamclient=`, …) so the game runs with no client.
  - *bridged* (`steam_enabled = true`): those overrides are left at Proton defaults so **`lsteamclient` loads builtin and bridges to the running host client**.
- **Runner wiring** (`expose_steam_client`, `src/launch/runners/wine_tkg/env.rs:405`): when `steam_enabled`, the runner sets `STEAM_COMPAT_CLIENT_INSTALL_PATH` to the real host Steam install (`crate::core::steam_host::host_steam_client_path()`: the Steam root with the newest sign-in, and only if a real client is installed there, on `PATH` or as a Flatpak), falling back to a "fake steam trap" (`setup_fake_steam_trap`) when no host install exists.

> **umu note:** `umu-launcher` itself sets `STEAM_COMPAT_CLIENT_INSTALL_PATH` (to its own ulwgl/umu fake-steam path) and `STEAM_COMPAT_APP_ID`/`PROTONPATH`/`GAMEID`. Any umu runner must reconcile with Aurelia's existing `steam_enabled` logic: in bridged mode it must point at the **real host Steam** (or the umu integration breaks Family-Sharing). In standalone mode umu's own fake-steam path is appropriate. The DLL-override split in `build_dll_overrides` (`src/core/dll_overrides.rs:125`) and the `STEAM_COMPAT_APP_ID` process-tracking contract (used by `kill_processes_for_app`, `process.rs:236`) must be preserved.

### App-ownership tickets
`get_app_ticket(appid)` (`client.rs:183`) requests a `CMsgClientGetAppOwnershipTicket` over the CM connection and returns the raw ticket bytes (errors on an empty ticket). This is the protocol-native ownership proof. It is currently exposed on `SteamClient` and is the natural source if an umu/standalone launch needs to provide an ownership ticket without a running host client.

### How `launch.rs` hooks into this client
- `play_game()` (`launch.rs:388`): resolves launch options via `get_product_info()` (PICS), picks a `LaunchInfo` with `select_launch_entry` (prefers an entry whose executable exists on disk, with `LaunchTarget::WindowsProton` vs `NativeLinux` vs `NativeMacos` chosen from oslist/exe extension in `parse_launch_info_from_vdf`, `src/steam_client/pics.rs:111`, which since v0.4.0 takes the host platform), installs missing anti-cheat runtimes for a Proton launch (`ensure_anticheat_runtimes`) and a missing Steam Linux Runtime (`ensure_linux_runtime`, v0.4.1), runs **cloud sync-down**, spawns via `spawn_windows_native` or `spawn_game_process`, records the launch in `crate::compat::running`, `wait()`s, then **cloud sync-up**.
- All Proton launches are funneled through `spawn_game_process` → `LaunchPipeline`. The legacy ad-hoc path explicitly bails on Proton and native macOS targets (`process.rs:784`).

**Key types for launch:** `LaunchInfo` (`src/steam_client/types.rs:34`), `LaunchTarget` (`:6`, `NativeLinux` / `WindowsProton` / `NativeMacos`, the last since v0.4.0; `platform()` maps it to a `DepotPlatform`), `GameCommand` (`:46`, program, args and working dir from `LaunchInfo::command`), `RawLaunchOption`, `LaunchOptionInfo`, `ExtendedAppInfo`, `LaunchFlags` (`src/steam_client/launch.rs`), `GameProcess` (`src/launch/game_process.rs`).
