# 15. Shared Utilities & Standalone Modules

This page documents Aurelia's shared helper module (`utils.rs`) plus several
smaller, mostly self-contained modules: the top-level luxtorpeda plugin manager,
the depot browser, Steam URL builders, running-game tracking, process
administration, and CLI output routing.

These are the "connective tissue" of the launcher. `utils.rs` in particular is
where every Proton/Wine launch funnels through `build_runner_command` and where
the per-game `WINEPREFIX` is decided by `steam_wineprefix_for_game`, both of
which are the primary integration points for a future **umu** runner (see the
[umu integration notes](#umu-integration-notes) at the end).

---

## Module overview

| Module | File | Role |
| --- | --- | --- |
| Shared utilities | `src/utils.rs` | Runner command building, prefix resolution, Proton/runtime path helpers, DLL override + symlink deploy, graphics-component detection, GPU/PRIME detection, master-Steam-prefix layout, PE architecture sniffing |
| Luxtorpeda plugin manager | `src/luxtorpeda.rs` | Download-on-demand native-engine plugin (enable/install/path/status/uninstall) |
| Depot browser | `src/library/depot_browser.rs` | List depots, walk a manifest's file tree, download a single file from a depot |
| Steam URLs | `src/steam_urls.rs` | CDN artwork + storefront URL builders baked into `--json` output |
| Running-game tracking | `src/running.rs` | Cross-process record of games Aurelia launched (`running` / `stop`) |
| Process admin | `src/compat/proc_admin.rs` | Enumerate/kill `aurelia` processes (`kill`, `daemon stop|list`) |
| Output routing | `src/core/output.rs` | `cli_*` macros + stdin routing for standalone vs daemon |

> Note: this `src/luxtorpeda.rs` is the **top-level plugin manager** (download
> manager + discovery). It is distinct from `src/infra/runners/luxtorpeda.rs`,
> which builds the actual launch command/environment (`STEAM_COMPAT_DATA_PATH`,
> `STEAM_COMPAT_CLIENT_INSTALL_PATH`) when a game is routed through luxtorpeda.

---

## `utils.rs` (detailed)

A grab-bag of cross-cutting helpers. The groups below matter most for launching.

### Helper groups at a glance

| Group | Key functions | Lines |
| --- | --- | --- |
| Runner command building | `build_runner_command` | `src/utils.rs:6` |
| Runtime name/path resolution | `resolve_runner`, `normalize_runner_name` | `src/utils.rs:58`, `:43` |
| Proton root derivation | `derive_runner_root` | `src/utils.rs:272` |
| Graphics component detection | `detect_runner_components`, `detect_dxvk`, `detect_vkd3d_proton`, `detect_vkd3d`, `detect_nvapi` | `src/utils.rs:287`, `:335`, `:389`, `:479`, `:449` |
| Version parsing | `parse_short_version`, `extract_version_from_dll` | `src/utils.rs:656`, `:721` |
| DLL overrides | `build_dll_overrides` | `src/utils.rs:771` |
| DLL override merging | `normalize_dll_name`, `dll_override_mode`, `dll_override_names`, `merge_dll_overrides`, `fill_dll_overrides`, `dll_override_entries` | `src/core/utils.rs:1479`, `:1506`, `:1521`, `:1530`, `:1567`, `:1578` |
| DLL symlink deploy/cleanup | `deploy_dll_symlinks`, `deploy_one_dll_symlink`, `cleanup_dll_symlinks`, `find_sibling_dll` | `src/utils.rs:1082`, `:1049`, `:1190`, `:1153` |
| Prefix resolution | `steam_wineprefix_for_game`, `get_master_steam_config`, `resolve_master_wineprefix`, `find_steam_exe_in_prefix` | `src/utils.rs:1225`, `:869`, `:912`, `:894` |
| Game library / compatdata | `game_library_root`, `library_from_install_path`, `game_library_root_in`, `game_compat_data_dir`, `proton_compat_prefix`, `game_save_prefix` | `src/core/utils.rs:2125`, `:2142`, `:2161`, `:2102`, `:2093`, `:2212` |
| STEAM_COMPAT / Steam-client helpers | `host_steam_client_path`, `is_steam_running`, `ensure_steam_running`, `setup_fake_steam_trap` | `src/utils.rs:166`, `:176`, `:211`, `:135` |
| Host Steam start/stop | `steam_client_installed`, `find_on_path`, `steam_flatpak_app_dirs`, `steam_root_kind`, `steam_launcher`, `start_steam_detached`, `wait_until` | `src/core/utils.rs:711`, `:687`, `:676`, `:840`, `:859`, `:902`, `:804` |
| `steam_appid.txt` | `ensure_steam_appid`, `ensure_steam_appid_logged` | `src/core/utils.rs:30`, `:65` |
| GPU / PRIME detection | `list_available_gpus`, `detect_prime_env` | `src/utils.rs:923`, `:303` |
| Misc | `copy_dir_all`, `detect_exe_architecture` | `src/utils.rs:121`, `:986` |

### `build_runner_command`: the single command chokepoint

`src/utils.rs:6`

This is the **one place** that turns a resolved runner path into a
`std::process::Command`, so every Proton/Wine launch shares identical "is this
Proton or bare Wine?" logic. Callers then append the game exe + args and set env.

It works in three stages:

1. **Directory resolution** (`:10`): if given a directory, it probes for a
   binary inside it, in priority order:
   - `<dir>/proton`
   - `<dir>/bin/wine`
   - `<dir>/bin/wine64`
2. **Identification & command building** (`:21`):
   - file name `proton` → `Command::new(path)` with **`run`** pushed as the first
     arg (`proton run <exe> …`).
   - file name `wine` / `wine64` → `Command::new(path)` with **no** subcommand
     (bare `wine <exe> …`).
3. **Last resort** (`:33`): if it's some other existing file, run it directly.
   Otherwise it `bail!`s with `"Failed to resolve a valid runner binary from …"`.

Callers (all append exe/args/env afterward):
- `src/launch/mod.rs:32` (master-prefix launch path)
- `src/infra/runners/wine_tkg.rs:191` and `:743`

> **Why this matters for umu:** umu is invoked as `umu-run <exe>` (with its own
> `GAMEID`/`PROTONPATH` environment), which is a *different command shape* from
> both `proton run` and bare `wine`. Adding umu means teaching this function a
> third branch (or adding a sibling builder), see notes below.

### `resolve_runner`: runtime name → path

`src/utils.rs:58`

Resolves a runtime *name* (`Proton 9.0`, `GE-Proton9-20`, legacy `experimental`)
or a literal path to an on-disk runtime directory/binary. Absolute or already
existing paths pass through unchanged (`:60`). Otherwise it searches:

- `<library>/steamapps/common`
- `<library>/compatibilitytools.d`
- `steamapps/common` of every other Steam library, from `runner_library_roots`
  (`src/core/utils.rs:201`): the configured library first, then each
  `crate::library::steam_root_candidates()` root and every path listed in their
  `steamapps/libraryfolders.vdf` / `config/libraryfolders.vdf`, deduplicated by
  canonical path
- each Steam root candidate's `compatibilitytools.d`
- the detected Steam root's `compatibilitytools.d` (via
  `crate::proton::compat_tools_dir()`, handles Flatpak/non-standard roots) (`:71`)
- `~/.local/share/lutris/runners/wine`

The configured library's dirs come first, so it wins a tie. `resolve_runner_opt`
delegates to `resolve_runner_opt_in(name, library_root, steam_roots)`
(`src/core/utils.rs:222`), which takes the Steam roots as a parameter for tests.

Matching is two-tier: exact directory-name first (`:77`), then a normalized
**fuzzy** match (`normalize_runner_name` strips punctuation/case, `:43`) so
`experimental` finds `Proton - Experimental` (`:84`). Prefers an exact normalized
match, then the shortest candidate name. Falls back to the name as a path so the
caller can surface a clear error (`:117`).

### Proton path helpers

- **`derive_runner_root`** (`src/utils.rs:272`): from a binary path, derive the
  runtime's root directory. If the binary lives in a `bin/` dir (wine-tkg layout)
  the root is one level up. Otherwise (the `proton` script case) it's the parent.
  Used to anchor component detection.
- **`get_master_steam_config`** (`src/utils.rs:869`) → `MasterSteamConfig`
  (`:861`): resolves `~/.config/Aurelia/master_steam_prefix` and detects whether
  the prefix layout is `…/pfx/drive_c` (`"pfx"`) or `…/drive_c` (`"root"`),
  exposing `root_dir`, `wine_prefix`, `layout_kind`, and a discovered
  `steam_exe`. `resolve_master_wineprefix` (`:912`) is the thin accessor for the
  resolved prefix.
- **`find_steam_exe_in_prefix`** (`src/utils.rs:894`): locates `steam.exe`
  inside a prefix (`Program Files (x86)/Steam` then `Program Files/Steam`).

### `steam_wineprefix_for_game`: WINEPREFIX / compatdata resolution

`src/utils.rs:1225`

Decides which `WINEPREFIX` a given app runs in. Logic:

1. Read the per-game `UserConfig` (`:1230`).
2. Compute `use_steam_runtime` from the tri-state `SteamRuntimePolicy`
   (`Enabled` / `Disabled` / `Auto`→falls back to the legacy `use_steam_runtime`
   bool) (`:1232`).
3. `use_per_game_compat_data` is true only when the Steam runtime is in use
   **and** `steam_prefix_mode == PerGame`. Otherwise it falls back to
   `config.use_shared_compat_data` (`:1240`).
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
   first library with it among the Steam root candidates and the paths in their
   `libraryfolders.vdf`.
3. Otherwise the configured `steam_library_path`.

If the game's library differs from the configured one and an older prefix still exists
under the configured library, `game_compat_data_dir` logs a warning naming both paths
(move it to keep saves). It does not move anything.

Callers: `src/steam_client/launch.rs`, `src/launch/stages/prepare_prefix.rs`,
`src/launch/stages/resolve_dll_providers.rs`, `src/infra/runners/wine_tkg.rs`
(`effective_game_prefix`; `SteamLayout` also uses `game_library_root` for
`STEAM_COMPAT_DATA_PATH`) and `src/infra/runners/luxtorpeda.rs` (`compat_data_path`).

> The distinction between **per-game compatdata** and the **shared master
> prefix** is load-bearing for process tracking: `running.rs` only records a
> `wineprefix` for per-game prefixes, never the shared master prefix (which also
> hosts the Steam client and must not be swept). See below.

### DLL override helpers

**`build_dll_overrides`** (`src/utils.rs:771`) builds the `WINEDLLOVERRIDES`
string. Key behaviors:

- **Standalone vs Steam-enabled** (`:786`): in standalone mode it neutralizes
  Steam client DLLs (`steamclient=n`, `steam_api=n`, `lsteamclient=` …) so a game
  runs without a Steam client. When Steam is enabled those are left to Proton's
  defaults so `lsteamclient` can bridge to the running client.
- `no_overlay` disables the Steam overlay renderer DLLs (`:800`).
- `force_builtin_d3d` forces Wine's builtins for all D3D DLLs and returns early
  (`:805`).
- DXVK (`:823`) and VKD3D / VKD3D-Proton (`:849`) push `n,b`-style native
  overrides, with a `strict_dxvk` mode and a "game ships its own DLLs" carve-out.

Later edits to that string go through **name-aware merge helpers** instead of string
appends. `normalize_dll_name` lowercases and drops `.dll`. `merge_dll_overrides(existing,
entries)` removes each named DLL from any existing group (`a,b=n` keeps the other names)
and appends the new `name=mode` entries, so a DLL never appears twice with conflicting
modes. `fill_dll_overrides` adds only DLLs not yet present. `dll_override_mode` returns a
DLL's current mode, `dll_override_names` the set of names, and `dll_override_entries`
splits a user string into `(name, mode)` pairs. `WineTkgRunner` uses them for resolved
native DLLs, game fixups and per-game `WINEDLLOVERRIDES` (see
[11](Architecture-11-Proton-Runners)).

**`deploy_dll_symlinks`** (`src/utils.rs:1082`) / **`deploy_one_dll_symlink`**
(`:1049`) symlink resolved provider DLLs into the prefix's `system32`/`syswow64`,
backing up real files to `*.dll.bak`. It also deploys the sibling architecture in
64-bit prefixes via `find_sibling_dll` (`:1153`). **`cleanup_dll_symlinks`**
(`:1190`) removes those symlinks and restores backups.

### Graphics component detection

`detect_runner_components` (`:287`) returns a `RunnerComponents` struct (`:240`)
populated by per-component detectors (`detect_dxvk`, `detect_vkd3d_proton`,
`detect_vkd3d`, `detect_nvapi`). Each checks three `ComponentSource`s in order:
bundled-with-runner, installed-in-prefix, system-wide (`:255`). Versions are
parsed from `version` files or sniffed out of DLL byte strings via
`extract_version_from_dll` (`:721`, regex semver match) and normalized by
`parse_short_version` (`:656`).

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
- **`setup_fake_steam_trap`** (`:135`): creates dummy `steam`/`steam.sh`
  no-op scripts under `<config>/fake_env`, used as a fake
  `STEAM_COMPAT_CLIENT_INSTALL_PATH` in standalone launches (see
  `src/launch/mod.rs:56`).
- **`is_steam_running`** (`src/core/utils.rs:729`) / **`ensure_steam_running`**
  (`:791`): detect the host client (via `~/.steam/steam.pid` then a `/proc` scan for
  `steam`/`steamwebhelper`; zombie entries, `State: Z`, don't count) and, if absent,
  start it with `-silent` through `start_steam_detached` so Steamworks/Family-Sharing
  has a client to talk to.
- **`start_steam_detached(args)`** (`:902`, Linux): picks a launcher with
  `steam_launcher` and spawns it with null stdio in its own session (`setsid`). A
  thread waits on the child so no zombie is left in a long-lived daemon. Errors if no
  launcher is found. `steam_launcher` (`:859`) classifies the root with
  `steam_root_kind` (`Native` / `Flatpak` / `Snap`, by path) and returns a
  `SteamLauncher { program, prefix_args }`: `flatpak run com.valvesoftware.Steam` for a
  Flatpak root, else `steam` on `PATH`, else `<root>/steam.sh` (native roots only,
  never inside a sandboxed root), else Flatpak if installed.
  `SteamClient::shutdown_steam`/`start_steam` use it on Linux with `-shutdown` /
  `-silent`, and `wait_until` (`:804`) polls until Steam has exited.

### GPU / PRIME & misc

- **`detect_prime_env`** (`:303`): on hybrid Optimus systems returns the
  `__NV_PRIME_RENDER_OFFLOAD` / `__GLX_VENDOR_LIBRARY_NAME` etc. env vars to force
  the discrete NVIDIA GPU.
- **`list_available_gpus`** (`:923`): scans `/sys/class/drm/card*` for vendor and
  device PCI IDs and classifies discrete vs integrated.
- **`detect_exe_architecture`** (`:986`): reads the PE header (MZ → `0x3C`
  offset → COFF machine field) to return `X86` / `X86_64` / `Unknown`.

---

## `luxtorpeda.rs`: plugin manager

`src/luxtorpeda.rs`

Luxtorpeda is an optional **Steam Play compatibility tool** that runs games on
native Linux engines instead of Proton. Aurelia never bundles it. It is
downloaded on demand into `~/.config/Aurelia/plugins/luxtorpeda` and invoked over
a process boundary, exactly like Steam invokes a compatibility tool.

| Concern | Function | Line |
| --- | --- | --- |
| Plugin dir | `plugin_dir` | `src/luxtorpeda.rs:45` |
| Discovery | `find_tool_root`, `installed` | `:60`, `:100` |
| Entry-point resolution | `entry_point`, `parse_commandline` | `:77`, `:89` |
| Latest-release lookup | `latest_release` (Codeberg/Gitea API) | `:139` |
| Install / update | `install` | `:186` |
| Ensure usable (status/path) | `ensure_installed` | `:221` |
| Uninstall | `uninstall` | `:239` |

- **Discovery** (`installed`, `:100`): a configured `custom` path (externally
  managed luxtorpeda) takes precedence over the managed plugin dir. The tool root
  is the directory containing `toolmanifest.vdf` (either `base` itself or its
  first subdir, `find_tool_root` `:60`).
- **Entry point** (`entry_point`, `:77`): parses the `commandline` value from
  `toolmanifest.vdf` (first whitespace token, relative to the root). Falls back to
  `<root>/luxtorpeda`.
- **Install** (`install`, `:186`): queries Codeberg's "latest release" endpoint
  (`RELEASE_API`, `:18`), prefers a `.tar.gz`, then `.tar.xz`, then a plain
  `.tar` asset (`pick_archive`; umu-launcher ships its zipapp as a plain `.tar`),
  skipping `.sha*` sidecars, wipes the plugin dir, downloads via
  `crate::proton::download_to`, extracts via `crate::proton::extract_tarball`, and
  stamps the tag into `.aurelia_version` (`version_stamp`, `:50`).
- **`ensure_installed`** (`:221`): a configured `custom` install is used as-is and
  **nothing is ever downloaded** (errors if it lacks a manifest). Otherwise the
  managed plugin is used, downloading on first use.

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

Key types: `DepotInfo` (`:17`) and `ManifestFileEntry` (`:25`). `fetch_appinfo`
issues a `CMsgClientPICSProductInfoRequest` and parses the returned VDF blob with
`keyvalues_serde` (`:223`). Depot SHA hashes are computed by chaining each
chunk's SHA through `sha1` (`:115`).

Both manifest functions take a ready `&CDNClient` instead of building a bare one.
`SteamClient::browser_cdn_client` (`src/steam_client/content.rs:71`) asks Steam for
content servers for the connection's cell, takes up to `HOST_POOL_SIZE` (4) of them,
fetches a CDN auth token per host (`cdn_servers`, a missing token is logged and left
`None`) and builds `CDNClient::with_servers`. The same `cdn_servers`/`cdn_pool` helpers
build the install path's host pools. Each function then gets the depot decryption key
and the manifest request code and passes both to `get_manifest`. `fetch_manifest_files`
treats a missing key as `None`. `download_single_file` requires the key. It takes the
caller's Tokio `Runtime` (created in `SteamClient::download_single_file`, which also
built the CDN client on it) and `block_on`s the async CDN calls.

---

## `running.rs`: running-game tracking

`src/running.rs`

`aurelia play` blocks in the foreground, so its child PID can't be queried from a
separate `aurelia stop` invocation. To bridge processes, each launch writes a
small JSON record under `~/.config/Aurelia/running/<app_id>.json`.

`RunningGame` (`src/running.rs:16`):

| Field | Meaning |
| --- | --- |
| `app_id` | The Steam app id (also the file name). |
| `name` | Display name. |
| `pid` | PID Aurelia spawned: the game exe on Windows, the **runner** process for Proton/Wine. |
| `wineprefix` | The per-game `WINEPREFIX`, **only** for per-game (compatdata) prefixes, never the shared master prefix (which hosts the Steam client). Lets `stop` sweep leftover wine processes (`:23`). |

| Function | Purpose | Line |
| --- | --- | --- |
| `record_launch` | Write the JSON record (called at launch) | `src/running.rs:40` |
| `load` | Read one record | `:51` |
| `clear` | Delete a record (called on exit / after stop) | `:58` |
| `list` | All recorded games | `:65` |
| `is_alive` | Liveness via `/proc/<pid>` existence (unix) | `:86` |
| `list_active` | Live games only (prunes dead records as a side effect) | `:104` |

The launching process removes the record when the game exits. `list_active`
(backing the `running` command) additionally prunes records whose PID is gone, so
an interrupted `aurelia play` (Ctrl-C) doesn't linger.

---

## `proc_admin.rs`: `aurelia` process administration

`src/compat/proc_admin.rs`

Discovery + termination of *other* `aurelia` processes (not game processes).
Backs `aurelia kill` and `aurelia daemon stop|list`. Uses `sysinfo`.

| Item | Purpose | Line |
| --- | --- | --- |
| `AureliaProcess` | pid + `is_daemon` + full command line | `src/compat/proc_admin.rs:6` |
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

`src/steam_urls.rs`

Pure string builders for conventional Steam CDN/storefront URLs, baked into
`--json` output (`list`, `info`, `dlc`) so a consuming driver (e.g. Heroic) gets
ready-to-use links instead of reconstructing them.

| Function | Output | Line |
| --- | --- | --- |
| `store_url` | `store.steampowered.com/app/<id>` | `:11` |
| `header_url` | `…/apps/<id>/header.jpg` | `:17` |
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
`stdout`/`stderr` (`:90`). This lets one long-lived daemon execute commands for
many thin clients while each still sees its own streams.

**Standalone stdin.** Outside a scope, reads go through one shared, cancel-safe reader
instead of a fresh `BufReader` per call (which could swallow buffered lines). On first
use `real_stdin` starts the `aurelia-stdin` thread (`pump_reader`), which forwards raw
chunks into a channel drained by a `DaemonStdin`, the same line buffer the daemon uses
for client stdin. `read_line_opt_blocking` serves synchronous prompts. When not scoped,
stdin is a TTY and the pump has not started yet, it reads the line directly with
`std::io::stdin().read_line`, because an idle pump thread would steal the next line
`rpassword` reads (`direct_tty_read`). Otherwise it blocks on `read_line_opt`
(`block_in_place` on a multi-thread runtime, a direct read on a current-thread
runtime, a temporary runtime if there is none). Steam Guard codes for `login --code` are read the same way and fed to
steam-vent through an in-memory pipe (see [03](Architecture-03-Steam-Client-Core)).

---

## umu integration notes

umu (`umu-run`) is a launcher wrapper that picks up the Steam Linux Runtime and a
Proton build (via `GAMEID` / `PROTONPATH` / `STEAM_COMPAT_*` env) and spawns the
game under Proton. Integrating it touches the two `utils.rs` chokepoints plus the
process-tracking story.

### 1. `build_runner_command` (`src/utils.rs:6`): command shape

Today this emits exactly two shapes: `proton run <exe>` (when the resolved binary
is named `proton`) and bare `wine <exe>`. umu is a **third** shape:
`umu-run <exe>` with no `run` subcommand and its own environment. Integration
means adding a branch here (or a sibling builder it delegates to) that detects a
umu launcher and builds `Command::new("umu-run")`, keeping this the single place
every launch path (`src/launch/mod.rs:32`, `src/infra/runners/wine_tkg.rs:191`,
`:743`) goes through. `resolve_runner` (`:58`) may also need a umu-aware lookup so
a configured umu/Proton name resolves correctly.

### 2. `steam_wineprefix_for_game` (`src/utils.rs:1225`): prefix resolution

umu still runs the game inside a `WINEPREFIX`/compatdata directory. This function
already produces the right path (per-game
`<game library>/steamapps/compatdata/<app_id>/pfx` or the shared master prefix), so
umu should be wired to **consume** its output rather than computing prefixes
independently. Crucially, umu expects `STEAM_COMPAT_DATA_PATH` to point at the
compatdata *parent* (`…/compatdata/<app_id>`), while this helper returns the
`pfx` child. The caller must pass the parent as `STEAM_COMPAT_DATA_PATH` and the
`pfx` child as `WINEPREFIX`, mirroring how `src/launch/mod.rs:51`–`:52` and
`src/infra/runners/wine_tkg.rs` set these today.

### 3. Process tracking must survive umu's child Proton processes

umu adds an extra layer of indirection: `umu-run` execs/forks a Proton runtime
which in turn re-parents the game's `steam.exe` shim, the game exe, and
`wineserver`. The PID Aurelia records (`running.rs` `pid`) is the **top of the
tree it spawned** (the umu/runner process), which Proton/umu may exit out from
under or re-parent away from. Aurelia already anticipates exactly this for
Proton:

- `running.rs` records the per-game `wineprefix` (`src/running.rs:23`), but only
  for per-game compatdata prefixes, never the shared master prefix.
- `stop_game` (`src/steam_client/process.rs:87`) does **not** rely on the PID
  tree alone. It:
  1. sweeps wine processes inside the recorded per-game prefix
     (`kill_wine_processes_in_prefix`, `process.rs:176`),
  2. and (the authoritative path) kills **every process carrying
     `STEAM_COMPAT_APP_ID=<app_id>` in its environment**
     (`kill_processes_for_app`, `process.rs:120`), scanning `/proc/*/environ`,
  3. then finally kills the recorded PID tree (`kill_process_tree`).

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
| Command shape | `build_runner_command` `src/utils.rs:6` | Add a `umu-run` branch (no `run` subcommand) |
| Prefix path | `steam_wineprefix_for_game` `src/utils.rs:1225` | Reuse output. Pass compatdata parent as `STEAM_COMPAT_DATA_PATH`, `pfx` as `WINEPREFIX` |
| Liveness/stop | `running.rs` + `steam_client/process.rs` | Record per-game `wineprefix`. Ensure `STEAM_COMPAT_APP_ID` is set so the `/proc/environ` sweep finds umu's children |
