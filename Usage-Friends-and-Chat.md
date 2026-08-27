# Friends & chat

> Part of the **[Usage reference](Usage)**. · ← Previous: [Steam Workshop](Usage-Steam-Workshop) · Next: [Inventory, wallet & market](Usage-Inventory-Wallet-and-Market) →

Manage your Steam friends and exchange direct (friend-to-friend) messages. These commands
require an active session, **except** [`friends search`](#friends-search), which only reads
public profile data and needs no login.

To receive friend data and incoming messages, the session must announce a Steam
**presence**. Steam treats a refresh-token logon as *offline* and withholds friend persona
state and chat until a presence is declared. The [`daemon`](Usage-Session-Daemon#daemon) does this automatically
on connect using the configured [`config presence`](Usage-Configuration#config-presence). A standalone session
announces it on demand. Presence **defaults to offline**, which is an *invisible* presence:
you appear offline to friends but still sync your friends list and receive messages. Change
it with [`config presence`](Usage-Configuration#config-presence).

A `<STEAMID>` below is a friend's **SteamID64**, the 17-digit id shown by [`friends`](#friends).

## `friends`

List your Steam friends with display name, online status, and current game.

```text
aurelia friends [--json]
```

The text view is a `STATUS / STEAMID / NAME / GAME` table, where `STATUS` is the persona
state (`online`, `offline`, `busy`, `away`, `snooze`, `looking to trade`, `looking to
play`). The `--json` output is an array of `{ "steam_id", "relationship", "persona_name",
"persona_state", "game_app_id", "game_name" }` (only accepted friends, `relationship` 3,
are listed. `persona_state` is the raw EPersonaState integer).

Through the [`daemon`](Usage-Session-Daemon#daemon) the roster is served from a background watcher that keeps it
live as Steam pushes friend/persona updates, so a call **right after the daemon starts** may
be briefly empty until the initial list arrives. Run it again a moment later. Standalone it
does a short best-effort collection over a fresh connection.

```bash
aurelia friends
aurelia friends --json
```

`aurelia friends` is shorthand for `aurelia friends list`.

## `friends search`

Resolve a Steam account to its **SteamID64** from a flexible identifier. **No login
required**: it reads the public Steam Community profile data (`?xml=1`), so it works as a
standalone lookup. Steam exposes no free-text people search over the protocol, so this
resolves a specific identifier rather than searching by display name.

```text
aurelia friends search <QUERY> [--json]
```

`<QUERY>` may be any of:

- a 17-digit **SteamID64** (validated and echoed back, with the name looked up),
- a **profile URL** (`https://steamcommunity.com/profiles/<id>`),
- a **custom (vanity) URL** (`https://steamcommunity.com/id/<name>`), or
- a bare **vanity name** (the custom-URL slug).

The text view prints the SteamID, display name, and profile URL. The `--json` output is
`{ "steam_id", "persona_name", "profile_url" }` (`persona_name` is `null` if the profile
hides it). Feed the resulting SteamID to [`friends add`](#friends-add--remove) or the
[`chat`](#chat-send) commands. Resolution fails with a clear error if no such profile or
custom URL exists.

```bash
aurelia friends search gabelogannewell
aurelia friends search https://steamcommunity.com/id/gabelogannewell
aurelia friends search 76561197960287930 --json
```

## `friends add` / `remove`

Send a friend request, or remove a friend / cancel a pending request. Both require an active
session.

```text
aurelia friends add <QUERY> [--json]
aurelia friends remove <STEAMID> [--json]
```

`add` accepts the **same flexible `<QUERY>`** as [`friends search`](#friends-search) (a
SteamID64, profile URL, custom URL, or vanity name). It is resolved to a SteamID and a
request is sent. Aurelia waits for Steam's confirmation and reports the target (and its name,
when Steam returns one). A non-OK result is surfaced as a clear error (e.g. friend-list full,
rate-limited, or access denied). The `--json` output is
`{ "steam_id", "persona_name", "status": "request_sent" }`.

`remove` takes a **SteamID64** (as listed by [`friends`](#friends)) and removes that friend
or withdraws a request you sent. It is fire-and-forget (Steam returns no acknowledgement),
so it reports success once the message is sent. The `--json` output is
`{ "steam_id", "status": "removed" }`.

```bash
aurelia friends add 76561197960287930
aurelia friends add https://steamcommunity.com/id/someone   # resolve, then request
aurelia friends remove 76561197960287930
```

> Friend requests are visible to the recipient. Sending many in a short time can trip Steam's
> rate limits (surfaced as an `EResult 84` error).

## `chat send`

Send a direct message to a friend.

```text
aurelia chat send <STEAMID> <MESSAGE>...
```

All words after the SteamID form the message (quote it to be safe). The `--json` output is
`{ "steamid", "sent", "server_timestamp", "modified_message" }` (`modified_message` is set
only when Steam rewrites the text, e.g. applying bbcode).

```bash
aurelia chat send 76561198042323314 "on my way"
aurelia chat send 76561198042323314 "ggwp" --json
```

## `chat history`

Show recent messages exchanged with a friend, most recent first.

```text
aurelia chat history <STEAMID> [--count <N>] [--json]
```

| Option | Description |
| --- | --- |
| `--count <N>` | How many recent messages to fetch (default 20). |

The text view prints `[<timestamp>]  me/them: <text>`. The `--json` output is an array of
`{ "sender", "from_self", "message", "timestamp" }` (`sender` a SteamID64, `timestamp` a
Unix time).

```bash
aurelia chat history 76561198042323314
aurelia chat history 76561198042323314 --count 50 --json
```

## `chat open`

Open an **interactive live chat** with a friend: incoming messages stream to stdout while
each line you type on stdin is sent. The session ends on stdin EOF, **Ctrl-D** (or
**Ctrl-Z** then Enter on Windows), or if the connection closes.

```text
aurelia chat open <STEAMID> [--json]
```

In plain mode it prints `them: <text>` for incoming messages, `me (sent elsewhere): <text>`
for messages you sent from another device, and a typing indicator. With `--json` it becomes
an **NDJSON event stream** for front-ends, reading message text from stdin lines and
emitting one event per line:

| Event line | When |
| --- | --- |
| `{"event":"ready","with":<steamid>}` | Session established. |
| `{"event":"message","from":<steamid>,"text":"…","timestamp":<unix>}` | A message arrived from the friend. |
| `{"event":"echo","to":<steamid>,"text":"…","timestamp":<unix>}` | A message you sent from another device. |
| `{"event":"typing","from":<steamid>,"timestamp":<unix>}` | The friend is typing. |
| `{"event":"error","message":"…"}` | A send failed. |
| `{"event":"closed","with":<steamid>}` | Terminal: the session ended. |

It runs naturally over the [`daemon`](Usage-Session-Daemon#daemon): the thin client streams your stdin and
relays the daemon's stdout in real time, so the live session reuses the shared, already-online
connection.

```bash
aurelia chat open 76561198042323314
echo "brb" | aurelia chat open 76561198042323314      # send one line, then exit on EOF
aurelia chat open 76561198042323314 --json            # NDJSON event stream
```
