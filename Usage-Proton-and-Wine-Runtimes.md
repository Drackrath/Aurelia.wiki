# Proton & Wine runtimes

> Part of the **[Usage reference](Usage)**. · ← Previous: [Configuration](Usage-Configuration) · Next: [Windows Steam runtime](Usage-Windows-Steam-Runtime) →

Download and manage the Proton/Wine runtimes games launch through. Three sources are
supported:

- **Official Valve Proton**: free Steam apps (Proton Experimental, 9.0, 8.0, …), installed
  through the normal content pipeline into `steamapps/common` (needs an active session).
- **GE community builds**: GloriousEggroll's **Proton-GE** and **Wine-GE**, downloaded from
  GitHub releases and extracted into `compatibilitytools.d` (no session needed).
- **Proton-CachyOS**: the CachyOS community build, downloaded from GitHub. Aurelia detects
  the host CPU and, when it supports AVX2, prefers the microarchitecture-optimized
  `x86_64_v3` asset (labelled *AVX2 optimized* in `proton list`), otherwise the generic
  `x86_64` build.

> Modern **unified Proton layouts** (Proton 11+, GE, and Proton-CachyOS, which nest their
> libraries under `files/lib/wine/…` with WOW64 `-unix`/`-windows` split components) are
> discovered automatically, with strict 32-/64-bit filtering so a game never loads a
> wrong-bitness DLL.

The **global default** runtime is used when a game has no per-game version
([`config game`](Usage-Configuration#config-game)) set. **Installing a runtime makes it the new default** (the
"last downloaded" rule). Change it explicitly with [`proton default`](#proton-default).

> **Linux only.** Proton and Wine runners are Linux binaries. On Windows and macOS,
> `proton install` and `proton anticheat` refuse with an explanation and download nothing,
> while `proton list` and `proton default` still work but print a note. (On macOS, Windows
> builds run through the [Windows Steam runtime](Usage-Windows-Steam-Runtime#macos) with a
> macOS Wine build instead.)

> **Steam Linux Runtime.** Like Steam, [`play`](Usage-Launching#steam-linux-runtime) runs
> Proton inside the Steam Linux Runtime container its `toolmanifest.vdf` requires (for
> example sniper), and installs that runtime first when it is missing. Turn it off with
> [`config linux-runtime off`](Usage-Configuration#config-linux-runtime).

> **Matching CPU architecture.** Releases that ship an ARM64 build beside the x86_64 one
> (e.g. GE-Proton 11's `…-aarch64.tar.gz`) get the build for your host: an x86_64 host
> never downloads the ARM64 tarball, and an arm64 host prefers it.

## `proton list`

List installable runtimes (Valve + GE, the latter fetched from GitHub) alongside what's
already installed, with the current default marked.

```text
aurelia proton list [--installed] [--json]
```

| Option | Description |
| --- | --- |
| `-i, --installed` | Only show runtimes installed on disk (skips the network lookup). |

Installed official Proton builds are found in **every** Steam library (the configured one,
each Steam root and every library in `libraryfolders.vdf`), so a Proton installed on a
second drive is listed and can be used by name in `play --proton` or `config game --proton`.
Only folders that hold a runnable launcher count: a `steamapps/common` folder needs a
`proton` script, and a `compatibilitytools.d` folder needs a `proton` script, a
`compatibilitytool.vdf` or `bin/wine`. Data folders such as `Proton EasyAntiCheat Runtime`
are not listed. When the same name exists in more than one library, the configured library
wins.

The text view is a `Source / Name / Size / Status` table (`Name / Location / Default` with
`--installed`), while `--json` emits
`{ "default", "installed": [...], "available": [...] }`. Set `GITHUB_TOKEN` to lift GitHub's
unauthenticated rate limit if you hit it.

```bash
aurelia proton list
aurelia proton list --installed
aurelia proton list --json
```

## `proton install`

Download and install a runtime by name, then set it as the global default. GE builds are
fetched/extracted directly and installed under the **release name** (e.g.
`compatibilitytools.d/GE-Proton11-11`), even when the tarball's own top folder is named
differently (`GE-Proton11-11-x86_64`), so `proton default`/`uninstall` find it by that name. An official Proton name installs via Steam (with streamed
progress, like [`install`](Usage-Installation-and-Maintenance#install)).

```text
aurelia proton install <VERSION>
```

```bash
aurelia proton install GE-Proton9-20     # GE build from GitHub
aurelia proton install "Proton 9.0"      # official Valve Proton via Steam
aurelia proton install Proton-CachyOS    # CachyOS build (auto-picks the x86_64_v3 asset on AVX2 hosts)
```

## `proton uninstall`

Delete an installed **custom (GE)** runtime from `compatibilitytools.d`. Official Valve
Proton is removed through Steam (or `aurelia uninstall <app_id>`), not here.

`<VERSION>` must be a single plain folder name as listed by `proton list`. Anything else
(empty, `.`, `..`, or a path with separators) is rejected with `invalid runtime name`, so
the command can never delete outside `compatibilitytools.d`.

```text
aurelia proton uninstall <VERSION>
```

```bash
aurelia proton uninstall GE-Proton9-19
```

## `proton default`

Set the global default Proton/Wine version (used by any game without a per-game override).

```text
aurelia proton default <VERSION>
```

```bash
aurelia proton default GE-Proton9-20
```

## `proton mappings`

List the **compatibility tool mappings of the Steam client**: which Proton/Wine tool Steam
itself runs each game with, and its default for all other titles. It reads Steam's local
configuration and needs no session.

```text
aurelia proton mappings [--json]
```

Each row shows the target (`app <id>`, or `default (all other titles)`), the tool's name and
a status: `ok`, or `missing` when the tool is not installed any more. A missing tool is not
harmless. Steam then has no Proton for those games and may flag them "Update Required" on
every start, which is what [`update`](Usage-Installation-and-Maintenance#update) reports as
`steam_config_mismatch`. It typically happens when a tool that updates in place (such as a
`-latest` build) changes its name. Aurelia does not change the mappings. Re-point them in
Steam (Settings > Compatibility, or the game's Properties). The output suggests an installed
tool to use.

The `--json` output is `{ "mappings": [ { app_id, tool, known } ], "dangling", "suggestion" }`,
where `app_id` `0` is Steam's default, `known` is `false` for a missing tool and `dangling`
counts those. [`proton list`](#proton-list) prints a warning when it finds such mappings.

```bash
aurelia proton mappings
aurelia proton mappings --json
```

## `proton anticheat`

Install a **Proton anti-cheat runtime**, the Steam tool a Windows game with EasyAntiCheat or
BattlEye needs to run its anti-cheat under Proton. It installs through Steam like an official
Proton build (needs an active session, with streamed progress) into the configured Steam
library. Linux only.

```text
aurelia proton anticheat <eac|battleye> [--json]
```

| Runtime | Installs | Proton variable |
| --- | --- | --- |
| `eac` | Proton EasyAntiCheat Runtime (app 1826330) | `PROTON_EAC_RUNTIME` |
| `battleye` | Proton BattlEye Runtime (app 1161040) | `PROTON_BATTLEYE_RUNTIME` |

A runtime that is already installed (in any Steam library) is not downloaded again. You
usually don't need this command: by default [`play`](Usage-Launching#anti-cheat-runtimes)
installs a missing runtime by itself (see
[`config anticheat-auto-install`](Usage-Configuration#config-anticheat-auto-install)), and every
Proton launch of a game that ships the anti-cheat points Proton at the installed runtime. The
`--json` output is `{ "name", "app_id", "env", "path", "status": "installed"|"already_installed" }`.

```bash
aurelia proton anticheat eac
aurelia proton anticheat battleye --json
```
