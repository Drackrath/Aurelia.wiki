# Configuration

> Part of the **[Usage reference](Usage)**. · ← Previous: [Inventory, wallet & market](Usage-Inventory-Wallet-and-Market) · Next: [Proton & Wine runtimes](Usage-Proton-and-Wine-Runtimes) →

## `config show`

Print the current launcher configuration as JSON (library path, default Proton version,
cloud-sync setting, per-game overrides, …).

```bash
aurelia config show
```

## `config protons`

List detected Proton/Wine runtimes, both Steam-managed runtimes and custom ones under
`compatibilitytools.d`. (See also [`proton list`](Usage-Proton-and-Wine-Runtimes#proton-list), which adds runtimes
available to **download**.)

```bash
aurelia config protons
```

## `config presence`

View or set the Steam **presence** the session daemon announces so it can sync your friends
list and receive chat (see [Friends & chat](Usage-Friends-and-Chat)). Run with no argument to print
the current value.

```text
aurelia config presence [online|offline] [--json]
```

| Value | Meaning |
| --- | --- |
| `offline` (default) | An **invisible** presence: you appear offline to friends, but the daemon still receives your friends list and incoming messages. |
| `online` | You appear **online** to friends while the daemon is running. |

The setting is read when the daemon establishes its session, so after changing it **restart
the daemon** for it to take effect (`aurelia daemon stop`, or `aurelia kill`). The `--json`
output is `{ "chat_presence": "online"|"offline" }`.

```bash
aurelia config presence                 # print the current presence
aurelia config presence online          # appear online to friends
aurelia config presence offline --json  # back to invisible; {"chat_presence":"offline"}
```

## `config language`

View or set the default **Steam API language name** used by
[`achievements`](Usage-Library#achievements) when its `--lang` flag is not given. Run with no
argument to print the current value (unset means `english`). Pass an empty string
to clear it.

```text
aurelia config language [<NAME>] [--json]
```

```bash
aurelia config language            # print the current default (or "english")
aurelia config language german     # set German as the default
aurelia config language ""         # clear it (back to english)
```

The `--json` output is `{ "language": "german"|null }`.

## `config game`

View or set a game's **per-game launch settings**: the Proton/Wine version it runs with
and its platform target. Run with no flags to print the current settings.

```text
aurelia config game <APP_ID> [--proton <VERSION>] [--clear-proton] [--platform <windows|linux>] [--json]
```

| Option | Description |
| --- | --- |
| `--proton <VERSION>` | Pin the Proton/Wine version for this game (a name from [`proton list`](Usage-Proton-and-Wine-Runtimes#proton-list)). Overrides the global default at launch. |
| `--clear-proton` | Remove the per-game version, so the game falls back to the [global default](Usage-Proton-and-Wine-Runtimes#proton-default). |
| `--platform <windows\|linux>` | Force the platform target. `windows` runs through Proton/Wine on Linux. |
| `--native-engine` | Route this game through the [luxtorpeda](Usage-Luxtorpeda-Plugin) native-engine plugin (Linux only, requires `aurelia luxtorpeda enable`). |
| `--no-native-engine` | Clear luxtorpeda routing, back to normal native/Proton selection. |
| `--umu` | Route this game through the [umu-launcher](Usage-umu-launcher-Plugin) plugin (Proton via umu, Linux only, requires `aurelia umu enable`). |
| `--no-umu` | Clear umu routing, back to normal native/Proton selection. |

At launch, the Proton version is resolved in this order: an explicit `play --proton` flag →
this per-game version → the global default (only when the game targets Windows). The
`--json` output is `{ "app_id", "forced_proton_version", "platform_preference", "runner" }`.

```bash
aurelia config game 1245620                          # show current settings
aurelia config game 1245620 --proton GE-Proton9-20   # pin a Proton version
aurelia config game 1245620 --clear-proton           # back to the global default
aurelia config game 1245620 --platform windows
```
