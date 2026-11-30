# Exit codes & logging

> Part of the **[Usage reference](Usage)**. · ← Previous: [Files & locations](Usage-Files-and-Locations)

## Exit codes

Every failure is classified into an **error type**, and the types a script typically
branches on get their own exit code, so it can react without parsing messages:

| Exit code | Meaning |
| --- | --- |
| `0` | Success. |
| `75` | `rate_limited`: Steam (or another server) is throttling requests. Wait before retrying. (`EX_TEMPFAIL`) |
| `77` | `auth_required`: no usable session. Run `aurelia login`. (`EX_NOPERM`) |
| `80` | `login_denied`: a QR sign-in was declined in the Steam Mobile app. |
| `81` | `login_expired`: a scanned QR code expired before approval. |
| `82` | `timeout`: a QR login reached its `--timeout`. |
| `83` | `cancelled`: the operation was stopped on request (a QR `cancel`, `install pause`/`install stop`). |
| `84` | `input_closed`: a `--json` driver closed stdin while Aurelia waited on it. |
| `85` | `disk_full`: no space or quota left on the target drive. |
| `86` | `offline`: no network route or DNS, or Steam is unreachable and Aurelia fell back to its cached library. |
| `87` | `steam_config_mismatch`: `update` found nothing newer, but Steam wants a different depot set for the game (another language or compatibility tool). See [`update`](Usage-Installation-and-Maintenance#update). |
| `88` | `build_not_installed`: the platform build a launch asked for (`play --platform`, or the one `config game --platform` pins) is not installed. See [Per-game platform](Usage-Launching#per-game-platform). |
| `1` | Any other failure. |

`aurelia capabilities` lists every error type with its exit code and hint, see
[Global behavior](Usage-Global-Behavior#capabilities). The QR login outcomes are described in
[Authentication](Usage-Authentication#qr-outcomes).

Clap's own argument errors (an unknown flag, a missing value) keep clap's usual exit code
`2`.

## Error output

Without `--json`, the error goes to stderr as `Error: <message>`, followed by the cause chain.

With `--json`, the error is a **single line** on stdout (so it stays valid inside NDJSON
streams such as `install`):

```json
{"error":"could not restore the stored session: …","type":"rate_limited","hint":"Steam is throttling this client; pause before retrying","retry_after_seconds":20}
```

| Field | Present | Meaning |
| --- | --- | --- |
| `error` | always | The full message, including its causes. |
| `type` | always | The error type (see below). |
| `hint` | some types | A short suggestion for what to do. |
| `retry_after_seconds` | when known | How long the server asked to wait (from `Retry-After` or GitHub's rate-limit reset). |

| `type` | Meaning | `hint` |
| --- | --- | --- |
| `invalid_input` | A bad argument, e.g. an invalid country code, a non-SteamID64 number, or a vanity URL where a SteamID is needed. | |
| `not_found` | The app, item or user doesn't exist, or isn't in your library. | |
| `rate_limited` | Steam or a web server is throttling requests (HTTP 429, Steam's rate-limit results, or GitHub's API limit). | Steam is throttling this client; pause before retrying |
| `access_denied` | Steam refused the request. | |
| `privacy_restricted` | The profile or list is private or friends-only, e.g. a non-friend's wishlist. | the profile or list is private or friends-only |
| `network_timeout` | A timeout, a refused connection, or Steam reporting it is busy or unavailable. | check connectivity and retry |
| `source_changed` | Steam changed the shape of a response. | Steam changed a response shape; update Aurelia |
| `auth_required` | Not logged in, invalid credentials, or the stored session could not be restored. | run `aurelia login` |
| `login_denied` | A QR sign-in was declined after scanning, or Steam dropped the scanned session. | the sign-in was declined; run `aurelia login` again |
| `login_expired` | A scanned QR code expired before it was approved. | approve sooner after scanning; run `aurelia login` again |
| `timeout` | A QR login reached its `--timeout`. | raise --timeout or retry |
| `cancelled` | Stopped on request: a QR `cancel` line, or a paused or stopped install. | |
| `input_closed` | A `--json` driver closed stdin while Aurelia waited on it. | keep stdin open while a --json command waits |
| `disk_full` | The OS reported no space or quota left (`ENOSPC`, `EDQUOT`, Windows `ERROR_DISK_FULL`), or `install`'s free-space check failed. | free space on the target drive or pick another `--library` |
| `offline` | No network route or DNS (network unreachable, host unreachable, DNS lookup failed), or Steam is unreachable and only cached data is available. A refused connection or a timeout stays `network_timeout`. | no network connection; reconnect and retry |
| `steam_config_mismatch` | `update` found the installed depots current, but Steam wants a different depot set. | Steam wants a different platform or language depot set; check the game's language and compatibility tool in Steam (`aurelia proton mappings` lists dangling tools) |
| `build_not_installed` | The platform build a launch needs is not installed. | install that platform's build with `aurelia install <app> --platform <platform>` |
| `unknown` | Anything not classified above. | |

Commands that end with a `{"event":"result",…}` line (`install`, `workshop install`, the QR
login, `install pause`/`stop` on a backlog entry, `install forget`) report a failure in that
line, with the same `type`, `error` and `hint` fields, instead of a separate error line.
Every result line carries `"schema": 1`, the version of the `--json` contract. It goes up
only when an existing field changes meaning or is removed. Added fields don't change it.

When the [session daemon](Usage-Session-Daemon) could not restore the stored session, a
command that needs a session reports **why** (for example `rate_limited` with its
`retry_after_seconds`) instead of a plain "not logged in".

## Logging

Without flags, only warnings and errors are logged (to stderr). Increase verbosity with
`-v`/`-vv`/`-vvv` (see [Global behavior](Usage-Global-Behavior)), or with the `RUST_LOG`
environment variable. The variable applies to a command run in its own process, so bypass the
daemon:

```bash
aurelia play 1245620 -v
AURELIA_NO_DAEMON=1 RUST_LOG=debug aurelia play 1245620
```

Retries of rate-limited or failed web requests are logged as warnings, so they show up
without `-v`.

Status messages from the launch runners (for example the in-Wine Steam runtime's start-up
progress) are logs as well. They go to stderr at the matching level and never to stdout, so
`play --json` prints only JSON on stdout.

A launched game's own output is not printed to the terminal. Each launch saves it under
`~/.config/Aurelia/logs/`: a native game's stdout/stderr go to the launch's session folder
(`<session>/stdout.log`, `stderr.log`), and Proton/Wine's stderr goes to
`wine_<appid>.log`. See [Files & locations](Usage-Files-and-Locations).
