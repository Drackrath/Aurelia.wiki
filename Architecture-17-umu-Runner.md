# The umu-launcher Plugin

> **Audience:** anyone touching how Aurelia routes a Windows/Proton game through
> [umu-launcher](https://github.com/Open-Wine-Components/umu-launcher) (`umu-run`). umu is
> **not** a separate implementation of the [`Runner` trait](Architecture-11-Proton-Runners#3-the-runner-trait-the-key-abstraction).
> An earlier `UmuRunner` (its own `umu.rs` runner file) was replaced by the plugin design
> described here (c2db764): umu *wraps* the normal `WineTkgRunner` Proton launch, the way
> luxtorpeda is a downloaded plugin but *replaces* the runner.

---

## 1. Purpose & Role

With umu active, Aurelia spawns the game through `umu-run` instead of invoking `proton run`
directly. Doing so buys two things Aurelia's default path does **not** provide on its own:

1. **The Steam Linux Runtime container** (pressure-vessel / `SteamLinuxRuntime_sniper`): umu
   sets it up and downloads it. Aurelia's direct path launches Proton *outside* this
   container, relying on host libraries.
2. **protonfixes**: the community per-game launch-fix database, applied by umu/Proton.

It is **additive and opt-in**: the direct Proton launch remains the default. umu is never
bundled or linked into Aurelia (same policy as luxtorpeda). Aurelia either downloads the
latest umu-launcher release into its own data dir on first use, or uses an install the user
points it at, and invokes `umu-run` over a process boundary.

| Concern | Where |
| --- | --- |
| Download / discovery | `src/compat/umu.rs` (`installed`, `install`, `ensure_installed`, `uninstall`) |
| Shared plugin download manager | `src/compat/plugin.rs` (`PluginSpec`, `managed_install`, `ensure_managed`, `install_payload`) |
| Selection | `src/launch/stages/resolve_components.rs` (`wants_umu`) |
| Command + env | `src/launch/runners/wine_tkg/mod.rs` (`WineTkgRunner::build_command`, `use_umu` branch) |
| Context fields | `PipelineContext.force_umu` / `use_umu` / `umu_run` (`src/launch/context.rs`), `LaunchContext.use_umu` / `umu_run` (`src/launch/runners/runner.rs`) |
| Config surface | `src/core/config.rs` (`GameRunner::Umu`, `umu_enabled`, `umu_path`) |
| CLI surface | `src/app/cli/compat.rs` (`UmuCommand`), `src/app/cli/mod.rs` (`play --umu`), `src/app/cli/config.rs` (`config game --umu`/`--no-umu`), handlers in `src/app/commands/plugins.rs` |
| Unit tests | `src/compat/umu/tests/discovery.rs`, `src/compat/plugin/tests/assets.rs` |

---

## 2. Getting `umu-run`

`compat::umu` describes umu-launcher as a `PluginSpec` (id `umu`, release API
`https://api.github.com/repos/Open-Wine-Components/umu-launcher/releases/latest`, marker file
`umu-run`). The shared `compat::plugin` code does the rest:

- **Managed install:** `<config_dir>/plugins/umu`. `install_payload` fetches the latest
  release (through the token-aware GitHub client), picks the first `.tar.gz`, then `.tar.xz`,
  then plain `.tar` asset (umu ships its zipapp as `umu-launcher-<ver>-zipapp.tar`; `.sha*`
  sidecars are skipped), wipes the plugin dir, downloads and extracts, stamps the tag into
  `.aurelia_version`, and returns the dir holding `umu-run` (the base dir or its first
  subdirectory that has one).
- **Custom install:** `umu_path` may point at a directory containing `umu-run` (or a
  subdirectory with it) or at the `umu-run` binary itself. Its version reports as `custom`.
- **`ensure_installed(custom)`** (`umu.rs:83-95`), called at launch: with a custom path it
  uses that install and **never downloads** (an error names the bad `umu_path`); otherwise
  it returns the managed `umu-run`, downloading it on first use.

---

## 3. Selection

`wants_umu` (`resolve_components.rs:225-238`) is true when either a one-off `--umu` flag
(`ctx.force_umu`) is set, **or** the master toggle `umu_enabled` is on **and** the game is
pinned to `GameRunner::Umu` in its `GameConfig`.

`ResolveComponentsStage` then (`resolve_components.rs:258-297`):

1. Fails a one-off `--umu` on a non-Linux host with a `Validation` error
   (`play` already bails earlier in `src/app/commands/launch.rs`).
2. On Linux with `wants_umu`, resolves `umu-run` via `ensure_installed(umu_path)` (a failure
   is a `Runner` error, "failed to resolve the umu-launcher plugin") and sets
   `ctx.use_umu = true` and `ctx.umu_run = Some(<absolute umu-run>)`.
3. Picks the runner from the launch target as usual: `WindowsProton` → `WineTkgRunner`,
   `NativeLinux` → `NativeRunner`. `use_umu` only has an effect in `WineTkgRunner`, so a
   native Linux game is never wrapped. A game pinned to luxtorpeda (or `--native-engine`)
   takes the luxtorpeda branch first and never reaches the umu check.

CLI surface (mirrors luxtorpeda): `aurelia umu enable|disable|install|update|status|path
[<dir-or-binary>] [--clear]|uninstall`, `aurelia play <id> --umu` (one-off), and
`aurelia config game <id> --umu|--no-umu` (`-u`/`-U`, pin to `GameRunner::Umu` or back to
`Auto`). `enable` only sets the toggle; games still opt in per game. Relative paths given
to `umu path` are made absolute against the caller's working directory, also when the
command is forwarded to a daemon (0ea21e1).

---

## 4. The command shape

`umu-run` takes the game executable **directly as its first argument, with no `run`
sub-command and no `proton` wrapper**. Everything else is driven by environment variables.

```
[env] [wrappers…] umu-run <path-to-game.exe> [launch_info args…] [extra args…]
```

`WineTkgRunner::build_command` (`wine_tkg/mod.rs:119-222`) produces the `CommandSpec`:

- **program**: `ctx.umu_run`, the absolute plugin-resolved path (`wine_tkg/mod.rs:162-173`).
  `build_runner_command` is skipped. A missing path is a `Runner` error.
- **args**: `[ <exe>, <LaunchInfo.arguments…> ]`. User launch options are applied later by
  the `UserLaunchOptions` stage: `NAME=value` words go into the env (a
  `WINEDLLOVERRIDES` there is merged into the computed string per DLL), wrappers before
  `%command%` wrap `umu-run`, and extra words are appended (with `-mangohud`/`--mangohud`
  dropped; MangoHud is handled via env).
- **cwd**: the game working dir (`LaunchContext::game_paths`: VDF `workingdir`, else the
  exe's parent, else the install dir).
- **env**: the full `WineTkgRunner::build_env` output, plus two umu keys (next section).

Because Preflight checks `spec.program`, the absolute `umu-run` path passes the normal
runner-existence and executable checks. A launch script (`ApplyLaunchScriptStage`) wraps
the `umu-run` command the same way it wraps `proton run`.

---

## 5. Environment contract

After `build_env`, `build_command` adds (`wine_tkg/mod.rs:209-219`):

| Env var | Value | Why |
| --- | --- | --- |
| `GAMEID` | `<appid>` (the plain Steam appid) | umu's game identifier (protonfixes lookup key). |
| `PROTONPATH` | `derive_runner_root(<resolved runner>)` | Points umu at the Proton Aurelia resolved (`resolve_proton_required` → `resolve_runner`) so umu does **not** download its own. umu wants the Proton directory, not the `proton` script. |

Everything else is the same as for a direct Proton launch
([09 §3.7](Architecture-09-Launch-Pipeline#37-buildenvironment-stagesbuild_environmentrs)),
including:

| Env var | Value |
| --- | --- |
| `WINEPREFIX` | `effective_game_prefix(ctx)` (`wineprefix_for_game`). `<DIR>/pfx` for a game with a custom prefix (`aurelia config game <id> --prefix <DIR>`) |
| `STEAM_COMPAT_DATA_PATH` | `<game's library>/steamapps/compatdata/<appid>`, in the library that holds the game (c60ca8e), or the custom prefix `<DIR>` |
| `STEAM_COMPAT_APP_ID` / `SteamAppId` / `SteamGameId` | `<appid>`. **Required** for `stop`'s `/proc/*/environ` sweep to find re-parented Proton/game children ([15](Architecture-15-Utils-and-Misc)). |
| `STEAM_COMPAT_CLIENT_INSTALL_PATH` | host Steam / in-Wine Steam / fake-steam trap, per the resolved Steam mode |
| `WINEDLLOVERRIDES`, `WINEDLLPATH`, `WINEPATH` | Aurelia's computed values (§6) |
| `WINE_LOG_OUTPUT` | `<config_dir>/logs/wine_<appid>.log`. `WineTkgRunner::launch` redirects the child's stderr there, so umu/Proton stderr lands in the file the pipeline scans for graphics evidence ([14](Architecture-14-Infra-Logging)). |

Also passed through: display/session vars (`DISPLAY`, `WAYLAND_DISPLAY`, `XDG_RUNTIME_DIR`,
`XAUTHORITY`), GPU PRIME-offload vars, MangoHud `LD_PRELOAD` when requested, the Steam
session identity (`SteamUser`/`SteamAppUser`), registry fixups and anti-cheat runtime paths
(`PROTON_EAC_RUNTIME` / `PROTON_BATTLEYE_RUNTIME`). **User per-game `env_variables` are
applied last and win** (a user `WINEDLLOVERRIDES` is merged per DLL). Aurelia does not set
`STORE`, `PROTON_VERB` or `PROTON_LOG` for umu; umu's own defaults apply unless the user sets
them in `env_variables`.

---

## 6. Prefix, DLL & runtime ownership

Under umu the launch still goes through every `WineTkgRunner` step, so Aurelia keeps doing
what it does for a direct Proton launch:

- `WineTkgRunner::prepare_prefix` runs unchanged: it creates the game prefix and the
  game's `compatdata/<appid>` dir (or the game's custom prefix dir), starts the in-Wine Windows Steam runtime when the Steam
  mode selects it, and writes `steam_appid.txt` if the game ships none.
- `ResolveDllProvidersStage`, the prefix symlink step (when `use_symlinks_in_prefix`) and
  the `WINEDLLOVERRIDES`/`WINEDLLPATH` construction all run. There is no umu-specific skip.
- The validators are not umu-aware.

umu + protonfixes + the Proton runtime may manage DXVK/VKD3D and overrides as well. The
resulting overlaps (double `WINEDLLOVERRIDES` ownership, two writers into `system32`, scan
blind spots) are described in [10 §6](Architecture-10-Launch-Validators-DLL#6-umu-integration-notes).
For a game where they collide, unpin umu or turn off symlink mode / explicit graphics
layers for that game.

---

## 7. Limitations

- **Linux only**, **Windows/Proton targets only**. Native-Linux games never route through
  umu.
- **Requires a real Proton**, not a bare Wine build. `PROTONPATH` is the root of the
  resolved runner (per-game forced version, else `--proton`, else `proton_version`). If a
  game is pinned to a non-Proton Wine runner, `umu-run` will reject it. Runner names are
  looked up across every Steam library (f11db66, see
  [09 §4.2](Architecture-09-Launch-Pipeline#42-runner-lookup-across-libraries-f11db66)).
- Aurelia points `PROTONPATH` at its own resolved Proton. Using `PROTONPATH=GE-Proton` to let
  umu auto-fetch Proton is not the configured behaviour (avoids surprise large downloads).
- The first umu launch may download umu-launcher itself (managed install) and umu then
  downloads the Steam Linux Runtime. Container setup adds startup latency.
- **Reduced graphics-evidence detection.** Aurelia scans `WINE_LOG_OUTPUT` (umu-run's stderr
  is redirected there). DXVK/VKD3D detail that Proton writes to its own `PROTON_LOG` file
  (`steam-<pid>.log`) is not scanned, so the launch summary's DXVK/VKD3D evidence may be
  thinner than for a direct Proton launch. Launch success/failure detection is unaffected.

---

## 8. Tests

- `src/compat/umu/tests/discovery.rs`: `find_entry_root` finds `umu-run` in the base dir or the
  tarball's top-level subdir; a custom path may be the `umu-run` binary or a directory; a
  dir without `umu-run` is `None`; a tarball asset is picked over its checksum.
- `src/compat/plugin/tests/assets.rs`: archive selection (`umu_zipapp_plain_tar_is_picked`,
  `compressed_tarball_beats_plain_tar`, `checksums_and_packages_are_not_archives`).
- `tests/compat_runner_root.rs` and `tests/compat_discovery.rs` cover the
  `derive_runner_root` → `PROTONPATH` and component-discovery helpers. See
  [16](Architecture-16-Tests).

There is no test that builds a full umu `CommandSpec`; the runner tests in
`src/launch/runners/wine_tkg/tests/build_env.rs` construct `LaunchContext` with `use_umu: false`.
