# Proton / Wine Runtime Management & the Runner Abstraction

> **Audience:** anyone touching how Aurelia turns a game + a chosen Proton/Wine
> build into a running process. **Critical for the upcoming `umu-launcher`
> integration**: a `UmuRunner` would be a new implementation of the [`Runner`
> trait](#3-the-runner-trait-the-key-abstraction) documented here.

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
| Runtime download manager + on-disk discovery | `crate::proton` | `src/proton.rs` |
| The Runner abstraction (interface) | `crate::infra::runners::r#trait` | `src/infra/runners/trait.rs` |
| Proton/Wine runner implementation | `crate::infra::runners::wine_tkg` | `src/infra/runners/wine_tkg.rs` |
| Native-engine runner implementation | `crate::infra::runners::luxtorpeda` | `src/infra/runners/luxtorpeda.rs` |
| Native-Linux runner (trivial) | `crate::launch::stages::resolve_components` | `src/launch/stages/resolve_components.rs:10` |
| Shared command/env/path helpers | `crate::utils` | `src/utils.rs` |

The two halves meet through `crate::utils::resolve_runner` (a runtime *name* →
on-disk path) and `crate::utils::build_runner_command` (an on-disk path → a base
`Command`). A runner asks `proton.rs`-managed runtimes to be resolved. `proton.rs`
never imports a runner.

---

## 2. `proton.rs`: Runtime Discovery & Download Manager

`src/proton.rs` (~482 lines) is a self-contained download manager for two
runtime families.

### 2.1 Data structures

| Type | File | Meaning |
| --- | --- | --- |
| `ProtonSource` (enum) | `src/proton.rs:22` | Where an installable package comes from: `Valve { app_id: u32 }` (free Steam app) or `Github { url, ext }` (GE release asset). |
| `ProtonPackage` | `src/proton.rs:31` | An *installable* runtime: `name`, `label` (`Valve`/`Proton-GE`/`Wine-GE`), `size`, `source` (`#[serde(skip)]`). |
| `InstalledProton` | `src/proton.rs:44` | A runtime *already on disk*: `name`, `location` (`"steam"` or `"custom"`), `path`. |
| `GithubSource` (private) | `src/proton.rs:65` | A GE repo + asset extension to pick. |

### 2.2 The two runtime sources

- **Valve official Proton**: distributed as *free Steam apps* (depots),
  installed via the normal content pipeline and landing under
  `steamapps/common`, where Steam itself also finds them. A curated table maps
  name → Steam app id (`VALVE_PROTONS`, `src/proton.rs:53`):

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
  `wine-ge-custom` (`.tar.xz`), published as GitHub release assets
  (`GE_SOURCES`, `src/proton.rs:71`). Downloaded and extracted directly into
  Steam's `compatibilitytools.d`. `GE_RELEASES_PER_REPO = 8` recent releases are
  listed per repo.

### 2.3 Paths

- `compat_tools_dir()` (`src/compat/proton.rs:178`): Steam's `compatibilitytools.d`,
  derived from the detected Steam path (`crate::config::detect_steam_path`, which
  prefers the Steam root with the newest sign-in, see
  [15](Architecture-15-Utils-and-Misc#steam_compat--steam-client-helpers)),
  falling back to `~/.local/share/Steam/compatibilitytools.d`.

### 2.4 Discovery (scanning what's installed)

- `list_installed(steam_library_path)` (`src/compat/proton.rs:191`) scans **every
  Steam library**, not just the configured one. It walks
  `crate::core::utils::runner_library_roots` (the configured library first, then the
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

- `list_available()` (`src/proton.rs:148`, async) returns the curated Valve set
  plus recent GE releases from GitHub. **GitHub failures are logged and that
  source is skipped** rather than failing the whole listing (offline/rate-limit
  resilience).
- `resolve_package(name)` (`src/proton.rs:165`, async) resolves one package by
  name (case-insensitive via `normalize_name`): checks the Valve set first, then
  each GE repo's release tags.

### 2.6 GitHub access

- `github_client()` (`src/proton.rs:206`) builds a `reqwest::Client` with a
  required `User-Agent` and an optional `GITHUB_TOKEN` (lifts the
  unauthenticated rate limit).
- `release_to_package()` (`src/proton.rs:220`) picks the **first asset ending in
  the source's extension**, skipping `.sha*` checksum files.
- `fetch_github_releases` / `fetch_github_release_by_tag`
  (`src/proton.rs:236`, `:258`): list and tag-lookup. A `404` on tag lookup
  returns `Ok(None)`.

### 2.7 Install / uninstall (GE only)

- `install_github_package(pkg, on_progress)` (`src/proton.rs:290`, async):
  **GE only** (Valve packages `bail!` here: they install via Steam). Downloads
  to a temp file `.<name>.download<ext>` *alongside* the destination so
  extraction is a local move, extracts, then **always** removes the temp tarball
  (success or failure). Returns the installed directory.
- `download_to(url, dest, on_progress)` (`src/proton.rs:321`): streams chunks,
  calling `on_progress(downloaded, total)` (`total` = 0 when no
  `Content-Length`).
- `extract_tarball(archive, ext, dest_parent)` (`src/proton.rs:357`): dispatches
  on `.tar.gz` (`flate2`) vs `.tar.xz` (`xz2`).
- `unpack_guarded()` (`src/proton.rs:372`): **zip-slip guard** that refuses any
  entry whose path contains `..`, an absolute root, or a Windows prefix. These
  archives come from the network, so this is a security boundary.
- `remove(name)` (`src/proton.rs:394`): deletes a **custom (GE)** runtime from
  `compatibilitytools.d`. Refuses to touch Steam-managed Proton (those are
  removed through Steam).

### 2.8 Version pinning & default selection

- The **global default** Proton lives in
  `crate::config::LauncherConfig::proton_version`. A fresh install sets it, so
  the default is the most recently downloaded runtime (per the module docstring,
  `src/proton.rs:1`).
- **Per-game override** (pinning) is `forced_proton_version` on the game's
  config, read by `wine_tkg.rs` (see [§4.1](#41-resolving-the-runtime)).
- `valve_app_id(name)` (`src/proton.rs:419`) and `normalize_name`
  (`src/proton.rs:411`) provide punctuation/case-insensitive matching so
  `Proton Experimental`, `proton experimental` and `Proton - Experimental` all
  resolve.

---

## 3. The `Runner` Trait: THE KEY ABSTRACTION

File: `src/infra/runners/trait.rs`. This is the interface a `UmuRunner` would
implement. The trait is `async_trait` and `Send + Sync`.

### 3.1 `LaunchContext` (`src/infra/runners/trait.rs:7`)

The read-only input every runner receives. Fields:

| Field | Type | Purpose |
| --- | --- | --- |
| `app` | `LibraryGame` | The game (`app_id`, `install_path`, etc.). |
| `launch_info` | `LaunchInfo` | The chosen launch option: `executable`, `arguments`, `workingdir`, `target` (`WindowsProton` / `NativeLinux`). |
| `launcher_config` | `LauncherConfig` | Global config: `steam_library_path`, `proton_version`, `steam_prefix_mode`, `use_shared_compat_data`, `game_configs`, … |
| `user_config` | `Option<UserAppConfig>` | Per-game overrides (graphics layers, env vars, launch options, Steam runtime policy, forced proton). |
| `proton_path` | `Option<String>` | The selected runtime **name or path** (passed to `resolve_runner`). |
| `steam_enabled` | `bool` | Run with **real** Steam integration vs the standalone trap. |
| `target_architecture` | `ExecutableArchitecture` | x86 / x86_64. |
| `dll_resolutions` | `Vec<DllResolution>` | Pre-resolved DLL provider choices (DXVK/VKD3D/NVAPI). |
| `verification_ptr` | `*mut LaunchVerification` | **HACK** raw pointer the runner writes diagnostics into. `LaunchContext` carries hand-written `unsafe impl Send/Sync` (`trait.rs:21`) because of this. Always null-check before deref. |

### 3.2 `CommandSpec` (`src/infra/runners/trait.rs:24`)

What a runner produces: `program: PathBuf`, `args: Vec<String>`,
`cwd: Option<PathBuf>`, `env: HashMap<String, String>`. `Default`-derived.

### 3.3 Trait methods (`src/infra/runners/trait.rs:32`)

| Method | Signature (abridged) | Contract |
| --- | --- | --- |
| `name` | `fn name(&self) -> &str` | Human label for logs/diagnostics (e.g. `"Wine-TKG"`, `"Luxtorpeda"`). |
| `prepare_prefix` | `async fn prepare_prefix(&self, ctx) -> Result<(), LaunchError>` | Side-effecting setup **before** building the command: create the Wine prefix and `compatdata`, write `steam_appid.txt`, optionally bring up a background Steam, etc. May be a no-op (`NativeRunner` returns `Ok(())`). |
| `build_env` | `async fn build_env(&self, ctx) -> Result<HashMap<String,String>, LaunchError>` | Produce the full environment (Steam compat vars, `WINE*` vars, display/session passthrough). |
| `build_command` | `async fn build_command(&self, ctx) -> Result<CommandSpec, LaunchError>` | Produce the full `CommandSpec` (program + args + cwd + env). Conventionally calls `build_env` to fill `env`. |
| `launch` | `fn launch(&self, spec) -> Result<Child, LaunchError>` | Spawn the process from a `CommandSpec` (sync). |

Errors are `crate::launch::pipeline::LaunchError` with a `LaunchErrorKind`
(`pipeline.rs:151`): `Validation`, `Environment`, `Permission`, `Runner`,
`GameData`, `Process`, `Dependency`, `Unknown`.

### 3.4 How a runner is selected & driven

`ResolveComponentsStage` (`src/launch/stages/resolve_components.rs:60`) picks the
runner and stores it as `ctx.runner: Option<Box<dyn Runner>>`
(`pipeline.rs:93`):

- Linux + game pinned/forced to Luxtorpeda → `LuxtorpedaRunner`.
- Otherwise by `launch_info.target`: `NativeLinux` → `NativeRunner`,
  `WindowsProton` → `WineTkgRunner`.

The pipeline then calls `prepare_prefix` → `build_command` → `launch` in order.

---

## 4. `wine_tkg.rs` (DETAILED): the Proton/Wine Runner

File: `src/infra/runners/wine_tkg.rs` (~893 lines). `struct WineTkgRunner;`
(`:9`) implementing `Runner` (`:12`). `name()` returns `"Wine-TKG"`.

### 4.1 Resolving the runtime

Three private helpers establish which runtime to use:

- `forced_proton(ctx)` (`:845`): per-game `forced_proton_version` from
  `game_configs`.
- `resolve_proton_required(ctx)` (`:856`): forced version, else
  `ctx.proton_path`, else **error** (`Environment`: "proton path is required").
- The resolved name is fed to `crate::utils::resolve_runner(name, library_root)`
  (`src/core/utils.rs:178`), which searches `steamapps/common` of the configured
  library and then of every other Steam library (`runner_library_roots`),
  `compatibilitytools.d` (library and Steam roots), and Lutris, with
  exact-then-fuzzy name matching.

### 4.2 `build_command`: `proton run` vs Wine (`:734`)

1. `resolve_proton_required` → name → `resolve_runner` → on-disk path.
2. `crate::utils::build_runner_command(path)` (`src/utils.rs:6`) builds the
   **base** command and decides the invocation form:
   - If the path is a dir, it looks for `proton`, then `bin/wine`, then
     `bin/wine64`.
   - If the resolved binary is named `proton` → `Command::new(proton)` **with an
     appended `run` arg** (`proton run <exe>`).
   - If named `wine`/`wine64` → `Command::new(wine)` (no wrapper).
3. `program`/`args` are copied out of the base command into the `CommandSpec`.
4. `resolve_game_paths(ctx)` (`:871`) yields `(install_dir, executable,
   game_working_dir)`. The executable (backslashes → slashes, relative resolved
   against install_dir) is pushed as the next arg, and `cwd` = working dir
   (`workingdir` → exe parent → install_dir).
5. `launch_info.arguments` and the user's `launch_options` are split on
   whitespace and appended (`-mangohud`/`--mangohud` are filtered out, handled
   via `LD_PRELOAD` instead).
6. `spec.env = self.build_env(ctx).await?`.

### 4.3 `prepare_prefix`: prefix + the Steam bridge (`:14`)

1. Computes the **effective game prefix** via `effective_game_prefix(ctx)`
   (`:809`), which wraps the per-game config and calls
   `crate::utils::wineprefix_for_game` (`src/core/utils.rs:2063`) with the game's
   `install_path`. That returns either a **per-game**
   `<game library>/steamapps/compatdata/<appid>/pfx` (the library holding the
   game's appmanifest, see `game_library_root`) or the shared master prefix,
   depending on `SteamPrefixMode` / `use_shared_compat_data`.
2. Creates the prefix dir **and** the compatdata dir (`SteamLayout::compat_data_path`). The latter is
   required because Proton's `setup_prefix` opens `$STEAM_COMPAT_DATA_PATH/pfx.lock`
   with `O_CREAT` and aborts with ENOENT if the directory doesn't exist (`:26`).
3. **The `--steam` bridge** (only when `use_steam_runtime` is on, resolved by
   `resolve_steam_runtime`, `:828`): runs a headless Windows Steam *inside the
   prefix* so Steamworks works.
   - In `Shared` mode it reuses the master Steam dir + master wineprefix. In
     `PerGame` mode it deploys (symlink, copy fallback) `steam.exe`,
     `steamclient*.dll`, `tier0_s*.dll`, `vstdlib_s*.dll` and the `bin`/`public`
     dirs into `<prefix>/drive_c/Program Files (x86)/Steam` (`:70`–`:130`).
   - Writes a headless `steam.cfg` (`SteamClient::write_headless_steam_cfg`),
     builds `steam_args` (`-silent -tcp -noverifyfiles -noreactlogin
     -cef-disable-gpu -cef-disable-sandbox` plus optional
     `-nofriendsui`/`-nochatui`/`-no-browser`/`-disable-overlay`/`-noopenvr`/`-bigpicture`).
   - If Steam isn't already running in the prefix, spawns it through the **same
     `build_runner_command`** runner with `WINEPREFIX`, a big `WINEDLLOVERRIDES`
     set (native steam/tier0/vstdlib, builtin overlay), `STEAM_DISABLE_BROWSER`,
     `STEAM_NO_BROWSER`, `STEAMCMD=1`, then **polls up to 8s** for readiness
     signals (`steam.pid`, `.steampath`, `config.vdf`, ≥2 log files). Crash =
     fatal `Process` error. Progress and readiness messages go through `tracing`
     (`info`/`warn`/`error`, per-second waits at `debug`), not stdout.
4. Writes `steam_appid.txt` (the app id) into the game working dir only if none
   exists, so a game's shipped file is kept
   (`crate::core::utils::ensure_steam_appid_logged`, `:490`). A failed write
   removes the partial file and is logged as a warning.

### 4.4 `build_env`: the full variable set (`:329`)

#### Steam compatibility identity

| Variable | Value |
| --- | --- |
| `SteamAppId` / `SteamGameId` | app id |
| `STEAM_COMPAT_APP_ID` | app id |
| `WINEPREFIX` | effective game prefix |
| `STEAM_COMPAT_DATA_PATH` | `<game library>/steamapps/compatdata/<appid>` (`SteamLayout::derive` → `game_library_root`), or the master prefix's parent in shared in-Wine mode |
| `SteamUser` | session steam id (if logged in) |
| `SteamAppUser` | session account name (if logged in) |

#### `STEAM_COMPAT_CLIENT_INSTALL_PATH`: the **fake steam trap** vs real client (`:560`)

Three branches:

- `steam_enabled` → expose the **host's real Steam** dir
  (`crate::utils::host_steam_client_path`, `src/core/utils.rs:658`) so Proton's
  `lsteamclient` bridges to the running client (Steamworks online, Family
  Sharing). The root is the one with the newest sign-in, and it only counts if a
  real Steam client is installed (not just a leftover data dir). If no host Steam
  is found, falls back to the trap.
- else `use_steam_runtime` → the in-prefix Steam dir (shared or per-game), else
  the trap.
- else → the **fake steam trap**
  (`crate::utils::setup_fake_steam_trap`, `src/utils.rs:135`): a
  `<config>/fake_env` dir containing dummy `steam`/`steam.sh` scripts
  (`#!/bin/sh\nexit 0`). This satisfies Proton's "is Steam installed" check so a
  game runs **without any Steam client**. Each branch records source
  (`real_host`/`real`/`fake_trap`) into `verification_ptr`.

#### Graphics / DLL overrides

- Reads `GraphicsBackendPolicy` (Auto/WineD3D/DXVK) and `D3D12ProviderPolicy`
  (Auto/Vkd3dProton/Vkd3dWine). **Auto is deliberately conservative**: it does
  *not* auto-enable DXVK/VKD3D even if present on disk (`:381`, `:395`).
- `crate::utils::build_dll_overrides(...)` (`src/utils.rs:771`) builds
  `WINEDLLOVERRIDES`. In **standalone** mode it neutralises Steam client DLLs
  (`steamclient=n`, `lsteamclient=`, …). When `steam_enabled` those are left to
  Proton's defaults so `lsteamclient` can bridge.
- `ctx.dll_resolutions` are folded in: native overrides for game-local,
  non-symlinked custom / runner-provided NVAPI DLLs. An existing entry for that DLL
  is replaced by name (`merge_dll_overrides`) unless it is already native.
- Game-fixup `dll_overrides` are added only for DLLs not yet in the string
  (`dll_override_names` / `normalize_dll_name`), again via `merge_dll_overrides`.
- A fixup `WINEDLLOVERRIDES` *env* value only fills gaps (`fill_dll_overrides`),
  and a per-game user `WINEDLLOVERRIDES` wins per DLL (`merge_dll_overrides`)
  instead of replacing the whole computed string. The merge helpers are described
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
- User `env_variables` are applied (and win; `WINEDLLOVERRIDES` is merged per DLL,
  see above), plus `DXVK_HUD`/`VKD3D_DEBUG` debug toggles.
- MangoHud: if requested, `LD_PRELOAD`s `libMangoHud.so` and sets
  `MANGOHUD=1`, `MANGOHUD_DLSYM=1`. A missing library is a `tracing::warn!`.
- `WINEDEBUG=err+all,warn+module,warn+loaddll` and
  `WINE_LOG_OUTPUT=<config>/logs/wine_<appid>.log`.

### 4.5 `launch` (`:770`)

Builds a `std::process::Command`, applies args/cwd/env, redirects `stderr` to
the `WINE_LOG_OUTPUT` file (else inherits), inherits `stdout`, spawns.

---

## 5. `luxtorpeda.rs`: the Native-Engine Runner (second example)

File: `src/infra/runners/luxtorpeda.rs`. `struct LuxtorpedaRunner;`
implementing `Runner`. `name()` = `"Luxtorpeda"`. Deliberately **thin**:
luxtorpeda (a separate GPL-2.0 process, never linked in) owns the native-engine
download, its own prefix/compat data, and its own engine-picker UI.

| Method | Behaviour |
| --- | --- |
| `prepare_prefix` (`:26`) | `crate::luxtorpeda::ensure_installed(custom_path)` (download on first use), then create `steamapps/compatdata/<appid>` in the game's own library (`compat_data_path` → `game_compat_data_dir`, `:158`). |
| `build_env` (`:50`) | `SteamAppId`/`SteamGameId`/`STEAM_COMPAT_APP_ID`, `STEAM_COMPAT_DATA_PATH`, and **reuses the same fake steam trap** for `STEAM_COMPAT_CLIENT_INSTALL_PATH`. Passes `DISPLAY`/`WAYLAND_DISPLAY`/`XDG_RUNTIME_DIR`. User env wins. |
| `build_command` (`:91`) | `ensure_installed` → entry binary, invoked Steam-compat-tool style: `luxtorpeda run <game.exe> [args] [user launch options]`. `cwd` = game working dir. |
| `launch` (`:126`) | Plain spawn, stdout/stderr inherited. |

Key contrast with `WineTkgRunner`: **no `WINEPREFIX`, no `WINE*` vars, no DLL
override logic, no Steam bridge**: luxtorpeda handles all of that internally.
This shows the trait accommodates very different runners as long as they return a
valid `CommandSpec`.

---

## 6. Cross-Module Interactions

| From | Calls | Purpose |
| --- | --- | --- |
| `wine_tkg.rs` / `luxtorpeda.rs` | `crate::utils::resolve_runner` (`src/core/utils.rs:178`) | runtime name → on-disk path. Searches the same dirs `proton.rs` installs into, across all Steam libraries. |
| `wine_tkg.rs:743` | `crate::utils::build_runner_command` (`src/utils.rs:6`) | path → base `Command` (`proton run` vs wine). |
| `wine_tkg.rs:1173` (`effective_game_prefix`) | `crate::utils::wineprefix_for_game` (`src/core/utils.rs:2063`) | resolve per-game vs shared prefix. |
| `wine_tkg.rs` (`SteamLayout::derive`) / `luxtorpeda.rs:158` | `crate::utils::game_library_root` / `game_compat_data_dir` (`src/core/utils.rs:2125`, `:2102`) | compatdata in the game's own library. |
| `wine_tkg.rs` (`build_env`) | `merge_dll_overrides`, `fill_dll_overrides`, `dll_override_mode`, `dll_override_names` (`src/core/utils.rs:1530`, `:1567`, `:1506`, `:1521`) | name-aware `WINEDLLOVERRIDES` edits. |
| `wine_tkg.rs` / `luxtorpeda.rs` | `crate::utils::setup_fake_steam_trap` (`src/utils.rs:135`) | standalone `STEAM_COMPAT_CLIENT_INSTALL_PATH`. |
| `wine_tkg.rs:807` | `crate::utils::host_steam_client_path` (`src/core/utils.rs:658`) | real client path for `steam_enabled`. |
| `wine_tkg.rs:413` | `crate::utils::build_dll_overrides` (`src/utils.rs:771`) | `WINEDLLOVERRIDES`. |
| `wine_tkg.rs:372` | `crate::utils::detect_runner_components` / `derive_runner_root` (`src/utils.rs:287`, `:272`) | find bundled DXVK/VKD3D/NVAPI inside the runtime. |
| `utils.rs:71` | `crate::proton::compat_tools_dir` (`src/proton.rs:85`) | `resolve_runner` searches `compatibilitytools.d`. |
| `resolve_components.rs:79` | `WineTkgRunner` / `LuxtorpedaRunner` / `NativeRunner` | runner selection → `ctx.runner: Box<dyn Runner>`. |

Tests live in `src/infra/runners/tests.rs` (a `mock_context()` builder, plus the
conservative-graphics-policy and `build_env` smoke tests) and inline in
`src/proton.rs:427` and `src/utils.rs:1255`.

---

## 7. umu Integration Notes: designing a `UmuRunner`

[`umu-launcher`](https://github.com/Open-Wine-Components/umu-launcher) is a
unified launcher that runs `umu-run`, which wraps the Steam Linux Runtime (Pressure
Vessel) + Proton. Adding it means **a new `Runner` implementation**,
`UmuRunner` in `src/infra/runners/umu.rs`, registered alongside the others.

### 7.1 What `umu-run` expects

`umu-run` is invoked as `umu-run <exe> [args]` and is driven almost entirely by
environment variables:

| Env var | Meaning | Where Aurelia already has it |
| --- | --- | --- |
| `GAMEID` | umu game id (e.g. `umu-<appid>`, or `0` for non-DB games) | derive from `ctx.app.app_id`. |
| `PROTONPATH` | path to the Proton build (or `GE-Proton` keyword for auto-fetch) | `resolve_runner(resolve_proton_required(ctx), library_root)` then `derive_runner_root`. |
| `WINEPREFIX` | the prefix | `effective_game_prefix(ctx)` (port the helper or move it to `utils`). |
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
(`src/launch/stages/resolve_components.rs:60`), e.g. a new
`GameRunner::Umu` variant routed before/instead of `WineTkgRunner`, mirroring
the existing Luxtorpeda branch.

### 7.3 Reuse vs replace (concrete)

**Reuse from `wine_tkg.rs` / `utils.rs`:**

- `resolve_proton_required` + `forced_proton` (`wine_tkg.rs:845`, `:856`) and
  `resolve_runner` → feed `PROTONPATH` (the **runner root** via
  `derive_runner_root`, since umu wants the Proton dir, not the `proton`
  script).
- `effective_game_prefix` / `steam_wineprefix_for_game` → `WINEPREFIX`.
- `resolve_game_paths` (`wine_tkg.rs:871`) → exe + cwd.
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
  (`wine_tkg.rs:43`–`:317`): umu uses the Steam Linux Runtime and its own
  `lsteamclient`. The headless Windows-Steam spawn is unnecessary and would
  conflict. Drop it. Just ensure `WINEPREFIX`/`compatdata` exist.
- **Hand-rolled `WINEDLLPATH`/`WINEPATH` PE-loader plumbing**: umu's runtime
  resolves bundled DXVK/VKD3D itself. Keep `WINEDLLOVERRIDES` for user-facing
  DXVK/WineD3D policy, but the elaborate `lib/wine` path assembly
  (`wine_tkg.rs:457`–`:556`) is largely redundant and best omitted initially.
- Add the **umu-specific** vars umu requires but the existing runner never sets:
  `GAMEID`, `PROTONPATH`, `STORE`, `PROTON_VERB`.

> The cleanest path is to extract the shared env-building (Steam identity,
> client-install-path, display/GPU/HUD) into a helper both `WineTkgRunner` and
> `UmuRunner` call, leaving each runner to add only its command-shape and its
> runner-specific vars.
