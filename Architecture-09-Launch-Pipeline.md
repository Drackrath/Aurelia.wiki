# 09. The Staged Launch Pipeline

The launch pipeline is the heart of Aurelia. It transforms a request to "play app `N`"
into a spawned game process by running an ordered list of **stages**, each of which reads
from and mutates a single shared **`PipelineContext`** object. This subsystem is where
runner selection (native / Wine-TKG / luxtorpeda), prefix setup, environment assembly,
and the final command line are produced, and therefore is the exact place a future
`umu-launcher` integration must slot in.

> **umu reader's summary:** the command line and environment are *not* assembled in the
> pipeline stages themselves. They are assembled inside the **runner** the stages select
> (`WineTkgRunner` for Windows/Proton games). The stages `BuildEnvironment` and
> `BuildCommand` are thin delegators. To add umu you either add a new `Runner` impl, or
> generalize `WineTkgRunner::build_command` + `crate::utils::build_runner_command`. See
> [§7 umu integration notes](#7-umu-integration-notes).

---

## 1. Pipeline architecture

### 1.1 The stage trait

Every stage implements `PipelineStage`
(`src/launch/pipeline.rs:349-353`):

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

`LaunchPipeline` (`src/launch/pipeline.rs:355-358`) holds an ordered
`Vec<Box<dyn PipelineStage>>` plus a `Vec<Box<dyn LaunchValidator>>`. Stages are appended
with `add_stage` and run **in insertion order**.

`LaunchPipeline::with_default_stages()` (`src/launch/pipeline.rs:482-499`) wires the
canonical pipeline. The order is load-bearing:

```
ResolveGame ─▶ ResolveProfile ─▶ ResolveComponents ─▶ ResolveDllProviders
     │              │                    │                     │
 (app present?) (launch_info?)   (pick Runner impl)   (DXVK/VKD3D/nvapi providers,
                                                       arch detection, strict policy)
                                                              │
                                                              ▼
PreparePrefix ─▶ BuildEnvironment ─▶ BuildCommand ─▶ Preflight ─▶ SpawnProcess ─▶ Finalize
    │                  │                  │              │             │             │
 (WINEPREFIX/    (no-op; env is    (runner.build_   (validate    (runner.launch  (no-op)
  compatdata,     built inside      command →        binary,      → ctx.child)
  bg Steam,       BuildCommand)     ctx.command_     exe, cwd,
  symlinks)                         spec)            prefix)
```

Two default validators are registered (`src/launch/pipeline.rs:495-496`):
`OverrideConflictValidator` and `LaunchInvariantValidator`.

### 1.3 Execution flow (`LaunchPipeline::run`, `src/launch/pipeline.rs:501-674`)

1. `populate_expected_graphics_stack(ctx)` records the *requested* backend/d3d12/nvapi from
   `user_config` (`src/launch/pipeline.rs:731-742`).
2. Validators run once **before** any stage (`:531-533`).
3. Each stage runs in order. Per stage: a `stage_start` log, timed `execute`, then either
   a `stage_success` log or, on `Err`, a `stage_failure` + `launch_end` log, a summary
   write, and **immediate short-circuit** returning `PipelineError { stage_name, inner }`
   (`:535-576`). The first failing stage aborts the whole pipeline.
4. After all stages succeed, post-spawn work runs (these are **not** stages):
   - `verify_launch_health`: sleeps 2 s, polls `ctx.child.try_wait()`, sets
     `ctx.verification.status` to `verified` / `failed_after_spawn` / `uncertain`
     (`:361-391`).
   - `record_dll_provider_diagnostics`, `populate_effective_graphics_stack`,
     `scan_logs_for_graphics_evidence` (scans the Wine log for DXVK/VKD3D evidence),
     a second validator pass, policy-satisfaction grading, `classify_early_exit`,
     `check_prefix_health`, and `write_summary_if_possible` (`:597-661`).

### 1.4 Error handling

| Type | Location | Role |
|------|----------|------|
| `LaunchErrorKind` | `pipeline.rs:150-191` | Enum: `Validation`, `Environment`, `Permission`, `Runner`, `GameData`, `Process`, `Dependency`, `Unknown`. Each has a `remediation_hint()`. |
| `LaunchError` | `pipeline.rs:193-228` | `{ kind, message, context: HashMap, source: Option<anyhow::Error> }`. Builder methods `with_context`, `with_source`. |
| `PipelineError` | `pipeline.rs:335-347` | Wraps a `LaunchError` with the `stage_name` that produced it. This is what `run()` returns. |
| `map_anyhow_error` / `map_io_error` | `pipeline.rs:230-292` | Classify raw errors into a `LaunchErrorKind`. `map_io_error` also folds in `DuplicateInstanceInfo` (lockfile / pid detection, `:303-333`). |

---

## 2. The context / state struct (`PipelineContext`)

`PipelineContext` (`src/launch/pipeline.rs:75-103`) is the single object threaded through
every stage. **Any new umu data must be added here** and populated by the caller (see §6).

| Field | Type | Set by | Purpose |
|-------|------|--------|---------|
| `app_id` | `u32` | caller (`PipelineContext::new`) | Steam appid |
| `app` | `Option<LibraryGame>` | caller | Game metadata incl. `install_path` |
| `launch_info` | `Option<LaunchInfo>` | caller | Selected launch profile: `executable`, `arguments`, `workingdir`, `target` |
| `launcher_config` | `Option<LauncherConfig>` | caller | Global settings (library path, prefix mode, luxtorpeda toggle, per-game `game_configs`) |
| `user_config` | `Option<UserAppConfig>` | caller | Per-game config (graphics layers, env vars, launch options, steam runtime policy) |
| `proton_path` | `Option<String>` | caller | Proton/Wine runtime name or path |
| `force_native_engine` | `bool` | caller | `--native-engine` one-off → force luxtorpeda |
| `steam_enabled` | `bool` | caller | Real Steam integration vs. fake-steam trap |
| `resolved_install_dir` | `Option<PathBuf>` | Preflight | Diagnostics |
| `resolved_executable_path` | `Option<PathBuf>` | ResolveDllProviders / Preflight | Final exe path |
| `executable_exists` | `bool` | Preflight | Existence check result |
| `target_architecture` | `ExecutableArchitecture` | ResolveDllProviders | PE-header arch (drives DLL resolution) |
| `runner` | `Option<Box<dyn Runner>>` | **ResolveComponents** | Selected runner impl: **central to umu** |
| `command_spec` | `Option<CommandSpec>` | **BuildCommand** | Final `{program, args, cwd, env}`: **central to umu** |
| `child` | `Option<std::process::Child>` | SpawnProcess | Spawned process handle |
| `session` | `Option<LaunchSession>` | caller | Log/artifact directory |
| `logger` | `Option<EventLogger>` | caller | Structured event logging |
| `warnings` | `Vec<CompatibilityWarning>` | various | Non-fatal warnings |
| `graphics_stack` | `GraphicsStackInfo` | pipeline + stages | Requested/effective backend, DLL providers, runtime evidence |
| `dll_resolutions` | `Vec<DllResolution>` | ResolveDllProviders | Per-DLL chosen provider + path |
| `verification` | `LaunchVerification` | runner + pipeline | Post-spawn health, Steam-runtime milestones, prefix diagnostics |

### 2.1 `CommandSpec`: the produced artifact

`CommandSpec` (`src/infra/runners/trait.rs:24-30`):

```rust
pub struct CommandSpec {
    pub program: PathBuf,            // the binary actually exec'd (proton/wine/luxtorpeda/native exe)
    pub args: Vec<String>,           // ["run", "<game.exe>", ...launch args]
    pub cwd: Option<PathBuf>,        // game working dir
    pub env: HashMap<String, String>,// full environment (see §3.4)
}
```

### 2.2 `LaunchContext`: the runner-facing snapshot

When a stage needs to call into a runner, it builds a **`LaunchContext`**
(`src/infra/runners/trait.rs:7-22`), a *clone-based snapshot* of the relevant
`PipelineContext` fields, plus a raw `verification_ptr: *mut LaunchVerification` that lets
the runner write diagnostics back into the context (an explicit `unsafe` HACK noted in the
code). It is built in `PreparePrefix` (`prepare_prefix.rs:18-28`) and `BuildCommand`
(`build_command.rs:14-24`).

---

## 3. Stage-by-stage reference

### 3.1 ResolveGame (`stages/resolve_game.rs`)
- **Reads:** `ctx.app`.
- **Does:** Fails with `Validation` if `ctx.app` is `None`. Otherwise no-op (a placeholder
  for future app resolution from `app_id` alone, `resolve_game.rs:10-15`).
- **Outputs:** nothing (gate only).

### 3.2 ResolveProfile (`stages/resolve_profile.rs`)
- **Reads:** `ctx.launch_info`.
- **Does:** Fails with `Validation` if `ctx.launch_info` is `None` (`:10-13`). Gate only.

### 3.3 ResolveComponents: **runner selection** (`stages/resolve_components.rs`)
This is where the runner abstraction is chosen and stored in `ctx.runner`
(`resolve_components.rs:60-86`). Selection logic (only runs if `ctx.runner.is_none()`):

1. **Luxtorpeda** (Linux only): if `wants_luxtorpeda(ctx)`, i.e. `force_native_engine`
   is set, **or** the game is pinned to `GameRunner::Luxtorpeda` while
   `luxtorpeda_enabled` (`:47-58`), set `ctx.runner = LuxtorpedaRunner` and return.
2. Otherwise branch on `ctx.launch_info.target` (`:79-82`):
   - `LaunchTarget::NativeLinux` → `NativeRunner` (defined inline, `:10-43`).
   - `LaunchTarget::WindowsProton` → **`WineTkgRunner`** (the Proton/Wine path).

> **umu hook #1.** This is the branch point. A `umu`-backed runner (or a flag routing
> `WindowsProton` through umu) is selected here. `NativeRunner` runs the exe directly.
> `WineTkgRunner` is the Proton path. `LuxtorpedaRunner` shows the closest existing pattern
> for an external-tool runner (`luxtorpeda run <exe>`), the same shape as `umu-run`.

### 3.4 ResolveDllProviders (`stages/resolve_dll_providers.rs`)
- **Reads:** `ctx.app.install_path`, `ctx.launch_info.executable`, `ctx.user_config`
  (nvapi flag, d3d12 policy, custom DXVK/VKD3D paths), `ctx.proton_path`,
  `ctx.launcher_config.steam_library_path`.
- **Does:**
  - Derives exe path + dir (`exe_paths_from`, `:11-23`).
  - Resolves the runner path via `crate::utils::resolve_runner` and detects bundled
    components via `crate::utils::detect_runner_components` against the game's WINEPREFIX
    (`:45-60`).
  - **Detects target architecture** from the PE header
    (`crate::utils::detect_exe_architecture`) and stores `ctx.target_architecture` +
    `ctx.resolved_executable_path` (`:74-86`).
  - Runs `DllProviderResolver::resolve(...)` → `ctx.dll_resolutions`, one entry per DLL
    (`d3d11`, `dxgi`, `d3d12`, `nvapi`, …) with a chosen `DllProvider`
    (`Runner` / `GameLocal` / `System` / `Custom` / `Internal` / `None`) (`:88-109`).
  - Disables nvapi resolutions if nvapi is off (`:99-107`).
  - **Strict DXVK enforcement:** if `graphics_backend_policy == DXVK` and required
    capabilities are missing, fails with `Environment` (`:112-160`).
- **Outputs:** `ctx.dll_resolutions`, `ctx.target_architecture`,
  `ctx.resolved_executable_path`. Writes `component_scan.json`.

### 3.5 PreparePrefix: **WINEPREFIX / compatdata setup** (`stages/prepare_prefix.rs`)
- **Reads:** `ctx.runner`, `ctx.app`, `ctx.launch_info`, `ctx.launcher_config`,
  `ctx.user_config` (`use_symlinks_in_prefix`), `ctx.dll_resolutions`.
- **Does:** Builds a `LaunchContext` and calls `runner.prepare_prefix(&runner_ctx)`
  (`:18-29`). Then, if symlink mode is on, deploys DLL symlinks into the prefix via
  `crate::utils::deploy_dll_symlinks` (else cleans them up) (`:42-57`).
- **The heavy lifting lives in `WineTkgRunner::prepare_prefix`**
  (`src/infra/runners/wine_tkg.rs:14-327`), which:
  - Computes `effective_game_prefix` and `mkdir -p`s it (`:22-24`).
  - **Pre-creates `…/steamapps/compatdata/<appid>`** so Proton's `pfx.lock` open does not
    fail with ENOENT (`:32-37`), a Proton-specific requirement.
  - If the Windows Steam runtime is enabled, resolves/deploys the master Steam install
    (Shared vs PerGame prefix mode), **spawns a background Windows Steam** through the same
    runner and waits up to 8 s for readiness signals (`:43-317`).
  - Writes `steam_appid.txt` into the game working dir (`:319-324`).

> **umu note:** umu manages its own prefix and compatdata via the host's Proton/`umu-run`.
> The compatdata pre-creation and background-Steam logic here are Proton-specific and would
> largely be replaced/short-circuited when umu owns prefix setup.

### 3.6 BuildEnvironment (`stages/build_environment.rs`)
- **Does:** **No-op.** The comment is explicit: "Currently `build_env` is called
  internally by `build_command` in Runner" (`build_environment.rs:9-12`). The environment
  is assembled inside `WineTkgRunner::build_env`, invoked from `build_command`.

> **umu hook #2 (environment).** This empty stage is the natural seam if environment
> assembly is ever lifted out of the runner. Today, the env that umu cares about
> (`WINEPREFIX`, `STEAM_COMPAT_*`, `PROTONPATH`-equivalents) is built in
> `WineTkgRunner::build_env` (`wine_tkg.rs:329-732`).

#### Environment variables assembled (`WineTkgRunner::build_env`)

| Variable | Source / value | Line |
|----------|----------------|------|
| `SteamAppId`, `SteamGameId`, `STEAM_COMPAT_APP_ID` | appid | `wine_tkg.rs:341-343` |
| `WINEPREFIX` | `effective_game_prefix(ctx)` | `:344` |
| `STEAM_COMPAT_DATA_PATH` | `<library>/steamapps/compatdata/<appid>` | `:345` |
| `SteamUser`, `SteamAppUser` | from logged-in session | `:348-355` |
| `WINEDLLOVERRIDES` | `build_dll_overrides(...)` + per-DLL native overrides | `:413-447` |
| `WINEDLLPATH` | runner DLL dirs (DXVK/VKD3D/nvapi parents + runner lib/wine) | `:457-551` |
| `WINEPATH` | `C:\Program Files (x86)\Steam` + DLL dirs | `:554-556` |
| `STEAM_COMPAT_CLIENT_INSTALL_PATH` | host Steam (`host_steam_client_path`) / master Steam / **fake-steam trap** | `:560-633` |
| `DISPLAY`, `WAYLAND_DISPLAY`, `XDG_RUNTIME_DIR`, `XAUTHORITY` | forwarded from host | `:635-652` |
| `__NV_PRIME_RENDER_OFFLOAD`, `__NV_PRIME_RENDER_OFFLOAD_PROVIDER`, `__VK_LAYER_NV_optimus`, `__GLX_VENDOR_LIBRARY_NAME` / `DRI_PRIME` | GPU preference | `:654-679` |
| user `env_variables` | per-game overrides (win last) | `:681-684` |
| `DXVK_HUD`, `VKD3D_DEBUG` | debug toggles when DXVK/VKD3D active | `:687-692` |
| `LD_PRELOAD`, `MANGOHUD`, `MANGOHUD_DLSYM` | when MangoHud requested | `:695-721` |
| `WINEDEBUG` | `err+all,warn+module,warn+loaddll` | `:723` |
| `WINE_LOG_OUTPUT` | `<config>/logs/wine_<appid>.log` | `:725-729` |

`NativeRunner::build_env` sets only `SteamAppId` + user env (`resolve_components.rs:16-23`).
`LuxtorpedaRunner::build_env` sets the `STEAM_COMPAT_*` quartet + the fake-steam trap +
display vars (`luxtorpeda.rs:48-89`).

### 3.7 BuildCommand: **final command-line assembly** (`stages/build_command.rs`)
- **Reads:** `ctx.runner` + the same context fields snapshotted into `LaunchContext`.
- **Does:** Builds a `LaunchContext` and calls `runner.build_command(&runner_ctx)`,
  storing the result in `ctx.command_spec` (`build_command.rs:12-27`).
- **The actual assembly for Proton games is `WineTkgRunner::build_command`**
  (`wine_tkg.rs:734-768`):
  1. `resolve_proton_required(ctx)` → runtime name (per-game forced version wins,
     else `ctx.proton_path`) (`:737`, `:856-864`).
  2. `crate::utils::resolve_runner(proton, library_root)` → on-disk runner path (`:738`).
  3. **`crate::utils::build_runner_command(&active_runner)`** decides the wrapper
     (`:743-746`): **this is the `proton run` vs bare `wine` decision** (see §5).
  4. `spec.program` ← wrapper program, and `spec.args` ← wrapper args (e.g. `["run"]`).
  5. Appends the resolved game executable, then `launch_info.arguments`, then user
     `launch_options` (`:748-763`).
  6. `spec.env = self.build_env(ctx).await?` (`:765`).

  Resulting command for Proton: **`<proton> run <game.exe> <args…>`**, env per §3.6.
  For native: program is the exe directly. For luxtorpeda:
  **`<luxtorpeda> run <game.exe> <args…>`** (`luxtorpeda.rs:91-124`).

> **umu hook #3 (command: the single most important point).** To launch via umu the
> produced `CommandSpec` must become **`umu-run <game.exe> <args…>`** with
> `PROTONPATH`/`GAMEID`/`STORE` in the env. The cleanest insertion is either:
> (a) a new `Runner` whose `build_command` produces that spec, selected in §3.3, or
> (b) generalizing `build_runner_command` (§5) to emit `umu-run` instead of `proton run`.

### 3.8 Preflight (`stages/preflight.rs`)
- **Reads:** `ctx.command_spec` (program, first arg = game exe, cwd, `WINEPREFIX`).
- **Does (each a `PreflightCheck`):** runner binary exists/is-file/is-executable
  (unix mode bits), game executable exists (with install-dir fallback,
  `:73-99`), working dir exists & is dir, and `WINEPREFIX` exists & is dir
  (`:42-167`). First failure → typed `LaunchError`. Sets `ctx.executable_exists` and
  `ctx.resolved_executable_path`.
- **Outputs:** writes `preflight_report`. Logs `preflight_success`/`preflight_failure`.

> **umu note:** Preflight checks `spec.program` exists and is an executable *file*. For
> `umu-run` resolved from `$PATH`, `spec.program` must be an absolute path or this check
> needs generalizing. It also checks `WINEPREFIX`, which umu may not set pre-spawn.

### 3.9 SpawnProcess: **process spawn & tracking** (`stages/spawn_process.rs`)
- **Reads:** `ctx.runner`, `ctx.command_spec`.
- **Does:** Logs the program/args/env, then calls `runner.launch(spec)` and stores the
  handle in `ctx.child` (`:10-32`). On `io::Error`, runs `detect_duplicate_instance` and
  maps via `map_io_error` for a friendly lock/duplicate message (`:22-30`).
- **Fallback path:** if `ctx.runner` is `None`, uses the legacy
  `SteamClient::internal_legacy_launch_adhoc` (`:33-57`, marked TODO/legacy).
- Each runner's `launch` (`wine_tkg.rs:770-802`, `luxtorpeda.rs:126-147`,
  `NativeRunner::launch`) builds a `std::process::Command` from the spec, sets cwd/env,
  redirects stdout/stderr (WineTKG sends stderr to `WINE_LOG_OUTPUT`), and `spawn()`s.
- **Outputs:** `ctx.child`. Tracking/health is then handled post-stage by
  `verify_launch_health` (§1.3).

### 3.10 Finalize (`stages/finalize.rs`)
- **Does:** No-op placeholder (`finalize.rs:9-11`). All summarization happens in
  `run()`'s post-spawn block, not here.

---

## 4. Cross-module interactions

| Concern | Function | Location |
|---------|----------|----------|
| Runner trait + `CommandSpec` + `LaunchContext` | `Runner`, `CommandSpec`, `LaunchContext` | `src/infra/runners/trait.rs` |
| Proton/Wine runner | `WineTkgRunner` | `src/infra/runners/wine_tkg.rs` |
| Luxtorpeda runner (external-tool pattern) | `LuxtorpedaRunner` | `src/infra/runners/luxtorpeda.rs` |
| Native runner | `NativeRunner` | `src/launch/stages/resolve_components.rs:10-43` |
| **`proton run` vs `wine` wrapper** | `build_runner_command` | `src/utils.rs:6-38` |
| Runtime name → on-disk path | `resolve_runner` | `src/utils.rs:58-119` |
| Runner root from binary | `derive_runner_root` | `src/utils.rs:272-285` |
| Bundled DXVK/VKD3D/nvapi detection | `detect_runner_components` | `src/utils.rs:287+` |
| WINEDLLOVERRIDES builder | `build_dll_overrides` | `src/utils.rs:771+` |
| Per-game WINEPREFIX | `steam_wineprefix_for_game` | `src/utils.rs:1225+` |
| Fake-steam trap / host Steam | `setup_fake_steam_trap`, `host_steam_client_path` | `src/utils.rs:135`, `:166` |
| Proton install/discovery | `compat_tools_dir`, `list_installed`, `valve_app_id` | `src/proton.rs:85,99,419` |
| DLL provider resolution | `DllProviderResolver` | `src/launch/dll_provider_resolver.rs` |
| Pipeline invocation (builds `PipelineContext`) | `SteamClient::internal_launch_via_pipeline` (sets `app`, `launch_info`, `proton_path`, `force_native_engine`, `steam_enabled`, `session`, `logger`) | `src/steam_client/process.rs:358-379` |
| Master-Steam install (separate flow) | `install_master_steam` | `src/launch/mod.rs:14-72` |

### 4.1 `build_runner_command`: the wrapper decision (`src/utils.rs:6-38`)
This is the most umu-relevant cross-module function. Given a runner path it:
1. If a directory, looks for `proton`, then `bin/wine`, then `bin/wine64`.
2. If the resolved file is named **`proton`** → returns `Command::new(proton).arg("run")`
   (i.e. the `proton run` wrapper).
3. If named **`wine`/`wine64`** → returns a bare `Command::new(wine)`.
4. Else returns the binary directly, otherwise errors.

There is **no `umu-run` case today**. Adding one here (or substituting `program`/`args`
on the produced `CommandSpec`) is the minimal-surface way to route through umu.

---

## 5. How the final command line differs per runner

| Runner | `program` | `args` (head) | Env highlights |
|--------|-----------|---------------|----------------|
| `NativeRunner` | game exe | game args | `SteamAppId`, user env |
| `WineTkgRunner` (Proton) | `<proton>` (or `wine`) | `run` + game exe + args (`run` only if proton) | full `STEAM_COMPAT_*`, `WINEPREFIX`, `WINEDLLOVERRIDES`, `WINEDLLPATH`, … |
| `LuxtorpedaRunner` | `<luxtorpeda>` | `run` + game exe + args | `STEAM_COMPAT_*` quartet + trap |
| **umu (target)** | `umu-run` | game exe + args (no `run`) | `WINEPREFIX`/`GAMEID`/`STORE`/`PROTONPATH` |

---

## 6. Who builds the context

The pipeline is invoked by `SteamClient::internal_launch_via_pipeline`
(`src/steam_client/process.rs:355-379`): it constructs `PipelineContext::new(app_id)`,
populates `app`, `launch_info`, `launcher_config`, `user_config`, `proton_path`,
`force_native_engine`, `steam_enabled`, attaches a `LaunchSession` + `EventLogger`, then
runs `LaunchPipeline::with_default_stages()`. **Any new umu context field must be set
here.**

---

## 7. umu integration notes

`umu-launcher` exposes `umu-run`, which itself wraps Proton (`PROTONPATH`), manages the
prefix/compatdata, and provides the Steam Linux Runtime sniper container. Mapping that onto
this pipeline:

### 7.1 Exact slot-in points
1. **Runner selection: `ResolveComponentsStage::execute`**
   (`src/launch/stages/resolve_components.rs:60-86`). Add a `UmuRunner` branch (e.g. when a
   `GameRunner::Umu` config value is set, or a global "prefer umu" toggle), mirroring how
   `LuxtorpedaRunner` is selected. This is the single decision point.

2. **Command assembly: `WineTkgRunner::build_command`**
   (`src/infra/runners/wine_tkg.rs:734-768`) **and** `build_runner_command`
   (`src/utils.rs:6-38`). The produced `CommandSpec.program`/`args` must become
   `umu-run <game.exe> <args…>` (note: **no `run` sub-command** like Proton uses). Cleanest
   as a dedicated `UmuRunner::build_command`. Alternatively add an `umu-run` case to
   `build_runner_command`.

3. **Environment: `WineTkgRunner::build_env`**
   (`src/infra/runners/wine_tkg.rs:329-732`). umu reads `WINEPREFIX`,
   `STEAM_COMPAT_DATA_PATH`, and crucially **`PROTONPATH`** (which Proton to wrap),
   **`GAMEID`** (required, use the Steam appid), and **`STORE`** (e.g. `steam`/`egs`/`none`).
   These must be added to the assembled env. Most existing vars (`SteamAppId`,
   `STEAM_COMPAT_*`, display forwarding, MangoHud, GPU offload) carry over unchanged.

### 7.2 Proton-specific assumptions to generalize
- **`proton run` wrapper** (`utils.rs:22-25`): hard-codes the `run` sub-command for any
  `proton` binary. umu does not take `run`. Generalize the wrapper selection.
- **compatdata pre-creation + `pfx.lock` workaround** (`wine_tkg.rs:32-37`): exists because
  Aurelia drives raw Proton. umu manages compatdata itself, so this should be skipped/owned
  by umu.
- **Background Windows-Steam spawning** (`wine_tkg.rs:43-317`): a heavyweight,
  Proton/Wine-specific Steam-in-prefix mechanism. umu + SLR provide their own runtime, so
  this path should be bypassed for umu launches.
- **`WINEDLLPATH`/`WINEDLLOVERRIDES` injection** for runner-bundled DXVK/VKD3D
  (`wine_tkg.rs:413-556`): umu/Proton ship and select their own DXVK/VKD3D, so Aurelia's
  manual DLL-path plumbing may conflict and should be made conditional.
- **`STEAM_COMPAT_CLIENT_INSTALL_PATH` / fake-steam trap** (`wine_tkg.rs:560-633`): keep,
  but ensure it cooperates with umu's expectations rather than the raw-Proton trap.
- **Preflight runner-binary check** (`preflight.rs:42-167`): expects `spec.program` to be an
  existing executable *file*. A `$PATH`-resolved `umu-run` needs an absolute path or a
  relaxed check. The `WINEPREFIX` existence check may also not apply pre-spawn under umu.
- **`forced_proton` / `resolve_proton_required`** (`wine_tkg.rs:737,845-864`): the resolved
  Proton becomes umu's `PROTONPATH` rather than the directly-executed program.

### 7.3 Lowest-risk path
Add a `UmuRunner: Runner` in `src/infra/runners/`, select it in `ResolveComponentsStage`,
and have its `build_command`/`build_env` reuse the existing `resolve_game_paths`,
`effective_game_prefix`, fake-steam trap, and GPU/MangoHud helpers, but emit
`umu-run <exe>` with `PROTONPATH`/`GAMEID`/`STORE` and skip the compatdata/`pfx.lock` and
background-Steam logic. This keeps `WineTkgRunner` (raw Proton) intact as a fallback while
isolating every Proton-specific assumption to the new runner.
