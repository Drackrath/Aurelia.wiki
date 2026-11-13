# Configuration

> Part of the **[Usage reference](Usage)**. · ← Previous: [Inventory, wallet & market](Usage-Inventory-Wallet-and-Market) · Next: [Proton & Wine runtimes](Usage-Proton-and-Wine-Runtimes) →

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

## `config game`

View or set a game's **per-game launch settings**: the Proton/Wine version it runs with
and its platform target. Run with no flags to print the current settings.

```text
aurelia config game <APP_ID> [-p <VERSION>] [-P] [-t <windows|linux>] [-T] [--json]
```

| Option | Description |
| --- | --- |
| `-p, --proton <VERSION>` | Pin the Proton/Wine version for this game (a name from [`proton list`](Usage-Proton-and-Wine-Runtimes#proton-list)). Overrides the global default at launch. |
| `-P, --clear-proton` | Remove the per-game version, so the game falls back to the [global default](Usage-Proton-and-Wine-Runtimes#proton-default). |
| `-t, --platform <windows\|linux>` | Force the platform target. `windows` runs through Proton/Wine on Linux. |
| `-T, --no-platform` | Clear the platform preference (back to auto-detection). |
| `-n, --native-engine` | Route this game through the [luxtorpeda](Usage-Luxtorpeda-Plugin) native-engine plugin (Linux only, requires `aurelia luxtorpeda enable`). |
| `-N, --no-native-engine` | Clear luxtorpeda routing, back to normal native/Proton selection. |
| `-u, --umu` | Route this game through the [umu-launcher](Usage-umu-launcher-Plugin) plugin (Proton via umu, Linux only, requires `aurelia umu enable`). |
| `-U, --no-umu` | Clear umu routing, back to normal native/Proton selection. |
| `-s, --launch-script <PATH>` / `-S, --no-launch-script` | Set or clear the per-game [launch script](Usage-Launch-Scripts). |
| `-r, --steam-runtime <auto\|on\|off>` / `-m, --steam-prefix-mode <shared\|per-game>` | Per-game [Windows Steam runtime](Usage-Windows-Steam-Runtime) settings. |
| `--clear` | Reset **all** of this game's per-game settings to defaults. |

On Windows, the Linux-only settings (`--proton`, `--platform linux`, `--native-engine`,
`--umu`, `--steam-runtime on`, `--steam-prefix-mode`) are still saved, since a config may be
shared with a Linux machine, but a note says they only take effect on Linux.

`aurelia config clear-games [-y]` resets the per-game settings of **every** game (`-y, --yes`
skips the confirmation).

At launch, the Proton version is resolved in this order: an explicit `play --proton` flag →
this per-game version → the global default (only when the game targets Windows). The
`--json` output is `{ "app_id", "forced_proton_version", "platform_preference", "runner" }`.

```bash
aurelia config game 1245620                          # show current settings
aurelia config game 1245620 --proton GE-Proton9-20   # pin a Proton version
aurelia config game 1245620 --clear-proton           # back to the global default
aurelia config game 1245620 --platform windows
```
