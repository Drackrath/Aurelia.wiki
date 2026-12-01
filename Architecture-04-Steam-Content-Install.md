# Steam Content Download / Install Subsystem

> Scope: how Aurelia downloads, installs, updates, verifies, moves and uninstalls Steam
> games, and how the resulting on-disk layout is recorded so the launch pipeline (and a
> future `umu-launcher` integration) can find and run the right executable.
>
> Primary source files:
> - `src/steam_client/content.rs`: content servers, manifest request codes, CDN pools and auth tokens, launch-option/achievement reads.
> - `src/steam_client/depots.rs`: depot resolution (shared depots, DLC depots, languages), depot listing, size estimation and install preview, depot keys.
> - `src/steam_client/install.rs`: platform/branch detection and the install download pipeline.
> - `src/steam_client/download.rs`: the per-depot loop and progress events shared by install, update/verify and language switches.
> - `src/steam_client/language.rs`: install-language choices and the `set-language` depot swap.
> - `src/steam_client/depot_files.rs` and `src/library/depot_browser.rs`: listing a depot manifest's files and downloading one of them.
> - `src/steam_client/manifests.rs`: appmanifest path/dir resolution, `appmanifest.acf` writing, DLC state.
> - `src/steam_client/manage.rs`: uninstall / move / relink / import (each a `plan_*` check, then the change), availability checks, branch switching.
> - `src/steam_client/platform_switch.rs`: reusing the installed build's files when an install switches platform (v0.4.0).
> - `src/steam_client/licence_list.rs`: DLC ownership from the Steam licence list (v0.4.0).
> - `src/app/commands/install/windows_build.rs`: the Steam Play tool mapping that keeps Steam on the chosen build of a dual-platform game (v0.4.0).
>
> The actual byte-level CDN transfer lives in the `aurelia-steam-cdn` crate (imported as
> `steam_cdn`, 5.3.0 at v0.4.1; it replaced the old `vendor/steam-cdn/` copy before v0.2.0),
> driven from `install.rs`. Paths below of the form `steam-cdn: cdn/…` are inside that crate,
> relative to its source root.

---

## 1. Purpose & role

This subsystem is the content-management half of the `SteamClient` (the struct itself lives
in `src/steam_client/mod.rs:93`, with the submodules declared in the same file).
It is responsible for everything that touches game content on disk:

| Operation | Entry point | File |
|-----------|-------------|------|
| Install / download a game (or DLC) | `install_game` | `src/steam_client/install.rs:201` |
| Download one depot | `download_depot_to` / `download_depot_to_with_hosts` | `src/steam_client/install.rs:723` / `:767` |
| Estimate download/disk size | `estimate_install_size` | `src/steam_client/depots.rs:689` |
| Size estimate plus language choices (`install --dry-run`) | `install_preview` | `src/steam_client/depots.rs:701` |
| Switch an installed game's language | `set_game_language` | `src/steam_client/language.rs:269` |
| List a depot manifest's files / download one file | `depot_manifest_files` / `download_depot_file` | `src/steam_client/depot_files.rs:189` / `:223` |
| Uninstall | `uninstall_game` | `src/steam_client/manage.rs:81` |
| Move to another library | `plan_move` / `move_install` | `src/steam_client/manage.rs:151` / `:202` |
| Relink (update records, files already moved) | `plan_relink` / `relink_install` | `src/steam_client/manage.rs:294` / `:334` |
| Import existing on-disk files | `plan_import` / `import_install` | `src/steam_client/manage.rs:358` / `:451` |
| Switch branch | `update_app_branch` | `src/steam_client/manage.rs:66` |
| Check if installed & present | `is_game_available` | `src/steam_client/manage.rs:274` |
| Enable / disable DLC | `set_dlc_enabled` / `enable_dlc_in_appmanifest` | `src/steam_client/manifests.rs:548` / `:480` |
| DLC ownership | `owned_among` (licence list, ticket fallback) | `src/steam_client/manifests.rs:614` |
| Switch an installed game to the other platform's build | `PlatformSwitch::plan` / `prepare` / `finish` | `src/steam_client/platform_switch.rs:41` / `:74` / `:140` |

All write operations also keep Steam's own bookkeeping files (`appmanifest_<appid>.acf`,
`libraryfolders.vdf`) in sync so the desktop Steam client recognises Aurelia's installs as
its own and does not re-download over them. Since v0.3.1 every one of these files
(appmanifests, `libraryfolders.vdf`, Workshop manifests, the headless `steam.cfg`) is replaced
atomically through `crate::core::atomic::write_atomic` (`src/core/atomic.rs:12`): the new
content goes to a temp file next to the target, is synced, takes over the old file's mode and
owner, and is renamed over it. A crash or a full disk can no longer leave a truncated file
that Steam rejects.

---

## 2. The install pipeline

`install_game` (`src/steam_client/install.rs:201`) takes the app id, a `DepotPlatform`, an
`InstallOptions` (`cached_vdf`, `filter_depots`, `library_override`, `manifest_overrides`,
`branch`, `language`) and the shared state. It prepares the install, then spawns a detached `tokio` task
(`src/steam_client/install.rs:330`) that drives the download in the background. Progress is
delivered two ways simultaneously:

- A `tokio::sync::mpsc` channel `Receiver<DownloadProgress>` returned to the caller
  (created at `src/steam_client/install.rs:323`).
- A shared `Arc<RwLock<DownloadState>>` (`src/core/models.rs`) passed in by the caller, updated
  by the per-chunk callbacks. A 250 ms ticker task (`spawn_progress_reporter`,
  `src/steam_client/download.rs:281`, started at `install.rs:629`) reads that state and forwards
  `DownloadProgress` events over the channel.

### Pre-flight (synchronous, before the task spawns)

1. Load config and library root: `load_launcher_config().await` → `library_override` or else
   `cfg.steam_library_path` (`src/steam_client/install.rs:219-223`).
2. Resolve display name + PICS `installdir` via `resolve_install_game_info`
   (`src/steam_client/install.rs:224`, defined `manifests.rs:235`). The PICS value is
   the trimmed `config/installdir`, kept only if it is one plain directory name
   (`pics_section_installdir`, `manifests.rs:1122`). An existing appmanifest for the app
   in the target library whose `installdir` is a plain directory name and exists under
   `common/` is remembered as `existing_installdir` (its display name also replaces an
   `App <appid>` placeholder name).
3. DLC routing (`src/steam_client/install.rs:252-294`): `resolve_dlc_parent` (`manifests.rs:174`)
   decides whether `appid` is DLC. If so, content is targeted at the **base game's**
   `steamapps/common/<base installdir>` and registered in the **base game's** manifest, and
   the base game must already be installed or the install bails.
   For a base game, a missing PICS `installdir` is fetched once more with a PICS access
   token (`retry_pics_installdir`, `manifests.rs:279`, via `pics_app_buffer_with_token`).
   `choose_install_dir` (`src/steam_client/mod.rs:227`) then picks the folder: an existing
   install's `installdir` wins, the PICS value is used for a fresh install, and an
   existing `App <appid>` placeholder is not reused without PICS. With neither, the
   install **fails** with an error instead of guessing a folder from the game name
   (`sanitize_install_dir` is no longer used here).
4. Language (`src/steam_client/install.rs:296-307`): an explicit `InstallOptions.language`
   (from `install --language`, already validated) wins. Otherwise
   `crate::core::locale::pick_install_language` takes, in Steam's order, the `UserConfig`
   language of an existing appmanifest (so a resumed install keeps its language), the desktop
   Steam client's language (`steam_client_language`, read from `registry.vdf`), the
   `config language` setting, and finally `english`. See *Install languages* below.
5. `std::fs::create_dir_all(&install_dir)` (`src/steam_client/install.rs:309`).

### The 4-phase download pipeline

Once spawned, the task fetches/uses the cached PICS appinfo VDF, selects depots, then for
each depot runs the four CDN phases. Phases 1–3 below are Aurelia-side orchestration in
`download_depot_to_with_hosts` (`src/steam_client/install.rs:767`). The chunk phase descends
into the `steam-cdn` crate.

#### Phase 0: Depot selection (manifest → selections)

Parse the PICS appinfo (`find_vdf_in_pics`, `src/steam_client/install.rs:365-366`), resolve
its `depots` object with `depots::resolve` (`:368`, see *Depot resolution* below; for a DLC,
`dlc_depots` at `:367`, see *DLC depots* below), and
for each numeric depot key build a `ManifestSelection { app_id, depot_id, manifest_id, required }`
(`src/steam_client/install.rs:467`). `app_id` is the depot's owner app
(`ResolvedDepots::source_app`), which differs from the installed app for a shared depot.
`required` is false for a depot that belongs to a DLC of the app (`dlcappid`), unless the
DLC itself is what is being installed. Filters applied:

- **Platform**: `should_keep_depot(oslist, platform)` (`src/steam_client/install.rs:433`,
  defined `src/steam_client/pics.rs:43`): a depot without an `oslist`, or whose `oslist` names
  none of `windows`/`linux`/`macos`, is kept for every platform; otherwise the target platform
  must be listed (`DepotPlatform::in_oslist`). Since v0.4.0 `macos` is a target too.
- **32-bit duplicates** (since v0.4.0): `depots::superseded_32bit` (`depots.rs:169`) drops an
  `osarch` 32 depot when a 64-bit sibling of the same owner exists for the platform, as Steam
  does on a 64-bit system (both can ship the same paths with different content).
- **Language**: `depots::depot_matches_language` (`:431`) keeps depots without a
  `config/language` and those of the install language. The install language is
  `language::recorded_language` (`:385`) or, when the game has no depot for the wanted
  language, `english`.
- **Steam Deck**: `depots::deck_only` (`depots.rs:176`) marks a depot with
  `config/steamdeck = 1`. It is dropped (`src/steam_client/install.rs:435`) unless
  `InstallOptions::steam_deck` is set (`install --steam-deck`, kept in the backlog entry for a
  resume) or the depot is already recorded as installed. `platform_depot_rows`
  (`src/steam_client/pics.rs:30`) always drops it, so the `--dry-run` estimate and the
  free-space check leave it out.
- **Explicit filter**: optional `filter_depots` allow-list (`src/steam_client/install.rs:441-443`).
- A depot named in `manifest_overrides` (a downgrade) skips all these filters and uses the
  pinned manifest.

`build_id` is read from `depots → branches → public → buildid`
(`src/steam_client/install.rs:403-407`) and `grand_total_bytes` accumulated from each depot's
`manifests.public.size`, else `maxsize` (`:460`). A DLC with no matching depot at all (a
licence-only DLC, or one whose content the base game already has) is just enabled in the base
manifest and completes (`has_matching`). For a base game, `PlatformSwitch::plan` (`:493`) notes
installed depots of another platform (see *Platform switch* below). Before any bytes transfer, an
**"update required"** appmanifest (StateFlags=2) is written via `write_appmanifest`
(`src/steam_client/install.rs:599`) so Steam sees the app as *installing*, not missing
(skipped for DLC, `:598`). It already carries the chosen language.

#### Phase 1: Manifest (per app, then per depot)

- Content servers are fetched **once** for all depots: `fetch_content_hosts`
  (`src/steam_client/download.rs:61`) → `get_content_servers(cell_id)`
  (`src/steam_client/content.rs:137`). It asks
  `ContentServerDirectory.GetServersForSteamPipe` for up to 20 servers, keeps the
  `SteamCache`/`CDN` ones, drops China-only servers and proxies (`steam_china_only`,
  `use_as_proxy`), and sorts the rest by `weighted_load`, least loaded first. Each becomes a
  `ContentHost { host, https, needs_token }` (`content_host`, `content.rs:16`), where `https`
  means the server's `https_support` is `mandatory` or `optional` (`supports_https`) and
  `needs_token` is set for servers of type `CDN` only. `prefer_https` (`content.rs:30`) then keeps
  only the HTTPS-capable hosts whenever there is at least one, and falls back to plain HTTP
  with a warning only when Steam offered none. `cdn_server_for` (`install.rs:49`) turns a host
  into a `CDNServer` on port 443 with `https: true` (or port 80 for plain HTTP; an explicit
  `host:port` is kept).
- Per depot, the **manifest request code** is obtained:
  `get_manifest_request_code` (`src/steam_client/install.rs:795`, defined `content.rs:171`).
  This authorises fetching the depot manifest from a CDN. A `0` code is logged as a warning
  (the later manifest fetch would fail).

#### Phase 2: Security (keys & auth tokens)

- **Depot decryption key**: `get_depot_key(app_id, depot_id)` (`depots.rs:760`), requested in
  `run_depot_loop` (`src/steam_client/download.rs:85`, keys at `:146`), which `install_game`,
  the update/verify driver and `set_game_language` share. It is requested for the selection's
  owner app. Since v0.4.0 all keys are requested up front, concurrently, before any depot
  downloads, so the whole-app total only counts depots this account can access, as Steam does. A refused key is a typed `DepotKeyError`, and
  `depots::skip_key_failure` (`depots.rs:28`) decides what it means: an access-denied reply
  (EResult 15, *not owned*) skips the depot with a warning, and any refusal skips a depot that
  is not `required` (a DLC depot without a licence). Every other failure, and any failure for
  a depot pinned by a downgrade, fails the operation. When required depots were selected but
  none of them could be fetched, the loop fails with "No accessible base-game content"
  (`has_installable_content`). A valid key is exactly 32 bytes; its length and an all-zero
  check are logged at debug level. A short/zero key would decrypt chunks to garbage.
- **Per-host CDN auth token**: `cdn_servers` (`content.rs:103`) asks `cdn_token_for`
  (`content.rs:118`) for each host. Since v0.3.0 only hosts with `needs_token` (type `CDN`)
  are asked through `get_cdn_auth_token(app_id, depot_id, host)` (defined `content.rs:203`);
  `SteamCache` hosts get no token and cost no request. A failed token request is logged and
  that host gets no token. An empty token is normal for many SteamPipe CDNs:
  `get_cdn_auth_token` returns it as an error, so it ends up the same way (no token for that
  host) and the download goes on.

#### Phase 3: Chunks (fetch → decrypt → decompress → write)

`download_depot_to_with_hosts` (`src/steam_client/install.rs:767`) takes a `DepotJob` (owner
app, depot, manifest, key, totals, verify flag) and walks the sorted host list
in pools of `HOST_POOL_SIZE` (4, loop at `:821`). For each pool it builds the server list with
`SteamClient::cdn_servers` (a CDN auth token for each `CDN` host, then `cdn_pool` →
`cdn_server_for`; the depot browser builds its CDN clients the same way, see section 3),
builds a `steam_cdn::CDNClient::with_servers(connection, pool)` with the shared
download limiter (`with_rate_limiter`, see below) and calls `CDNClient::download_depot`
(steam-cdn: `cdn/mod.rs`). Only if that fails does it try the next pool. Before
each pool it resets the depot's progress counters to their values when the depot started,
because the next attempt re-verifies whatever is already on disk. The loop returns at once
on a stop/pause (`TypedError` `cancelled`) or a full disk (`disk_full`). Retrying another
host can't fix either. When every pool fails, the last CDN error is kept in the message and
its kind (`cdn_error_kind`) in the error type.

Inside the CDN client (steam-cdn: `cdn/inner.rs`):

- `InnerClient` holds the pool, a per-server strike count and a round-robin cursor.
  `pick_index_excluding` takes the next server with fewer than `BENCH_STRIKES` (3) strikes,
  or the least-failing one when all are benched, and never a server that already refused
  the current request.
- `retry_with` runs a request up to `CHUNK_ATTEMPTS` (5) times across the pool, for chunks
  (`get_chunk`) and for the manifest (`get_manifest_bytes`, through `get_with_failover`).
  What happens after a failure depends on its kind (`retryable`, `host_refused`):
  request, network, decompress and EOF errors and HTTP 408 retry after `backoff` (200 ms
  doubling to a 3 s cap); a busy server (HTTP 5xx or 429) retries after `busy_backoff`
  (1/2/4/8 s) or the server's `Retry-After`, capped at 30 s; any other 4xx sends the request
  to a server not asked yet, without a delay, and fails once every server has refused. I/O
  errors, a full disk among them, fail at once.
- `get_chunk` decrypts and decompresses inside the retry and checks the result against the
  manifest's size and SHA-1 (`check_chunk`), so a corrupt transfer counts as a failed try.
- The HTTP client sets a 10 s connect timeout and a 30 s read timeout, so a stalled request
  turns into a retry instead of a hang.

Inside `download_depot` (steam-cdn: `cdn/mod.rs`):

1. Fetch & deserialize the depot manifest, decrypting the filename table with the depot key
   if encrypted. The manifest's uncompressed size is reported through `on_manifest`.
2. Create directories and symlinks first, in manifest order. Every manifest path is confined
   to the install dir (steam-cdn: `cdn/paths.rs`, since 3.1.0 / `5c10d85`): an absolute
   path, `..`, a NUL byte or (on Windows) a `:` fails the depot as an unsafe path, a symlink
   whose target would leave the install dir is skipped with a warning, and links that a later
   link redirects outside are removed again (`prune_escaping_links`).
3. Download regular files concurrently (`try_for_each_concurrent`), all sharing one
   `Semaphore` of `download_concurrency()` permits (16 by default, `AURELIA_CDN_CONCURRENCY`,
   clamped 1–64), so many small files keep the connection as busy as one large file. With a
   download limit set, the permit count drops to about one stream per 256 KiB/s of the limit
   (`RateLimiter::streams`).
4. `ManifestFile::download` (steam-cdn: `cdn/manifest/file.rs`) pre-allocates the
   output file, then spawns a `ChunkJob` per chunk as its own Tokio task (wrapped in
   `AbortOnDrop`, so a failing file cancels its remaining chunks). A job takes a permit,
   checks the bytes already on disk against the chunk's SHA-1 (`on_disk`) and, on a match,
   reports them as reused and skips the fetch. Otherwise it fetches the chunk through
   `get_chunk`. Running jobs as tasks spreads decryption, decompression and hashing over all
   cores. The file's writer (`write_chunks`) takes chunks as they finish, in any order, and
   writes each at its offset.
5. Each chunk is **decrypted (AES-256-CBC, IV extracted from the blob) and decompressed** by
   `decrypt_and_decompress` (steam-cdn: `cdn/depot_chunk/mod.rs`): the payload is
   LZMA (`VZ`), Zstandard (`VSZ`), or a single-entry ZIP.

Progress uses the `steam_cdn::ProgressFn` callback, `Fn(bytes, reused)`, fired by each chunk
job when its data arrives (or is found on disk), not when the writer gets to it, so the
counters don't jump when an early slow chunk releases a batch. Aurelia's callback adds to
`DownloadState::downloaded_bytes` and the depot counter, and to `reused_bytes` for reused
data. `on_manifest` sets the depot total. `drive_progress` (`src/app/commands/common.rs`) turns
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

On success of all depots (`src/steam_client/install.rs:676`):
- DLC → `enable_dlc_in_appmanifest` registers the DLC's depots in the base manifest
  (`src/steam_client/install.rs:678`).
- Base game → `write_appmanifest` with `fully_installed: true` rewrites the manifest as
  **StateFlags=4 (fully installed)** with the build id and the install language
  (`src/steam_client/install.rs:680`).
- A terminal `DownloadProgressState::Completed` event is sent (`:708`).

### Depot resolution (`depots.rs`)

`depots::resolve` / `depots::fetch` (`src/steam_client/depots.rs:208` / `:216`) turn an app's
PICS `depots` object into `ResolvedDepots`: the depot rows plus, per depot, the app that owns
it. `fetch` requests the appinfo itself and can be limited to the depots an install already
has.

- **DLC depots** (v0.4.1): `SteamClient::dlc_depots` (`depots.rs:626`, over `resolve_dlc`,
  `:243`) reads a DLC's depots the way Steam lists them, in the **parent's** appinfo tagged
  `dlcappid` (keys and request codes then use the parent id), plus the DLC's own depots. The
  base game's installed depots are removed from the result, so a DLC install never rewrites
  them. `dlc_platforms` picks the platform of the installed base build, else every platform
  the DLC's depots list.
- **Shared depots** (since v0.3.0): a row with `depotfromapp` points at another app. The
  `Resolver` (`depots.rs:419`) requests that app's appinfo, copies the fields the row lacks
  (its manifests above all) and records the owner. A row that brings its own `manifests`
  keeps them. References are followed up to 16 levels and a cycle is an error. The owner app
  (`source_app`) is then used for the depot key, the manifest request code and the CDN auth
  token, which Steam only grants to the app that holds the depot.
- Rows with `sharedinstall=1` (for example the common redistributables) belong to a separate
  installation and are left alone.
- A DLC depot (`dlcappid` of another app) whose metadata can't be resolved is skipped with a
  warning on a fresh install. With a depot selection (update, verify) a failure is an error,
  but a shared depot whose owner no longer lists manifests still resolves, so the installed
  version stays verifiable.
- `ResolvedDepots::manifest_ids(branch)` gives the current manifest per depot (falling back
  to `public`), and `download_selections` (`depots.rs:103`) builds the update/verify
  selections from it, sorted in appinfo order (`:132`) so a later depot's copy of a shared
  file is written last, as in Steam.

### Install languages (`language.rs`)

Steam ships translations as extra depots with a `config/language`. `src/steam_client/language.rs`
decides which of them an install takes:

- `depot_languages` (`language.rs:52`) lists the languages that have a depot of their own for
  the base game on the target platform. DLC depots don't count (since v0.3.1), so a language
  only a DLC provides is neither offered nor recorded.
- `language_choices` (`:66`) is that list plus `english`, sorted: the valid values for
  `install --language`. `validate_language` (`:92`) lower-cases a request and fails with a
  typed `invalid_input` error that lists the choices (`unknown_language`).
- `recorded_language` (`:116`) is the language written to the appmanifest's
  `UserConfig/language`: the wanted one if it has a depot, or `english` when it was asked for
  explicitly on a game that has language depots. Otherwise nothing is recorded.
  `default_language` (`:130`) is what a plain install ends up with.

The CLI side is in `src/app/commands/install/run.rs`: `install --language <name>` is checked
with `SteamClient::check_install_language` (`depots.rs:737`) before anything downloads and is
refused for DLC, which follows its base game. `install --dry-run` calls `install_preview`
(`depots.rs:701`) and prints `languages`, `default_language` and `installed_language` (the
`UserConfig` language of an installed copy, else `null`) next to the size estimate, also for
a game that is already installed. `aurelia capabilities` lists the feature as
`install.languages`.

### Switching language (`set-language`)

`set_game_language` (`language.rs:269`, command `set-language <app> <language>`,
`cmd_set_language` in `src/app/commands/install/update.rs`) swaps the language depots of an
installed game like Steam does:

1. `plan_language_switch` (`language.rs:140`) works on the platform of the installed depots
   (`installed_platform`) and returns a `LanguagePlan`: language depots to `remove`, depots of
   the new language to `add`, and the rest to `keep`. The base game and every installed DLC
   are handled alike: an installed language depot is dropped only if its owner has a depot
   for the new language or a language-neutral one, and depots of the new language are added
   for the base game and for every DLC that has depots installed. Added DLC depots keep
   their `dlcappid`. A language without
   depots fails with the same `invalid_input` error as `install --language` (for a game
   without language depots: "available: english").
2. The file lists of the removed, kept and added depots are fetched first
   (`fetch_manifest_files`), so a failure there changes nothing.
3. The added depots are downloaded through `run_depot_loop`.
4. `files_to_delete` (`language.rs:212`) picks the files only the removed depots own (compared without
   case), and `delete_files` removes them and the folders that become empty. Paths that
   would leave the install dir are skipped.
5. `switch_language_in_manifest` (`manifests.rs:862`) edits the appmanifest text in place:
   it swaps the `InstalledDepots` entries, recomputes `SizeOnDisk`, sets `UserConfig/language`
   and updates `MountedConfig/language` if present. Everything else in the file stays.
   Since v0.4.0 the depot part is its own function, `replace_depots_in_manifest`
   (`manifests.rs:874`), which the platform switch reuses.

### Platform switch (`platform_switch.rs`)

Added in v0.4.0. Installing a game for the other platform (for example `install --platform
windows` over a native Linux install, or the pinned build that `play` or `config
platform-switch-install switch` installs, see [01](Architecture-01-CLI-and-Entry)) reuses the
installed build like Steam does instead of downloading everything:

1. `PlatformSwitch::plan` (`platform_switch.rs:41`) splits the installed depots the new
   selection doesn't name into `stale` ones (their `oslist` doesn't fit the new platform) and
   `kept` ones. Without stale depots there is no switch.
2. `prepare` (`:74`) runs as a `Verifying` phase before the download: it fetches the file
   lists of the old, new and kept depots (`switch_files`), sets the new build's real size as
   the total, and calls `reuse` (`:217`) on the blocking pool. A new file identical to an old
   one is hard-linked to its new path, a changed file is rebuilt beside its target from old
   chunks with the same SHA-1, a file already at its target only gets its gaps downloaded,
   and the rest is fetched. Rebuilt and fetched files must fit the free space (`NoRoom` becomes
   a typed `disk_full` error before anything changes). It returns the bytes still to fetch,
   which go into `DownloadState.fetch_bytes`, and the set of new files already in place.
3. The download loop treats those files as trusted (`DepotLoopOpts.trusted_files`), so only
   missing chunks are downloaded. The old build stays whole until the switch finishes: the
   stale depots stay listed in the "update required" appmanifest (`pending_depots`), so an
   interrupted switch leaves a valid install behind and a resumed one knows them.
4. `finish` (`:140`) deletes the files only the old build used (`language::files_to_delete`,
   skipped when a depot's file list couldn't be read) and drops the stale depots from the
   appmanifest (`replace_depots_in_manifest`).

The install command checks free space against what the switch really writes: the existing
install counts as present (`installed_size`, `src/app/commands/install/run.rs:87`).

### Keeping Steam on the chosen build (`windows_build.rs`)

Added in v0.4.0. On a Linux host Steam swaps a dual-platform game to its other build on start:
it replaces a Windows build with the Linux one unless a Steam Play tool is forced for the
game, and a forced Windows tool turns a native build back into the Windows one.
`src/app/commands/install/run.rs` therefore picks a `PlatformOverride` and a Steam Play
mapping change before the download:

- A Windows build of a game that also ships Linux (`steam_prefers_linux`) is written with
  `PlatformOverride::WindowsOnLinux` (the `platform_override_*` keys Steam writes with a tool)
  and gets a `CompatToolMapping` entry (`plan_mapping` → `ensure_app_mapping`) naming the
  newest installed tool that isn't a self-replacing `latest` alias, else `proton_experimental`
  (`compat::mapping::suggest_tool`).
- A native build of a game that also ships Windows (`native_with_windows_twin`) is written
  with `PlatformOverride::Clear`, and a forced Windows tool is removed (`plan_unmapping`,
  `remove_app_mapping_file`).

Both edit Steam's `config/config.vdf`, so Steam must be stopped: while it runs, the install
refuses unless `--restart-steam` was given. `apply_mapping` writes the change after the
install; a failed write only warns. The mapping edits are in `src/compat/mapping.rs` (see
[11](Architecture-11-Proton-Runners)).

---

## 3. Manifests

Three distinct "manifest" concepts are involved:

| Concept | What it is | Where read/written |
|---------|------------|--------------------|
| **PICS appinfo** | Steam's authoritative per-app metadata (name, installdir, depots, branches, buildid, launch entries) returned as binary or text VDF | `pics_app_buffer` / `pics_app_buffer_with_token` (`src/steam_client/pics.rs:500` / `:516`), `SteamClient::pics_buffer` (`src/steam_client/mod.rs:289`), parsed with `find_vdf_in_pics` |
| **Depot manifest** | A CDN-hosted file listing a depot's files and chunks. Needs a manifest request code + depot key | `CDNClient::get_manifest` (steam-cdn: `cdn/mod.rs:301`) |
| **appmanifest_\<appid\>.acf** | Steam's on-disk per-install record (StateFlags, installdir, buildid, InstalledDepots, UserConfig, DisabledDLC) | written by `write_appmanifest` (`manifests.rs:313`), parsed by `crate::core::acf` (`src/core/acf.rs`) |

### PICS metadata reads

- `pics_depots_value` (`src/steam_client/pics.rs:267`) descends past the `appinfo`/`<appid>`
  wrapper to find the `depots` object; `pics_app_section` does the same for the app section.
- Branches: `fetch_branches` (`install.rs:119`), which skips password-protected branches, always
  includes `public`.
- Platforms: `get_available_platforms` (`install.rs:163`), which detects Windows, Linux and
  (since v0.4.0) macOS depots from each depot's `config.oslist` (`pics::available_platforms`;
  for a DLC, `dlc_platforms`). `install` without `--platform` then picks the first offered platform in
  host order (`auto_select_platform`, `src/app/commands/install/run.rs:12`): macOS, Windows,
  Linux on a macOS host; Windows, Linux on Windows and Linux hosts.
- Remote manifest ids / build id for sync: `remote_manifest_ids_static` (`manifests.rs:133`,
  over `depots::fetch` and `ResolvedDepots::manifest_ids`) and `remote_buildid_static`
  (`manifests.rs:144`), using `extract_manifest_id_robust` (`src/steam_client/pics.rs:417`).

### Keeping `appmanifest.acf` in sync with Steam

`write_appmanifest(path, AppManifestSpec)` (`manifests.rs:313`; the spec, `manifests.rs:10`,
holds `appid`, `game_name`, `installdir`, `installed_depots`, `buildid`, `fully_installed`,
`pin_updates`, `language`, and since v0.4.0 `platform_override` and `owner`) is the canonical
writer. It documents the two fields
that decide whether Steam re-downloads:

- `buildid`: compared against the latest PICS build. Missing/zero reads as "update available".
- `StateFlags`: **4 = fully installed, 2 = update required** (`manifests.rs:374`).

It also writes `SizeOnDisk`, `BytesDownloaded/Staged`, `installdir`, and an `InstalledDepots`
block of `(depot_id → {manifest, size})` (`manifests.rs:404-419`). Game names are sanitised of
VDF-significant characters to prevent injection (`manifests.rs:361`).

Since v0.3.0 a rewrite keeps what Steam recorded in the existing file instead of replacing
it with Aurelia's own fields only (dropping `UserConfig` was one half of the update loop
described in [05](Architecture-05-Steam-Library-Launch#38-download-driver-update_game--verify_game)):

- `UserConfig` and `MountedConfig` are copied verbatim. Without a `UserConfig`, one is
  written only for a non-public branch (`betakey`) or a language. `spec.language` fills in
  `UserConfig/language` when the block has none (`block_with_key`); an existing value stays.
- Top-level keys and blocks the writer does not produce itself (`OWNED_KEYS`, `OWNED_BLOCKS`,
  `kept_fields`, `manifests.rs:997`) are carried over. A fully installed manifest gets
  `TargetBuildID` reset to `0` if the key was there.
- In `InstalledDepots`, extra lines of a rewritten depot (such as its `dlcappid`) are kept,
  and DLC depots of the old file that the new depot list does not name are carried over
  whole, with their size counted into `SizeOnDisk`. An update or verify of the base game
  therefore no longer forgets installed DLC.
- `LastOwner` and the active branch are read from the old file as before. Since v0.4.0 a
  manifest without a `LastOwner` records the logged-in account (`spec.owner`, a SteamID64)
  instead of `0`.
- `platform_override` (`PlatformOverride`, `manifests.rs:27`, v0.4.0): `Keep` copies the
  `platform_override_*` keys of `UserConfig`/`MountedConfig` verbatim, `WindowsOnLinux` adds
  them for a Windows build on Linux, `Clear` drops them for a native build (see *Keeping Steam
  on the chosen build* above).

The text edits that keep the rest of the file (`switch_language_in_manifest`,
`replace_depots_in_manifest`, `enable_dlc_in_appmanifest`) find their blocks with
`top_level_block` / `child_blocks` (`manifests.rs:674`, `:790`), which since v0.4.0 run on a
small VDF lexer that keeps each token's byte offset, `crate::core::vdf_text::vdf_tokens`
(`src/core/vdf_text.rs`). The `CompatToolMapping` edits in `compat::mapping` use the same
lexer.

Local reads:
- `local_manifest_info_for_appid` (`manifests.rs:66`) → installed depots map + active branch.
- Parsing lives in `src/core/acf.rs`: `parse_app_manifest` returns an `AppManifest`
  (`install_dir`, `name`, `state_flags`, `active_branch`, `last_owner`, `size_on_disk`, with
  `fully_installed()`, `update_pending()` and `display_name()`), `installed_depots` reads the
  `InstalledDepots` map and `rewrite_branch` rewrites the branch. `manifests.rs` adds
  `user_config_language` (`:1112`) and `installed_dlc_depots` (`:1076`).

### libraryfolders.vdf

Move/relink/import update the `apps` index in `libraryfolders.vdf` so Steam knows which
library a game lives in: `relocate::find_libraryfolders_vdf` +
`relocate::update_libraryfolders_apps` (`src/library/relocate.rs`, used by `move_install` at
`manage.rs:209`, `:230`) and the `update_libraryfolders_for` helper (`src/steam_client/mod.rs:248`,
called from `relink_install` `manage.rs:341` and `import_install` `manage.rs:479`).
Both write the file atomically. Edits are best-effort. Steam reconciles from the appmanifests on next launch if the edit
fails.

### Browsing a depot manifest (`depots files` / `depots download`)

Added in v0.3.0. `aurelia depots files <app> <depot>` lists the entries of one depot manifest
and `aurelia depots download <app> <depot> <path>` saves one file from it, without installing
anything. Both take `--manifest <id>` or `--branch <name>` (default: the `public` branch's
current manifest). The handlers are in `src/app/commands/depot.rs`, the Steam side in
`src/steam_client/depot_files.rs` and the pure helpers in `src/library/depot_browser.rs`.

- `manifest_access` (`depot_files.rs:55`) resolves the one depot with `depots::resolve_depot`
  (shared depots included), picks the manifest id (`pick_manifest`, which names the available
  branches when the wanted one is missing) and collects the depot key and manifest request
  code for the depot's owner app (`access_for`, `:78`). A missing key fails with "no access to
  depot ... (is it owned?)".
- `depot_manifest_files` (`:189`) fetches the manifest and turns its files into
  `ManifestFileEntry` rows (`depot_browser::entries`: path, kind `file`/`directory`/`symlink`
  from the depot flags, size, executable flag, link target, SHA-1, chunk count; sorted).
  `--filter` is a case-insensitive `*`/`?` glob (`glob_match`).
- `download_depot_file` (`:223`) takes a `DepotFileDownload` request. The target is always
  `<output dir>/<file name>` (`download_target`: the depot path must be a safe relative path
  and the result must stay inside the output dir). An existing target is refused before any
  network traffic unless `--force` (`check_dest`). Only regular files can be fetched
  (`ensure_file`). The file is downloaded into `<name>.part` (`create_part`), its SHA-1 is
  compared with the manifest's, and `place` moves it into place. Without `--force` it uses a
  hard link, so a target that appeared in the meantime is not overwritten.
- **Further CDN pools.** Both paths walk the content hosts pool by pool (`host_pools`, 4 hosts
  each, `content.rs:67`) through `PoolRun::step`: a `PoolError::Next` (no CDN client, manifest
  fetch failed, a network error while downloading, a SHA-1 mismatch) moves on to the next pool,
  a `PoolError::Stop` (file not in the manifest, not a regular file, target exists, local I/O
  error, full disk) ends the command at once (`download_failure`, `depot_files.rs:19`). When
  every pool failed, the last error is returned. Before v0.3.0 the browser only used the
  first pool.

`fetch_manifest_files` (`:201`) is the same listing for a known owner app and manifest id,
used by the language switch.

---

## 4. `manage.rs` operations

| Operation | Behaviour | Notes |
|-----------|-----------|-------|
| **uninstall** (`manage.rs:81`) | Deletes `steamapps/common/<installdir>` and `appmanifest_<appid>.acf` in whichever library holds the manifest. Optionally also deletes `steamapps/compatdata/<appid>` (Proton prefix) when `delete_prefix` | Bails if neither manifest nor dir exists, and refuses an `installdir` that isn't one plain directory name (`is_safe_dir_name`) |
| **move** (`plan_move` `manage.rs:151`, `move_install` `:202`) | Since v0.4.0 in two halves. `plan_move` checks everything first, safe while Steam runs, and returns a `MovePlan` (`crate::library::relocate::plan::plan_move`, see [12](Architecture-12-Cloud-Relocate)); `move_install(plan)` then runs it (`relocate::plan::execute`): game files, Proton prefix and manifest go to the destination library, the move is rolled back on failure, the old copy is deleted only afterwards, and `libraryfolders.vdf` is updated | Runs on `spawn_blocking`, streams `Moving` progress. Steam must not be running for the second half. The source layout comes from `resolve_source_layout` (`:36`), which also rejects an unsafe `installdir`. `--unify` settles a duplicate install in the destination |
| **relink** (`plan_relink` `manage.rs:294`, `relink_install` `:334`) | Moves only the manifest + updates `libraryfolders.vdf`. Expects files already present at the destination; the checks run in `plan_relink` (`RelinkPlan`) | Use `move` first to copy files |
| **import** (`plan_import` `manage.rs:358`, `import_install` `:451`) | Writes a fresh `appmanifest` for existing on-disk files using PICS `common/name`, `common/installdir`, platform depots and public buildid, registers in `libraryfolders.vdf`. The checks run in `plan_import` (`ImportPlan`) | Bails if PICS has no `installdir`, if it isn't one plain directory name (`is_safe_dir_name`, so a hostile value can't point outside `steamapps/common/`), if files are missing, or if the app is already registered |
| **branch switch** (`manage.rs:66`) | `acf::rewrite_branch` on the manifest text, written back atomically | |
| **availability** (`manage.rs:274`) | True only if the manifest exists, is fully installed, and the install dir exists on disk | Used as the install gate |

### DLC enable/disable

DLC install/enable state lives in the **base game's** appmanifest:

- `enable_dlc_in_appmanifest` (`manifests.rs:480`) adds the DLC's depots tagged with
  `dlcappid` and removes the DLC id from every `DisabledDLC` list (idempotent). Since v0.4.1 a
  depot that is already recorded gets its manifest id and size refreshed
  (`refresh_depot_entry`, `manifests.rs:1087`) instead of being left at the old values.
- `set_dlc_enabled` (`manifests.rs:548`) toggles `DisabledDLC` via `apply_dlc_disabled`
  (`src/steam_client/dlc.rs`) and returns the base appid. (Steam is authoritative and may
  rewrite on launch.)
- `dlc_states` (`manifests.rs:577`) reports owned + installed + disabled (from manifest) per
  DLC; `dlc_states_with_owned` (`:584`) does the same for an owned set the caller already has.

Since v0.4.1 a DLC install checks free space on the drive of its **base game's** library
(`dlc_install_target`, `manifests.rs:40`, which also says whether the base manifest already
records the DLC; an already installed DLC is not checked again), not on the configured library.

### DLC ownership (`licence_list.rs`)

Since v0.4.0 `owned_among(base, ids)` (`manifests.rs:614`) answers ownership from the licence
list Steam pushes at logon (`CMsgClientLicenseList`) instead of one ownership-ticket request
per DLC:

- `licence_list::subscribe` is registered before logon and `watch` records every push per
  SteamID (`src/steam_client/connection.rs:84`, `:93`). `active_licences` drops licences with
  an inactive flag (`INACTIVE_LICENCE_FLAGS`) and notes the lender of a borrowed one
  (`BORROWED_LICENCE_FLAG`); `fingerprint` hashes the list.
- `owned_apps` (`licence_list.rs:192`) waits up to 5 s for the session's first push, then asks
  PICS for every licensed package at once (`package_apps`, with each licence's access token)
  and reads the app ids of each package (`apps_in_package`, the package's `appitems`). The
  result (`OwnedApps`: own apps, and borrowed apps per lender) is cached per SteamID until the
  fingerprint changes.
- `OwnedApps::owns_dlc` (`:41`) counts a DLC the account owns, and a family-shared DLC only
  when the same lender also lends the base game and the account doesn't own the base itself.
- Without a list, or when the lookup fails, `owned_by_tickets` (`manifests.rs:636`) falls back
  to ownership tickets, eight concurrent requests at a time; a rate limit or other inconclusive
  failure is an error (`ownership_check_inconclusive`) rather than "not owned".

`aurelia dlc` (`cmd_dlc`, `src/app/commands/info.rs`) caches the DLC list and the owned set in
`info_cache/dlc/` (`CachedDlcList`, see [02](Architecture-02-Config-and-Models)): the list and
its store data for `dlc_list_cache_secs`, ownership for `dlc_owned_cache_secs`, bound to the
SteamID (`bind_account`) and to the live licence-list fingerprint (`bind_licences`). After a
throttled ownership check it keeps the old set and waits `DLC_OWNED_BACKOFF_SECS` (600 s)
before asking again. A DLC whose store item has no name counts as retired
(`dlc_is_retired`) and is hidden unless owned, installed or disabled, or `dlc --all` is given.

The `dlcappid` tags survive later rewrites of the base manifest (see `write_appmanifest`
above). The update/verify driver reads them (`installed_dlc_depots`) and marks those depots
optional, so a DLC the account has no licence for (any more) is skipped instead of failing
the base game's verify or update.

`resolve_dlc_parent` (`manifests.rs:174`) finds a DLC's base game from its PICS appinfo
(`dlc_parent_in`, `manifests.rs:213`: a `common/type` of `dlc`, then
`extended/dependantonapp` or `common/parent`, `dlc::dlc_parent_from_section`), falling back to
the StoreBrowse service (`dlc_parent_from_store`, `manifests.rs:190`) for a DLC without a
parent reference or when the appinfo is unavailable. Both go over the CM connection, no
storefront API.

---

## 5. Key types & functions

| Type / fn | Defined | Purpose |
|-----------|---------|---------|
| `SteamClient` | `src/steam_client/mod.rs:93` | Owns the CM connection. All methods here are `impl SteamClient` |
| `DownloadState` | `src/core/models.rs` | Shared, lock-protected live counters + `abort_signal` (`AtomicBool`) |
| `DownloadProgress` / `DownloadProgressState` | `src/core/models.rs` | Channel events (`Queued`/`Downloading`/`Moving`/`Completed`/`Failed` …) |
| `ManifestSelection` | `src/core/models.rs` | `{ app_id, depot_id, manifest_id, appinfo_vdf, required }`: a depot queued for download (`app_id` is the depot's owner app) |
| `DepotInfo` | `src/steam_client/types.rs:111` | `{ id, name, size, file_count, config, is_owned }`, from `get_depot_list` (`depots.rs:531`) |
| `InstallSizeEstimate` | `src/steam_client/types.rs:137` | `{ download_size, disk_size, depot_count }`, from `estimate_install_size` (`depots.rs:689`) |
| `InstallPreview` | `src/steam_client/types.rs:145` | `{ estimate, languages, default_language, installed_language }`, from `install_preview` (`depots.rs:701`) |
| `InstallOptions` / `DepotJob` | `install.rs:87` / `:105` | Optional install knobs (`language` and, since v0.4.0, `platform_override` among them); one depot to download or verify |
| `AppManifestSpec` / `PlatformOverride` | `manifests.rs:10` / `:27` | The fields `write_appmanifest` writes; how it treats `platform_override_*` keys |
| `PlatformSwitch` | `platform_switch.rs:18` | Stale and kept depots of a platform switch, and the new files already in place |
| `OwnedApps` / `Licence` | `licence_list.rs:33` / `:23` | Apps the licence list grants, own and per lender; one active licence |
| `MovePlan` / `RelinkPlan` / `ImportPlan` | `src/library/relocate/plan.rs:58`, `manage.rs:9` / `:20` | Checked moves, relinks and imports, run by the second half of each operation |
| `ResolvedDepots` | `depots.rs:61` | Depot rows with shared depots resolved, plus each depot's owner app |
| `LanguagePlan` | `language.rs:10` | Depots a language switch removes, adds and keeps |
| `LaunchOptionInfo` | `src/steam_client/types.rs:184` | A PICS `config/launch` entry, from `fetch_launch_options` (`content.rs:242`) |
| `LaunchInfo` / `LaunchTarget` | `src/steam_client/types.rs:34` / `:6` | Resolved launch entry consumed by the launch pipeline |
| `should_keep_depot` | `src/steam_client/pics.rs:43` | Platform match for depot selection (shared by install/estimate/import/language) |
| `find_vdf_in_pics` / `parse_pics_product_info` | `src/steam_client/pics.rs:209` / `:273` | Binary-safe PICS VDF parsing → depot→manifest map |
| `sanitize_install_dir` | `src/steam_client/mod.rs:207` | Folder name from a game name (update path when the install root has no name; no longer an install fallback) |
| `choose_install_dir` | `src/steam_client/mod.rs:227` | Install folder from existing manifest / PICS; errors instead of guessing |
| `ContentHost` / `prefer_https` | `content.rs:8` / `:30` | A content server plus its HTTPS capability and whether it takes an auth token; HTTPS hosts win when any exist |
| `cdn_servers` / `cdn_pool` / `cdn_server_for` | `content.rs:103` / `:41`, `install.rs:49` | Per-host auth tokens → `CDNServer` pool (install + depot browser) |
| `host_pools` / `PoolRun` / `PoolError` | `content.rs:67` / `:73` / `:59` | Pool-by-pool fallback for the depot browser |
| `run_depot_loop` / `DepotLoopOpts` / `DepotLoopCtx` | `src/steam_client/download.rs:85` / `:46` / `:78` | Per-depot key + download loop shared by install, update/verify and language switch |
| `DOWNLOAD_LIMITER` / `LimitWatcher` | `install.rs:13` / `:28` | Process-wide download rate limit, refreshed from config |
| `write_appmanifest` / `enable_dlc_in_appmanifest` / `switch_language_in_manifest` | `manifests.rs:313` / `:480` / `:862` | ACF writers |
| `write_atomic` | `src/core/atomic.rs:12` | Temp-file-and-rename replacement used by every Steam file writer |
| `CDNClient::download_depot` | steam-cdn: `cdn/mod.rs:138` | The byte-level transfer (phase 3) |

---

## 6. Cross-module interactions

| Module | File | Interaction |
|--------|------|-------------|
| **daemon** | `src/app/daemon/mod.rs` | Holds one authenticated `SteamClient`. Installs run in the background `tokio` task spawned inside `install_game` (`install.rs:330`). The CLI/daemon owns the `Arc<RwLock<DownloadState>>` and consumes the `Receiver<DownloadProgress>`. Install/uninstall/move are invoked from the CLI handlers in `src/app/commands/install/` (`install_game` at `run.rs:295`, `uninstall_game` at `control.rs:242`, `plan_move` / `move_install` at `relocate.rs:18` / `:44`; `update.rs` holds verify, update and `set-language`); `proton anticheat` and the pre-launch anti-cheat step (`src/app/commands/runtimes.rs`, `src/steam_client/anticheat.rs`) also install through `install_game`. The `depots files` / `depots download` handlers are in `src/app/commands/depot.rs`. |
| **config** | `src/core/config.rs` | `load_launcher_config()` (`src/core/config.rs:592`) → `LauncherConfig.steam_library_path` (`src/core/config.rs:139`) gives the default library root used by install/uninstall and as the final resolution fallback; `download_limit_kbit` feeds the download limiter. `load_library_cache()` (`src/core/config.rs:770`) supplies display names. `LauncherConfig.language` is one source of the install language. |
| **library / local_library** | `src/library/mod.rs`, `src/library/local_library.rs` | `crate::library::all_library_roots()` (`src/library/mod.rs:545`) enumerates every Steam library (config + autodetect + `libraryfolders.vdf` + extra drives). It backs `appmanifest_path` (`manifests.rs:47`), `install_root_for_app` (`manifests.rs:89`) and the move registration check (`plan_move`, `manage.rs:167`). |
| **relocate** | `src/library/relocate.rs`, `src/library/relocate/plan.rs` | Move planning and execution (`plan::plan_move`, `plan::execute`, `transfer_dir` with rollback; sizes via `crate::core::fsutil::dir_size`) and `libraryfolders.vdf` editing for `move_install`/`relink`. |
| **depot browser** | `src/library/depot_browser.rs` | Pure helpers behind `depots files` / `depots download`: manifest entry rows, glob filter, manifest choice, confined target path, `.part` file, SHA-1 check (section 3). |
| **acf / atomic / locale** | `src/core/acf.rs`, `src/core/atomic.rs`, `src/core/locale.rs` | Appmanifest parsing, atomic file replacement, install-language order (`pick_install_language`, `steam_client_language`). |
| **steam-cdn** | `aurelia-steam-cdn` crate | The CDN transfer crate. `CDNClient` is constructed in `install.rs:839` (install) and `depot_files.rs:117` (`pool_client`, depot browser). |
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
(`resolve_install_game_info`, `manifests.rs:235`, retried with a PICS access token when
missing), or from an existing install's appmanifest (`choose_install_dir`). DLC files land
in the **base** game's `common/<base installdir>` (`install.rs:254-278`).

The launch side finds that library with `crate::core::paths::game_library_root`: the library
above `app.install_path` (`<lib>/steamapps/common/<dir>`) when its appmanifest is there,
else the configured library if it holds the manifest, else the first library listed in a
`libraryfolders.vdf` that does. `compatdata/<appid>` is created and looked up in that
library, not always in `steam_library_path` (a warning points at an older prefix left in the
configured library). A game with a custom prefix (`config game --prefix`, since v0.3.0) uses
that folder as its compatdata dir instead (`game_compat_data_dir`, `src/core/paths.rs:99`).

### Resolving an app's install location

Use `install_root_for_app(appid)` (`manifests.rs:89`):

1. Find the `appmanifest_<appid>.acf` across all library roots (`appmanifest_path`, `manifests.rs:47`).
2. Read its `installdir`, return `steamapps/common/<installdir>` if it exists.
3. Fallback: scan `common/*/steam_appid.txt` for a matching appid
   (`probe_install_dir_by_appid`, `manifests.rs:125`, implemented in `src/library/mod.rs`).
   If that finds nothing, the `installdir` path is returned anyway.
4. Final fallback (no manifest or no `installdir`): `<configured library>/steamapps/common/<appid>`.

`is_game_available` (`manage.rs:274`) is the gate: it requires the manifest to exist, parse as
**fully installed** (`StateFlags=4`), and the directory to be present.

### How the installed executable manifest data is stored & read

The set of runnable executables is **not** in the appmanifest. It comes from PICS appinfo's
`config/launch` table. `fetch_launch_options` (`content.rs:242`) reads each entry's
`executable`, `arguments`, `workingdir`, and `config/{oslist,osarch}` into `LaunchOptionInfo`,
sorting the default entry (`"0"`) first.

The launch pipeline (`src/steam_client/launch.rs:388`, `play_game`) consumes the higher-level
`LaunchInfo` list (`get_product_info`, called at `launch.rs:412`) and **picks the entry whose
`executable` actually exists on disk** under the resolved install path
(`select_launch_entry`, `launch.rs:42`, checking with `on_disk_path`, `:199`, which matches
path components case-insensitively and accepts `\` or `/`). Because only one platform's depot
is typically installed, this on-disk existence check (not entry order) is what selects the
correct build, with Proton/Windows preference applied when a runner is requested
(`pick_launch_entry`, `launch.rs:327`).

**Integration takeaway for umu-launcher:** resolve the working dir from
`install_root_for_app` (joined with the entry's `workingdir` if set), take the executable +
arguments from the PICS `launch` entry whose `executable` exists on disk, and rely on
`StateFlags=4` in the appmanifest as the "installed and complete" signal. The Proton prefix
for an app is at `steamapps/compatdata/<appid>` in the same library, unless the game has a
custom prefix.
