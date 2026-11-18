# Aurelia: Architecture Wiki

> A fast, lightweight, command-line Steam launcher and library manager written in
> Rust (edition 2024). Talks to Steam's real network protocols via
> [`aurelia-steam-vent`](https://codeberg.org/Drackrath/aurelia-steam-vent) (a fork of
> [`steam-vent`](https://codeberg.org/steam-vent/steam-vent)), and launches games natively
> or through Proton/Wine. No CEF, no WebView, no GUI.

This wiki is a per-subsystem architectural reference generated from a full read of the
~27 kLOC `src/` tree (69 files) plus the integration test suite. It exists to support
the **umu-launcher integration**,
so every page carries a *launch-relevant notes* section.

> [!NOTE]
> **File and line references on these pages predate the source reorganisation.** Code that
> used to live in `src/main.rs` and flat `src/*.rs` files now lives under `src/commands/`
> (command handlers), `src/core/` (config, models, utils, net, errors), and `src/web/`
> (storefront, OpenID, web tokens, CM list). Line numbers like `src/main.rs:2725` are
> therefore approximate. Behaviour that changed in v0.1.37–v0.1.38 has been patched into the
> affected pages. The modules added in that range are:
>
> | Module | Role | Since |
> |---|---|---|
> | `src/core/error.rs` | `ErrorKind`, `TypedError`, `classify()`: typed errors, JSON `type`, exit codes 75/77 | v0.1.37-2 |
> | `src/core/locale.rs` | System-locale parsing → Steam language name and store country | v0.1.37-2 |
> | `src/core/net.rs` (`send_with_retry`) | Retrying HTTP: backoff on timeouts/502–504, typed 429 handling | v0.1.37-2 |
> | `src/core/session_crypto.rs` | OS-keyring-keyed encryption of `session.json` (replaces password encryption) | v0.1.37 |
> | `src/commands/store.rs` | `price`, `search`, `deals`, `similar`, `players`, `events`, `news`, `reviews`, `wishlist`, `image --list` | v0.1.37-2 / v0.1.38 |
> | `src/steam_client/storequery.rs` | `StoreQuery` searches (search, deals, similar) | v0.1.38 |
> | `src/steam_client/tags.rs`, `tags_table.rs`, `genres_table.rs`, `categories.rs` | Store tags, genres and categories over the CM (replaces SteamSpy) | v0.1.37-2 / v0.1.38 |
> | `src/steam_client/players.rs`, `events.rs` | Current player counts, active store events | v0.1.38 |
> | `src/steam_client/ident.rs`, `profile.rs`, `wishlist.rs` | User identifiers, CM profiles, wishlists (replace the Community XML lookup) | v0.1.38 |
> | `src/web/discovery.rs` | `news` and `reviews` from public web endpoints | v0.1.38 |
>
> The pages were rechecked against v0.2.5 (`main` at `7b3e3c8`). References written with
> the current module paths (`src/core/utils.rs`, `src/steam_client/*.rs`, …) were updated
> to that commit; old flat paths such as `src/main.rs:2725` stay approximate. Modules added
> since v0.2.0:
>
> | Module | Role | Since |
> |---|---|---|
> | `src/core/atomic.rs` | `write_atomic` / `write_private`: temp file, fsync, rename for config and state files | v0.2.1 |
> | `src/core/secret.rs` | `Secret`: redacted `Debug`, zeroized on drop, for tokens, password and cookies | v0.2.1 |
> | `src/compat/anticheat.rs` | `AntiCheat` (EAC, BattlEye): detect a game's anti-cheat, runtime env for Proton | v0.2.4 |
> | `src/steam_client/anticheat.rs` | `ensure_anticheat_runtimes`: auto-download of the Proton anti-cheat runtimes before a launch | v0.2.4 |
> | `src/launch/game_process.rs` | `GameProcess`: a child or a UAC-elevated (`runas`) Windows game process | v0.2.4 |

---

## Page index

| # | Page | Subsystem | Key files |
|---|------|-----------|-----------|
| 00 | _this page_ | Overview, layout, end-to-end launch flow |  |
| 01 | [CLI & Entrypoint](Architecture-01-CLI-and-Entry) | clap command tree, dispatch, `main()` | `main.rs`, `cli.rs`, `commands/*`, `lib.rs` |
| 02 | [Config & Models](Architecture-02-Config-and-Models) | `LauncherConfig`, `GameConfig`, `GameRunner`, data models | `core/{config,models,atomic,secret}.rs`, `web/store.rs` |
| 03 | [Steam Client Core](Architecture-03-Steam-Client-Core) | connection, auth, session, host-Steam process | `steam_client.rs`, `steam_client/{client,process}.rs` |
| 04 | [Content & Install](Architecture-04-Steam-Content-Install) | 4-phase download pipeline, manifests, install/move | `steam_client/{content,install,manifests,manage}.rs` |
| 05 | [Steam Library & Launch](Architecture-05-Steam-Library-Launch) | owned library, `play_game`, launch-entry selection | `steam_client/{library,launch,anticheat}.rs` |
| 06 | [Social](Architecture-06-Steam-Social) | friends, chat, web session | `steam_client/{chat,friends}.rs`, `web/web_session.rs` |
| 07 | [Workshop & Market](Architecture-07-Steam-Workshop-Market) | Workshop, Community Market (read-only) | `steam_client/{workshop,workshop_manifest,market}.rs` |
| 08 | [Library & Local Library](Architecture-08-Library-Local) | owned+installed merge, on-disk scan, collections, depot browser, CM list | `library/{mod,local_library,collections,depot_browser}.rs`, `web/cm_list.rs` |
| 09 | [**Launch Pipeline**](Architecture-09-Launch-Pipeline) | the 14-stage staged launch pipeline | `launch/pipeline.rs`, `launch/stages/*`, `launch/game_process.rs` |
| 10 | [Launch Validators & DLL](Architecture-10-Launch-Validators-DLL) | invariants, override conflicts, DXVK/VKD3D resolution | `launch/validators/*`, `launch/dll_provider_resolver.rs` |
| 11 | [**Proton & Runners**](Architecture-11-Proton-Runners) | runtime download/discovery, anti-cheat runtimes, the `Runner` trait | `compat/{proton,anticheat}.rs`, `infra/runners/*` |
| 12 | [Cloud Sync & Relocate](Architecture-12-Cloud-Relocate) | Steam Cloud sync, library-folder moves | `library/{cloud_sync,relocate}.rs` |
| 13 | [Daemon](Architecture-13-Daemon) | shared-session daemon, IPC, background installs | `daemon/*` |
| 14 | [Logging Infra](Architecture-14-Infra-Logging) | tracing, per-launch session logs, Wine log analysis | `infra/logging/*` |
| 15 | [Utils & Misc](Architecture-15-Utils-and-Misc) | `build_runner_command`, prefix resolution, running/stop, output routing | `core/{utils,output,atomic,secret}.rs`, `compat/{running,proc_admin,luxtorpeda}.rs`, … |
| 16 | [Test Suite](Architecture-16-Tests) | integration tests and the unit-test modules | `tests/*`, `src/**/*_tests.rs` |
| 17 | [**umu Runner**](Architecture-17-umu-Runner) | umu-launcher plugin, wired into `WineTkgRunner` | `compat/umu.rs`, `compat/plugin.rs`, `launch/stages/resolve_components.rs` |

---

## Module map

```
src/
├── main.rs ............... entry, daemon forwarding gate, dispatch to cmd_*  → [01]
├── cli.rs ................ clap command tree                                 → [01]
├── commands/ ............. per-command handlers (cmd_*)                      → [01]
├── lib.rs ................ crate modules: compat, core, infra, launch, library, steam_client, web
├── core/
│   ├── config.rs ......... LauncherConfig / GameConfig / GameRunner          → [02]
│   ├── models.rs ......... domain types (games, depots, launch info)         → [02]
│   ├── atomic.rs / secret.rs ..... atomic writes, redacted secrets           → [02] [15]
│   ├── utils.rs .......... build_runner_command, prefix resolution, helpers  → [15]  ★
│   ├── output.rs ......... stdout/stdin routing (standalone vs daemon)       → [15]
│   └── acf.rs / error.rs / locale.rs / net.rs / session_crypto.rs
├── web/ .................. storefront, OpenID, web session/tokens, CM list   → [02] [06] [08]
├── steam_client.rs ....... SteamClient: one steam-vent Connection            → [03]
│   └── steam_client/
│       ├── client.rs ........ connect / login / session                    → [03]
│       ├── process.rs ....... host-Steam + game process control            → [03]
│       ├── content.rs ....... CDN servers, depot keys, CDN tokens          → [04]
│       ├── install.rs ....... 4-phase install pipeline                     → [04]
│       ├── manifests.rs ..... PICS + depot + appmanifest.acf               → [04]
│       ├── manage.rs ........ uninstall/move/relink/import, DLC            → [04]
│       ├── library.rs ....... owned library (PICS)                         → [05]
│       ├── launch.rs ........ play_game: launch-entry selection + dispatch → [05]  ★
│       ├── anticheat.rs ..... EAC/BattlEye runtime auto-download           → [05] [11]
│       ├── chat.rs / friends.rs ..... social                               → [06]
│       ├── workshop*.rs / market.rs . workshop + market                    → [07]
│       └── store, tags, profile, wishlist, … modules (store queries)
├── library/ .............. library merge, local scan, collections,
│                           depot browser                                   → [08]
│   └── cloud_sync.rs / relocate.rs ..... Cloud + moves                     → [12]
├── launch/ ............... STAGED LAUNCH PIPELINE                          → [09]  ★★
│   ├── pipeline.rs ......... PipelineContext + orchestration
│   ├── stages/ ............. 13 ordered stages (resolve → build → spawn)
│   ├── game_process.rs ..... child or UAC-elevated Windows game process     → [09]
│   ├── validators/ ......... pre-launch invariants & override checks        → [10]
│   └── dll_provider_resolver.rs ... DXVK/VKD3D/NVAPI resolution             → [10]
├── compat/
│   ├── proton.rs ......... Proton/Wine-GE download manager + discovery      → [11]  ★
│   ├── anticheat.rs ...... anti-cheat detection + Proton runtime env        → [11]
│   ├── umu.rs / plugin.rs  umu-launcher plugin (downloaded umu-run)         → [17]  ★★
│   ├── luxtorpeda.rs ..... native-engine plugin manager                     → [15]
│   └── running.rs / proc_admin.rs ..... running-game tracking & stop        → [15]
├── infra/
│   ├── runners/ ........ Runner trait + WineTkgRunner + LuxtorpedaRunner    → [11]  ★★
│   └── logging/ ........ tracing + per-launch session logs                  → [14]
└── daemon/ ............... shared-session daemon + IPC                      → [13]

★ = on the launch path  ★★ = primary umu integration surface
```

---

## End-to-end launch flow (`aurelia play <appid>`)

This is the spine that the umu integration plugs into. Stars mark the points where umu
substitutes for direct Proton invocation.

```
aurelia play <appid> [--proton X|--steam|--native-engine|--windows]
  │  commands/launch.rs::cmd_play  (launch.rs:231)
  │    • resolve runner: --proton → per-game forced_proton_version → global proton_version
  │    • pre-launch update check
  ▼
SteamClient::play_game            (steam_client/launch.rs:286)
  │    • get_product_info → select_launch_entry → pick installed launch entry
  │    • decide native_windows vs Proton   (launch.rs:353)
  │    • anti-cheat runtimes (ensure_anticheat_runtimes, launch.rs:400)
  │    • Cloud sync_down  (launch.rs:436)         ◀── pre-launch bracket
  │
  ├─ native_windows ─▶ spawn_windows_native  (no pipeline, no Proton;
  │                     retried elevated via UAC/runas on ERROR_ELEVATION_REQUIRED)
  │
  └─ else ─▶ spawn_game_process   (steam_client/process.rs:538)
                │  builds PipelineContext, runs LaunchPipeline::with_default_stages()
                ▼
        ┌──────────────── STAGED LAUNCH PIPELINE (launch/pipeline.rs) ─────────────┐
        │ 1 ResolveGame         install dir must exist                             │
        │ 2 ResolveProfile      merge LauncherConfig + GameConfig + UserAppConfig  │
        │ 3 ResolveGameFixups   data-driven per-game fixups, anti-cheat env        │
        │ 4 ResolveComponents   pick Runner: Native / WineTkg / Luxtorpeda,        │
        │                        umu plugin (ctx.use_umu)                   ★ umu  │
        │ 5 ResolveDllProviders DXVK/VKD3D/NVAPI choices                           │
        │ 6 PreparePrefix       compatdata/pfx in the game's library, DLL symlinks │
        │ 7 BuildEnvironment    (delegates to runner.build_env)                    │
        │ 8 BuildCommand        runner.build_command → utils::build_runner_command │
        │                        → "proton run <exe>" | "wine <exe>",              │
        │                        or "umu-run <exe>" when use_umu            ★★ umu │
        │ 9 PrecacheShaders     optional shader pre-cache                          │
        │ 10 Preflight          last invariant checks                              │
        │ 11 UserLaunchOptions  user env, %command% wrappers, extra game args      │
        │ 12 ApplyLaunchScript  per-game launch script wrapper                     │
        │ 13 SpawnProcess       spawn child, register in running.rs                │
        │ 14 Finalize           summary.json, log scan                             │
        └──────────────────────────────────────────────────────────────────────────┘
                │  child.wait()  (blocking pool — runs inside the daemon process)
                ▼
        Cloud sync_up  (launch.rs:557)             ◀── post-launch bracket
```

**Key facts that shape the integration** (each detailed on its page):

- **Single command chokepoint.** Every Proton/Wine command is emitted by
  `utils::build_runner_command` ([utils.rs:123](https://github.com/Drackrath/Aurelia/blob/main/src/core/utils.rs#L123)). It produces
  `proton run <exe>` or bare `wine <exe>` and nothing else. With umu active,
  `WineTkgRunner::build_command` skips it and spawns the plugin's `umu-run` directly,
  with `GAMEID` and `PROTONPATH` in the env. See [11], [15], [17].
- **One trait, swappable runners.** `Runner` ([infra/runners/trait.rs:109](https://github.com/Drackrath/Aurelia/blob/main/src/infra/runners/trait.rs#L109))
  has `name / prepare_prefix / build_env / build_command / launch`. `NativeRunner`,
  `WineTkgRunner` (Proton) and `LuxtorpedaRunner` (native engine) implement it. umu did
  not become a fourth impl: it is a mode of `WineTkgRunner` (`ctx.use_umu` / `ctx.umu_run`).
  See [11], [17].
- **Runner selection is one branch.** `ResolveComponentsStage`
  ([launch/stages/resolve_components.rs:238](https://github.com/Drackrath/Aurelia/blob/main/src/launch/stages/resolve_components.rs#L238))
  maps a `LaunchTarget` to a runner and turns umu on for a one-off `play --umu`, or for a
  game pinned to `GameRunner::Umu` while `umu_enabled` is set (`wants_umu`). See [09].
- **Prefix is resolved centrally.** `utils::wineprefix_for_game`
  ([utils.rs:2063](https://github.com/Drackrath/Aurelia/blob/main/src/core/utils.rs#L2063)), also reached via `steam_wineprefix_for_game`,
  yields the shared master prefix or, in per-game mode, `proton_compat_prefix`:
  `<library>/steamapps/compatdata/<appid>/pfx`, where `<library>` is the library that holds
  the game (`game_library_root`), not the configured default library. umu consumes this (`WINEPREFIX` = `pfx`, `STEAM_COMPAT_DATA_PATH` = its parent). See [15].
- **Process tracking keys on env, not only PIDs.** `stop_game`
  ([steam_client/process.rs:171](https://github.com/Drackrath/Aurelia/blob/main/src/steam_client/process.rs#L171)) sweeps
  `/proc/*/environ` for `STEAM_COMPAT_APP_ID=<appid>` (`kill_processes_for_app`), so the umu
  invocation **must** export `STEAM_COMPAT_APP_ID` or `aurelia stop` can't find re-parented
  children. The recorded PID tree is only killed while the record still owns that PID. See [15].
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
and Bottles use to run Proton games **outside Steam**. It contributes two things Aurelia's own
Proton path does *not* do (Aurelia now ships umu as an opt-in plugin, see [17]):

1. **The Steam Linux Runtime container** (pressure-vessel / `SteamLinuxRuntime_sniper`):
   Aurelia currently launches Proton/Wine directly *without* the SLR container, so games
   relying on the container's bundled libraries can mis-behave (the README's Luxtorpeda
   note explicitly calls this out). umu sets the container up automatically.
2. **protonfixes**: a community database of per-game launch fixes, keyed by `GAMEID` +
   `STORE`, applied automatically. Aurelia sets `GAMEID` to the plain app id and no `STORE`.

The trade-off (DLL/runtime ownership, an extra runtime dependency, container overhead) is
covered in [17. The umu-launcher Runner](Architecture-17-umu-Runner).
</content>
</invoke>
