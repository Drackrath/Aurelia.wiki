# Configuration

> Part of the **[Usage reference](Usage)**. · ← Previous: [Inventory, wallet & market](Usage-Inventory-Wallet-and-Market) · Next: [Proton & Wine runtimes](Usage-Proton-and-Wine-Runtimes) →

Every `aurelia config` subcommand at a glance. The settings subcommands print the current
value when run without one, and every subcommand honors `--json`.

| Subcommand | Sets | Default |
| --- | --- | --- |
| [`show`](#config-show) | Prints the whole configuration. | |
| [`protons`](#config-protons) | Lists installed Proton/Wine runtimes. | |
| [`presence`](#config-presence) | Steam presence for friends and chat. | `offline` |
| [`language`](#config-language) (alias `lang`) | Default Steam API language. | unset (system locale, else `english`) |
| [`persona-wait`](#config-persona-wait) | How long `user` waits for Steam's answer. | `30` seconds |
| [`dlc-cache`](#config-dlc-cache) | How long `dlc` caches DLC lists and ownership. | `86400` / `3600` seconds |
| [`country`](#config-country) (alias `cc`) | Default price country. | unset (system locale, else `US`) |
| [`experimental`](#config-experimental) | Unlocks `login --openid` and `login --web-token`. | `false` |
| [`steam-wine-runner`](#config-steam-wine-runner--steam-wine-policy) | Wine/Proton runner of the Steam-Wine. | unset |
| [`steam-wine-policy`](#config-steam-wine-runner--steam-wine-policy) | Global Steam-integration policy for `play --steam`. | `auto` |
| [`install-resume`](#config-install-resume) | Whether the daemon resumes interrupted installs. | `manual` |
| [`platform-switch-install`](#config-platform-switch-install) | When a game switched to another platform downloads that build (Linux). | `play` |
| [`download-limit`](#config-download-limit) | Global download limit in kbit/s. | `off` (no limit) |
| [`daemon-idle-timeout`](#config-daemon-idle-timeout) | Minutes the session daemon may sit idle before it exits. | `off` |
| [`shader-precache`](#config-shader-precache) | Vulkan shader pre-caching before `play` (Linux). | `auto` |
| [`hide-uninstalled-launch-options`](#config-hide-uninstalled-launch-options) | Whether `launch-options` hides entries that aren't installed. | `on` |
| [`anticheat-auto-install`](#config-anticheat-auto-install) | Whether `play` installs a missing Proton anti-cheat runtime. | `on` |
| [`linux-runtime`](#config-linux-runtime) | Whether `play` runs games in a Steam Linux Runtime container. | `on` |
| [`linux-runtime-auto-install`](#config-linux-runtime-auto-install) | Whether `play` installs a missing Steam Linux Runtime. | `on` |
| [`cloud-sync`](#config-cloud-sync) | Whether `play` syncs Steam Cloud saves around a launch. | `on` |
| [`proxy`](#config-proxy) | HTTP(S) proxy. | none (direct connection) |
| [`game`](#config-game) | Per-game launch settings. | |
| [`clear-games`](#config-game) | Resets the per-game settings of every game. | |

## `config show`

Print the current launcher configuration as JSON (library path, default Proton version,
cloud-sync setting, per-game overrides, …).

```bash
aurelia config show
```

## `config protons`

List detected Proton/Wine runtimes, both Steam-managed runtimes (from every Steam library)
and custom ones under `compatibilitytools.d`. Folders without a runnable launcher are
skipped. (See also [`proton list`](Usage-Proton-and-Wine-Runtimes#proton-list), which adds runtimes
available to **download**.)

```bash
aurelia config protons
```

## `config presence`

View or set the Steam **presence** Aurelia announces so it can sync your friends
list and receive chat (see [Friends & chat](Usage-Friends-and-Chat)). Run with no argument to print
the current value.

```text
aurelia config presence [online|offline] [--json]
```

| Value | Meaning |
| --- | --- |
| `offline` (default) | An **invisible** presence: you appear offline to friends, but the daemon still receives your friends list and incoming messages. |
| `online` | You appear **online** to friends while the daemon is running, once a friends or chat command has announced it. |

The setting is read each time a command announces the presence (`friends`, `user`,
`chat open`, …), so a change takes effect with the next such command. Nothing is announced
while the Steam client runs on the same machine, see [Friends & chat](Usage-Friends-and-Chat). The `--json`
output is `{ "chat_presence": "online"|"offline" }`.

```bash
aurelia config presence                 # print the current presence
aurelia config presence online          # appear online to friends
aurelia config presence offline --json  # back to invisible; {"chat_presence":"offline"}
```

## `config persona-wait`

View or set how long [`user`](Usage-Friends-and-Chat#user) waits for Steam's live answer
(online status, current game). Run with no argument to print the current value.

```text
aurelia config persona-wait [<SECONDS>] [--json]
```

| Value | Meaning |
| --- | --- |
| `<SECONDS>` | 1 to 300. Default `30`. |

`user` asks Steam again every 3 seconds and stops as soon as Steam answers, so this is only a
ceiling. It matters for users Steam never answers for (for example some offline friends): their
lookup takes the full wait. The `--json` output is `{ "persona_wait_secs": <n> }`. New in
v0.2.0.

```bash
aurelia config persona-wait          # print the current wait
aurelia config persona-wait 5        # give up after 5 seconds
```

## `config dlc-cache`

View or set how long [`dlc`](Usage-Library#dlc) keeps its
[cached results](Usage-Library#dlc-cache), in seconds. Run with no option to print both
values.

```text
aurelia config dlc-cache [--list <SECONDS>] [--owned <SECONDS>] [--json]
```

| Option | Description |
| --- | --- |
| `--list <SECONDS>` | How long a game's DLC list stays cached. Default `86400` (one day). |
| `--owned <SECONDS>` | How long the account's DLC ownership stays cached. Default `3600` (one hour). A fresh DLC list always checks ownership again. |

`0` means always fetch. The `--json` output is
`{ "dlc_list_cache_secs": <n>, "dlc_owned_cache_secs": <n> }`.

```bash
aurelia config dlc-cache                          # print both cache times
aurelia config dlc-cache --list 86400 --owned 0   # always check ownership live
```

## `config install-resume`

View or set whether the [session daemon](Usage-Session-Daemon) resumes interrupted installs
from the [install backlog](Usage-Installation-and-Maintenance#install-backlog) when it starts.

```text
aurelia config install-resume [manual|auto] [--json]
```

| Value | Meaning |
| --- | --- |
| `manual` (default) | Backlog entries wait for [`install resume`](Usage-Installation-and-Maintenance#install-resume). |
| `auto` | When the daemon starts, it resumes `interrupted` entries one after another. Entries you paused or stopped wait. |

Each entry gets at most 3 automatic attempts, counted when the attempt starts, so an install
that keeps failing (for example not logged in, or a full drive) is left alone after the third
daemon start. A manual `install resume` resets the count. The `--json` output is
`{ "install_resume": "manual" | "auto" }`.

```bash
aurelia config install-resume          # print the current setting
aurelia config install-resume auto     # resume interrupted installs on daemon start
```

## `config platform-switch-install`

View or set when a game switched to another platform with
[`config game --platform`](#config-game) downloads that build. Linux only, since only there
`play` enforces the [per-game platform](Usage-Launching#per-game-platform).

```text
aurelia config platform-switch-install [play|switch] [--json]
```

| Value | Meaning |
| --- | --- |
| `play` (default) | The build downloads on the next `play`. |
| `switch` | `config game --platform` downloads it right away, when the installed build is the other platform's. If that download fails, the platform stays saved and the command reports the error. |

The download is a [platform switch](Usage-Installation-and-Maintenance#platform-switch),
which reuses what both builds share. The `config game --json` output then has
`"platform_installed": true`. The `--json` output of this command is
`{ "platform_switch_install": "play"|"switch" }`.

```bash
aurelia config platform-switch-install          # print the current setting
aurelia config platform-switch-install switch   # download when the platform is set
```

## `config language`

View or set the default **Steam API language name** used for store text and achievement
names ([`info`](Usage-Library#info), [`achievements`](Usage-Library#achievements) and the
[store commands](Usage-Store-and-Discovery)) when their `--lang` flag is not given. Run with
no argument to print the current value. Pass an empty string to clear it. `config lang` is
an alias.

While it is unset, Aurelia uses the system locale (e.g. `de_DE.UTF-8` → `german`,
`pt_BR` → `brazilian`, `es_MX` → `latam`, `zh_TW` → `tchinese`), and English when the locale
is unset, `C` or `POSIX`.

```text
aurelia config language [<NAME>] [--json]
```

```bash
aurelia config language            # print the current default
aurelia config language german     # set German as the default
aurelia config language ""         # clear it (back to the system locale, else english)
```

The `--json` output is `{ "language": "german"|null }`.

## `config country`

View or set the default **price country**, a two-letter ISO code used by
[`info`](Usage-Library#info), [`dlc`](Usage-Library#dlc), [`wishlist`](Usage-Friends-and-Chat#wishlist)
and the [store commands](Usage-Store-and-Discovery) when their `--country` flag is not given.
Run with no argument to print the current value. Pass an empty string to clear it. `config cc`
is an alias. Added in v0.1.37-2.

While it is unset, Aurelia uses the region of the system locale, and `US` when the locale has
none. An invalid code is rejected with `"type": "invalid_input"`.

```text
aurelia config country [<CC>] [--json]
```

```bash
aurelia config country             # "Country: DE", or "Country: auto (system locale, else US)"
aurelia config country DE          # quote prices for Germany by default
aurelia config country ""          # clear it (back to the system locale, else US)
```

The `--json` output is `{ "country": "DE"|null }`.

## `config experimental`

View or set the **experimental-features** gate. While it is off, the experimental login
options [`login --openid`](Usage-Authentication#login) and
[`login --web-token`](Usage-Authentication#web-only-access---web-token) refuse to run. They prove
your identity or enable the web-only commands, but can't create the full session that library,
install and launch need.

```text
aurelia config experimental [true|false] [--json]
```

`AURELIA_EXPERIMENTAL=1` turns the gate on for a single run without saving it. The text output
says so when the variable is set. The `--json` output is
`{ "experimental", "env_override", "effective" }`, where `effective` is what this run uses.

```bash
aurelia config experimental           # print the current setting
aurelia config experimental true      # allow login --openid / --web-token
```

## `config steam-wine-runner` / `steam-wine-policy`

`steam-wine-runner` sets the Wine/Proton runner that hosts the
[Steam-Wine](Usage-Steam-Wine) (Linux and macOS). Pass an empty string
to clear it.
`steam-wine-policy` sets the global default
[Steam integration policy](Usage-Steam-Wine#steam-integration-policy) (`auto`,
`on` or `off`, default `auto`) for games whose own policy is `auto`. Both are described on the
[Steam-Wine](Usage-Steam-Wine) page.

```text
aurelia config steam-wine-runner [<NAME>|""] [--json]
aurelia config steam-wine-policy [auto|on|off] [--json]
```

The `--json` outputs are `{ "steam_wine_runner", "resolved_wine", "steam_wine_supported" }`
and `{ "steam_wine_policy": "Auto"|"Enabled"|"Disabled" }`.

## `config download-limit`

View or set a **global download limit**, in kbit/s (`8000` = 1 MB/s). It caps all depot
downloads of one Aurelia process together: installs, updates, `verify` repairs and Workshop
downloads. Through the [session daemon](Usage-Session-Daemon) that means every download it
runs. `0` or `off` (also `none`, `unlimited`) removes the limit, which is the default.

```text
aurelia config download-limit [<KBIT>|off] [--json]
```

Running downloads pick up a change within about 5 seconds, so you can throttle or unthrottle an
install while it runs. The text output shows the limit in both units, e.g.
`Download limit: 80000 kbit/s (10.0 MB/s)`. The `--json` output is
`{ "download_limit_kbit": <n> }` (`0` = no limit).

```bash
aurelia config download-limit            # print the current limit
aurelia config download-limit 80000      # cap downloads at 80000 kbit/s (10 MB/s)
aurelia config download-limit off        # no limit
```

## `config daemon-idle-timeout`

View or set how many **idle minutes** the [session daemon](Usage-Session-Daemon) waits
before it exits. Idle means no command has used it and no install, move or game is running.
The next command starts a fresh daemon, which logs on to Steam again. `0` or `off` (also
`none`, `never`) keeps the daemon running until `aurelia daemon stop`, which is the default.

```text
aurelia config daemon-idle-timeout [<MINUTES>|off] [--json]
```

A running daemon picks up a change within a minute. If `AURELIA_DAEMON_IDLE_TIMEOUT` is set
in the daemon's environment, it overrides this setting. The `--json` output is
`{ "daemon_idle_timeout_mins": <n> }` (`0` = off).

```bash
aurelia config daemon-idle-timeout          # print the current timeout
aurelia config daemon-idle-timeout 30       # exit after 30 idle minutes
aurelia config daemon-idle-timeout off      # never exit on idle
```

## `config shader-precache`

View or set **Vulkan shader pre-caching** before [`play`](Usage-Launching#shader-pre-caching)
on Linux.

```text
aurelia config shader-precache [auto|off] [--json]
```

| Value | Meaning |
| --- | --- |
| `auto` (default) | Like Steam: replay the game's Steam pipeline cache with `fossilize_replay` before launch, and point the driver shader caches at `steamapps/shadercache/<appid>`. |
| `off` | No pre-caching. Shaders compile while the game runs. |

A change applies to the next launch. The `--json` output is
`{ "shader_precache": "auto"|"off" }`.

## `config hide-uninstalled-launch-options`

View or set whether [`launch-options`](Usage-Depots-and-Branches#launch-options) hides entries
whose executable isn't installed, for an installed game.

```text
aurelia config hide-uninstalled-launch-options [on|off] [--json]
```

| Value | Meaning |
| --- | --- |
| `on` (default) | List only the entries `play` can start. |
| `off` | List every entry. `play` still refuses one whose executable isn't installed. |

The `--json` output is `{ "hide_uninstalled_launch_options": true|false }`.

## `config anticheat-auto-install`

View or set whether [`play`](Usage-Launching#anti-cheat-runtimes) installs a missing
**Proton anti-cheat runtime** (EasyAntiCheat or BattlEye) for a game that ships one, before a
Proton launch, like Steam does. Linux only.

```text
aurelia config anticheat-auto-install [on|off] [--json]
```

| Value | Meaning |
| --- | --- |
| `on` (default) | Download the runtime before the Proton launch. |
| `off` | Never download. Install it yourself with [`proton anticheat`](Usage-Proton-and-Wine-Runtimes#proton-anticheat). |

A change applies to the next launch. The `--json` output is
`{ "anticheat_auto_install": true|false }`.

## `config linux-runtime`

View or set whether [`play`](Usage-Launching#steam-linux-runtime) runs games in a
**Steam Linux Runtime** container, like Steam. Linux only.

```text
aurelia config linux-runtime [on|off] [--json]
```

| Value | Meaning |
| --- | --- |
| `on` (default) | Native games run in the runtime Steam picks for them (Steam Linux Runtime 1.0 unless Steam or you mapped another), and Proton runs in the runtime its `toolmanifest.vdf` requires. |
| `off` | Everything runs on the host, except a native game with its own runtime set by [`config game --linux-runtime`](#config-game). |

umu-launcher and in-Wine Steam launches are never wrapped; luxtorpeda runs in the runtime its
`toolmanifest.vdf` requires. A change applies to
the next launch. The `--json` output is `{ "linux_runtime": true|false }`.

## `config linux-runtime-auto-install`

View or set whether [`play`](Usage-Launching#steam-linux-runtime) installs a missing Steam
Linux Runtime through Steam before the launch. Linux only.

```text
aurelia config linux-runtime-auto-install [on|off] [--json]
```

| Value | Meaning |
| --- | --- |
| `on` (default) | Download the runtime before the launch, like Steam. |
| `off` | Never download. A game whose runtime is missing runs on the host, unless its runtime was picked with `config game --linux-runtime`, which fails the launch. Install a runtime yourself with `aurelia install <APP_ID>` (app ids on the [Launching](Usage-Launching#steam-linux-runtime) page). |

A change applies to the next launch. The `--json` output is
`{ "linux_runtime_auto_install": true|false }`.

```bash
aurelia config linux-runtime off               # no containers at all
aurelia config linux-runtime-auto-install off  # never download a runtime
```

## `config cloud-sync`

View or set whether [`play`](Usage-Launching#play) syncs a game's Steam Cloud saves: down
before the game starts and up after it exits. Default: `on`.

```text
aurelia config cloud-sync [on|off] [--json]
```

`off` makes `play` leave Steam Cloud alone. A manual
[`cloud sync`](Usage-Steam-Cloud#cloud-sync) still works. A single game can differ from the
global setting with [`config game <APP_ID> --cloud-sync <auto|on|off>`](#config-game). The
command lists those per-game overrides below the global value. The change applies to the
next launch. The `--json` output is
`{ "enable_cloud_sync": bool, "game_overrides": { "<APP_ID>": bool } }`.

```bash
aurelia config cloud-sync          # print the setting and per-game overrides
aurelia config cloud-sync off      # play no longer syncs saves
```

## `config proxy`

View or set the **network proxy** for all HTTP(S) traffic: the Steam web endpoints, depot
downloads, and Proton/plugin release lookups. The Steam CM connection itself is not proxied.

```text
aurelia config proxy [<URL>] [-n <LIST>] [--json]
aurelia config proxy --clear
```

| Option | Description |
| --- | --- |
| `<URL>` | Proxy URL, e.g. `http://host:8080`, `http://user:pass@host:8080` or `socks5://host:1080`. An invalid URL is rejected. An empty string removes the proxy. |
| `-n, --no-proxy <LIST>` | Comma-separated hosts/domains that bypass the proxy, e.g. `localhost,127.0.0.1,.internal`. |
| `-c, --clear` | Remove the proxy and the bypass list (back to a direct connection). |

A change takes effect on the next command. A running [session daemon](Usage-Session-Daemon)
keeps its old setting until restarted (`aurelia daemon stop`). An `HTTP_PROXY`, `HTTPS_PROXY`
or `ALL_PROXY` environment variable still overrides this setting. The `--json` output is
`{ "url", "no_proxy" }`.

```bash
aurelia config proxy                                   # print the current proxy
aurelia config proxy socks5://127.0.0.1:1080 -n localhost
aurelia config proxy --clear
```

## `config game`

View or set a game's **per-game launch settings**: the Proton/Wine version it runs with,
its platform target, its launch options, its Steam Cloud sync, its Wine prefix and its Steam
Linux Runtime. Run with no flags to print the current settings.

```text
aurelia config game <APP_ID> [-p <VERSION>] [-P] [-t <windows|linux>] [-T] [--launch-options <LINE> | --no-launch-options]
                    [--cloud-sync <auto|on|off>] [--prefix <DIR> | --no-prefix]
                    [--linux-runtime <auto|none|scout|soldier|sniper|steamrt4>] [--json]
```

| Option | Description |
| --- | --- |
| `-p, --proton <VERSION>` | Pin the Proton/Wine version for this game (a name from [`proton list`](Usage-Proton-and-Wine-Runtimes#proton-list)). Overrides the global default at launch. |
| `-P, --clear-proton` | Remove the per-game version, so the game falls back to the [global default](Usage-Proton-and-Wine-Runtimes#proton-default). |
| `-t, --platform <windows\|linux>` | Force the platform target. `windows` runs through Proton/Wine on Linux. On Linux, `play` then runs only that build: a build Steam swapped for the other platform is installed again first (not with `--no-update`), and a missing one fails with `build_not_installed`. See [Per-game platform](Usage-Launching#per-game-platform) and [`platform-switch-install`](#config-platform-switch-install). |
| `-T, --no-platform` | Clear the platform preference (back to auto-detection). |
| `-n, --native-engine` | Route this game through the [luxtorpeda](Usage-Luxtorpeda-Plugin) native-engine plugin (Linux only, requires `aurelia luxtorpeda enable`). |
| `-N, --no-native-engine` | Clear luxtorpeda routing, back to normal native/Proton selection. |
| `-u, --umu` | Route this game through the [umu-launcher](Usage-umu-launcher-Plugin) plugin (Proton via umu, Linux only, requires `aurelia umu enable`). |
| `-U, --no-umu` | Clear umu routing, back to normal native/Proton selection. |
| `-s, --launch-script <PATH>` / `-S, --no-launch-script` | Set or clear the per-game [launch script](Usage-Launch-Scripts). |
| `-r, --steam-wine <auto\|on\|off>` / `-m, --steam-prefix-mode <shared\|per-game>` | Per-game [Steam-Wine](Usage-Steam-Wine) settings. |
| `--launch-options <LINE>` | Steam-style [launch options](Usage-Launching#launch-options) for this game, e.g. `"PROTON_LOG=1 gamemoderun %command% -windowed"`. Checked before saving; a malformed line is refused. A value starting with `-` is fine. |
| `--no-launch-options` | Clear this game's launch options. |
| `--cloud-sync <auto\|on\|off>` | Steam Cloud sync around `play` for this game. `auto` (the default) follows [`config cloud-sync`](#config-cloud-sync), `on` and `off` override it. |
| `--prefix <DIR>` | Keep this game's Proton/Wine data in `DIR` instead of the library's `steamapps/compatdata/<APP_ID>` folder (see [Custom prefix](#custom-prefix) below). |
| `--no-prefix` | Go back to Steam's `compatdata` folder. |
| `--linux-runtime <RUNTIME>` | [Steam Linux Runtime](Usage-Launching#steam-linux-runtime) container for this game: `auto` (what Steam would use, the default), `none` (run on the host), or `scout` (1.0), `soldier` (2.0), `sniper` (3.0), `steamrt4` (4.0). For Proton games only `none` changes anything, since Proton picks its own runtime. |
| `--clear` | Reset **all** of this game's per-game settings to defaults. |

On Windows and macOS, the Linux-only settings (`--proton`, `--platform linux`, `--native-engine`,
`--umu`, `--steam-wine on`, `--steam-prefix-mode`, `--prefix`) are still saved, since a config may be
shared with a Linux machine, but a note says they only take effect on Linux. `--linux-runtime`
is saved silently and has no effect off Linux.

`aurelia config clear-games [-y]` resets the per-game settings of **every** game (`-y, --yes`
skips the confirmation).

At launch, the Proton version is resolved in this order: an explicit `play --proton` flag →
this per-game version → the global default (only when the game targets Windows). The
`--json` output is `{ "app_id", "forced_proton_version", "platform_preference", "runner",
"launch_script", "steam_wine_policy", "steam_prefix_mode", "launch_options", "cloud_sync",
"cloud_sync_effective", "prefix_dir", "wine_prefix", "platform_installed", "linux_runtime",
"linux_runtime_effective" }`. `cloud_sync` is the per-game override
(`true`, `false`, or `null` for `auto`) and `cloud_sync_effective` what `play` will do.
`prefix_dir` is the custom folder (`null` when unset) and `wine_prefix` the Wine prefix the
game ends up with either way. `platform_installed` is `true` when this call downloaded the
build for a new `--platform` (see
[`platform-switch-install`](#config-platform-switch-install)). `linux_runtime` is the
per-game choice and `linux_runtime_effective` the runtime a native launch would use
(`scout`, `soldier`, `sniper`, `steamrt4`, or `none` for the host, always `none` off Linux).

### Custom prefix

By default a Windows game's Proton data lives in `steamapps/compatdata/<APP_ID>` of the
library the game is installed in, as with Steam. `--prefix <DIR>` moves it for one game:
`DIR` takes the place of that folder (it is what Proton receives as
`STEAM_COMPAT_DATA_PATH`), so the Wine prefix itself is `DIR/pfx`. Launches and
[`cloud sync`](Usage-Steam-Cloud#cloud-sync) both use it, so saves are read from and
written to the same place the game runs in.

A relative `DIR` is resolved against the directory you ran the command in and stored as an
absolute path. Setting a custom prefix does not move an existing prefix. Copy the old
`compatdata/<APP_ID>` folder to `DIR` yourself to keep its saves and settings. A game with a
custom prefix always has its own prefix, whatever `--steam-prefix-mode` says.

```bash
aurelia config game 1245620                          # show current settings
aurelia config game 1245620 --proton GE-Proton9-20   # pin a Proton version
aurelia config game 1245620 --clear-proton           # back to the global default
aurelia config game 1245620 --platform windows
aurelia config game 1245620 --launch-options "gamemoderun %command% -novid"
aurelia config game 1245620 --cloud-sync off         # never sync this game's saves on play
aurelia config game 1245620 --prefix ~/Games/Prefixes/Elden
aurelia config game 1245620 --no-prefix              # back to compatdata
aurelia config game 70 --linux-runtime none          # run on the host, outside the container
```
