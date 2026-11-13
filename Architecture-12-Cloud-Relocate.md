# Cloud Sync & Install Relocation

This page documents two storage-management subsystems of Aurelia, the CLI Steam
launcher:

- **`src/library/cloud_sync.rs`**: Steam Cloud save synchronisation (enumerate, download,
  upload, conflict-safe reconciliation), invoked automatically around every launch.
- **`src/library/relocate.rs`**: the building blocks for moving an installed game between
  Steam library folders and re-pointing the Steam client at the new location.

Both modules are pure library code (`pub mod cloud_sync;` / `pub mod relocate;` in
`src/library/mod.rs:2` and `:6`). Neither talks to the launch pipeline directly:
they are driven by `SteamClient` methods and the `src/commands/` handlers.

---

## 1. Purpose & Role

| Module | Role | Driven by |
|--------|------|-----------|
| `cloud_sync.rs` | Keep on-disk save files in step with Steam Cloud. Pull cloud→local before a game runs, push local→cloud after it exits, never clobbering a divergent save. | `SteamClient::play_game` (auto), `aurelia cloud sync` / `aurelia cloud list` (`src/commands/cloud.rs:9`, `:247`) |
| `relocate.rs` | Move/copy a game's bytes between library volumes and edit `libraryfolders.vdf` so Steam recognises the new path. | `SteamClient::move_install` / `relink_install` / `import_install` (`src/steam_client/manage.rs:125`, `:302`, `:348`) |

---

## 2. `cloud_sync.rs` (Detailed)

### 2.1 Data structures

| Type | Location | Purpose |
|------|----------|---------|
| `CloudFileEntry` | `src/library/cloud_sync.rs:18` | One remote file as reported by `Cloud.EnumerateUserFiles`: `filename`, `timestamp` (epoch secs), `size`, optional `sha_hash` (Steam's `file_sha`). |
| `ConflictPolicy` | `src/library/cloud_sync.rs:28` | How a *diverged* file is handled: `Detect` (default: report, don't touch), `TakeCloud`, `TakeLocal`. |
| `SyncDirection` | `src/library/cloud_sync.rs:42` | Filters automatic transfers: `Down`, `Up`, `Both`. Conflicts are detected regardless. |
| `SyncConflict` | `src/library/cloud_sync.rs:53` | A divergent file surfaced for a user decision: local+cloud hash/size/timestamp and the resolved local path. `Serialize` for JSON output. |
| `SyncSkip` | `src/library/cloud_sync.rs:71` | A cloud file that could not be mapped to a local path (usually an unmapped root token): `filename`, `root_token`, `reason`. |
| `SyncFailure` | `src/library/cloud_sync.rs:83` | A transfer that was attempted and failed: `filename`, `direction` (`"down"`/`"up"`), `error`. One bad file is recorded, not fatal to the run. |
| `SyncOutcome` | `src/library/cloud_sync.rs:92` | Result of `sync`: `downloaded`, `uploaded` (filename lists), `conflicts`, `skipped` and `failed`. `has_conflicts()` / `has_skips()` / `has_failures()`, `is_incomplete()` (any skip or failure) and `skipped_tokens()` (distinct unmapped tokens for a summary). |
| `BaselineEntry` | `src/library/cloud_sync.rs:146` | One file's last in-sync fingerprint: `hash`, `timestamp`, `size`. |
| `SyncBaseline` | `src/library/cloud_sync.rs:157` | Per-app map `filename → BaselineEntry`, the **remote cache** that lets a one-sided change be told from a true divergence. Persisted as JSON (see 2.5). |
| `UfsSaveSpec` | `src/library/cloud_sync.rs:229` | One Auto-Cloud `ufs/savefiles` rule: `root` token, `path`, `pattern` glob, `recursive`. Used to discover not-yet-uploaded local saves. |
| `UfsRootOverride` | `src/library/cloud_sync.rs:238` | One `ufs/rootoverrides` rule: `root` token, `os` + `os_compare` (`=` default, or `!=`), `use_instead` token, `add_path`, and `path_transforms` (`find`/`replace` pairs). `applies_to(target_os)` matches the OS case-insensitively. |
| `UfsConfig` | `src/library/cloud_sync.rs:267` | An app's UFS section: `savefiles: Vec<UfsSaveSpec>` + `root_overrides: Vec<UfsRootOverride>`. |
| `CloudPathResolver` | `src/library/cloud_sync.rs:285` | Maps cloud filenames → real OS paths (see 2.6). Holds `remote_root`, optional `install_dir` and `wine_prefix`, the root overrides for the target OS, and an optional Steam ID for path placeholders. |
| `PlannedAction` | `src/library/cloud_sync.rs:557` (private) | `Skip` / `Download` / `Upload` / `Conflict`: the per-file decision. |
| `LocalInfo` | `src/library/cloud_sync.rs:569` (private) | On-disk facts about a save: `hash`, `size`, `timestamp`. |
| `CloudClient` | `src/library/cloud_sync.rs:676` | The RPC client: a `steam_vent` `Connection`, the `steam_id`, and a `reqwest::Client` for the HTTP blob transfers. `new` (`:788`) sets the connection's RPC timeout to `CLOUD_RPC_TIMEOUT` (30 s) and builds the HTTP client with `cloud_http_client` (20 s connect, 60 s read timeout). |

### 2.2 Enumerate / Download / Upload (RPC layer)

All three use `steam_vent` service methods over the authenticated `Connection`,
plus a follow-up HTTP transfer to Steam's CDN-style blob endpoints.

| Operation | Method | RPC(s) |
|-----------|--------|--------|
| Enumerate | `get_file_list` `src/library/cloud_sync.rs:802` | `Cloud.EnumerateUserFiles` (`extended_details=true`) → `Vec<CloudFileEntry>`. |
| Download | `download_file` `src/library/cloud_sync.rs:1086` | `Cloud.ClientFileDownload` returns host/path/headers, then an HTTP `GET` (`cloud_transfer_url` + `build_header_map`) fetches the bytes. |
| Upload | `upload_file` `src/library/cloud_sync.rs:1151` | `Cloud.ClientBeginFileUpload` → `upload_blocks` (`:1211`): per-block HTTP `PUT`/`POST` of each `block_request` slice → `Cloud.ClientCommitFileUpload`. Verifies `file_committed()` and errors otherwise. |

`upload_file` SHA-1s the payload, sends `file_size`, `raw_file_size`, `file_sha`,
`time_stamp`/`filename` in the begin request, honours `block_offset`/`block_length`
and `explicit_body_data` for chunked uploads, and maps `http_method()` 1→PUT, 2→POST.
`cloud_transfer_url` (`:1369`) rejects the empty host/path Steam returns when a
transfer slot is unavailable.

`download_to` (`:1044`) and `upload_from` (`:1071`) are the file-level wrappers used by
`sync` (through `apply_download` / `apply_upload`, which update the baseline and the
outcome, or record a `SyncFailure`): `download_to` creates parent dirs, writes the body,
then **stamps the mtime**. `upload_from` reads the bytes and calls `upload_file` with the
local mtime.

**Compressed downloads.** Steam may store a cloud file compressed and send it as a ZIP
holding the single real file. `maybe_decompress` (`:1325`) decides by Steam's `file_sha`:
the raw body if it already matches, else the unzipped entry if that matches, else the raw
body with a warning. With no hash it unzips when `raw_file_size` differs from the stored
size. Unzipping (`unzip_single_entry` → `unzip_capped`, `:1287`/`:1292`) reads at most
`MAX_CLOUD_UNZIPPED` (1 GiB) and keeps the raw body if the entry is larger, and the
Steam-supplied size hint used to preallocate the buffer is capped at
`MAX_CLOUD_PREALLOC` (64 MiB), so a hostile or broken archive can't exhaust memory.

**Retries and timeouts.** HTTP transfers go through `retry_transfer(what, delays, op)`
(`:763`), which retries a failed attempt after each delay in `TRANSFER_BACKOFF`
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

The single engine is `CloudClient::sync` (`src/library/cloud_sync.rs:876`). `sync_down`
(`:830`) and `sync_up` (`:843`) are thin direction-restricted wrappers, both using
`ConflictPolicy::Detect`.

Steps in `sync`:

1. **Enumerate** the cloud file list into `remote_map: HashMap<filename, CloudFileEntry>` (`:884`).
2. **Build the candidate set**: every cloud filename, *plus* local saves found by
   `discover_local_saves` (`:403`) from the `UfsSaveSpec`s that aren't in the cloud
   yet (so first-time uploads are included) (`:893`–`:900`).
3. **Load the baseline** for this app (`SyncBaseline::load`, `:902`).
4. For each candidate name, resolve its local path (`local_only` map for discovered
   saves, otherwise `resolver.resolve`, while unresolvable cloud files are warned about
   and recorded as a `SyncSkip`, `:909`–`:922`), read `LocalInfo`, and call `plan_action`
   (`:927`).
5. Apply the `PlannedAction`, filtered by `direction` (a `Download` is skipped when
   direction is `Up`, an `Upload` skipped when `Down`), updating the baseline and the
   `SyncOutcome` (`:928`–`:992`). A failed transfer becomes a `SyncFailure` and the loop
   moves on to the next file.
6. **Persist the baseline** (`baseline.save(appid)`) and return the outcome (`:995`).

**Down-then-up ordering is enforced at the call site, not inside `sync`.** The launch
flow runs a full `sync_down` *before* spawning the game and a full `sync_up` *after* it
exits (see §5), so freshly-pulled remote progress is on disk before play and freshly-
written local progress is pushed after.

### 2.4 Conflict handling & the baseline

`plan_action` (`src/library/cloud_sync.rs:628`) is the decision core. With both copies present
and the cloud reporting a hash:

| local vs baseline | cloud vs baseline | Action |
|---|---|---|
| same hash on both sides | | `Skip` (content identical, timestamps ignored) |
| changed | unchanged | `Upload` |
| unchanged | changed | `Download` |
| changed | changed | `Conflict` |

- **No baseline yet** and the two copies differ → `Conflict` (we can't know which
  lineage is correct). `:638`–`:639` treat a missing baseline as "both changed".
- **Cloud reports no hash** → fall back to size+mtime: equal → `Skip`, else newer
  mtime wins the direction. Conflicts can't be detected in this branch (`:650`–`:658`).
- One-sided presence moves the only way it can (`Upload`/`Download`, `:661`–`:662`).

The baseline (`SyncBaseline`) is what distinguishes the normal play loop ("only local
changed, upload it") from genuine divergence. Without it every routine save would
either be flagged as a conflict or risk a clobber. After a `Skip` where both sides
exist, the agreed fingerprint is recorded (`:928`–`:934`). After a transfer the moved
side's fingerprint becomes the new baseline.

On `Conflict` the `ConflictPolicy` decides (`:951`–`:991`): `Detect` pushes a
`SyncConflict` and touches nothing. `TakeCloud`/`TakeLocal` perform the download/upload
and update the baseline accordingly. The `aurelia cloud sync --resolve cloud|local`
command (`CloudResolve`, `src/cli.rs:1311`) maps to these policies.

### 2.5 Remote cache (baseline persistence)

`SyncBaseline` is the persisted "last agreed state" cache. It lives at
`<config_dir>/cloud_sync/<appid>.json` (`SyncBaseline::path_for`, `src/library/cloud_sync.rs:162`),
loaded best-effort (corrupt/missing → empty default, `:168`) and saved as pretty JSON
with `crate::core::atomic::write_atomic` (`:178`), so an interrupted write never leaves a
truncated file. Load/save failures only `warn`: a lost cache degrades to first-sync conflict
detection, never a crash.

### 2.6 Cloud-path → local-path mapping

Auto-Cloud filenames embed the real save root as a leading `%Token%`, e.g.
`%WinAppDataLocalLow%SadSocket/9Kings/save.json`. `CloudPathResolver::resolve`
(`src/library/cloud_sync.rs:361`) splits that token (`split_root_token`, `:472`) and
resolves it to an OS directory via `resolve_root` (`:376`), then applies the token's path
transforms to the rest of the name (`transform_path`, `:330`). Classic ISteamRemoteStorage names carry
no token and resolve under `remote_root` (`userdata/<accountid>/<appid>/remote`).

`resolve_root_token` is platform-split:

| Platform | Tokens (`src/library/cloud_sync.rs`) |
|---|---|
| Windows (`:502`) | `GameInstall`, `WinMyDocuments`/`WinDocuments`, `WinAppDataLocal`, `WinAppDataLocalLow`, `WinAppDataRoaming`, `WinSavedGames` |
| Non-Windows (`:528`) | `GameInstall`, `LinuxHome`, `LinuxXdgDataHome`, `LinuxXdgConfigHome`. `%Win*%` tokens resolve inside the wine prefix (`drive_c/users/steamuser/...`) set with `with_wine_prefix`. With no prefix they → `None` and the file is skipped with a warning |

**Root overrides.** `with_root_overrides(overrides, target_os)` keeps only the
`ufs/rootoverrides` rules that apply to the OS the game runs as (`"windows"` or
`"linux"`). For an overridden token, `resolve_root` resolves `use_instead` (or the token
itself) and appends `add_path`. `with_steam_id` enables `substitute_ids`, which fills
`{64BitSteamID}` and `{Steam3AccountID}` placeholders in `add_path` and in save-rule
paths. `discover_local_saves` searches `base + transform_path(spec.path)` but builds the
cloud name from the untransformed, normalized `spec.path` (`normalize_rel`), so uploaded
names match what Steam expects.

`join_relative` (`:488`) drops empty/`.`/`..` components so a crafted cloud filename
can't escape the base directory. `default_cloud_root` (`:1393`) builds
`~/.local/share/Steam/userdata/<accountid>/<appid>`. The launch flow appends `remote`
for the classic root (`src/steam_client/launch.rs:410`).

### 2.7 mtime stamping (`filetime` crate)

`set_file_mtime_secs` (`src/library/cloud_sync.rs:669`) uses `filetime::set_file_mtime` to stamp
a downloaded save with the cloud's `timestamp`. Without this, the very next `sync_up`
would see the just-downloaded file as "locally modified" and re-upload it (and Steam's
own comparison would keep flapping). `read_local_info` (`:587`) reads mtime back as
epoch seconds for the size/mtime fallback path.

---

## 3. `relocate.rs`: Moving installs between libraries

This module is pure filesystem + VDF-text logic. It does no Steam RPC. Used by
`SteamClient::move_install` (`src/steam_client/manage.rs:125`).

### 3.1 Sizing & moving bytes

| Function | Location | Behaviour |
|---|---|---|
| `dir_size` | `src/library/relocate.rs:17` | Sum of all regular-file bytes under a path (0 if absent). Used to compute the progress total. |
| `move_dir_with_progress` | `src/library/relocate.rs:35` | **Fast path:** atomic `std::fs::rename` (instant on the same volume) → report whole tree moved. **Fallback** (cross-volume): `copy_dir` then `remove_dir_all(src)`: the source is deleted only after a fully successful copy, so an interrupted move never loses the original. |
| `copy_dir` / `copy_file_chunked` | `src/library/relocate.rs:60`, `:83` | Recursive copy streaming progress, with one reused 4 MiB buffer across the whole tree. Symlinks/special files are skipped. |

### 3.2 Re-pointing Steam (`libraryfolders.vdf` / appmanifest)

| Function | Location | Behaviour |
|---|---|---|
| `find_libraryfolders_vdf` | `src/library/relocate.rs:115` | Finds the single `steamapps/libraryfolders.vdf` among candidate roots. |
| `update_libraryfolders_apps` | `src/library/relocate.rs:143` | Moves app `appid`'s entry from the `from`-library's `apps` block to the `to`-library's, editing only those two blocks and copying every other byte through unchanged. Preserves line endings/indentation. Returns `None` if the destination block can't be found unambiguously (caller leaves the file alone, and Steam reconciles from appmanifests on next launch). A missing source entry is fine (`found_from` is non-fatal, `:225`). |
| `normalize_path` / `parse_kv` / `leading_ws` | `:125`, `:246`, `:241` | VDF helpers: unescape doubled backslashes, unify separators, case-fold on Windows, and parse `"key" "value"` lines. |

`update_libraryfolders_apps` is a line-oriented state machine (`Folder::From`/`To`,
`src/library/relocate.rs:235`): it tracks the current folder's `path`, detects the `apps` key +
its `{`, inserts the moved entry at the top of the destination block, and drops the
source line for `appid`.

### 3.3 Relink / import (caller-side logic in `manage.rs`)

The actual orchestration lives in `src/steam_client/manage.rs`, using `relocate`:

- **`move_install`** (`:125`): validates source/dest layout, then in a
  `spawn_blocking` task: sizes, moves `steamapps/common/<installdir>`, moves
  `steamapps/compatdata/<appid>` (Proton prefix) if present, copies+removes the
  `appmanifest_<appid>.acf`, and rewrites `libraryfolders.vdf` via
  `update_libraryfolders_apps` (`:181`–`:241`). Emits `DownloadProgress::Moving` events.
- **`relink_install`** (`:302`): files already in place. Moves only the manifest and
  updates the VDF index via the shared `update_libraryfolders_for` helper
  (`src/steam_client.rs:1231`). Errors if the game files aren't already at the dest.
- **`import_install`** (`:348`): registers an on-disk install Steam doesn't know about.
  It fetches depot/build info and `common/installdir` from PICS, refuses an `installdir`
  that is not one plain directory name (`is_safe_dir_name`, `src/core/utils.rs:74`, so a
  hostile appinfo can't point outside `steamapps/common`), writes a fresh
  `appmanifest_<appid>.acf`, and registers it in `libraryfolders.vdf`.

All three warn (don't fail) if the destination isn't a registered Steam library, and
require Steam not be running during the operation.

---

## 4. Key types, functions & cross-module interactions

| Caller | Calls | Files |
|---|---|---|
| `SteamClient::play_game` | `CloudClient::{new,sync_down,sync_up}`, `CloudPathResolver::{new,with_wine_prefix,with_root_overrides,with_steam_id}`, `default_cloud_root`, `fetch_ufs_config`, `game_save_prefix` | `src/steam_client/launch.rs:403`–`556` → `src/library/cloud_sync.rs` |
| `SteamClient::cloud_client` | `CloudClient::new` | `src/steam_client/client.rs:107` |
| `fetch_ufs_config` | `ufs_config_from_section` → `ufs_save_specs_from_section` + `ufs_root_overrides_from_section` | `src/steam_client/library.rs:253` → `src/steam_client.rs:1942`, `:1871`, `:1900` |
| `cmd_cloud_sync` / `cmd_cloud_list` | `CloudClient::sync`, `default_cloud_root`, `CloudPathResolver::new`, `fetch_ufs_config`, `cloud_target_os`, `get_file_list` | `src/commands/cloud.rs:9`, `:216`, `:247` |
| `CloudResolve` → `ConflictPolicy` | enum conversion | `src/cli.rs:1318` |
| `SteamClient::move_install` | `relocate::{dir_size,move_dir_with_progress,find_libraryfolders_vdf,update_libraryfolders_apps}` | `src/steam_client/manage.rs:181`–`241` → `src/library/relocate.rs` |
| `relink_install` / `import_install` | `update_libraryfolders_for` (wraps `relocate`) | `src/steam_client/manage.rs:302`, `:348`, `src/steam_client.rs:1231` |

`UfsSaveSpec`s are parsed from the app's PICS appinfo `ufs/savefiles` section by
`ufs_save_specs_from_section` (`src/steam_client.rs:1871`): each rule's `root`, `path`,
`pattern`/`recursive` come straight from the VDF (`recursive` accepts a string `"1"` or an
integer via `vdf_flag`), then feed `discover_local_saves`. `ufs/rootoverrides` entries are
parsed by `ufs_root_overrides_from_section` (`:1900`, entries without a `root` are
skipped). `cmd_cloud_sync` decides the target OS like `play` would (`cloud_target_os`:
the selected launch entry's target, honouring the game's platform preference and forced
Proton; Windows by default) and passes the wine prefix only for a Windows target.

---

## 5. Launch-relevant notes (umu integration)

Cloud sync is wired into `SteamClient::play_game`
(`src/steam_client/launch.rs:286`) and brackets the game process. **Where it sits
relative to the launch is load-bearing: umu integration must not disturb this
ordering.**

Sequence inside `play_game`:

1. `cloud_enabled = launcher_config.enable_cloud_sync && !self.is_offline()`
   (`launch.rs:403`). Gate: config flag (`LauncherConfig.enable_cloud_sync` in
   `src/core/config.rs`, default `true`) and online status.
2. **Pre-launch (`sync_down`)**: `launch.rs:403`–`478`. Builds a `CloudClient`, fetches
   the app's `UfsConfig` (best-effort, empty on error) and builds a `CloudPathResolver`
   (`remote_root = default_cloud_root(...).join("remote")`, `install_dir =
   app.install_path`, the Proton prefix from `game_save_prefix` only when the game runs
   under Proton, the root overrides for `windows` or `linux`, and the account's Steam
   ID), runs `sync_down`, and keeps `ufs.savefiles` for the upload pass.
   **Conflict-safe and best-effort:** a divergent save is left untouched and a warning
   logged, unmapped files (`skipped`) are warned about with their root tokens, and failed
   downloads are logged as an error that suggests `aurelia cloud sync <appid> --down`. A
   sync error is logged and launch continues. The game runs against whatever is currently
   on disk.
3. **Spawn**: `launch.rs:484`. `spawn_windows_native` or `spawn_game_process` (the
   Proton/Wine path, and this is where umu would slot in). The launch is recorded for
   `aurelia stop` and `play_game` blocks on `child.wait()` on the blocking pool (`:535`), then keeps the
   running record while any process of the app survives the wrapper.
4. **Post-launch (`sync_up`)**: `launch.rs:551`, after the process exits and
   `running::clear`. Runs `sync_up` with the cached `cloud_client`, `resolver` and
   `specs`. Also best-effort: an upload failure is logged, never surfaced as a launch
   failure (it mirrors the pre-launch behaviour).

Integration guidance for umu: changes belong **inside step 3** (the
`spawn_game_process` path). Keep the `sync_down` (step 2) before the spawn and the
`sync_up` (step 4) after `child.wait()`. The cloud client/resolver/specs are captured
before launch and reused after exit, so the spawn mechanism can change freely as long
as it still produces a child to `wait()` on between the two sync calls. The manual
`aurelia cloud sync` / `aurelia cloud list` commands (`src/commands/cloud.rs:9`, `:247`) are
independent of the launch flow.
