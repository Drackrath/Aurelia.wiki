# Authentication

> Part of the **[Usage reference](Usage)**. · ← Previous: [Global behavior](Usage-Global-Behavior) · Next: [Library](Usage-Library) →

## `login`

Authenticate with Steam and persist the session.

```text
aurelia login [-u <USERNAME>] [-p <PASSWORD>] [-g <GUARD_CODE>] [-c] [-q [-t <SECS>]] [-o]
aurelia login -w [JSON]   # --web-token: store a browser web token (web-only access)
aurelia login -H          # --health: report session status (no login)
aurelia login -r          # --reconnect: rebuild the daemon's shared session
```

| Option | Description |
| --- | --- |
| `-u, --username <USERNAME>` | Steam account name. Prompted if omitted. |
| `-p, --password <PASSWORD>` | Account password. Prompted securely if omitted. |
| `-g, --guard <GUARD_CODE>` | Steam Guard code (email or mobile authenticator), supplied up front. |
| `-c, --code` (alias `--pin`) | Enter the Steam Guard code **interactively** when prompted, instead of approving in the Steam Mobile app. Conflicts with `-g`. |
| `-q, --qr` | Log in by **scanning a QR code** with the Steam Mobile app (no username/password needed). Conflicts with the credential options. |
| `-t, --timeout <SECS>` | With `--qr`: give up after this many seconds without approval (default 600, at least 1). |
| `-o, --openid` | Verify your identity **in the browser on the official Steam sign-in page** (OpenID). Identity-only, see below. Conflicts with the credential options. Experimental, see below. |
| `-w, --web-token [JSON]` | Store a **browser web token** enabling the web-surface commands (inventory, wallet, market listings) without a client login. Pass the `clientjstoken` JSON as the value, or omit it to be prompted. See [Web-only access](#web-only-access---web-token). Conflicts with the other login options. Experimental, see below. |
| `-H, --health` | Report current session status **without logging in** (see below). Conflicts with all login options. |
| `-r, --reconnect` | Rebuild the [daemon's](Usage-Session-Daemon#daemon) shared session from the stored token. Conflicts with all login options. |

If you are already logged in and run `login` without `-u`, Aurelia warns on stderr before
the username prompt: `Warning: already logged in as <name> — logging in again replaces that
session.` Logging in again replaces the stored session. If you leave the username prompt empty
(or stdin is closed), `login` stops with `no Steam username given` before asking for a
password.

> **Experimental options.** `--openid` and `--web-token` are off by default and hidden from
> `login --help`. Turn them on with
> [`aurelia config experimental true`](Usage-Configuration#config-experimental), or for a
> single run with `AURELIA_EXPERIMENTAL=1`. Until then they fail with an error that says how to
> enable them.

There are three ways to authenticate (plus a browser-based identity check):

1. **Password + Steam Guard.** Provide `-u`/`-p` (or be prompted). Then, depending on your
   account: pass `-g <CODE>` up front, use `--code`/`--pin` to type the code when prompted,
   or (the default) approve the login in your Steam Mobile app.
2. **`--code` / `--pin`.** Forces interactive Steam Guard **code** entry: after you submit
   credentials, Steam asks for the code (email or authenticator) and you type it in.
3. **`--qr`.** Renders a QR code in the terminal (with a `https://s.team/…` link as a
   fallback). Scan it with the Steam Mobile app to approve. No password is entered.
4. **`--openid` (identity check only).** Opens the **official Steam sign-in page**
   (`steamcommunity.com`) in your browser. After you sign in there, Steam redirects back to a
   localhost-only callback with a signed OpenID assertion, which Aurelia verifies directly
   with Steam. Your password is only ever typed on Steam's own page, never in Aurelia.

> **Why `--openid` can't be a full login.** Steam's browser sign-in for third parties is
> OpenID 2.0 (Valve offers no OAuth2/OpenID Connect endpoint), and it attests **identity
> only**: Steam never issues a client session/refresh token through it. So `--openid`
> proves *who you are* (your SteamID64, cross-checked against the stored session's account)
> but cannot create a session. Commands that need one still require a `login` via password
> or `--qr`. For keeping the password out of Aurelia entirely *and* getting a session, `--qr`
> is the recommended flow. The browser left signed in by `--openid` can, however, hand over
> a **web token**, see [`--web-token`](#web-only-access---web-token) below.

### Web-only access (`--web-token`)

While Valve issues no *client* tokens to browsers, a signed-in browser session does carry a
short-lived **web-audience token**: `https://steamcommunity.com/chat/clientjstoken` returns
`{"logged_in":true,"steamid":…,"account_name":…,"token":…}` for whoever is signed in on
`steamcommunity.com`. `aurelia login --web-token` stores that token (pasted as the flag's
value, or at a prompt), after which the **web-surface commands ([`inventory`](Usage-Inventory-Wallet-and-Market#inventory),
[`wallet`](Usage-Inventory-Wallet-and-Market#wallet), [`market listings`](Usage-Inventory-Wallet-and-Market#market-listings)) work with no client login**.
The OpenID success page links to the `clientjstoken` URL directly, so
`login --openid` → copy JSON → `login --web-token` is a complete browser-only setup.

Limits, so there are no surprises:

- **Web surface only.** CM-backed commands (library, install, launch, friends, cloud) are
  unaffected. They still need a full `login`/`--qr` session.
- **Short-lived (~24 h), no refresh token.** When it expires, reload the `clientjstoken`
  page in the (still signed-in) browser and re-run `login --web-token`. The command prints
  the expiry when the token carries one. Steam issues both JWT-format tokens (readable
  expiry) and opaque ones (expiry known only to Steam, shown as `unknown`).
- **Accepted pastes:** the full `clientjstoken` JSON (recommended), a bare token value, or
  a `steamLoginSecure` cookie value (`<steamid>||<token>`, `%7C%7C` accepted). A bare
  *opaque* (non-JWT) token carries no identity of its own, so it binds to the stored
  session's account. With no stored session, paste the full JSON instead.
- **Account-safe.** The paste's identity is cross-checked (JSON/cookie `steamid` vs. a JWT
  token's `sub` claim) and refused if it belongs to a different account than the stored
  session.
- A full `login` supersedes the stored web token (a CM session mints fresh web tokens
  itself), and `logout` deletes it along with the rest of the session.

For a GUI driver (e.g. Heroic): render `login --openid` in your own webview. Once signed in,
fetch `clientjstoken` with the webview's session and feed the JSON to
`aurelia login --web-token --json` (see the NDJSON table below). Keeping the webview profile
persistent lets you silently re-fetch a fresh token whenever the stored one expires.

```bash
aurelia login --web-token                      # prompts for the pasted JSON
aurelia login --web-token '{"logged_in":true,"steamid":"…","account_name":"…","token":"…"}'
aurelia wallet                                 # now works without a client login
```

A single log line (shown even without `-v`) reports which method is being awaited, e.g.
`Login method awaited: QR code — scan it with the Steam Mobile app` or
`Login method awaited: Steam Guard code`. The password may also be supplied via the
`AURELIA_PASSWORD` environment variable.

```bash
# Interactive password login (recommended)
aurelia login

# Type the Steam Guard code interactively instead of approving in the app
aurelia login --code            # or: aurelia login --pin

# Scan a QR code with the Steam Mobile app (no password)
aurelia login --qr

# Verify your identity on the official Steam page in the browser (no session)
aurelia login --openid

# Fully non-interactive
aurelia login -u myname -p 'secret' -g ABCDE
AURELIA_PASSWORD='secret' aurelia login -u myname
```

### Session health & reconnect

These two flags inspect or refresh the **session** rather than logging in, and are aimed at a
front-end that drives the [`daemon`](Usage-Session-Daemon#daemon):

- **`aurelia login --health`** reports whether a session is currently authenticated, without
  performing a login. When a daemon is in use it reads the daemon's **shared session state**
  (no new logon). Standalone it does a one-off live restore check. Output (`--json`):
  `{ "logged_in", "account", "steam_id", "web_token", "daemon" }`, with `daemon` indicating
  whether the answer came from the shared daemon session, `web_token` whether a browser web
  token is stored ([`--web-token`](#web-only-access---web-token)). `account`/`steam_id` are
  reported from the persisted session even when `logged_in` is false (e.g. a web-token-only
  sign-in), so a driver can show who is signed in. A poller can use this to decide whether
  `login` is needed.
- **`aurelia login --reconnect`** tears down the daemon's shared session and re-establishes it
  from the stored token. Use it if the live connection dropped (e.g. after a network blip)
  and commands start failing with auth errors. It returns the same status object as
  `--health`. Without a running daemon it errors (there is no shared session to rebuild: start
  `aurelia daemon` first, or just re-run the failing command standalone).

```bash
aurelia login --health             # human-readable status
aurelia login --health --json      # {"logged_in":true,"account":"me","steam_id":...,"daemon":true}
aurelia login --reconnect --json   # rebuild the shared session, then report status
```

### Non-interactive `--json` login (for tooling)

With `--json`, `login` becomes a machine-drivable handshake with **no TTY prompts**: a
driver (e.g. a GUI front-end) supplies credentials via flags/`AURELIA_PASSWORD` and exchanges
NDJSON lines on stdout/stdin:

- **Password:** `aurelia login --json -u <user> -p <pass>`. The first line emitted is
  always `{"event":"awaiting_confirmation","message":"…"}`, sent **before** the login
  attempt blocks, so the driver can immediately tell the user to approve the sign-in on
  their device (otherwise nothing prints until the attempt completes or times out). When
  Steam answers with the confirmation methods it allows for the account, a
  `{"event":"confirmation_methods","methods":[…]}` line lists them, using the same names as
  `guard_required`'s `type` (`email`, `device`, `device_confirmation`), so the driver can tell
  a code prompt from an app approval while the attempt still waits. Then, if Steam needs a
  Guard code, a `{"event":"guard_required","type":"email"|"device"}` line
  follows. Write the code as a single line to the process's **stdin** and login retries.
  Accounts that use mobile-app approval instead emit
  `{"event":"guard_required","type":"device_confirmation"}`.
- **QR:** `aurelia login --qr --json` streams `{"event":"qr_challenge","url":"https://s.team/…"}`
  on stderr (re-emitted whenever Steam rotates the code). Render the URL as a QR and wait.
  `{"event":"qr_scanned"}` follows once the phone has read it. stdin is the driver's
  control channel: write a `cancel` line to stop. **Keep stdin open** while waiting, because
  EOF also ends the login (a driver that started Aurelia with stdin closed gets
  `input_closed` at once). The login always ends with exactly one result line on stdout,
  see [QR outcomes](#qr-outcomes).
- **OpenID:** `aurelia login --openid --json` emits `{"event":"openid_challenge","url":"https://steamcommunity.com/openid/login?…"}`, after which
  the driver opens the URL in a browser (Aurelia does not auto-open one in `--json` mode)
  and waits while the user signs in on the Steam page.
- **Web token:** `aurelia login --web-token --json` (no value) first checks the
  `AURELIA_WEB_TOKEN` environment variable for the `clientjstoken` JSON, the recommended
  driver channel, immune to shell/argv quoting of the embedded JSON quotes. Without it, the
  command emits
  `{"event":"web_token_required","url":"https://steamcommunity.com/chat/clientjstoken"}`
  and reads the JSON as **one line from stdin**. Passing the JSON as the flag's value also
  works where quoting is under control. `--web-token` always runs locally (never through
  the daemon), so the env var is reliably visible.
- **Result:** password and QR logins end with `{"logged_in":true,"account":"<name>"}` on
  success (one line). A QR login then also prints its typed result line. `--openid` ends with
  `{"openid_verified":true,"steam_id":…,"matches_stored_session":true|false|null,"logged_in":false}`:
  `logged_in` is always `false` because the OpenID flow verifies identity without creating a
  session (`matches_stored_session` is `null` when no session is stored). Failures always end
  with `{"error":"…","type":"…"}` and a non-zero exit (see
  [Exit codes](Usage-Exit-Codes-and-Logging)). Invalid credentials and a missing Guard code
  are `auth_required` (exit 77), and Steam's login throttling is `rate_limited` (exit 75).

The complete NDJSON event sequence a driver may observe, in order:

| Event line | When | Driver action |
| --- | --- | --- |
| `{"event":"awaiting_confirmation","message":"…"}` | Immediately, on password login, before the attempt blocks. | Show the message. Prompt the user to approve on their device if asked. |
| `{"event":"confirmation_methods","methods":["email"\|"device"\|"device_confirmation",…]}` | Password login, once Steam names the confirmation methods it allows (new in v0.4.0). | Show the matching prompt: a code field for `email`/`device`, an "approve in the app" note for `device_confirmation`. |
| `{"event":"qr_challenge","url":"…"}` | QR login, re-emitted on each code rotation. | Render `url` as a QR code and wait. |
| `{"event":"openid_challenge","url":"…"}` | OpenID identity check, once at the start. | Open `url` in a browser. The user signs in on the Steam page. |
| `{"event":"web_token_required","url":"…"}` | `--web-token` without a value. | Fetch `url` with the signed-in browser/webview session, write the JSON as one line to the child's **stdin**. |
| `{"event":"guard_required","type":"email"\|"device"}` | A typed Steam Guard code is needed. | Read a code from the user, write it as one line to the child's **stdin**. |
| `{"event":"guard_required","type":"device_confirmation"}` | The account approves via the Steam Mobile app. | Tell the user to approve in the app. The command then completes or times out. |
| `{"event":"qr_scanned"}` | QR login, once the phone has read the code. | Tell the user to approve in the app. |
| `{"logged_in":true,"account":"<name>"}` | Terminal: success (password/QR). | Done. The session is persisted. |
| `{"event":"result","schema":1,"ok":…,"type":…}` | Terminal: every QR outcome, after `logged_in` on success. | Branch on `type`, see [QR outcomes](#qr-outcomes). |
| `{"openid_verified":true,"steam_id":…,"logged_in":false}` | Terminal: success (`--openid`). | Identity verified. **No session was created**. |
| `{"web_token_saved":true,"steam_id":…,"expires_at":…,"logged_in":…}` | Terminal: success (`--web-token`). | Web commands now work until `expires_at`. `logged_in` reflects whether a full client session also exists. |
| `{"error":"…","type":"…"}` | Terminal: failure (non-zero exit). | Surface the error. Branch on `type` (e.g. wait on `rate_limited`). |

In `--json` mode the username/password must be provided up front (no interactive prompt), and
only the Guard code is exchanged over stdin.

### QR outcomes

A QR login ends with one `{"event":"result",…}` line on stdout, with its own exit code for
each outcome. A failure line also carries `error` and, for most types, `hint`. No separate
error line follows it.

| `type` | Meaning | Exit code |
| --- | --- | --- |
| `approved` | Signed in (`"ok": true`, with `account` and `steam_id`). | 0 |
| `login_denied` | Declined in the Steam Mobile app after scanning, or the scanned session was dropped by Steam. | 80 |
| `login_expired` | The code was scanned but not approved before Steam expired it. | 81 |
| `timeout` | No approval within `--timeout`. | 82 |
| `cancelled` | The driver wrote `cancel` to stdin (any case, surrounding spaces ignored). | 83 |
| `input_closed` | stdin reached EOF. | 84 |

Any other failure (for example `offline` with no network, exit 86) uses the usual error
type and exit code. An unscanned code that Steam expires is replaced silently and a new
`qr_challenge` is emitted, so a login that is never scanned ends with `timeout`. The
`cancel`/EOF control applies only with `--json`. Without it, `--timeout` and the exit codes
still apply.

```bash
sleep 600 | aurelia --json login --qr --timeout 120     # keep stdin open, wait at most 120 s
{ sleep 30; echo cancel; } | aurelia --json login --qr  # give up after 30 s from the driver
```

### Session storage

The session lives in `session.json` in the [config directory](Usage-Files-and-Locations).
Since v0.1.37, it is encrypted automatically, with no password and no prompt:

- On the first successful login, Aurelia creates a random key and stores it in the **OS
  keyring** (Secret Service on Linux, Credential Manager on Windows, Keychain on macOS) under
  service `aurelia`, account `session-key`. `session.json` is then written as a
  ChaCha20-Poly1305 envelope keyed by it.
- The CLI and the [session daemon](Usage-Session-Daemon) both read the key from the keyring
  themselves, so nothing has to be passed between them.
- On Linux the keyring is reached over D-Bus (Secret Service), so a D-Bus session and a
  Secret Service provider (GNOME Keyring, KWallet, KeePassXC, …) must be running. The Nix
  flake ships `dbus` for this since v0.1.37-2.
- Without a reachable keyring (e.g. a headless box with no Secret Service), the session stays
  **plaintext** with owner-only file permissions, and a warning is logged. Set
  `AURELIA_DISABLE_KEYRING=1` to choose this on purpose.
- An encrypted session is **never rewritten as plaintext**. If `session.json` is already
  encrypted and the keyring is unavailable when Aurelia needs to save (for example KWallet
  not unlocked yet), the file is left untouched and that save fails with an error telling you
  to unlock the keyring, or to run `aurelia logout` and then `aurelia login`.
- The envelope keeps the account's display name in plaintext, so the "already logged in"
  warning works without touching the keyring.
- If the keyring entry is lost, the session can't be decrypted. Unlock or restore the
  keyring, or run `aurelia logout` (which removes the unreadable file) and then `aurelia login`.

**Steam Guard machine tokens.** After a login with Steam Guard, Steam hands out a machine
token so the next login on this machine doesn't ask for a code again. Aurelia keeps it in
`machine_tokens.json` in the config directory, owner-only (`0600`). Older versions kept it in
steam-vent's shared cache (`~/.cache/steam-vent/machine_tokens.json`); on the first login after
upgrading Aurelia copies that file over once and makes the old one owner-only too (it isn't
deleted, since other steam-vent tools may use it).

> **Upgrading from v0.1.36:** the old password-based encryption (`config session-password`
> and `AURELIA_SESSION_PASSWORD`) is gone. A `session.json` encrypted with a session password
> can't be read any more. Since v0.3.0 it is treated like any other session Aurelia can't
> decrypt: run `aurelia logout` (which removes the file) and then `aurelia login`.

## `logout`

Clear the stored session. Before deleting it, Aurelia asks Steam to **revoke** the stored
refresh token, so a copy of the old `session.json` can't log in again. `logout` always
succeeds and deletes the local session, even when Steam can't be reached (it waits at most
20 seconds) or the session file can't be read. In that case it prints `Logged out.` and a
warning that Steam did not revoke the refresh token.

```text
aurelia logout [--json]
```

The `--json` output is `{ "logged_out": true, "token": "revoked"|"none"|"not_revoked" }`, plus
`token_error` with the reason when the token was not revoked (`none` means no token was
stored).

```bash
aurelia logout
```
