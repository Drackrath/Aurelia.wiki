# Config, Data Models & Persisted Store

This page documents Aurelia's configuration layer and in-memory data model, and
how the rest of the launcher reads and writes them. It is the reference for
anyone touching launch behaviour, including the planned **umu-launcher**
integration, for which the "Launch-relevant notes" section at the end calls out
exactly where new config fields and a new runner would live.

The three files covered here are:

| File | Role |
| --- | --- |
| `src/config.rs` | On-disk configuration + all persistence helpers (load/save of config, session, library cache, info cache, per-game user configs). Owns config-dir resolution and `LauncherConfig`. |
| `src/models.rs` | The shared data model: structs/enums for games, apps, depots, manifests, library entries, downloads, Steam Guard, plus the per-game `UserAppConfig` used on the launch path. |
| `src/store.rs` (now `src/web/store.rs`) | **Not** a key/value store. It is the Steam *storefront* HTTP lookup module. Since v0.1.38 it only fetches system requirements for `aurelia info --extended` (plus `strip_html`). SteamSpy tags were retired in v0.1.37-2. The actual persisted state lives in `config.rs`. |

> Naming caveat: despite the name, `store.rs` does not manage persisted state.
> All persistence (session, caches, configs) is in `config.rs`. This is the
> single most common point of confusion in this layer.

---

## 1. Purpose & role of each file

### `src/config.rs`
Defines the top-level [`LauncherConfig`](#2-config-schema-launcherconfig) and the
per-game `GameConfig`, resolves the config directory, and provides every
load/save helper used across the codebase. Three private helpers centralize disk
I/O: `write_json_pretty` (`config.rs:12`), its owner-only twin `write_json_private`
(`config.rs:18`, used for `session.json`) and `read_json` (`config.rs:26`). Both writers
go through `core::atomic` (see [Serialization notes](#serialization-notes)).

It persists five distinct things, each to its own file under the config dir:

| Data | File | Loader / Saver |
| --- | --- | --- |
| `LauncherConfig` | `config.json` | `load_launcher_config` / `save_launcher_config` (`config.rs:247`, `:259`) |
| `SessionState` | `session.json` (chmod `0600` on unix) | `load_session` / `save_session` / `delete_session` (`config.rs:214`, `:222`, `:239`) |
| `LibraryCache { steam_id, games: Vec<OwnedGame> }` | `library_cache.json` | `save_library_cache(games, steam_id)`; `read_library_cache` (also reads the old bare-array format as owner unknown); `load_library_cache` (games of any owner, for display); `load_library_cache_for(steam_id)` (only that account's games, used when the owned-games fetch fails) |
| `CachedAppInfo` | `info_cache/<appid>.<lang>.json` | `load_info_cache` / `save_info_cache` (`config.rs:333`, `:349`) |
| `UserConfigStore` (per-game) | `user_apps.json` | `load_user_configs` / `save_user_configs` (`config.rs:363`, `:371`) |

### `src/models.rs`
Pure data definitions (no I/O). Holds the launch-critical `UserAppConfig`
(`models.rs:113`) and its sub-configs (`SteamLaunchConfig`, `GraphicsLayerConfig`,
policy enums), the library/game models (`LibraryGame`, `GameModel`, `OwnedGame`,
`LocalGame`, `GameLibrary`), DLC/depot/manifest models, download progress state,
the PICS `appinfo` VDF deserialization shapes (`AppInfoRoot` & friends), Workshop
models, and `SessionState`. Also exports the `default_true` serde default helper
used by both `models.rs` and `config.rs`.

### `src/store.rs` (now `src/web/store.rs`)
Steam storefront HTTP client for the extended-metadata path only. **Changed in v0.1.38:**
it now only provides `fetch_requirements` (minimum/recommended system requirements, the one
`--extended` field with no CM source) and `strip_html`. Metacritic, website, genres and
categories come from PICS appinfo over the CM (`SteamClient::get_extended_app_info`, genre
names from `steam_client::genres_table`, category names from `store_category_names`), and
user tags from `StoreBrowse` (`steam_client::tags`, with a baked `tags_table.rs`). The
SteamSpy lookup is gone. **It does not read or write any config and is not part of the
launch path.**

---

## 2. Config schema (`LauncherConfig`)

Defined at `config.rs:107`. Serialized as pretty JSON to `~/.config/Aurelia/config.json`
(see [Config dir resolution](#config-dir-resolution--storage)). `Default` is at
`config.rs:220`. Backward compatibility is preserved via `#[serde(default)]` on
newer fields, so older `config.json` files keep loading (tests at `config.rs:398`).

| Field | Type | Serde default | Default value | Meaning |
| --- | --- | --- | --- | --- |
| `steam_library_path` | `String` | required | auto-detected (see below) | Root Steam library Aurelia reads/writes games under. |
| `proton_version` | `String` | required | `"experimental"` | **Global default Proton** used for Windows games when no per-game override is set. |
| `chat_presence` | `ChatPresence` | `Offline` | `Offline` | Persona state for the session daemon. `persona_state()` → `7` (offline) / `1` (online) (`config.rs:68`). |
| `steam_runtime_runner` | `PathBuf` | `""` (empty) | empty | Path to the Steam Linux Runtime (Soldier/Sniper) entry-point script wrapping the Proton call. |
| `steam_prefix_mode` | `SteamPrefixMode` | `Shared` | `Shared` | Whether one master WINEPREFIX is shared or each game gets its own compatdata prefix. |
| `enable_cloud_sync` | `bool` | required | `true` | Run Steam Cloud sync around play. |
| `use_shared_compat_data` | `bool` | `false` | `false` | Share a single `compatdata` dir across games. |
| `windows_steam_discovery_enabled` | `bool` | `default_true` | `true` | Discover an existing Windows Steam install (Windows hosts). |
| `preferred_launch_options` | `HashMap<u32, String>` | `{}` | empty | Per-appid preferred launch option string (chosen launch config index/options). |
| `game_configs` | `HashMap<u32, GameConfig>` | `{}` | empty | **Per-game overrides** (Proton pin, platform, runner). See [`GameConfig`](#per-game-gameconfig). |
| `luxtorpeda_enabled` | `bool` | `false` | `false` | Master toggle for the optional luxtorpeda native-engine plugin. When false, nothing is downloaded and no game is routed through it. |
| `luxtorpeda_path` | `Option<String>` | `None` | `None` | Path to an externally-managed luxtorpeda install (dir containing `toolmanifest.vdf`). `None` = use Aurelia's on-the-fly download. |
| `umu_enabled` | `bool` | `false` | `false` | Master toggle for the optional umu-launcher plugin. |
| `umu_path` | `Option<String>` | `None` | `None` | Externally-managed umu install (a dir containing `umu-run`, or the binary). `None` = on-the-fly download. |
| `language` | `Option<String>` | `None` | `None` | Default Steam API language *name* (e.g. `"german"`) for store text and achievements. `None` → the system locale (`core::locale`), else `"english"`. |
| `country` | `Option<String>` | `None` | `None` | Default store price country (ISO code, e.g. `"DE"`), added in v0.1.37-2. `None` → the system locale's region, else `"US"`. Set with `config country`. |
| `proxy` | `ProxyConfig` | empty | empty | `url` / `no_proxy` for all HTTP(S) traffic, installed as proxy env vars at startup (`core::net`). |
| `steam_runtime_policy` | `SteamRuntimePolicy` | `Auto` | `Auto` | Global default for games whose own policy is `Auto` (host Steam vs. in-Wine Steam runtime). |
| `install_resume` | `InstallResume` | `Manual` | `Manual` | Whether the daemon resumes interrupted installs on start (`Auto`) or waits for `install resume`. |
| `shader_precache` | `ShaderPrecache` | `Auto` | `Auto` | Vulkan shader pre-caching before `play` (`Auto` / `Off`). |
| `hide_uninstalled_launch_options` | `bool` | `default_true` | `true` | Hide launch options whose target isn't installed. |
| `anticheat_auto_install` | `bool` | `default_true` | `true` | Let `play` download a missing Proton EasyAntiCheat/BattlEye runtime before a Proton launch of a game that ships one. Set with `config anticheat-auto-install`. |
| `experimental` | `bool` | `false` | `false` | Opt-in gate for experimental features (`login --openid`, `login --web-token`); `AURELIA_EXPERIMENTAL` also enables it. |
| `encrypt_session` | `bool` | `false` | `false` | Keep `session.json` encrypted with the OS-keyring key. Turned on automatically by the first successful login (v0.1.37). |
| `persona_wait_secs` | `u64` | `30` | `30` | Max seconds `user` waits for the looked-up user's status (`DEFAULT_PERSONA_WAIT_SECS`). |
| `download_limit_kbit` | `u64` | `0` | `0` | Global download limit in kbit/s, `0` = unlimited. Set with `config download-limit`. |

`download_limit_bytes()` converts the limit with `kbit_to_bytes` (`kbit * 1000 / 8`).
Installs share one `steam_cdn::RateLimiter` (`DOWNLOAD_LIMITER`,
`src/steam_client/install.rs`), so the cap holds for all depot downloads together. A
`LimitWatcher` rereads `config.json` every 5 s while a download runs, so a changed limit
takes effect without a restart; an unreadable config keeps the previous rate.

### `steam_library_path` default detection
`Default` (`config.rs:220`) calls `detect_steam_path()` (`config.rs:284`):
- Windows: `C:\Program Files (x86)\Steam` if it exists.
- Unix: candidates `~/.steam/steam`, `~/.local/share/Steam`, `~/.steam/root`, then
  every `library::steam_root_candidates()` entry (Debian, Flatpak, Snap, …).
  `pick_steam_root` (`config.rs:306`) skips missing paths and duplicates (by canonical
  path) and returns the root whose `config/loginusers.vdf` was modified most recently,
  i.e. the Steam install signed in last. If none has that file, the first existing
  candidate wins.
- Fallback: `~/Games/Aurelia`.

`load_launcher_config` re-runs detection on first load when no `config.json`
exists yet (`config.rs:491`).

### Per-game (`GameConfig`)
Defined at `config.rs:34`. One entry per appid in `LauncherConfig.game_configs`.

| Field | Type | Serde default | Meaning |
| --- | --- | --- | --- |
| `forced_proton_version` | `Option<String>` | required (nullable) | **Per-game Proton pin** (e.g. `"GE-Proton9-20"`). Overrides the global `proton_version`. |
| `platform_preference` | `Option<String>` | required (nullable) | Force a platform (`"windows"` / `"linux"`), overriding native-vs-Proton auto-selection. |
| `runner` | `GameRunner` | `Auto` | Launch backend: `Auto` (normal native/Proton selection), `Luxtorpeda` (route through the plugin, Linux-only and requires `luxtorpeda_enabled`) or `Umu` (Proton via umu-launcher, Linux-only and requires `umu_enabled`). |
| `launch_script` | `Option<String>` | `None` | Per-game launch script wrapping the launch command; takes precedence over the auto-detected `<script_dir>/<app_id>.sh\|bat`. |
| `pinned_manifests` | `HashMap<u32, u64>` | `{}` | Depot → manifest ids the game is pinned to (recorded by downgrade/pin). |
| `pinned` | `bool` | `false` | Update lock: `update` / `check-updates` skip the game. |

### Enums

- **`GameRunner`** (`config.rs:61`): `#[serde(rename_all = "lowercase")]`, default `Auto`. Variants `Auto`, `Luxtorpeda`, `Umu`. **This is the per-game backend selector; `Umu` was added to it exactly as the notes in §6 describe.**
- **`ChatPresence`** (`config.rs:90`): `#[serde(rename_all = "lowercase")]`, default `Offline`. Variants `Offline` (persona 7), `Online` (persona 1).
- **`SteamPrefixMode`** (`models.rs:8`, re-used by config): default `Shared`. Variants `Shared` (use master WINEPREFIX directly), `PerGame` (copy/symlink Steam into the game's own compatdata prefix).

### Serialization notes
- All config is **pretty JSON** via `serde_json::to_string_pretty` (`config.rs:13`).
- Every write is **atomic** (`src/core/atomic.rs`): the bytes go to a fresh
  `.<name>.<pid>.<n>.tmp` file next to the target (opened `create_new`, `fsync`ed), which
  is then renamed over the target; on failure the temp file is removed and the old file
  stays. `write_atomic_async` runs this on Tokio's blocking pool. `write_private` creates
  the temp file with mode `0600` on Unix, so a secret is never readable by others, not
  even briefly. Besides `config.rs` (`config.json`, `session.json`, caches,
  `user_apps.json`), the running-games registry, collections store, install backlog,
  Cloud sync state and the daemon's identity marker use `write_atomic` too, so a crash
  mid-write leaves either the old or the new file, never a truncated one.
- Forward/backward compatibility relies entirely on `#[serde(default)]`: a legacy `config.json` missing `runner`, `luxtorpeda_enabled`, `language`, etc. still parses (tests `config.rs:380`–`405`).
- `session.json` is owner-only (`0600`) on unix because it holds a long-lived Steam refresh token: `save_session` writes it with `write_json_private` (`config.rs:437`).
- `save_session` delegates to `save_session_to(path, session, encrypt, key)`. With encryption active and no keyring key, it refuses to write when the file on disk is already an encrypted envelope (the file stays untouched and the caller gets an error naming `aurelia logout`), and only writes plaintext when nothing was encrypted before.
- Steam Guard machine tokens live in `machine_tokens.json` in the config dir (`guard_data_path`). `migrate_guard_data` copies steam-vent's old cache file once and chmods both to `0600`; with no old file it pre-creates an owner-only `{}` so later plain writes keep the mode.
- Since v0.1.37, `session.json` is a ChaCha20-Poly1305 envelope (`core::session_crypto::EncryptedSession`, format tag `aurelia-session-v1`) keyed by a random secret stored in the OS keyring (service `aurelia`, account `session-key`). The envelope carries a plaintext `display_name` hint. Without a keyring it is written as plaintext. A legacy password-keyed envelope (`keyring: false`) is refused with a request to log in again.

### Config dir resolution & storage
`config_dir()` (`config.rs:190`):
1. If env var **`AURELIA_CONFIG_DIR`** is set and non-empty, use it verbatim (the "embedding driver" override used by callers like Heroic). A non-default config dir also gets its own session daemon: the socket/pipe name carries a hash of the canonical dir, and a daemon refuses clients from another config dir (see [Daemon](Architecture-13-Daemon)).
2. Otherwise `home_dir()?.join(".config/Aurelia")`.

`home_dir()` (`config.rs:174`) tries `HOME`, then `USERPROFILE`, then `HOMEDRIVE`+`HOMEPATH` (Windows). `data_dir()` is an alias for `config_dir()` (`config.rs:210`). Image cache lives at `config_dir()/images` (`config.rs:206`). `ensure_config_dirs()` creates both (`config.rs:198`).

| Path (relative to config dir) | Contents |
| --- | --- |
| `config.json` | `LauncherConfig` |
| `session.json` | `SessionState` (token, owner-only) |
| `library_cache.json` | `LibraryCache { steam_id, games }` (legacy: bare `Vec<OwnedGame>`) |
| `user_apps.json` | `UserConfigStore` = `HashMap<u32, UserAppConfig>` |
| `info_cache/<appid>.<lang>.json` | `CachedAppInfo` (TTL-bound) |
| `images/` | cached store artwork |

### Env-var knobs (config.rs)
| Env var | Effect | Site |
| --- | --- | --- |
| `AURELIA_CONFIG_DIR` | Overrides the entire config directory. | `config.rs:192` |
| `AURELIA_INFO_CACHE_TTL` | TTL in seconds for the `info` cache, `0` disables. Default 6h. | `config.rs:289` |

---

## 3. Data models (`models.rs`)

### Per-game launch config (launch-critical)
**`UserAppConfig`** (`models.rs:113`): persisted in `user_apps.json` keyed by appid
(`UserConfigStore = HashMap<u32, UserAppConfig>`, `models.rs:131`). This is the
struct read on every launch.

| Field | Type | Meaning |
| --- | --- | --- |
| `launch_options` | `String` | Steam-style launch options, e.g. `"-novid"` or `"PROTON_LOG=1 gamemoderun %command% -novid"`. Set with `config game --launch-options`; applied by the `UserLaunchOptions` pipeline stage (env, wrappers, extra args). |
| `env_variables` | `HashMap<String,String>` | Custom env, e.g. `{"MANGOHUD":"1"}`. Injected into the launch env. |
| `use_steam_runtime` | `bool` | **DEPRECATED**: superseded by `steam_runtime_policy`. |
| `steam_runtime_policy` | `SteamRuntimePolicy` | `Auto` / `Enabled` / `Disabled` (`models.rs:15`). |
| `steam_prefix_mode` | `SteamPrefixMode` | Per-game override of the global prefix mode. |
| `steam_launch_config` | `SteamLaunchConfig` | Which Steam UI components to suppress (`models.rs:23`): `no_browser`, `no_friends_ui`, `no_overlay`, `no_chat_ui` (all default true), `no_vr`, `big_picture` (default false). |
| `graphics_layers` | `GraphicsLayerConfig` | DXVK/VKD3D/NVAPI wiring (`models.rs:72`): `dxvk_enabled`, `vkd3d_proton_enabled`, `vkd3d_enabled`, `nvapi_enabled` (default true), `graphics_backend_policy`, `d3d12_policy`, `use_symlinks_in_prefix`, custom DXVK/VKD3D paths. |
| `gpu_preference` | `Option<String>` | Selected GPU. |
| `hidden`, `favorite` | `bool` | Library UI flags (future use). |

Supporting policy enums: `SteamRuntimePolicy` (`models.rs:15`),
`GraphicsBackendPolicy` (`models.rs:56`: `Auto`/`WineD3D`/`DXVK`),
`D3D12ProviderPolicy` (`models.rs:64`: `Auto`/`Vkd3dProton`/`Vkd3dWine`).

### Session
**`SessionState`** (`models.rs:134`): `account_name`, `persona_name`, `steam_id`,
`refresh_token`, `client_instance_id`, `web_token`. Persisted (owner-only) in
`session.json`. `refresh_token` and `web_token` are `core::secret::Secret`
(`src/core/secret.rs`): a `String` wrapper whose `Debug` prints `Secret(<redacted>)`,
whose memory is zeroed on drop (`zeroize`), and whose value is only reachable through
`expose()`. Serde reads and writes it as a plain string, so `session.json` keeps its
format.

### Games / library
| Struct | Where | Notes |
| --- | --- | --- |
| `OwnedGame` (`models.rs:142`) | `library_cache.json` payload | `app_id`, `name`, `playtime_forever_minutes`, `local_manifest_ids`, `update_available`. |
| `LibraryGame` (`models.rs:191`) | live library view | Adds install/ownership/branch/online/platform state: `is_installed`, `install_path`, `active_branch` (default `"public"`), `is_owned` (default true), `is_family_shared`, `online_required: Option<bool>`, `platform: Option<String>` (`"windows"`/`"linux"`/`"macos"`). The `platform` field drives native-vs-Proton selection without re-deriving it. |
| `GameModel` (`models.rs:175`) | display model | `installed()` helper at `models.rs:185`. |
| `LocalGame` (`models.rs:161`) | on-disk install | `install_dir`, `proton_version`, `active_branch`. |
| `GameLibrary` (`models.rs:231`) | `Vec<LibraryGame>` wrapper. |
| `UserProfile` (`models.rs:153`) | logged-in account summary. |
| `DlcState` (`models.rs:238`) | per-DLC `owned`/`installed`/`disabled`. |
| `LibraryFilter` (`models.rs:250`) | `All` / `Installed`. |

### Apps / depots / manifests (PICS `appinfo` VDF)
Deserialization shapes for Steam product info: `AppInfoRoot` (`models.rs:332`),
`AppInfoNode` (`:348`), `ExtendedNode` (`:362`, DLC→base app), `ConfigNode`
(`:369`, holds the `launch` map), **`ProductLaunchEntry`** (`:375`: `executable`,
`arguments`, `description`, `oslist`, the per-platform launch descriptors Steam
ships), `CommonNode` (`:387`: name, dlc, installdir, type, categories),
`DepotNode`/`DepotConfig`/`DepotManifests` (`:409`, `:429`, `:437`),
`BranchNode` (`:419`). Selection helper struct `ManifestSelection`
(`models.rs:269`). Platform/arch enums: `ExecutableArchitecture` (`:256`),
`DepotPlatform` (`:264`).

### Downloads, auth, workshop
`DownloadProgressState`/`DownloadProgress`/`DownloadState` (`models.rs:284`–`329`),
`SteamGuardReq` (`:277`), and the Workshop models `WorkshopItem`,
`WorkshopInstalledInfo`, `WorkshopComment`, `WorkshopQueryPage`, `WorkshopItemKind`
(`:445`–`509`).

---

## 4. Store (`store.rs`): what state it manages

**None persisted.** `store.rs` is a stateless HTTPS client against
`store.steampowered.com` (since v0.1.38 only for system requirements, used by
`aurelia info --extended`).

The actually-persisted state ("session, caches") all lives in `config.rs`:
- **Session**: `SessionState` → `session.json` (`config.rs:437`).
- **Library cache**: `LibraryCache { steam_id, games }` → `library_cache.json`.
- **Info cache**: `CachedAppInfo` (`config.rs:301`) → `info_cache/<appid>.<lang>.<country>.json`, TTL via `info_cache_ttl()` (`config.rs:289`). One file per `(appid, language, country)` (country added in v0.1.37-2) so concurrent invocations don't clobber each other (`config.rs:315`).
- **Tag names**: `tag_names.<lang>.json` in the data dir, the store tag vocabulary for a language.
- **Per-game user configs**: `UserConfigStore` → `user_apps.json` (`config.rs:371`).

---

## 5. Cross-module interactions

Who reads/writes config and models (paths are absolute):

**Reads `LauncherConfig` on the launch path**
- `/home/alex/Documents/source/Aurelia/src/steam_client/launch.rs:78`: `load_launcher_config()`, which uses `proton_version` (`:91`) and `enable_cloud_sync`.
- `/home/alex/Documents/source/Aurelia/src/launch/stages/resolve_components.rs:52`: `luxtorpeda_enabled` + `game_configs[app_id].runner` → runner selection.
- `/home/alex/Documents/source/Aurelia/src/infra/runners/wine_tkg.rs:18`: `steam_prefix_mode`, `:40` `use_shared_compat_data`.
- `/home/alex/Documents/source/Aurelia/src/infra/runners/luxtorpeda.rs:151`: `luxtorpeda_path`.

**Reads/writes `LauncherConfig` from CLI commands** (in `/home/alex/Documents/source/Aurelia/src/main.rs`)
- `config show` `:3652`, `config presence` get/set `:3662`/`:3666`, `config language` `:3689`/`:3694`, `config protons` `:3714`, `config game` (per-game proton/platform/runner) `:3768`/`:3798`, `luxtorpeda enable/disable` `:3830`/`:3832`, `luxtorpeda path` `:3969`–`:3998`.

**Reads `UserAppConfig` on the launch path**
- `/home/alex/Documents/source/Aurelia/src/main.rs:2808`: `load_user_configs()` in `play`.
- `/home/alex/Documents/source/Aurelia/src/steam_client/process.rs:307` (native Windows `launch_options`), `:331` (native Windows `env_variables`).
- `/home/alex/Documents/source/Aurelia/src/infra/runners/wine_tkg.rs`: `steam_launch_config` `:138`, `steam_runtime_policy` `:179`, `graphics_layers` `:358`, `gpu_preference` `:655`, `env_variables` `:682`, `launch_options` `:759`.
- `/home/alex/Documents/source/Aurelia/src/infra/runners/luxtorpeda.rs:82` (`env_variables`), `:109` (`launch_options`).

**Runner abstraction**: `/home/alex/Documents/source/Aurelia/src/infra/runners/trait.rs:33` defines the `Runner` trait (`prepare_prefix` / `build_env` / `build_command` / `launch`) and `LaunchContext` (`:8`), which carries both `launcher_config: LauncherConfig` and `user_config: Option<UserAppConfig>`. Every backend (WineTkg, Luxtorpeda, Native) consumes config through this context.

**Store**: `store.rs` is invoked only by the extended `info` command path. It consumes nothing from `config.rs`/`models.rs` except being handed a language string.

---

## 6. Launch-relevant notes (for umu-launcher integration)

This is the map for adding a **umu** runner.

### Where launch config is read from
1. **Global**: `LauncherConfig` via `config::load_launcher_config` (`config.rs:247`) → `config.json`.
2. **Per-game overrides**: `LauncherConfig.game_configs[app_id]` (`GameConfig`, `config.rs:35`).
3. **Per-game user launch settings**: `UserAppConfig` via `config::load_user_configs` (`config.rs:363`) → `user_apps.json`.
4. Both are bundled into `LaunchContext` (`trait.rs:8`) and consumed by the selected `Runner`.

### Proton / runner settings that matter
| Setting | Location | Role |
| --- | --- | --- |
| `proton_version` | `LauncherConfig` (`config.rs:79`) | Global Proton default. |
| `forced_proton_version` | `GameConfig` (`config.rs:37`) | Per-game Proton pin (overrides global). |
| `platform_preference` | `GameConfig` (`config.rs:38`) | Force windows/linux. |
| `runner` (`GameRunner`) | `GameConfig` (`config.rs:43`, enum `:49`) | **Per-game backend selector: the field a umu runner extends.** |
| `steam_prefix_mode`, `use_shared_compat_data`, `steam_runtime_runner` | `LauncherConfig` | Prefix/runtime wiring consumed by WineTkg. |
| `luxtorpeda_enabled` / `luxtorpeda_path` | `LauncherConfig` | Precedent for a plugin-style optional runner (master toggle + external-install path). |

### Environment / launch-option config
- `UserAppConfig.launch_options` (`models.rs:114`): parsed and applied by `UserLaunchOptionsStage` (`src/launch/stages/user_launch_options.rs`).
- `UserAppConfig.env_variables` (`models.rs:115`): merged into the launch env.
- `UserAppConfig.graphics_layers` (`models.rs:124`): DXVK/VKD3D/NVAPI wiring, which umu/Proton bundles itself, so a umu runner may want to defer to umu rather than re-applying them.
- `UserAppConfig.steam_runtime_policy` (`models.rs:118`): note umu manages its own Steam Linux Runtime, so this likely becomes a no-op or override under a umu runner.

### Where a umu runner would slot in
1. **Add a runner implementation** alongside `wine_tkg.rs` / `luxtorpeda.rs` in `/home/alex/Documents/source/Aurelia/src/infra/runners/` implementing the `Runner` trait (`trait.rs:33`). umu would set `WINEPREFIX`/`GAMEID`/`PROTONPATH`/`STORE` env and invoke the `umu-run` binary in `build_command`/`build_env`.
2. **Wire selection** in `/home/alex/Documents/source/Aurelia/src/launch/stages/resolve_components.rs:47`, where the runner decision tree currently picks Luxtorpeda → Native → WineTkg. A `GameRunner::Umu` (or a global "use umu" toggle) would be checked here.

### Where new umu config fields would live
- **Per-game backend choice**: add a variant to `GameRunner` (`config.rs:49`), e.g. `Umu`. It serializes lowercase and is `#[serde(default)]` on `GameConfig.runner`, so old configs keep loading.
- **Global umu options** (mirroring the luxtorpeda pattern): add fields to `LauncherConfig` (`config.rs:76`) such as `umu_enabled: bool` and `umu_path: Option<String>` / `umu_proton_path`, each `#[serde(default)]` and defaulted in `LauncherConfig::default()` (`config.rs:121`). The luxtorpeda fields (`config.rs:99`–`104`) are the exact template: a master enable toggle plus an optional external-install path.
- **Per-game umu knobs** (e.g. a umu-specific `GAMEID`/`STORE` or extra env): extend `GameConfig` (`config.rs:35`) or reuse `UserAppConfig.env_variables` (`models.rs:115`).
- No on-disk migration is needed: every new field is additive and `#[serde(default)]`-guarded, exactly as `runner` and `luxtorpeda_enabled` were (see compatibility tests, `config.rs:380`–`405`).
