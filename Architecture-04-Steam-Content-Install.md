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
> The actual byte-level CDN transfer lives in the `aurelia-steam-cdn` crate (imported as
> `steam_cdn`, 3.2.1 at v0.2.5; it replaced the old `vendor/steam-cdn/` copy before v0.2.0),
> driven from `install.rs`. Paths below of the form `steam-cdn: src/…` are inside that crate.

---

## 1. Purpose & role

This subsystem is the content-management half of the `SteamClient` (the struct itself lives
in `src/steam_client.rs:524`, with the submodules declared at `src/steam_client.rs:536-573`).
It is responsible for everything that touches game content on disk:

| Operation | Entry point | File |
|-----------|-------------|------|
| Install / download a game (or DLC) | `install_game` | `src/steam_client/install.rs:214` |
| Download one depot | `download_depot_to` / `download_depot_to_with_hosts` | `src/steam_client/install.rs:594` / `:635` |
| Estimate download/disk size | `estimate_install_size` | `src/steam_client/content.rs:320` |
| Uninstall | `uninstall_game` | `src/steam_client/manage.rs:57` |
| Move to another library | `move_install` | `src/steam_client/manage.rs:125` |
| Relink (update records, files already moved) | `relink_install` | `src/steam_client/manage.rs:302` |
| Import existing on-disk files | `import_install` | `src/steam_client/manage.rs:348` |
| Switch branch | `update_app_branch` | `src/steam_client/manage.rs:41` |
| Check if installed & present | `is_game_available` | `src/steam_client/manage.rs:282` |
| Enable / disable DLC | `set_dlc_enabled` / `enable_dlc_in_appmanifest` | `src/steam_client/manifests.rs:459` / `:393` |

All write operations also keep Steam's own bookkeeping files (`appmanifest_<appid>.acf`,
`libraryfolders.vdf`) in sync so the desktop Steam client recognises Aurelia's installs as
its own and does not re-download over them.

---

## 2. The install pipeline

`install_game` (`src/steam_client/install.rs:214`) takes the app id, a `DepotPlatform`, an
`InstallOptions` (`cached_vdf`, `filter_depots`, `library_override`, `manifest_overrides`,
`branch`) and the shared state. It prepares the install, then spawns a detached `tokio` task
(`src/steam_client/install.rs:317`) that drives the download in the background. Progress is
delivered two ways simultaneously:

- A `tokio::sync::mpsc` channel `Receiver<DownloadProgress>` returned to the caller
  (created at `src/steam_client/install.rs:310`).
- A shared `Arc<RwLock<DownloadState>>` (`src/core/models.rs`) passed in by the caller, updated
  by the per-chunk callbacks. A 250 ms ticker task (`spawn_progress_reporter`,
  `src/steam_client.rs:1802`, started at `install.rs:516`) reads that state and forwards
  `DownloadProgress` events over the channel.

### Pre-flight (synchronous, before the task spawns)

1. Load config and library root: `load_launcher_config().await` → `library_override` or else
   `cfg.steam_library_path` (`src/steam_client/install.rs:230-234`).
2. Resolve display name + PICS `installdir` via `resolve_install_game_info`
   (`src/steam_client/install.rs:235`, defined `manifests.rs:223`). The PICS value is
   the trimmed `config/installdir`, kept only if it is one plain directory name
   (`pics_section_installdir`, `manifests.rs:519`). An existing appmanifest for the app
   in the target library whose `installdir` is a plain directory name and exists under
   `common/` is remembered as `existing_installdir` (its display name also replaces an
   `App <appid>` placeholder name).
3. DLC routing (`src/steam_client/install.rs:263-302`): `resolve_dlc_parent` (`manifests.rs:160`)
   decides whether `appid` is DLC. If so, content is targeted at the **base game's**
   `steamapps/common/<base installdir>` and registered in the **base game's** manifest, and
   the base game must already be installed or the install bails.
   For a base game, a missing PICS `installdir` is fetched once more with a PICS access
   token (`retry_pics_installdir`, `manifests.rs:268`, via `pics_app_buffer_with_token`).
   `choose_install_dir` (`src/steam_client.rs:682`) then picks the folder: an existing
   install's `installdir` wins, the PICS value is used for a fresh install, and an
   existing `App <appid>` placeholder is not reused without PICS. With neither, the
   install **fails** with an error instead of guessing a folder from the game name
   (`sanitize_install_dir` is no longer used here).
4. `std::fs::create_dir_all(&install_dir)` (`src/steam_client/install.rs:304`).

### The 4-phase download pipeline

Once spawned, the task fetches/uses the cached PICS appinfo VDF, selects depots, then for
each depot runs the four CDN phases. Phases 1–3 below are Aurelia-side orchestration in
`download_depot_to_with_hosts` (`src/steam_client/install.rs:712`). The chunk phase descends
into the `steam-cdn` crate.

#### Phase 0: Depot selection (manifest → selections)

Parse the PICS appinfo (`parse_pics_product_info` + `find_vdf_in_pics`,
`src/steam_client/install.rs:347-350`), locate the `depots` object (`pics_depots_value`), and
for each numeric depot key build a `ManifestSelection { app_id, depot_id, manifest_id }`
(`src/steam_client/install.rs:428`). Filters applied:

- **Platform**: `should_keep_depot(oslist, platform)` (`src/steam_client/install.rs:383`).
- **Language**: only `english`/empty (`src/steam_client/install.rs:386-396`).
- **Explicit filter**: optional `filter_depots` allow-list (`src/steam_client/install.rs:399-401`).
- A depot named in `manifest_overrides` (a downgrade) skips all three filters and uses the
  pinned manifest.

`build_id` is read from `depots → branches → public → buildid`
(`src/steam_client/install.rs:353-358`) and `grand_total_bytes` accumulated from each depot's
`manifests.public.size`, else `maxsize` (`:416`). Before any bytes transfer, an
**"update required"** appmanifest (StateFlags=2) is written via `write_appmanifest`
(`src/steam_client/install.rs:494`) so Steam sees the app as *installing*, not missing
(skipped for DLC, `:493`).

#### Phase 1: Manifest (per app, then per depot)

- Content servers are fetched **once** for all depots: `fetch_content_hosts`
  (`src/steam_client.rs:1640`) → `get_content_servers(cell_id)`
  (`src/steam_client/content.rs:87`). It asks
  `ContentServerDirectory.GetServersForSteamPipe` for up to 20 servers, keeps the
  `SteamCache`/`CDN` ones, drops China-only servers and proxies (`steam_china_only`,
  `use_as_proxy`), and sorts the rest by `weighted_load`, least loaded first. Each becomes a
  `ContentHost { host, https }`, where `https` means the server's `https_support` is
  `mandatory` or `optional` (`supports_https`). `prefer_https` (`content.rs:20`) then keeps
  only the HTTPS-capable hosts whenever there is at least one, and falls back to plain HTTP
  with a warning only when Steam offered none. `cdn_server_for` (`install.rs:48`) turns a host
  into a `CDNServer` on port 443 with `https: true` (or port 80 for plain HTTP; an explicit
  `host:port` is kept).
- Per depot, the **manifest request code** is obtained:
  `get_manifest_request_code` (`src/steam_client/install.rs:659`, defined `content.rs:124`).
  This authorises fetching the depot manifest from a CDN. A `0` code is logged as a warning
  (the later manifest fetch would fail).

#### Phase 2: Security (keys & auth tokens)

- **Depot decryption key**: `get_depot_key(app_id, depot_id)` (`content.rs:531`), called per
  depot in `run_depot_loop` (`src/steam_client.rs:1656`, key at `:1720`), which `install_game`
  and the update/verify driver share. A missing key means *not owned*: the depot is skipped
  with a warning and the loop continues (for a depot pinned by a downgrade it is a hard
  failure). A valid key is exactly 32 bytes; its length and an all-zero check are logged at
  debug level. A short/zero key would decrypt chunks to garbage.
- **Per-host CDN auth token**: `get_cdn_auth_token(app_id, depot_id, host)`
  (defined `content.rs:156`), called per host by `cdn_servers` (`content.rs:49`). A failed
  token request is logged and that host gets no token. An empty token is normal for many
  SteamPipe CDNs: `get_cdn_auth_token` returns it as an error, so it ends up the same way (no
  token for that host) and the download goes on.

#### Phase 3: Chunks (fetch → decrypt → decompress → write)

`download_depot_to_with_hosts` (`src/steam_client/install.rs:635`) walks the sorted host list
in pools of `HOST_POOL_SIZE` (4, loop at `:685`). For each pool it builds the server list with
`SteamClient::cdn_servers` (one CDN auth token per host, then `cdn_pool` →
`cdn_server_for`; the depot browser's `browser_cdn_client` builds its CDN client from the first
pool the same way), builds a `steam_cdn::CDNClient::with_servers(pool)` with the shared
download limiter (`with_rate_limiter`, see below) and calls `CDNClient::download_depot`
(steam-cdn: `src/cdn/mod.rs`). Only if that fails does it try the next pool. Before
each pool it resets the depot's progress counters to their values when the depot started,
because the next attempt re-verifies whatever is already on disk. The loop returns at once
on a stop/pause (`TypedError` `cancelled`) or a full disk (`disk_full`). Retrying another
host can't fix either. When every pool fails, the last CDN error is kept in the message and
its kind (`cdn_error_kind`) in the error type.

Inside the CDN client (steam-cdn: `src/cdn/inner.rs`):

- `InnerClient` holds the pool, a per-server strike count and a round-robin cursor.
  `pick_index` takes the next server with fewer than `BENCH_STRIKES` (3) strikes, or the
  least-failing one when all are benched. A success removes a strike, a failure adds one.
- `get_with_failover` sends a request to the picked server and checks the HTTP status.
  `get_chunk` retries a chunk up to `CHUNK_ATTEMPTS` (5) times across the pool, with
  `backoff` (200 ms doubling to a 3 s cap). Only transfer errors retry (`retryable`:
  request, HTTP status, network, decompress, EOF). I/O errors, a full disk among them, fail
  at once. The manifest fetch (`get_manifest_bytes`) uses the same failover.
- The HTTP client sets a 10 s connect timeout and a 30 s read timeout, so a stalled request
  turns into a retry instead of a hang.

Inside `download_depot` (steam-cdn: `src/cdn/mod.rs`):

1. Fetch & deserialize the depot manifest, decrypting the filename table with the depot key
   if encrypted. The manifest's uncompressed size is reported through `on_manifest`.
2. Create directories and symlinks first, in manifest order. Every manifest path is confined
   to the install dir (steam-cdn: `src/cdn/paths.rs`, since 3.1.0 / `5c10d85`): an absolute
   path, `..`, a NUL byte or (on Windows) a `:` fails the depot as an unsafe path, a symlink
   whose target would leave the install dir is skipped with a warning, and links that a later
   link redirects outside are removed again (`prune_escaping_links`).
3. Download regular files concurrently (`try_for_each_concurrent`), all sharing one
   `Semaphore` of `download_concurrency()` permits (16 by default, `AURELIA_CDN_CONCURRENCY`,
   clamped 1–64), so many small files keep the connection as busy as one large file. With a
   download limit set, the permit count drops to about one stream per 256 KiB/s of the limit
   (`RateLimiter::streams`).
4. `ManifestFile::download` (steam-cdn: `src/cdn/manifest/file.rs`) pre-allocates the
   output file, then spawns a `ChunkJob` per chunk as its own Tokio task (wrapped in
   `AbortOnDrop`, so a failing file cancels its remaining chunks). A job takes a permit,
   checks the bytes already on disk against the chunk's SHA-1 (`on_disk`) and, on a match,
   reports them as reused and skips the fetch. Otherwise it fetches the chunk through
   `get_chunk`. Running jobs as tasks spreads decryption, decompression and hashing over all
   cores. The file's writer receives finished chunks in offset order and writes them.
5. Each chunk is **decrypted (AES-256-CBC, IV extracted from the blob) and decompressed** by
   `decrypt_and_decompress` (steam-cdn: `src/cdn/depot_chunk/mod.rs`): the payload is
   LZMA (`VZ`), Zstandard (`VSZ`), or a single-entry ZIP.

Progress uses the `steam_cdn::ProgressFn` callback, `Fn(bytes, reused)`, fired by each chunk
job when its data arrives (or is found on disk), not when the writer gets to it, so the
counters don't jump when an early slow chunk releases a batch. Aurelia's callback adds to
`DownloadState::downloaded_bytes` and the depot counter, and to `reused_bytes` for reused
data. `on_manifest` sets the depot total. `drive_progress` (`src/commands/common.rs`) turns
the state into `progress` events whose `speed_bps`/`eta_seconds` come from `RateTracker`, a
5 s sliding window over network bytes only (`bytes_downloaded − reused_bytes`). An
`abort_signal` (`AtomicBool`) supports pause/stop: jobs check it before and after taking a
permit, and the writer stops at the next chunk.

#### Global download limit

`LauncherConfig.download_limit_kbit` (kbit/s, `0` = unlimited, set with
`config download-limit [<kbit/s>|off]`) caps all depot downloads of a process together.
`install.rs` keeps one process-wide `DOWNLOAD_LIMITER` (`steam_cdn::RateLimiter`, a token
bucket) and hands it to every `CDNClient`. While a depot downloads, a `LimitWatcher` re-reads
the config every `LIMIT_REFRESH` (5 s) and calls `set_rate(cfg.download_limit_bytes())`, so a
limit changed mid-download applies to the running transfer (in the daemon, to every install
it serves). Inside steam-cdn, `read_paced` waits on the bucket for each body piece it reads.

#### Completion (security/manifest finalisation)

On success of all depots (`src/steam_client/install.rs:556`):
- DLC → `enable_dlc_in_appmanifest` registers the DLC's depots in the base manifest
  (`src/steam_client/install.rs:558`).
- Base game → `write_appmanifest(..., fully_installed=true)` rewrites the manifest as
  **StateFlags=4 (fully installed)** with the build id (`src/steam_client/install.rs:560`).
- A terminal `DownloadProgressState::Completed` event is sent (`:579`).

---

## 3. Manifests

Three distinct "manifest" concepts are involved:

| Concept | What it is | Where read/written |
|---------|------------|--------------------|
| **PICS appinfo** | Steam's authoritative per-app metadata (name, installdir, depots, branches, buildid, launch entries) returned as binary or text VDF | `pics_app_buffer` / `pics_app_buffer_with_token` (`src/steam_client.rs:2313` / `:2329`), `SteamClient::pics_buffer` (`:2402`), parsed with `find_vdf_in_pics` / `parse_appinfo` |
| **Depot manifest** | A CDN-hosted file listing a depot's files and chunks. Needs a manifest request code + depot key | `CDNClient::get_manifest` (steam-cdn: `src/cdn/mod.rs:301`) |
| **appmanifest_\<appid\>.acf** | Steam's on-disk per-install record (StateFlags, installdir, buildid, InstalledDepots, DisabledDLC) | written by `write_appmanifest` (`manifests.rs:299`), parsed by the `*_from_acf` helpers |

### PICS metadata reads

- `pics_depots_value` (`src/steam_client.rs:1863`) descends past the `appinfo`/`<appid>`
  wrapper to find the `depots` object; `pics_app_section` does the same for the app section.
- Branches: `fetch_branches` (`install.rs:100`), which skips password-protected branches, always
  includes `public`.
- Platforms: `get_available_platforms` (`install.rs:144`), which detects native Windows/Linux
  depots from each depot's `config.oslist`.
- Remote manifest ids / build id for sync: `remote_manifest_ids_static` (`manifests.rs:94`)
  and `remote_buildid_static` (`manifests.rs:130`), using
  `extract_manifest_id_robust` (`src/steam_client.rs:2106`).

### Keeping `appmanifest.acf` in sync with Steam

`write_appmanifest` (`manifests.rs:299`) is the canonical writer. It documents the two fields
that decide whether Steam re-downloads:

- `buildid`: compared against the latest PICS build. Missing/zero reads as "update available".
- `StateFlags`: **4 = fully installed, 2 = update required** (`manifests.rs:332`).

It also writes `SizeOnDisk`, `BytesDownloaded/Staged`, `installdir`, and an `InstalledDepots`
block of `(depot_id → {manifest, size})` (`manifests.rs:361-368`). Game names are sanitised of
VDF-significant characters to prevent injection (`manifests.rs:328`).

Local reads:
- `local_manifest_info_for_appid` (`manifests.rs:27`) → installed depots map + active branch.
- `parse_installdir_from_acf`, `parse_installed_depots_from_acf`,
  `parse_active_branch_from_acf`, `manifest_is_fully_installed`, `rewrite_app_branch` are free
  helpers in `src/steam_client.rs`.

### libraryfolders.vdf

Move/relink/import update the `apps` index in `libraryfolders.vdf` so Steam knows which
library a game lives in: `relocate::find_libraryfolders_vdf` +
`relocate::update_libraryfolders_apps` (`src/library/relocate.rs`, used by `move_install` at
`manage.rs:181`, `:241`) and the `update_libraryfolders_for` helper (`src/steam_client.rs:1231`,
called from `relink_install` `manage.rs:339` and `import_install` `manage.rs:443`).
Edits are best-effort. Steam reconciles from the appmanifests on next launch if the edit
fails.

---

## 4. `manage.rs` operations

| Operation | Behaviour | Notes |
|-----------|-----------|-------|
| **uninstall** (`manage.rs:57`) | Deletes `steamapps/common/<installdir>` and `appmanifest_<appid>.acf` in whichever library holds the manifest. Optionally also deletes `steamapps/compatdata/<appid>` (Proton prefix) when `delete_prefix` | Bails if neither manifest nor dir exists, and refuses an `installdir` that isn't one plain directory name (`is_safe_dir_name`) |
| **move** (`manage.rs:125`) | Copies game files, Proton prefix, and manifest to the destination library, deletes the source only after a successful copy, then updates `libraryfolders.vdf` | Runs on `spawn_blocking`, streams `Moving` progress. Steam must not be running. The source layout comes from `resolve_source_layout` (`:12`), which also rejects an unsafe `installdir` |
| **relink** (`manage.rs:302`) | Moves only the manifest + updates `libraryfolders.vdf`. Expects files already present at the destination | Use `move` first to copy files |
| **import** (`manage.rs:348`) | Writes a fresh `appmanifest` for existing on-disk files using PICS `common/name`, `common/installdir`, platform depots and public buildid, registers in `libraryfolders.vdf` | Bails if PICS has no `installdir`, if it isn't one plain directory name (`is_safe_dir_name`, so a hostile value can't point outside `steamapps/common/`), if files are missing, or if the app is already registered |
| **branch switch** (`manage.rs:41`) | `rewrite_app_branch` on the manifest text | |
| **availability** (`manage.rs:282`) | True only if the manifest exists, is fully installed, and the install dir exists on disk | Used as the install gate |

### DLC enable/disable

DLC install/enable state lives in the **base game's** appmanifest:

- `enable_dlc_in_appmanifest` (`manifests.rs:393`) adds the DLC's depots tagged with
  `dlcappid` and removes the DLC id from every `DisabledDLC` list (idempotent).
- `set_dlc_enabled` (`manifests.rs:459`) toggles `DisabledDLC` via `apply_dlc_disabled` and
  returns the base appid. (Steam is authoritative and may rewrite on launch.)
- `dlc_states` (`manifests.rs:489`) reports owned (from ownership ticket) + installed +
  disabled (from manifest) per DLC.

`resolve_dlc_parent` (`manifests.rs:160`) finds a DLC's base game via PICS
(`dlc_parent_from_pics`, `manifests.rs:190`) then the StoreBrowse service
(`dlc_parent_from_store`, `manifests.rs:168`), both over the CM connection, no storefront API.

---

## 5. Key types & functions

| Type / fn | Defined | Purpose |
|-----------|---------|---------|
| `SteamClient` | `src/steam_client.rs:524` | Owns the CM connection. All methods here are `impl SteamClient` |
| `DownloadState` | `src/core/models.rs` | Shared, lock-protected live counters + `abort_signal` (`AtomicBool`) |
| `DownloadProgress` / `DownloadProgressState` | `src/core/models.rs` | Channel events (`Queued`/`Downloading`/`Moving`/`Completed`/`Failed` …) |
| `ManifestSelection` | `src/core/models.rs` | `{ app_id, depot_id, manifest_id, appinfo_vdf }`: a depot queued for download |
| `DepotInfo` | `src/steam_client.rs:408` | `{ id, name, size, file_count, config, is_owned }`, from `get_depot_list` (`content.rs:191`) |
| `InstallSizeEstimate` | `src/steam_client.rs:434` | `{ download_size, disk_size, depot_count }`, from `estimate_install_size` (`content.rs:320`) |
| `LaunchOptionInfo` | `src/steam_client.rs:469` | A PICS `config/launch` entry, from `fetch_launch_options` (`content.rs:372`) |
| `LaunchInfo` / `LaunchTarget` | `src/steam_client.rs:207` / `:201` | Resolved launch entry consumed by the launch pipeline |
| `should_keep_depot` | `src/steam_client.rs` | Platform match for depot selection (shared by install/estimate/import) |
| `find_vdf_in_pics` / `parse_pics_product_info` | `src/steam_client.rs` | Binary-safe PICS VDF parsing → depot→manifest map |
| `sanitize_install_dir` | `src/steam_client.rs` | Folder name from a game name (update path when the install root has no name; no longer an install fallback) |
| `choose_install_dir` | `src/steam_client.rs:682` | Install folder from existing manifest / PICS; errors instead of guessing |
| `ContentHost` / `prefer_https` | `content.rs:9` / `:20` | A content server plus its HTTPS capability; HTTPS hosts win when any exist |
| `cdn_servers` / `cdn_pool` / `cdn_server_for` | `content.rs:49` / `:31`, `install.rs:48` | Per-host auth tokens → `CDNServer` pool (install + depot browser) |
| `run_depot_loop` / `DepotLoopOpts` | `src/steam_client.rs:1656` / `:1629` | Per-depot key + download loop shared by install and update/verify |
| `DOWNLOAD_LIMITER` / `LimitWatcher` | `install.rs:12` / `:27` | Process-wide download rate limit, refreshed from config |
| `write_appmanifest` / `enable_dlc_in_appmanifest` | `manifests.rs:299` / `:393` | ACF writers |
| `CDNClient::download_depot` | steam-cdn: `src/cdn/mod.rs:144` | The byte-level transfer (phase 3) |

---

## 6. Cross-module interactions

| Module | File | Interaction |
|--------|------|-------------|
| **daemon** | `src/daemon/mod.rs` | Holds one authenticated `SteamClient`. Installs run in the background `tokio` task spawned inside `install_game` (`install.rs:317`). The CLI/daemon owns the `Arc<RwLock<DownloadState>>` and consumes the `Receiver<DownloadProgress>`. Install/uninstall/move are invoked from the CLI handlers in `src/commands/install.rs` (`install_game` at `:157`, `uninstall_game` at `:674`, `move_install` at `:702`); `proton anticheat` and the pre-launch anti-cheat step (`src/commands/runtimes.rs`, `src/steam_client/anticheat.rs`) also install through `install_game`. |
| **config** | `src/core/config.rs` | `load_launcher_config()` (`src/core/config.rs:489`) → `LauncherConfig.steam_library_path` (`src/core/config.rs:108`) gives the default library root used by install/uninstall and as the final resolution fallback; `download_limit_kbit` feeds the download limiter. `load_library_cache()` (`src/core/config.rs:570`) supplies display names. |
| **library / local_library** | `src/library/mod.rs`, `src/library/local_library.rs` | `crate::library::all_library_roots()` (`src/library/mod.rs:508`) enumerates every Steam library (config + autodetect + `libraryfolders.vdf` + extra drives). It backs `appmanifest_path` (`manifests.rs:8`), `install_root_for_app` (`manifests.rs:50`) and the move registration check (`manage.rs:173`). |
| **relocate** | `src/library/relocate.rs` | File copy/move with progress (`move_dir_with_progress`, `dir_size`) and `libraryfolders.vdf` editing for `move_install`/`relink`. |
| **steam-cdn** | `aurelia-steam-cdn` crate | The CDN transfer crate. `CDNClient` is constructed in `install.rs:703` (install) and `content.rs:81` (`browser_cdn_client`, depot browser). |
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
    ├── compatdata/<appid>/          # Proton prefix, in the library holding the game's appmanifest (created by the runner, moved/deleted with the game)
    └── libraryfolders.vdf           # apps→library index, kept in sync on move/relink/import
```

`installdir` comes from PICS appinfo `config/installdir`
(`resolve_install_game_info`, `manifests.rs:223`, retried with a PICS access token when
missing), or from an existing install's appmanifest (`choose_install_dir`). DLC files land
in the **base** game's `common/<base installdir>` (`install.rs:266-286`).

The launch side finds that library with `crate::core::utils::game_library_root`: the library
above `app.install_path` (`<lib>/steamapps/common/<dir>`) when its appmanifest is there,
else the configured library if it holds the manifest, else the first library listed in a
`libraryfolders.vdf` that does. `compatdata/<appid>` is created and looked up in that
library, not always in `steam_library_path` (a warning points at an older prefix left in the
configured library).

### Resolving an app's install location

Use `install_root_for_app(appid)` (`manifests.rs:50`):

1. Find the `appmanifest_<appid>.acf` across all library roots (`appmanifest_path`, `manifests.rs:8`).
2. Read its `installdir`, return `steamapps/common/<installdir>` if it exists.
3. Fallback: scan `common/*/steam_appid.txt` for a matching appid
   (`probe_install_dir_by_appid`, `manifests.rs:86`, implemented in `src/library/mod.rs`).
   If that finds nothing, the `installdir` path is returned anyway.
4. Final fallback (no manifest or no `installdir`): `<configured library>/steamapps/common/<appid>`.

`is_game_available` (`manage.rs:282`) is the gate: it requires the manifest to exist, parse as
**fully installed** (`StateFlags=4`), and the directory to be present.

### How the installed executable manifest data is stored & read

The set of runnable executables is **not** in the appmanifest. It comes from PICS appinfo's
`config/launch` table. `fetch_launch_options` (`content.rs:372`) reads each entry's
`executable`, `arguments`, `workingdir`, and `config/{oslist,osarch}` into `LaunchOptionInfo`,
sorting the default entry (`"0"`) first.

The launch pipeline (`src/steam_client/launch.rs:286`, `play_game`) consumes the higher-level
`LaunchInfo` list (`get_product_info`, called at `launch.rs:308`) and **picks the entry whose
`executable` actually exists on disk** under the resolved install path
(`select_launch_entry`, `launch.rs:21`, checking with `on_disk_path`, `:113`, which matches
path components case-insensitively and accepts `\` or `/`). Because only one platform's depot
is typically installed, this on-disk existence check (not entry order) is what selects the
correct build, with Proton/Windows preference applied when a runner is requested
(`pick_launch_entry`, `launch.rs:233`).

**Integration takeaway for umu-launcher:** resolve the working dir from
`install_root_for_app` (joined with the entry's `workingdir` if set), take the executable +
arguments from the PICS `launch` entry whose `executable` exists on disk, and rely on
`StateFlags=4` in the appmanifest as the "installed and complete" signal. The Proton prefix
for an app is at `steamapps/compatdata/<appid>` in the same library.
