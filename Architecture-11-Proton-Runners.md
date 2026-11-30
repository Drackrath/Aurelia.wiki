# Proton / Wine Runtime Management & the Runner Abstraction

> **Audience:** anyone touching how Aurelia turns a game + a chosen Proton/Wine
> build into a running process. **Relevant to the `umu-launcher`
> integration**, which plugs into the [`Runner`
> trait](#3-the-runner-trait-the-key-abstraction) documented here (see [§7](#7-umu-integration-notes-designing-a-umurunner)).

---

## 1. Purpose & Role

Aurelia is a CLI Steam launcher. To run Windows games on Linux it needs two
things:

1. **A runtime**: a Proton (Valve or GloriousEggroll) or plain Wine build that
   can execute a Windows `.exe`. Aurelia can *discover*, *download*, *install*
   and *remove* these.
2. **A runner**: code that, given a game + a chosen runtime, produces a concrete
   command line and environment, then spawns it.

These two concerns live in distinct places:

| Concern | Module | File |
| --- | --- | --- |
| Runtime download manager + on-disk discovery | `crate::compat::proton` | `src/compat/proton.rs` |
| Proton anti-cheat runtimes (EAC, BattlEye) | `crate::compat::anticheat` | `src/compat/anticheat.rs`, `src/steam_client/anticheat.rs` |
| Steam's own compat-tool mappings (`proton mappings`, Steam Play tool edits) | `crate::compat::mapping` | `src/compat/mapping.rs` |
| Steam Linux Runtime containers (picks, location, wrapping) | `crate::launch::linux_runtime` | `src/launch/linux_runtime.rs`, `src/launch/stages/linux_runtime.rs`, `src/steam_client/linux_runtime.rs` |
| The Runner abstraction (interface) | `crate::launch::runners::runner` | `src/launch/runners/runner.rs` |
| Proton/Wine runner implementation | `crate::launch::runners::wine_tkg` | `src/launch/runners/wine_tkg/mod.rs`, `prefix.rs`, `env.rs`, `steam_mode.rs` |
| Native-engine runner implementation | `crate::launch::runners::luxtorpeda` | `src/launch/runners/luxtorpeda.rs` |
| Native Linux / macOS runner | `crate::launch::stages::resolve_components` | `src/launch/stages/resolve_components.rs:14` |
| Shared command/env/path helpers | `crate::core::{runner, components, dll_overrides, dll_symlinks, paths, steam_host}` | `src/core/runner.rs`, `src/core/components.rs`, `src/core/dll_overrides.rs`, `src/core/dll_symlinks.rs`, `src/core/paths.rs`, `src/core/steam_host.rs` |

`crate::launch::runners` re-exports the runner items (`src/launch/runners/mod.rs`), so
callers write `crate::launch::runners::{Runner, CommandSpec, LaunchContext, WineTkgRunner}`.

The two halves meet through `crate::core::runner::resolve_runner` (a runtime *name* →
on-disk path) and `crate::core::runner::build_runner_command` (an on-disk path → a base
`Command`). A runner asks `proton.rs`-managed runtimes to be resolved. `proton.rs`
never imports a runner.

---

## 2. `proton.rs`: Runtime Discovery & Download Manager

`src/compat/proton.rs` (~695 lines) is a self-contained download manager for two
runtime families.

### 2.1 Data structures

| Type | File | Meaning |
| --- | --- | --- |
| `ProtonSource` (enum) | `src/compat/proton.rs:22` | Where an installable package comes from: `Valve { app_id: u32 }` (free Steam app) or `Github { url, ext }` (GE release asset). |
| `ProtonPackage` | `src/compat/proton.rs:31` | An *installable* runtime: `name`, `label` (`Valve`/`Proton-GE`/`Wine-GE`/`Proton-CachyOS`), `size`, `source` (`#[serde(skip)]`). |
| `InstalledProton` | `src/compat/proton.rs:44` | A runtime *already on disk*: `name`, `location` (`"steam"` or `"custom"`), `path`. |
| `GithubSource` (private) | `src/compat/proton.rs:65` | A GitHub repo, its label, the asset extension to pick, and a `microarch` flag for sources with CPU-specific builds. |

### 2.2 The two runtime sources

- **Valve official Proton**: distributed as *free Steam apps* (depots),
  installed via the normal content pipeline and landing under
  `steamapps/common`, where Steam itself also finds them. A curated table maps
  name → Steam app id (`VALVE_PROTONS`, `src/compat/proton.rs:53`):

  | Name | App id |
  | --- | --- |
  | `Proton - Experimental` | 1493710 |
  | `Proton 9.0` | 2805730 |
  | `Proton 8.0` | 2348590 |
  | `Proton 7.0` | 1887720 |
  | `Proton 6.3` | 1580130 |
  | `Proton 5.13` | 1420170 |

  > The names **must match Steam's on-disk install directory** under
  > `steamapps/common` so a selected runtime resolves at launch.

- **GE community builds**: GloriousEggroll's `proton-ge-custom` (`.tar.gz`) and
  `wine-ge-custom` (`.tar.xz`), plus `CachyOS/proton-cachyos` (`.tar.xz`, one
  `x86_64` and one `x86_64_v3` build per release), published as GitHub release
  assets (`GE_SOURCES`, `src/compat/proton.rs:75`). Downloaded and extracted directly
  into Steam's `compatibilitytools.d`. `GE_RELEASES_PER_REPO = 8` recent releases are
  listed per repo.

### 2.3 Paths

- `compat_tools_dir()` (`src/compat/proton.rs:178`): Steam's `compatibilitytools.d`,
  derived from the detected Steam path (`crate::core::config::detect_steam_path`, which
  prefers the Steam root with the newest sign-in, see
  [15](Architecture-15-Utils-and-Misc#steam_compat--steam-client-helpers)),
  falling back to `~/.local/share/Steam/compatibilitytools.d`.

### 2.4 Discovery (scanning what's installed)

- `list_installed(steam_library_path)` (`src/compat/proton.rs:191`) scans **every
  Steam library**, not just the configured one. It walks
  `crate::core::runner::runner_library_roots` (the configured library first, then the
  Steam root candidates and all paths in their `libraryfolders.vdf`) and calls
  `list_installed_in(common, tools)` (`src/compat/proton.rs:219`) for each:
  1. `<library>/steamapps/common`: any dir whose name contains `proton`
     (case-insensitive) **and** that has a `proton` launcher file →
     `location: "steam"`.
  2. `compatibilitytools.d` (scanned once, with the first library): only dirs that
     look runnable (`is_custom_tool_dir`: a `proton` file, `compatibilitytool.vdf`
     or `bin/wine`) → `location: "custom"`.

  Entries reaching the same directory twice (symlinks, overlapping roots) are
  dropped by canonical path. Results are then stably sorted case-insensitively and
  de-duplicated by name, so the configured library's copy wins.

### 2.5 Listing what's installable

- `list_available()` (`src/compat/proton.rs:292`, async) returns the curated Valve set
  plus recent GE releases from GitHub. **GitHub failures are logged and that
  source is skipped** rather than failing the whole listing (offline/rate-limit
  resilience).
- `resolve_package(name)` (`src/compat/proton.rs:309`, async) resolves one package by
  name (case-insensitive via `normalize_name`): checks the Valve set first, then
  each GE repo's release tags.

### 2.6 GitHub access

- `github_client()` (`src/compat/proton.rs:350`) builds a `reqwest::Client` with a
  required `User-Agent` and an optional `GITHUB_TOKEN` (lifts the
  unauthenticated rate limit).
- `release_to_package()` (`src/compat/proton.rs:424`) picks the asset through
  `choose_asset` (`:369`): only assets ending in the source's extension (so `.sha*`
  checksum files never match), never an ARM64 build on an x86_64 host (preferred on an
  ARM64 host), and for `microarch` sources the `x86_64_v3` build when the CPU has AVX2
  (`host_cachyos_microarch`, `:162`), else the generic `x86_64` one.
- `fetch_github_releases` / `fetch_github_release_by_tag`
  (`src/compat/proton.rs:445`, `:466`): list and tag-lookup. A `404` on tag lookup
  returns `Ok(None)`.

### 2.7 Install / uninstall (GE only)

- `install_github_package(pkg, on_progress)` (`src/compat/proton.rs:500`, async):
  **GE only** (Valve packages `bail!` here: they install via Steam). Downloads
  to a temp file `.<name>.download<ext>` *alongside* the destination so
  extraction is a local move, refuses a release name that isn't one plain directory
  name (`is_safe_dir_name`), extracts into a `.<name>.extract` staging dir, then
  **always** removes the temp tarball (success or failure). `place_extracted`
  (`:547`) moves the result to `compatibilitytools.d/<release name>` (unwrapping a
  single top-level dir, replacing an older install), so the runtime is addressed by
  its release name. Returns the installed directory.
- `download_to(url, dest, on_progress)` (`src/compat/proton.rs:566`): streams chunks,
  calling `on_progress(downloaded, total)` (`total` = 0 when no
  `Content-Length`).
- `extract_tarball(archive, ext, dest_parent)` (`src/compat/proton.rs:606`): dispatches
  on `.tar.gz` (`flate2`), `.tar.xz` (`xz2`) or plain `.tar`.
- `unpack_guarded()` (`src/compat/proton.rs:624`): **zip-slip guard** that refuses any
  entry whose path contains `..`, an absolute root, or a Windows prefix. These
  archives come from the network, so this is a security boundary.
- `remove(name)` (`src/compat/proton.rs:657`): deletes a **custom (GE)** runtime from
  `compatibilitytools.d` (names that aren't one plain directory name are refused).
  Refuses to touch Steam-managed Proton (those are removed through Steam).

### 2.8 Version pinning & default selection

- The **global default** Proton lives in
  `crate::core::config::LauncherConfig::proton_version`. A fresh install sets it, so
  the default is the most recently downloaded runtime (per the module docstring,
  `src/compat/proton.rs:1`).
- **Per-game override** (pinning) is `forced_proton_version` on the game's
  config, read by `wine_tkg/mod.rs` (see [§4.1](#41-resolving-the-runtime)).
- `valve_app_id(name)` (`src/compat/proton.rs:685`) and `normalize_name`
  (`src/compat/proton.rs:677`) provide punctuation/case-insensitive matching so
  `Proton Experimental`, `proton experimental` and `Proton - Experimental` all
  resolve.

### 2.9 Anti-cheat runtimes (Linux)

Proton loads a game's Linux EasyAntiCheat / BattlEye support from two separate free
Steam apps. `src/compat/anticheat.rs` finds which one a game needs and where it is:

- `AntiCheat` (`:8`): `EasyAntiCheat` / `BattlEye`, with `runtime_app_id`
  (1826330 / 1161040), `runtime_name` (`Proton EasyAntiCheat Runtime` /
  `Proton BattlEye Runtime`), `cli_name` (`eac` / `battleye`) and `env_var`
  (`PROTON_EAC_RUNTIME` / `PROTON_BATTLEYE_RUNTIME`, the variables Proton reads).
- `detect(install_dir)` (`:67`): walks the install (at most `MAX_DEPTH` 4 levels and
  `MAX_ENTRIES` 20 000 entries, symlinks not followed) for case-insensitive markers:
  an `EasyAntiCheat` dir or `start_protected_game.exe` for EAC, a `BattlEye` dir or
  `BEClient_x64.dll` for BattlEye.
- `installed_runtimes()` (`:126`, async): app id → install path for runtimes installed
  in a Linux Steam library (`crate::library::scan_installed_app_info`, Windows-Steam
  entries skipped).
- `runtime_env(kinds, installed)` (`:109`): the `(env_var, path)` pairs for detected
  kinds that are installed.

Where it is used:

- **Auto-download.** `play_game` (`src/steam_client/launch.rs`) calls
  `SteamClient::ensure_anticheat_runtimes` (`src/steam_client/anticheat.rs`) before a
  Proton launch when `LauncherConfig::anticheat_auto_install` is on (default `true`,
  `aurelia config anticheat-auto-install on|off`). Each detected but missing runtime is
  installed as a Linux app through `install_game`, capped at 600 s
  (`INSTALL_TIMEOUT`). Offline or a failed install is only a warning, the game still
  launches.
- **Environment.** `ResolveGameFixupsStage` (`add_anticheat_env`,
  `src/launch/stages/resolve_game_fixups.rs`) runs for every launch with a Proton
  path: it warns about each missing runtime (naming
  `aurelia proton anticheat <eac|battleye>`) and appends the `PROTON_*_RUNTIME` pairs
  to `ctx.game_fixups.env`, unless the fixups already set that key. `build_env` merges
  them like any fixup env, so a per-game user value wins ([§4.4](#44-build_env-the-full-variable-set)).
- **Manual install.** `aurelia proton anticheat eac|battleye` (`cmd_proton_anticheat`,
  `src/app/commands/runtimes.rs`) installs one runtime (Linux only, `PROTON_SUPPORTED`)
  and prints its path and env var.
- Both app ids are in `IGNORED_STEAM_APP_IDS` (`src/library/mod.rs`), so they never
  show up as games.

### 2.10 Steam's compat-tool mappings (`proton mappings`)

Steam keeps its own per-game tool choice in `config/config.vdf` under
`Software/Valve/Steam/CompatToolMapping`. An entry stores a tool's *internal name* (the
key a tool declares in its `compatibilitytool.vdf`), not its folder, so replacing or
removing a custom tool can leave a mapping that names nothing. Steam then has no Proton
for that game and may flag it "Update Required" on every start. `src/compat/mapping.rs`
(84bf8c7) finds those entries. Since v0.4.0 it can also add and remove one app's entry,
for the dual-platform install fix in [04](Architecture-04-Steam-Content-Install), and since
v0.4.1 the Steam Linux Runtime pick reads the user's mappings through it (§2.11).

- `mappings_from_config(raw)` (`:69`): the `(app id, tool)` pairs, sorted. App id `0`
  is Steam's default for all other titles. Entries with an empty name are skipped.
- `compat_tool_dirs(steam_root)` (`:112`): the folders Steam scans for custom tools:
  `<root>/compatibilitytools.d`, `/usr/share/steam/compatibilitytools.d`,
  `/usr/local/share/steam/compatibilitytools.d` and every path in
  `STEAM_EXTRA_COMPAT_TOOLS_PATHS`.
- `installed_tools(steam_root)` (`:125`): `(name, folder)` for every tool name declared
  by a `compatibilitytool.vdf` in those folders (`declared_tool_names`, `:58`).
- `is_valve_tool(name)` (`:43`): names starting with `proton_` and the Steam Linux
  Runtime names (`VALVE_RUNTIMES`, `:26`) need no files on disk and always count as
  known.
- `classify` (`:97`) / `steam_tool_mappings(steam_root)` (`:157`): one `ToolMapping
  { app_id, tool, known }` (`:16`) per entry. `known` is false for a dangling mapping.
- `suggest_tool(tools)` (`:167`): the installed tool with the highest version numbers
  in its name, skipping names or folders that contain `latest` (those are replaced on
  update and would dangle again). Falls back to `proton_experimental`.
- Edits (v0.4.0, Steam must be stopped): `add_app_mapping` / `remove_app_mapping`
  (`:263`, `:356`) splice one entry into or out of the `CompatToolMapping` block of the
  `config.vdf` text, found with the span-keeping lexer `crate::core::vdf_text`, and keep
  every other byte; `ensure_app_mapping` / `remove_app_mapping_file` (`:331`, `:400`) apply
  them to `<steam root>/config/config.vdf` after copying it to `config.vdf.aurelia-backup`,
  through `write_atomic`. `runs_windows_builds` (`:448`) says whether a tool runs Windows
  builds (the `from_oslist` of its `compatibilitytool.vdf`, `declared_tool_platforms`, else a
  `proton` name that is not a Steam Linux Runtime).

`aurelia proton mappings` (`ProtonCommand::Mappings` in `src/app/cli/compat.rs`,
`cmd_proton_mappings` in `src/app/commands/runtimes.rs`) prints one row per mapping
(target, tool, `ok` / `missing`) for the Steam root from `detect_steam_path()`, or with
`--json` an object with `mappings`, `dangling` (a count) and `suggestion`. Without a
Steam installation it fails with "no Steam installation found". The full text listing
of `aurelia proton list` ends with a warning on stderr when any mapping is dangling
(`warn_dangling_mappings`).

### 2.11 Steam Linux Runtime containers (v0.4.1)

Steam runs native games and Proton inside a Steam Linux Runtime container
(pressure-vessel). Since v0.4.1 Aurelia does too, on Linux, with `LauncherConfig.linux_runtime`
on (the default). The model is in `src/launch/linux_runtime.rs`:

- `Runtime` (`:15`): `Scout` (1.0, app 1070560, `SteamLinuxRuntime`), `Soldier` (2.0,
  1391110, `SteamLinuxRuntime_soldier`), `Sniper` (3.0, 1628350,
  `SteamLinuxRuntime_sniper`), `Steamrt4` (4.0, 4183110, `SteamLinuxRuntime_4`). Scout runs
  on top of soldier (`requires`), so it needs both installed.
- `pick_from_tool` (`:131`) maps a Steam tool name or alias (`native`, `scout`, `soldier`,
  `sniper`, `steamrt4`, `SteamLinuxRuntime_*`, …) to a container, and the legacy runtime
  names to `Pick::Host`.
- `RuntimeChoice` (`:148`) is the per-game setting (`GameConfig.linux_runtime`, set with
  `config game --linux-runtime`): `Auto`, `None` or a fixed runtime.
- **Native games**: `native_pick` (`:285`) takes the fixed choice, else Steam's own pick
  (`steam_native_pick`, `:189`): the user's `CompatToolMapping` (`config/config.vdf`, read
  with `compat::mapping::mappings_from_config`), then the SteamPlay manifest app 891390's
  `extended/app_mappings`, then the game's own appinfo `config/app_mappings` (both from
  `appcache/appinfo.vdf`, `steam_mappings_from_appinfo`, `:234`; Linux entries only), else
  scout. Off Linux, or with `linux_runtime` off and no fixed choice, the game runs on the host.
- **Proton**: `proton_runtime` (`:297`) reads `require_tool_appid` from the build's
  `toolmanifest.vdf` (sniper for current Proton, soldier for older builds). Only a game
  choice of `none` (or `linux_runtime` off) turns it off; Proton picks its own runtime.
- `locate` / `locate_all` (`:305`, `:338`) find a runtime in any library (its appmanifest's
  `installdir`, else the default folder, usable when the entry file exists) and the runtimes
  it chains to, giving a `Located` (`_v2-entry-point`, scout's
  `scout-on-soldier-entry-point-v2`, the tool dirs).
- `wrap` (`:370`) rewrites a `CommandSpec` like Steam: `<_v2-entry-point>
  --verb=waitforexitandrun -- [<scout entry> --] <program> <args…>`, and adds
  `STEAM_COMPAT_APP_ID`, `STEAM_COMPAT_TOOL_PATHS`, `STEAM_COMPAT_LIBRARY_PATHS`,
  `STEAM_COMPAT_INSTALL_PATH` and `STEAM_COMPAT_CLIENT_INSTALL_PATH` unless already set.

Three places use it:

1. **Before the launch**, `play_game` asks `needed_runtime` (`src/steam_client/linux_runtime.rs:22`)
   which runtime the launch will need and `ensure_linux_runtime` (`:65`) installs what is
   missing through `install_tool_app` (15-minute cap, `RuntimeEvent`s for the caller), when
   `linux_runtime_auto_install` is on. umu (`own_container`), a native Windows launch and the
   in-Wine Steam runtime need none; a luxtorpeda launch (`RuntimeNeed.luxtorpeda`) first
   fetches the plugin, then needs what its `toolmanifest.vdf` requires. See
   [05](Architecture-05-Steam-Library-Launch).
2. **`ResolveLinuxRuntimeStage`** (`src/launch/stages/linux_runtime.rs`) picks a native
   game's runtime and finds it; a missing explicitly chosen runtime fails the launch, a
   missing automatic one only warns.
3. **`ApplyLinuxRuntimeStage`** wraps the finished command: the native game's runtime, or for
   a `proton` program the one its `toolmanifest.vdf` requires (Proton's dir added to
   `STEAM_COMPAT_TOOL_PATHS`, `run` turned into `waitforexitandrun`). A luxtorpeda launch
   is wrapped the same way from its own `toolmanifest.vdf`. It skips umu launches and the
   in-Wine Steam runtime, which needs the master prefix. See
   [09](Architecture-09-Launch-Pipeline) §3.4a and §3.10a.

`play` and `config game` report the runtime in use (`runtime_reporter` in
`src/app/commands/launch.rs`, `config game` output). `aurelia install <runtime app id>`
installs one by hand.

---

## 3. The `Runner` Trait: THE KEY ABSTRACTION

File: `src/launch/runners/runner.rs`. This is the interface every runner
implements. The trait is `async_trait` and `Send + Sync`.

### 3.1 `LaunchContext` (`src/launch/runners/runner.rs:8`)

The read-only input every runner receives. Fields:

| Field | Type | Purpose |
| --- | --- | --- |
| `app` | `LibraryGame` | The game (`app_id`, `install_path`, etc.). |
| `launch_info` | `LaunchInfo` | The chosen launch option: `executable`, `arguments`, `workingdir`, `target` (`WindowsProton` / `NativeLinux` / `NativeMacos`). |
| `launcher_config` | `LauncherConfig` | Global config: `steam_library_path`, `proton_version`, `steam_prefix_mode`, `use_shared_compat_data`, `game_configs` (forced Proton, runner pin, custom `prefix_dir`), … |
| `user_config` | `Option<UserAppConfig>` | Per-game overrides (graphics layers, env vars, launch options, Steam runtime policy, forced proton). |
| `proton_path` | `Option<String>` | The selected runtime **name or path** (passed to `resolve_runner`). |
| `steam_enabled` | `bool` | Run with **real** Steam integration vs the standalone trap. |
| `use_umu` / `umu_run` | `bool` / `Option<PathBuf>` | Set by `ResolveComponentsStage` when the umu-launcher plugin wraps the launch: `WineTkgRunner` then spawns `umu_run` instead of `proton run`. |
| `umu_env` | `Vec<(String, String)>` | `play --umu-env` variables, applied over Aurelia's own umu variables (v0.4.1). |
| `linux_runtime` | `Option<Located>` | The native game's Steam Linux Runtime container, if any (v0.4.1). |
| `target_architecture` | `ExecutableArchitecture` | x86 / x86_64. |
| `dll_resolutions` | `Vec<DllResolution>` | Pre-resolved DLL provider choices (DXVK/VKD3D/NVAPI). |
| `game_fixups` | `GameFixups` | Per-game env / DLL-override fixups (registry entries plus anti-cheat runtime paths, [§2.9](#29-anti-cheat-runtimes-linux)). User settings win over them. |
| `verification_ptr` | `*mut LaunchVerification` | **HACK** raw pointer the runner writes diagnostics into. `LaunchContext` carries hand-written `unsafe impl Send/Sync` (`runner.rs:35`) because of this. `with_verification(f)` (`:40`) does the null check before deref. |

Two shared helpers sit next to it: `LaunchContext::install_dir()` (`:48`) returns the
install dir (a `GameData` error when the game has none); since v0.4.0 the runners take the
executable, arguments and working dir from `launch_info.command(install_dir)`
(`LaunchInfo::command`, `src/steam_client/types.rs:58`: every path install-relative, working
dir = VDF `workingdir`, else the install dir), replacing the former `game_paths`. And
`insert_fake_steam_trap(env)` (`:64`) points `STEAM_COMPAT_CLIENT_INSTALL_PATH` at the fake
steam trap.

### 3.2 `CommandSpec` (`src/launch/runners/runner.rs:86`)

What a runner produces: `program: PathBuf`, `args: Vec<String>`,
`cwd: Option<PathBuf>`, `env: HashMap<String, String>`. `Default`-derived.

### 3.3 Trait methods (`src/launch/runners/runner.rs:94`)

| Method | Signature (abridged) | Contract |
| --- | --- | --- |
| `name` | `fn name(&self) -> &str` | Human label for logs/diagnostics (e.g. `"Wine-TKG"`, `"Luxtorpeda"`). |
| `prepare_prefix` | `async fn prepare_prefix(&self, ctx) -> Result<(), LaunchError>` | Side-effecting setup **before** building the command: create the Wine prefix and `compatdata`, write `steam_appid.txt`, optionally bring up a background Steam, etc. May be a no-op (`NativeRunner` returns `Ok(())`). |
| `build_env` | `async fn build_env(&self, ctx) -> Result<HashMap<String,String>, LaunchError>` | Produce the full environment (Steam compat vars, `WINE*` vars, display/session passthrough). |
| `build_command` | `async fn build_command(&self, ctx) -> Result<CommandSpec, LaunchError>` | Produce the full `CommandSpec` (program + args + cwd + env). Conventionally calls `build_env` to fill `env`. |
| `launch` | `fn launch(&self, spec) -> Result<Child, LaunchError>` | Spawn the process from a `CommandSpec` (sync). |

Errors are `crate::launch::error::LaunchError` with a `LaunchErrorKind`
(`src/launch/error.rs:9`): `Validation`, `Environment`, `Permission`, `Runner`,
`GameData`, `Process`, `Dependency`, `Unknown`.

### 3.4 How a runner is selected & driven

`ResolveComponentsStage` (`src/launch/stages/resolve_components.rs:381`) picks the
runner and stores it as `ctx.runner: Option<Box<dyn Runner>>`
(`src/launch/context.rs:117`):

- Linux + game pinned/forced to Luxtorpeda → `LuxtorpedaRunner`.
- Linux + umu wanted (`wants_umu`): resolves `umu-run` through
  `crate::compat::umu::ensure_installed` and sets `ctx.use_umu` / `ctx.umu_run`. The
  runner is still chosen by the next rule. `--umu` on another OS is a `Validation`
  error.
- Otherwise by `launch_info.target`: `NativeLinux` and `NativeMacos` → `NativeRunner`,
  `WindowsProton` → `WineTkgRunner`.

The pipeline then calls `prepare_prefix` → `build_command` → `launch` in order.

---

## 4. `wine_tkg/` (DETAILED): the Proton/Wine Runner

Directory: `src/launch/runners/wine_tkg/` (~1640 lines in four files):

| File | Holds |
| --- | --- |
| `mod.rs` | `struct WineTkgRunner;` (`:14`) and its `Runner` impl (`:104`), `SteamLayout` (`:45`), `build_command`, `launch`, `effective_game_prefix`, `game_compat_data_path`, `forced_proton`, `resolve_proton_required`, `reclassify_after_grace` |
| `prefix.rs` | `prepare_prefix` and the in-Wine Steam runtime (`prepare_steam_runtime`, `deploy_per_game_steam`, `start_background_steam`, `wait_for_steam_ready`, `resolve_background_steam_command`) |
| `env.rs` | `build_env` and one helper per variable block |
| `steam_mode.rs` | `SteamMode`, `resolve_steam_mode`, `resolve_steam_mode_for` |

`name()` returns `"Wine-TKG"`. The trait methods `prepare_prefix` and `build_env` only
forward to `prefix::prepare_prefix` and `env::build_env`.

Each phase starts from `SteamLayout::derive(ctx)` (`mod.rs:56`), which bundles the
configured library root, the Steam-integration mode (`resolve_steam_mode`,
`steam_mode.rs:37`, returning a `SteamMode`, `steam_mode.rs:7`), the prefix mode, the
compatdata path and the effective game prefix. For a game with a custom prefix
(`aurelia config game <id> --prefix <DIR>`, see [§4.3](#43-prepare_prefix-prefix--the-steam-bridge))
the compatdata path is `DIR` and the prefix mode is forced to `PerGame`, so Steam shares
the custom prefix. `SteamMode` is one of:

- `HostBridge`: bridge to the host Steam client through Proton's `lsteamclient`.
- `InWineRuntime`: the Windows Steam installed inside Wine (`aurelia steam-runtime
  install`), started in the background by `prepare_prefix`.
- `Standalone`: no Steam client, the fake steam trap.

`resolve_steam_mode_for` (`steam_mode.rs:46`) picks it from the per-game
`SteamRuntimePolicy` (`Auto` falls back to the global one), `steam_enabled`, whether a
host Steam client is installed (`host_steam_client_path`) and whether the in-Wine
runtime is. Under `Auto` without `--steam`, a host Steam that is installed **and
running** is bridged opportunistically.

The per-game policy is the only per-game switch. A `user_apps.json` written by v0.2
that still has `use_steam_runtime` keys is converted once when it is loaded
(`convert_use_steam_runtime` / `fold_use_steam_runtime`, `src/core/config.rs:1075`,
`:1092`, 7293793): the key is removed, `use_steam_runtime: true` on a missing or `Auto`
policy becomes `steam_runtime_policy: "Enabled"`, and the file is written back.

### 4.1 Resolving the runtime

Three private helpers establish which runtime to use:

- `forced_proton(ctx)` (`mod.rs:292`): per-game `forced_proton_version` from
  `game_configs`.
- `resolve_proton_required(ctx)` (`mod.rs:303`): forced version, else
  `ctx.proton_path`, else **error** (`Environment`: "proton path is required").
- The resolved name is fed to `crate::core::runner::resolve_runner(name, library_root)`
  (`src/core/runner.rs:62`). An absolute or existing path is used as is. Otherwise
  it searches the configured library's `steamapps/common` and
  `compatibilitytools.d`, then `steamapps/common` of every other Steam library
  (`runner_library_roots`, `:85`: the Steam root candidates plus every path in their
  `libraryfolders.vdf`, de-duplicated by canonical path), then each Steam root's
  `compatibilitytools.d` and `compat_tools_dir()`, and Lutris' wine runners, with
  exact-then-fuzzy name matching. Earlier dirs win ties, so the configured library's
  copy is preferred.

### 4.2 `build_command`: `proton run` vs Wine

`WineTkgRunner::build_command` (`mod.rs:119`):

1. `resolve_proton_required` → name → `resolve_runner` → on-disk path.
2. `classify_runner` only logs the route (Proton, bare Wine, unknown). With
   `ctx.use_umu` the program is `ctx.umu_run` and no base args are added. Otherwise
   `crate::core::runner::build_runner_command(path)` (`src/core/runner.rs:7`) builds the
   **base** command and decides the invocation form:
   - If the path is a dir, it looks for `proton`, then `bin/wine`, then
     `bin/wine64`.
   - If the resolved binary is named `proton` → `Command::new(proton)` **with an
     appended `run` arg** (`proton run <exe>`).
   - If named `wine`/`wine64` → `Command::new(wine)` (no wrapper).
3. `program`/`args` are copied out of the base command into the `CommandSpec`.
4. `ctx.launch_info.command(ctx.install_dir()?)` (`src/launch/runners/runner.rs:48`, `LaunchInfo::command`)
   yields the executable, arguments and working dir. The executable is pushed as the next
   arg, and `cwd` = the working dir (`workingdir`, else install_dir).
5. The entry's arguments (split on whitespace) are appended. The user's
   `launch_options` are not added here: the `UserLaunchOptions` stage applies them to
   the finished spec ([09 §3.11](Architecture-09-Launch-Pipeline)).
6. `spec.env = self.build_env(ctx).await?`. With umu, `GAMEID` (`umu-<appid>` since
   v0.4.1) and `PROTONPATH` (`derive_runner_root` of the resolved runtime) are added, then
   the `play --umu-env` variables over them.

### 4.3 `prepare_prefix`: prefix + the Steam bridge

`prepare_prefix` (`prefix.rs:13`):

1. Computes the **effective game prefix** via `effective_game_prefix(ctx)`
   (`mod.rs:262`), which passes the per-game config and the game's `install_path` to
   `crate::core::paths::wineprefix_for_game` (`src/core/paths.rs:59`). That returns
   either a **per-game** `<game library>/steamapps/compatdata/<appid>/pfx` or the
   shared master prefix, depending on `SteamPrefixMode` / `use_shared_compat_data`.
   A **custom prefix** comes first: when the game's `GameConfig` has a `prefix_dir`
   (`aurelia config game <id> --prefix <DIR>`, `LauncherConfig::prefix_dir`,
   `src/core/config.rs:272`), the prefix is `DIR/pfx` whatever the mode, and `DIR` is
   used in place of the compatdata dir (`game_compat_data_dir`, `src/core/paths.rs:99`).
   Details in [09 §3.6.1](Architecture-09-Launch-Pipeline).
   The game library comes from `game_library_root` (`src/core/paths.rs:170`): the
   library the install path sits in when its `steamapps` holds the game's
   appmanifest, else the first library (configured one first, then Steam roots and
   their `libraryfolders.vdf` entries) that has the appmanifest, else the configured
   library. Since v0.4.0 the prefix itself goes through `game_prefix_library`
   (`src/core/paths.rs:144`): when that library can't hold symlinks (exFAT, FAT) and the
   configured one can, compatdata lives in the configured library.
2. Creates the prefix dir **and** the compatdata dir (`SteamLayout`'s
   `compat_data_path`). The latter is required because Proton's `setup_prefix` opens
   `$STEAM_COMPAT_DATA_PATH/pfx.lock` with `O_CREAT` and aborts with ENOENT if the
   directory doesn't exist (`prefix.rs:31`).
3. **The in-Wine Steam runtime** (only in `SteamMode::InWineRuntime`,
   `prepare_steam_runtime`, `prefix.rs:67`): runs a
   headless Windows Steam *inside the prefix* so Steamworks and Steam DRM work
   without a host client.
   - In `Shared` mode it reuses the master Steam dir + master wineprefix. In
     `PerGame` mode it deploys (symlink, copy fallback) `steam.exe`,
     `steamclient*.dll`, `tier0_s*.dll`, `vstdlib_s*.dll` and the `bin`/`public`
     dirs into `<prefix>/drive_c/Program Files (x86)/Steam` (`deploy_per_game_steam`,
     `prefix.rs:153`).
   - Writes a headless `steam.cfg` (`SteamClient::write_headless_steam_cfg`),
     builds `steam_args` (`-silent -tcp -noverifyfiles -noreactlogin
     -cef-disable-gpu -cef-disable-sandbox` plus optional
     `-nofriendsui`/`-nochatui`/`-no-browser`/`-disable-overlay`/`-noopenvr`/`-bigpicture`).
   - If Steam isn't already running in the prefix, spawns it under a **bare
     wine**, never the game's `proton run` wrapper: `resolve_background_steam_command`
     (`prefix.rs:471`) uses the configured `steam_runtime_runner`, else the game runner if it
     is wine-tkg / plain Wine, else a Proton tree's bundled `files/bin/wine64`, and
     errors otherwise. `ensure_steam_runtime_prefix_libs` first copies the runner's
     DXVK/VKD3D PE libs into the prefix for Steam's CEF UI. The process gets
     `WINEPREFIX`, a big `WINEDLLOVERRIDES` set (`n,b` for steam/tier0/vstdlib,
     `lsteamclient` disabled, overlay native), `STEAM_DISABLE_BROWSER`,
     `STEAM_NO_BROWSER`, `STEAMCMD=1` and null stdio, then Aurelia **polls up to 8s**
     for readiness signals (`steam.pid`, `.steampath`, `config.vdf`, ≥2 log files)
     and re-checks the process after a 2 s grace window (`reclassify_after_grace`).
     A crash is a fatal `Process` error, a timeout only a warning. Progress and
     readiness messages go through `tracing` (`info`/`warn`/`error`, per-second
     waits at `debug`), not stdout.
4. Writes `steam_appid.txt` (the app id) into the game working dir only if none
   exists, so a game's shipped file is kept (`prefix.rs:61`, via
   `crate::core::fsutil::ensure_steam_appid_logged`, `src/core/fsutil.rs:108`). The
   file is created with `create_new`, a failed write removes the partial file, and
   any error is logged as a warning instead of failing the launch.

### 4.4 `build_env`: the full variable set

`build_env` (`env.rs:24`) calls one helper per block: `insert_game_identity`,
`resolve_graphics`, `wine_dll_overrides`, `insert_wine_dll_paths`, `expose_steam_client`,
`insert_display_env`, `insert_gpu_preference`, `apply_env_overrides`, `insert_mangohud`.

#### Steam compatibility identity

| Variable | Value |
| --- | --- |
| `SteamAppId` / `SteamGameId` | app id |
| `STEAM_COMPAT_APP_ID` | app id |
| `WINEPREFIX` | effective game prefix |
| `STEAM_COMPAT_DATA_PATH` | `<game library>/steamapps/compatdata/<appid>` (`SteamLayout::derive` → `game_library_root` → `game_compat_data_path`, `mod.rs:272`), or, in `InWineRuntime` + `Shared` mode, the master prefix's parent when the master prefix is a Proton-style `<dir>/pfx`. With a custom prefix it is the game's `prefix_dir` |
| `SteamUser` | session steam id (if logged in) |
| `SteamAppUser` | session account name (if logged in) |

#### `STEAM_COMPAT_CLIENT_INSTALL_PATH`: the **fake steam trap** vs real client

`expose_steam_client` (`env.rs:405`), one branch per `SteamMode`:

- `HostBridge` → expose the **host's real Steam** dir
  (`crate::core::steam_host::host_steam_client_path`, `src/core/steam_host.rs:38`, called at
  `env.rs:440`) so Proton's `lsteamclient` bridges to the running client (Steamworks
  online, Family Sharing). The root is `detect_steam_path()` (the Steam root with
  the newest sign-in), and on non-Windows hosts it only counts if a real Steam client
  is installed (`steam_client_installed`: `ubuntu12_32/steam`, `steam.sh` or
  `steam.exe` under the root, `steam` on `PATH`, or the Flatpak app dir), not just a
  leftover data dir. If it vanished mid-launch, falls back to the trap.
- `InWineRuntime` → the in-prefix Steam dir (the master Steam dir in `Shared` mode,
  `<prefix>/drive_c/Program Files (x86)/Steam` in `PerGame` mode), else the trap.
- `Standalone` → the **fake steam trap** (`insert_fake_steam_trap`, `runner.rs:64`,
  over `crate::core::steam_host::setup_fake_steam_trap`, `src/core/steam_host.rs:7`): a
  `<config>/fake_env` dir containing dummy `steam`/`steam.sh` scripts
  (`#!/bin/sh\nexit 0`). This satisfies Proton's "is Steam installed" check so a
  game runs **without any Steam client**. If `--steam` was asked for, a warning
  says DRM-protected games will not run.

Each branch records its source (`real_host`/`real`/`fake_trap`) into
`verification_ptr`.

#### Graphics / DLL overrides

- Reads `GraphicsBackendPolicy` (Auto/WineD3D/DXVK) and `D3D12ProviderPolicy`
  (Auto/Vkd3dProton/Vkd3dWine). **Auto is deliberately conservative**: it does
  *not* auto-enable DXVK/VKD3D even if present on disk (`resolve_graphics`,
  `env.rs:153-173`).
- `crate::core::dll_overrides::build_dll_overrides(...)` (`src/core/dll_overrides.rs:125`,
  called at `env.rs:216`) builds `WINEDLLOVERRIDES`. Unless the mode is `HostBridge` it neutralises
  Steam client DLLs (`steamclient=n`, `lsteamclient=`, …). In `HostBridge` mode those
  are left to Proton's defaults so `lsteamclient` can bridge.
- `ctx.dll_resolutions` are folded in: native overrides for game-local,
  non-symlinked custom / runner-provided NVAPI DLLs. An existing entry for that DLL
  is replaced by name (`merge_dll_overrides`) unless it is already native.
- Game-fixup `dll_overrides` are added only for DLLs not yet in the string
  (`dll_override_names` / `normalize_dll_name`), again via `merge_dll_overrides`.
- A fixup `WINEDLLOVERRIDES` *env* value only fills gaps (`fill_dll_overrides`),
  and a per-game user `WINEDLLOVERRIDES` wins per DLL (`merge_dll_overrides`)
  instead of replacing the whole computed string. A `WINEDLLOVERRIDES=...` in the
  per-game launch options gets the same per-DLL merge, outside the runner, in the
  `UserLaunchOptions` stage (ea9b2fc). The merge helpers are described
  in [15](Architecture-15-Utils-and-Misc#dll-override-helpers).
- `WINEDLLPATH` is assembled from resolved DLL parents (with x86_64/i386 sibling
  dirs) **plus** the runner's `lib/wine`, `lib64/wine`, `files/...`, `dist/...`
  wine dirs (so Wine finds the `.dll.so` PE loader stubs). `WINEPATH` =
  `C:\Program Files (x86)\Steam` + those DLL dirs.

#### Display, GPU, user env, HUD, logging

- Passthrough: `DISPLAY`, `WAYLAND_DISPLAY`, `XDG_RUNTIME_DIR`, **`XAUTHORITY`**
  (without it Wine's winex11 driver can fail to create a window).
- GPU preference → NVIDIA PRIME offload vars
  (`__NV_PRIME_RENDER_OFFLOAD`, `__VK_LAYER_NV_optimus`,
  `__GLX_VENDOR_LIBRARY_NAME`) or `DRI_PRIME` for AMD/Intel.
- Fixup env (`ctx.game_fixups.env`, including the anti-cheat
  `PROTON_EAC_RUNTIME`/`PROTON_BATTLEYE_RUNTIME` paths) is applied first and skipped
  for keys the user set. Then user `env_variables` are applied (and win;
  `WINEDLLOVERRIDES` is merged per DLL, see above), plus `DXVK_HUD`/`VKD3D_DEBUG`
  debug toggles.
- MangoHud: if requested, `LD_PRELOAD`s `libMangoHud.so` and sets
  `MANGOHUD=1`, `MANGOHUD_DLSYM=1`. A missing library is a `tracing::warn!`.
- `WINEDEBUG=err+all,warn+module,warn+loaddll` and
  `WINE_LOG_OUTPUT=<config>/logs/wine_<appid>.log`.

### 4.5 `launch`

`WineTkgRunner::launch` (`mod.rs:220`).

Builds a `std::process::Command`, applies args/cwd/env, redirects `stderr` to
the `WINE_LOG_OUTPUT` file (else `relay::child_stdio()`), sets `stdout` to
`relay::child_stdio()`, spawns and wraps the child with `relay::attach` (see
[14](Architecture-14-Infra-Logging#daemon-logging-and-the-output-relay-relayrs)).

---

## 5. `luxtorpeda.rs`: the Native-Engine Runner (second example)

File: `src/launch/runners/luxtorpeda.rs`. `struct LuxtorpedaRunner;`
implementing `Runner`. `name()` = `"Luxtorpeda"`. Deliberately **thin**:
luxtorpeda (a separate GPL-2.0 process, never linked in) owns the native-engine
download, its own prefix/compat data, and its own engine-picker UI.

| Method | Behaviour |
| --- | --- |
| `prepare_prefix` (`:26`) | `crate::compat::luxtorpeda::ensure_installed(custom_path)` (download on first use), then create `steamapps/compatdata/<appid>` in the game's own library (`compat_data_path`, `:146` → `crate::core::paths::game_compat_data_dir`). |
| `build_env` (`:50`) | `SteamAppId`/`SteamGameId`/`STEAM_COMPAT_APP_ID`, `STEAM_COMPAT_DATA_PATH`, and **reuses the same fake steam trap** (`insert_fake_steam_trap`) for `STEAM_COMPAT_CLIENT_INSTALL_PATH`. Passes `DISPLAY`/`WAYLAND_DISPLAY`/`XDG_RUNTIME_DIR`. User env wins. |
| `build_command` (`:83`) | `ensure_installed` → entry binary, invoked Steam-compat-tool style: `luxtorpeda run <game.exe> [args]` (user launch options are applied later by the `UserLaunchOptions` stage). `cwd` = game working dir. |
| `launch` (`:110`) | Plain spawn, stdout/stderr through `relay::child_stdio()`, child wrapped with `relay::attach`. |

Since v0.4.1 (#136) luxtorpeda runs in the Steam Linux Runtime its `toolmanifest.vdf`
requires (sniper for the Codeberg releases), like Steam: `ApplyLinuxRuntimeStage` finds the
tool root above the entry point (`tool_root`), wraps the command and adds the root to
`STEAM_COMPAT_TOOL_PATHS`; `needed_runtime` installs the plugin and the runtime first. The
native-game pick (`ResolveLinuxRuntimeStage`) still skips it, and a build that names no
runtime runs on the host (see [§2.11](#211-steam-linux-runtime-containers-v041)).

Key contrast with `WineTkgRunner`: **no `WINEPREFIX`, no `WINE*` vars, no DLL
override logic, no Steam bridge**: luxtorpeda handles all of that internally.
This shows the trait accommodates very different runners as long as they return a
valid `CommandSpec`.

---

## 6. Cross-Module Interactions

| From | Calls | Purpose |
| --- | --- | --- |
| `wine_tkg/mod.rs:126` (also `env.rs:65`, `:367`, `prefix.rs:502`) | `crate::core::runner::resolve_runner` (`src/core/runner.rs:62`) | runtime name → on-disk path. Searches the same dirs `proton.rs` installs into, across all Steam libraries. |
| `proton.rs:193` (`list_installed`) / `src/core/runner.rs:117` (`resolve_runner_opt_in`) | `crate::core::runner::runner_library_roots` (`src/core/runner.rs:85`) | every Steam library to scan for runtimes, configured one first. |
| `wine_tkg/mod.rs:177` (game), `prefix.rs:509` (background Steam) | `crate::core::runner::build_runner_command` (`src/core/runner.rs:7`) | path → base `Command` (`proton run` vs wine). |
| `wine_tkg/mod.rs:263` (`effective_game_prefix`) | `crate::core::paths::wineprefix_for_game` (`src/core/paths.rs:59`) | resolve custom vs per-game vs shared prefix. |
| `wine_tkg/mod.rs:76` (`SteamLayout::derive`) / `luxtorpeda.rs:147` | `crate::core::paths::game_prefix_library` / `game_compat_data_dir` (`src/core/paths.rs:144`, `:99`) | compatdata in the game's own library, or the configured one when the game's library can't hold symlinks (v0.4.0). `game_compat_data_dir` warns when an older prefix still sits in the configured library. |
| `wine_tkg/mod.rs:59` (`SteamLayout::derive`), `src/core/paths.rs:66`, `:104` | `LauncherConfig::prefix_dir` (`src/core/config.rs:272`) | per-game custom prefix dir in place of compatdata. |
| `wine_tkg/env.rs` (`wine_dll_overrides`, `apply_env_overrides`) | `merge_dll_overrides`, `fill_dll_overrides`, `dll_override_mode`, `dll_override_names` (`src/core/dll_overrides.rs:55`, `:92`, `:31`, `:46`) | name-aware `WINEDLLOVERRIDES` edits. |
| `wine_tkg/env.rs` / `luxtorpeda.rs` | `crate::launch::runners::insert_fake_steam_trap` (`runner.rs:64`) → `crate::core::steam_host::setup_fake_steam_trap` (`src/core/steam_host.rs:7`) | standalone `STEAM_COMPAT_CLIENT_INSTALL_PATH`. |
| `wine_tkg/env.rs:440`, `steam_mode.rs:67` | `crate::core::steam_host::host_steam_client_path` (`src/core/steam_host.rs:38`) | real client path for `HostBridge`, and the "host Steam installed" test in `resolve_steam_mode_for`. |
| `wine_tkg/env.rs:216` | `crate::core::dll_overrides::build_dll_overrides` (`src/core/dll_overrides.rs:125`) | `WINEDLLOVERRIDES`. |
| `wine_tkg/env.rs:66`, `:368` | `crate::core::components::detect_runner_components` / `crate::core::runner::derive_runner_root` (`src/core/components.rs:40`, `src/core/runner.rs:497`) | find bundled DXVK/VKD3D/NVAPI inside the runtime. |
| `src/core/runner.rs:131` | `crate::compat::proton::compat_tools_dir` (`src/compat/proton.rs:178`) | `resolve_runner` searches `compatibilitytools.d`. |
| `resolve_game_fixups.rs:58` | `crate::compat::anticheat::{detect, installed_runtimes, runtime_env}` | anti-cheat runtime env for Proton launches. |
| `resolve_components.rs:437` | `WineTkgRunner` / `LuxtorpedaRunner` / `NativeRunner` | runner selection → `ctx.runner: Box<dyn Runner>`. |
| `src/app/commands/runtimes.rs` (`cmd_proton_mappings`, `warn_dangling_mappings`) | `crate::compat::mapping::{steam_tool_mappings, installed_tools, suggest_tool}` | dangling Steam compat-tool mappings ([§2.10](#210-steams-compat-tool-mappings-proton-mappings)). |
| `src/steam_client/process.rs:224` (`SteamClient::stop_game`) | `crate::compat::proc_admin::kill_process_tree` (`src/compat/proc_admin.rs:70`) | `aurelia stop`: end the recorded runner process and its children. |

`kill_process_tree(pid, force)` lives in the library next to the other process helpers
(3015465). On Unix it collects the pid and its live descendants from the `PPid:` lines in
`/proc/<pid>/status` (`process_tree_pids`, `:162`), then sends `SIGKILL` with `force`, or
`SIGTERM`, a 500 ms wait and `SIGKILL` without it. On Windows it runs
`taskkill /PID <pid> /T` (plus `/F` with `force`). `stop_game` only calls it when the
`RunningGame` record still owns its pid, after the per-game prefix sweep and the
`STEAM_COMPAT_APP_ID` environment sweep (see [15](Architecture-15-Utils-and-Misc)).

Tests live in `src/launch/runners/wine_tkg/tests/build_env.rs` (a `mock_context()`
builder, the conservative-graphics-policy and `build_env` smoke tests, fixup/user
`WINEDLLOVERRIDES` merging and compatdata-follows-the-game's-library tests),
`src/launch/runners/wine_tkg/tests/compat_path.rs` (`game_compat_data_path` per Steam
mode), `src/compat/proton/tests/releases.rs` (asset selection, extraction, launcher-file
check), `src/compat/anticheat/tests/detect.rs`, `src/compat/mapping/tests/tools.rs`,
`src/core/runner/tests/resolve.rs`, `src/core/paths/tests/game_library.rs`,
`src/core/paths/tests/custom_prefix.rs`, `src/core/dll_overrides/tests/parse.rs` and
`src/core/steam_host/tests/client_install.rs`. `tests/config_game_prefix.rs` covers the
`config game --prefix` / `--no-prefix` CLI.

---

## 7. umu Integration Notes: designing a `UmuRunner`

[`umu-launcher`](https://github.com/Open-Wine-Components/umu-launcher) is a
unified launcher that runs `umu-run`, which wraps the Steam Linux Runtime (Pressure
Vessel) + Proton. Adding it means **a new `Runner` implementation**,
`UmuRunner` in its own `umu.rs` next to the other runners, registered alongside them.

> [!NOTE]
> This section is the original design. The shipped code took a lighter route: there is
> no `umu.rs` runner file under `src/launch/runners/`. `ResolveComponentsStage` resolves `umu-run` through the
> umu plugin (`crate::compat::umu::ensure_installed`) and sets `ctx.use_umu` /
> `ctx.umu_run`, and `WineTkgRunner::build_command` then spawns `umu-run <exe>` instead
> of `proton run <exe>`, adding `GAMEID` and `PROTONPATH` to the normal `build_env`
> output ([§4.2](#42-build_command-proton-run-vs-wine)). `prepare_prefix` and
> `launch` are shared with the direct Proton path.

### 7.1 What `umu-run` expects

`umu-run` is invoked as `umu-run <exe> [args]` and is driven almost entirely by
environment variables:

| Env var | Meaning | Where Aurelia already has it |
| --- | --- | --- |
| `GAMEID` | umu game id (e.g. `umu-<appid>`, or `0` for non-DB games) | derive from `ctx.app.app_id`. |
| `PROTONPATH` | path to the Proton build (or `GE-Proton` keyword for auto-fetch) | `resolve_runner(resolve_proton_required(ctx), library_root)` then `derive_runner_root`. |
| `WINEPREFIX` | the prefix | `effective_game_prefix(ctx)` (port the helper or move it to `core::paths`). |
| `STORE` | provenance hint (`steam`, `gog`, `egs`, `none`) | constant `"steam"`. |
| `PROTON_VERB` | usually `waitforexitandrun` | constant. |
| `STEAM_COMPAT_*` | umu sets most itself, but accepts `STEAM_COMPAT_DATA_PATH`, `STEAM_COMPAT_CLIENT_INSTALL_PATH`, `STEAM_COMPAT_APP_ID`/`SteamAppId` | already produced by `build_env`. |

### 7.2 Sketch

```rust
pub struct UmuRunner;

#[async_trait::async_trait]
impl Runner for UmuRunner {
    fn name(&self) -> &str { "umu" }

    async fn prepare_prefix(&self, ctx: &LaunchContext) -> Result<(), LaunchError> {
        // umu/pressure-vessel create the prefix & compatdata themselves, but it is
        // safe (and matches WineTkgRunner) to pre-create WINEPREFIX + compatdata.
        // Skip the in-prefix Windows-Steam bridge entirely.
    }

    async fn build_env(&self, ctx: &LaunchContext) -> Result<HashMap<String, String>, LaunchError> {
        // REUSE almost all of WineTkgRunner::build_env, plus:
        //   GAMEID, PROTONPATH (runner root), STORE=steam, PROTON_VERB=waitforexitandrun
    }

    async fn build_command(&self, ctx: &LaunchContext) -> Result<CommandSpec, LaunchError> {
        // program = "umu-run" (PATH) or a configured umu_path;
        // args = [exe, ...launch_info.arguments, ...user launch_options];
        // env  = self.build_env(ctx).await?;
    }

    fn launch(&self, spec: &CommandSpec) -> Result<Child, LaunchError> {
        // identical to the other runners.
    }
}
```

Register it in `ResolveComponentsStage`
(`src/launch/stages/resolve_components.rs:381`), e.g. a new
`GameRunner::Umu` variant routed before/instead of `WineTkgRunner`, mirroring
the existing Luxtorpeda branch.

### 7.3 Reuse vs replace (concrete)

**Reuse from `wine_tkg/` / `src/core/`:**

- `resolve_proton_required` + `forced_proton` (`wine_tkg/mod.rs:303`, `:292`) and
  `resolve_runner` → feed `PROTONPATH` (the **runner root** via
  `derive_runner_root`, since umu wants the Proton dir, not the `proton`
  script).
- `effective_game_prefix` / `wineprefix_for_game` → `WINEPREFIX`.
- `LaunchInfo::command` under `LaunchContext::install_dir` (`runner.rs:48`) → exe + cwd.
- The Steam-identity env block (`SteamAppId`, `STEAM_COMPAT_APP_ID`,
  `STEAM_COMPAT_DATA_PATH`).
- `STEAM_COMPAT_CLIENT_INSTALL_PATH` logic: real host (`steam_enabled`) vs
  `setup_fake_steam_trap`. umu honours this var.
- Display/session passthrough (`DISPLAY`, `WAYLAND_DISPLAY`, `XDG_RUNTIME_DIR`,
  `XAUTHORITY`), GPU PRIME selection, MangoHud `LD_PRELOAD`, user `env_variables`.

**Replace / drop:**

- **`build_runner_command`'s `proton run` wrapper**: umu is its own entry
  point (`umu-run`), so `program` = `umu-run` and the `run`/exe arg layout
  changes. Do **not** route through `build_runner_command`.
- **The in-prefix Windows-Steam bridge** in `prepare_prefix`
  (`wine_tkg/prefix.rs:67`–`:454`): umu uses the Steam Linux Runtime and its own
  `lsteamclient`. The headless Windows-Steam spawn is unnecessary and would
  conflict. Drop it. Just ensure `WINEPREFIX`/`compatdata` exist.
- **Hand-rolled `WINEDLLPATH`/`WINEPATH` PE-loader plumbing**: umu's runtime
  resolves bundled DXVK/VKD3D itself. Keep `WINEDLLOVERRIDES` for user-facing
  DXVK/WineD3D policy, but the elaborate `lib/wine` path assembly
  (`wine_tkg/env.rs:288`–`:396`) is largely redundant and best omitted initially.
- Add the **umu-specific** vars umu requires but the existing runner never sets:
  `GAMEID`, `PROTONPATH`, `STORE`, `PROTON_VERB`.

> The cleanest path is to extract the shared env-building (Steam identity,
> client-install-path, display/GPU/HUD) into a helper both `WineTkgRunner` and
> `UmuRunner` call, leaving each runner to add only its command-shape and its
> runner-specific vars.
