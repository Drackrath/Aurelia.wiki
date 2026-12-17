# Launching

> Part of the **[Usage reference](Usage)**. · ← Previous: [Installation & maintenance](Usage-Installation-and-Maintenance) · Next: [Depots & branches](Usage-Depots-and-Branches) →

## `play`

Launch a game and wait for it to exit. Requires an active session. If Steam Cloud sync is
enabled, saves are synced down before launch and up afterward. Turn that off globally with
[`config cloud-sync`](Usage-Configuration#config-cloud-sync) or for one game with
[`config game --cloud-sync`](Usage-Configuration#config-game).

**Licence check.** Before updating or starting anything, `play` makes sure the signed-in
account may play the game. A game on your owned list (free licences included) passes at
once. For any other installed game, Aurelia asks Steam: first whether it is shared with you
through Steam Family, then for an ownership ticket (which covers free games you've never
played). If neither confirms a licence, `play` refuses with error type `access_denied` and
nothing is updated or spawned. Files on disk, such as an appmanifest's `LastOwner`, are never
taken as proof of a licence.

**Steam by default for Steamworks games.** When you pass neither `--steam` nor
`--steam-mode`, `play` looks in the install folder for the Steamworks API
(`steam_api.dll`, `steam_api64.dll`, `libsteam_api.so`, `libsteam_api.dylib`) and for an
executable wrapped in SteamStub DRM. Such games usually quit or fail to start without a
running Steam client, so `play` launches them as with `--steam` when the host Steam client
is installed, and says so:

```text
Steam: Example Game uses the Steamworks API; starting Steam for it (`--steam-mode none` launches without)
```

This doesn't depend on whether Steam is already running. Pass `--steam-mode none` to launch
one of these games without Steam. Without a host Steam install, the game runs standalone
with a warning that it may need the Steam client.

```text
aurelia play <APP_ID> [-p <PROTON>] [-w] [-s] [-t <PLATFORM>] [-m <STEAM_MODE>] [-n | -u] [--umu-run <PATH>] [--umu-env <KEY=VALUE>]...
             [-x <PATH> | -X] [--launch-option <ID>] [-N] [-k] [-L <SECS>]
```

| Option | Description |
| --- | --- |
| `-p, --proton <PROTON>` | Force a specific Proton/Wine runner (Linux only). Implies a Windows target. |
| `-w, --windows` | Run the Windows executable directly with no Proton/Wine layer. **Windows hosts only**: rejected on Linux, where a Windows `.exe` can't be run natively. |
| `-s, --steam` | Launch with real Steam integration so Steamworks/DRM work. Prefers the host Steam client (Proton's `lsteamclient` bridge, started silently if not running). When no host Steam is installed it falls back to the [Steam-Wine](Usage-Steam-Wine) inside Wine. Without it, the game runs standalone, unless it ships Steamworks (see above). Implied for Family-Shared games, which require Steam to authorise the borrowed licence. The host-vs-in-Wine choice is configurable, see [`config steam-wine-policy`](Usage-Steam-Wine). |
| `-t, --platform <PLATFORM>` | Run this installed build for this launch: `linux` (native) or `windows` (via Proton on Linux, via the in-Wine Steam on macOS), overriding auto-detection and the [per-game platform](#per-game-platform). See [`launch-targets`](#launch-targets). `linux` can't be combined with `--proton`. `windows` for a game with no Windows build installed fails with error type `build_not_installed` (exit code 88) instead of falling back to the Linux build. |
| `-m, --steam-mode <STEAM_MODE>` | Steam integration for a Windows build, for this launch only: `wine` (Steam-Wine client), `host` (bridge to host Steam) or `none` (standalone). Overrides the configured [Steam-Wine policy](Usage-Steam-Wine#steam-integration-policy). `host` implies `--steam`, `none` turns it off. On macOS only `runtime` is accepted. |
| `-n, --native-engine` | Route this launch through the [luxtorpeda](Usage-Luxtorpeda-Plugin) native-engine plugin (Linux only). Installs the plugin on first use. Conflicts with `--proton`/`--windows`. |
| `-u, --umu` | Wrap this launch through the [umu-launcher](Usage-umu-launcher-Plugin) plugin (Proton via `umu-run`, Linux only). Installs the plugin on first use. Combine with `--proton` to pick the Proton build umu runs. Conflicts with `--windows`/`--native-engine`. |
| `--umu-run <PATH>` | Run this launch through an existing umu-launcher, such as Heroic's: the executable (under any name) or a directory holding `umu-run`. Implies `--umu`. The plugin doesn't need to be enabled and nothing is downloaded. See [Using another umu](Usage-umu-launcher-Plugin#using-another-umu). |
| `--umu-env <KEY=VALUE>` | Pass a variable to umu-launcher, e.g. `PROTONPATH=umu-scout`. Repeatable. Overrides Aurelia's own `GAMEID` and `PROTONPATH`. Implies `--umu`. |
| `-x, --script <PATH>` | Wrap this launch with a specific [launch script](Usage-Launch-Scripts), overriding the per-game config and the auto-detected script. |
| `-X, --no-script` | Bypass all launch scripts for this launch. |
| `--launch-option <ID>` | Start this entry from [`launch-options`](Usage-Depots-and-Branches#launch-options), by its id, instead of the default one. Refused before any update if the id doesn't exist, if it starts a different build than `--platform`/`--proton` ask for, or if its executable isn't installed. |
| `-N, --no-update` | Skip the automatic update check and install before launching. Ignored for Family-Shared games, where the update is mandatory. The old spelling `--noupdate` still works as an alias. |
| `-k, --skip-shaders` | Launch without pre-compiling Vulkan shaders first (like Steam's "Skip"), see [Shader pre-caching](#shader-pre-caching). |
| `-L, --launch-timeout <SECS>` | For a game launched through the in-Wine Steam (one that lives in that Steam's own library, or a Windows build on macOS), how long to wait for the game to appear (default 300). Time Steam spends processing Vulkan shaders doesn't count. |

Platform behavior:

- **On Windows**, games always run natively (there is no Proton/Wine layer), so plain
  `aurelia play <APP_ID>` works and `--windows` is implied. The Linux-only flags are
  refused up front with an explanation: `--proton`, `--platform linux`,
  `--steam-mode wine`, `--umu` and `--native-engine`. For Steamworks/DRM, use
  `--steam` with your installed Steam client.
  A game that needs **administrator rights** (for example one with a kernel-level
  anti-cheat) is started again through the Windows **UAC prompt**, like Steam does. Declining
  the prompt fails the launch. Environment variables Aurelia sets for the game (such as
  `SteamAppId`) don't reach a game started this way, so it finds its app id through
  `steam_appid.txt`, and its output isn't saved to the launch log.
- **On Linux**, native Linux builds run directly. Windows builds run through Proton/Wine.
  Use `--proton <ver>` to pin a specific runner (see `config protons` for available names).
  Both run in a [Steam Linux Runtime container](#steam-linux-runtime) by default, like
  Steam.
  The launch entry is chosen by the **installed depot**: Aurelia picks the executable that
  actually exists on disk, so a game installed as a native Linux build runs natively even if
  `--proton` is passed.
  A Windows build's Proton prefix (`steamapps/compatdata/<appid>`) lives in the Steam
  library the game is installed in, as with Steam itself. If an older Aurelia already made a
  prefix for that game in the configured library, the launch warns with both paths:
  move the old folder to the new location to keep its saves. A game can use a folder of
  your choice instead, see [`config game --prefix`](Usage-Configuration#custom-prefix).
- **On macOS**, native macOS builds run directly. When Steam names an `.app` bundle as the
  executable, Aurelia runs the binary the bundle's `Info.plist` names in
  `CFBundleExecutable` (or the one named after the bundle), started in `/` like
  LaunchServices does. A Windows build only runs through the
  [Steam-Wine](Usage-Steam-Wine): plain `play` of a game installed as
  a Windows build hands it to the in-Wine Steam (`steam.exe -applaunch`), so the runtime
  must be installed and its runner set. `--steam-mode host`/`none`, `--proton`,
  `--platform linux`, `--umu` and `--native-engine` are refused. `--steam` with a native
  Mac build starts the Steam app in the background if it isn't running.
- **Working directory:** a game starts where Steam starts it: in the launch entry's
  `workingdir` when it has one, otherwise in the install folder (not the executable's
  folder). A missing `workingdir` inside the install folder is created first, as Steam
  does. Paths in a launch entry are always read inside the install folder, even with a
  leading `/` or `\`. Under Proton, Aurelia looks for the game's own DLLs (for its DLL
  overrides) next to the executable.
- **`steam_appid.txt`:** Aurelia writes a `steam_appid.txt` with the app id into the folder
  the game starts in, only when none exists. A file the game ships with is never replaced.

Steam integration (`--steam`):

- **Standalone (default):** the game runs without a Steam client. Works for owned games with
  lenient DRM. Steam DRM and Steamworks online features are unavailable.
- **With `--steam`:** Aurelia provides a real Steam client so DRM/Steamworks work. It resolves
  the source from the [`steam-wine-policy`](Usage-Steam-Wine) (global default, or the
  per-game policy set with `config game <id> --steam-wine`):
  - **`auto` (default):** use the **host** Steam client when one is installed (starting it
    silently), otherwise fall back to the **Steam-Wine inside Wine** (see below).
  - **`on`:** always use the Steam-Wine client, even if a host Steam exists.
  - **`off`:** host Steam only, never the Steam-Wine client.

  The in-Wine fallback requires the runtime to be installed first
  (`aurelia steam-wine install`). If neither a host Steam nor the Steam-Wine client is
  available, the launch runs standalone and DRM-protected games will not start.

  **Which host Steam.** On Linux a host Steam counts as installed only when a real client is
  there: `steam` on `PATH`, a Steam folder with `steam.sh` or `ubuntu12_32/steam`, or the
  Flatpak `com.valvesoftware.Steam`. A leftover folder that only holds `steamapps` doesn't
  count, so `auto` falls back to the Steam-Wine client instead. With several Steam installs
  (native, Flatpak, Snap), Aurelia uses the one you signed in to most recently. To start it,
  Aurelia runs `flatpak run com.valvesoftware.Steam` for a Flatpak install, otherwise `steam`
  from `PATH`, otherwise the install's own `steam.sh`. It never runs `steam.sh` from inside a
  Flatpak or Snap folder.

  On macOS, Steam counts as running when your user has a `steam_osx` process. Aurelia starts
  it in the background with `open -g -b com.valvesoftware.steam --args -silent`.

Required for Steamworks online features and for **Family-Shared** games (where `--steam` is
forced on).

**When Aurelia overrides your choice.** A borrowed licence can only be authorised by a
running Steam client, so `--steam-mode none` (or "No Steam" in a frontend) can't be honoured
for a Family-Shared game. The same applies when Aurelia couldn't confirm the licence's
family status (Steam issued an ownership ticket but the Family lookup failed). In those cases
the launch still uses Steam, logs a warning, prints a notice and, with `--json`, adds the
reason to the result:

```json
{"app_id":792100,"name":"7 Billion Humans","status":"finished","steam_forced":"family-shared"}
```

`steam_forced` is `family-shared` or `licence-unconfirmed`, and is absent when the requested
mode was used. Owned games, including free games claimed into your library, are never
forced onto Steam.

```bash
aurelia play 1245620                 # native on Windows / auto on Linux, standalone
aurelia play 1245620 --windows       # Windows host: force native execution
aurelia play 1245620 --proton experimental   # Linux: pin a Proton version
aurelia play 1245620 --steam         # real Steam integration (host, else Steam-Wine client)
aurelia play 1245620 --platform linux        # Linux: run the native build
aurelia play 1245620 --steam-mode wine    # Linux/macOS: this launch via the in-Wine Steam
aurelia play 70 --umu-run ~/.config/heroic/tools/runtimes/umu/umu_run.py   # Linux: Heroic's umu
aurelia play 1245620 -v              # show progress/debug logs while it launches
```

With `-v`, `play` logs each launch step (library scan, DRM check, runner, prefix, the final
command). When the command runs through the [session daemon](Usage-Session-Daemon), it also
shows the daemon's own activity (reconnects, heartbeats), prefixed `[daemon]`. The game's own
stdout/stderr are saved per launch, see [Files & locations](Usage-Files-and-Locations).

### Launch options

Per-game launch options work like Steam's "Launch Options" field. Set them with
[`config game --launch-options`](Usage-Configuration#config-game):

```bash
aurelia config game 1245620 --launch-options "-windowed -novid"
aurelia config game 1245620 --launch-options "PROTON_LOG=1 gamemoderun %command% -windowed"
aurelia config game 1245620 --no-launch-options
```

- **Without `%command%`**, every word is an extra argument for the game.
- **With `%command%`**, the line is split around it:
  - leading `NAME=value` words set environment variables for the game (they win over the
    values Aurelia or the runner would set);
  - the remaining words before `%command%` are wrappers, run outermost first, with the game
    command (Proton, Wine, umu or the native binary) as their arguments;
  - words after `%command%` are extra game arguments.
- Quoting follows shell rules: `'single'`, `"double"` (with `\"` escapes) and `\ ` keep spaces
  inside one word. There is no `$VAR` expansion and no `&&`.
- `-mangohud` / `--mangohud` turn MangoHud on and are not passed to the game.
- The line is checked when you save it: an unterminated quote or a second `%command%` is
  refused and the old setting stays.
- A wrapper that isn't installed stops the launch before anything starts, with
  `launch option wrapper '<name>' was not found in PATH`.
- Options apply after the preflight checks and before a [launch script](Usage-Launch-Scripts),
  so a launch script receives the complete wrapped command. A game in a
  [Steam Linux Runtime container](#steam-linux-runtime) is already wrapped by then, so
  wrappers run on the host, outside the container.
- **Windows hosts** (direct launches without Proton) only use the extra game arguments;
  environment variables and wrappers are ignored there with a warning.

### Shader pre-caching

On Linux, before a game starts, `play` processes its Vulkan shaders the way Steam's
"Processing Vulkan shaders" step does: it replays the game's Steam pipeline cache
(`steamapps/shadercache/<appid>`) with `fossilize_replay` and points the driver shader caches
(Mesa, NVIDIA, DXVK) at that folder. Progress is shown as
`Processing Vulkan shaders: <done> / <total>` on stderr (with `--json`, as
`{"event":"shaders",…}` lines). A replay runs only when the cache or the GPU driver changed
since the last one, and nothing happens for a game without a pipeline cache. If
`fossilize_replay` isn't found (it ships with Steam, or set `AURELIA_FOSSILIZE_REPLAY` to its
path) or the replay fails, the game launches anyway and compiles shaders while it runs.

Skip it for one launch with `--skip-shaders`, or turn it off with
[`config shader-precache off`](Usage-Configuration#config-shader-precache). Run it on its own
with [`shaders`](#shaders).

### Anti-cheat runtimes

On Linux, a Windows game launched through Proton that ships **EasyAntiCheat** or
**BattlEye** needs Steam's matching Proton anti-cheat runtime. `play` looks for the
anti-cheat in the game folder and, if the runtime is missing, installs it before the launch,
like Steam (shown with `-v`). If that fails, or Aurelia is offline, the game launches anyway
with a warning that its anti-cheat may refuse to start.
Each Proton launch then points Proton at the installed runtime (`PROTON_EAC_RUNTIME`,
`PROTON_BATTLEYE_RUNTIME`).

Turn the download off with
[`config anticheat-auto-install off`](Usage-Configuration#config-anticheat-auto-install) and
install runtimes yourself with [`proton anticheat`](Usage-Proton-and-Wine-Runtimes#proton-anticheat).

### Steam Linux Runtime

On Linux, `play` runs games in Valve's Steam Linux Runtime containers (pressure-vessel), as
Steam does:

- **Native Linux games** run in the runtime Steam would pick for them: your Steam
  compatibility tool mapping for the game first, then Steam's own mapping list, then the
  game's own mapping in its app info, otherwise Steam Linux Runtime 1.0 (scout, which runs
  on top of soldier). A mapping to the legacy Steam runtime runs the game on the host.
- **Proton** runs in the runtime its `toolmanifest.vdf` requires (for example sniper or
  4.0). Proton is then started with `waitforexitandrun` so the container lives as long as
  the game.

| Runtime | App id |
| --- | --- |
| Steam Linux Runtime 1.0 (scout) | 1070560 |
| Steam Linux Runtime 2.0 (soldier) | 1391110 |
| Steam Linux Runtime 3.0 (sniper) | 1628350 |
| Steam Linux Runtime 4.0 | 4183110 |

A runtime that is missing is installed through Steam before the launch (scout also needs
soldier). If that fails, Aurelia is offline or the download is turned off, the game runs on
the host with a warning.
A runtime picked explicitly with `config game --linux-runtime` that still isn't installed
stops the launch instead and names the app to install.

Launches through umu-launcher or the in-Wine Steam are never wrapped, since they bring their
own setup. A [luxtorpeda](Usage-Luxtorpeda-Plugin) launch runs in the runtime its
`toolmanifest.vdf` requires, like Proton. The container receives `STEAM_COMPAT_APP_ID`,
`STEAM_COMPAT_TOOL_PATHS`, `STEAM_COMPAT_LIBRARY_PATHS`, `STEAM_COMPAT_INSTALL_PATH` and
`STEAM_COMPAT_CLIENT_INSTALL_PATH` unless they are already set.

`play` prints `Running in Steam Linux Runtime 3.0 (sniper)` (and `Installing …` /
`Installed …` around a download) on stderr. With `--json` these are
`{"event":"linux_runtime","state":…,"runtime":"sniper","name":…,"runtime_app_id":1628350}`
lines, where `state` is `installing`, `progress` (with `bytes_downloaded`, `total_bytes`,
`percent`), `installed`, `install_failed` (with `error`) or `applied`. Frontends can check
for the `play.linux_runtime` feature in [`capabilities`](Usage-Global-Behavior#capabilities).

When a Windows build runs through Wine without a container, or a native game's runtime is
missing, `play` says so on stderr, for example
`Running on the host, not in a Steam Linux Runtime container: the runner is not a Proton build`.
With `--json` that is `{"event":"linux_runtime","state":"host","reason":…,"message":…}`,
where `reason` is one of:

| `reason` | Why |
| --- | --- |
| `disabled` | `config linux-runtime off`, or `config game --linux-runtime none`. |
| `runner-not-proton` | The runner is a plain Wine build, not Proton. |
| `no-toolmanifest` | The Proton build names no Steam runtime in its `toolmanifest.vdf`. |
| `not-installed` | The runtime is missing and couldn't be installed. |

**Host libraries.** On the host, Wine and Proton use the system's libraries instead of the
container's. Install the 32- and 64-bit FreeType, GnuTLS, Vulkan loader and OpenGL
libraries, or errors such as missing FreeType or GnuTLS appear at launch. Distribution
packages that build Aurelia without the runtime containers (for example nixpkgs outside an
FHS environment) should provide them. `aurelia doctor` reports
whether the sniper runtime is installed and turned on.

Turn containers off with [`config linux-runtime off`](Usage-Configuration#config-linux-runtime),
stop the downloads with
[`config linux-runtime-auto-install off`](Usage-Configuration#config-linux-runtime-auto-install),
or choose per game with [`config game --linux-runtime`](Usage-Configuration#config-game).

### Per-game platform

A game with a platform set by [`config game --platform`](Usage-Configuration#config-game)
runs only that build on Linux. Steam can swap a game that ships both a Linux and a Windows
build to the other platform. When the installed depots are the other platform's, `play`
first installs the pinned build again (a
[platform switch](Usage-Installation-and-Maintenance#platform-switch)) into the same library,
stopping and restarting Steam
around the install so it doesn't swap it back. It prints a notice, and with `--json` adds
`{"event":"platform_install","state":"started"|"finished"|"failed","app_id":…,"platform":…}`
lines. With `--no-update`, or when the pinned build isn't on disk at all, `play` fails with
error type `build_not_installed` (exit code 88) instead of running the other build.
`play --platform` overrides the pin for one launch. With
[`config platform-switch-install switch`](Usage-Configuration#config-platform-switch-install)
the download already happens when the platform is set. Frontends can check for the
`play.pinned_platform` feature in [`capabilities`](Usage-Global-Behavior#capabilities).

---

## `shaders`

Pre-compile a game's Vulkan shaders now, as [`play`](#shader-pre-caching) does before a launch.
Linux only. Requires an active session and an installed game in a Steam library.

```text
aurelia shaders <APP_ID> [-f] [--json]
```

| Option | Description |
| --- | --- |
| `-f, --force` | Replay again even if nothing changed since the last run. |

When there is nothing to do, it prints the reason (for example
`no Vulkan pipeline cache for this game` or `shaders already processed`). The `--json` result
is `{ "app_id", "status": "processed"|"skipped", "done", "total", "reason", "cache" }`.

```bash
aurelia shaders 1245620
aurelia shaders 1245620 --force
```

---

## `launch-targets`

List the ways an installed game can be launched: each installed build (native Linux, native
macOS or Windows) and, for a Windows build, each Steam mode, with the `play` flags that
select it and which one plain `play` would pick. Requires an active session.

```text
aurelia launch-targets <APP_ID> [-s] [--json]
```

| Option | Description |
| --- | --- |
| `-s, --steam` | Compute the default as for `play --steam`. |

The default matches plain `play`: the same [licence check](#play) runs first, and a game
that ships Steamworks or SteamStub defaults to a host-Steam target when host Steam is
installed (`windows-host`, or `linux-host` for a native build).

Targets are `linux`, `macos`, `windows-wine`, `windows-host` and `windows-standalone`. A
target that can't run yet names what it needs (`build`, `steam-wine` or `host-steam`).
Each host lists only what it can run: on Linux `linux` and the three Windows targets, on
Windows only `windows-host` and `windows-standalone`, on macOS only `macos` and
`windows-wine`. The `macos` target has no flags, since plain `play` picks the Mac build.

```text
Launch targets for Example Game (* = default):
   windows-wine         (needs steam-wine)
 * windows-host         aurelia play 1245620 --platform windows --steam-mode host
   windows-standalone   aurelia play 1245620 --platform windows --steam-mode none
```

JSON: `{ "app_id", "targets": [{ "id", "platform", "steam_mode", "flags", "available",
"missing", "default" }] }`.

```bash
aurelia launch-targets 1245620
aurelia launch-targets 1245620 --steam --json
```

---

## `running`

List the games Aurelia is currently running (launched via `aurelia play`), as an
`AppId / Pid / Name` table. Records whose process has already exited are pruned, so the list
reflects what's actually live. This also works on macOS.

```text
aurelia running [--json]
```

```bash
aurelia running
aurelia running --json
```

## `stop`

Stop a running game previously launched with `aurelia play`. Omitting the app id lists the
running games (same as [`running`](#running)).

```text
aurelia stop [<APP_ID>] [--force]
```

| Option | Description |
| --- | --- |
| `-f, --force` | Kill the game immediately (SIGKILL) instead of asking it to exit gracefully first. Use when a game is hung and ignores a normal stop. |

A normal stop asks the game to exit cleanly (so it can save). `--force` terminates it at once.
Either way Aurelia sweeps the game's whole process tree, including Proton's re-parented
`steam.exe`/`wineserver`/game processes (matched by `STEAM_COMPAT_APP_ID`), so nothing is
left behind.

```bash
aurelia stop                # list running games
aurelia stop 1245620        # graceful stop
aurelia stop 1245620 --force   # force-kill a hung game
```
