# Cloud Sync & Install Relocation

This page documents two storage-management subsystems of Aurelia, the CLI Steam
launcher:

- **`src/library/cloud_sync/`**: Steam Cloud save synchronisation (enumerate, download,
  upload, conflict-safe reconciliation), invoked automatically around a launch unless
  cloud sync is switched off globally or for the game (see [§2.8](#28-sync-switches)).
- **`src/library/relocate.rs`** and, since v0.4.0, **`src/library/relocate/plan.rs`**: the
  building blocks for moving an installed game between Steam library folders, the move
  planner that checks a move before anything changes, and re-pointing the Steam client at
  the new location.

Both modules are pure library code (`pub mod cloud_sync;` / `pub mod relocate;` in
`src/library/mod.rs:2` and `:6`). Neither talks to the launch pipeline directly:
they are driven by `SteamClient` methods and the `src/app/commands/` handlers.

---

## 1. Purpose & Role

| Module | Role | Driven by |
|--------|------|-----------|
| `cloud_sync/` | Keep on-disk save files in step with Steam Cloud. Pull cloud→local before a game runs, push local→cloud after it exits, never clobbering a divergent save. | `SteamClient::play_game` (auto), `aurelia cloud sync` / `aurelia cloud list` (`src/app/commands/cloud.rs:10`, `:250`) |
| `relocate.rs`, `relocate/plan.rs` | Plan a move, move/copy a game's bytes between library volumes with rollback, and edit `libraryfolders.vdf` so Steam recognises the new path. | `SteamClient::plan_move` + `move_install` / `plan_relink` + `relink_install` / `plan_import` + `import_install` (`src/steam_client/manage.rs:151` + `:202`, `:294` + `:334`, `:358` + `:451`), from `aurelia move` / `relink` / `import` (`src/app/commands/install/relocate.rs`) |

---

## 2. `cloud_sync/` (Detailed)

The module is a directory. `src/library/cloud_sync/mod.rs` only declares the submodules and re-exports the
public items of `types`, `paths` and `transfer`, so callers keep writing
`crate::library::cloud_sync::CloudClient` etc. `plan` and `transport` are internal.

| File | Contents |
|------|----------|
| `src/library/cloud_sync/types.rs` | Public data types: cloud file entry, policies, sync outcome, UFS config. |
| `src/library/cloud_sync/paths.rs` | `CloudPathResolver`, root-token resolution, local save discovery, `default_cloud_root`. |
| `src/library/cloud_sync/plan.rs` | The baseline (`SyncBaseline`), local file facts and `plan_action`. |
| `src/library/cloud_sync/transfer.rs` | `CloudClient`: the RPCs, the `sync` engine and the per-file download/upload. |
| `src/library/cloud_sync/transport.rs` | HTTP plumbing: timeouts, retries, body limits, decompression, URL and header building. |

Unit tests are in `src/library/cloud_sync/tests/` (`body.rs`, `mtime.rs`, `outcome.rs`, `paths.rs`,
`plan.rs`, `retry.rs`).

### 2.1 Data structures

| Type | Location | Purpose |
|------|----------|---------|
| `CloudFileEntry` | `src/library/cloud_sync/types.rs:6` | One remote file as reported by `Cloud.EnumerateUserFiles`: `filename`, `timestamp` (epoch secs), `size`, optional `sha_hash` (Steam's `file_sha`). |
| `ConflictPolicy` | `src/library/cloud_sync/types.rs:16` | How a *diverged* file is handled: `Detect` (default: report, don't touch), `TakeCloud`, `TakeLocal`. |
| `SyncDirection` | `src/library/cloud_sync/types.rs:30` | Filters automatic transfers: `Down`, `Up`, `Both`. Conflicts are detected regardless. |
| `SyncConflict` | `src/library/cloud_sync/types.rs:41` | A divergent file surfaced for a user decision: local+cloud hash/size/timestamp and the resolved local path. `Serialize` for JSON output. |
| `SyncSkip` | `src/library/cloud_sync/types.rs:59` | A cloud file that could not be mapped to a local path (usually an unmapped root token): `filename`, `root_token`, `reason`. |
| `SyncFailure` | `src/library/cloud_sync/types.rs:71` | A transfer that was attempted and failed: `filename`, `direction` (`"down"`/`"up"`), `error`. One bad file is recorded, not fatal to the run. |
| `SyncOutcome` | `src/library/cloud_sync/types.rs:80` | Result of `sync`: `downloaded`, `uploaded` (filename lists), `conflicts`, `skipped` and `failed`. `has_conflicts()` / `has_skips()` / `has_failures()` and `skipped_tokens()` (distinct unmapped tokens for a summary). |
| `UfsSaveSpec` | `src/library/cloud_sync/types.rs:135` | One Auto-Cloud `ufs/savefiles` rule: `root` token, `path`, `pattern` glob, `recursive`. Used to discover not-yet-uploaded local saves. |
| `UfsRootOverride` | `src/library/cloud_sync/types.rs:144` | One `ufs/rootoverrides` rule: `root` token, `os` + `os_compare` (`=` default, or `!=`), `use_instead` token, `add_path`, and `path_transforms` (`find`/`replace` pairs). `applies_to(target_os)` matches the OS case-insensitively. |
| `UfsConfig` | `src/library/cloud_sync/types.rs:173` | An app's UFS section: `savefiles: Vec<UfsSaveSpec>` + `root_overrides: Vec<UfsRootOverride>`. |
| `BaselineEntry` | `src/library/cloud_sync/plan.rs:8` (module-private) | One file's last in-sync fingerprint: `hash`, `timestamp`, `size`. |
| `SyncBaseline` | `src/library/cloud_sync/plan.rs:19` (module-private) | Per-app map `filename → BaselineEntry`, the **remote cache** that lets a one-sided change be told from a true divergence. Persisted as JSON (see 2.5). |
| `PlannedAction` | `src/library/cloud_sync/plan.rs:89` (module-private) | `Skip` / `Download` / `Upload` / `Conflict`: the per-file decision. |
| `LocalInfo` | `src/library/cloud_sync/plan.rs:101` (module-private) | On-disk facts about a save: `hash`, `size`, `timestamp`. |
| `CloudPathResolver` | `src/library/cloud_sync/paths.rs:18` | Maps cloud filenames → real OS paths (see 2.6). Holds `remote_root`, optional `install_dir` and `wine_prefix`, the root overrides for the target OS, and an optional Steam ID for path placeholders. |
| `CloudClient` | `src/library/cloud_sync/transfer.rs:15` | The RPC client: a `steam_vent` `Connection`, the `steam_id`, and a `reqwest::Client` for the HTTP blob transfers. `new` (`:22`) sets the connection's RPC timeout to `CLOUD_RPC_TIMEOUT` (30 s) and builds the HTTP client with `cloud_http_client` (`src/library/cloud_sync/transport.rs:28`; 20 s connect, 60 s read timeout). |

### 2.2 Enumerate / Download / Upload (RPC layer)

All three use `steam_vent` service methods over the authenticated `Connection`,
plus a follow-up HTTP transfer to Steam's CDN-style blob endpoints.

| Operation | Method | RPC(s) |
|-----------|--------|--------|
| Enumerate | `get_file_list` `src/library/cloud_sync/transfer.rs:36` | `Cloud.EnumerateUserFiles` (`extended_details=true`) → `Vec<CloudFileEntry>`. |
| Download | `download_file` `src/library/cloud_sync/transfer.rs:320` | `Cloud.ClientFileDownload` returns host/path/headers, then an HTTP `GET` (`cloud_transfer_url` + `build_header_map`) fetches the bytes. |
| Upload | `upload_file` `src/library/cloud_sync/transfer.rs:383` | `Cloud.ClientBeginFileUpload` → `upload_blocks` (`:443`): per-block HTTP `PUT`/`POST` of each `block_request` slice → `Cloud.ClientCommitFileUpload`. Verifies `file_committed()` and errors otherwise. |

`upload_file` SHA-1s the payload, sends `file_size`, `raw_file_size`, `file_sha`,
`time_stamp`/`filename` in the begin request, honours `block_offset`/`block_length`
and `explicit_body_data` for chunked uploads, and maps `http_method()` 1→PUT, 2→POST.
`cloud_transfer_url` (`src/library/cloud_sync/transport.rs:249`) rejects the empty host/path Steam returns when a
transfer slot is unavailable.

`download_to` (`src/library/cloud_sync/transfer.rs:278`) and `upload_from` (`:305`) are the file-level wrappers used by
`sync` (through `apply_download` / `apply_upload`, which update the baseline and the
outcome, or record a `SyncFailure`): `download_to` creates parent dirs, writes the body,
then **stamps the mtime**. `upload_from` reads the bytes and calls `upload_file` with the
local mtime.

**Compressed downloads.** Steam may store a cloud file compressed and send it as a ZIP
holding the single real file. `maybe_decompress` (`src/library/cloud_sync/transport.rs:205`) decides by Steam's `file_sha`:
the raw body if it already matches, else the unzipped entry if that matches, else the raw
body with a warning. With no hash it unzips when `raw_file_size` differs from the stored
size. Unzipping (`unzip_single_entry` → `unzip_capped`, `:167`/`:172`) reads at most
`MAX_CLOUD_UNZIPPED` (1 GiB) and keeps the raw body if the entry is larger, and the
Steam-supplied size hint used to preallocate the buffer is capped at
`MAX_CLOUD_PREALLOC` (64 MiB), so a hostile or broken archive can't exhaust memory.

**Retries and timeouts.** HTTP transfers go through `retry_transfer(what, delays, op)`
(`src/library/cloud_sync/transport.rs:91`), which retries a failed attempt after each delay in `TRANSFER_BACKOFF`
(2 s, 4 s, 8 s, so up to four attempts) but only for transient failures:
`transfer_failure` classifies the first `reqwest::Error` in the chain, and `is_transient`
accepts connect errors, timeouts, body/decode errors and HTTP 429/5xx. Anything else fails
at once. Each attempt and each retried failure is logged with the attempt number.

- `download_to` retries the whole `download_file`, so every attempt asks
  `Cloud.ClientFileDownload` for a fresh signed URL.
- `upload_blocks` retries each block on its own URL. A block's request timeout is
  `upload_deadline(len)`: the size at a 32 KiB/s floor rate, at least 60 s.
- `upload_file` always sends `Cloud.ClientCommitFileUpload`, with
  `transfer_succeeded` set to whether all blocks went through, then returns the block
  error (if any) before checking `file_committed()`.
- `http_error` strips the URL from `reqwest` errors so signed transfer URLs never reach
  logs or error messages.

### 2.3 The sync algorithm: down then up

The single engine is `CloudClient::sync` (`src/library/cloud_sync/transfer.rs:110`). `sync_down`
(`:64`) and `sync_up` (`:77`) are thin direction-restricted wrappers, both using
`ConflictPolicy::Detect`.

Steps in `sync`:

1. **Enumerate** the cloud file list into `remote_map: HashMap<filename, CloudFileEntry>` (`:118`).
2. **Build the candidate set**: every cloud filename, *plus* local saves found by
   `discover_local_saves` (`src/library/cloud_sync/paths.rs:139`) from the `UfsSaveSpec`s that aren't in the cloud
   yet (so first-time uploads are included) (`transfer.rs:127`–`:134`).
3. **Load the baseline** for this app (`SyncBaseline::load`, `transfer.rs:136`).
4. For each candidate name, resolve its local path (`local_only` map for discovered
   saves, otherwise `resolver.resolve`, while unresolvable cloud files are warned about
   and recorded as a `SyncSkip`, `:141`–`:158`), read `LocalInfo`, and call `plan_action`
   (`:161`).
5. Apply the `PlannedAction`, filtered by `direction` (a `Download` is skipped when
   direction is `Up`, an `Upload` skipped when `Down`), updating the baseline and the
   `SyncOutcome` (`:162`–`:226`). A failed transfer becomes a `SyncFailure` and the loop
   moves on to the next file.
6. **Persist the baseline** (`baseline.save(appid)`) and return the outcome (`:229`).

**Down-then-up ordering is enforced at the call site, not inside `sync`.** The launch
flow runs a full `sync_down` *before* spawning the game and a full `sync_up` *after* it
exits (see §5), so freshly-pulled remote progress is on disk before play and freshly-
written local progress is pushed after.

### 2.4 Conflict handling & the baseline

`plan_action` (`src/library/cloud_sync/plan.rs:159`) is the decision core. With both copies present
and the cloud reporting a hash:

| local vs baseline | cloud vs baseline | Action |
|---|---|---|
| same hash on both sides | | `Skip` (content identical, timestamps ignored) |
| changed | unchanged | `Upload` |
| unchanged | changed | `Download` |
| changed | changed | `Conflict` |

- **No baseline yet** and the two copies differ → `Conflict` (we can't know which
  lineage is correct). `:169`–`:170` treat a missing baseline as "both changed".
- **Cloud reports no hash** → fall back to size+mtime: equal → `Skip`, else newer
  mtime wins the direction. Conflicts can't be detected in this branch (`:181`–`:189`).
- One-sided presence moves the only way it can (`Upload`/`Download`, `:192`–`:193`).

The baseline (`SyncBaseline`) is what distinguishes the normal play loop ("only local
changed, upload it") from genuine divergence. Without it every routine save would
either be flagged as a conflict or risk a clobber. After a `Skip` where both sides
exist, the agreed fingerprint is recorded (`src/library/cloud_sync/transfer.rs:162`–`:168`). After a transfer the moved
side's fingerprint becomes the new baseline.

On `Conflict` the `ConflictPolicy` decides (`src/library/cloud_sync/transfer.rs:185`–`:225`): `Detect` pushes a
`SyncConflict` and touches nothing. `TakeCloud`/`TakeLocal` perform the download/upload
and update the baseline accordingly. The `aurelia cloud sync --resolve cloud|local`
command (`CloudResolve`, `src/app/cli/args.rs:240`) maps to these policies.

### 2.5 Remote cache (baseline persistence)

`SyncBaseline` is the persisted "last agreed state" cache. It lives at
`<config_dir>/cloud_sync/<appid>.json` (`SyncBaseline::path_for`, `src/library/cloud_sync/plan.rs:24`),
loaded best-effort (corrupt/missing → empty default, `:30`) and saved as pretty JSON
with `crate::core::atomic::write_atomic` (`:52`), so an interrupted write never leaves a
truncated file. Load/save failures only `warn`: a lost cache degrades to first-sync conflict
detection, never a crash.

### 2.6 Cloud-path → local-path mapping

Auto-Cloud filenames embed the real save root as a leading `%Token%`, e.g.
`%WinAppDataLocalLow%SadSocket/9Kings/save.json`. `CloudPathResolver::resolve`
(`src/library/cloud_sync/paths.rs:94`) splits that token (`split_root_token`, `:209`) and
resolves it to an OS directory via `resolve_root` (`:109`), then applies the token's path
transforms to the rest of the name (`transform_path`, `:63`). Classic ISteamRemoteStorage names carry
no token and resolve under `remote_root` (`userdata/<accountid>/<appid>/remote`).

`resolve_root_token` is platform-split:

| Platform | Tokens (`src/library/cloud_sync/paths.rs`) |
|---|---|
| Windows (`:328`) | `GameInstall`, `WinMyDocuments`/`WinDocuments`, `WinAppDataLocal`, `WinAppDataLocalLow`, `WinAppDataRoaming`, `WinSavedGames` |
| Non-Windows (`:354`) | `GameInstall`, and the `%Win*%` tokens inside the wine prefix (`drive_c/users/steamuser/...`) set with `with_wine_prefix`; with no prefix they → `None` and the file is skipped with a warning. The rest go to `resolve_native_root_token`: on Linux (`:387`) `LinuxHome`, `LinuxXdgDataHome`, `LinuxXdgConfigHome`; on macOS (`:375`, since v0.4.0) `MacHome`, `MacAppSupport` (`~/Library/Application Support`), `MacDocuments`, `MacCaches` (`~/Library/Caches`) |

Since v0.4.0 the token is parsed into a `RootToken` (`paths.rs:237`), which lists every name
Steam uses, the Android and `Steam*` ones included, so an unknown token is told apart from a
known one Aurelia can't place on this OS. Names match in any case (`RootToken::from_name`,
`:317`): Steam does, and many PICS rules spell `GameInstall` as `gameinstall`.

**Root overrides.** `with_root_overrides(overrides, target_os)` keeps only the
`ufs/rootoverrides` rules that apply to the OS the game runs as (`"windows"`, `"linux"` or,
since v0.4.0, `"macos"`). For an overridden token, `resolve_root` resolves `use_instead` (or the token
itself) and appends `add_path`. `with_steam_id` enables `substitute_ids`, which fills
`{64BitSteamID}` and `{Steam3AccountID}` placeholders in `add_path` and in save-rule
paths. `discover_local_saves` searches `base + transform_path(spec.path)` but builds the
cloud name from the untransformed, normalized `spec.path` (`normalize_rel`), so uploaded
names match what Steam expects.

`join_relative` (`:225`) drops empty/`.`/`..` components so a crafted cloud filename
can't escape the base directory. `default_cloud_root` (`:401`) builds
`~/.local/share/Steam/userdata/<accountid>/<appid>` (on macOS, since v0.4.0,
`~/Library/Application Support/Steam/userdata/<accountid>/<appid>`). The launch flow appends `remote`
for the classic root (`src/steam_client/launch.rs:545`).

### 2.7 mtime stamping

`set_file_mtime_secs` (`src/library/cloud_sync/transfer.rs:7`) uses the standard library
(`std::fs::FileTimes` + `std::fs::set_times`) to stamp a downloaded save with the cloud's
`timestamp`; a failure is only logged. Without this, the very next `sync_up`
would see the just-downloaded file as "locally modified" and re-upload it (and Steam's
own comparison would keep flapping). `read_local_info` (`src/library/cloud_sync/plan.rs:119`) reads mtime
back as epoch seconds (`core::time::unix_secs`) for the size/mtime fallback path.

### 2.8 Sync switches

Two settings decide whether `play` syncs a game at all. Both live in `config.json`
(see [02](Architecture-02-Config-and-Models)):

| Switch | Field | Set with |
|---|---|---|
| Global | `LauncherConfig.enable_cloud_sync` (default `true`) | `aurelia config cloud-sync on\|off` (`cmd_config_cloud_sync`, `src/app/commands/config.rs:385`; without an argument it prints the setting and every per-game override) |
| Per game | `GameConfig.cloud_sync: Option<bool>` (default `None`) | `aurelia config game <appid> --cloud-sync auto\|on\|off` (`CloudSyncArg`, `src/app/cli/args.rs`; `auto` clears the override) |

`LauncherConfig::cloud_sync_enabled(app_id)` (`src/core/config.rs:264`) combines them:
the game's override if it has one, else the global switch. `play_game` asks it once
(see §5). The switches only affect the automatic sync around `play`: `aurelia cloud
sync` and `aurelia cloud list` do not read them and work with sync switched off.

---

## 3. `relocate.rs`: Moving installs between libraries

This module is pure filesystem + VDF-text logic. It does no Steam RPC. Used by
`SteamClient::plan_move` and `move_install` (`src/steam_client/manage.rs:151`, `:202`).

### 3.0 Move planning (`relocate/plan.rs`, v0.4.0)

Since v0.4.0 a move is checked in full before any byte moves, safe while Steam runs, then
run as a unit. `cmd_move` (`src/app/commands/install/relocate.rs:5`) calls `plan_move`,
prints the plan's warnings, stops Steam (`steam_guard_stop`), runs `move_install(plan)` and
saves the plan's `prefix_dir` change in the game's config.

`plan::plan_move(&MoveRequest, supports_symlinks)` (`plan.rs:132`) returns a `MovePlan`
(`:58`) or an error:

- The install dir must exist, the destination must have a `steamapps/`, and source and
  destination are compared as real paths (`canonicalize`, so `~/.steam/steam` matches the
  library it links to). A move into the same library is refused.
- **Duplicates**: an `appmanifest_<appid>.acf` already in the destination is refused unless
  `--unify` (`Unify`, `:30`): `Destination` keeps that copy, if it is fully installed, and
  deletes this one (a note names both build ids when they differ); `Source` sets the other
  copy's manifest and game folder aside (`<path>.aurelia-replaced`, `backup_path`) and replaces
  it. Leftovers from an earlier move are refused.
- A destination that isn't a registered library only warns.
- **Symlink-less libraries** (exFAT, FAT): when the destination can't hold symlinks, the game
  files are copied with their symlinks resolved (`LinkMode::Materialize`; dangling ones
  dropped, counted in the warning), and the Proton prefix, which needs symlinks, goes to the
  main library's `compatdata` (`prefix_library_root`); a prefix that can't live in any
  symlink-capable library stays where it is and is pinned through `PrefixDirChange::Set`.
- **Free space**: each step (game folder, prefix) on another volume must fit
  (`maybe_same_volume`, `fsutil::available_space`), so a full disk fails before the copy.

`plan::execute` (`plan.rs:404`) sets replaced copies aside, transfers each step with
`transfer_dir`, then moves the appmanifest. On any failure every transfer is rolled back
(`Transfer::rollback`: rename back, or delete the partial copy) and the set-aside copies are
restored. Only after success are the old copies deleted (`Transfer::commit`), so a
cross-drive move is lossless and leaves either the old or the new layout.

### 3.1 Sizing & moving bytes

| Function | Location | Behaviour |
|---|---|---|
| `dir_size` | `src/core/fsutil.rs:62` | Sum of all regular-file bytes under a path (0 if absent). Used to compute the progress total. A shared `core::fsutil` helper, not part of `relocate.rs`. |
| `transfer_dir` / `Transfer` | `src/library/relocate.rs:59`, `:32` | **Fast path:** atomic `std::fs::rename` (instant on the same volume) → report whole tree moved. **Fallback** (cross-volume): check free space, then `copy_dir`; a failed copy is deleted. Returns a `Transfer` the caller `commit`s (deletes a copied source) or `rollback`s (renames back or deletes the copy) (v0.4.0). |
| `move_dir_with_progress` | `src/library/relocate.rs:107` | `transfer_dir` + `commit`: the source is deleted only after a fully successful copy, so an interrupted move never loses the original. |
| `copy_dir` / `copy_file_chunked` | `src/library/relocate.rs:125`, `:233` | Recursive copy streaming progress, with one reused 4 MiB buffer across the whole tree, keeping modes and times. Symlinks are recreated (`LinkMode::Keep`) or replaced by what they point at (`Materialize`, up to 8 nested directory links); special files are skipped. |

### 3.2 Re-pointing Steam (`libraryfolders.vdf` / appmanifest)

| Function | Location | Behaviour |
|---|---|---|
| `find_libraryfolders_vdf` | `src/library/relocate.rs:273` | Finds the single `steamapps/libraryfolders.vdf` among candidate roots. |
| `update_libraryfolders_apps` | `src/library/relocate.rs:301` | Moves app `appid`'s entry from the `from`-library's `apps` block to the `to`-library's, editing only those two blocks and copying every other byte through unchanged. Preserves line endings/indentation. Returns `None` if the destination block can't be found unambiguously (caller leaves the file alone, and Steam reconciles from appmanifests on next launch). A missing source entry is fine (`found_from` is non-fatal, `:383`). |
| `normalize_path` / `parse_kv` / `leading_ws` | `:283`, `:404`, `:399` | VDF helpers: unescape doubled backslashes, unify separators, case-fold on Windows, and parse `"key" "value"` lines. |

`update_libraryfolders_apps` is a line-oriented state machine (`Folder::From`/`To`,
`src/library/relocate.rs:393`): it tracks the current folder's `path`, detects the `apps` key +
its `{`, inserts the moved entry at the top of the destination block, and drops the
source line for `appid`.

### 3.3 Relink / import (caller-side logic in `manage.rs`)

The actual orchestration lives in `src/steam_client/manage.rs`, using `relocate`:

- **`plan_move`** (`:151`) resolves the source layout and runs `plan::plan_move` on the
  blocking pool (§3.0). **`move_install(plan)`** (`:202`) then, in a `spawn_blocking`
  task, runs `plan::execute` (game folder, Proton prefix, appmanifest) and rewrites
  `libraryfolders.vdf` via `update_libraryfolders_apps` (the blocking task starts at
  `:213`). The new
  `libraryfolders.vdf` is written with `core::atomic::write_atomic`. Emits
  `DownloadProgressState::Moving` events.
- **`relink_install`** (`:334`, checked by `plan_relink`, `:294`): files already in place. Moves only the manifest and
  updates the VDF index via the shared `update_libraryfolders_for` helper
  (`src/steam_client/mod.rs:248`, which also writes the file atomically). Errors if the game files aren't already at the dest.
- **`import_install`** (`:451`, checked by `plan_import`, `:358`): registers an on-disk install Steam doesn't know about.
  It fetches depot/build info and `common/installdir` from PICS, refuses an `installdir`
  that is not one plain directory name (`is_safe_dir_name`, `src/core/paths.rs:8`, so a
  hostile appinfo can't point outside `steamapps/common`), writes a fresh
  `appmanifest_<appid>.acf`, and registers it in `libraryfolders.vdf`.

All three warn (don't fail) if the destination isn't a registered Steam library, and
require Steam not be running while the second half runs.

---

## 4. Key types, functions & cross-module interactions

| Caller | Calls | Files |
|---|---|---|
| `SteamClient::play_game` | `CloudClient::{new,sync_down,sync_up}`, `CloudPathResolver::{new,with_wine_prefix,with_root_overrides,with_steam_id}`, `default_cloud_root`, `fetch_ufs_config`, `game_save_prefix` | `src/steam_client/launch.rs:538`–`591` → `src/library/cloud_sync/` |
| `SteamClient::cloud_client` | `CloudClient::new` | `src/steam_client/client.rs:135` |
| `fetch_ufs_config` | `ufs_config_from_section` → `ufs_save_specs_from_section` + `ufs_root_overrides_from_section` | `src/steam_client/library.rs:260` → `src/steam_client/ufs.rs:78`, `:7`, `:36` |
| `cmd_cloud_sync` / `cmd_cloud_list` | `CloudClient::sync`, `default_cloud_root`, `CloudPathResolver::new`, `fetch_ufs_config`, `game_save_prefix`, `cloud_target_os`, `get_file_list` | `src/app/commands/cloud.rs:10`, `:217`, `:250` |
| `CloudResolve` → `ConflictPolicy` | enum conversion | `src/app/cli/args.rs:247` |
| `SteamClient::plan_move` / `move_install` | `relocate::plan::{plan_move,execute}`, `core::paths::library_supports_symlinks`, `relocate::{find_libraryfolders_vdf,update_libraryfolders_apps}` | `src/steam_client/manage.rs:151`, `:202` → `src/library/relocate/plan.rs`, `src/library/relocate.rs` |
| `relink_install` / `import_install` | `update_libraryfolders_for` (wraps `relocate`) | `src/steam_client/manage.rs:334`, `:451`, `src/steam_client/mod.rs:248` |

`UfsSaveSpec`s are parsed from the app's PICS appinfo `ufs/savefiles` section by
`ufs_save_specs_from_section` (`src/steam_client/ufs.rs:7`): each rule's `root`, `path`,
`pattern`/`recursive` come straight from the VDF (`recursive` accepts a string `"1"` or an
integer via `vdf_flag`), then feed `discover_local_saves`. `ufs/rootoverrides` entries are
parsed by `ufs_root_overrides_from_section` (`:36`, entries without a `root` are
skipped). `cmd_cloud_sync` decides the target OS like `play` would (`cloud_target_os`:
the selected launch entry's target, honouring the game's platform preference and forced
Proton; Windows by default) and passes the wine prefix only for a Windows target. That
prefix is `core::paths::game_save_prefix`, so a game with a custom prefix
(`config game --prefix`) is synced in `<prefix_dir>/pfx`.

---

## 5. Launch-relevant notes (umu integration)

Cloud sync is wired into `SteamClient::play_game`
(`src/steam_client/launch.rs:388`) and brackets the game process. **Where it sits
relative to the launch is load-bearing: umu integration must not disturb this
ordering.**

Sequence inside `play_game`:

1. `cloud_enabled = launcher_config.cloud_sync_enabled(app.app_id) && !self.is_offline()`
   (`launch.rs:538`). Gate: the sync switches (the game's `GameConfig.cloud_sync`
   override, else `LauncherConfig.enable_cloud_sync`, default `true`; see §2.8) and
   online status. When it is false, steps 2 and 4 are skipped entirely.
2. **Pre-launch (`sync_down`)**: `launch.rs:543`–`620`. Builds a `CloudClient`, fetches
   the app's `UfsConfig` (best-effort, empty on error) and builds a `CloudPathResolver`
   (`remote_root = default_cloud_root(...).join("remote")`, `install_dir =
   app.install_path`, the Proton prefix from `game_save_prefix` only when the game runs
   under Proton, the root overrides for the target OS (`windows`, `linux` or `macos`), and
   the account's Steam ID), runs `sync_down`, and keeps `ufs.savefiles` for the upload pass.
   **Conflict-safe and best-effort:** a divergent save is left untouched and a warning
   logged, unmapped files (`skipped`) are warned about with their root tokens, and failed
   downloads are logged as an error that suggests `aurelia cloud sync <appid> --down`. A
   sync error is logged and launch continues. The game runs against whatever is currently
   on disk.
3. **Spawn**: `launch.rs:623`. `spawn_windows_native` or `spawn_game_process` (the
   Proton/Wine path, and this is where umu would slot in). The launch is recorded for
   `aurelia stop` and `play_game` blocks on `child.wait()` on the blocking pool (`:682`), then keeps the
   running record while any process of the app survives the wrapper.
4. **Post-launch (`sync_up`)**: `launch.rs:705`, after the process exits and
   `running::clear`. Since v0.4.0 it first waits for the host Steam client's own exit upload
   (`core::steam_host::SteamExitSync`: marked before the spawn at `launch.rs:622`, waited on
   at `:701`; it follows `logs/gameprocess_log.txt` and `logs/cloud_log.txt` and gives up
   after at most 42 s), because the server refuses Steam's upload batch ("Too many pending")
   while one of Aurelia's uploads is open. Then it runs `sync_up` with the cached `cloud_client`,
   `resolver` and `specs`. Also best-effort: an upload failure is logged, never surfaced as a launch
   failure (it mirrors the pre-launch behaviour).

Integration guidance for umu: changes belong **inside step 3** (the
`spawn_game_process` path). Keep the `sync_down` (step 2) before the spawn and the
`sync_up` (step 4) after `child.wait()`. The cloud client/resolver/specs are captured
before launch and reused after exit, so the spawn mechanism can change freely as long
as it still produces a child to `wait()` on between the two sync calls. The manual
`aurelia cloud sync` / `aurelia cloud list` commands (`src/app/commands/cloud.rs:10`, `:250`) are
independent of the launch flow and of the sync switches.
