# 09. The Staged Launch Pipeline

The launch pipeline is the heart of Aurelia. It transforms a request to "play app `N`"
into a spawned game process by running an ordered list of **stages**, each of which reads
from and mutates a single shared **`PipelineContext`** object. This subsystem is where
runner selection (native / Wine-TKG / luxtorpeda, optionally wrapped through umu-launcher),
prefix setup, environment assembly, and the final command line are produced.

It covers the Linux compat path, native Linux games and (since v0.4.0) native macOS builds
and Windows builds through the in-Wine Steam runtime on macOS. A Windows host (or `--windows`) runs the game's
`.exe` directly through `SteamClient::spawn_windows_native`
(`src/steam_client/process.rs:581-629`) and never enters the pipeline (see
[§6.1](#61-the-windows-native-path-and-elevated-retry)).

> **umu reader's summary:** the command line and environment are *not* assembled in the
> pipeline stages themselves. They are assembled inside the **runner** the stages select
> (`WineTkgRunner` for Windows/Proton games). The stages `BuildEnvironment` and
> `BuildCommand` are thin delegators. umu-launcher is wired in as a *wrapper* around
> `WineTkgRunner`, not as a separate runner: `ResolveComponents` sets `ctx.use_umu` /
> `ctx.umu_run`, and `WineTkgRunner::build_command` then spawns `umu-run` instead of
> `proton run`. See [§7](#7-umu-wiring) and [17](Architecture-17-umu-Runner).

---

## 1. Pipeline architecture

The pipeline code is split over a few files under `src/launch/`:

| File | Holds |
|------|-------|
| `src/launch/pipeline.rs` | `PipelineStage`, `LaunchPipeline` (stage list, `with_default_stages`, `run`) |
| `src/launch/context.rs` | `PipelineContext` and the diagnostics types it carries (`GraphicsStackInfo`, `RuntimeEvidence`, `CompatibilityWarning`, `DuplicateInstanceInfo`) |
| `src/launch/error.rs` | `LaunchErrorKind`, `LaunchError`, `PipelineError`, `map_io_error` |
| `src/launch/diagnostics/mod.rs` | `detect_duplicate_instance`, `verify_launch_health`, `classify_early_exit` |
| `src/launch/diagnostics/graphics.rs` | requested/effective graphics stack, DLL provider diagnostics, Wine log evidence scan |
| `src/launch/diagnostics/prefix.rs` | `check_prefix_health` |
| `src/launch/summary.rs` | `write_summary_if_possible` |
| `src/launch/stages/` | one file per stage |
| `src/launch/runners/` | the `Runner` trait and its implementations ([11](Architecture-11-Proton-Runners)) |

The diagnostics and summary files add `impl LaunchPipeline` blocks, so their functions
are still called as `self.<name>(ctx)` from `run`.

### 1.1 The stage trait

Every stage implements `PipelineStage`
(`src/launch/pipeline.rs:7-11`):

```rust
#[async_trait]
pub trait PipelineStage: Send + Sync {
    fn name(&self) -> &str;
    async fn execute(&self, ctx: &mut PipelineContext)
        -> std::result::Result<(), LaunchError>;
}
```

A stage takes `&mut PipelineContext`, does its work, and returns `Ok(())` or a typed
`LaunchError`. Stages communicate **only** through the shared context. There is no return
value beyond success/failure.

### 1.2 The pipeline driver

`LaunchPipeline` (`src/launch/pipeline.rs:13-16`) holds an ordered
`Vec<Box<dyn PipelineStage>>` plus a `Vec<Box<dyn LaunchValidator>>`. Stages are appended
with `add_stage` and run **in insertion order**.

`LaunchPipeline::with_default_stages()` (`src/launch/pipeline.rs:43-98`) wires the
canonical 16-stage pipeline (module list: `src/launch/stages/mod.rs`; v0.4.1 added the two
Steam Linux Runtime stages). The order is load-bearing:

```
ResolveGame ─▶ ResolveProfile ─▶ ResolveGameFixups ─▶ ResolveComponents ─▶ ResolveLinuxRuntime
     │              │                   │                     │                     │
 (app present,  (launch_info?)  (fixup registry +     (pick Runner impl,    (native game:
  installed?)                    anti-cheat env)       resolve umu-run)      pick its Steam
                                                                             Linux Runtime)
                                                                                    │
                                                                                    ▼
ResolveDllProviders ─▶ PreparePrefix ─▶ BuildEnvironment ─▶ BuildCommand ─▶ PrecacheShaders
        │                   │                  │                 │                 │
 (DXVK/VKD3D/nvapi   (WINEPREFIX/      (no-op; env is    (runner.build_    (shader cache env,
  providers, arch,    compatdata,       built inside      command →         fossilize replay)
  strict policy)      bg Steam,         BuildCommand)     ctx.command_
                      symlinks)                           spec)
                                                                                    │
                                                                                    ▼
Preflight ─▶ ApplyLinuxRuntime ─▶ UserLaunchOptions ─▶ ApplyLaunchScript ─▶ SpawnProcess ─▶ Finalize
    │               │                     │                    │                  │             │
 (validate     (wrap spec in the   (user env, wrappers, (wrap spec in a   (runner.launch   (no-op)
  binary, exe,  runtime's _v2-      extra game args)     per-game script)  → ctx.child)
  cwd, prefix)  entry-point)
```

The section numbers below keep the older 14-stage numbering; the two runtime stages are
§3.4a and §3.10a.

Two default validators are registered (`src/launch/pipeline.rs:90-95`):
`OverrideConflictValidator` and `LaunchInvariantValidator`.

### 1.3 Execution flow (`LaunchPipeline::run`, `src/launch/pipeline.rs:100-312`)

1. `populate_expected_graphics_stack(ctx)` records the *requested* backend/d3d12/nvapi/GPU
   from `user_config` (`src/launch/diagnostics/graphics.rs:84-97`).
2. Validators run once **before** any stage (`:132-135`).
3. Each stage runs in order. Per stage: a `stage_start` log, timed `execute`, then either
   a `stage_success` log or, on `Err`, a `stage_failure` + `launch_end` log, a summary
   write, and **immediate short-circuit** returning `PipelineError { stage_name, inner }`
   (`:137-193`). The first failing stage aborts the whole pipeline.
4. After all stages succeed, post-spawn work runs (these are **not** stages):
   - `verify_launch_health`: sleeps 2 s, polls `ctx.child.try_wait()`, sets
     `ctx.verification.status` to `verified` / `failed_after_spawn` / `uncertain`
     (`src/launch/diagnostics/mod.rs:43-78`).
   - `record_dll_provider_diagnostics`, `populate_effective_graphics_stack`,
     `scan_logs_for_graphics_evidence` (scans the Wine log for DXVK/VKD3D evidence),
     a second validator pass, policy-satisfaction grading, `classify_early_exit`,
     `check_prefix_health`, and `write_summary_if_possible` (`:203-295`).

### 1.4 Error handling

| Type | Location | Role |
|------|----------|------|
| `LaunchErrorKind` | `src/launch/error.rs:9-49` | Enum: `Validation`, `Environment`, `Permission`, `Runner`, `GameData`, `Process`, `Dependency`, `Unknown`. Each has a `remediation_hint()`. |
| `LaunchError` | `src/launch/error.rs:52-78` | `{ kind, message, context: HashMap, source: Option<anyhow::Error> }`. Builder methods `with_context`, `with_source`. |
| `PipelineError` | `src/launch/error.rs:152-167` | Wraps a `LaunchError` with the `stage_name` that produced it. This is what `run()` returns. |
| `map_io_error` | `src/launch/error.rs:94-146` | Classifies an `io::Error` into a `LaunchErrorKind`. It also folds in `DuplicateInstanceInfo` (`src/launch/context.rs:19-22`), filled by `detect_duplicate_instance` (lockfile / pid detection, `src/launch/diagnostics/mod.rs:10-40`). |

---

## 2. The context / state struct (`PipelineContext`)

`PipelineContext` (`src/launch/context.rs:75-130`) is the single object threaded through
every stage. **Any new launch input must be added here** and populated by the caller (see §6).

| Field | Type | Set by | Purpose |
|-------|------|--------|---------|
| `app_id` | `u32` | caller (`PipelineContext::new`) | Steam appid |
| `app` | `Option<LibraryGame>` | caller | Game metadata incl. `install_path` |
| `launch_info` | `Option<LaunchInfo>` | caller | Selected launch profile: `executable`, `arguments`, `workingdir`, `target` |
| `launcher_config` | `Option<LauncherConfig>` | caller | Global settings (library path, prefix mode, luxtorpeda/umu toggles, shader pre-cache mode, per-game `game_configs` incl. the custom `prefix_dir`) |
| `user_config` | `Option<UserAppConfig>` | caller | Per-game config (graphics layers, env vars, launch options, steam runtime policy) |
| `proton_path` | `Option<String>` | caller | Proton/Wine runtime name or path (`None` for a native Linux target) |
| `force_native_engine` | `bool` | caller | `play --native-engine` one-off → force luxtorpeda |
| `force_umu` | `bool` | caller | `play --umu` one-off → wrap through umu-launcher |
| `umu_request` | `UmuRequest` | caller | `play --umu-run` / `--umu-env` (v0.4.1): an external `umu-run` and umu variables; set means umu |
| `launch_script_override` | `Option<PathBuf>` | caller | `play --script <PATH>` |
| `disable_launch_script` | `bool` | caller | `play --no-script` |
| `use_umu` / `umu_run` | `bool` / `Option<PathBuf>` | **ResolveComponents** | umu wrapping active, and the resolved absolute `umu-run` path |
| `linux_runtime` | `Option<Located>` | **ResolveLinuxRuntime** | Native game's Steam Linux Runtime container, found on disk (v0.4.1) |
| `on_runtime_event` | `Option<RuntimeEventFn>` | caller | Steam Linux Runtime progress for the caller (v0.4.1) |
| `steam_enabled` | `bool` | caller | Real Steam integration vs. fake-steam trap |
| `skip_shaders` / `on_shader_event` | `bool` / `Option<ShaderProgressFn>` | caller | `play --skip-shaders`, and the progress callback for the shader replay |
| `resolved_install_dir` | `Option<PathBuf>` | Preflight | Diagnostics, launch-script `AURELIA_GAME_DIR`, shader cache dir |
| `resolved_executable_path` | `Option<PathBuf>` | ResolveDllProviders / Preflight | Final exe path |
| `executable_exists` | `bool` | Preflight | Existence check result |
| `target_architecture` | `ExecutableArchitecture` | ResolveDllProviders | PE-header arch (drives DLL resolution) |
| `runner` | `Option<Box<dyn Runner>>` | **ResolveComponents** | Selected runner impl |
| `command_spec` | `Option<CommandSpec>` | **BuildCommand** (rewritten by PrecacheShaders / ApplyLaunchScript) | Final `{program, args, cwd, env}` |
| `child` | `Option<std::process::Child>` | SpawnProcess | Spawned process handle |
| `session` | `Option<LaunchSession>` | caller | Log/artifact directory |
| `logger` | `Option<EventLogger>` | caller | Structured event logging |
| `warnings` | `Vec<CompatibilityWarning>` | validators (`add_warning`, `context.rs:250`) | Non-fatal warnings |
| `graphics_stack` | `GraphicsStackInfo` | pipeline + stages | Requested/effective backend, DLL providers, runtime evidence |
| `dll_resolutions` | `Vec<DllResolution>` | ResolveDllProviders | Per-DLL chosen provider + path |
| `game_fixups` | `GameFixups` | **ResolveGameFixups** | Registry env / DLL-override fragments plus anti-cheat runtime env |
| `verification` | `LaunchVerification` | runner + pipeline | Post-spawn health, Steam-runtime milestones, prefix diagnostics |

### 2.1 `CommandSpec`: the produced artifact

`CommandSpec` (`src/launch/runners/runner.rs:85-91`):

```rust
pub struct CommandSpec {
    pub program: PathBuf,            // the binary actually exec'd (proton/wine/umu-run/luxtorpeda/native exe/launch script)
    pub args: Vec<String>,           // ["run", "<game.exe>", ...launch args]
    pub cwd: Option<PathBuf>,        // game working dir
    pub env: HashMap<String, String>,// full environment (see §3.7)
}
```

### 2.2 `LaunchContext`: the runner-facing snapshot

When a stage needs to call into a runner, it builds a **`LaunchContext`**
(`src/launch/runners/runner.rs:7-33`), a *clone-based snapshot* of the relevant
`PipelineContext` fields (`app`, `launch_info`, `launcher_config`, `user_config`,
`proton_path`, `steam_enabled`, `use_umu`, `umu_run`, `umu_env`, `linux_runtime`,
`target_architecture`, `dll_resolutions`, `game_fixups`), plus a raw `verification_ptr: *mut LaunchVerification`
that lets the runner write diagnostics back into the context (an explicit `unsafe` HACK
noted in the code, accessed through `LaunchContext::with_verification`). It is built by
`PipelineContext::to_runner_context` (`context.rs:182-211`), called from `PreparePrefix`
and `BuildCommand`. Since v0.4.0 the runners take the executable, arguments and working dir
from `LaunchInfo::command` (`src/steam_client/types.rs:58`) under `LaunchContext::install_dir`
(`runner.rs:48`), Steam's rule: every path is install-relative, and the game starts in the
VDF `workingdir`, else in the install dir (the former `game_paths` fell back to the exe's
folder).

---

## 3. Stage-by-stage reference

### 3.1 ResolveGame (`stages/resolve_game.rs`)
- **Reads:** `ctx.app`.
- **Does:** Fails with `Validation` if `ctx.app` is `None`, and with `GameData` if the game
  has no `install_path` ("Run `aurelia install <id>` first") or the path is not a directory
  on disk ("Run `aurelia verify <id>` or `aurelia install <id>`") (`resolve_game.rs:15-42`).
- **Outputs:** nothing (gate only).

### 3.2 ResolveProfile (`stages/resolve_profile.rs`)
- **Reads:** `ctx.launch_info`.
- **Does:** Fails with `Validation` if `ctx.launch_info` is `None` (`:15-24`). Gate only.

### 3.3 ResolveGameFixups (`stages/resolve_game_fixups.rs`)
- **Reads:** `ctx.app`, `ctx.proton_path`.
- **Does:** Looks up the static per-game fixup registry
  (`crate::launch::fixups::game_fixups`, `src/launch/fixups.rs:67`), a const table of
  `env` and `dll_overrides` fragments keyed by appid. For a Proton launch
  (`ctx.proton_path` set) it then calls `add_anticheat_env` (`:58-87`):
  `compat::anticheat::detect` walks the install dir (depth ≤ 4, ≤ 20 000 entries) for
  an `EasyAntiCheat` dir / `start_protected_game.exe` or a `BattlEye` dir /
  `BEClient_x64.dll`, and for each runtime installed in a Linux Steam library
  (`installed_runtimes`: Proton EasyAntiCheat Runtime app 1826330, Proton BattlEye
  Runtime app 1161040) adds `PROTON_EAC_RUNTIME` / `PROTON_BATTLEYE_RUNTIME` pointing at
  it, unless the registry already set that key. A detected but missing runtime only logs
  a warning naming `aurelia proton anticheat eac|battleye`. The runtime itself is
  downloaded earlier, before the pipeline, by `SteamClient::ensure_anticheat_runtimes`
  (`src/steam_client/anticheat.rs`) when `anticheat_auto_install` is on (ea4cf6d).
- **Outputs:** `ctx.game_fixups`. The runner merges it in `build_env` with user settings
  winning (see §3.7).

### 3.4 ResolveComponents: **runner selection** (`stages/resolve_components.rs`)
This is where the runner abstraction is chosen and stored in `ctx.runner`
(`resolve_components.rs:385-445`). Selection logic (only runs if `ctx.runner.is_none()`):

1. **Luxtorpeda** (Linux only): if `wants_luxtorpeda(ctx)` (`:348-361`), i.e.
   `force_native_engine` is set, **or** the game is pinned to `GameRunner::Luxtorpeda`
   while `luxtorpeda_enabled`, set `ctx.runner = LuxtorpedaRunner` and return.
2. **umu wrapping** (Linux only): a one-off `--umu` on a non-Linux host fails with
   `Validation`. If `wants_umu(ctx)` (`:365-378`: `force_umu` or a set `umu_request`, or
   pinned to `GameRunner::Umu` while `umu_enabled`), the stage resolves `umu-run` through
   `crate::compat::umu::ensure_installed` with `play --umu-run`, else `umu_path` (an
   external path never downloads; without one: the managed plugin, then a `umu-run` on
   `PATH`, then a download; a failure is a `Runner` error) and sets `ctx.use_umu = true` /
   `ctx.umu_run`. It does **not** pick a different runner.
3. Branch on `ctx.launch_info.target` (`:437-443`):
   - `LaunchTarget::NativeLinux` and (since v0.4.0) `NativeMacos` → `NativeRunner`
     (defined inline, `:14-142`).
   - `LaunchTarget::WindowsProton` → **`WineTkgRunner`** (the Proton/Wine path, also
     used under umu).

`NativeRunner` runs the exe directly with `SteamAppId` + user env. A macOS entry that
names an `.app` bundle runs the bundle's `CFBundleExecutable` from `Contents/Info.plist`
(or the binary named after the bundle), started in `/` as LaunchServices does
(`bundle_program`, `:145`, v0.4.0). Under umu (v0.4.1) a native Linux game runs through
`umu-run` in umu's own container (`umu_native_command`, `:274`): `GAMEID=umu-<appid>`,
`PROTONPATH` `umu-scout` for a 32-bit game and `umu-sniper` otherwise,
`STEAM_COMPAT_INSTALL_PATH` the install dir, then the user's `--umu-env` variables. Without
umu and without a Steam Linux Runtime container (`ctx.linux_runtime`), a 32-bit ELF (or a
`#!` script next to a 32-bit ELF in the install root) gets the Steam scout runtime
libraries (`ubuntu12_32/steam-runtime` under any `steam_root_candidates()` root) prepended to
`LD_LIBRARY_PATH`. Its `launch` sends stdout/stderr to the session's log files (set as
`AURELIA_STDOUT_LOG` / `AURELIA_STDERR_LOG` by SpawnProcess) and retries a shebang-less
script through `/bin/sh` on `ENOEXEC`.

### 3.4a ResolveLinuxRuntime (`stages/linux_runtime.rs`, v0.4.1)
- **Reads:** `ctx.launch_info.target`, `ctx.launcher_config` (`linux_runtime`, the game's
  `linux_runtime` choice), `ctx.use_umu`, `ctx.runner`.
- **Does:** Only for a `NativeLinux` target on Linux, and skipped for umu (`skipped`) and
  luxtorpeda (`luxtorpeda`) launches. `linux_runtime::native_pick` (`src/launch/linux_runtime.rs:285`)
  takes the game's fixed choice, else (with `linux_runtime` on) Steam's own pick
  (`steam_native_pick`, `:189`: the user's `CompatToolMapping` in `config/config.vdf`, then
  the SteamPlay manifest app 891390's `app_mappings`, then the game's own appinfo
  `config/app_mappings`, else scout), else the host. For a container pick, `locate_all`
  (`:338`) finds the runtime and what it chains to in every library. A missing runtime the
  user chose explicitly fails with `Runner` (naming `aurelia install <runtime app>`);
  otherwise it only warns and the game runs on the host.
- **Outputs:** `ctx.linux_runtime` (`Located`: runtime, `_v2-entry-point`, scout's chained
  entry point, tool dirs). See [11](Architecture-11-Proton-Runners).

### 3.5 ResolveDllProviders (`stages/resolve_dll_providers.rs`)
- **Reads:** `ctx.app.install_path`, `ctx.launch_info.executable`, `ctx.user_config`
  (nvapi flag, d3d12 policy, custom DXVK/VKD3D paths), `ctx.proton_path`,
  `ctx.launcher_config.steam_library_path`.
- **Does:**
  - Derives exe path + dir from `LaunchInfo::command` (`:28-35`).
  - Resolves the runner path via `crate::core::runner::resolve_runner` and detects bundled
    components via `crate::core::components::detect_runner_components` against the game's
    WINEPREFIX (`wineprefix_for_game`, given the game's `install_path` so a per-game
    prefix is looked up in the game's own library, or `<prefix_dir>/pfx` when the game
    has a custom prefix, §3.6.1) (`:46-69`).
  - **Detects target architecture** from the PE header
    (`crate::core::sysinfo::detect_exe_architecture`) and stores `ctx.target_architecture` +
    `ctx.resolved_executable_path` (`:87-106`).
  - Runs `DllProviderResolver::resolve(...)` → `ctx.dll_resolutions`, one entry per DLL
    (`d3d11`, `dxgi`, `d3d12`, `nvapi`, …) with a chosen `DllProvider`
    (`Runner` / `GameLocal` / `System` / `Custom` / `Internal` / `None`) (`:220-258`).
  - Disables nvapi resolutions if nvapi is off (`:120-129`).
  - **Strict DXVK enforcement:** if `graphics_backend_policy == DXVK` and required
    capabilities are missing, fails with `Environment` (`:133-189`).
- **Outputs:** `ctx.dll_resolutions`, `ctx.target_architecture`,
  `ctx.resolved_executable_path`. Writes `component_scan.json` (`:191-196`).

### 3.6 PreparePrefix: **WINEPREFIX / compatdata setup** (`stages/prepare_prefix.rs`)
- **Reads:** `ctx.runner`, `ctx.app`, `ctx.launch_info`, `ctx.launcher_config`,
  `ctx.user_config` (`use_symlinks_in_prefix`), `ctx.dll_resolutions`.
- **Does:** Builds a `LaunchContext` and calls `runner.prepare_prefix(&runner_ctx)`
  (`:25-29`). Then resolves the game's prefix with `crate::core::paths::wineprefix_for_game`
  (passing the game's `install_path`) and, if symlink mode is on, deploys DLL symlinks
  into it via `crate::core::dll_symlinks::deploy_dll_symlinks`, else cleans them up with
  `cleanup_dll_symlinks` (`:33-77`).
- **The heavy lifting lives in `WineTkgRunner::prepare_prefix`**, which delegates to
  `prepare_prefix` in `src/launch/runners/wine_tkg/prefix.rs` (`:13-64`). It:
  - Derives a `SteamLayout` (`wine_tkg/mod.rs:45-101`: library root, Steam mode, prefix
    mode, compatdata path, game prefix) and `mkdir -p`s the effective game prefix
    (`prefix.rs:23-29`).
  - **Pre-creates the game's `steamapps/compatdata/<appid>`** so Proton's `pfx.lock` open
    does not fail with ENOENT (`prefix.rs:31-38`), a Proton-specific requirement. The compatdata
    dir lives in the **library that holds the game** (`game_library_root`: the library
    derived from the install path when its `appmanifest_<appid>.acf` is there, else the
    configured library and every `libraryfolders.vdf` entry are searched for the
    manifest), not always in the configured `steam_library_path`
    (c60ca8e, df379a2). Since v0.4.0 `SteamLayout::derive` uses `game_prefix_library`: a
    game library that can't hold symlinks (exFAT, FAT) keeps the prefix in the configured
    library when that one can. `game_compat_data_dir` logs a warning when an older prefix
    still sits in the configured library. A per-game custom prefix replaces this directory
    (§3.6.1).
  - If the in-Wine Windows Steam runtime is used (`SteamMode::InWineRuntime`),
    resolves/deploys the master Steam install (Shared vs PerGame prefix mode), **spawns a
    background Windows Steam** under a bare wine and waits for readiness signals
    (`prepare_steam_runtime`, `start_background_steam`, `wait_for_steam_ready`,
    `prefix.rs:67-454`).
  - Writes `steam_appid.txt` into the game working dir (`LaunchInfo::command`'s `cwd`)
    only when the game does not ship one (`crate::core::fsutil::ensure_steam_appid_logged`,
    `prefix.rs:58-61`).

> **umu note:** under umu the same `WineTkgRunner::prepare_prefix` still runs, so
> compatdata pre-creation and the in-Wine Steam runtime logic are not skipped.

#### 3.6.1 Per-game custom prefix (`config game --prefix`)

`aurelia config game <id> --prefix <DIR>` (01365eb) stores `prefix_dir` in the game's
`GameConfig` (`src/core/config.rs:61`, read through `LauncherConfig::prefix_dir(app_id)`,
`:272`). `--no-prefix` goes back to Steam's compatdata folder. `DIR` takes the place of
`steamapps/compatdata/<appid>`, so the Wine prefix is `DIR/pfx`:

- `wineprefix_for_game` (`src/core/paths.rs:59`) returns `DIR/pfx` before looking at the
  Steam runtime policy or prefix mode, and `game_compat_data_dir` (`:99`) returns `DIR`.
- `SteamLayout::derive` (`wine_tkg/mod.rs:56-100`) uses `DIR` as the compatdata path
  (`STEAM_COMPAT_DATA_PATH`) and forces `SteamPrefixMode::PerGame`, so an in-Wine Steam
  runtime is deployed into the custom prefix instead of the shared master prefix.
- `play_game` records the prefix in the `RunningGame` entry, like a compatdata prefix,
  so `aurelia stop` sweeps the Wine processes in it.

`cmd_config_game` (`src/app/commands/config.rs`) makes the directory absolute with
`absolute_prefix_dir`: a relative `DIR` is joined to the caller's working directory
(`crate::app::output::user_path`, the client's cwd when the command runs in a daemon,
10ef582), `.` and `..` components are folded, and an empty value is refused. The same
command only writes `user_apps.json` / `config.json` when the game's entry really changed
(`settle_entry`, b8a1fb0): an entry that is back at its defaults is removed, and clearing
a value that was never set writes nothing.

### 3.7 BuildEnvironment (`stages/build_environment.rs`)
- **Does:** **No-op.** The comment is explicit: "Currently build_env is called
  internally by build_command in Runner" (`build_environment.rs:11-14`). The environment
  is assembled inside `WineTkgRunner::build_env`, invoked from `build_command`.

#### Environment variables assembled (`WineTkgRunner::build_env` → `build_env` in `src/launch/runners/wine_tkg/env.rs`, `:24-114`)

`build_env` calls one helper per block. The lines below are in `wine_tkg/env.rs`.

| Variable | Source / value | Line |
|----------|----------------|------|
| `SteamAppId`, `SteamGameId`, `STEAM_COMPAT_APP_ID` | appid (`insert_game_identity`) | `env.rs:123-125` |
| `WINEPREFIX` | `effective_game_prefix(ctx)` | `:126-129` |
| `STEAM_COMPAT_DATA_PATH` | `<game's library>/steamapps/compatdata/<appid>` (or the master prefix's parent for Shared in-Wine runtime, or the game's custom `prefix_dir`) | `:130-133` |
| `SteamUser`, `SteamAppUser` | from logged-in session | `:136-143` |
| `WINEDLLOVERRIDES` | `build_dll_overrides(...)` + per-DLL native overrides + registry DLL fixups, merged by DLL name (`wine_dll_overrides`) | `:201-285` |
| `WINEDLLPATH` | runner DLL dirs (DXVK/VKD3D/nvapi parents + runner lib/wine) (`insert_wine_dll_paths`) | `:288-396` |
| `WINEPATH` | `C:\Program Files (x86)\Steam` + DLL dirs | `:398-401` |
| `STEAM_COMPAT_CLIENT_INSTALL_PATH` | host Steam (`host_steam_client_path`) / in-Wine Steam / **fake-steam trap** (`expose_steam_client`) | `:405-475` |
| `DISPLAY`, `WAYLAND_DISPLAY`, `XDG_RUNTIME_DIR`, `XAUTHORITY` | forwarded from host (`insert_display_env`) | `:478-497` |
| `__NV_PRIME_RENDER_OFFLOAD`, `__NV_PRIME_RENDER_OFFLOAD_PROVIDER`, `__VK_LAYER_NV_optimus`, `__GLX_VENDOR_LIBRARY_NAME` / `DRI_PRIME` | GPU preference (`insert_gpu_preference`) | `:500-544` |
| registry fixup env + anti-cheat runtime env | `ctx.game_fixups.env` (skipped when the user set the same key) (`apply_env_overrides`) | `:561-589` |
| user `env_variables` | per-game overrides (win last) | `:591-605` |
| `DXVK_HUD`, `VKD3D_DEBUG` | debug toggles when DXVK/VKD3D active | `:608-613` |
| `LD_PRELOAD`, `MANGOHUD`, `MANGOHUD_DLSYM` | when MangoHud requested (`insert_mangohud`) | `:618-648` |
| `WINEDEBUG` | `err+all,warn+module,warn+loaddll` | `:99-102` |
| `WINE_LOG_OUTPUT` | `<config>/logs/wine_<appid>.log` | `:104-111` |

**`WINEDLLOVERRIDES` merging is by DLL name** (a25f77d, 5736d27). The helpers in
`src/core/dll_overrides.rs` parse the string into `names=mode` groups and compare names
case-insensitively without `.dll` (`normalize_dll_name`, `:4`):

- A resolved `GameLocal`, `Custom` (non-symlink) or runner nvapi DLL gets `=n` through
  `merge_dll_overrides` (`:55`), which drops that DLL from any existing group and
  appends the new entry, unless `dll_override_mode` (`:31`) shows it is already native.
- Registry DLL fixups are only appended for a DLL not yet in the string
  (`dll_override_names`, `:46`).
- A `WINEDLLOVERRIDES` in the fixup **env** is applied with `fill_dll_overrides`
  (`:92`): only DLLs not already present are added, computed entries win.
- A user `WINEDLLOVERRIDES` in `env_variables` is merged with `merge_dll_overrides`
  after parsing it with `dll_override_entries` (`:103`): the user wins per DLL, but the
  rest of the computed string is kept instead of being replaced wholesale.
- A `WINEDLLOVERRIDES=...` assignment in the user's launch options is merged the same
  way later, by the `UserLaunchOptions` stage (ea9b2fc, §3.11).

`NativeRunner::build_env` sets only `SteamAppId` + user env (`resolve_components.rs:24-39`).
`LuxtorpedaRunner::build_env` sets the `STEAM_COMPAT_*` quartet (compatdata in the game's
own library via `game_compat_data_dir`) + the fake-steam trap + display vars
(`luxtorpeda.rs:50-81`).

### 3.8 BuildCommand: **final command-line assembly** (`stages/build_command.rs`)
- **Reads:** `ctx.runner` + the same context fields snapshotted into `LaunchContext`.
- **Does:** Builds a `LaunchContext` and calls `runner.build_command(&runner_ctx)`,
  storing the result in `ctx.command_spec` (`build_command.rs:11-21`).
- **The actual assembly for Proton games is `WineTkgRunner::build_command`**
  (`src/launch/runners/wine_tkg/mod.rs:119-218`):
  1. `resolve_proton_required(ctx)` → runtime name (per-game forced version wins,
     else `ctx.proton_path`) (`:125`, `:303-317`).
  2. `crate::core::runner::resolve_runner(proton, library_root)` → on-disk runner path
     (`:126`), then `classify_runner` only logs whether it is Proton, wine-tkg/plain Wine
     or unknown (`:133-153`).
  3. With `ctx.use_umu`, `spec.program` ← `ctx.umu_run` and no wrapper args
     (`:162-173`). Otherwise **`crate::core::runner::build_runner_command(&active_runner)`**
     decides the wrapper (`:174-192`): **this is the `proton run` vs bare `wine`
     decision** (see §4.1).
  4. `spec.cwd` ← game working dir; appends the resolved game executable, then
     `launch_info.arguments`. User `launch_options` are **not** added here any more; the
     `UserLaunchOptions` stage applies them after Preflight (§3.11). The same holds for
     `LuxtorpedaRunner` and `NativeRunner`.
  5. `spec.env = self.build_env(ctx).await?` (`:200`). Under umu it then adds
     `GAMEID=umu-<appid>` (`compat::umu::game_id`, since v0.4.1; umu derives `SteamAppId`
     from it) and `PROTONPATH=<derive_runner_root(runner)>`, then applies the user's
     `play --umu-env` variables over them (`apply_env`) (`:202-215`).

  Resulting command for Proton: **`<proton> run <game.exe> <args…>`**, env per §3.7.
  Under umu: **`<umu-run> <game.exe> <args…>`**. For native: program is the exe directly.
  For luxtorpeda: **`<luxtorpeda> run <game.exe> <args…>`** (`luxtorpeda.rs:83-108`).

### 3.9 PrecacheShaders (`stages/precache_shaders.rs`)
- **Reads:** `launcher_config.shader_precache`, `ctx.resolved_install_dir`,
  `ctx.command_spec`, `ctx.skip_shaders`, `ctx.on_shader_event`.
- **Does:** Linux only, and nothing when the mode is `Off`. It needs
  `steamapps/shadercache/<appid>` (`shaders::shader_cache_dir`) from
  `ctx.resolved_install_dir`, which in the default order is only filled later by
  Preflight, so the stage returns early unless the caller set it. When it runs, it
  creates the cache folders and adds Steam's driver shader-cache variables
  (`shaders::cache_env`) to the spec env where neither the spec nor the process env has
  them, then (unless `--skip-shaders`) replays Steam's Fossilize pipeline databases with
  `shaders::precache` (`fossilize_replay`). Failures are logged and the launch continues
  (`precache_shaders.rs:15-68`).

### 3.10 Preflight (`stages/preflight.rs`)
- **Reads:** `ctx.command_spec` (program, first arg = game exe, cwd, `WINEPREFIX`).
- **Does (each a `PreflightCheck`):** runner binary exists and is a file
  (`:74-94`); game executable exists (for a native target the program itself; otherwise
  `spec.args[0]` when it looks like a path, with an install-dir fallback) (`:96-180`);
  working dir exists & is dir (`:182-227`; since v0.4.0 a missing working dir inside the
  install dir is created, as Steam does); `WINEPREFIX` exists & is dir (`:229-255`);
  runner is executable by unix mode bits (`:257-300`). A native game binary inside the
  install dir that lacks the exec bit gets `chmod +x` instead of failing. First failure →
  typed `LaunchError`. Sets `ctx.resolved_install_dir`, `ctx.executable_exists` and
  `ctx.resolved_executable_path`.
- **Outputs:** writes `preflight_report`. Logs `preflight_success`/`preflight_failure`.

> **umu note:** under umu `spec.program` is the absolute plugin-resolved `umu-run`, so the
> runner-binary check applies to it unchanged. Preflight runs before ApplyLaunchScript,
> so it validates the real runner, not the wrapping script.

### 3.10a ApplyLinuxRuntime (`stages/linux_runtime.rs`, v0.4.1)
- **Reads:** `ctx.linux_runtime`, `ctx.command_spec`, `ctx.launcher_config`,
  `ctx.user_config`, `ctx.steam_enabled`.
- **Does:** Skipped off Linux and for umu launches. A native game uses the
  runtime ResolveLinuxRuntime found. Otherwise `tool_runtime` picks the compat tool: for a
  luxtorpeda launch the folder holding its `toolmanifest.vdf` (`tool_root`, searched upward
  from the entry point), for a spec whose program is a `proton` script its folder; it reads the runtime the build's `toolmanifest.vdf` requires
  (`require_tool_appid`), unless `linux_runtime` is off, the game's choice is `none`, or the
  launch uses the in-Wine Steam runtime (`SteamMode::InWineRuntime`, which needs the master
  prefix); a runtime that isn't installed is skipped with a warning. Proton's `run` verb
  becomes `waitforexitandrun`, since the container exits with Proton. `linux_runtime::wrap`
  (`src/launch/linux_runtime.rs:370`) then rewrites the spec like Steam does:
  `<_v2-entry-point> --verb=waitforexitandrun -- [<scout entry> --] <program> <args…>`,
  and fills `STEAM_COMPAT_APP_ID`, `STEAM_COMPAT_TOOL_PATHS` (the Proton dir and the
  runtime dirs), `STEAM_COMPAT_LIBRARY_PATHS`, `STEAM_COMPAT_INSTALL_PATH` and
  `STEAM_COMPAT_CLIENT_INSTALL_PATH` where the spec doesn't set them already.
- **Outputs:** the wrapped `ctx.command_spec`, a `RuntimeEvent::Applied` for the caller and a
  `linux_runtime_applied` log event. It runs after Preflight, so Preflight still checks the
  real runner, and before UserLaunchOptions and ApplyLaunchScript, so user wrappers and a
  launch script wrap the container command.

### 3.11 UserLaunchOptions (`stages/user_launch_options.rs`)
- **Reads:** `ctx.user_config.launch_options`, `ctx.command_spec`.
- **Does:** `parse_launch_options` splits the line with shell quoting (`split_command_line`;
  single/double quotes and backslash escapes, no expansion). Without `%command%` every word
  is a game argument. With it, leading `NAME=value` words go into `spec.env` (overriding the
  runner's values, except `WINEDLLOVERRIDES`, which `wrap_command` merges into the computed
  string per DLL with `merge_dll_overrides` so the user wins only for the DLLs named,
  ea9b2fc), the other words before `%command%` become wrappers, and words after it
  are appended as game arguments. `-mangohud`/`--mangohud` are dropped from the arguments
  (the Wine runner still reads them to enable MangoHud). `wrap_command` then turns
  `{program: P, args: A}` into `{program: W0, args: [W1…, P, A…, extra…]}`.
- **Fails** with `Validation` for an unparsable line, and with `Dependency` when the first
  wrapper isn't found on `PATH` (the spec's `PATH`, else the process's), before anything is
  spawned.
- **Why here:** after Preflight, so preflight validates the real runner rather than a
  wrapper; before ApplyLaunchScript, so a launch script receives the fully wrapped command.
- The direct Windows spawn path (`SteamClient::resolve_exec_plan`, no pipeline) uses only
  the parsed game arguments and warns that env and wrappers are ignored.

### 3.12 ApplyLaunchScript (`stages/apply_launch_script.rs`)
- **Reads:** `ctx.launch_script_override`, `ctx.disable_launch_script`,
  `launcher_config.game_configs[app].launch_script`, `ctx.command_spec`.
- **Does:** `launch_script::resolve` picks `--script`, then the pinned per-game script,
  then an existing `<script_dir>/<appid>.sh|bat`. With a script `S`, the spec
  `{program: P, args: A}` becomes `{program: S, args: [P, A…]}` (cwd kept), plus
  `AURELIA_APP_ID`, `AURELIA_APP_NAME`, `AURELIA_GAME_DIR`, `AURELIA_LAUNCH_PROGRAM`,
  `AURELIA_LAUNCH_ARGS`. A missing explicit script is a `Validation` error
  (`apply_launch_script.rs:32-118`).

### 3.13 SpawnProcess: **process spawn & tracking** (`stages/spawn_process.rs`)
- **Reads:** `ctx.runner`, `ctx.command_spec`.
- **Does:** For `NativeRunner` sets `AURELIA_STDOUT_LOG`/`AURELIA_STDERR_LOG` to the
  session's log files (`:16-28`). Logs the program/args/env (only when a logger is
  attached), then calls `runner.launch(spec)` and stores the handle in `ctx.child`
  (`:30-75`). On an `io::Error` source, runs `detect_duplicate_instance` and maps via
  `map_io_error` for a friendly lock/duplicate message (`:52-64`). Right after spawn it
  records a `RunningGame` (`compat::running::record_launch`) so `aurelia stop` works
  even while the pipeline's verification is still running. `play_game` refines the
  record later. `aurelia stop` (`SteamClient::stop_game`, `src/steam_client/process.rs:194`)
  then ends the recorded process tree with `compat::proc_admin::kill_process_tree`
  (`src/compat/proc_admin.rs:70`).
- **Fallback path:** if `ctx.runner` is `None`, uses the legacy
  `SteamClient::internal_legacy_launch_adhoc` (`:76-116`).
- Each runner's `launch` (`wine_tkg/mod.rs:220-255`, `luxtorpeda.rs:110-135`,
  `NativeRunner::launch`) builds a `std::process::Command` from the spec, sets cwd/env,
  redirects stdout/stderr (WineTKG sends stderr to `WINE_LOG_OUTPUT`, other output
  through `logging::relay`), and `spawn()`s.
- **Outputs:** `ctx.child`. Tracking/health is then handled post-stage by
  `verify_launch_health` (§1.3).

### 3.14 Finalize (`stages/finalize.rs`)
- **Does:** No-op placeholder (`finalize.rs:11-13`). All summarization happens in
  `run()`'s post-spawn block, not here.

---

## 4. Cross-module interactions

| Concern | Function | Location |
|---------|----------|----------|
| Stage trait + driver | `PipelineStage`, `LaunchPipeline` | `src/launch/pipeline.rs` |
| Context, errors, post-spawn diagnostics, summary | `PipelineContext`, `LaunchError`, `verify_launch_health`, `write_summary_if_possible` | `src/launch/context.rs`, `src/launch/error.rs`, `src/launch/diagnostics/mod.rs`, `src/launch/summary.rs` |
| Runner trait + `CommandSpec` + `LaunchContext` | `Runner`, `CommandSpec`, `LaunchContext` | `src/launch/runners/runner.rs` |
| Proton/Wine runner (also the umu path) | `WineTkgRunner` | `src/launch/runners/wine_tkg/mod.rs` (+ `prefix.rs`, `env.rs`, `steam_mode.rs`) |
| Luxtorpeda runner (external-tool pattern) | `LuxtorpedaRunner` | `src/launch/runners/luxtorpeda.rs` |
| Native runner | `NativeRunner` | `src/launch/stages/resolve_components.rs:14-142` |
| umu-launcher plugin | `ensure_installed`, `installed` | `src/compat/umu.rs`, `src/compat/plugin.rs` |
| **`proton run` vs `wine` wrapper** | `build_runner_command` | `src/core/runner.rs:7-42` |
| Runtime name → on-disk path | `resolve_runner` / `resolve_runner_opt_in` | `src/core/runner.rs:62`, `:106-180` |
| Libraries searched for runners | `runner_library_roots` | `src/core/runner.rs:85` |
| Runner root from binary | `derive_runner_root` | `src/core/runner.rs:497-510` |
| Bundled DXVK/VKD3D/nvapi detection | `detect_runner_components` | `src/core/components.rs:40` |
| WINEDLLOVERRIDES builder / merge | `build_dll_overrides`, `merge_dll_overrides`, `fill_dll_overrides` | `src/core/dll_overrides.rs:125`, `:55`, `:92` |
| DLL symlinks in the prefix | `deploy_dll_symlinks`, `cleanup_dll_symlinks` | `src/core/dll_symlinks.rs:49`, `:147` |
| Per-game WINEPREFIX | `wineprefix_for_game` / `steam_wineprefix_for_game` | `src/core/paths.rs:59`, `:50` |
| Per-game custom prefix | `LauncherConfig::prefix_dir`, `absolute_prefix_dir` | `src/core/config.rs:272`, `src/app/commands/config.rs` |
| Game's own library / compatdata | `game_library_root`, `game_compat_data_dir`, `compat_data_dir` | `src/core/paths.rs:170`, `:99`, `:232` |
| Fake-steam trap / host Steam | `setup_fake_steam_trap`, `host_steam_client_path` | `src/core/steam_host.rs:7`, `:38` |
| Running-game record / stop | `record_launch`, `kill_process_tree` | `src/compat/running.rs:106`, `src/compat/proc_admin.rs:70` |
| Proton install/discovery | `compat_tools_dir`, `list_installed`, `valve_app_id` | `src/compat/proton.rs:178,191,685` |
| Anti-cheat detection / runtime env | `detect`, `runtime_env`, `installed_runtimes` | `src/compat/anticheat.rs` |
| DLL provider resolution | `DllProviderResolver` | `src/launch/dll_provider_resolver.rs` |
| Per-game fixup registry | `game_fixups`, `GameFixups` | `src/launch/fixups.rs` |
| Shader pre-cache | `shader_cache_dir`, `cache_env`, `precache` | `src/launch/shaders.rs` |
| Launch scripts | `resolve`, `template` | `src/launch/launch_script.rs` |
| Game handle (child or elevated) | `GameProcess`, `needs_elevation` | `src/launch/game_process.rs` |
| Pipeline invocation (builds `PipelineContext`) | `SteamClient::spawn_game_process` | `src/steam_client/process.rs:666-718` |
| Master-Steam install (separate flow) | `install_master_steam` | `src/launch/mod.rs:58+` |

### 4.1 `build_runner_command`: the wrapper decision (`src/core/runner.rs:7-42`)
Given a runner path it:
1. If a directory, looks for `proton`, then `bin/wine`, then `bin/wine64`.
2. If the resolved file is named **`proton`** → returns `Command::new(proton).arg("run")`
   (i.e. the `proton run` wrapper, `:23-27`).
3. If named **`wine`/`wine64`** → returns a bare `Command::new(wine)` (`:28-30`).
4. Else returns the binary directly if it is a file, otherwise errors.

umu does not go through this function: `WineTkgRunner::build_command` skips it when
`use_umu` is set and uses `umu-run` as the program instead.

### 4.2 Runner lookup across libraries (f11db66)
`resolve_runner_opt_in` returns an absolute or existing path as is. Otherwise it searches,
in order: the configured library's `steamapps/common` and `compatibilitytools.d`, the
`steamapps/common` of every other library (`runner_library_roots`: the configured library,
each detected Steam root, and every path in their `steamapps/libraryfolders.vdf` /
`config/libraryfolders.vdf`, deduplicated by canonical path), each Steam root's
`compatibilitytools.d`, `compat_tools_dir()`, and Lutris' wine runners. An exact
directory-name match wins, then a normalized fuzzy match (`experimental` →
`Proton - Experimental`). So a Proton installed in a second Steam library resolves without
pointing `--proton` at it.

---

## 5. How the final command line differs per runner

| Runner | `program` | `args` (head) | Env highlights |
|--------|-----------|---------------|----------------|
| `NativeRunner` | game exe (macOS: the bundle's `CFBundleExecutable`) | game args | `SteamAppId`, user env, scout `LD_LIBRARY_PATH` for 32-bit without a container |
| `NativeRunner` + umu (v0.4.1) | `<umu-run>` | game exe + args | `SteamAppId`, user env, `GAMEID=umu-<appid>`, `PROTONPATH=umu-scout\|umu-sniper`, `STEAM_COMPAT_INSTALL_PATH`, `--umu-env` |
| `WineTkgRunner` (Proton) | `<proton>` (or `wine`) | `run` + game exe + args (`run` only if proton) | full `STEAM_COMPAT_*`, `WINEPREFIX`, `WINEDLLOVERRIDES`, `WINEDLLPATH`, … |
| `WineTkgRunner` + umu | `<umu-run>` | game exe + args (no `run`) | same as above, plus `GAMEID=umu-<appid>`, `PROTONPATH`, `--umu-env` |
| `LuxtorpedaRunner` | `<luxtorpeda>` | `run` + game exe + args | `STEAM_COMPAT_*` quartet + trap |

Since v0.4.1 ApplyLinuxRuntime (§3.10a) first wraps a `NativeRunner`, Proton or luxtorpeda spec
(not a umu one) in the Steam Linux Runtime: `program` becomes the runtime's
`_v2-entry-point` and the args `--verb=waitforexitandrun -- <program> <args…>`, with Proton's or
luxtorpeda's `run` turned into `waitforexitandrun`. A launch script (§3.12) then replaces `program` with
the script and shifts the original program into `args[0]`.

---

## 6. Who builds the context

The pipeline is invoked by `SteamClient::spawn_game_process`
(`src/steam_client/process.rs:666-718`): it constructs `PipelineContext::new(app_id)`,
populates `app`, `launch_info`, `launcher_config`, `user_config`, `proton_path`,
`force_native_engine`, `force_umu`, `umu_request`, `launch_script_override`,
`disable_launch_script`, `steam_enabled`, `skip_shaders`, `on_shader_event`,
`on_runtime_event`, attaches a `LaunchSession` +
`EventLogger`, then runs `LaunchPipeline::with_default_stages()` and returns `ctx.child`.
**Any new context field must be set here.**

`play_game` (`src/steam_client/launch.rs`) calls it for every non-Windows-native launch,
wraps the returned `Child` into a `GameProcess`, and before that, for a Proton launch with
`anticheat_auto_install` on, runs `ensure_anticheat_runtimes` (§3.3), and with
`linux_runtime_auto_install` on, `ensure_linux_runtime` (see
[05](Architecture-05-Steam-Library-Launch)).

### 6.1 The Windows-native path and elevated retry

On Windows (or with `--windows`), `play_game` calls `spawn_windows_native`
(`process.rs:581-629`) instead of the pipeline. It resolves the exe, args and working dir
(`resolve_exec_plan`), writes `steam_appid.txt` only if absent, sets `SteamAppId` + user
env and spawns the exe. If the spawn fails with `ERROR_ELEVATION_REQUIRED` (740,
`game_process::needs_elevation`), the game's manifest demands administrator rights (for
example games that install a kernel anti-cheat driver), and `spawn_windows_elevated`
(`process.rs:633-664`) retries the way Steam does (828b341): it calls
`game_process::elevated::spawn`, which runs `ShellExecuteExW` with the `runas` verb (the
UAC prompt) on a blocking task, quoting the args with `windows_command_line` (MSVC CRT
rules). A declined prompt surfaces as "administrator prompt was declined". The elevated
process does not inherit `SteamAppId` or the per-game env (a warning says so), so the game
relies on `steam_appid.txt`.

Both paths return a `crate::launch::game_process::GameProcess`
(`src/launch/game_process.rs`): `Child(std::process::Child)` or, on Windows,
`Elevated(ElevatedProcess)` (an owned process handle, waited on with
`WaitForSingleObject` + `GetExitCodeProcess`). `play_game` uses only its `id()` and
`wait()`, so the `RunningGame` record and the post-game cloud sync work the same for an
elevated game.

---

## 7. umu wiring

`umu-launcher` exposes `umu-run`, which itself wraps Proton (`PROTONPATH`), manages the
prefix/compatdata, and provides the Steam Linux Runtime container. Aurelia integrates it as
an optional, downloaded plugin (or, since v0.4.1, an external `umu-run` named with
`play --umu-run`) that wraps the normal Proton path and, since v0.4.1, native Linux games:

1. **Selection: `ResolveComponentsStage::execute`** (`resolve_components.rs:385-445`).
   `wants_umu` decides (`--umu`, a set `umu_request`, or a game pinned to `umu`),
   `compat::umu::ensure_installed` resolves the binary, and
   `ctx.use_umu` / `ctx.umu_run` are threaded into `LaunchContext`. The runner stays
   `WineTkgRunner`.
2. **Command: `WineTkgRunner::build_command`** (`wine_tkg/mod.rs:162-173`). `umu-run` is the
   program and the game exe is `args[0]`, with **no `run` sub-command**.
3. **Environment: `WineTkgRunner::build_command`** (`wine_tkg/mod.rs:202-215`) adds
   `GAMEID` (`umu-<appid>` since v0.4.1) and `PROTONPATH` (the runner root of the resolved
   Proton) on top of the normal `build_env` output, then the user's `--umu-env` variables, so `WINEPREFIX`, `STEAM_COMPAT_*`,
   `WINEDLLOVERRIDES`, `WINEDLLPATH`, display, GPU and MangoHud variables are the same as
   for a direct Proton launch.

Proton-specific behaviour that still runs under umu: compatdata pre-creation and the
in-Wine Steam runtime in `prepare_prefix`, Aurelia's DLL resolution, symlink deployment
and `WINEDLLOVERRIDES`/`WINEDLLPATH` injection, and the `STEAM_COMPAT_CLIENT_INSTALL_PATH`
host-bridge / fake-trap logic. A native Linux game under umu runs through
`umu_native_command` (§3.4) in umu's `umu-scout` / `umu-sniper` container instead.
ApplyLinuxRuntime leaves umu launches alone, so the container is always umu's. Details and
limitations: [17](Architecture-17-umu-Runner).
