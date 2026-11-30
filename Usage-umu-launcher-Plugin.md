# umu-launcher plugin (Linux only)

> Part of the **[Usage reference](Usage)**. · ← Previous: [Luxtorpeda native-engine plugin (Linux only)](Usage-Luxtorpeda-Plugin) · Next: [Launch scripts](Usage-Launch-Scripts) →

[umu-launcher](https://github.com/Open-Wine-Components/umu-launcher) is the unified launcher
that runs Windows games through Proton **outside** Steam, applying the same Steam Linux
Runtime and per-game protonfixes Steam would. Like [luxtorpeda](Usage-Luxtorpeda-Plugin),
it is an **optional plugin** that is **never bundled**: when you enable it and opt a game in,
Aurelia downloads `umu-run` on the fly into `~/.config/Aurelia/plugins/umu` and wraps the
launch with it (setting `GAMEID` and `PROTONPATH` to the selected Proton). Unlike luxtorpeda,
umu **wraps Proton** rather than replacing it: the game still runs under the Proton build you
choose, just invoked via `umu-run`.

> **On Windows** `aurelia umu install` refuses (there is nothing to run it on) and
> `play --umu` is rejected. `config game <id> --umu` still saves the setting, for a config
> shared with a Linux machine, and notes that it only takes effect on Linux.

Routing is **explicit opt-in per game**: enabling the plugin never changes how an un-pinned
game launches.

```text
aurelia umu enable | disable
aurelia umu install | update
aurelia umu path [<DIR>] [-c|--clear]
aurelia umu status [--json]
aurelia umu uninstall [--json]
```

| Subcommand | Description |
| --- | --- |
| `enable` / `disable` | Master toggle (`umu_enabled`). Off by default. |
| `install` / `update` | Download (or re-download) the latest `umu-run` from GitHub (`Open-Wine-Components/umu-launcher`). Refused when a custom path is set. |
| `path <DIR>` | Point Aurelia at an **existing** umu install (a directory containing `umu-run`, or the `umu-run` binary directly). This **disables the managed download**. Omit the dir to print the current value, or `--clear` to revert to the managed download. |
| `status` | Show enabled state, source (managed vs custom path), and installed version. |
| `uninstall` | Remove the **managed** payload from disk (never touches a custom-path install). |

Pin (or unpin) a game, or force a one-off launch:

```bash
aurelia umu enable                       # off by default
aurelia config game 1245620 --umu        # route this game through umu (Proton via umu-run)
aurelia config game 1245620 --no-umu     # back to normal native/Proton selection
aurelia play 1245620 --umu               # one-off, regardless of per-game config
aurelia play 1245620 --umu --proton GE-Proton9-20   # choose which Proton umu runs
```

The path is stored as `umu_path` in the launcher config. `--umu` is Linux-only and conflicts
with `--windows`/`--native-engine`. It **combines** with `--proton`, which selects the Proton
build umu runs the game through.

### Using another umu, variables and native games

- `play --umu-run <PATH>` uses an existing `umu-run` for one launch (for example Heroic's
  `~/.config/heroic/tools/runtimes/umu/umu_run.py`) without enabling the plugin or
  downloading anything.
- Without a configured path or managed copy, a `umu-run` on `PATH` is used before anything
  is downloaded.
- `play --umu-env KEY=VALUE` passes variables to umu and overrides Aurelia's `GAMEID` and
  `PROTONPATH`.
- Native Linux games launched through umu run in a Steam Linux Runtime container:
  `umu-scout` for 32-bit games, `umu-sniper` otherwise, or the runtime named by
  `--umu-env PROTONPATH=umu-soldier|umu-steamrt4|…`. umu releases older than 1.3 only know
  Proton and reject these runtime names.

```bash
aurelia play 70 --umu-run ~/.config/heroic/tools/runtimes/umu/umu_run.py
aurelia play 70 --umu-env PROTONPATH=umu-steamrt4
```
