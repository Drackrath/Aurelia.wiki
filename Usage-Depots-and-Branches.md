# Depots & branches

> Part of the **[Usage reference](Usage)**. · ← Previous: [Launching](Usage-Launching) · Next: [Downgrade & version pinning](Usage-Downgrade-and-Version-Pinning) →

These commands require an active session.

## `branches`

List the available beta branches for a game.

```bash
aurelia branches 1245620
```

## `set-branch`

Switch a game to a different branch. Run `update` afterward to apply the change.

```text
aurelia set-branch <APP_ID> <BRANCH>
```

```bash
aurelia set-branch 1245620 beta
aurelia update 1245620
```

## `set-language`

Switch an **installed** game to another language. Aurelia downloads the depots of the new
language and deletes the files that only the old language's depots provided. Files both
languages share stay in place. The choice is recorded in the game's `appmanifest` the way
Steam records it, so the Steam client agrees with what is on disk.

```text
aurelia set-language <APP_ID> <LANGUAGE> [--json]
```

`<LANGUAGE>` is a Steam language name such as `german`, `french` or `schinese`, in any case.
See which ones a game offers with
[`install --dry-run`](Usage-Installation-and-Maintenance#install). A language the game does
not offer fails before anything changes and lists the available ones. A game without
language depots answers `available: english`. A language that only a DLC depot provides is
not offered. DLC follows its base game's language.

Progress is streamed like an install. The `--json` result is
`{ "app_id", "language", "status": "language_set" }`.

```bash
aurelia set-language 1086940 german
```

To pick the language at install time instead, use
[`install --language`](Usage-Installation-and-Maintenance#install).

## `depots`

List the depots for a game (depot id, size in bytes, and name).

```bash
aurelia depots 1245620
```

### `depots files`

List the files of one depot manifest without downloading the depot.

```text
aurelia depots files <APP_ID> <DEPOT_ID> [-m <MANIFEST> | -b <BRANCH>] [-f <GLOB>] [--json]
```

| Option | Description |
| --- | --- |
| `-m, --manifest <MANIFEST>` | Manifest id to read. Defaults to the branch's current manifest. |
| `-b, --branch <BRANCH>` | Branch whose current manifest is read. Defaults to `public`. |
| `-f, --filter <GLOB>` | Only list paths matching the glob (`*`, `?`, case-insensitive). |

The table shows a size and the path of each entry. A directory is listed as `<dir>` with a
trailing `/`, a symlink as `<link>` followed by `-> target`, and an executable file ends in
`*`. The last line counts the regular files and their total size. The `--json` output is
`{ "app_id", "depot_id", "manifest_id", "total_size", "files": [ { path, kind, size,
executable, link_target, sha1, chunks } ] }`, where `kind` is `file`, `directory` or
`symlink` and `total_size` covers the regular files.

A depot the game takes from another app (Steam's `depotfromapp`, typically shared
redistributables) is read through the app that owns it, so its files can be listed and
downloaded as well.

```bash
aurelia depots files 1245620 1245621
aurelia depots files 1245620 1245621 -f '*.exe'
aurelia depots files 1245620 1245621 -b beta --json
```

### `depots download`

Download a single file from a depot manifest.

```text
aurelia depots download <APP_ID> <DEPOT_ID> <PATH> [-m <MANIFEST> | -b <BRANCH>] [-o <DIR>] [--force] [--json]
```

| Option | Description |
| --- | --- |
| `<PATH>` | The file's path inside the depot, as `depots files` prints it. |
| `-m, --manifest <MANIFEST>` / `-b, --branch <BRANCH>` | Which manifest to read, as for `depots files`. |
| `-o, --output <DIR>` | Directory to save into. Created if missing. Defaults to the current directory. |
| `-f, --force` | Overwrite an existing file. Without it an existing file is refused. |

The file is saved under its own file name directly in the output directory (the depot's
folder structure is not recreated). It is downloaded to a partial file first, checked against
the SHA-1 from the manifest and only then moved into place, so a failed or corrupt download
never leaves a file under the final name. Only regular files can be downloaded: a directory
or a symlink is refused. The `--json` output is
`{ "app_id", "depot_id", "manifest_id", "path", "size" }`, where `path` is the saved file.

```bash
aurelia depots download 1245620 1245621 bin/game.exe -o out
aurelia depots download 1245620 1245621 bin/game.exe -o out --force
```

## `launch-options`

List a game's launch options: the executables/arguments Steam can start it with, read from
the PICS `config/launch` table.

```text
aurelia launch-options <APP_ID> [--json]
```

Each entry has an `id` (`"0"` is the default), a `description`, an `executable` and
`arguments`, an optional `working_dir`, and platform constraints `oslist`
(`windows`/`linux`/`macos`, empty = any) and `osarch` (`32`/`64`). The `--json` output is
`{ "app_id", "launch_options": [ { id, description, executable, arguments, working_dir,
oslist, osarch, type, installed } ] }`, where `installed` says whether the entry's executable
is on disk.

For an installed game, entries whose executable isn't installed (for example the other
platform's build) are hidden, so the list shows only what `play` can start. Turn that off with
[`config hide-uninstalled-launch-options off`](Usage-Configuration#config-hide-uninstalled-launch-options).
Start a specific entry with [`play --launch-option <ID>`](Usage-Launching#play).

```bash
aurelia launch-options 1245620
aurelia launch-options 1245620 --json
```
