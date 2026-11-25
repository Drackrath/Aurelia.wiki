# Installation & maintenance

> Part of the **[Usage reference](Usage)**. · ← Previous: [Collections](Usage-Collections) · Next: [Launching](Usage-Launching) →

These commands require an active session.

## `install`

Download and install a game.

```text
aurelia install <APP_ID> [-p <windows|linux>] [--library <PATH>] [--language <NAME>] [--dry-run] [--restart-steam]
```

| Option | Description |
| --- | --- |
| `-p, --platform <windows\|linux>` | Depot platform to install. Auto-detected if omitted. |
| `-l, --library <PATH>` | Steam library folder (drive/location) to install into: a library root containing a `steamapps` directory, as listed by [`aurelia libraries`](#libraries). Defaults to the configured `steam_library_path`. |
| `--language <NAME>` | Steam language to install, e.g. `german` (see [Language](#language) below). Defaults to the language Steam or Aurelia is set to, else English. |
| `-d, --dry-run` | Don't install. Just report the estimated download and on-disk size and the languages the game offers. |
| `-r, --restart-steam` | When installing a DLC, stop the Steam client and restart it afterward so the running client picks up the change (Windows and Linux). Without it, it only warns. |

If `--platform` is omitted, the available platforms are detected and the first one is
chosen (printed as `Auto-selected platform: ...`). Progress is streamed to the terminal, and
the command exits non-zero if the download fails.

Before downloading, `install` checks that the target drive has room for the game. If not, it
fails with `"type": "disk_full"` (exit 85) and downloads nothing. A drive that fills up
during the download ends the install the same way, at once rather than after trying every
CDN host. See [Exit codes](Usage-Exit-Codes-and-Logging).

Every install is recorded in the [install backlog](#install-backlog) before it starts
downloading and removed when it finishes, so an install that is paused, stopped or cut short
can be resumed later from what is already on disk.

The install folder under `steamapps/common` comes from the app's `installdir`. If that name
is not a single plain folder name (empty, `.`, `..`, or containing a path separator), the
game is installed into `_` instead, so an install can never be written outside
`steamapps/common`. If Steam's app info has no `installdir` at all (and the game isn't
already installed), `install` fails with an error saying so instead of guessing a folder
name. Try again later.

By default the game is installed into Aurelia's configured Steam library
(`steam_library_path`). Pass `--library <PATH>` to install onto a specific drive/location
instead. List the available library folders (one per drive) with
[`aurelia libraries`](#libraries).

With `--dry-run`, nothing is downloaded. Aurelia prints the estimated **download size**
(compressed transfer) and **disk size** (installed footprint) for the target platform,
derived from PICS depot metadata, and the languages the game offers. With `--json` it emits
`{ "app_id", "platform", "download_size", "disk_size", "depot_count", "languages",
"default_language", "installed_language" }` (sizes in bytes), useful for an install dialog.
The estimate covers the base game (DLC depots are excluded). A dry run also works for a game
that is already installed. Pass `--platform` to get the list for the installed build.

```bash
aurelia install 1245620 --dry-run
aurelia install 1245620 --dry-run --json
```

### Language

Many games ship their voice-over or text in per-language depots. `--language <NAME>` picks
which one is installed. `<NAME>` is a Steam language name such as `german`, `french` or
`schinese`, in any case, and must be one the game offers:

- `install --dry-run` lists them. In `--json`, `languages` is the sorted list (it always
  contains `english`), `default_language` is what an install without `--language` would pick,
  and `installed_language` is the language of an installed game (`null` when not installed).
- A language the game does not offer fails **before anything is downloaded** with
  `"type": "invalid_input"` and a message listing the available ones.
- A language that only a DLC depot provides is not offered, so `default_language` is always
  one of `languages`.

The choice is recorded in the `appmanifest` like a language chosen in Steam, and a
[resumed](#install-resume) install keeps it. `--language` is refused for a DLC: DLC follows
its base game's language. To change the language of a game that is already installed, use
[`set-language`](Usage-Depots-and-Branches#set-language).

```bash
aurelia install 1086940 --language german
```

A front-end can check for the `install.languages` feature in
[`aurelia capabilities`](Usage-Global-Behavior#capabilities) before offering a language
picker.

**DLC:** If the app id is a DLC, its content is installed into the **base game's**
directory and registered in the base game's `appmanifest`: its depots are added with the
`dlcappid` tag and the DLC is removed from the manifest's `DisabledDLC` list, so the game
recognises it as installed and **enabled**. The base game must already be installed.

```bash
aurelia install 1245620
aurelia install 1245620 --platform windows
```

Installs run inside the [session daemon](Usage-Session-Daemon), so they continue in the
background even if the foreground command is interrupted (Ctrl+C detaches the client but
does **not** cancel the download). Use [`install pause`](#install-pause--install-stop) or
[`install stop`](#install-pause--install-stop) to end it, or
[`install list`](#install-list) to see what's running and what's waiting.

## Install backlog

The backlog keeps every install that hasn't finished, in `install_backlog.json` in the
[config directory](Usage-Files-and-Locations), so it survives daemon and machine restarts.
An install is written to it **before** it downloads anything and removed when it finishes.

| State | How an install gets there | Resumed automatically? |
| --- | --- | --- |
| `interrupted` | It ended without finishing: a network or server error, the daemon or the machine stopping, or a crash. | Yes, with [`config install-resume auto`](Usage-Configuration#config-install-resume). |
| `paused` | [`install pause`](#install-pause--install-stop). | No. Only by [`install resume`](#install-resume). |
| `aborted` | [`install stop`](#install-pause--install-stop). | No. Only by [`install resume`](#install-resume). |

Each entry remembers the options the install was started with (platform, library, whether it
is a DLC, `--restart-steam`), how far it got, and for `interrupted` entries the last error and
its type.

### `install list`

```text
aurelia install list [--json]
```

Shows the installs running in the daemon (state `running`) and then the backlog entries, each
with its app id, state, byte progress, percentage and name (plus the last error for an
`interrupted` entry). Prints `No installs in progress or in the backlog.` when both are empty.

With `--json` it emits an array of
`{ "app_id", "name", "state", "downloaded_bytes", "total_bytes", "percent", "status", "is_downloading" }`.
Backlog entries also carry `"platform"`, `"library"`, `"error_type"`, `"added_at"` and
`"updated_at"` (Unix seconds). `status` is the live status text for a running install and the
last error for an `interrupted` one.

```bash
aurelia install list
aurelia install list --json
```

### `install pause` / `install stop`

```text
aurelia install pause <APP_ID> [--json]
aurelia install stop  <APP_ID> [--json]
```

Both end a running install cleanly and keep the files already on disk. `pause` leaves it in
the backlog as `paused`, `stop` as `aborted`. Neither is resumed automatically. The install
command itself then exits with `"type": "cancelled"` (exit 83), and its message says how to
continue (`aurelia install resume <APP_ID>`).

With `--json` the command emits `{ "event": "pausing" | "stopping", "app_id" }`. If the app is
not downloading but is in the backlog, its state is changed instead and a result line is
printed: `{ "event": "result", "schema": 1, "app_id", "state": "paused" | "aborted" }` (use
this to keep an `interrupted` entry from being auto-resumed). If it is neither,
`{ "event": "not_found", "app_id" }`.

```bash
aurelia install pause 1245620
aurelia install stop 1245620 --json
```

> Pausing or stopping reaches a running install only when it shares the daemon with the
> command (the normal path, since commands auto-forward to the daemon). A foreground install
> started in a separate process (e.g. with `AURELIA_NO_DAEMON=1`) can't be reached from
> another process.

### `install resume`

```text
aurelia install resume <APP_ID> [--json]
aurelia install resume --all [--json]
```

| Option | Description |
| --- | --- |
| `-a, --all` | Resume every backlog entry, one after another. |

Starts the install again with the options it was started with. Chunks already on disk are
checked against their SHA-1 and kept, so only the missing part is downloaded (they show up
as `reused_bytes` in the [progress output](#download-behaviour)). The game's **current**
build is installed: a game that got an update while paused resumes against the new
manifest, keeping every chunk the two builds share. The free-space check counts the bytes
already on disk.

A single resume behaves exactly like `install`. With `--all`, a failure is reported as
`{ "event": "result", "schema": 1, "app_id", "ok": false, "type", "error" }` and the next
entry is started. The command then exits with the error type of the last failure. An app
that isn't in the backlog fails with `"type": "not_found"`.

```bash
aurelia install resume 1245620
aurelia install resume --all
```

### `install forget`

```text
aurelia install forget <APP_ID> [--delete-files] [--json]
```

| Option | Description |
| --- | --- |
| `-d, --delete-files` | Also delete the install's partial files. |

Removes an entry from the backlog (it must not be downloading). By default the partial
files stay on disk. `--delete-files` deletes the install's own folder under
`steamapps/common`, but refuses (and removes nothing) when the folder is unknown, when the
entry is a DLC (its folder is the base game's), or when the folder belongs to a finished
install (an `appmanifest_<APP_ID>.acf` exists). With `--json`:
`{ "event": "result", "schema": 1, "app_id", "status": "forgotten", "deleted": <path or null> }`.

```bash
aurelia install forget 1245620
aurelia install forget 1245620 --delete-files
```

## Download behaviour

Installs, updates, verifies and workshop downloads share one download engine:

- **Content servers.** Aurelia asks Steam for up to 20 content servers near you and orders
  them least loaded first. China-only servers and proxies are skipped. Only servers that
  support **HTTPS** are used when Steam offers any. Otherwise the download falls back to plain
  HTTP with a warning (chunks are still checked, see below).
- **Host pools.** Each depot downloads from a pool of 4 servers, spreading chunk requests
  across them. A failed chunk is retried up to 5 times with a growing pause (0.2 s up to
  3 s) on another server in the pool, and a server that fails 3 times in a row is set aside
  until it succeeds again. Only when the whole pool fails does the depot move on to the next
  4 servers.
- **Parallel files.** Files are downloaded in parallel, with up to 16 chunk requests in
  flight for the whole depot. Set `AURELIA_CDN_CONCURRENCY` (1–64) to change that, e.g. lower
  it on a slow or shared connection. Decryption, decompression and the SHA-1 checks run on
  all CPU cores.
- **Timeouts.** A content server gets 10 s to connect and 30 s between bytes, so a stalled
  request is retried elsewhere instead of hanging the install.
- **Reuse.** Data already on disk is SHA-1 checked chunk by chunk and kept when it matches,
  which is what makes [`install resume`](#install-resume) and [`verify`](#verify) cheap.
- **Download limit.** [`config download-limit`](Usage-Configuration#config-download-limit)
  caps all downloads together, in kbit/s. A running download follows a change within about
  5 seconds.
- **Safety checks.** Every downloaded chunk is size-capped and SHA-1 checked before it is
  written, and a chunk that fails is fetched again. A depot manifest entry whose path or
  symlink would point outside the game folder fails the install instead of being written.

With `--json`, progress is a stream of single-line events on **stderr**:

```json
{"event":"progress","state":"downloading","bytes_downloaded":4455272044,"reused_bytes":0,"total_bytes":13995815854,"percent":31.8,"depot_id":1145361,"depot_bytes_downloaded":4455272044,"depot_total_bytes":11406885121,"depot_percent":39.1,"speed_bps":11715211,"eta_seconds":758,"file":"Downloading depot 1145361"}
```

`bytes_downloaded` counts everything in place so far, including `reused_bytes`, the part
found on disk. `speed_bps` and `eta_seconds` count network bytes only and are averaged over
the last 5 seconds, so a resume that first re-checks gigabytes from disk doesn't report a
misleading speed. `state` is `queued`, `downloading`, `verifying` or `moving`. The final
`{"event":"result",…}` line goes to stdout.

## `libraries`

List the Steam library folders games can be installed into, one per drive/location,
each with its free space. These are the roots accepted by [`install --library`](#install)
(and `move`/`relink`/`import`). Only roots that actually contain a `steamapps` directory
are reported. No session required (a local, offline check).

```text
aurelia libraries [--json]
```

The text view prints one library per line with its free space, e.g.
`C:\Program Files (x86)\Steam  (123.4 GiB free)`. The `--json` output is
`{ "libraries": [ { "path", "free_bytes" } ] }` (`path` is the library root and `free_bytes`
is the free space on that drive in bytes, or `null` when it couldn't be determined),
useful for populating an install-drive picker.

```bash
aurelia libraries
aurelia libraries --json
```

## `duplicates`

List games installed in more than one Steam library. Such a game has two appmanifests that
disagree about what is installed, which is why it can report an available update on every
check. No session required (a local, offline check).

```text
aurelia duplicates [--json]
```

For each game it names the copy to **keep** (the most recently updated one) and the copies to
**remove**, with their size, then prints the `rm -rf <folder>` and `rm -f <appmanifest>`
commands to remove them. It **deletes nothing itself**. Close Steam before removing anything,
since Steam rewrites appmanifests on exit, and delete the appmanifest along with the folder.
The `--json` output is `{ "duplicates": [ { "app_id", "name", "keep": { "install_path",
"manifest_path", "last_updated", "build_id" }, "remove": [ { …, "size_bytes" } ] } ] }`.

```bash
aurelia duplicates
aurelia duplicates --json
```

## `update`

Download the latest manifest for an installed game (apply a pending update). With no
app id it lists every installed game that has an update available.

```bash
aurelia update 1245620
```

A **pinned** game (see [Downgrade & version pinning](Usage-Downgrade-and-Version-Pinning)) is not
upgraded: `aurelia update <id>` refuses with a message pointing at `aurelia unpin <id>`.
Pass `--force` to update it anyway (the pin is left in place). `aurelia update` with no id
lists pinned games separately, never as "update available".

**Steam wants other depots.** Steam sometimes flags a game "Update Required" although the
installed depots are current: it wants a different depot **set**, because the language or
the compatibility tool it has on record no longer matches what is on disk. Downloading the
same depots again would not clear the flag, and Steam would raise it again on its next
start. `aurelia update <id>` therefore fails with `"type": "steam_config_mismatch"` (exit 87)
in that case and leaves the `appmanifest` alone. `aurelia update` with no id lists such games
in their own section (`--json`: `{ "updates", "pinned", "steam_config_mismatch" }`, each an
array of `{ app_id, name }`, with `active_branch` on the `updates` entries). To resolve it,
set the game's language with [`set-language`](Usage-Depots-and-Branches#set-language), or
fix the compatibility tool in Steam:
[`proton mappings`](Usage-Proton-and-Wine-Runtimes#proton-mappings) shows mappings that
point at a tool that is no longer installed.

`update` and `verify` skip the depots of DLC the account has no licence for, and they keep
the fields Steam itself wrote into the `appmanifest` (its `UserConfig` block and the DLC tags
on depots) instead of rewriting the file from scratch.

## `verify`

Verify the integrity of an installed game's files, re-downloading any that are missing or
corrupt. Progress is streamed, with intact data counted in `reused_bytes` (see
[Download behaviour](#download-behaviour)).

```bash
aurelia verify 1245620
```

## `uninstall`

Uninstall a game.

```text
aurelia uninstall <APP_ID> [--delete-prefix]
```

| Option | Description |
| --- | --- |
| `-d, --delete-prefix` | Also delete the game's Wine prefix / compatibility data (Linux). |

`uninstall` refuses to run (`refusing to uninstall app <id>: unsafe installdir …`) when the
appmanifest's `installdir` is not a single plain folder name, e.g. empty, `.`, `..`, or a
path with separators. That way a damaged or malicious manifest can't make it delete anything
outside `steamapps/common`.

```bash
aurelia uninstall 1245620
aurelia uninstall 1245620 --delete-prefix
```

## `move`

Move an installed game to a different Steam library folder, updating Steam's on-disk data
so the client recognises the game at its new path instead of reporting it as missing.

```text
aurelia move <APP_ID> <LIBRARY> [--restart-steam]
```

| Option | Description |
| --- | --- |
| `<LIBRARY>` | Destination Steam **library root** (the folder containing `steamapps/`), e.g. `D:\SteamLibrary`. Must already be a Steam library. |
| `-r, --restart-steam` | Stop Steam for the duration of the move and restart it afterward. |

The move relocates three things and reconciles Steam's bookkeeping:

- the **game files** (`steamapps/common/<installdir>`),
- the **Proton/Wine prefix** (`steamapps/compatdata/<appid>`), if the game has one,
- the **`appmanifest_<appid>.acf`** (copied to the destination, removed from the source, since
  Steam derives a game's library from where its manifest lives), and
- the **`apps` index in `libraryfolders.vdf`**, so the index isn't left pointing at the old
  location (best-effort: Steam reconciles it from the manifests on next launch if the file
  can't be edited cleanly).

Progress is streamed with a `MOVING` percentage. Moves within the same drive use an instant
`rename`. Moves to another drive copy with byte-level progress. The **source is deleted only
after the copy fully succeeds**, so an interrupted cross-drive move never loses the original.

Steam rewrites these files on exit, so the move **refuses to run while Steam is open**
unless you pass `--restart-steam`, which makes Aurelia stop Steam, move, then start it
again. This works on Windows and Linux. Steam is started again even when the move fails.
The destination must already be a registered Steam library (add a drive via Steam →
Settings → Storage first). Aurelia warns if it isn't. Like `uninstall`, `move` (and
[`relink`](#relink)) refuse a game whose `installdir` is unsafe.

```bash
aurelia move 1245620 D:\SteamLibrary
aurelia move 1245620 /mnt/games/SteamLibrary --restart-steam
```

## `relink`

Point Steam at an install that already lives in a different library, **without copying any
files**. Use this when you moved a game's folder yourself (Aurelia only updates Steam's
records). Use [`move`](#move) when the files still need to be copied.

```text
aurelia relink <APP_ID> <LIBRARY> [--restart-steam]
```

| Option | Description |
| --- | --- |
| `<LIBRARY>` | Destination Steam library root. Its `steamapps/common/<installdir>` must already contain the game's files. |
| `-r, --restart-steam` | Stop Steam for the operation and restart it afterward. |

It moves the `appmanifest_<appid>.acf` to the destination library and updates
`libraryfolders.vdf`. The game files and Proton prefix are left untouched. Fails if the files
aren't present at the destination. Like `move`, it refuses to run while Steam is open unless
`--restart-steam` is given.

```bash
aurelia relink 1245620 D:\SteamLibrary --restart-steam
```

## `import`

Register an existing on-disk install that Steam doesn't know about: Aurelia writes its
`appmanifest_<appid>.acf` (depot manifests and build id taken from PICS, so Steam sees it as
installed and up to date) and adds it to `libraryfolders.vdf`.

```text
aurelia import <APP_ID> <LIBRARY> [-p <windows|linux>] [--restart-steam]
```

| Option | Description |
| --- | --- |
| `<LIBRARY>` | Steam library root whose `steamapps/common/<installdir>` holds the files. |
| `-p, --platform <windows\|linux>` | Depot platform whose files are present. Defaults to the current OS. |
| `-r, --restart-steam` | Stop Steam for the operation and restart it afterward. |

The install directory name comes from PICS, so Aurelia knows where to look under
`steamapps/common`. A name that isn't a single plain folder name is refused (see
[Unsafe directory names](Usage-Global-Behavior)). Fails if the files aren't there (use
[`install`](#install) to download) or if an appmanifest already exists (use
[`relink`](#relink) to relocate it).

```bash
aurelia import 1245620 D:\SteamLibrary
aurelia import 1245620 ~/.steam/steam --platform linux --restart-steam
```

## `available`

Report whether a game is installed **and** its files are present on disk (mirrors what a
front-end needs to decide if a title can be launched).

```text
aurelia available <APP_ID> [--json]
```

Checks that an `appmanifest` exists and that the resolved install directory is present. The
`--json` output is `{ "app_id", "available", "install_path" }` (`install_path` is `null` when
nothing is registered).

This is a **local, offline** check: it reads only on-disk Steam files and **never logs on to
Steam** (no session required), so a front-end can call it freely per game without
contributing to Steam logon rate limits.

```bash
aurelia available 1245620
aurelia available 1245620 --json
```

## `enable` / `disable`

Enable or disable an owned DLC for its base game by toggling the DLC's entry in the base
game's `appmanifest` `DisabledDLC` lists. The `<APP_ID>` is the **DLC's** app id. Its base
game is resolved automatically and must be installed.

```text
aurelia enable  <APP_ID> [--restart-steam]
aurelia disable <APP_ID> [--restart-steam]
```

| Option | Description |
| --- | --- |
| `-r, --restart-steam` | Stop Steam before applying the change and start it again afterward (Windows and Linux). |

```bash
aurelia enable 2690330                  # flip the flag (apply on next Steam start)
aurelia disable 2690330 --restart-steam # apply now by cycling Steam
```

`enable` only flips the flag. Run `aurelia install <APP_ID>` if the DLC's content isn't
downloaded yet.

> **How it applies:** `DisabledDLC` lives in the base game's `appmanifest`, which the desktop
> Steam client reads only at **startup** and overwrites from memory on **exit**. So an edit
> made while Steam is running is lost when Steam closes. `--restart-steam` does the reliable
> sequence (**stop Steam → edit → start Steam**) so the change takes effect immediately.
> Steam is started again even if the edit fails.
> Without it, restart Steam yourself for the change to apply. The command tells you when a
> restart is required.
