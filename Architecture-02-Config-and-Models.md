# Config, Data Models & Persisted Store

This page documents Aurelia's configuration layer and in-memory data model, and
how the rest of the launcher reads and writes them. It is the reference for
anyone touching launch behaviour, including the planned **umu-launcher**
integration, for which the "Launch-relevant notes" section at the end calls out
exactly where new config fields and a new runner would live.

The three files covered here are:

| File | Role |
| --- | --- |
| `src/core/config.rs` | On-disk configuration + all persistence helpers (load/save of config, session, library cache, info cache, per-game user configs). Owns config-dir resolution and `LauncherConfig`. |
| `src/core/models.rs` | The shared data model: structs/enums for games, library entries, DLC state, manifest selection, downloads, Steam Guard, Workshop, plus the per-game `UserAppConfig` used on the launch path. |
| `src/web/store.rs` | **Not** a key/value store. It is the Steam *storefront* HTTP lookup module. Since v0.1.38 it only fetches system requirements for `aurelia info --extended` (plus `strip_html`). SteamSpy tags were retired in v0.1.37-2. The actual persisted state lives in `config.rs`. |

> Naming caveat: despite the name, `store.rs` does not manage persisted state.
> All persistence (session, caches, configs) is in `config.rs`. This is the
> single most common point of confusion in this layer.

---

## 1. Purpose & role of each file

### `src/core/config.rs`
Defines the top-level [`LauncherConfig`](#2-config-schema-launcherconfig) and the
per-game `GameConfig`, resolves the config directory, and provides every
load/save helper used across the codebase. Three private helpers centralize disk
I/O: `write_json_pretty` (`config.rs:12`), its owner-only twin `write_json_private`
(`config.rs:18`, used for `session.json`) and `read_json` (`config.rs:26`). Both writers
go through `core::atomic` (see [Serialization notes](#serialization-notes)).

It persists these things, each to its own file under the config dir:

| Data | File | Loader / Saver |
| --- | --- | --- |
| `LauncherConfig` | `config.json` | `load_launcher_config` / `save_launcher_config` (`config.rs:592`, `:609`) |
| `SessionState` | `session.json` (chmod `0600` on unix) | `load_session` / `save_session` / `delete_session` (`config.rs:473`, `:521`, `:576`) |
| `LibraryCache { steam_id, games: Vec<OwnedGame> }` | `library_cache.json` | `save_library_cache(games, steam_id)`; `read_library_cache` (a v0.2.5 bare-array file is converted once on load, see below); `load_library_cache` (games of any owner, for display); `load_library_cache_for(steam_id)` (only that account's games, used when the owned-games fetch fails) |
| `CachedAppInfo` | `info_cache/<appid>.<lang>.<country>.json` | `load_info_cache` / `save_info_cache` (`config.rs:838`, `:855`) |
| `UserConfigStore` (per-game) | `user_apps.json` | `load_user_configs` / `save_user_configs` (`config.rs:1055`, `:1113`) |
| Tag names | `tag_names.<lang>.json` | `load_tag_name_cache` / `save_tag_name_cache` |
| `CachedDlcList` (DLC ids, store data, owned set) | `info_cache/dlc/<appid>.<lang>.<country>.json` | `load_dlc_cache` / `save_dlc_cache` (`config.rs:947`, `:954`, since v0.4.0) |
| `HashMap<u32, CachedArt>` (store artwork, app type, store status) | `info_cache/art_cache.json` | `load_art_cache` / `save_art_cache` (`config.rs:1003`, `:1014`, since v0.4.0) |

### `src/core/models.rs`
Pure data definitions (no I/O). Holds the launch-critical `UserAppConfig`
(`models.rs:124`) and its sub-configs (`SteamLaunchConfig`, `GraphicsLayerConfig`,
policy enums), the library/game models (`OwnedGame`, `LibraryGame`, `GameLibrary`),
`DlcState`, `ManifestSelection`, download progress state, Workshop models, and
`SessionState`. Also exports the `default_true` serde default helper used by both
`models.rs` and `config.rs`, and the `ExtraKeys` map that keeps unknown JSON keys (see
[Serialization notes](#serialization-notes)).

### `src/web/store.rs`
Steam storefront HTTP client for the extended-metadata path only. **Changed in v0.1.38:**
it now only provides `fetch_requirements` (minimum/recommended system requirements, the one
`--extended` field with no CM source) and `strip_html`. Since v0.4.1 the same `appdetails`
reply also yields `Requirements.drm_notice`, the store's third-party DRM notice as plain text
(`drm_notice_text`). Metacritic, website, genres and
categories come from PICS appinfo over the CM (`SteamClient::get_extended_app_info`, genre
names from `steam_client::genres_table`, category names from `store_category_names`), and
user tags from `StoreBrowse` (`steam_client::tags`, with a baked `tags_table.rs`). The
SteamSpy lookup is gone. **It does not read or write any config and is not part of the
launch path.**

---

## 2. Config schema (`LauncherConfig`)

Defined at `config.rs:138`. Serialized as pretty JSON to `~/.config/Aurelia/config.json`
(see [Config dir resolution](#config-dir-resolution--storage)). `Default` is at
`config.rs:292`. Backward compatibility is preserved via `#[serde(default)]` on
newer fields, so older `config.json` files keep loading (tests in
`src/core/config/tests/round_trip.rs`).

| Field | Type | Serde default | Default value | Meaning |
| --- | --- | --- | --- | --- |
| `steam_library_path` | `String` | required | auto-detected (see below) | Root Steam library Aurelia reads/writes games under. |
| `proton_version` | `String` | required | `"experimental"` | **Global default Proton** used for Windows games when no per-game override is set. |
| `chat_presence` | `ChatPresence` | `Offline` | `Offline` | Persona state for the session daemon. `persona_state()` → `7` (offline) / `1` (online) (`config.rs:118`). |
| `steam_runtime_runner` | `PathBuf` | `""` (empty) | empty | Path to the Steam Linux Runtime (Soldier/Sniper) entry-point script wrapping the Proton call. |
| `steam_prefix_mode` | `SteamPrefixMode` | `Shared` | `Shared` | Whether one master WINEPREFIX is shared or each game gets its own compatdata prefix. |
| `enable_cloud_sync` | `bool` | required | `true` | Global switch for Steam Cloud sync around `play` (down before, up after). Set with `config cloud-sync on\|off`. A game's `GameConfig.cloud_sync` overrides it; `cloud sync` (the manual command) works either way. |
| `use_shared_compat_data` | `bool` | `false` | `false` | Share a single `compatdata` dir across games. |
| `windows_steam_discovery_enabled` | `bool` | `default_true` | `true` | Discover an existing Windows Steam install (Windows hosts). |
| `preferred_launch_options` | `HashMap<u32, String>` | `{}` | empty | Per-appid preferred launch option string (chosen launch config index/options). |
| `game_configs` | `HashMap<u32, GameConfig>` | `{}` | empty | **Per-game overrides** (Proton pin, platform, runner, cloud sync, custom prefix). See [`GameConfig`](#per-game-gameconfig). |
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
| `platform_switch_install` | `PlatformSwitchInstall` | `Play` | `Play` | When a game pinned to another platform with `config game --platform` downloads that build: on the next `play` (`Play`), or right when the platform is set (`Switch`). Set with `config platform-switch-install` (v0.4.0). |
| `linux_runtime` | `bool` | `default_true` | `true` | Run games in a Steam Linux Runtime container like Steam (Linux only): native games in the runtime Steam maps them to, Proton in the one its `toolmanifest.vdf` requires. `GameConfig.linux_runtime` overrides it per game. Set with `config linux-runtime` (v0.4.1). |
| `linux_runtime_auto_install` | `bool` | `default_true` | `true` | Let `play` install a missing Steam Linux Runtime before the launch; `false` runs without the container instead. Set with `config linux-runtime-auto-install` (v0.4.1). |
| `experimental` | `bool` | `false` | `false` | Opt-in gate for experimental features (`login --openid`, `login --web-token`); `AURELIA_EXPERIMENTAL` also enables it. |
| `encrypt_session` | `bool` | `false` | `false` | Keep `session.json` encrypted with the OS-keyring key. Turned on automatically by the first successful login (v0.1.37). |
| `persona_wait_secs` | `u64` | `30` | `30` | Max seconds `user` waits for the looked-up user's status (`DEFAULT_PERSONA_WAIT_SECS`). |
| `download_limit_kbit` | `u64` | `0` | `0` | Global download limit in kbit/s, `0` = unlimited. Set with `config download-limit`. |
| `dlc_list_cache_secs` | `u64` | `86400` | `86400` (`DLC_LIST_TTL_SECS`) | How long `dlc` reuses a cached DLC list and its store data; `0` always refetches. Set with `config dlc-cache --list` (v0.4.0). |
| `dlc_owned_cache_secs` | `u64` | `3600` | `3600` (`DLC_OWNED_TTL_SECS`) | How long `dlc` reuses cached DLC ownership. Set with `config dlc-cache --owned` (v0.4.0). |
| `extra` | `ExtraKeys` | flattened | empty | Every top-level key this build does not know, written back unchanged on save (see [Serialization notes](#serialization-notes)). |

`download_limit_bytes()` converts the limit with `kbit_to_bytes` (`kbit * 1000 / 8`).
`cloud_sync_enabled(app_id)` (`config.rs:264`) is the effective per-game cloud switch:
the game's `cloud_sync` override if set, else `enable_cloud_sync`. `prefix_dir(app_id)`
(`config.rs:272`) returns the game's custom compatdata folder, if any.
Installs share one `steam_cdn::RateLimiter` (`DOWNLOAD_LIMITER`,
`src/steam_client/install.rs`), so the cap holds for all depot downloads together. A
`LimitWatcher` rereads `config.json` every 5 s while a download runs, so a changed limit
takes effect without a restart; an unreadable config keeps the previous rate.

### `steam_library_path` default detection
`Default` (`config.rs:292`) calls `detect_steam_path()` (`config.rs:362`):
- Windows: `C:\Program Files (x86)\Steam` if it exists.
- Unix: candidates `~/.steam/steam`, `~/.local/share/Steam`, `~/.steam/root`, then
  every `library::steam_root_candidates()` entry (Debian, Flatpak, Snap, …).
  `pick_steam_root` (`config.rs:384`) skips missing paths and duplicates (by canonical
  path) and returns the root whose `config/loginusers.vdf` was modified most recently,
  i.e. the Steam install signed in last. If none has that file, the first existing
  candidate wins.
- Fallback: `~/Games/Aurelia`.

`load_launcher_config` re-runs detection on first load when no `config.json`
exists yet (`config.rs:596`).

### Per-game (`GameConfig`)
Defined at `config.rs:34`. One entry per appid in `LauncherConfig.game_configs`.
`config game` removes an entry again when all of its fields are back at their defaults
(`settle_entry`, `src/app/commands/config.rs`) and saves `config.json` only when the
entry really changed.

| Field | Type | Serde default | Meaning |
| --- | --- | --- | --- |
| `forced_proton_version` | `Option<String>` | required (nullable) | **Per-game Proton pin** (e.g. `"GE-Proton9-20"`). Overrides the global `proton_version`. |
| `platform_preference` | `Option<String>` | required (nullable) | Force a platform (`"windows"` / `"linux"`), overriding native-vs-Proton auto-selection. |
| `runner` | `GameRunner` | `Auto` | Launch backend: `Auto` (normal native/Proton selection), `Luxtorpeda` (route through the plugin, Linux-only and requires `luxtorpeda_enabled`) or `Umu` (Proton via umu-launcher, Linux-only and requires `umu_enabled`). |
| `launch_script` | `Option<String>` | `None` | Per-game launch script wrapping the launch command; takes precedence over the auto-detected `<script_dir>/<app_id>.sh\|bat`. |
| `pinned_manifests` | `HashMap<u32, u64>` | `{}` | Depot → manifest ids the game is pinned to (recorded by downgrade/pin). |
| `pinned` | `bool` | `false` | Update lock: `update` / `check-updates` skip the game. |
| `cloud_sync` | `Option<bool>` | `None` | Per-game override of `enable_cloud_sync` for `play`. `None` follows the global switch. Set with `config game <appid> --cloud-sync auto\|on\|off` (`auto` clears it). Omitted from the file when `None`. |
| `prefix_dir` | `Option<PathBuf>` | `None` | **Custom compatdata folder** for this game, used as `STEAM_COMPAT_DATA_PATH`; the Wine prefix is `<dir>/pfx`. Launches and `cloud sync` both use it. Set with `config game <appid> --prefix DIR`, cleared with `--no-prefix`. Omitted when `None`. |
| `linux_runtime` | `RuntimeChoice` | `Auto` | Steam Linux Runtime for this game (`config.rs:64`, v0.4.1): `Auto` (what Steam would use), `None` (no container) or a fixed `Scout`/`Soldier`/`Sniper`/`Steamrt4`. Set with `config game <appid> --linux-runtime`. Omitted from the file when `Auto` (`is_auto_runtime`). See [11](Architecture-11-Proton-Runners). |
| `extra` | `ExtraKeys` | flattened | Unknown keys of this entry, kept on save. |

`--prefix` is stored as an absolute, tidied path (`absolute_prefix_dir`,
`src/app/commands/config.rs`): a relative `DIR` is resolved against the client's working
directory (`output::user_path`, so it is the caller's directory even when the command
runs in the daemon), `.` and `..` components are folded, and an empty or still-relative
result is refused. A game with a custom prefix is always treated as per-game: see
`wineprefix_for_game` in [15](Architecture-15-Utils-and-Misc).

### Enums

- **`GameRunner`** (`config.rs:78`): `#[serde(rename_all = "lowercase")]`, default `Auto`. Variants `Auto`, `Luxtorpeda`, `Umu`. **This is the per-game backend selector; `Umu` was added to it exactly as the notes in §6 describe.**
- **`PlatformSwitchInstall`** (`config.rs:129`, v0.4.0): `#[serde(rename_all = "snake_case")]`, default `Play`. Variants `Play`, `Switch`.
- **`RuntimeChoice`** (`src/launch/linux_runtime.rs:148`, v0.4.1): `#[serde(rename_all = "lowercase")]`, default `Auto`. Variants `Auto`, `None`, `Scout`, `Soldier`, `Sniper`, `Steamrt4`; `pick()` turns a fixed choice into a container or host pick.
- **`ChatPresence`** (`config.rs:110`): `#[serde(rename_all = "lowercase")]`, default `Offline`. Variants `Offline` (persona 7), `Online` (persona 1).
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
  mid-write leaves either the old or the new file, never a truncated one. The same
  goes for the Steam files Aurelia edits (appmanifests, `libraryfolders.vdf`, workshop
  manifests, `steam.cfg`); for an existing target `write_atomic` keeps its mode and
  owner (see [15](Architecture-15-Utils-and-Misc)).
- Backward compatibility relies on `#[serde(default)]`: a legacy `config.json` missing `runner`, `luxtorpeda_enabled`, `language`, etc. still parses (tests in `src/core/config/tests/round_trip.rs`).
- **Unknown keys are kept on save.** `LauncherConfig`, `GameConfig`, `ProxyConfig`, `UserAppConfig`, `SteamLaunchConfig` and `GraphicsLayerConfig` each carry an `extra: ExtraKeys` field (`ExtraKeys` = `serde_json::Map<String, serde_json::Value>`, `models.rs:42`) marked `#[serde(flatten)]`. Keys this build does not know (written by a newer Aurelia, or by a driver) land there on load and are written back on save, so a load/save round trip no longer drops them. A file with only known keys gains none (tests in `src/core/config/tests/unknown_keys.rs`).
- **One-time conversions on load.** Two old on-disk forms are rewritten the first time they are read; a failed rewrite is only logged, and the converted value is used either way:
  - `library_cache.json` as a bare `Vec<OwnedGame>` array (v0.2.5): `convert_bare_library_cache` (`config.rs:743`) wraps it as `LibraryCache { steam_id: None, games }`. With no owner recorded, `load_library_cache_for` returns nothing from it until the next successful fetch.
  - `user_apps.json` entries with the v0.2 `use_steam_runtime` bool: `convert_use_steam_runtime` (`config.rs:1075`) removes the key (`fold_use_steam_runtime`, `:1092`); `use_steam_runtime: true` on an entry whose `steam_runtime_policy` is missing or `Auto` becomes `steam_runtime_policy: "Enabled"`, any other combination just drops the key.
- `session.json` is owner-only (`0600`) on unix because it holds a long-lived Steam refresh token: `save_session_to` writes it with `write_json_private` (`config.rs:537`).
- `save_session` delegates to `save_session_to(path, session, encrypt, key)`. With encryption active and no keyring key, it refuses to write when the file on disk is already an encrypted envelope (the file stays untouched and the caller gets an error naming `aurelia logout`), and only writes plaintext when nothing was encrypted before.
- Steam Guard machine tokens live in `machine_tokens.json` in the config dir (`guard_data_path`). `migrate_guard_data` copies steam-vent's old cache file once and chmods both to `0600`; with no old file it pre-creates an owner-only `{}` so later plain writes keep the mode.
- Since v0.1.37, `session.json` is a ChaCha20-Poly1305 envelope (`core::session_crypto::EncryptedSession`, format tag `aurelia-session-v1`) keyed by a random secret stored in the OS keyring (service `aurelia`, account `session-key`). The envelope carries a plaintext `display_name` hint. Without a keyring it is written as plaintext. There is no password-keyed mode: `load_session` (`config.rs:473`) decrypts every envelope with the keyring key and never prompts. If the keyring is unavailable, or the key does not fit the file, loading fails with an error (for the unavailable keyring it says to unlock it or to run `aurelia logout` and `aurelia login`).

### Config dir resolution & storage
`config_dir()` (`config.rs:435`):
1. If env var **`AURELIA_CONFIG_DIR`** is set and non-empty, use it verbatim (the "embedding driver" override used by callers like Heroic). A non-default config dir also gets its own session daemon: the socket/pipe name carries a hash of the canonical dir, and a daemon refuses clients from another config dir (see [Daemon](Architecture-13-Daemon)).
2. Otherwise `home_dir()?.join(".config").join("Aurelia")`. (In the library's own unit tests, `cfg(test)`, it is a throwaway temp dir instead, so tests never touch the real config.)

`home_dir()` (`config.rs:417`) tries `HOME`, then `USERPROFILE`, then `HOMEDRIVE`+`HOMEPATH` (Windows). `data_dir()` is an alias for `config_dir()` (`config.rs:464`). Image cache lives at `config_dir()/images` (`config.rs:460`). `ensure_config_dirs()` creates both (`config.rs:452`).

| Path (relative to config dir) | Contents |
| --- | --- |
| `config.json` | `LauncherConfig` |
| `session.json` | `SessionState` (token, owner-only) |
| `library_cache.json` | `LibraryCache { steam_id, games }` |
| `user_apps.json` | `UserConfigStore` = `HashMap<u32, UserAppConfig>` |
| `info_cache/<appid>.<lang>.<country>.json` | `CachedAppInfo` (TTL-bound) |
| `info_cache/dlc/<appid>.<lang>.<country>.json` | `CachedDlcList`: DLC ids and store data, plus the owned set bound to a SteamID and a licence-list fingerprint |
| `info_cache/art_cache.json` | `CachedArt` per app: hashed store artwork, store app type and store status for `list` (`ART_CACHE_TTL_SECS`, 14 days; entries of an older `ART_CACHE_VERSION` refetch) |
| `tag_names.<lang>.json` | store tag vocabulary for a language |
| `machine_tokens.json` | Steam Guard machine tokens (owner-only) |
| `images/` | cached store artwork |

### Env-var knobs (config.rs)
| Env var | Effect | Site |
| --- | --- | --- |
| `AURELIA_CONFIG_DIR` | Overrides the entire config directory. | `config.rs:437` |
| `AURELIA_INFO_CACHE_TTL` | TTL in seconds for the `info` cache, `0` disables. Default 6h. | `config.rs:792` |
| `AURELIA_EXPERIMENTAL` | Truthy value (not empty, `0` or `false`) enables experimental features without changing the config. | `config.rs:346` |

---

## 3. Data models (`models.rs`)

### Per-game launch config (launch-critical)
**`UserAppConfig`** (`models.rs:124`): persisted in `user_apps.json` keyed by appid
(`UserConfigStore = HashMap<u32, UserAppConfig>`, `models.rs:144`). This is the
struct read on every launch.

| Field | Type | Meaning |
| --- | --- | --- |
| `launch_options` | `String` | Steam-style launch options, e.g. `"-novid"` or `"PROTON_LOG=1 gamemoderun %command% -novid"`. Set with `config game --launch-options`; applied by the `UserLaunchOptions` pipeline stage (env, wrappers, extra args). |
| `env_variables` | `HashMap<String,String>` | Custom env, e.g. `{"MANGOHUD":"1"}`. Injected into the launch env. |
| `steam_runtime_policy` | `SteamRuntimePolicy` | `Auto` / `Enabled` / `Disabled` (`models.rs:15`). The only Steam-runtime switch: a v0.2 `use_steam_runtime` key is folded into it on load (see [Serialization notes](#serialization-notes)). |
| `steam_prefix_mode` | `SteamPrefixMode` | Per-game override of the global prefix mode. |
| `steam_launch_config` | `SteamLaunchConfig` | Which Steam UI components to suppress (`models.rs:23`): `no_browser`, `no_friends_ui`, `no_overlay`, `no_chat_ui` (all default true), `no_vr`, `big_picture` (default false). |
| `graphics_layers` | `GraphicsLayerConfig` | DXVK/VKD3D/NVAPI wiring (`models.rs:79`): `dxvk_enabled`, `vkd3d_proton_enabled`, `vkd3d_enabled`, `nvapi_enabled` (default true), `graphics_backend_policy`, `d3d12_policy`, `use_symlinks_in_prefix`, custom DXVK/VKD3D paths. |
| `gpu_preference` | `Option<String>` | Selected GPU. |
| `hidden`, `favorite` | `bool` | Library UI flags (future use). |
| `extra` | `ExtraKeys` | Unknown keys, kept on save (also on `SteamLaunchConfig` and `GraphicsLayerConfig`). |

Supporting policy enums: `SteamRuntimePolicy` (`models.rs:15`),
`GraphicsBackendPolicy` (`models.rs:63`: `Auto`/`WineD3D`/`DXVK`),
`D3D12ProviderPolicy` (`models.rs:71`: `Auto`/`Vkd3dProton`/`Vkd3dWine`).

### Session
**`SessionState`** (`models.rs:147`): `account_name`, `persona_name`, `steam_id`,
`refresh_token`, `client_instance_id`, `web_token`. Persisted (owner-only) in
`session.json`. `refresh_token` and `web_token` are `core::secret::Secret`
(`src/core/secret.rs`): a `String` wrapper whose `Debug` prints `Secret(<redacted>)`,
whose memory is zeroed on drop (`zeroize`), and whose value is only reachable through
`expose()`. Serde reads and writes it as a plain string, so `session.json` keeps its
format.

### Games / library
| Struct | Where | Notes |
| --- | --- | --- |
| `OwnedGame` (`models.rs:163`) | `library_cache.json` payload | `app_id`, `name`, `playtime_forever_minutes`, `local_manifest_ids`, `update_available`. |
| `LibraryGame` (`models.rs:178`) | live library view | Adds install/ownership/branch/online/platform state: `is_installed`, `install_path`, `update_available`, `steam_config_mismatch` (an update flag that no download fixes), `update_queued`, `active_branch` (default `"public"`), `is_owned` (default true), `is_family_shared`, `online_required: Option<bool>`, `platform: Option<String>` (`"windows"`/`"linux"`/`"macos"`), `from_windows_steam`, and `size_on_disk: Option<u64>` (installed bytes from the appmanifest's `SizeOnDisk`, `None` when not installed; this is the installed size in `list --json`). The `platform` field drives native-vs-Proton selection without re-deriving it. |
| `GameLibrary` (`models.rs:232`) | `Vec<LibraryGame>` wrapper. |
| `DlcState` (`models.rs:239`) | per-DLC `owned`/`installed`/`disabled`. |

### Depots / manifests
Selection helper struct `ManifestSelection` (`models.rs:299`: `app_id`, `depot_id`,
`manifest_id`, `appinfo_vdf`, `required`). Platform/arch enums: `ExecutableArchitecture`
(`:251`), `DepotPlatform` (`:259`). `DepotPlatform` gained `Macos` in v0.4.0, plus `ALL`,
`as_str`/`from_name`, `in_oslist` (the one helper depot `oslist` checks go through) and
`host()`, the platform Aurelia itself runs on. The PICS `appinfo` deserialization shapes are not
part of `models.rs`; the launch-entry shape (`ProductLaunchEntry`) is private to
`src/steam_client/pics.rs`.

### Downloads, auth, workshop
`DownloadProgressState`/`DownloadProgress`/`DownloadState` (`models.rs:327`–`405`; since v0.4.0
`fetch_bytes` carries the bytes still to fetch from the network when known up front),
`SteamGuardReq` (`:309`), `QrEvent` (`:317`), and the Workshop models
`WorkshopItemKind`, `WorkshopItem`, `WorkshopInstalledInfo`, `WorkshopComment`,
`WorkshopQueryPage` (`:456`–`515`).

---

## 4. Store (`store.rs`): what state it manages

**None persisted.** `store.rs` is a stateless HTTPS client against
`store.steampowered.com` (since v0.1.38 only for system requirements, used by
`aurelia info --extended`).

The actually-persisted state ("session, caches") all lives in `config.rs`:
- **Session**: `SessionState` → `session.json` (`config.rs:521`).
- **Library cache**: `LibraryCache { steam_id, games }` → `library_cache.json`.
- **Info cache**: `CachedAppInfo` (`config.rs:803`) → `info_cache/<appid>.<lang>.<country>.json`, TTL via `info_cache_ttl()` (`config.rs:791`). One file per `(appid, language, country)` (country added in v0.1.37-2) so concurrent invocations don't clobber each other (`config.rs:817`).
- **Tag names**: `tag_names.<lang>.json` in the data dir, the store tag vocabulary for a language.
- **Per-game user configs**: `UserConfigStore` → `user_apps.json` (`config.rs:1113`).

---

## 5. Cross-module interactions

Who reads/writes config and models (paths relative to the repository root):

**Reads `LauncherConfig` on the launch path**
- `src/steam_client/launch.rs:454`: `load_launcher_config()`, which uses `proton_version` (`:483`) and `cloud_sync_enabled(app_id)` (`:538`).
- `src/launch/stages/resolve_components.rs:355`: `luxtorpeda_enabled` + `game_configs[app_id].runner` → runner selection (`wants_luxtorpeda`; `wants_umu` at `:372` does the same with `umu_enabled`).
- `src/launch/runners/wine_tkg/mod.rs:56` (`SteamLayout::derive`): `steam_prefix_mode` and `prefix_dir(app_id)`. `use_shared_compat_data` and `prefix_dir` are read in `src/core/paths.rs` (`wineprefix_for_game`, `game_compat_data_dir`).
- `src/launch/runners/luxtorpeda.rs:139`: `luxtorpeda_path`.
- `src/steam_client/launch.rs:514`: `linux_runtime_auto_install` gates the pre-launch Steam Linux Runtime install; `src/launch/stages/linux_runtime.rs` reads `linux_runtime` and `game_configs[app_id].linux_runtime` (`choice`, `enabled`) to pick and apply the container (v0.4.1, see [09](Architecture-09-Launch-Pipeline) and [11](Architecture-11-Proton-Runners)).

**Reads/writes `LauncherConfig` from CLI commands** (handlers in `src/app/commands/config.rs`, dispatched from `src/app/run.rs`)
- `config show` `:10`, `config presence` `:34`, `config language` `:57`, `config dlc-cache` `:94`, `config cloud-sync` `:385`, `config linux-runtime` `:476`, `config linux-runtime-auto-install` `:498`, `config platform-switch-install` `:554`, `config protons` `:644`, `config game` (per-game proton/platform/runner/cloud sync/prefix/Linux runtime) `:777`. `luxtorpeda enable/disable` and `luxtorpeda path` are in `src/app/commands/plugins.rs` (`:260`, `:272`).

**Reads `UserAppConfig` on the launch path**
- `src/app/commands/launch.rs:821`: `load_user_configs()` in `cmd_play`.
- `src/steam_client/process.rs:563` (native Windows `launch_options`), `:554` (native Windows `env_variables`).
- `src/launch/runners/wine_tkg/`: `steam_runtime_policy` (`steam_mode.rs:55`), `steam_launch_config` (`prefix.rs:218`, `env.rs:55`), `graphics_layers` (`env.rs:50`), `gpu_preference` (`env.rs:500`, `insert_gpu_preference`), `env_variables` (`env.rs:591`). `launch_options` is applied by `src/launch/stages/user_launch_options.rs:178`.
- `src/launch/runners/luxtorpeda.rs:75` (`env_variables`).

**Runner abstraction**: `src/launch/runners/runner.rs:94` defines the `Runner` trait (`prepare_prefix` / `build_env` / `build_command` / `launch`) and `LaunchContext` (`:8`), which carries both `launcher_config: LauncherConfig` and `user_config: Option<UserAppConfig>`. Every backend (WineTkg, Luxtorpeda, Native) consumes config through this context.

**Store**: `store.rs` is invoked only by the extended `info` command path. It consumes nothing from `config.rs`/`models.rs` except being handed a language string.

---

## 6. Launch-relevant notes (for umu-launcher integration)

This is the map for adding a **umu** runner.

### Where launch config is read from
1. **Global**: `LauncherConfig` via `config::load_launcher_config` (`config.rs:592`) → `config.json`.
2. **Per-game overrides**: `LauncherConfig.game_configs[app_id]` (`GameConfig`, `config.rs:34`).
3. **Per-game user launch settings**: `UserAppConfig` via `config::load_user_configs` (`config.rs:1055`) → `user_apps.json`.
4. Both are bundled into `LaunchContext` (`runner.rs:8`) and consumed by the selected `Runner`.

### Proton / runner settings that matter
| Setting | Location | Role |
| --- | --- | --- |
| `proton_version` | `LauncherConfig` (`config.rs:140`) | Global Proton default. |
| `forced_proton_version` | `GameConfig` (`config.rs:35`) | Per-game Proton pin (overrides global). |
| `platform_preference` | `GameConfig` (`config.rs:36`) | Force windows/linux. |
| `runner` (`GameRunner`) | `GameConfig` (`config.rs:41`, enum `:78`) | **Per-game backend selector: the field a umu runner extends.** |
| `steam_prefix_mode`, `use_shared_compat_data`, `steam_runtime_runner` | `LauncherConfig` | Prefix/runtime wiring consumed by WineTkg. |
| `prefix_dir` | `GameConfig` (`config.rs:61`) | Custom compatdata folder; replaces the library's `compatdata/<appid>` for this game. |
| `luxtorpeda_enabled` / `luxtorpeda_path` | `LauncherConfig` | Precedent for a plugin-style optional runner (master toggle + external-install path). |

### Environment / launch-option config
- `UserAppConfig.launch_options` (`models.rs:125`): parsed and applied by `UserLaunchOptionsStage` (`src/launch/stages/user_launch_options.rs`).
- `UserAppConfig.env_variables` (`models.rs:126`): merged into the launch env.
- `UserAppConfig.graphics_layers` (`models.rs:134`): DXVK/VKD3D/NVAPI wiring, which umu/Proton bundles itself, so a umu runner may want to defer to umu rather than re-applying them.
- `UserAppConfig.steam_runtime_policy` (`models.rs:128`): note umu manages its own Steam Linux Runtime, so this likely becomes a no-op or override under a umu runner.

### Where a umu runner would slot in
1. **Add a runner implementation** alongside `wine_tkg/` / `luxtorpeda.rs` in `src/launch/runners/` implementing the `Runner` trait (`runner.rs:94`). umu would set `WINEPREFIX`/`GAMEID`/`PROTONPATH`/`STORE` env and invoke the `umu-run` binary in `build_command`/`build_env`.
2. **Wire selection** in `src/launch/stages/resolve_components.rs:389`, where the runner decision tree picks Luxtorpeda → Native → WineTkg. `GameRunner::Umu` (with `umu_enabled`, or a one-off `--umu`) is checked here (`wants_umu`): it keeps the normal Proton/Wine runner and resolves the `umu-run` entry point for it.

### Where new umu config fields would live
- **Per-game backend choice**: add a variant to `GameRunner` (`config.rs:78`), e.g. `Umu`. It serializes lowercase and is `#[serde(default)]` on `GameConfig.runner`, so old configs keep loading.
- **Global umu options** (mirroring the luxtorpeda pattern): add fields to `LauncherConfig` (`config.rs:138`) such as `umu_enabled: bool` and `umu_path: Option<String>` / `umu_proton_path`, each `#[serde(default)]` and defaulted in `LauncherConfig::default()` (`config.rs:292`). The luxtorpeda fields (`config.rs:160`–`146`) are the exact template: a master enable toggle plus an optional external-install path.
- **Per-game umu knobs** (e.g. a umu-specific `GAMEID`/`STORE` or extra env): extend `GameConfig` (`config.rs:34`) or reuse `UserAppConfig.env_variables` (`models.rs:126`).
- No on-disk migration is needed: every new field is additive and `#[serde(default)]`-guarded, exactly as `runner` and `luxtorpeda_enabled` were (see compatibility tests, `src/core/config/tests/round_trip.rs`).
