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

## `depots`

List the depots for a game (depot id, size in bytes, and name).

```bash
aurelia depots 1245620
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
