# Steam Cloud

> Part of the **[Usage reference](Usage)**. · ← Previous: [Downgrade & version pinning](Usage-Downgrade-and-Version-Pinning) · Next: [Steam Workshop](Usage-Steam-Workshop) →

These commands require an active session.

## `cloud sync`

Synchronise a game's Steam Cloud saves with their real on-disk locations.

```text
aurelia cloud sync <APP_ID> [--up | --down] [--path <DIR>] [--resolve <cloud|local>] [--json]
```

| Option | Description |
| --- | --- |
| `-u, --up` | Only upload local saves to Steam. Conflicts with `--down`. |
| `-d, --down` | Only download saves from Steam. Conflicts with `--up`. |
| `-p, --path <DIR>` | Override the base directory for **classic** (token-less) remote-storage files. Defaults to `<userdata>/<account>/<appid>/remote`. Does **not** affect Auto-Cloud files (see below). |
| `-r, --resolve <cloud\|local>` | How to resolve a **diverged** save (see [Conflicts](#conflicts) below). `cloud` overwrites local with the Steam copy. `local` overwrites the Steam copy with the on-disk one. Omit to only **detect** conflicts and leave both copies untouched. |
| `-j, --json` | Emit a JSON result instead of text. |

With **neither** flag it performs a full sync (**down then up**), matching what `play` does
around a launch. `--down` or `--up` restrict it to one direction. The `--json` result is
`{ "app_id", "direction": "both"|"down"|"up", "remote_root", "status": "ok"|"conflicts",
"downloaded": [..], "uploaded": [..], "conflicts": [..] }` (`downloaded`/`uploaded` are the
filenames moved, and `conflicts` is described below).

### Conflicts

Aurelia never decides a save by timestamp alone: a clock skew or a restored file can make
the wrong copy "newer" and silently destroy progress. Instead it compares the **content
hash** of each save against a small per-app baseline (the last state at which cloud and local
agreed, stored under `cloud_sync/<APP_ID>.json` in the config dir):

- identical content → nothing is moved,
- only one side changed since the baseline → it's moved the obvious way (a newer local save
  uploads, a newer cloud save downloads),
- **both** sides changed independently (or there's no baseline yet and the two copies differ)
  → a **conflict**: the copies have diverged and neither is touched. Each conflicting file is
  reported in the `conflicts` array as `{ filename, local_path, local_hash, local_size,
  local_timestamp, cloud_hash, cloud_size, cloud_timestamp }`, and `status` is `"conflicts"`.

Re-run with `--resolve cloud` (keep Steam's copy) or `--resolve local` (keep the on-disk copy)
to apply a choice. Resolving records a fresh baseline so later syncs are clean. This is the
contract a front-end (e.g. Heroic) drives to show a **Take Cloud / Take Local** prompt: it
runs a plain sync, and if `status` is `conflicts` it asks the user, then re-runs with
`--resolve`. The same conflict-safe logic guards the automatic sync around
[`play`](Usage-Launching#play): a diverged save is left untouched (logged as a warning) rather than
overwritten. That automatic sync can be switched off, globally with
[`config cloud-sync`](Usage-Configuration#config-cloud-sync) or per game with
[`config game --cloud-sync`](Usage-Configuration#config-game). `cloud sync` itself always
works.

**Path mapping (important).** Steam Auto-Cloud filenames embed the real save location as a
leading root token, e.g. `%WinAppDataLocalLow%SadSocket/9Kings/save.json`. Aurelia resolves
that token to the actual OS directory the game reads and writes. It does **not** copy saves
into a folder under `userdata`. Supported tokens:

- **Windows:** `%WinMyDocuments%`, `%WinAppDataLocal%`, `%WinAppDataLocalLow%`,
  `%WinAppDataRoaming%`, `%WinSavedGames%`, `%GameInstall%`.
- **Linux:** `%LinuxHome%`, `%LinuxXdgDataHome%`, `%LinuxXdgConfigHome%`, `%GameInstall%`.
  When the game runs its Windows build through Proton, `%Win*%` tokens resolve inside the
  prefix the game runs in, normally
  `steamapps/compatdata/<APP_ID>/pfx/drive_c/users/steamuser/…` in the library the game is
  installed in, or the game's [custom prefix](Usage-Configuration#custom-prefix) when one is
  set. When it runs a native Linux build, `%Win*%` tokens are
  skipped unless the app remaps them (see below).
- **macOS:** `%MacHome%` (`~`), `%MacAppSupport%` (`~/Library/Application Support`),
  `%MacDocuments%` (`~/Documents`), `%MacCaches%` (`~/Library/Caches`), `%GameInstall%`.
  `%Win*%` tokens resolve inside the Wine prefix the same way as on Linux.

Token names are matched in any case, as Steam does (many appinfo rules spell
`%GameInstall%` as `gameinstall`). The `steam_autocloud.vdf` marker Steam writes into
Auto-Cloud folders is never uploaded.

Which build counts follows the same choice as [`play`](Usage-Launching#play) (installed
build, `config game --platform`, a pinned Proton version). Steam's per-OS **root overrides**
for that OS are applied, so a game whose Windows save path Steam maps to a Linux folder for
the Linux build is synced from the right place. The `{64BitSteamID}` and `{Steam3AccountID}`
placeholders in save paths are filled in with the signed-in account's ids.

Token-less filenames are classic `ISteamRemoteStorage` files and live under the `--path`
directory (default `<userdata>/<account>/<appid>/remote`, where `<userdata>` is
`~/.local/share/Steam/userdata` on Linux and `~/Library/Application Support/Steam/userdata`
on macOS). `%GameInstall%` resolves against the game's install
directory when it is installed.

**Direction logic.** Direction filters only the *automatic* (non-conflicting) transfers, whereas
conflicts are detected in every direction.

- **down** applies cloud-side changes: a cloud file is written to its mapped local path
  (then stamped with the cloud's modification time so a later sync doesn't see it as locally
  changed). A save that also changed locally is reported as a conflict, not overwritten.
- **up** applies local-side changes: a changed local save is uploaded. The candidate set is
  the union of (a) files already in the cloud and (b) local files matched by the app's UFS
  `savefiles` rules (read from appinfo), so a **brand-new** save that has never been in the
  cloud still gets its first upload.

```bash
aurelia cloud sync 1245620                 # down then up; report any conflicts
aurelia cloud sync 1245620 --down          # pull cloud changes only
aurelia cloud sync 1245620 --up            # push local changes only
aurelia cloud sync 1245620 --resolve cloud # on conflict, keep Steam's copy
aurelia cloud sync 1245620 --resolve local # on conflict, keep the on-disk copy
aurelia cloud sync 1245620 --json
```

**Around `play`.** The automatic sync also runs for native macOS builds. When the Steam
client is running and tracks the game, Steam starts its own cloud upload as the game exits,
and the server refuses a second upload batch while that one is open. Aurelia therefore
watches Steam's logs and waits for Steam's exit sync to finish (at most 42 seconds)
before it uploads. Without a Steam install, or when Steam didn't track the run, it uploads at
once.

**Network errors.** A file download or upload that fails on a connection error, a timeout,
or an HTTP 429 or 5xx answer is retried up to three times, waiting 2, 4 and 8 seconds. A
stalled transfer times out instead of hanging the sync.

## `cloud list`

List a game's Steam Cloud files with size and last-modified time.

```text
aurelia cloud list <APP_ID> [--json]
```

The `--json` output is `{ "app_id", "files": [{ "filename", "size", "timestamp", "sha_hash" }] }`
(`size` in bytes, `timestamp` a Unix time).

```bash
aurelia cloud list 1245620
aurelia cloud list 1245620 --json
```
