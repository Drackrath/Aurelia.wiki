# 15. Shared Utilities & Standalone Modules

This page documents Aurelia's shared helper module (`utils.rs`) plus several
smaller, mostly self-contained modules: the luxtorpeda plugin manager,
the depot browser, Steam URL builders, running-game tracking, process
administration, CLI output routing, atomic file writes and the `Secret` type.

These are the "connective tissue" of the launcher. `utils.rs` in particular is
where every Proton/Wine launch funnels through `build_runner_command` and where
the per-game `WINEPREFIX` is decided by `steam_wineprefix_for_game`, both of
which are the primary integration points for a future **umu** runner (see the
[umu integration notes](#umu-integration-notes) at the end).

---

## Module overview

| Module | File | Role |
| --- | --- | --- |
| Shared utilities | `src/core/utils.rs` | Runner command building, prefix resolution, Proton/runtime path helpers, DLL override building + merging + symlink deploy, graphics-component detection, GPU listing, host Steam detection/start, master-Steam-prefix layout, PE architecture sniffing, path-safety checks |
| Luxtorpeda plugin manager | `src/compat/luxtorpeda.rs` (+ `src/compat/plugin.rs`) | Download-on-demand native-engine plugin (enable/install/path/status/uninstall) |
| Depot browser | `src/library/depot_browser.rs` | List depots, walk a manifest's file tree, download a single file from a depot |
| Steam URLs | `src/web/steam_urls.rs` | CDN artwork + storefront URL builders baked into `--json` output |
| Running-game tracking | `src/compat/running.rs` | Cross-process record of games Aurelia launched (`running` / `stop`) |
| Process admin | `src/compat/proc_admin.rs` | Enumerate/kill `aurelia` processes (`kill`, `daemon stop|list`) |
| Output routing | `src/core/output.rs` | `cli_*` macros + stdin routing for standalone vs daemon, client-`cwd` path resolution |
| Atomic writes | `src/core/atomic.rs` | Crash-safe temp-file-and-rename replacement for config/state files |
| Secrets | `src/core/secret.rs` | `Secret`: redacted, zeroized wrapper for tokens and the login password |

> Note: this `src/compat/luxtorpeda.rs` is the **plugin manager** (download
> manager + discovery). It is distinct from `src/infra/runners/luxtorpeda.rs`,
> which builds the actual launch command/environment (`STEAM_COMPAT_DATA_PATH`,
> `STEAM_COMPAT_CLIENT_INSTALL_PATH`) when a game is routed through luxtorpeda.

---

## `utils.rs` (detailed)

A grab-bag of cross-cutting helpers. The groups below matter most for launching.

### Helper groups at a glance

| Group | Key functions | Lines |
| --- | --- | --- |
| Runner command building | `build_runner_command` | `src/core/utils.rs:123` |
| Runtime name/path resolution | `resolve_runner`, `resolve_runner_opt`, `resolve_runner_opt_in`, `runner_library_roots`, `normalize_runner_name` | `src/core/utils.rs:178`, `:196`, `:222`, `:201`, `:163` |
| Proton root derivation | `derive_runner_root` | `src/core/utils.rs:1039` |
| Graphics component detection | `detect_runner_components`, `detect_dxvk`, `detect_vkd3d_proton`, `detect_vkd3d`, `detect_nvapi` | `src/core/utils.rs:1054`, `:1067`, `:1113`, `:1175`, `:1145` |
| Version parsing | `parse_short_version`, `extract_version_from_dll` | `src/core/utils.rs:1377`, `:1436` |
| DLL overrides | `build_dll_overrides` | `src/core/utils.rs:1587` |
| DLL override merging | `normalize_dll_name`, `dll_override_mode`, `dll_override_names`, `merge_dll_overrides`, `fill_dll_overrides`, `dll_override_entries` | `src/core/utils.rs:1479`, `:1506`, `:1521`, `:1530`, `:1567`, `:1578` |
| DLL symlink deploy/cleanup | `deploy_dll_symlinks`, `deploy_one_dll_symlink`, `cleanup_dll_symlinks`, `find_sibling_dll` | `src/core/utils.rs:1911`, `:1874`, `:2009`, `:1983` |
| Prefix resolution | `steam_wineprefix_for_game`, `wineprefix_for_game`, `get_master_steam_config`, `resolve_master_wineprefix`, `find_steam_exe_in_prefix` | `src/core/utils.rs:2054`, `:2063`, `:1685`, `:1742`, `:1710` |
| Game library / compatdata | `game_library_root`, `library_from_install_path`, `game_library_root_in`, `game_compat_data_dir`, `compat_data_dir`, `proton_compat_prefix`, `game_save_prefix` | `src/core/utils.rs:2125`, `:2142`, `:2161`, `:2102`, `:2187`, `:2093`, `:2212` |
| STEAM_COMPAT / Steam-client helpers | `host_steam_client_path`, `is_steam_running`, `ensure_steam_running`, `setup_fake_steam_trap` | `src/core/utils.rs:658`, `:729`, `:791`, `:627` |
| Host Steam start/stop | `steam_client_installed`, `find_on_path`, `steam_flatpak_app_dirs`, `steam_root_kind`, `steam_launcher`, `start_steam_detached`, `wait_until` | `src/core/utils.rs:711`, `:687`, `:676`, `:840`, `:859`, `:902`, `:804` |
| `steam_appid.txt` | `ensure_steam_appid`, `ensure_steam_appid_logged` | `src/core/utils.rs:30`, `:65` |
| Path safety | `is_safe_dir_name`, `safe_relative_path`, `resolves_within` | `src/core/utils.rs:74`, `:85`, `:102` |
| GPU detection | `list_available_gpus` | `src/core/utils.rs:1753` |
| Misc | `copy_dir_all`, `detect_exe_architecture` | `src/core/utils.rs:613`, `:1820` |

### `build_runner_command`: the single command chokepoint

`src/core/utils.rs:123`

This is the **one place** that turns a resolved runner path into a
`std::process::Command`, so every Proton/Wine launch shares identical "is this
Proton or bare Wine?" logic. Callers then append the game exe + args and set env.

It works in three stages:

1. **Directory resolution** (`:126`): if given a directory, it probes for a
   binary inside it, in priority order:
   - `<dir>/proton`
   - `<dir>/bin/wine`
   - `<dir>/bin/wine64`
2. **Identification & command building** (`:137`):
   - file name `proton` → `Command::new(path)` with **`run`** pushed as the first
     arg (`proton run <exe> …`).
   - file name `wine` / `wine64` → `Command::new(path)` with **no** subcommand
     (bare `wine <exe> …`).
3. **Last resort** (`:149`): if it's some other existing file, run it directly.
   Otherwise it `bail!`s with `"Failed to resolve a valid runner binary from …"`.

Callers (all append exe/args/env afterward): `src/infra/runners/wine_tkg.rs:1067`
and `:1401`. The master-Steam-prefix paths in `src/launch/mod.rs` don't use it: they
run a bare wine binary from `resolve_runtime_wine`.

> **Why this matters for umu:** umu is invoked as `umu-run <exe>` (with its own
> `GAMEID`/`PROTONPATH` environment), which is a *different command shape* from
> both `proton run` and bare `wine`. Adding umu means teaching this function a
> third branch (or adding a sibling builder), see notes below.

### `resolve_runner`: runtime name → path

`src/core/utils.rs:178`

Resolves a runtime *name* (`Proton 9.0`, `GE-Proton9-20`, legacy `experimental`)
or a literal path to an on-disk runtime directory/binary. Absolute or already
existing paths pass through unchanged (`:228`). Otherwise it searches:

- `<library>/steamapps/common`
- `<library>/compatibilitytools.d`
- `steamapps/common` of every other Steam library, from `runner_library_roots`
  (`src/core/utils.rs:201`): the configured library first, then each
  `crate::library::steam_root_candidates()` root and every path listed in their
  `steamapps/libraryfolders.vdf` / `config/libraryfolders.vdf`, deduplicated by
  canonical path
- each Steam root candidate's `compatibilitytools.d`
- the detected Steam root's `compatibilitytools.d` (via
  `crate::compat::proton::compat_tools_dir()`, handles Flatpak/non-standard roots) (`:247`)
- `~/.local/share/lutris/runners/wine`

The configured library's dirs come first, so it wins a tie. `resolve_runner_opt`
delegates to `resolve_runner_opt_in(name, library_root, steam_roots)`
(`src/core/utils.rs:222`), which takes the Steam roots as a parameter for tests.

Matching is two-tier: exact directory-name first (`:252`), then a normalized
**fuzzy** match (`normalize_runner_name` strips punctuation/case, `:163`) so
`experimental` finds `Proton - Experimental` (`:260`). Prefers an exact normalized
match, then the shortest candidate name. `resolve_runner_opt` returns `None` quietly
when nothing matches. `resolve_runner` then logs a warning and falls back to the name
as a path so the caller can surface a clear error (`:189`).

### Proton path helpers

- **`derive_runner_root`** (`src/core/utils.rs:1039`): from a binary path, derive the
  runtime's root directory. If the binary lives in a `bin/` dir (wine-tkg layout)
  the root is one level up. Otherwise (the `proton` script case) it's the parent.
  Used to anchor component detection.
- **`get_master_steam_config`** (`src/core/utils.rs:1685`) → `MasterSteamConfig`
  (`:1678`): resolves `~/.config/Aurelia/master_steam_prefix` and detects whether
  the prefix layout is `…/pfx/drive_c` (`"pfx"`) or `…/drive_c` (`"root"`),
  exposing `root_dir`, `wine_prefix`, `layout_kind`, and a discovered
  `steam_exe`. `resolve_master_wineprefix` (`:1742`) is the thin accessor for the
  resolved prefix.
- **`find_steam_exe_in_prefix`** (`src/core/utils.rs:1710`): locates `steam.exe`
  inside a prefix (`Program Files (x86)/Steam` then `Program Files/Steam`), matching
  the file name case-insensitively (Steam's installer writes `Steam.exe`).

### `steam_wineprefix_for_game`: WINEPREFIX / compatdata resolution

`src/core/utils.rs:2054`

Decides which `WINEPREFIX` a given app runs in. `steam_wineprefix_for_game` looks up
the per-game `UserAppConfig` in the store and delegates to `wineprefix_for_game`
(`:2063`). Logic:

1. Take the per-game `UserAppConfig`, if any.
2. Compute `use_steam_runtime` from the tri-state `SteamRuntimePolicy`
   (`Enabled` / `Disabled` / `Auto`→falls back to the legacy `use_steam_runtime`
   bool) (`:2069`).
3. `use_per_game_compat_data` is true only when the Steam runtime is in use
   **and** `steam_prefix_mode == PerGame`. Without a per-game config it falls back to
   `config.use_shared_compat_data` (`:2077`).
4. **Per-game** → `proton_compat_prefix` → `<game library>/steamapps/compatdata/<app_id>/pfx`.
   **Shared** → `resolve_master_wineprefix()` (the master Steam prefix).

`steam_wineprefix_for_game`, `wineprefix_for_game`, `proton_compat_prefix` and
`game_save_prefix` all take the game's `install_path: Option<&Path>`. The compatdata
dir lives in the **library that holds the game**, not always the configured one
(`game_compat_data_dir`, `src/core/utils.rs:2102`). `game_library_root`
(`src/core/utils.rs:2125`) picks it in this order:

1. `library_from_install_path`: if the install path is `<lib>/steamapps/common/<dir>`
   and `<lib>/steamapps/appmanifest_<app_id>.acf` exists, use `<lib>`.
2. `game_library_root_in`: the configured library if it has the appmanifest, else the
   first library with it among the Steam root candidates and the paths listed in the
   `libraryfolders.vdf` of the configured library and of each root.
3. Otherwise the configured `steam_library_path`.

If the game's library differs from the configured one, an older prefix still exists
under the configured library and none exists yet in the game's library,
`game_compat_data_dir` logs a warning naming both paths (move it to keep saves). It
does not move anything.

Callers: `src/steam_client/launch.rs` (`steam_wineprefix_for_game` for the running
record, `game_save_prefix` for cloud sync), `src/commands/cloud.rs` (`game_save_prefix`),
`src/launch/stages/prepare_prefix.rs` and `src/launch/stages/resolve_dll_providers.rs`
(`wineprefix_for_game`), `src/infra/runners/wine_tkg.rs` (`effective_game_prefix`;
`SteamLayout` also uses `game_library_root` for `STEAM_COMPAT_DATA_PATH`) and
`src/infra/runners/luxtorpeda.rs` (`compat_data_path`, via `game_compat_data_dir`).

> The distinction between **per-game compatdata** and the **shared master
> prefix** is load-bearing for process tracking: `running.rs` only records a
> `wineprefix` for per-game prefixes, never the shared master prefix (which also
> hosts the Steam client and must not be swept). See below.

### DLL override helpers

**`build_dll_overrides`** (`src/core/utils.rs:1587`) builds the `WINEDLLOVERRIDES`
string. Key behaviors:

- **Standalone vs Steam-enabled** (`:1602`): in standalone mode it neutralizes
  Steam client DLLs (`steamclient=n`, `steam_api=n`, `lsteamclient=` …) so a game
  runs without a Steam client. When Steam is enabled those are left to Proton's
  defaults so `lsteamclient` can bridge to the running client.
- `no_overlay` disables the Steam overlay renderer DLLs (`:1616`).
- `force_builtin_d3d` forces Wine's builtins for all D3D DLLs and returns early
  (`:1621`).
- DXVK (`:1639`) and VKD3D / VKD3D-Proton (`:1665`) push `n,b`-style native
  overrides, with a `strict_dxvk` mode and a "game ships its own DLLs" carve-out.

Later edits to that string go through **name-aware merge helpers** instead of string
appends. `normalize_dll_name` lowercases and drops `.dll`. `merge_dll_overrides(existing,
entries)` removes each named DLL from any existing group (`a,b=n` keeps the other names)
and appends the new `name=mode` entries, so a DLL never appears twice with conflicting
modes. Groups without `=` are kept as they are. `fill_dll_overrides` adds only DLLs not yet present. `dll_override_mode` returns a
DLL's current mode, `dll_override_names` the set of names, and `dll_override_entries`
splits a user string into `(name, mode)` pairs. `WineTkgRunner` uses them for resolved
native DLLs (`merge_dll_overrides`, skipped when the DLL is already native), fixup DLL
overrides and a fixup `WINEDLLOVERRIDES` env value (`fill_dll_overrides`: computed
entries win), and the per-game `WINEDLLOVERRIDES` env variable (`merge_dll_overrides`:
the user wins per DLL) (see
[11](Architecture-11-Proton-Runners)).

**`deploy_dll_symlinks`** (`src/core/utils.rs:1911`) / **`deploy_one_dll_symlink`**
(`:1874`) symlink resolved provider DLLs into the prefix's `system32`/`syswow64`,
backing up real files to `*.dll.bak`. It also deploys the sibling architecture in
64-bit prefixes via `find_sibling_dll` (`:1983`). **`cleanup_dll_symlinks`**
(`:2009`) removes those symlinks and restores backups.

### Graphics component detection

`detect_runner_components` (`:1054`) returns a `RunnerComponents` struct (`:1008`)
populated by per-component detectors (`detect_dxvk`, `detect_vkd3d_proton`,
`detect_vkd3d`, `detect_nvapi`). Each checks three `ComponentSource`s in order:
bundled-with-runner, installed-in-prefix, system-wide (`:1023`). Versions are
parsed from `version` files or sniffed out of DLL byte strings via
`extract_version_from_dll` (`:1436`, regex semver match) and normalized by
`parse_short_version` (`:1377`).

### STEAM_COMPAT / Steam-client helpers

- **`host_steam_client_path`** (`src/core/utils.rs:658`): the real Steam install dir,
  used as `STEAM_COMPAT_CLIENT_INSTALL_PATH` so Proton's `lsteamclient` can reach the
  running client. The root comes from `config::detect_steam_path`, which (outside
  Windows) checks the legacy native paths plus `library::steam_root_candidates()` (Flatpak, Snap, Debian)
  and, via `pick_steam_root`, prefers the root whose `config/loginusers.vdf` is newest
  (the most recent sign-in), else the first existing one. Symlinked roots count once.
  Outside Windows it returns `None` unless `steam_client_installed` finds a real client:
  `ubuntu12_32/steam`, `steam.sh` or `steam.exe` in the root, `steam` on `PATH`, or a
  Flatpak `com.valvesoftware.Steam` app dir. A leftover data dir alone no longer counts.
- **`setup_fake_steam_trap`** (`:627`): creates dummy `steam`/`steam.sh`
  no-op scripts under `<config>/fake_env`, used as a fake
  `STEAM_COMPAT_CLIENT_INSTALL_PATH` in standalone launches and for the master Steam
  prefix (`src/infra/runners/trait.rs:86`, `src/launch/mod.rs:208`).
- **`is_steam_running`** (`src/core/utils.rs:729`) / **`ensure_steam_running`**
  (`:791`), Linux only (`is_steam_running` is always `false` elsewhere): detect the
  host client (via `$HOME/.steam/steam.pid` then a `/proc` scan for
  `steam`/`steamwebhelper`; zombie entries, `State: Z`, don't count) and, if absent,
  start it with `-silent` through `start_steam_detached` so Steamworks/Family-Sharing
  has a client to talk to. A failed start is logged, not fatal.
- **`start_steam_detached(args)`** (`:902`, Linux): picks a launcher with
  `steam_launcher` and spawns it with null stdio in its own session (`setsid`). A
  thread waits on the child so no zombie is left in a long-lived daemon. Errors if no
  launcher is found. `steam_launcher` (`:859`) classifies the root with
  `steam_root_kind` (`Native` / `Flatpak` / `Snap`, by path) and returns a
  `SteamLauncher { program, prefix_args }`: `flatpak run com.valvesoftware.Steam` for a
  Flatpak root (when `flatpak` is on `PATH`), else `steam` on `PATH`, else
  `<root>/steam.sh` (native roots only, never inside a Flatpak or Snap root), else
  Flatpak if its app dir exists. The root is `config::detect_steam_path()`.
  `SteamClient::shutdown_steam`/`start_steam` use it on Linux with `-shutdown` /
  `-silent`, and `wait_until(done, timeout, interval)` (`:804`), a blocking poll, waits
  up to 30 s for Steam to exit (see
  [03](Architecture-03-Steam-Client-Core#host-desktop-steam-control-windows-and-linux)).

### GPU / PRIME & misc

- **`list_available_gpus`** (`:1753`): scans `/sys/class/drm/card*` for vendor and
  device PCI IDs and classifies discrete vs integrated. There is no separate PRIME
  helper: `WineTkgRunner::build_env` (`src/infra/runners/wine_tkg.rs`) matches the
  per-game `gpu_preference` against this list and, for an NVIDIA GPU, sets
  `__NV_PRIME_RENDER_OFFLOAD` / `__GLX_VENDOR_LIBRARY_NAME` etc. itself.
- **`detect_exe_architecture`** (`:1820`): reads the PE header (MZ → `0x3C`
  offset → COFF machine field) to return `X86` / `X86_64` / `Unknown`.
- **`ensure_steam_appid`** (`:30`): writes `steam_appid.txt` only when the file is
  missing (`create_new`), so a game's own file is never overwritten. If the write
  fails, the partial file is removed so a later launch can retry. It returns whether
  it wrote the file. `ensure_steam_appid_logged` (`:65`) logs instead of failing and is
  what the launch paths call.
- **Path safety**: `is_safe_dir_name` (`:74`) accepts only one plain directory name
  (no separators, `..` or roots), used for PICS/appmanifest `installdir` values and
  runtime package names.
  `safe_relative_path` (`:85`) turns a manifest path into a relative path, rejecting
  `..`, roots and NULs. `resolves_within` (`:102`) checks that the nearest existing
  ancestor of a path canonicalizes inside a root. The depot browser uses the last two
  (see below).

---

## `luxtorpeda.rs`: plugin manager

`src/compat/luxtorpeda.rs`, on top of the shared `src/compat/plugin.rs`

Luxtorpeda is an optional **Steam Play compatibility tool** that runs games on
native Linux engines instead of Proton. Aurelia never bundles it. It is
downloaded on demand into `~/.config/Aurelia/plugins/luxtorpeda` and invoked over
a process boundary, exactly like Steam invokes a compatibility tool. The download
lifecycle is shared with the umu-launcher plugin: `luxtorpeda.rs` only describes
itself in a `PluginSpec` (`SPEC`, `src/compat/luxtorpeda.rs:19`: id, Codeberg
`release_api`, `toolmanifest.vdf` root marker, `entry_point`) and delegates to
`plugin.rs`.

| Concern | Function | Line |
| --- | --- | --- |
| Plugin dir | `plugin::plugin_dir` | `src/compat/plugin.rs:45` |
| Discovery | `find_tool_root` (→ `plugin::find_root`), `installed` | `src/compat/luxtorpeda.rs:32`, `:62` |
| Entry-point resolution | `entry_point`, `parse_commandline` | `src/compat/luxtorpeda.rs:39`, `:51` |
| Latest-release lookup | `plugin::latest_release` (Gitea/GitHub release JSON) | `src/compat/plugin.rs:104` |
| Install / update | `install` → `plugin::install` → `plugin::install_payload` | `src/compat/luxtorpeda.rs:76`, `src/compat/plugin.rs:86`, `:162` |
| Ensure usable (status/path) | `ensure_installed` (→ `plugin::ensure_managed`) | `src/compat/luxtorpeda.rs:85` |
| Uninstall | `uninstall` (→ `plugin::uninstall`) | `src/compat/luxtorpeda.rs:99` |

- **Discovery** (`installed`, `src/compat/luxtorpeda.rs:62`): a configured `custom`
  path (externally managed luxtorpeda) takes precedence over the managed plugin dir.
  The tool root is the directory containing `toolmanifest.vdf` (either `base` itself
  or its first subdir, `plugin::find_root` `src/compat/plugin.rs:57`).
- **Entry point** (`entry_point`, `src/compat/luxtorpeda.rs:39`): parses the
  `commandline` value from `toolmanifest.vdf` (first whitespace token, relative to the
  root). Falls back to `<root>/luxtorpeda`.
- **Install** (`plugin::install_payload`, `src/compat/plugin.rs:162`): queries the
  spec's "latest release" endpoint (Codeberg for luxtorpeda), prefers a `.tar.gz`,
  then `.tar.xz`, then a plain `.tar` asset (`pick_archive`; umu-launcher ships its
  zipapp as a plain `.tar`), skipping `.sha*` sidecars, wipes the plugin dir,
  downloads via `crate::compat::proton::download_to`, extracts via
  `crate::compat::proton::extract_tarball`, and stamps the tag into `.aurelia_version`
  (`version_stamp`, `src/compat/plugin.rs:52`).
- **`ensure_installed`** (`src/compat/luxtorpeda.rs:85`): a configured `custom`
  install is used as-is and **nothing is ever downloaded** (errors if it lacks a
  manifest). Otherwise the managed plugin is used, downloading on first use.

---

## `depot_browser.rs`: depot inspection & single-file download

`src/library/depot_browser.rs`

Lets a user browse a Steam app's depots and pull individual files without a full
install, using an authenticated `steam_vent` connection + `steam_cdn`.

| Function | Purpose | Line |
| --- | --- | --- |
| `fetch_depots` | List an app's depots (id, name, max size, public manifest id) | `src/library/depot_browser.rs:56` |
| `fetch_manifest_files` | Walk a manifest's file tree (name, size, SHA, chunk count) | `src/library/depot_browser.rs:88` |
| `download_single_file` | Decrypt + download one file from a depot to disk | `src/library/depot_browser.rs:133` |
| `request_code` | Manifest request code (newer manifests need it), `None` on failure | `src/library/depot_browser.rs:195` |
| `resolve_manifest_id` | Resolve `"public"`/empty/numeric manifest refs | `src/library/depot_browser.rs:202` |
| `fetch_appinfo` | PICS product-info request → parse the appinfo VDF | `src/library/depot_browser.rs:225` |

Key types: `DepotInfo` (`:11`) and `ManifestFileEntry` (`:19`). `fetch_appinfo`
gets the app's PICS product-info buffer through `crate::steam_client::pics_app_buffer`
(which retries with a PICS access token for token-gated apps) and parses the VDF blob
with `keyvalues_serde` (`:233`). Depot SHA hashes are computed by chaining each
chunk's SHA through `sha1` (`:114`).

Both manifest functions take a ready `&CDNClient` instead of building a bare one.
`SteamClient::browser_cdn_client` (`src/steam_client/content.rs:71`) asks Steam for
content servers for the connection's cell, takes up to `HOST_POOL_SIZE` (4) of them,
fetches a CDN auth token per host (`cdn_servers`, a missing token is logged and left
`None`) and builds `CDNClient::with_servers`. The same `cdn_servers`/`cdn_pool` helpers
build the install path's host pools. Each function then gets the depot decryption key
and the manifest request code and passes both to `get_manifest`. `fetch_manifest_files`
treats a missing key as `None`. `download_single_file` requires the key. It takes the
caller's Tokio `Runtime` (created in `SteamClient::download_single_file`,
`src/steam_client/content.rs:564`, which also built the CDN client on it) and
`block_on`s the async CDN calls.

`download_single_file` keeps the write inside the output directory. The manifest path
goes through `safe_relative_path` (an absolute path, `..` or NUL is an "unsafe path in
manifest" error), the output dir is created and canonicalized, and the joined target
must pass `resolves_within(root, …)` (`:176`), so a symlinked parent can't redirect it.
An existing symlink at the target itself is removed first, so the file is never
written through a link (`:183`).

---

## `running.rs`: running-game tracking

`src/compat/running.rs`

`aurelia play` blocks in the foreground, so its child PID can't be queried from a
separate `aurelia stop` invocation. To bridge processes, each launch writes a
small JSON record under `~/.config/Aurelia/running/<app_id>.json`.

`RunningGame` (`src/compat/running.rs:35`):

| Field | Meaning |
| --- | --- |
| `app_id` | The Steam app id (also the file name). |
| `name` | Display name. |
| `pid` | PID Aurelia spawned: the game exe on Windows, the **runner** process for Proton/Wine. |
| `pid_start_time` | Start time of `pid` (via `sysinfo`). A record only "owns" its PID while a process with the same PID **and** start time exists (`owns_pid`), so a recycled PID is never signalled. `None` on old records. |
| `wineprefix` | The per-game `WINEPREFIX`, **only** for per-game (compatdata) prefixes, never the shared master prefix (which hosts the Steam client). Lets `stop` sweep leftover wine processes. |

| Function | Purpose | Line |
| --- | --- | --- |
| `RunningGame::new` / `set_pid` / `owns_pid` | Build a record (captures the start time), re-point it, check PID ownership | `src/compat/running.rs:57`, `:69`, `:77` |
| `process_start_time` | Start time of a PID, `None` if gone | `:85` |
| `record_launch` | Write the JSON record atomically (`atomic::write_atomic`) | `:106` |
| `load` | Read one record | `:115` |
| `clear` | Delete a record (called on exit / after stop) | `:122` |
| `list` | All recorded games, live or stale | `:130` |
| `processes_for_app` | Live PIDs whose environment has `STEAM_COMPAT_APP_ID=<id>` or `SteamAppId=<id>` (exact `/proc/<pid>/environ` entry match, unix) | `:153` |
| `list_active` | `list` filtered through `reconcile` | `:200` |
| `reconcile` | Keep a record that owns its PID, re-point it at a surviving app process, or delete it as stale | `:206` |

After the spawned process exits, `play_game` keeps the record alive while
`processes_for_app` still finds the game (wrappers and script launchers exit before
the game), re-pointing it every 2 s, then removes it. `list_active` (backing the
`running` command) prunes records with neither their PID nor any app process left, so
an interrupted `aurelia play` (Ctrl-C) or a reboot doesn't linger.

---

## `proc_admin.rs`: `aurelia` process administration

`src/compat/proc_admin.rs`

Discovery + termination of *other* `aurelia` processes (not game processes).
Backs `aurelia kill` and `aurelia daemon stop|list`. Uses `sysinfo`.

| Item | Purpose | Line |
| --- | --- | --- |
| `AureliaProcess` | pid + `is_daemon` + full command line | `src/compat/proc_admin.rs:7` |
| `is_aurelia_name` | exe name is `aurelia`/`aurelia.exe` (case-insensitive) | `src/compat/proc_admin.rs:18` |
| `cmd_is_daemon` | distinguishes a session daemon from `daemon stop|list` / clients | `src/compat/proc_admin.rs:24` |
| `find_aurelia_processes` | enumerate all `aurelia` procs except self | `src/compat/proc_admin.rs:31` |
| `kill_pids` | terminate the given pids, returns count signalled | `src/compat/proc_admin.rs:58` |

`cmd_is_daemon` parses the process's argv with the real CLI parser
(`crate::cli::Cli::try_parse_from`) and reports a daemon only for
`Command::Daemon { command: None, .. }`, i.e. `aurelia [global flags] daemon
[--socket …]`. Admin calls (`daemon stop|list`), other commands whose arguments
happen to contain `daemon`, and argv that doesn't parse are not daemons.

> Note: killing a *game* (`aurelia stop`) is **not** here. That lives in
> `src/steam_client/process.rs` (`stop_game`), which is the relevant code for the
> umu notes below. `proc_admin.rs` only manages Aurelia's own processes.

---

## `steam_urls.rs`: URL builders

`src/web/steam_urls.rs`

Pure string builders for conventional Steam CDN/storefront URLs, baked into
`--json` output (`list`, `info`, `dlc`) so a consuming driver (e.g. Heroic) gets
ready-to-use links instead of reconstructing them.

| Function | Output | Line |
| --- | --- | --- |
| `store_url` | `store.steampowered.com/app/<id>` | `:11` |
| `header_url` | `…/apps/<id>/header.jpg` | `:16` |
| `capsule_url` | `…/library_600x900.jpg` (portrait cover) | `:21` |
| `small_capsule_url` | `…/capsule_231x87.jpg` (DLC fallback) | `:26` |
| `hero_url` | `…/library_hero.jpg` | `:31` |
| `logo_url` | `…/logo.png` | `:36` |

Base constants: `CDN_APPS_BASE` and `STORE_APP_BASE` (`:7`–`:8`).

---

## `output.rs`: output/input routing

`src/core/output.rs`

Routes CLI output (and stdin) either to the real process streams (standalone) or
into a per-request channel (inside the daemon). This is *transport* routing, not
JSON-vs-human formatting. The json/human choice is made by command handlers
elsewhere. They all emit through these macros.

| Item | Purpose | Line |
| --- | --- | --- |
| `Stream` / `OutChunk` | stdout/stderr tag + a captured chunk | `src/core/output.rs:20`, `:26` |
| `OutputCtx` | per-request IO context (output sender + client stdin + client `cwd`) | `:33` |
| `user_path` / `user_path_str` | resolve a relative path against the client's `cwd` (scoped) or the process cwd | `:57`, `:73` |
| `scoped` | install a context for the duration of a future | `:83` |
| `write` | write to the channel if scoped, else the real stream | `:89` |
| `read_line` / `read_line_opt` | read a line from client stdin (scoped) or the shared real-stdin reader | `:118`, `:126` |
| `REAL_STDIN` / `real_stdin` / `pump_reader` | one process-wide reader of the real stdin, fed by an `aurelia-stdin` thread | `:135`, `:137`, `:150` |
| `read_line_opt_blocking` | blocking line read for sync prompts (`prompt_line`) | `:175` |
| `DaemonStdin` | buffers forwarded client stdin (or the real-stdin pump) into whole lines | `:212` |
| `cli_println!` / `cli_print!` / `cli_eprintln!` / `cli_eprint!` | `println!`-alikes routed through `write` | `:257`–`:287` |

The context is stored in a `tokio::task_local!` (`CTX`, `:77`). `write` uses
`try_with` so that outside a daemon scope it transparently falls back to
`stdout`/`stderr` (`:90`). Unscoped output inside the daemon (its own background
messages) is also passed to `relay::broadcast_daemon_output`, so a request watching
the daemon sees it. This lets one long-lived daemon execute commands for
many thin clients while each still sees its own streams.

**Client working directory.** `OutputCtx` also carries the forwarding client's `cwd`
from the request header. `user_path` leaves absolute and empty paths alone and joins
a relative one onto that `cwd` (scoped) or the process's own current directory.
`absolutize_path_args` (`src/main.rs`) runs every path-like CLI argument through it
before dispatch, so a relative `--library` or `--script` given to a forwarded command
means the client's directory, not the daemon's (see
[13, §3.2](Architecture-13-Daemon)).

**Standalone stdin.** Outside a scope, reads go through one shared, cancel-safe reader
instead of a fresh `BufReader` per call (which could swallow buffered lines). On first
use `real_stdin` starts the `aurelia-stdin` thread (`pump_reader`), which forwards raw
chunks into a channel drained by a `DaemonStdin`, the same line buffer the daemon uses
for client stdin. `read_line_opt_blocking` serves synchronous prompts. When not scoped,
stdin is a TTY and the pump has not started yet, it reads the line directly with
`std::io::stdin().read_line`, because an idle pump thread would steal the next line
`rpassword` reads (`direct_tty_read`). Otherwise it blocks on `read_line_opt`
(`block_in_place` on a multi-thread runtime, a direct read on a current-thread
runtime, a temporary runtime if there is none). Steam Guard codes for `login --code`
come from `read_line_opt` (passed to the login as a `CodeReader` future) and are fed
to steam-vent through an in-memory pipe (see [03](Architecture-03-Steam-Client-Core)).

---

## `atomic.rs`: crash-safe file writes

`src/core/atomic.rs`

Config and state files are replaced, never rewritten in place, so a crash or full
disk mid-write leaves the previous file instead of a truncated one.

| Function | Purpose | Line |
| --- | --- | --- |
| `write_atomic` | Write a temp file next to the target, `sync_all`, then `rename` over it | `src/core/atomic.rs:12` |
| `write_private` | Same, but the temp file is created `0600` on Unix (owner-only from the start) | `:17` |
| `write_atomic_async` | Either variant on Tokio's blocking pool | `:22` |

The temp file is `.<name>.<pid>.<counter>.tmp` in the target's directory (created if
missing), opened with `create_new`. It is removed when writing or renaming fails.
Callers: the `config.rs` JSON savers (`write_json_pretty`; `write_json_private` for
`session.json`), the daemon's version marker, the running-game records, the install
backlog, the collections store and the Steam Cloud sync state.

---

## `secret.rs`: redacted secrets

`src/core/secret.rs`

`Secret` wraps a `String` that must never reach a log: the refresh token and web token
in `SessionState`, a pasted web token (`WebTokenInfo`), the web-session cookie and the login
password. Its `Debug` prints `Secret(<redacted>)`, so `{:?}` of a struct holding one is
safe. `Drop` zeroizes the buffer (`zeroize`). `expose()` returns the raw value and is
used only where it is sent. Serde reads and writes it as a plain string, so
`session.json` keeps its format.

---

## umu integration notes

umu (`umu-run`) is a launcher wrapper that picks up the Steam Linux Runtime and a
Proton build (via `GAMEID` / `PROTONPATH` / `STEAM_COMPAT_*` env) and spawns the
game under Proton. Integrating it touches the two `utils.rs` chokepoints plus the
process-tracking story.

### 1. `build_runner_command` (`src/core/utils.rs:123`): command shape

Today this emits exactly two shapes: `proton run <exe>` (when the resolved binary
is named `proton`) and bare `wine <exe>`. umu is a **third** shape:
`umu-run <exe>` with no `run` subcommand and its own environment. Integration
means adding a branch here (or a sibling builder it delegates to) that detects a
umu launcher and builds `Command::new("umu-run")`, keeping this the single place
every launch path (`src/infra/runners/wine_tkg.rs:1067`, `:1401`) goes through.
`resolve_runner` (`:178`) may also need a umu-aware lookup so a configured umu/Proton
name resolves correctly.

### 2. `steam_wineprefix_for_game` (`src/core/utils.rs:2054`): prefix resolution

umu still runs the game inside a `WINEPREFIX`/compatdata directory. This function
already produces the right path (per-game
`<game library>/steamapps/compatdata/<app_id>/pfx` or the shared master prefix), so
umu should be wired to **consume** its output rather than computing prefixes
independently. Crucially, umu expects `STEAM_COMPAT_DATA_PATH` to point at the
compatdata *parent* (`…/compatdata/<app_id>`), while this helper returns the
`pfx` child. The caller must pass the parent as `STEAM_COMPAT_DATA_PATH` and the
`pfx` child as `WINEPREFIX`, mirroring how `src/launch/mod.rs:204`–`:205` (master
prefix) and `src/infra/runners/wine_tkg.rs` set these today.

### 3. Process tracking must survive umu's child Proton processes

umu adds an extra layer of indirection: `umu-run` execs/forks a Proton runtime
which in turn re-parents the game's `steam.exe` shim, the game exe, and
`wineserver`. The PID Aurelia records (`running.rs` `pid`) is the **top of the
tree it spawned** (the umu/runner process), which Proton/umu may exit out from
under or re-parent away from. Aurelia already anticipates exactly this for
Proton:

- `running.rs` records the per-game `wineprefix` (`src/compat/running.rs:52`), but
  only for per-game compatdata prefixes, never the shared master prefix.
- `stop_game` (`src/steam_client/process.rs:171`) does **not** rely on the PID
  tree alone. It first `reconcile`s the record (a stale one is cleared and `stop`
  fails), then:
  1. sweeps wine processes inside the recorded per-game prefix
     (`kill_wine_processes_in_prefix`, `process.rs:285`),
  2. and (the authoritative path) kills **every process carrying
     `STEAM_COMPAT_APP_ID=<app_id>` in its environment**
     (`kill_processes_for_app`, `process.rs:213`), scanning `/proc/*/environ`,
  3. then kills the recorded PID tree (`kill_process_tree`), but only if the record
     still owns that PID (same start time).

This `STEAM_COMPAT_APP_ID` environment sweep is what makes umu safe to track:
umu launches Proton with `STEAM_COMPAT_APP_ID` set, and Proton propagates it to
every child, so even re-parented children launched via umu are found and stopped
regardless of how the process tree was reshaped. The integration requirement is
therefore: **ensure the umu invocation sets `STEAM_COMPAT_APP_ID=<app_id>`** (and
records the per-game `wineprefix`) so the existing sweep keeps working. If umu is
ever used with the shared master prefix, the prefix-sweep path must stay disabled
(as it already is) since that prefix also hosts the Steam client.

### Summary of integration surface

| Concern | Where | Action for umu |
| --- | --- | --- |
| Command shape | `build_runner_command` `src/core/utils.rs:123` | Add a `umu-run` branch (no `run` subcommand) |
| Prefix path | `steam_wineprefix_for_game` `src/core/utils.rs:2054` | Reuse output. Pass compatdata parent as `STEAM_COMPAT_DATA_PATH`, `pfx` as `WINEPREFIX` |
| Liveness/stop | `running.rs` + `steam_client/process.rs` | Record per-game `wineprefix`. Ensure `STEAM_COMPAT_APP_ID` is set so the `/proc/environ` sweep finds umu's children |
