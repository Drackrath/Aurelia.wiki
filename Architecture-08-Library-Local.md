# 08. Library, Local Install Scanning & CM Server List

This page documents the modules that build Aurelia's view of a user's Steam
games and the connection endpoints used to reach Steam, plus the local collections
store and the depot browser:

| Module | File | Responsibility |
| --- | --- | --- |
| Library abstraction | `src/library/mod.rs` | Merge the *owned* (account-licensed) library with what is *installed on disk*, produce the data behind `aurelia list`, and filter Steam tooling. |
| Local owned-library fallback | `src/library/local_library.rs` | Discover owned games from the **Steam client's own on-disk caches** when Aurelia has no network session. |
| CM server list | `src/web/cm_list.rs` | Resolve the list of Steam **Connection Manager** (CM) endpoints to dial for the binary Steam protocol. |
| Appmanifest parsing | `src/core/acf.rs` | One-pass parser for `appmanifest_*.acf` fields, the `InstalledDepots` map and the `BetaKey` rewrite, shared by the library scanner and `steam_client` (see [§2.6](#26-coreacfrs-appmanifest-parsing)). |
| Library collections | `src/library/collections.rs` | Local working copy of Steam library collections and its pull/push sync (see [§7](#7-librarycollectionsrs-local-collections-store)). |
| Depot browser | `src/library/depot_browser.rs` | Offline helpers behind `depots files` / `depots download`: manifest rows, manifest selection, confined single-file placement (see [§8](#8-librarydepot_browserrs-depot-browser)). |

> Note on naming: `library/mod.rs` contains *both* the higher-level merge/filter logic
> **and** the on-disk appmanifest/`libraryfolders.vdf` scanner. `local_library.rs`,
> despite the name, is the *owned-library-from-local-Steam-caches* fallback, not the
> installed-game scanner. See [§3](#3-local_libraryrs-owned-library-from-local-steam-caches).

---

## 1. Purpose & Role

There are two distinct "sources of truth" for a Steam library, and Aurelia reconciles them:

1. **Owned library (account licenses).** The full set of games a Steam account is
   licensed to play. Normally fetched over the network (`fetch_owned_games`, requires
   `aurelia login`). When there is no session, the cached list from the last fetch is
   used, and if there is none it is reconstructed from the local Steam client caches by
   `local_library.rs` (`load_library`, `src/app/commands/common.rs:178`).
2. **Installed games (bytes on disk).** What is actually downloaded into a Steam
   library folder, discovered by scanning `appmanifest_*.acf` files. This lives in
   `library/mod.rs` (`scan_*` functions).

`build_game_library` is the join point: it takes an owned list plus an installed map and
emits a single `GameLibrary` of `LibraryGame` rows that drive `aurelia list`. Tooling
(Proton, runtimes, redistributables) is filtered out of both sides.

```
network/cache owned games ─┐
                           ├─► build_game_library ─► GameLibrary { Vec<LibraryGame> }
on-disk appmanifest scan ──┘        (src/library/mod.rs:827)
```

---

## 2. `library/mod.rs`: Library Abstraction, Merge, Filter & On-Disk Scanner

### 2.1 Tooling filter (online/identity heuristics)

Steam installs runtimes/redistributables/Proton as "apps" that should never appear as
launchable titles. They are hidden two ways:

| Mechanism | Definition | Used by |
| --- | --- | --- |
| App-id deny-list | `IGNORED_STEAM_APP_IDS`: `src/library/mod.rs:20` (e.g. `228980` redistributables, `1493710` Proton Experimental, the Steam Linux Runtime ids, and `1826330`/`1161040`, the Proton EasyAntiCheat and BattlEye runtimes) | `is_ignored_steam_app` |
| Name-prefix deny-list | `IGNORED_STEAM_APP_NAME_PREFIXES`: `src/library/mod.rs:35` (`"Steam Linux Runtime"`, `"Proton"`, `"Steamworks Common Redistributables"`) | `is_ignored_steam_app` |

`is_ignored_steam_app(app_id, name)` (`src/library/mod.rs:43`) returns `true` if either
the id is in the deny-list or the (left-trimmed) name starts with a deny prefix. It
mirrors Heroic's `ignoredSteamAppIds`/`ignoredSteamAppNamePrefixes`. Tests in
`src/library/tests/folders.rs` confirm "The Protonist" (a real game) is **not** filtered.

### 2.2 Building the merged library: `build_game_library`

`build_game_library(owned, installed_info, steam_id)` → `GameLibrary`
(`src/library/mod.rs:827`).

Two passes:

1. **Owned pass**: for each `OwnedGame` (skipping tooling), look up its
   `InstalledAppInfo` in the installed map. `is_installed` = whether an install path was
   found. `install_path`, `active_branch`, `from_windows_steam` and `size_on_disk` come
   from the manifest if installed. These rows are marked `is_owned = true`.
2. **Installed-only pass**: any app id present on disk but absent from the owned set is
   *not licensed to this account*. Marked `is_owned = false`. If its manifest
   `LastOwner` differs from the logged-in `steam_id`, it is flagged
   `is_family_shared = true`. When the owner cannot be determined (not logged in, or no
   `LastOwner`), Family Sharing is **not** guessed, which avoids false positives.

An `owned_app_ids: HashSet` lets the second pass skip already-emitted ids in O(1). The
result is sorted by name.

`online_required` and `platform` are left `None` here, and `steam_config_mismatch` /
`update_queued` are `false`. `online_required` is populated later on demand (see
[§2.3](#23-online-required-heuristic)). `list` fills `platform` for installed games by a
bounded breadth-first walk of the install dir (`detect_installed_platform`,
`src/app/commands/library.rs:101`): an `.app` bundle's `Contents/Info.plist` means `macos`
(since v0.4.0), a `.exe` means `windows`, neither means `linux`.

**Installed size.** `size_on_disk` is `Some(SizeOnDisk)` from the appmanifest for an
installed game and `None` for one that is not installed. `LibraryGame` is serialized as
is, so `aurelia list --json` reports it as `size_on_disk` (bytes, or `null`).

### 2.3 Online-required heuristic

`build_game_library` does not compute it. `online_required` is filled by
`aurelia list --online` (`cmd_list`, `src/app/commands/library.rs:288-309`), which calls
`client.fetch_online_required(app_id)` (`src/steam_client/library.rs:276`) →
`steam_client::category_online_required` (`src/steam_client/categories.rs:58`): a game is
"online required" when it has online multiplayer/MMO/online-co-op categories **and** no
single-player category. Requires an authenticated, online session. Otherwise the column
is left unknown.

### 2.4 On-disk install scanner (also in `library/mod.rs`)

This is the *installed games* side. Entry points:

| Function | File:line | Returns |
| --- | --- | --- |
| `scan_installed_app_info` | `src/library/mod.rs:77` | `HashMap<u32, InstalledAppInfo>`: one live copy per app |
| `scan_library_info` | `src/library/mod.rs:181` | the same, for one root + the libraries it registers |
| `scan_libraries_all` | `src/library/mod.rs:296` | `HashMap<u32, Vec<InstalledAppInfo>>`: every copy, duplicates included |
| `find_duplicate_installs` | `src/library/mod.rs:135` | `Vec<DuplicateInstall>`: apps installed in more than one library |
| `all_library_roots` | `src/library/mod.rs:545` | every discoverable library root |
| `steam_root_candidates` | `src/library/mod.rs:564` | every standard Steam data root that exists |

**Steam data roots** (`steam_data_roots`, `src/library/mod.rs:167`): the configured
`LauncherConfig.steam_library_path` if it contains `steamapps` (or `Steam/steamapps`),
plus **every** existing `steam_root_candidates()` entry, not just the first: on Linux
`~/.steam/steam`, `~/.steam/root`, `~/.local/share/Steam`, `~/.steam/debian-installation`,
the Flatpak (`~/.var/app/com.valvesoftware.Steam/...`) and Snap (`~/snap/steam/common/...`)
roots, `~/Library/Application Support/Steam`, and `$XDG_DATA_HOME/Steam`; on Windows
`%PROGRAMFILES(X86)%\Steam`, `%PROGRAMFILES%\Steam` and `C:\Program Files (x86)\Steam`.
A machine can carry a stale native `~/.steam` next to the Flatpak install that holds the
real library, so all of them are scanned.

**Library-folder enumeration** (`expand_library_roots`, `src/library/mod.rs:189`): starts
with the roots, then adds:
- folders listed in both `steamapps/libraryfolders.vdf` and `config/libraryfolders.vdf`
  of each root (`libraryfolders_vdf_paths`, `parse_library_folders`, `src/library/mod.rs:619`),
- a probe of all mounted volumes via `discover_drive_libraries` (`src/library/mod.rs:385`).
  A library is recognised structurally (a directory with a `steamapps/` subdirectory),
  not by folder name, down to `MAX_PROBE_DEPTH` = 2 levels below each volume root.

Paths are canonicalised before the sort/dedupe, so `~/.steam/root` and `~/.steam/steam`
(symlinks into `~/.local/share/Steam`) don't make one library count three times. On
Windows `canonicalize` returns verbatim paths (`\\?\C:\...`, `\\?\UNC\server\share`);
`strip_verbatim_prefix` (`src/library/mod.rs:236`) turns the drive-letter and UNC forms
back into plain paths so they compare equal to Steam's and the user's spelling, and
leaves a `\\?\Volume{GUID}\...` path alone. For
each library every `appmanifest_*.acf` (`is_app_manifest`, `src/library/mod.rs:611`) is
parsed. An unreadable library is skipped with a warning.

**Duplicate installs.** When one app has manifests in several libraries,
`scan_libraries` keeps the live copy (`pick_live_copy`): highest `LastUpdated`, then
highest `buildid`, else the first in sorted order. `find_duplicate_installs` reports the
others as stale copies.

**`libraryfolders.vdf` parsing** (`library_folder_paths`, `src/library/mod.rs:646`): a
hand-rolled line scanner, because the earlier `#[serde(untagged)]` enum matched neither
form on real files. It accepts the **legacy** `"<n>" "<path>"` form (numeric key directly
in the `libraryfolders` block) and the **modern** `"<n>" { "path" "..." }` form (only a
`path` key whose parent block has a numeric key, so the sibling `apps` block is ignored).
Values are VDF-unescaped (`unescape_vdf`), so `D:\\SteamLibrary` becomes `D:\SteamLibrary`.

**appmanifest parsing** (`parse_app_manifest_info`, `src/library/mod.rs:780`): delegates to
`crate::core::acf::parse_app_manifest` for `appid`, `installdir`, `name`, `LastOwner`,
`StateFlags`, `LastUpdated`, `buildid`, `SizeOnDisk` and the `BetaKey` → `active_branch`
(see [§2.6](#26-coreacfrs-appmanifest-parsing)). Rules:
- **Installed gate**: only counted installed if the manifest is fully installed
  (`fully_installed()`, `StateFlags & 4`), which prevents a cancelled partial download
  (StateUpdateRequired only) from reporting as installed.
- **Install path** = `<manifest dir>/common/<installdir>`, or since v0.4.0
  `<manifest dir>/music/<installdir>` when only that exists, where Steam puts soundtracks
  (`resolve_install_dir`, `src/library/mod.rs:737`; `is_music_install`, `:749`, lets `list`
  report such an install as `Soundtrack`). If neither folder exists,
  `probe_install_dir_by_appid` (`src/library/mod.rs:762`) looks for a folder under
  `common/` whose `steam_appid.txt` holds the app id.

If `windows_steam_discovery_enabled` is set, `scan_installed_app_info` also scans the
Windows-Steam install inside the master wine prefix at
`drive_c/Program Files (x86)/Steam`, marks those entries `from_windows_steam`, and
**prefers** the native Linux install on duplicates (`installed.entry(app_id).or_insert(info)`).

### 2.5 Key types in `library/mod.rs`

| Type | File:line | Notes |
| --- | --- | --- |
| `InstalledAppInfo` | `src/library/mod.rs:54` | `install_path`, `active_branch`, `name`, `last_owner` (SteamID64 of the install's owner, which differs from the logged-in user for Family-Shared), `from_windows_steam`, `manifest_path`, `last_updated`, `build_id`, `size_on_disk` (`SizeOnDisk` from the appmanifest). |
| `DuplicateInstall` | `src/library/mod.rs:122` | `app_id`, `name`, the `live` copy and the `stale` ones, newest first. |

### 2.6 `core/acf.rs`: appmanifest parsing

All appmanifest (`.acf`) text parsing lives in `src/core/acf.rs`, so the library scanner
and the `steam_client` install/update/language/move code read a manifest the same way.

| Item | Line | Role |
| --- | --- | --- |
| `AppManifest` | `:7` | `app_id`, `install_dir`, `name`, `last_owner` (`None` when absent or `0`), `state_flags`, `last_updated`, `build_id`, `active_branch` (default `public`), `size_on_disk` (0 when absent) |
| `fully_installed` / `update_pending` / `display_name` | `:25`, `:30`, `:35` | `StateFlags & 4`, `StateFlags & 2`, trimmed non-empty `name` |
| `parse_app_manifest` | `:42` | One pass over the lines. Top-level keys are matched case-insensitively; `BetaKey` is taken only inside `UserConfig`. An `installdir` that is not one plain directory name (`is_safe_dir_name`) is ignored with a warning, so a manifest can't point outside `steamapps/common` |
| `installed_depots` | `:106` | The `InstalledDepots` block as a depot id → manifest id map |
| `rewrite_branch` | `:147` | Returns the manifest text with `UserConfig/BetaKey` set to a branch (replaced in place, or added before the block closes) |
| `extract_quoted_values` | `:200` | The double-quoted values of one VDF/ACF line, in order. Also used by the `libraryfolders.vdf`, `localconfig.vdf`, PICS and workshop-manifest line parsers |

The module only parses and rewrites text. Writing a manifest back is done by the
callers in `steam_client` through `core::atomic::write_atomic`, so an interrupted write
leaves the previous appmanifest, `libraryfolders.vdf` or workshop manifest instead of a
truncated one (see [15](Architecture-15-Utils-and-Misc)). Tests: `src/core/acf/tests/manifest.rs`.

---

## 3. `local_library.rs`: Owned Library from Local Steam Caches

Purpose (module doc, `src/library/local_library.rs:1`): when Aurelia has **no session /
is offline** and no cached library, reconstruct the full *owned* library by reading the
Steam client's local caches, with no network and no `aurelia login` required. On Linux
the desktop Steam client is almost always signed in and keeps the whole library cached
on disk.

### 3.1 Data sources

| Source | Path | Used for |
| --- | --- | --- |
| `appinfo.vdf` (binary) | `appcache/appinfo.vdf` | resolve app `name` + `type`, keep only `type == "game"`. |
| `localconfig.vdf` (text) | `userdata/<id3>/config/localconfig.vdf` | candidate app ids + `Playtime` (minutes). |
| `librarycache/` | `appcache/librarycache/<appid>/` | broaden candidate set (Steam pre-fetches owned-title art). |
| `loginusers.vdf` (text) | `config/loginusers.vdf` | find the `MostRecent` signed-in account. |

### 3.2 Flow

`discover_local_owned_games()` (`src/library/local_library.rs:41`) → `discover_from_root`
(`:49`). Never errors, and returns empty on missing/unreadable caches so callers use it
as best-effort.

1. `steam_install_root()` (`:33`): `detect_steam_path()` filtered to a dir that actually
   has an `appcache/` (the *install* root, not an arbitrary library folder).
   `detect_steam_path` picks the Steam root signed in most recently (see
   [02](Architecture-02-Config-and-Models)).
2. `read_local_playtime` (`:98`) → `locate_localconfig` (`:110`): prefer the `MostRecent`
   user (`most_recent_account_id`, `:136`), else any `localconfig.vdf`. The 32-bit
   account id (`userdata/<id>`) is the SteamID64 minus `STEAMID64_BASE`
   (`76561197960265728`, `:28`, `account_id_from_id64`).
3. Candidate set = playtime keys ∪ `read_librarycache_appids` (`:171`).
4. `parse_appinfo` (`:248`) resolves names/types. Keep only `type == "game"`. Emits
   `OwnedGame` with playtime (defaulting to `0`), sorted case-insensitively by name.

### 3.3 Parsers

- **Text VDF**: `parse_localconfig_apps` (`:191`) walks brace depth, treating any direct
  child key of an `apps` object as an app id and capturing `Playtime`. Lines are
  tokenized by the shared `extract_quoted_values` (`crate::core::acf`).
- **Binary `appinfo.vdf`**: `parse_appinfo` (`:248`) supports container versions
  `0x27`/`0x28`/`0x29`. `0x28` adds a per-record VDF sha1. `0x29` interns keys in a
  trailing **string table** (`parse_string_table`, `:308`). Each app record is
  length-prefixed. `walk_object` (`:336`) recursively reads the binary KV tree and pulls
  `name`/`type` only when directly inside a `common` object (`parse_app_common`, `:319`).
  Robust: malformed records are skipped, unknown header → empty map. Tests live in
  `src/library/local_library/tests/localconfig.rs`.

> `local_library.rs` does **not** know install paths. It only reconstructs the *owned*
> set. Install paths come from the appmanifest scan in `library/mod.rs`.

---

## 4. `cm_list.rs`: Steam Connection Manager (CM) Server List

This is **not** a game list. It resolves the **CM (Connection Manager)** endpoints, i.e.
the TCP servers that speak Steam's binary protocol, which the Steam client
(`steam_client`) dials to authenticate and fetch data.

| Item | File:line | Notes |
| --- | --- | --- |
| `get_cm_endpoints()` | `src/web/cm_list.rs:24` | Public entry. Tries the dynamic list and falls back to hard-coded on failure/empty. |
| `fetch_dynamic_cm_list()` | `src/web/cm_list.rs:31` | GETs `ISteamDirectory/GetCMListForConnect/v1/?cellid=0&maxcount=20`, parses the `response.serverlist` of `"ip:port"` strings into `SocketAddr`. |
| `fallback_cm_endpoints()` | `src/web/cm_list.rs:49` | Parses `DEFAULT_CM_ENDPOINTS` (`src/web/cm_list.rs:5`, five `:27017` IPs). |
| `CmListResponseEnvelope` / `CmListResponse` | `src/web/cm_list.rs:14`, `:19` | serde shapes for the Steam Directory JSON. |

Consumer: `src/steam_client/client.rs:328` calls `get_cm_endpoints().await` to obtain the
TCP server pool before connecting.

---

## 5. Key Types & Cross-Module Interactions

### 5.1 Shared models (`src/core/models.rs`)

| Type | File:line | Role |
| --- | --- | --- |
| `OwnedGame` | `src/core/models.rs:163` | account-licensed game (network or local-cache derived). |
| `LibraryGame` | `src/core/models.rs:178` | rich `list` row: `is_installed`, `install_path`, `update_available`, `steam_config_mismatch`, `update_queued`, `is_owned`, `is_family_shared`, `active_branch`, `online_required`, `platform`, `from_windows_steam`, `size_on_disk`. |
| `GameLibrary` | `src/core/models.rs:232` | `{ games: Vec<LibraryGame> }`. |

### 5.2 Call graph

```
aurelia list  (src/app/commands/library.rs, load_library in src/app/commands/common.rs:178)
   owned  = fetch_owned_games (network)  OR  load_library_cache  OR  local_library::discover_local_owned_games
   inst   = library::scan_installed_app_info
   library::build_game_library(owned, inst, steam_id) ─► GameLibrary
   merge_family_shared (src/app/commands/common.rs:310)
   [--online] fetch_online_required → category_online_required fills online_required

steam_client / manage / manifests
   library::all_library_roots          (src/steam_client/mod.rs:249, manage.rs:208, manifests.rs:51)

core::paths / core::runner (prefix + Proton runner lookup)
   library::steam_root_candidates, library::library_folder_paths  (game_library_root_in, runner_library_roots)

steam_client::client
   cm_list::get_cm_endpoints           (src/steam_client/client.rs:328)
```

---

## 6. Launch-Relevant Notes (for a future `umu-launcher` integration)

A launch needs two paths: the **install directory** (game files / exe cwd) and the
**prefix location** (the wine/Proton prefix umu's `WINEPREFIX`/`GAMEID` points at).
Both are already resolvable in this codebase:

### 6.1 Install directory

Resolved by the appmanifest scan in `library/mod.rs`:

- Source of truth: `parse_app_manifest_info` builds
  `install_path = <manifest dir>/common/<installdir>` (or `music/`, `resolve_install_dir`;
  `src/library/mod.rs:780`), surfaced as
  `InstalledAppInfo.install_path` (`src/library/mod.rs:55`) and copied onto
  `LibraryGame.install_path` by `build_game_library`.
- For a given app id, look it up in `scan_installed_app_info` or read
  `LibraryGame.install_path` directly. The launch pipeline already does this:
  `PipelineContext.resolved_install_dir` (`src/launch/context.rs:112`) is set from
  `app.install_path` in `preflight` (`src/launch/stages/preflight.rs:101`, `:120`), and
  `resolve_components`/`resolve_dll_providers` join the exe onto it through
  `LaunchInfo::command` (`NativeRunner::build_command`,
  `src/launch/stages/resolve_components.rs:40-96`, over `LaunchContext::install_dir`,
  `src/launch/runners/runner.rs:48`; `src/launch/stages/resolve_dll_providers.rs:23-35`). A
  missing install path is a `LaunchErrorKind::GameData` ("Install path missing").
- Note the install path can live on **any** library root, not just the main Steam dir
  (multiple `steamapps` roots via `libraryfolders.vdf` + drive probing). Always derive it
  from the scanned manifest, never assume `~/.steam/steam/steamapps/common`.

### 6.2 Prefix location (compatdata)

Prefix resolution is **not** in these modules. It is `paths::steam_wineprefix_for_game` /
`wineprefix_for_game` (`src/core/paths.rs:50`, `:59`):

- **Custom prefix**: a game with `GameConfig.prefix_dir` (`config game --prefix DIR`)
  always uses `<DIR>/pfx`, and `<DIR>` itself is its compatdata dir
  (`game_compat_data_dir`). The rules below apply only without one.
- **Per-game prefix** (`SteamPrefixMode::PerGame` / `use_shared_compat_data`):
  `<game library>/steamapps/compatdata/<app_id>/pfx` via `proton_compat_prefix` →
  `game_compat_data_dir` (`src/core/paths.rs:90`, `:99`). The library is the one
  holding the game's appmanifest (`game_library_root`: the install path's library first,
  then a search of the configured library, Steam roots and `libraryfolders.vdf` paths,
  else `steam_library_path`; `game_library_root`, `src/core/paths.rs:170`). If the
  game's library is not the configured one and an older prefix still sits in the
  configured library's `compatdata`, a warning says to move it there to keep saves. This is the standard Steam/Proton layout and the natural
  `WINEPREFIX` for umu (umu typically manages `compatdata/<id>/pfx`). Since v0.4.0 a game
  library that can't hold symlinks (exFAT, FAT; probed once per folder by
  `fsutil::supports_symlinks`) keeps the prefix in the configured library instead, when that
  one can (`game_prefix_library` / `prefix_library_root`, `src/core/paths.rs:144`, `:131`), with
  a one-time warning.
- **Shared/master prefix**: `resolve_master_wineprefix()` (`src/core/steam_host.rs:737`), backed by
  `get_master_steam_config().wine_prefix` (`src/core/steam_host.rs:680`).

The prefix path is selected per app from `LauncherConfig` (custom prefix) and
`UserConfigStore` (steam-runtime policy + prefix mode). The launch pipeline calls
`wineprefix_for_game` in `prepare_prefix` (`src/launch/stages/prepare_prefix.rs:33`).

### 6.3 Branch / owner signals umu should respect

- `active_branch` (`InstalledAppInfo.active_branch`, from manifest `BetaKey`), if a launch
  must match the installed beta branch.
- `last_owner` / `is_family_shared` (`src/library/mod.rs:60`, `build_game_library`): a Family-Shared install
  is owned by a *different* SteamID64, which is relevant if umu/Proton needs the licensing account.

### 6.4 Suggested umu wiring (summary)

| umu input | Where to get it |
| --- | --- |
| `STORE=steam`, game files / exe cwd | `LibraryGame.install_path` ← `scan_installed_app_info` (`src/library/mod.rs:77`) |
| `WINEPREFIX` | `paths::steam_wineprefix_for_game` (`src/core/paths.rs:50`): `<prefix_dir>/pfx` for a custom prefix, else `compatdata/<app_id>/pfx` in the game's own library in per-game mode |
| `GAMEID` / app id | `LibraryGame.app_id` |
| native vs Proton decision | `LibraryGame.platform` (`src/core/models.rs:217`) |

---

## 7. `library/collections.rs`: Local Collections Store

Steam keeps library collections in the CloudConfigStore `user-collections` namespace,
one `user-collections.<id>` entry per collection. Aurelia edits a local working copy,
`config_dir()/collections.json` (`CollectionsStore`, `src/library/collections.rs:151`),
offline, and only `pull`/`push`/`sync` talk to Steam (`download_collections` /
`upload_collections` in `src/steam_client/collections.rs`).

| Item | Line | Role |
| --- | --- | --- |
| `Collection` | `:48` | `id`, `name`, `added`/`removed` app ids, opaque `filter_spec` (dynamic), `deleted` tombstone, and `pending`: app ids edited locally since the last push |
| `CollectionsStore` | `:151` | `namespace_version`, `collections`, `format` (`STORE_FORMAT` = 1; 0 predates `pending`) and `synced` (set after any pull or push) |
| `CollectionsStore::edit` | `:207` | Load, apply a closure, save, under the process-wide `STORE_LOCK`. Every offline command (`create`/`delete`/`rename`/`add`/`remove`) goes through it; it is never held across a network call |
| `set_membership` | `:337` | Shared body of `add`/`remove`: moves ids between `added`/`removed` and records them in `pending`. A missing built-in (`favorite`/`hidden`) is created on first use (`resolve_or_create_builtin`) |
| `has_remote_baseline` / `check_push_allowed` | `:374`, `:384` | A store counts as synced if `synced` is set or `namespace_version > 0`. A push from a never-pulled store is refused unless `force` |
| `pending_deletions` | `:379` | Number of tombstoned collections, shown as a warning in the push/sync confirmation (`cloud_write_prompt`, `src/app/commands/common.rs`) |
| `pull` / `push` / `sync` | `:502`, `:516`, `:550` | Return the saved store instead of mutating a caller's copy |

**Pull** (`apply_remote`, `:395`): remote wins for `name`/`filter_spec` and for every app
id that is not pending. For a pending id the local `added`/`removed` state is kept, so an
offline edit survives a pull until it is pushed. A legacy store (`format < 1`) first gets
its pending set seeded from local explicit entries that differ from the remote
(`seed_pending`). The pull then sets `namespace_version`, `format` and `synced`.

**Push** (`push(client, force)`): loads the store under the lock, checks
`check_push_allowed(force)`, snapshots every pending id with its current membership
(`push_snapshot`), and uploads. A version conflict becomes "Steam has newer collections;
run `aurelia collections pull` first" (`upload_error`). Afterwards the store is
**reloaded** under `edit` and `finish_push` clears only the pending entries whose state
still matches the snapshot, so edits made during the upload stay pending. Pushed
tombstones are dropped. `sync` is `pull` then `push(client, false)`, since the pull just
set the baseline. `collections push --force` (`src/app/cli/library.rs`) passes `force` through
`cmd_collections_push`, which also checks the guard before asking for confirmation.


---

## 8. `library/depot_browser.rs`: Depot Browser

Offline helpers behind `aurelia depots files` and `aurelia depots download`
(`src/app/commands/depot.rs`). The network side is `SteamClient::depot_manifest_files`,
`fetch_manifest_files` and `download_depot_file` in `src/steam_client/depot_files.rs`;
this module has no Steam calls, so its logic is unit-tested without a connection
(`src/library/depot_browser/tests/entries.rs`, `place.rs`).

| Item | Line | Role |
| --- | --- | --- |
| `ManifestFileEntry` / `EntryKind` | `:28`, `:20` | One manifest row: `filename`, `kind` (`file` / `directory` / `symlink`), `size`, content `sha1` (empty for directories), `chunks`, `executable`, `link_target` |
| `RawEntry` / `entries` | `:44`, `:85` | Raw manifest fields → rows sorted by name, without the depot root entry |
| `total_size` / `glob_match` | `:96`, `:105` | Sum of the regular files; case-insensitive `*` / `?` filter (`depots files --filter`) |
| `ManifestRef` / `pick_manifest` | `:131`, `:156` | `--manifest <id>`, else `--branch`, else `public`; resolved against the depot's manifests, with the available branches in the error |
| `DepotFileDownload` / `DownloadedFile` | `:189`, `:203` | Request and result of a single-file download |
| `normalize_request` / `ensure_file` / `download_target` | `:210`, `:226`, `:235` | Request path in manifest form; only regular files; the confined target path |
| `check_dest` / `create_part` / `place` | `:279`, `:293`, `:341` | Refuse an existing target unless `--force`; fresh `.part` file; SHA-1 check, then move into place |

**Shared depots.** `depot_files.rs` resolves the depot through `depots::resolve_depot`
and reads it through `source_app(depot_id)`, the app that owns the depot, so a depot
shared from another app is listed and downloaded with the owner's key and manifest
request code.

**CDN servers.** Content servers from `get_content_servers` (HTTPS hosts preferred) are
split into pools of `HOST_POOL_SIZE` (`host_pools`, `src/steam_client/content.rs:67`).
Each pool gets a `CDNClient::with_servers` built by `cdn_servers`, with a CDN auth token
requested only for hosts of type `CDN`. If a pool fails on the network side the next one
is tried (`PoolRun`); a local error stops the run.

**Output confinement.** `download_target` never points outside the output directory: the
depot path must pass `safe_relative_path` (no `..`, root or drive prefix, no NUL;
`src/core/paths.rs:19`), only its file name is used, the output dir is created and
canonicalised, and the joined target must still resolve inside it (`resolves_within`,
`src/core/paths.rs:36`, which checks the nearest existing ancestor so a symlinked
subdirectory can't escape). The download goes to `<name>.part`, created with
`create_new` so it is never written through a planted link, and `place` moves it to the
target only after the SHA-1 matches the manifest (a mismatch is a `ChecksumMismatch`,
which makes the caller try another pool).
