# Steam Content Download / Install Subsystem

> Scope: how Aurelia downloads, installs, updates, verifies, moves and uninstalls Steam
> games, and how the resulting on-disk layout is recorded so the launch pipeline (and a
> future `umu-launcher` integration) can find and run the right executable.
>
> Primary source files:
> - `src/steam_client/content.rs`: content servers, manifest request codes, CDN auth, depot keys, depot listing, size estimation, launch-option/achievement reads.
> - `src/steam_client/install.rs`: platform/branch detection and the install download pipeline.
> - `src/steam_client/manifests.rs`: appmanifest path/dir resolution, `appmanifest.acf` writing, DLC state.
> - `src/steam_client/manage.rs`: uninstall / move / relink / import, availability checks, branch switching.
>
> The actual byte-level CDN transfer lives in the vendored `steam-cdn` crate
> (`vendor/steam-cdn/`), driven from `install.rs`.

---

## 1. Purpose & role

This subsystem is the content-management half of the `SteamClient` (the struct itself lives
in `src/steam_client.rs:323`, with the submodules declared at `src/steam_client.rs:337-342`).
It is responsible for everything that touches game content on disk:

| Operation | Entry point | File |
|-----------|-------------|------|
| Install / download a game (or DLC) | `install_game` | `src/steam_client/install.rs:165` |
| Download one depot | `download_depot_to` / `download_depot_to_with_hosts` | `src/steam_client/install.rs:670` / `:712` |
| Estimate download/disk size | `estimate_install_size` | `src/steam_client/content.rs:210` |
| Uninstall | `uninstall_game` | `src/steam_client/manage.rs:54` |
| Move to another library | `move_install` | `src/steam_client/manage.rs:108` |
| Relink (update records, files already moved) | `relink_install` | `src/steam_client/manage.rs:282` |
| Import existing on-disk files | `import_install` | `src/steam_client/manage.rs:325` |
| Switch branch | `update_app_branch` | `src/steam_client/manage.rs:38` |
| Check if installed & present | `is_game_available` | `src/steam_client/manage.rs:262` |
| Enable / disable DLC | `set_dlc_enabled` / `enable_dlc_in_appmanifest` | `src/steam_client/manage.rs:465` / `manifests.rs:398` |

All write operations also keep Steam's own bookkeeping files (`appmanifest_<appid>.acf`,
`libraryfolders.vdf`) in sync so the desktop Steam client recognises Aurelia's installs as
its own and does not re-download over them.

---

## 2. The install pipeline

`install_game` (`src/steam_client/install.rs:165`) prepares the install, then spawns a
detached `tokio` task (`src/steam_client/install.rs:229`) that drives the download in the
background. Progress is delivered two ways simultaneously:

- A `tokio::sync::mpsc` channel `Receiver<DownloadProgress>` returned to the caller
  (`src/steam_client/install.rs:225`).
- A shared `Arc<RwLock<DownloadState>>` (`src/models.rs`) passed in by the caller, updated
  by the per-chunk callbacks. A 250 ms ticker task (`src/steam_client/install.rs:453`) reads
  that state and forwards `DownloadProgress` events over the channel.

### Pre-flight (synchronous, before the task spawns)

1. Load config and library root: `load_launcher_config().await` → `cfg.steam_library_path`
   (`src/steam_client/install.rs:179-180`).
2. Resolve display name + PICS `installdir` via `resolve_install_game_info`
   (`src/steam_client/install.rs:181`, defined `manifests.rs:272`), falling back to a
   sanitised name (`sanitize_install_dir`) when PICS has none.
3. DLC routing (`src/steam_client/install.rs:187-220`): `resolve_dlc_parent` (`manifests.rs:209`)
   decides whether `appid` is DLC. If so, content is targeted at the **base game's**
   `steamapps/common/<base installdir>` and registered in the **base game's** manifest, and
   the base game must already be installed or the install bails.
4. `std::fs::create_dir_all(&install_dir)` (`src/steam_client/install.rs:222`).

### The 4-phase download pipeline

Once spawned, the task fetches/uses the cached PICS appinfo VDF, selects depots, then for
each depot runs the four CDN phases. Phases 1–3 below are Aurelia-side orchestration in
`download_depot_to_with_hosts` (`src/steam_client/install.rs:712`). The chunk phase descends
into the `steam-cdn` crate.

#### Phase 0: Depot selection (manifest → selections)

Parse the PICS appinfo (`parse_pics_product_info` + `find_vdf_in_pics`,
`src/steam_client/install.rs:290-293`), locate the `depots` object, and for each numeric
depot key build a `ManifestSelection { app_id, depot_id, manifest_id }`
(`src/steam_client/install.rs:363`). Filters applied:

- **Platform**: `should_keep_depot(oslist, platform)` (`src/steam_client/install.rs:325`).
- **Language**: only `english`/empty (`src/steam_client/install.rs:329-338`).
- **Explicit filter**: optional `filter_depots` allow-list (`src/steam_client/install.rs:342`).

`build_id` is read from `depots → branches → public → buildid`
(`src/steam_client/install.rs:307`) and `grand_total_bytes` accumulated from each depot's
`manifests.public.size` (`:351`). Before any bytes transfer, an **"update required"**
appmanifest (StateFlags=2) is written via `write_appmanifest`
(`src/steam_client/install.rs:430`) so Steam sees the app as *installing*, not missing
(skipped for DLC, `:429`).

#### Phase 1: Manifest (per app, then per depot)

- Content servers are fetched **once** for all depots: `get_content_servers(cell_id)`
  (`src/steam_client/install.rs:506`, defined `content.rs:60`). It filters the
  `ContentServerDirectory.GetServersForSteamPipe` response to `SteamCache`/`CDN` hosts.
- Per depot, the **manifest request code** is obtained:
  `get_manifest_request_code` (`src/steam_client/install.rs:734`, defined `content.rs:85`).
  This authorises fetching the depot manifest from a CDN. A `0` code is logged as a warning
  (the later manifest fetch would fail).

#### Phase 2: Security (keys & auth tokens)

- **Depot decryption key**: `get_depot_key(app_id, depot_id)` (`content.rs:444`), called in
  `install_game` at `src/steam_client/install.rs:541`. A missing key means *not owned*: the
  depot is **silently skipped** and the loop continues. A valid key is exactly 32 bytes
  (`src/steam_client/install.rs:552`). A short/zero key would decrypt chunks to garbage.
- **Per-host CDN auth token**: `get_cdn_auth_token(app_id, depot_id, host)`
  (`src/steam_client/install.rs:753`, defined `content.rs:117`). An empty token is normal
  for many SteamPipe CDNs and is tolerated.

#### Phase 3: Chunks (fetch → decrypt → decompress → write)

A `steam_cdn::CDNClient` is constructed per host (`src/steam_client/install.rs:782`) and the
download is delegated to `CDNClient::download_depot`
(`src/steam_client/install.rs:816`, defined `vendor/steam-cdn/src/cdn/mod.rs:121`). Each CDN
host is tried until one succeeds (`src/steam_client/install.rs:752`).

Inside `download_depot`:

1. Fetch & deserialize the depot manifest (`vendor/steam-cdn/src/cdn/mod.rs:145`), decrypting
   the filename table with the depot key if encrypted
   (`vendor/steam-cdn/src/cdn/mod.rs:202`). The manifest's uncompressed size is reported back
   through the `on_manifest` callback (`mod.rs:149`).
2. Iterate the manifest's files (`mod.rs:153`), creating parent dirs and calling
   `file.download(...)` for each non-empty file (`mod.rs:165`).
3. `DepotFile::download` (`vendor/steam-cdn/src/cdn/manifest/file.rs:114`) pre-allocates the
   output file to its final size (`file.rs:138`), then downloads chunks concurrently
   (semaphore, default 4, `file.rs:123`). Per chunk it supports **partial-resume skip**
   (`file.rs:166`) and **verify-mode SHA-1 re-check** (`file.rs:181`), fetches the chunk via
   `get_chunk` (`file.rs:212`), then seeks to the chunk offset and writes it
   (`file.rs:229-234`).
4. Each chunk is **decrypted (AES-256-CBC, IV extracted from the blob) and decompressed** by
   `decrypt_and_decompress` (`vendor/steam-cdn/src/cdn/depot_chunk/mod.rs:10`): the payload is
   LZMA (`VZ`), Zstandard (`VSZ`), or a single-entry ZIP
   (`vendor/steam-cdn/src/cdn/depot_chunk/mod.rs:16-29`).

Progress callbacks `on_progress` (bytes, `src/steam_client/install.rs:786`) and
`on_manifest` (depot total, `:797`) mutate the shared `DownloadState`. An `abort_signal`
(`AtomicBool`) supports cancellation (`src/steam_client/install.rs:811`).

#### Completion (security/manifest finalisation)

On success of all depots (`src/steam_client/install.rs:613`):
- DLC → `enable_dlc_in_appmanifest` registers the DLC's depots in the base manifest
  (`src/steam_client/install.rs:621`).
- Base game → `write_appmanifest(..., fully_installed=true)` rewrites the manifest as
  **StateFlags=4 (fully installed)** with the build id (`src/steam_client/install.rs:623`).
- A terminal `DownloadProgressState::Completed` event is sent (`:641`).

---

## 3. Manifests

Three distinct "manifest" concepts are involved:

| Concept | What it is | Where read/written |
|---------|------------|--------------------|
| **PICS appinfo** | Steam's authoritative per-app metadata (name, installdir, depots, branches, buildid, launch entries) returned as binary or text VDF | `request_app_pics_buffer` (`content.rs:11`), `fetch_appinfo_buffer` (`install.rs:38`), `pics_app_buffer` (`manifests.rs:100`), parsed with `find_vdf_in_pics` / `parse_appinfo` |
| **Depot manifest** | A CDN-hosted file listing a depot's files and chunks. Needs a manifest request code + depot key | `CDNClient::get_manifest` (`vendor/steam-cdn/src/cdn/mod.rs:179`) |
| **appmanifest_\<appid\>.acf** | Steam's on-disk per-install record (StateFlags, installdir, buildid, InstalledDepots, DisabledDLC) | written by `write_appmanifest` (`manifests.rs:324`), parsed by the `*_from_acf` helpers |

### PICS metadata reads

- `locate_depots_value` / `locate_depots` / `pics_depots_value` descend past the
  `appinfo`/`<appid>` wrapper to find the `depots` object
  (`content.rs:43`, `install.rs:13`, `manifests.rs:124`).
- Branches: `fetch_branches` (`install.rs:64`), which skips password-protected branches, always
  includes `public`.
- Platforms: `get_available_platforms` (`install.rs:108`), which detects native Windows/Linux
  depots from each depot's `config.oslist`.
- Remote manifest ids / build id for sync: `remote_manifest_ids_static` (`manifests.rs:141`)
  and `remote_buildid_static` (`manifests.rs:170`), using
  `extract_manifest_id_robust`.

### Keeping `appmanifest.acf` in sync with Steam

`write_appmanifest` (`manifests.rs:324`) is the canonical writer. It documents the two fields
that decide whether Steam re-downloads:

- `buildid`: compared against the latest PICS build. Missing/zero reads as "update available".
- `StateFlags`: **4 = fully installed, 2 = update required** (`manifests.rs:344`).

It also writes `SizeOnDisk`, `BytesDownloaded/Staged`, `installdir`, and an `InstalledDepots`
block of `(depot_id → {manifest, size})` (`manifests.rs:373-381`). Game names are sanitised of
VDF-significant characters to prevent injection (`manifests.rs:340`).

Local reads:
- `local_manifest_info_for_appid` (`manifests.rs:27`) → installed depots map + active branch.
- `parse_installdir_from_acf`, `parse_installed_depots_from_acf`,
  `parse_active_branch_from_acf`, `manifest_is_fully_installed`, `rewrite_app_branch` are free
  helpers in `src/steam_client.rs`.

### libraryfolders.vdf

Move/relink/import update the `apps` index in `libraryfolders.vdf` so Steam knows which
library a game lives in: `relocate::find_libraryfolders_vdf` +
`relocate::update_libraryfolders_apps` (`manage.rs:164`, `:218`) and the `update_libraryfolders_for`
helper (called from `relink_install` `manage.rs:316` and `import_install` `manage.rs:459`).
Edits are best-effort. Steam reconciles from the appmanifests on next launch if the edit
fails.

---

## 4. `manage.rs` operations

| Operation | Behaviour | Notes |
|-----------|-----------|-------|
| **uninstall** (`manage.rs:54`) | Deletes `steamapps/common/<installdir>` and `appmanifest_<appid>.acf`. Optionally also deletes `steamapps/compatdata/<appid>` (Proton prefix) when `delete_prefix` | Bails if neither manifest nor dir exists |
| **move** (`manage.rs:108`) | Copies game files, Proton prefix, and manifest to the destination library, deletes the source only after a successful copy, then updates `libraryfolders.vdf` | Runs on `spawn_blocking`, streams `Moving` progress. Steam must not be running |
| **relink** (`manage.rs:282`) | Moves only the manifest + updates `libraryfolders.vdf`. Expects files already present at the destination | Use `move` first to copy files |
| **import** (`manage.rs:325`) | Writes a fresh `appmanifest` for existing on-disk files using PICS depots/buildid, registers in `libraryfolders.vdf` | Bails if files missing or app already registered |
| **branch switch** (`manage.rs:38`) | `rewrite_app_branch` on the manifest text | |
| **availability** (`manage.rs:262`) | True only if the manifest exists, is fully installed, and the install dir exists on disk | Used as the install gate |

### DLC enable/disable

DLC install/enable state lives in the **base game's** appmanifest:

- `enable_dlc_in_appmanifest` (`manifests.rs:398`) adds the DLC's depots tagged with
  `dlcappid` and removes the DLC id from every `DisabledDLC` list (idempotent).
- `set_dlc_enabled` (`manifests.rs:465`) toggles `DisabledDLC` via `apply_dlc_disabled` and
  returns the base appid. (Steam is authoritative and may rewrite on launch.)
- `dlc_states` (`manifests.rs:495`) reports owned (from ownership ticket) + installed +
  disabled (from manifest) per DLC.

`resolve_dlc_parent` (`manifests.rs:209`) finds a DLC's base game via PICS
(`dlc_parent_from_pics`, `manifests.rs:238`) then the StoreBrowse service
(`dlc_parent_from_store`, `manifests.rs:217`), both over the CM connection, no storefront API.

---

## 5. Key types & functions

| Type / fn | Defined | Purpose |
|-----------|---------|---------|
| `SteamClient` | `src/steam_client.rs:323` | Owns the CM connection. All methods here are `impl SteamClient` |
| `DownloadState` | `src/models.rs` | Shared, lock-protected live counters + `abort_signal` (`AtomicBool`) |
| `DownloadProgress` / `DownloadProgressState` | `src/models.rs` | Channel events (`Queued`/`Downloading`/`Moving`/`Completed`/`Failed` …) |
| `ManifestSelection` | `src/models.rs` | `{ app_id, depot_id, manifest_id, appinfo_vdf }`: a depot queued for download |
| `DepotInfo` | `src/steam_client.rs:231` | `{ id, name, size, file_count, config, is_owned }`, from `get_depot_list` (`content.rs:152`) |
| `InstallSizeEstimate` | `src/steam_client.rs:244` | `{ download_size, disk_size, depot_count }`, from `estimate_install_size` (`content.rs:210`) |
| `LaunchOptionInfo` | `src/steam_client.rs:279` | A PICS `config/launch` entry, from `fetch_launch_options` (`content.rs:289`) |
| `LaunchInfo` / `LaunchTarget` | `src/steam_client.rs:150` / `:144` | Resolved launch entry consumed by the launch pipeline |
| `should_keep_depot` | `src/steam_client.rs` | Platform match for depot selection (shared by install/estimate/import) |
| `find_vdf_in_pics` / `parse_pics_product_info` | `src/steam_client.rs` | Binary-safe PICS VDF parsing → depot→manifest map |
| `sanitize_install_dir` | `src/steam_client.rs` | Fallback install dir from a game name |
| `write_appmanifest` / `enable_dlc_in_appmanifest` | `manifests.rs:324` / `:398` | ACF writers |
| `CDNClient::download_depot` | `vendor/steam-cdn/src/cdn/mod.rs:121` | The byte-level transfer (phase 3) |

---

## 6. Cross-module interactions

| Module | File | Interaction |
|--------|------|-------------|
| **daemon** | `src/daemon/mod.rs` | Holds one authenticated `SteamClient`. Installs run in the background `tokio` task spawned inside `install_game` (`install.rs:229`). The CLI/daemon owns the `Arc<RwLock<DownloadState>>` and consumes the `Receiver<DownloadProgress>`. Install/uninstall/move are invoked from the CLI handlers in `src/main.rs` (`install_game` ≈ `src/main.rs:2269`, `uninstall_game` ≈ `:2467`, `move_install` ≈ `:2494`). |
| **config** | `src/config.rs` | `load_launcher_config()` (`src/config.rs:247`) → `LauncherConfig.steam_library_path` (`src/config.rs:78`) gives the default library root used by install/uninstall and as the final resolution fallback. `load_library_cache()` (`src/config.rs:272`) supplies display names. |
| **library / local_library** | `src/library.rs`, `src/local_library.rs` | `crate::library::all_library_roots()` (`src/library.rs:228`) enumerates every Steam library (config + autodetect + `libraryfolders.vdf` + extra drives). It backs `appmanifest_path` (`manifests.rs:8`), `install_root_for_app` (`manifests.rs:39`) and the move/relink registration check (`manage.rs:156`). |
| **relocate** | `src/relocate.rs` | File copy/move with progress (`move_dir_with_progress`, `dir_size`) and `libraryfolders.vdf` editing for `move_install`/`relink`. |
| **steam-cdn (vendored)** | `vendor/steam-cdn/` | The CDN transfer crate. `CDNClient` is constructed in `install.rs:782`. |
| **launch** | `src/steam_client/launch.rs` | Reads the install layout this subsystem produced to decide what to run (see below). |

---

## 7. Launch-relevant notes (for `umu-launcher` integration)

A future `umu-launcher` plan needs three things that this subsystem defines on disk.

### On-disk layout

```
<library_root>/                      # cfg.steam_library_path, or any all_library_roots() entry
└── steamapps/
    ├── appmanifest_<appid>.acf      # install record (StateFlags, installdir, buildid, InstalledDepots)
    ├── common/<installdir>/         # actual game files (decompressed chunks written here)
    │   └── steam_appid.txt          # used by probe_install_dir_by_appid as a fallback marker
    ├── compatdata/<appid>/          # Proton prefix (created by the runner, moved/deleted with the game)
    └── libraryfolders.vdf           # apps→library index, kept in sync on move/relink/import
```

`installdir` comes from PICS appinfo `common.installdir`
(`resolve_install_game_info`, `manifests.rs:272`). DLC files land in the **base** game's
`common/<base installdir>` (`install.rs:205`).

### Resolving an app's install location

Use `install_root_for_app(appid)` (`manifests.rs:39`):

1. Find the `appmanifest_<appid>.acf` across all library roots (`appmanifest_path`, `manifests.rs:8`).
2. Read its `installdir`, return `steamapps/common/<installdir>` if it exists.
3. Fallback: scan `common/*/steam_appid.txt` for a matching appid
   (`probe_install_dir_by_appid`, `manifests.rs:73`).
4. Final fallback: `steamapps/common/<appid>`.

`is_game_available` (`manage.rs:262`) is the gate: it requires the manifest to exist, parse as
**fully installed** (`StateFlags=4`), and the directory to be present.

### How the installed executable manifest data is stored & read

The set of runnable executables is **not** in the appmanifest. It comes from PICS appinfo's
`config/launch` table. `fetch_launch_options` (`content.rs:289`) reads each entry's
`executable`, `arguments`, `workingdir`, and `config/{oslist,osarch}` into `LaunchOptionInfo`,
sorting the default entry (`"0"`) first.

The launch pipeline (`src/steam_client/launch.rs:8`, `play_game`) consumes the higher-level
`LaunchInfo` list (`get_product_info`, called at `launch.rs:30`) and **picks the entry whose
`executable` actually exists on disk** under the resolved install path
(`exe_exists` closure, `launch.rs:38-47`). Windows paths are normalised `\` → `/`. Because only
one platform's depot is typically installed, this on-disk existence check (not entry order)
is what selects the correct build, with Proton/Windows preference applied when a runner is
requested (`launch.rs:56-67`).

**Integration takeaway for umu-launcher:** resolve the working dir from
`install_root_for_app` (joined with the entry's `workingdir` if set), take the executable +
arguments from the PICS `launch` entry whose `executable` exists on disk, and rely on
`StateFlags=4` in the appmanifest as the "installed and complete" signal. The Proton prefix
for an app is at `steamapps/compatdata/<appid>` in the same library.
