# Aurelia: Architecture Wiki

> A fast, lightweight, command-line Steam launcher and library manager written in
> Rust (edition 2024). Talks to Steam's real network protocols via
> [`aurelia-steam-vent`](https://codeberg.org/Drackrath/aurelia-steam-vent) (a fork of
> [`steam-vent`](https://codeberg.org/steam-vent/steam-vent)), and launches games natively
> or through Proton/Wine. No CEF, no WebView, no GUI.

This wiki is a per-subsystem architectural reference generated from a full read of the
~57 kLOC `src/` tree (187 source files, plus 217 unit-test files with another ~17 kLOC
in the per-module `tests/` folders) and the integration test suite. It exists to support
the **umu-launcher integration**,
so every page carries a *launch-relevant notes* section.

> [!NOTE]
> **File references on these pages follow the v0.3.0 source layout.** `src/main.rs` only
> calls `app::run::main()`. The binary-only code lives under `src/app/`: `run.rs` (entry,
> daemon forwarding, dispatch), `cli/` (clap definitions), `commands/` (the `cmd_*`
> handlers), `daemon/`, `output.rs` and `steam_urls.rs`. The library crate (`src/lib.rs`)
> holds `core/` (config, models, paths, runner, net, errors; the former `core/utils.rs` is
> split into topical modules), `compat/`, `launch/` (pipeline, stages and `runners/`),
> `library/`, `logging/`, `steam_client/` and `web/`. There is no `src/infra/` any more: its
> runners moved to `src/launch/runners/` and its logging to `src/logging/`. Unit tests sit
> in `<module>/tests/<topic>.rs` next to the module they cover, not inline.
>
> The modules added in v0.1.37-v0.1.38 are:
>
> | Module | Role | Since |
> |---|---|---|
> | `src/core/error.rs` | `ErrorKind`, `TypedError`, `classify()`: typed errors, JSON `type`, exit codes 75/77 | v0.1.37-2 |
> | `src/core/locale.rs` | System-locale parsing → Steam language name and store country | v0.1.37-2 |
> | `src/core/net.rs` (`send_with_retry`) | Retrying HTTP: backoff on timeouts/502–504, typed 429 handling | v0.1.37-2 |
> | `src/core/session_crypto.rs` | OS-keyring-keyed encryption of `session.json` (replaces password encryption) | v0.1.37 |
> | `src/app/commands/store.rs` | `price`, `search`, `deals`, `similar`, `players`, `events`, `news`, `reviews`, `wishlist`, `image --list` | v0.1.37-2 / v0.1.38 |
> | `src/steam_client/storequery.rs` | `StoreQuery` searches (search, deals, similar) | v0.1.38 |
> | `src/steam_client/tags.rs`, `tags_table.rs`, `genres_table.rs`, `categories.rs` | Store tags, genres and categories over the CM (replaces SteamSpy) | v0.1.37-2 / v0.1.38 |
> | `src/steam_client/players.rs`, `events.rs` | Current player counts, active store events | v0.1.38 |
> | `src/steam_client/ident.rs`, `profile.rs`, `wishlist.rs` | User identifiers, CM profiles, wishlists (replace the Community XML lookup) | v0.1.38 |
> | `src/web/discovery.rs` | `news` and `reviews` from public web endpoints | v0.1.38 |
>
> The pages were rechecked against v0.4.1 (`main` at `aedb438`). File paths and the line
> numbers that are still given were updated to that commit. Modules added since v0.2.0:
>
> | Module | Role | Since |
> |---|---|---|
> | `src/core/atomic.rs` | `write_atomic` / `write_private`: temp file, fsync, rename for config and state files | v0.2.1 |
> | `src/core/secret.rs` | `Secret`: redacted `Debug`, zeroized on drop, for tokens, password and cookies | v0.2.1 |
> | `src/compat/anticheat.rs` | `AntiCheat` (EAC, BattlEye): detect a game's anti-cheat, runtime env for Proton | v0.2.4 |
> | `src/steam_client/anticheat.rs` | `ensure_anticheat_runtimes`: auto-download of the Proton anti-cheat runtimes before a launch | v0.2.4 |
> | `src/launch/game_process.rs` | `GameProcess`: a child or a UAC-elevated (`runas`) Windows game process | v0.2.4 |
> | `src/app/` (`run.rs`, `cli/`, `commands/`, `daemon/`, `output.rs`, `steam_urls.rs`) | Binary-only code, moved out of `main.rs`, the flat `cli.rs`, the top-level `commands/` and `daemon/` folders, `core/output.rs` and `web/steam_urls.rs`; the clap tree is split into `cli/` submodules and the install handlers into `commands/install/` | v0.3.0 |
> | `src/launch/runners/`, `src/logging/` | The former `infra/runners/` and `infra/logging/`; `wine_tkg` is split into `mod.rs`, `prefix.rs`, `env.rs`, `steam_mode.rs` | v0.3.0 |
> | `src/core/paths.rs`, `runner.rs`, `steam_host.rs`, `fsutil.rs`, `time.rs`, `dll_overrides.rs`, `dll_symlinks.rs`, `components.rs`, `sysinfo.rs` | The former `core/utils.rs`, split by topic: prefix and library paths, runner resolution and `build_runner_command`, host Steam control, file helpers, Unix time and polling, `WINEDLLOVERRIDES` merging, DLL symlinks, DXVK/VKD3D/NVAPI detection, GPU and executable architecture | v0.3.0 |
> | `src/steam_client/mod.rs`, `connection.rs`, `pics.rs`, `types.rs`, `download.rs`, `dlc.rs`, `ufs.rs`, `achievements.rs`, `registry.rs`, `store_mapping.rs` | The former single-file `steam_client` root, split by topic | v0.3.0 |
> | `src/launch/context.rs`, `error.rs`, `summary.rs`, `diagnostics/` | Split out of `launch/pipeline.rs`: `PipelineContext` and evidence types, `LaunchError`, the launch summary writer, launch health and duplicate-instance checks | v0.3.0 |
> | `src/library/cloud_sync/` (`types.rs`, `paths.rs`, `plan.rs`, `transfer.rs`, `transport.rs`) | The former single-file `cloud_sync` module, split by concern | v0.3.0 |
> | `src/compat/mapping.rs` | Steam `CompatToolMapping` checks: mappings to a compat tool Steam can no longer resolve (`proton mappings`), from the Steam update-loop fix | v0.3.0 |
> | `src/core/error.rs` (`ErrorKind::SteamConfigMismatch`), `src/steam_client/library.rs` (`update_state`) | `steam_config_mismatch` (exit 87): Steam flags an update although the installed manifests are current | v0.3.0 |
> | `src/steam_client/language.rs` | `set_game_language`: swap an installed game's language depots (`set-language`) | v0.3.0 |
> | `src/steam_client/depot_files.rs`, `src/app/commands/depot.rs` | `depots files` / `depots download`: list a depot manifest's files, fetch one file | v0.3.0 |
> | `src/test_support.rs`, `tests/common/mod.rs` | Shared unit-test and integration-test helpers (env lock, fixtures) | v0.3.0 |
> | `src/steam_client/language.rs` (`language_choices`, `validate_language`, `default_language`) | Install language selection: `install --language`, languages in `install --dry-run` (`InstallPreview`) | v0.3.1 |
> | `src/core/atomic.rs` (`keep_metadata`) | Atomic writes now also cover appmanifests, `libraryfolders.vdf`, Workshop manifests and `steam.cfg`, and keep the replaced file's mode and owner | v0.3.1 |
> | `src/core/steam_host.rs`, `src/steam_client/process.rs`, `src/library/cloud_sync/paths.rs`, `src/launch/stages/resolve_components.rs` | macOS host: Steam detection and start, the in-Wine Steam runtime, native macOS launches (app bundles via `CFBundleExecutable`), game process tracking and Steam Cloud paths on macOS | v0.4.0 |
> | `src/steam_client/licence_list.rs` | DLC ownership from the Steam licence list (package `appitems`), with the ticket check as fallback; DLC lists and ownership cached in `info_cache/dlc/` (`CachedDlcList`) | v0.4.0 |
> | `src/steam_client/platform_switch.rs`, `src/app/commands/install/windows_build.rs` | Platform switching: `config game --platform` reuses the installed build's files for the other platform's depots; `config platform-switch-install`; the Windows build of dual-platform games | v0.4.0 |
> | `src/library/relocate/plan.rs` | Move planning for `move` / `relink`: checks before any byte is copied, duplicate installs, symlink-less libraries; lossless, atomic cross-drive moves | v0.4.0 |
> | `src/steam_client/manifests.rs`, `src/core/vdf_text.rs` | Appmanifest edits keep Steam's other keys (span-keeping VDF lexer); new appmanifests record the account as owner | v0.4.0 |
> | `src/steam_client/store_mapping.rs` (`StoreStatus`), `src/core/config.rs` (`CachedArt`) | Store status (removed, delisted) and app type in `list`, from a cached store lookup | v0.4.0 |
> | `src/core/version.rs` | Release codename: `--version` prints the number and the codename (`DISPLAY`) | v0.4.0 |
> | `src/app/output/table.rs` | One table renderer for all CLI tables (PowerShell-style) | v0.4.0 |
> | `src/launch/linux_runtime.rs`, `src/launch/stages/linux_runtime.rs`, `src/steam_client/linux_runtime.rs`, `src/compat/mapping.rs` | Steam Linux Runtime containers: pick the runtime like Steam (user, SteamPlay and the game's own mappings, Proton's `toolmanifest.vdf`), install it before `play`, wrap the command in its `_v2-entry-point` | v0.4.1 |
> | `src/compat/umu.rs` (`UmuRequest`) | An external `umu-run` and umu variables for one launch (`play --umu-run`, `--umu-var`) | v0.4.1 |

---

## Page index

| # | Page | Subsystem | Key files |
|---|------|-----------|-----------|
| 00 | _this page_ | Overview, layout, end-to-end launch flow |  |
| 01 | [CLI & Entrypoint](Architecture-01-CLI-and-Entry) | clap command tree, dispatch, `main()` | `main.rs`, `app/{run,cli/*,commands/*}`, `lib.rs` |
| 02 | [Config & Models](Architecture-02-Config-and-Models) | `LauncherConfig`, `GameConfig`, `GameRunner`, data models | `core/{config,models,atomic,secret}.rs`, `web/store.rs` |
| 03 | [Steam Client Core](Architecture-03-Steam-Client-Core) | connection, auth, session, host-Steam process | `steam_client/{mod,connection,client,process}.rs` |
| 04 | [Content & Install](Architecture-04-Steam-Content-Install) | 4-phase download pipeline, manifests, install/move, platform switch, DLC ownership | `steam_client/{content,depots,download,install,language,manifests,manage,platform_switch,licence_list,dlc}.rs` |
| 05 | [Steam Library & Launch](Architecture-05-Steam-Library-Launch) | owned library, `play_game`, launch-entry selection | `steam_client/{library,launch,anticheat,linux_runtime}.rs` |
| 06 | [Social](Architecture-06-Steam-Social) | friends, chat, web session | `steam_client/{chat,friends}.rs`, `web/web_session.rs` |
| 07 | [Workshop & Market](Architecture-07-Steam-Workshop-Market) | Workshop, Community Market (read-only) | `steam_client/{workshop,workshop_manifest,market}.rs` |
| 08 | [Library & Local Library](Architecture-08-Library-Local) | owned+installed merge, on-disk scan, collections, depot browser, CM list | `library/{mod,local_library,collections,depot_browser}.rs`, `steam_client/depot_files.rs`, `web/cm_list.rs` |
| 09 | [**Launch Pipeline**](Architecture-09-Launch-Pipeline) | the 16-stage staged launch pipeline | `launch/{pipeline,context}.rs`, `launch/stages/*`, `launch/game_process.rs` |
| 10 | [Launch Validators & DLL](Architecture-10-Launch-Validators-DLL) | invariants, override conflicts, DXVK/VKD3D resolution | `launch/validators/*`, `launch/dll_provider_resolver.rs` |
| 11 | [**Proton & Runners**](Architecture-11-Proton-Runners) | runtime download/discovery, anti-cheat runtimes, Steam Linux Runtime containers, the `Runner` trait | `compat/{proton,anticheat,mapping}.rs`, `launch/linux_runtime.rs`, `launch/runners/*` |
| 12 | [Cloud Sync & Relocate](Architecture-12-Cloud-Relocate) | Steam Cloud sync, library-folder moves | `library/cloud_sync/*`, `library/relocate.rs`, `library/relocate/plan.rs` |
| 13 | [Daemon](Architecture-13-Daemon) | shared-session daemon, IPC, background installs | `app/daemon/*` |
| 14 | [Logging Infra](Architecture-14-Infra-Logging) | tracing, per-launch session logs, Wine log analysis | `logging/*` |
| 15 | [Utils & Misc](Architecture-15-Utils-and-Misc) | `build_runner_command`, prefix resolution, running/stop, output routing | `core/{runner,paths,steam_host,fsutil,time,atomic,secret}.rs`, `app/output.rs`, `compat/{running,proc_admin,luxtorpeda}.rs`, … |
| 16 | [Test Suite](Architecture-16-Tests) | integration tests and the unit-test modules | `tests/*`, `src/**/tests/*.rs` |
| 17 | [**umu Runner**](Architecture-17-umu-Runner) | umu-launcher plugin, wired into `WineTkgRunner` | `compat/umu.rs`, `compat/plugin.rs`, `launch/stages/resolve_components.rs` |

---

## Module map

```
src/
├── main.rs ............... calls app::run::main()                            → [01]
├── app/ .................. binary-only code
│   ├── run.rs ............ entry, daemon forwarding gate, dispatch to cmd_*  → [01]
│   ├── cli/ .............. clap command tree, one submodule per group        → [01]
│   ├── commands/ ......... per-command handlers (cmd_*), install/ split      → [01]
│   ├── daemon/ ........... shared-session daemon + IPC                       → [13]
│   ├── output.rs ......... stdout/stdin routing (standalone vs daemon)       → [15]
│   └── steam_urls.rs ..... store / artwork URL builders for --json
├── lib.rs ................ crate modules: compat, core, launch, library, logging, steam_client, web
├── core/
│   ├── config.rs ......... LauncherConfig / GameConfig / GameRunner          → [02]
│   ├── models.rs ......... domain types (games, depots, launch info)         → [02]
│   ├── atomic.rs / secret.rs ..... atomic writes, redacted secrets           → [02] [15]
│   ├── runner.rs ......... build_runner_command, runner resolution           → [15]  ★
│   ├── paths.rs .......... prefix + library path resolution                  → [15]  ★
│   ├── steam_host.rs ..... host Steam detection and control                  → [15]
│   ├── fsutil.rs / time.rs / sysinfo.rs ..... small helpers                  → [15]
│   ├── version.rs / vdf_text.rs ..... release codename, VDF lexer           → [15]
│   ├── dll_overrides.rs / dll_symlinks.rs / components.rs                    → [10]
│   └── acf.rs / error.rs / locale.rs / net.rs / session_crypto.rs
├── web/ .................. storefront, OpenID, web session/tokens, CM list   → [02] [06] [08]
├── steam_client/ ......... SteamClient: one steam-vent Connection            → [03]
│   ├── mod.rs / connection.rs / types.rs ... facade, CM connection, DTOs   → [03]
│   ├── client.rs ........ connect / login / session                        → [03]
│   ├── process.rs ....... host-Steam + game process control                → [03]
│   ├── content.rs ....... CDN servers, depot keys, CDN tokens              → [04]
│   ├── depots.rs / download.rs ... depot metadata, download loop           → [04]
│   ├── install.rs ....... 4-phase install pipeline                         → [04]
│   ├── language.rs ...... install language choices, set-language           → [04]
│   ├── manifests.rs / pics.rs ... PICS + depot + appmanifest.acf           → [04]
│   ├── manage.rs / dlc.rs ....... uninstall/move/relink/import, DLC        → [04]
│   ├── platform_switch.rs ....... reuse files when switching platform      → [04]
│   ├── licence_list.rs .......... DLC ownership from the licence list      → [04]
│   ├── library.rs ....... owned library (PICS), update detection           → [05]
│   ├── launch.rs ........ play_game: launch-entry selection + dispatch     → [05]  ★
│   ├── anticheat.rs ..... EAC/BattlEye runtime auto-download               → [05] [11]
│   ├── linux_runtime.rs . Steam Linux Runtime install before play          → [05] [11]
│   ├── chat.rs / friends.rs ..... social                                   → [06]
│   ├── workshop*.rs / market.rs . workshop + market                        → [07]
│   ├── depot_files.rs ... depot browser: list and fetch files              → [08]
│   └── store, tags, profile, wishlist, … modules (store queries)
├── library/ .............. library merge, local scan, collections,
│                           depot browser                                   → [08]
│   └── cloud_sync/ / relocate.rs / relocate/plan.rs ... Cloud + moves      → [12]
├── launch/ ............... STAGED LAUNCH PIPELINE                          → [09]  ★★
│   ├── pipeline.rs ......... LaunchPipeline orchestration
│   ├── context.rs .......... PipelineContext + evidence types
│   ├── error.rs / summary.rs / diagnostics/ ... errors, summary.json, health
│   ├── stages/ ............. 16 ordered stages (resolve → build → spawn)
│   ├── linux_runtime.rs .... Steam Linux Runtime picks + container wrap    → [11]  ★
│   ├── runners/ ............ Runner trait + WineTkgRunner + LuxtorpedaRunner → [11]  ★★
│   ├── game_process.rs ..... child or UAC-elevated Windows game process     → [09]
│   ├── fixups.rs / launch_script.rs / shaders.rs
│   ├── validators/ ......... pre-launch invariants & override checks        → [10]
│   └── dll_provider_resolver.rs ... DXVK/VKD3D/NVAPI resolution             → [10]
├── compat/
│   ├── proton.rs ......... Proton/Wine-GE download manager + discovery      → [11]  ★
│   ├── anticheat.rs ...... anti-cheat detection + Proton runtime env        → [11]
│   ├── mapping.rs ........ Steam CompatToolMapping checks and edits         → [11]
│   ├── umu.rs / plugin.rs  umu-launcher plugin (downloaded umu-run)         → [17]  ★★
│   ├── luxtorpeda.rs ..... native-engine plugin manager                     → [15]
│   └── running.rs / proc_admin.rs ..... running-game tracking & stop        → [15]
└── logging/ .............. tracing + per-launch session logs                → [14]

Each module's unit tests live in <module>/tests/<topic>.rs (for example
src/core/paths/tests/, src/app/run/tests/).

★ = on the launch path  ★★ = primary umu integration surface
```

---

## End-to-end launch flow (`aurelia play <appid>`)

This is the spine that the umu integration plugs into. Stars mark the points where umu
substitutes for direct Proton invocation.

```
aurelia play <appid> [--proton X|--steam|--native-engine|--windows]
  │  app/commands/launch.rs::cmd_play  (launch.rs:479)
  │    • resolve runner: --proton → per-game forced_proton_version → global proton_version
  │    • pre-launch update check
  ▼
SteamClient::play_game            (steam_client/launch.rs:388)
  │    • get_product_info → select_launch_entry → pick installed launch entry
  │    • decide native_windows vs Proton   (launch.rs:458)
  │    • anti-cheat runtimes (ensure_anticheat_runtimes, launch.rs:511)
  │    • Steam Linux Runtime install (ensure_linux_runtime, launch.rs:533)
  │    • Cloud sync_down  (launch.rs:574)         ◀── pre-launch bracket
  │
  ├─ native_windows ─▶ spawn_windows_native  (no pipeline, no Proton;
  │                     retried elevated via UAC/runas on ERROR_ELEVATION_REQUIRED)
  │
  └─ else ─▶ spawn_game_process   (steam_client/process.rs:666)
                │  builds PipelineContext, runs LaunchPipeline::with_default_stages()
                ▼
        ┌──────────────── STAGED LAUNCH PIPELINE (launch/pipeline.rs) ─────────────┐
        │ 1 ResolveGame         install dir must exist                             │
        │ 2 ResolveProfile      merge LauncherConfig + GameConfig + UserAppConfig  │
        │ 3 ResolveGameFixups   data-driven per-game fixups, anti-cheat env        │
        │ 4 ResolveComponents   pick Runner: Native / WineTkg / Luxtorpeda,        │
        │                        umu plugin (ctx.use_umu)                   ★ umu  │
        │ 5 ResolveLinuxRuntime native game: pick its Steam Linux Runtime          │
        │ 6 ResolveDllProviders DXVK/VKD3D/NVAPI choices                           │
        │ 7 PreparePrefix       compatdata/pfx in the game's library, DLL symlinks │
        │ 8 BuildEnvironment    (delegates to runner.build_env)                    │
        │ 9 BuildCommand        runner.build_command → runner::build_runner_command│
        │                        → "proton run <exe>" | "wine <exe>",              │
        │                        or "umu-run <exe>" when use_umu            ★★ umu │
        │ 10 PrecacheShaders    optional shader pre-cache                          │
        │ 11 Preflight          last invariant checks                              │
        │ 12 ApplyLinuxRuntime  wrap native or Proton command in the SLR           │
        │                        container (_v2-entry-point); skipped for umu      │
        │ 13 UserLaunchOptions  user env, %command% wrappers, extra game args      │
        │ 14 ApplyLaunchScript  per-game launch script wrapper                     │
        │ 15 SpawnProcess       spawn child, register in running.rs                │
        │ 16 Finalize           summary.json, log scan                             │
        └──────────────────────────────────────────────────────────────────────────┘
                │  child.wait()  (blocking pool — runs inside the daemon process)
                ▼
        Cloud sync_up  (launch.rs:705)             ◀── post-launch bracket
```

**Key facts that shape the integration** (each detailed on its page):

- **Single command chokepoint.** Every Proton/Wine command is emitted by
  `core::runner::build_runner_command` ([runner.rs:7](https://github.com/Drackrath/Aurelia/blob/main/src/core/runner.rs#L7)). It produces
  `proton run <exe>` or bare `wine <exe>` and nothing else. With umu active,
  `WineTkgRunner::build_command` skips it and spawns the plugin's `umu-run` directly,
  with `GAMEID` and `PROTONPATH` in the env. See [11], [15], [17].
- **One trait, swappable runners.** `Runner` ([launch/runners/runner.rs:94](https://github.com/Drackrath/Aurelia/blob/main/src/launch/runners/runner.rs#L94))
  has `name / prepare_prefix / build_env / build_command / launch`. `NativeRunner`,
  `WineTkgRunner` (Proton) and `LuxtorpedaRunner` (native engine) implement it. umu did
  not become a fourth impl: it is a mode of `WineTkgRunner` (`ctx.use_umu` / `ctx.umu_run`).
  See [11], [17].
- **Runner selection is one branch.** `ResolveComponentsStage`
  ([launch/stages/resolve_components.rs:381](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/resolve_components.rs#L381))
  maps a `LaunchTarget` to a runner and turns umu on for a one-off `play --umu`, or for a
  game pinned to `GameRunner::Umu` while `umu_enabled` is set (`wants_umu`). See [09].
- **Prefix is resolved centrally.** `core::paths::wineprefix_for_game`
  ([paths.rs:59](https://github.com/Drackrath/Aurelia/blob/main/src/core/paths.rs#L59)), also reached via `steam_wineprefix_for_game`,
  yields the shared master prefix or, in per-game mode, `proton_compat_prefix`:
  `<library>/steamapps/compatdata/<appid>/pfx`, where `<library>` is the library that holds
  the game (`game_library_root`), not the configured default library (since v0.4.0 the
  configured one after all when the game's library can't hold symlinks,
  `game_prefix_library`). A per-game custom
  prefix (`config game --prefix DIR`, `LauncherConfig::prefix_dir`) wins over both and gives
  `DIR/pfx`. umu consumes this (`WINEPREFIX` = `pfx`, `STEAM_COMPAT_DATA_PATH` = its parent). See [15].
- **Process tracking keys on env, not only PIDs.** `stop_game`
  ([steam_client/process.rs:194](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/process.rs#L194)) sweeps
  `/proc/*/environ` for `STEAM_COMPAT_APP_ID=<appid>` (`kill_processes_for_app`), so the umu
  invocation **must** export `STEAM_COMPAT_APP_ID` or `aurelia stop` can't find re-parented
  children. The recorded PID tree is only killed while the record still owns that PID. On
  macOS, which has no `/proc`, the same checks read the process list from the `sysinfo` crate
  (`compat::proc_admin::macos_process_list`, since v0.4.0). See [15].
- **DLL ownership overlaps.** Aurelia *owns* DXVK/VKD3D deployment and
  `WINEDLLOVERRIDES` ([dll_provider_resolver.rs](https://github.com/Drackrath/Aurelia/blob/main/src/launch/dll_provider_resolver.rs)),
  and keeps doing so when umu is active: DLL resolution, symlinks and overrides all still
  run. umu (via protonfixes + the Proton runtime) can touch the same DLLs. Overrides are
  merged per DLL name, so user, fixup and computed entries no longer replace each other
  wholesale. See [10].
- **Launch runs inside the daemon.** `play` is forwarded to the shared-session daemon,
  so the umu/game process is parented to the long-lived daemon, not the CLI. See [13].
- **Output capture is file-based.** The runner redirects child stderr to
  `WINE_LOG_OUTPUT=<config_dir>/logs/wine_<appid>.log`, which the pipeline scans for
  graphics evidence; stdout goes through the log relay (`relay::child_stdio`). `umu-run` is
  spawned by the same `WineTkgRunner::launch`, so its stderr lands in the same sink. See [14].

---

## What umu brings (and why this integration is wanted)

`umu-launcher` (the Unified Launcher, formerly ULWGL) is the same tool Lutris, Heroic,
and Bottles use to run Proton games **outside Steam**. It contributes two things (Aurelia
ships umu as an opt-in plugin, see [17]); since v0.4.1 Aurelia's own Proton path covers the
first one as well:

1. **The Steam Linux Runtime container** (pressure-vessel / `SteamLinuxRuntime_sniper`):
   umu sets the container up itself. Since v0.4.1 Aurelia's own path does too: with
   `linux_runtime` on (the default), `ApplyLinuxRuntimeStage` wraps a Proton launch in the
   runtime its `toolmanifest.vdf` requires and a native game in the runtime Steam maps it to,
   installing a missing runtime before `play` (see [11](Architecture-11-Proton-Runners)).
   luxtorpeda is wrapped the same way from its own `toolmanifest.vdf`. umu and in-Wine Steam
   launches are left unwrapped, so on the umu path the container is still umu's.
2. **protonfixes**: a community database of per-game launch fixes, keyed by `GAMEID` +
   `STORE`, applied automatically. Since v0.4.1 Aurelia sets `GAMEID=umu-<appid>` (umu
   derives `SteamAppId` from it) and no `STORE`; `play --umu-env` can override both.

The trade-off (DLL/runtime ownership, an extra runtime dependency, container overhead) is
covered in [17. The umu-launcher Runner](Architecture-17-umu-Runner).
</content>
</invoke>
