# Cloud Sync & Install Relocation

This page documents two storage-management subsystems of Aurelia, the CLI Steam
launcher:

- **`src/cloud_sync.rs`**: Steam Cloud save synchronisation (enumerate, download,
  upload, conflict-safe reconciliation), invoked automatically around every launch.
- **`src/relocate.rs`**: the building blocks for moving an installed game between
  Steam library folders and re-pointing the Steam client at the new location.

Both modules are pure library code (`pub mod cloud_sync;` / `pub mod relocate;` in
`src/lib.rs:1` and `src/lib.rs:11`). Neither talks to the launch pipeline directly:
they are driven by `SteamClient` methods and `main.rs` commands.

---

## 1. Purpose & Role

| Module | Role | Driven by |
|--------|------|-----------|
| `cloud_sync.rs` | Keep on-disk save files in step with Steam Cloud. Pull cloud→local before a game runs, push local→cloud after it exits, never clobbering a divergent save. | `SteamClient::play_game` (auto), `aurelia cloud sync` / `aurelia cloud list` (`src/main.rs:4153`, `:4263`) |
| `relocate.rs` | Move/copy a game's bytes between library volumes and edit `libraryfolders.vdf` so Steam recognises the new path. | `SteamClient::move_install` / `relink_install` / `import_install` (`src/steam_client/manage.rs:108`, `:282`, `:328`) |

---

## 2. `cloud_sync.rs` (Detailed)

### 2.1 Data structures

| Type | Location | Purpose |
|------|----------|---------|
| `CloudFileEntry` | `src/cloud_sync.rs:16` | One remote file as reported by `Cloud.EnumerateUserFiles`: `filename`, `timestamp` (epoch secs), `size`, optional `sha_hash` (Steam's `file_sha`). |
| `ConflictPolicy` | `src/cloud_sync.rs:26` | How a *diverged* file is handled: `Detect` (default: report, don't touch), `TakeCloud`, `TakeLocal`. |
| `SyncDirection` | `src/cloud_sync.rs:40` | Filters automatic transfers: `Down`, `Up`, `Both`. Conflicts are detected regardless. |
| `SyncConflict` | `src/cloud_sync.rs:51` | A divergent file surfaced for a user decision: local+cloud hash/size/timestamp and the resolved local path. `Serialize` for JSON output. |
| `SyncOutcome` | `src/cloud_sync.rs:64` | Result of `sync`: `downloaded`, `uploaded` (filename lists) and `conflicts`. `has_conflicts()` at `:72`. |
| `BaselineEntry` | `src/cloud_sync.rs:79` | One file's last in-sync fingerprint: `hash`, `timestamp`, `size`. |
| `SyncBaseline` | `src/cloud_sync.rs:90` | Per-app map `filename → BaselineEntry`, the **remote cache** that lets a one-sided change be told from a true divergence. Persisted as JSON (see 2.5). |
| `UfsSaveSpec` | `src/cloud_sync.rs:160` | One Auto-Cloud `ufs/savefiles` rule: `root` token, `path`, `pattern` glob, `recursive`. Used to discover not-yet-uploaded local saves. |
| `CloudPathResolver` | `src/cloud_sync.rs:176` | Maps cloud filenames → real OS paths (see 2.6). Holds `remote_root` and optional `install_dir`. |
| `PlannedAction` | `src/cloud_sync.rs:337` (private) | `Skip` / `Download` / `Upload` / `Conflict`: the per-file decision. |
| `LocalInfo` | `src/cloud_sync.rs:350` (private) | On-disk facts about a save: `hash`, `size`, `timestamp`. |
| `CloudClient` | `src/cloud_sync.rs:457` | The RPC client: a `steam_vent` `Connection`, the `steam_id`, and a `reqwest::Client` for the HTTP blob transfers. |

### 2.2 Enumerate / Download / Upload (RPC layer)

All three use `steam_vent` service methods over the authenticated `Connection`,
plus a follow-up HTTP transfer to Steam's CDN-style blob endpoints.

| Operation | Method | RPC(s) |
|-----------|--------|--------|
| Enumerate | `get_file_list` `src/cloud_sync.rs:477` | `Cloud.EnumerateUserFiles` (`extended_details=true`) → `Vec<CloudFileEntry>`. |
| Download | `download_file` `src/cloud_sync.rs:686` | `Cloud.ClientFileDownload` returns host/path/headers, then an HTTP `GET` (`cloud_transfer_url` + `build_header_map`) fetches the bytes. |
| Upload | `upload_file` `src/cloud_sync.rs:729` | `Cloud.ClientBeginFileUpload` → per-block HTTP `PUT`/`POST` of each `block_request` slice → `Cloud.ClientCommitFileUpload`. Verifies `file_committed()` and errors otherwise (`:813`). |

`upload_file` SHA-1s the payload, sends `file_size`, `raw_file_size`, `file_sha`,
`time_stamp`/`filename` in the begin request, honours `block_offset`/`block_length`
and `explicit_body_data` for chunked uploads, and maps `http_method()` 1→PUT, 2→POST.
`cloud_transfer_url` (`:826`) rejects the empty host/path Steam returns when a
transfer slot is unavailable.

`download_to` (`:648`) and `upload_from` (`:671`) are the file-level wrappers used by
`sync`: `download_to` creates parent dirs, writes the body, then **stamps the mtime**.
`upload_from` reads the bytes and calls `upload_file` with the local mtime.

### 2.3 The sync algorithm: down then up

The single engine is `CloudClient::sync` (`src/cloud_sync.rs:539`). `sync_down`
(`:505`) and `sync_up` (`:512`) are thin direction-restricted wrappers, both using
`ConflictPolicy::Detect`.

Steps in `sync`:

1. **Enumerate** the cloud file list into `remote_map: HashMap<filename, CloudFileEntry>` (`:547`).
2. **Build the candidate set**: every cloud filename, *plus* local saves found by
   `discover_local_saves` (`:216`) from the `UfsSaveSpec`s that aren't in the cloud
   yet (so first-time uploads are included) (`:556`–`:563`).
3. **Load the baseline** for this app (`SyncBaseline::load`, `:565`).
4. For each candidate name, resolve its local path (`local_only` map for discovered
   saves, otherwise `resolver.resolve`, while unresolvable cloud files are warned and
   skipped, `:572`–`:578`), read `LocalInfo`, and call `plan_action` (`:582`).
5. Apply the `PlannedAction`, filtered by `direction` (a `Download` is skipped when
   direction is `Up`, an `Upload` skipped when `Down`), updating the baseline and the
   `SyncOutcome` (`:583`–`:639`).
6. **Persist the baseline** (`baseline.save(appid)`) and return the outcome (`:642`).

**Down-then-up ordering is enforced at the call site, not inside `sync`.** The launch
flow runs a full `sync_down` *before* spawning the game and a full `sync_up` *after* it
exits (see §5), so freshly-pulled remote progress is on disk before play and freshly-
written local progress is pushed after.

### 2.4 Conflict handling & the baseline

`plan_action` (`src/cloud_sync.rs:409`) is the decision core. With both copies present
and the cloud reporting a hash:

| local vs baseline | cloud vs baseline | Action |
|---|---|---|
| same hash on both sides | | `Skip` (content identical, timestamps ignored) |
| changed | unchanged | `Upload` |
| unchanged | changed | `Download` |
| changed | changed | `Conflict` |

- **No baseline yet** and the two copies differ → `Conflict` (we can't know which
  lineage is correct). `:419`–`:421` treat a missing baseline as "both changed".
- **Cloud reports no hash** → fall back to size+mtime: equal → `Skip`, else newer
  mtime wins the direction. Conflicts can't be detected in this branch (`:431`–`:439`).
- One-sided presence moves the only way it can (`Upload`/`Download`, `:442`–`:443`).

The baseline (`SyncBaseline`) is what distinguishes the normal play loop ("only local
changed, upload it") from genuine divergence. Without it every routine save would
either be flagged as a conflict or risk a clobber. After a `Skip` where both sides
exist, the agreed fingerprint is recorded (`:586`–`:588`). After a transfer the moved
side's fingerprint becomes the new baseline.

On `Conflict` the `ConflictPolicy` decides (`:610`–`:638`): `Detect` pushes a
`SyncConflict` and touches nothing. `TakeCloud`/`TakeLocal` perform the download/upload
and update the baseline accordingly. The `aurelia cloud sync --resolve cloud|local`
command (`src/main.rs:652`) maps to these policies.

### 2.5 Remote cache (baseline persistence)

`SyncBaseline` is the persisted "last agreed state" cache. It lives at
`<config_dir>/cloud_sync/<appid>.json` (`SyncBaseline::path_for`, `src/cloud_sync.rs:96`),
loaded best-effort (corrupt/missing → empty default, `:102`) and saved as pretty JSON
(`:112`). Load/save failures only `warn`: a lost cache degrades to first-sync conflict
detection, never a crash.

### 2.6 Cloud-path → local-path mapping

Auto-Cloud filenames embed the real save root as a leading `%Token%`, e.g.
`%WinAppDataLocalLow%SadSocket/9Kings/save.json`. `CloudPathResolver::resolve`
(`src/cloud_sync.rs:191`) splits that token (`split_root_token`, `:278`) and resolves
it to an OS directory via `resolve_root_token`. Classic ISteamRemoteStorage names carry
no token and resolve under `remote_root` (`userdata/<accountid>/<appid>/remote`).

`resolve_root_token` is platform-split:

| Platform | Tokens (`src/cloud_sync.rs`) |
|---|---|
| Windows (`:300`) | `GameInstall`, `WinMyDocuments`/`WinDocuments`, `WinAppDataLocal`, `WinAppDataLocalLow`, `WinAppDataRoaming`, `WinSavedGames` |
| Non-Windows (`:320`) | `GameInstall`, `LinuxHome`, `LinuxXdgDataHome`, `LinuxXdgConfigHome`. `%Win*%` tokens → `None` (Proton-prefix paths aren't tracked here, so the file is skipped with a warning) |

`join_relative` (`:286`) drops empty/`.`/`..` components so a crafted cloud filename
can't escape the base directory. `default_cloud_root` (`:850`) builds
`~/.local/share/Steam/userdata/<accountid>/<appid>`. The launch flow appends `remote`
for the classic root (`src/steam_client/launch.rs:108`).

### 2.7 mtime stamping (`filetime` crate)

`set_file_mtime_secs` (`src/cloud_sync.rs:450`) uses `filetime::set_file_mtime` to stamp
a downloaded save with the cloud's `timestamp`. Without this, the very next `sync_up`
would see the just-downloaded file as "locally modified" and re-upload it (and Steam's
own comparison would keep flapping). `read_local_info` (`:368`) reads mtime back as
epoch seconds for the size/mtime fallback path.

---

## 3. `relocate.rs`: Moving installs between libraries

This module is pure filesystem + VDF-text logic. It does no Steam RPC. Used by
`SteamClient::move_install` (`src/steam_client/manage.rs:108`).

### 3.1 Sizing & moving bytes

| Function | Location | Behaviour |
|---|---|---|
| `dir_size` | `src/relocate.rs:17` | Sum of all regular-file bytes under a path (0 if absent). Used to compute the progress total. |
| `move_dir_with_progress` | `src/relocate.rs:35` | **Fast path:** atomic `std::fs::rename` (instant on the same volume) → report whole tree moved. **Fallback** (cross-volume): `copy_dir` then `remove_dir_all(src)`: the source is deleted only after a fully successful copy, so an interrupted move never loses the original. |
| `copy_dir` / `copy_file_chunked` | `src/relocate.rs:60`, `:83` | Recursive copy streaming progress, with one reused 4 MiB buffer across the whole tree. Symlinks/special files are skipped. |

### 3.2 Re-pointing Steam (`libraryfolders.vdf` / appmanifest)

| Function | Location | Behaviour |
|---|---|---|
| `find_libraryfolders_vdf` | `src/relocate.rs:111` | Finds the single `steamapps/libraryfolders.vdf` among candidate roots. |
| `update_libraryfolders_apps` | `src/relocate.rs:139` | Moves app `appid`'s entry from the `from`-library's `apps` block to the `to`-library's, editing only those two blocks and copying every other byte through unchanged. Preserves line endings/indentation. Returns `None` if the destination block can't be found unambiguously (caller leaves the file alone, and Steam reconciles from appmanifests on next launch). A missing source entry is fine (`found_from` is non-fatal, `:221`). |
| `normalize_path` / `parse_kv` / `leading_ws` | `:121`, `:242`, `:237` | VDF helpers: unescape doubled backslashes, unify separators, case-fold on Windows, and parse `"key" "value"` lines. |

`update_libraryfolders_apps` is a line-oriented state machine (`Folder::From`/`To`,
`src/relocate.rs:230`): it tracks the current folder's `path`, detects the `apps` key +
its `{`, inserts the moved entry at the top of the destination block, and drops the
source line for `appid`.

### 3.3 Relink / import (caller-side logic in `manage.rs`)

The actual orchestration lives in `src/steam_client/manage.rs`, using `relocate`:

- **`move_install`** (`:108`): validates source/dest layout, then in a
  `spawn_blocking` task: sizes, moves `steamapps/common/<installdir>`, moves
  `steamapps/compatdata/<appid>` (Proton prefix) if present, copies+removes the
  `appmanifest_<appid>.acf`, and rewrites `libraryfolders.vdf` via
  `update_libraryfolders_apps` (`:193`–`:236`). Emits `DownloadProgress::Moving` events.
- **`relink_install`** (`:282`): files already in place. Moves only the manifest and
  updates the VDF index via the shared `update_libraryfolders_for` helper
  (`src/steam_client.rs:749`). Errors if the game files aren't already at the dest.
- **`import_install`** (`:328`): registers an on-disk install Steam doesn't know about
  as follows. It fetches depot/build info from PICS, writes a fresh `appmanifest_<appid>.acf`, and
  registers it in `libraryfolders.vdf`.

All three warn (don't fail) if the destination isn't a registered Steam library, and
require Steam not be running during the operation.

---

## 4. Key types, functions & cross-module interactions

| Caller | Calls | Files |
|---|---|---|
| `SteamClient::play_game` | `CloudClient::{new,sync_down,sync_up}`, `CloudPathResolver::new`, `default_cloud_root`, `fetch_ufs_save_specs` | `src/steam_client/launch.rs:96`–`181` → `src/cloud_sync.rs` |
| `SteamClient::cloud_client` | `CloudClient::new` | `src/steam_client/client.rs:70` |
| `fetch_ufs_save_specs` | `ufs_save_specs_from_section` | `src/steam_client/library.rs:303` → `src/steam_client.rs:1064` |
| `cmd_cloud_sync` / `cmd_cloud_list` | `CloudClient::sync`, `default_cloud_root`, `CloudPathResolver::new`, `get_file_list` | `src/main.rs:4153`, `:4263` |
| `CloudResolve` → `ConflictPolicy` | enum conversion | `src/main.rs:652` |
| `SteamClient::move_install` | `relocate::{dir_size,move_dir_with_progress,find_libraryfolders_vdf,update_libraryfolders_apps}` | `src/steam_client/manage.rs:164`–`236` → `src/relocate.rs` |
| `relink_install` / `import_install` | `update_libraryfolders_for` (wraps `relocate`) | `src/steam_client/manage.rs:282`, `:328`, `src/steam_client.rs:749` |

`UfsSaveSpec`s are parsed from the app's PICS appinfo `ufs/savefiles` section by
`ufs_save_specs_from_section` (`src/steam_client.rs:1064`): each rule's `root`, `path`,
`pattern`/`recursive` come straight from the VDF, then feed `discover_local_saves`.

---

## 5. Launch-relevant notes (umu integration)

Cloud sync is wired into `SteamClient::play_game`
(`src/steam_client/launch.rs:8`) and brackets the game process. **Where it sits
relative to the launch is load-bearing: umu integration must not disturb this
ordering.**

Sequence inside `play_game`:

1. `cloud_enabled = launcher_config.enable_cloud_sync && !self.is_offline()`
   (`launch.rs:96`). Gate: config flag (`src/config.rs:87`/`:139`, default `true`) and
   online status.
2. **Pre-launch (`sync_down`)**: `launch.rs:117`. Builds a `CloudClient` and a
   `CloudPathResolver` (`remote_root = default_cloud_root(...).join("remote")`,
   `install_dir = app.install_path`), runs `sync_down`, then fetches the UFS specs for
   later. **Conflict-safe and best-effort:** a divergent save is left untouched and a
   warning logged. A sync error is logged and launch continues. The game runs against
   whatever is currently on disk.
3. **Spawn**: `launch.rs:133`. `spawn_windows_native` or `spawn_game_process` (the
   Proton/Wine path, and this is where umu would slot in). The launch is recorded for
   `aurelia stop` and `play_game` blocks on `child.wait()` (`:160`).
4. **Post-launch (`sync_up`)**: `launch.rs:164`, after the process exits and
   `running::clear`. Runs `sync_up` with the cached `cloud_client`, `resolver` and
   `specs`. Also best-effort: an upload failure is logged, never surfaced as a launch
   failure (it mirrors the pre-launch behaviour).

Integration guidance for umu: changes belong **inside step 3** (the
`spawn_game_process` path). Keep the `sync_down` (step 2) before the spawn and the
`sync_up` (step 4) after `child.wait()`. The cloud client/resolver/specs are captured
before launch and reused after exit, so the spawn mechanism can change freely as long
as it still produces a child to `wait()` on between the two sync calls. The manual
`aurelia cloud sync` / `aurelia cloud list` commands (`src/main.rs:4153`, `:4263`) are
independent of the launch flow.
