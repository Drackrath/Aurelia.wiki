# The umu-launcher Runner (`UmuRunner`)

> **Audience:** anyone touching how Aurelia routes a Windows/Proton game through
> [umu-launcher](https://github.com/Open-Wine-Components/umu-launcher) (`umu-run`). This is the
> third implementation of the [`Runner` trait](Architecture-11-Proton-Runners#3-the-runner-trait-the-key-abstraction),
> alongside `WineTkgRunner` (direct Proton) and `LuxtorpedaRunner` (native engines).

---

## 1. Purpose & Role

`UmuRunner` (`src/infra/runners/umu.rs`) runs a Windows game through `umu-run` instead of
invoking Proton/Wine directly. Doing so buys two things Aurelia's default path does **not**
provide on its own:

1. **The Steam Linux Runtime container** (pressure-vessel / `SteamLinuxRuntime_sniper`): umu
   sets it up and downloads it. Aurelia's `WineTkgRunner` launches Proton *outside* this
   container, relying on host libraries.
2. **protonfixes**: the community per-game launch-fix database, keyed by `GAMEID` + `STORE`,
   applied automatically.

It is **additive and opt-in**: `WineTkgRunner` remains the default and fallback. umu is never
bundled or linked into Aurelia (same policy as luxtorpeda). Aurelia discovers `umu-run` and
invokes it over a process boundary.

| Concern | Where |
| --- | --- |
| The runner impl | `src/infra/runners/umu.rs` |
| Trait it implements | `src/infra/runners/trait.rs` (`Runner`) |
| Selection branch | `src/launch/stages/resolve_components.rs` (`wants_umu`) |
| Config surface | `src/config.rs` (`GameRunner::Umu`, `umu_enabled`, `umu_path`) |
| CLI surface | `src/main.rs` (`umu` subcommands, `play --umu`, `config game --umu`) |
| Unit tests | `tests/umu_runner_tests.rs` |

---

## 2. The command shape

Unlike Aurelia's direct-Proton path, which emits `proton run <exe>` via
`utils::build_runner_command` ([15](Architecture-15-Utils-and-Misc)), `umu-run` takes the game
executable **directly as its first argument, with no `run` sub-command and no `proton`
wrapper**. Everything else is driven by environment variables.

```
umu-run <path-to-game.exe> [launch_info args…] [user launch_options…]
```

`UmuRunner::build_command` produces a `CommandSpec`:

- **program**: the configured `umu_path`, else the bare `umu-run` (resolved on `$PATH` at
  spawn time). See `resolve_umu_binary` / `umu_binary`.
- **args**: `[ <exe>, <LaunchInfo.arguments…>, <UserAppConfig.launch_options…> ]` (the
  MangoHud pseudo-flags `-mangohud`/`--mangohud` are filtered out of the args, handled via env
  instead).
- **cwd**: the executable's working dir (explicit `workingdir`, else the exe's parent).
- **env**: from `build_env` (next section).

---

## 3. Environment contract

`UmuRunner::build_env` assembles the env. The load-bearing keys:

| Env var | Value | Why |
| --- | --- | --- |
| `GAMEID` | `umu-<appid>` | protonfixes lookup key. With `STORE=steam`, umu applies Steam's fix list. |
| `STORE` | `steam` | protonfixes namespace. |
| `PROTON_VERB` | `waitforexitandrun` | Proton verb. Waits for the game so Aurelia's blocking `child.wait()` + post-launch Cloud `sync_up` work. |
| `PROTONPATH` | Proton **directory** (runner root) | Pointed at Aurelia's resolved/managed Proton (via `resolve_runner` + `derive_runner_root`) so umu does **not** download its own. umu wants the dir, not the `proton` script. |
| `WINEPREFIX` | `…/compatdata/<appid>/pfx` | The prefix. umu **creates/initialises it** (D3). Forced to `STEAM_COMPAT_DATA_PATH/pfx` (the per-game layout umu/Proton derive), independent of `use_shared_compat_data`, so it always matches `STEAM_COMPAT_DATA_PATH`. |
| `STEAM_COMPAT_DATA_PATH` | `…/compatdata/<appid>` (parent of `pfx`) | compatdata dir. The umu runner forces this per-game layout. |
| `STEAM_COMPAT_APP_ID` / `SteamAppId` / `SteamGameId` | `<appid>` | **Required** for `stop_game`'s `/proc/*/environ` sweep to find re-parented Proton/game children launched under umu ([15](Architecture-15-Utils-and-Misc)). |
| `STEAM_COMPAT_CLIENT_INSTALL_PATH` | host Steam, else fake-steam trap | Satisfies the "is Steam installed" check. Real host client when `steam_enabled`, else `utils::setup_fake_steam_trap`. |
| `PROTON_LOG` / `WINE_LOG_OUTPUT` | `1` / `<config_dir>/logs/wine_<appid>.log` | Wires umu/Proton output into the sink the pipeline scans for graphics evidence ([14](Architecture-14-Infra-Logging)). `launch` redirects child stderr to this file. |

Also passed through: display/session vars (`DISPLAY`, `WAYLAND_DISPLAY`, `XDG_RUNTIME_DIR`,
`XAUTHORITY`), GPU PRIME-offload vars (mirroring `WineTkgRunner`), MangoHud `LD_PRELOAD` when
requested, and the Steam session identity (`SteamUser`/`SteamAppUser`) when available. **User
per-game `env_variables` are applied last and win.**

---

## 4. Selection

`wants_umu` (`resolve_components.rs`) routes a launch to `UmuRunner` when **all** hold:

1. Running on Linux (`cfg!(target_os = "linux")`).
2. The launch target is `WindowsProton` (native-Linux games never use umu).
3. Either a one-off `--umu` flag (`ctx.force_umu`), **or** the master toggle `umu_enabled` is
   on **and** the game is pinned to `GameRunner::Umu` in its `GameConfig`.

When selected, the stage also sets `ctx.skip_dll_management = true` (see §5). Otherwise the
normal `Native` / `WineTkg` / `Luxtorpeda` selection applies.

CLI surface (mirrors luxtorpeda): `aurelia umu enable|disable|status|path`,
`aurelia play <id> --umu` (one-off), `aurelia config game <id> --umu|--no-umu` (pin/unpin).
Discovery order for the binary: configured `umu_path` → `umu-run` on `$PATH` → actionable
"install `umu-launcher`" error. umu is **not** auto-downloaded.

---

## 5. DLL & runtime ownership (the central decision)

Aurelia normally owns DXVK/VKD3D deployment and synthesizes `WINEDLLOVERRIDES`
([10](Architecture-10-Launch-Validators-DLL)). umu + protonfixes + the Proton runtime do the same.
Running **both** double-manages `system32` symlinks and overrides and corrupts the prefix.

**Under umu, Proton/protonfixes are authoritative:**

- `ResolveComponents` sets `ctx.skip_dll_management = true`, so `ResolveDllProviders` and the
  prefix symlink step are bypassed.
- `UmuRunner::build_env` does **not** emit `WINEDLLOVERRIDES` / `WINEDLLPATH`. A
  user-supplied `WINEDLLOVERRIDES` (or any user env) is still passed through additively.
- `prepare_prefix` does the bare minimum (ensure the compatdata parent dir exists) and lets
  umu/pressure-vessel create and initialise the prefix. It deliberately does **not** replicate
  `WineTkgRunner`'s `pfx.lock` pre-creation or in-prefix Windows-Steam bootstrap.
- The DXVK/VKD3D launch-invariant validators are made runner-aware so they don't false-positive
  under umu ([10](Architecture-10-Launch-Validators-DLL)).

---

## 6. Limitations

- **Linux only**, **Windows/Proton targets only**. Native-Linux games never route through umu.
- **No managed download** of umu itself: install it via your package manager or set `umu_path`.
- **Real-Steam bridged mode** (`--steam` host-Steam bridge for Family-Shared/DRM titles) is not
  supported under umu in this version. Use the default `WineTkgRunner` for those titles.
- Aurelia points `PROTONPATH` at its own resolved Proton. Using `PROTONPATH=GE-Proton` to let
  umu auto-fetch Proton is not the configured behaviour here (avoids surprise large downloads).
- Container setup adds startup latency and a one-time runtime download on first use.
- **Requires a real Proton**, not a bare Wine build. `PROTONPATH` is set from the resolved
  runner directory. If a game is pinned to a non-Proton Wine runner, `umu-run` will reject it.
  Pin a Proton/GE-Proton runner for umu launches (the global `proton_version` default is fine).
- **Reduced graphics-evidence detection.** Aurelia scans `WINE_LOG_OUTPUT` (umu-run's stderr is
  redirected there). DXVK/VKD3D detail that Proton writes to its own `PROTON_LOG` file
  (`steam-<pid>.log` in `$HOME`/`PROTON_LOG_DIR`) is not scanned, so the launch summary's
  DXVK/VKD3D evidence may be thinner than under `WineTkgRunner`. Launch success/failure
  detection is unaffected.

---

## 7. Tests

`tests/umu_runner_tests.rs` unit-tests `build_command` / `build_env` against a fixture
`LaunchContext` (no real `umu-run` needed): program is `umu-run` or the configured path, the
game exe is arg 0 with **no** `proton run` wrapper, the env contract (`GAMEID`, `STORE=steam`,
`PROTONPATH`, `WINEPREFIX`, `STEAM_COMPAT_DATA_PATH`, `STEAM_COMPAT_APP_ID`, `PROTON_VERB`) is
present, and Aurelia synthesizes no `WINEDLLOVERRIDES` while still passing user env through.
`tests/runner_root_derivation.rs` and `tests/compat_discovery.rs` cover the `derive_runner_root`
→ `PROTONPATH` and component-discovery helpers umu reuses. See [16](Architecture-16-Tests).
