# Headless Steam setup (experimental)

> **Experimental, Linux only.** Headless mode is new and may break when Valve updates the Steam
> client. If something goes wrong, turn it off with `aurelia config steam-headless false`.

Headless mode runs Steam as a background service without Valve's UI. Logon, licences, DRM
tickets, cloud saves and game launches keep working. Valve's UI is replaced by a small page
that signs Steam in with your Aurelia login. It uses about 70 % less RAM: see
[Headless Steam memory](Headless-Steam-Memory).

One setting controls both clients Aurelia can start:

- **Host Steam**: your normal Linux Steam install.
- **In-Wine Steam**: the Steam inside Aurelia's [Windows Steam runtime](Usage-Windows-Steam-Runtime).

## 1. Common steps

Sign in to Aurelia with the account that owns your games. Headless Steam reuses this login:

```bash
aurelia login
```

Then turn headless mode on:

```bash
aurelia config steam-headless true
aurelia config steam-headless          # check: prints "Headless Steam: enabled"
```

## 2. Host Steam

**You need:**
- Steam installed on the host.
- `bwrap` (bubblewrap). On Arch: `sudo pacman -S bubblewrap`. On Debian/Ubuntu:
  `sudo apt install bubblewrap`.

Aurelia runs the host Steam in a bubblewrap mount namespace and only swaps the UI files
there, so your Steam install is never modified.

**Try it:**

```bash
aurelia host-steam start    # returns once Steam is signed in
aurelia host-steam stop
```

The start command should print `Started the host Steam (headless).` and `It is signed in.`

**Play a game through it:**

```bash
aurelia play <APP_ID> --steam-mode host
```

When a game needs Steam, Aurelia starts the host Steam headless by itself. You don't have to
run `host-steam start` first.

## 3. In-Wine Steam

**You need:** the Windows Steam runtime installed. If you haven't set it up yet:

```bash
aurelia config steam-runtime-runner experimental   # tested with Proton Experimental
aurelia steam-runtime install
```

The runtime belongs to Aurelia, so headless mode swaps files inside its Steam folder directly.
Aurelia keeps Valve's originals next to them:

| Valve's file | Replaced by |
|---|---|
| `steamwebhelper.exe` | a small wrapper that starts Chromium trimmed |
| `steamui/index.html` | the stand-in page |

**Try it:**

```bash
aurelia steam-runtime start   # returns once Steam is signed in
aurelia steam-runtime stop
```

**Play a game through it:**

```bash
aurelia play <APP_ID> --steam-mode runtime
```

**Tray icon.** In headless mode the in-Wine Steam's tray icon is hidden, because clicking it
would open a UI that isn't there. To change this:

```bash
aurelia steam-runtime tray hide   # always hide
aurelia steam-runtime tray show   # always show
aurelia steam-runtime tray auto   # default: hide only when headless
```

A change takes effect the next time the in-Wine Steam starts.

**Signing in with Valve's UI.** `aurelia steam-runtime login` still opens Valve's full UI. It
puts the original files back first.

## Steam Linux Runtime 3 (optional)

Each client can run on Steam Linux Runtime 3. Headless mode works with both settings.

```bash
aurelia config steamrt3                 # show both settings
aurelia config steamrt3 host true       # host: Valve's 64-bit steamrt3c client
aurelia config steamrt3 wine true       # in-Wine Steam: Wine inside SteamLinuxRuntime_sniper
aurelia config steamrt3 both false
```

- **Host:** sets Steam's own opt-in switch (`~/.steam/steam/.steam-enable-steamrt64-client`).
- **Wine:** needs *Steam Linux Runtime 3.0 (sniper)* installed in the host Steam. Proton games install it automatically.

The change takes effect the next time that Steam starts.

## Turning it off

```bash
aurelia config steam-headless false
```

- **Host Steam:** nothing to restore, because its files were never changed.
- **In-Wine Steam:** Valve's original files are restored the next time it starts.

## Troubleshooting

When a requirement is missing, Aurelia starts Steam with Valve's normal UI instead. It logs a
warning when that happens, which you can see with `-v`.

| Message | Cause | Fix |
|---|---|---|
| `headless Steam needs an Aurelia login` | You're not signed in to Aurelia. | `aurelia login` |
| `headless Steam needs bwrap …` | bubblewrap is missing (host only). | Install `bubblewrap` |
| `this build has no CEF wrapper` | This Aurelia was built without mingw (in-Wine only). | Use a release build, or install `mingw-w64-gcc` and rebuild |
| `It has not signed in yet` | Steam didn't sign in within 90 s. | Run `aurelia login` again, then retry |

If the in-Wine Steam closes right after it starts, check that `steam_runtime_runner` is set
to Proton Experimental. Valve's Windows Steam client has failed to start under some
GE-Proton builds.
