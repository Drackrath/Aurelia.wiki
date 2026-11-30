# Luxtorpeda native-engine plugin (Linux only)

> Part of the **[Usage reference](Usage)**. · ← Previous: [Windows Steam runtime](Usage-Windows-Steam-Runtime) · Next: [umu-launcher plugin (Linux only)](Usage-umu-launcher-Plugin) →

[Luxtorpeda](https://codeberg.org/luxtorpeda/luxtorpeda) is an **optional plugin** that runs
supported games on native Linux engines (GZDoom, OpenMW, devilutionX, …) instead of
Proton/Wine. It is a separate GPL-2.0 program and is **never bundled or linked into Aurelia**:
when you enable the feature and opt a game in, Aurelia downloads the client on the fly into
`~/.config/Aurelia/plugins/luxtorpeda` and invokes it over a process boundary, the same way
Steam invokes a compatibility tool. The binary therefore stays lean.

> **On Windows** `aurelia luxtorpeda install` refuses (there is nothing to run it on) and
> `play --native-engine` is rejected. `config game <id> --native-engine` still saves the setting, for a config
> shared with a Linux machine, and notes that it only takes effect on Linux.

Routing is **explicit opt-in per game**: enabling the plugin never changes how an
un-pinned game launches.

```text
aurelia luxtorpeda enable | disable
aurelia luxtorpeda install | update
aurelia luxtorpeda path [<DIR>] [-c|--clear]
aurelia luxtorpeda status [--json]
aurelia luxtorpeda uninstall [--json]
```

| Subcommand | Description |
| --- | --- |
| `enable` / `disable` | Master toggle (`luxtorpeda_enabled`). Off by default. |
| `install` / `update` | Download (or re-download) the latest luxtorpeda client. Refused when a custom path is set. |
| `path <DIR>` | Point Aurelia at an **existing** luxtorpeda install (a dir containing `toolmanifest.vdf`). This **disables the managed download**: that install is used as-is. Omit the dir to print the current value, or `--clear` to revert to the managed download. |
| `status` | Show enabled state, source (managed vs custom path), and installed version. |
| `uninstall` | Remove the **managed** payload from disk (never touches a custom-path install). |

## Custom install (skip the download)

If you already have luxtorpeda installed (e.g. in Steam's `compatibilitytools.d`), point
Aurelia at it instead of downloading a second copy. When a custom path is set, enabling the
plugin never prompts for or performs a download:

```bash
aurelia luxtorpeda path ~/.local/share/Steam/compatibilitytools.d/luxtorpeda
aurelia luxtorpeda enable        # "Using your configured install ... (no download)"
aurelia luxtorpeda path --clear  # revert to the on-the-fly managed download
```

The path is stored as `luxtorpeda_path` in the launcher config and validated on set (it
must contain a `toolmanifest.vdf`, directly or in a subdirectory).

Pin (or unpin) a game, or force a one-off launch:

```bash
aurelia luxtorpeda enable                      # off by default
aurelia config game 2270 --native-engine       # route this game through luxtorpeda
aurelia config game 2270 --no-native-engine    # back to normal native/Proton selection
aurelia play 2270 --native-engine              # one-off, regardless of per-game config
```

## Steam Linux Runtime

Like Steam, Aurelia runs luxtorpeda inside the Steam Linux Runtime its `toolmanifest.vdf`
requires (`require_tool_appid`; sniper since the Codeberg releases, which build every engine
package for it). The runtime is installed before launch when missing
(`config linux-runtime-auto-install`), and luxtorpeda gets the `waitforexitandrun` verb.
`config linux-runtime off` or `config game <id> --linux-runtime none` keeps it on the host,
and so does a luxtorpeda build whose manifest names no runtime.

> **Note:** `--native-engine` conflicts with `--proton`/`--windows`.

