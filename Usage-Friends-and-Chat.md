# Friends & chat

> Part of the **[Usage reference](Usage)**. · ← Previous: [Steam Workshop](Usage-Steam-Workshop) · Next: [Inventory, wallet & market](Usage-Inventory-Wallet-and-Market) →

Manage your Steam friends, look up profiles and wishlists, and exchange direct
(friend-to-friend) messages. All of these commands require an active session. Since v0.1.38,
user lookups go over the Steam connection and no longer read the public Community `?xml=1`
profile pages.

To receive friend data and incoming messages, the session must announce a Steam
**presence**. Steam treats a refresh-token logon as *offline* and withholds friend persona
state and chat until a presence is declared. Aurelia announces the configured
[`config presence`](Usage-Configuration#config-presence) on demand, the first time a command
needs friend data or chat (`friends`, `user`, `chat open`, …), both in the
[`daemon`](Usage-Session-Daemon#daemon) and standalone. Presence **defaults to offline**, which is an *invisible* presence:
you appear offline to friends but still sync your friends list and receive messages. Change
it with [`config presence`](Usage-Configuration#config-presence).

**While the Steam client runs on the same machine**, Aurelia doesn't announce a presence at
all, because doing so would sign that Steam client out of Friends & Chat. `friends` and
`chat open` then print a note that names, status and incoming messages may be missing. Close
Steam if you need them from Aurelia.

Since v0.2.0 a connection announces a given presence **once**. Steam ignores friend lookups
for 10 to 20 seconds after each announcement, so repeating it on every `user` or `chat open`
made those lookups time out.

A `<STEAMID>` below is a friend's **SteamID64**, the 17-digit id shown by [`friends`](#friends).

### User identifiers

[`user`](#user), [`wishlist`](#wishlist), [`friends search`](#friends-search) and
[`friends add`](#friends-add--remove) take a `<USER>` that may be any of:

- a 17-digit **SteamID64** (`7656…`; a shorter number is rejected),
- a **profile URL** (`https://steamcommunity.com/profiles/<id>`),
- `me`, the logged-in account, or
- a **friend's display name**. An exact (case-insensitive) match wins, otherwise a unique
  prefix. Several matches are an error that lists them. Non-friends need a SteamID64 or
  profile URL.

**Custom (vanity) URLs** (`steamcommunity.com/id/<name>`) are **not** accepted any more: the
Steam connection cannot resolve them. Pass the SteamID64 or the `/profiles/` URL instead.

## `friends`

List your Steam friends with display name, online status, and current game.

```text
aurelia friends [--json]
```

The text view is a `Status / SteamId / Name / Game` table, where `Status` is the persona
state (`online`, `offline`, `busy`, `away`, `snooze`, `looking to trade`, `looking to
play`, or `invisible` for your own invisible presence). The `--json` output is an array of `{ "steam_id", "relationship", "persona_name",
"persona_state", "game_app_id", "game_name" }` (only accepted friends, `relationship` 3,
are listed. `persona_state` is the raw EPersonaState integer).

Through the [`daemon`](Usage-Session-Daemon#daemon) the roster is served from a background watcher that keeps it
live as Steam pushes friend/persona updates. The first `friends` call that announces the
presence waits up to 5 seconds for names to arrive, but it may still list some friends
without a name until the initial data is in. The watcher
asks Steam again for friends still without a name every 5 seconds for about 30 seconds after
startup, and it follows the daemon to a new connection after a reconnect. Standalone it does
a short best-effort collection over a fresh connection.

Steam often answers a friend lookup with only the name. Since v0.2.0 Aurelia keeps a
friend's last known status and game in that case instead of showing them as offline.

```bash
aurelia friends
aurelia friends --json
```

`aurelia friends` is shorthand for `aurelia friends list`.

## `user`

Show a Steam user's profile, as Steam reports it over the CM connection (no web requests).

```text
aurelia user <USER> [--json]
```

`<USER>` is any [user identifier](#user-identifiers). The text view prints the display name
and SteamID64, profile URL, avatar URL, privacy (`public`, `friends-only` or `private`, plus
`limited account`), and, when Steam shares them, the real name, location, account creation
date, online status, current game, last-seen date, headline, profile summary and any community
ban. Private profiles show less. The `--json` output is the full profile object:
`{ "steam_id", "persona_name", "profile_url", "avatar_url", "visibility", "privacy_state",
"is_public", "is_limited", "ban_expires", "created", "real_name", "location", "headline",
"summary", "persona_state", "game_app_id", "game_name", "last_logoff", "sources" }`.

Online status and current game come from a live lookup. `user` asks Steam every 3 seconds
until it answers, for up to [`config persona-wait`](Usage-Configuration#config-persona-wait)
seconds (default 30). Users Steam never answers for, for example some offline friends, take
that long, and their status then comes from the public profile. `user me` shows the
presence your session announced (`invisible` or `online`).

```bash
aurelia user me
aurelia user 76561197960287930 --json
aurelia user "AI Jungle Wulf"          # a friend, by display name
```

## `friends search`

Same as [`user`](#user): shows a user by [identifier](#user-identifiers), with the same
output. Kept so existing scripts keep working. Steam exposes no free-text people search, so
this resolves one specific user rather than searching.

```text
aurelia friends search <USER> [--json]
```

```bash
aurelia friends search 76561197960287930
aurelia friends search https://steamcommunity.com/profiles/76561197960287930
```

## `wishlist`

Show your wishlist, or a friend's, with store prices. Add or remove items on your own.

```text
aurelia wishlist [<USER>] [-n <N>] [-o <OFFSET>] [-c <CC>] [-l <LANG>] [--json]
aurelia wishlist add <APP_ID> [--json]
aurelia wishlist remove <APP_ID> [--json]
```

| Option | Description |
| --- | --- |
| `<USER>` | Whose wishlist to show (a [user identifier](#user-identifiers)). Defaults to yours. |
| `-n, --count <N>` | Maximum items to show (default 50). |
| `-o, --offset <N>` | Skip this many items first, for paging (default 0). |
| `-c, --country <CC>` (alias `--cc`) | Price region. Defaults to [`config country`](Usage-Configuration#config-country), then the system locale, then `US`. |
| `-l, --lang <LANG>` (alias `--language`) | Language for names. |

The table shows `Rank` (your wishlist rank), `AppId`, `Price`, `Discount`, `Added` and `Name`,
with prices from one batched store lookup. A wishlisted app that is no longer on the store
reads `(not on the store)`. Steam only lets you read **friends'** wishlists: anyone else's
fails with a privacy error (`"type": "privacy_restricted"`), and so does a friend's wishlist
that is private or empty. The `--json` output is `{ "steam_id", "total", "offset", "items" }`,
where each item has the same fields as a [`search`](Usage-Store-and-Discovery#search) row
plus `priority`, `date_added` and `date_added_date`.

`wishlist add` and `wishlist remove` change **your own** wishlist and report the new item
count. Their `--json` output is `{ "app_id", "status": "added"|"removed", "wishlist_count" }`.

```bash
aurelia wishlist                         # yours, first 50 items
aurelia wishlist -n 20 -o 20             # items 21-40
aurelia wishlist "AI Jungle Wulf"        # a friend's
aurelia wishlist add 1245620
aurelia wishlist remove 1245620
```

## `friends add` / `remove`

Send a friend request, or remove a friend / cancel a pending request. Both require an active
session.

```text
aurelia friends add <USER> [--json]
aurelia friends remove <STEAMID> [--json]
```

`add` accepts any [user identifier](#user-identifiers) except custom (vanity) URLs. It is
resolved to a SteamID and a request is sent. Aurelia waits for Steam's confirmation and reports the target (and its name,
when Steam returns one). A non-OK result is surfaced as a clear error (e.g. friend-list full,
rate-limited, or access denied). The `--json` output is
`{ "steam_id", "persona_name", "status": "request_sent" }`.

`remove` takes a **SteamID64** (as listed by [`friends`](#friends)) and removes that friend
or withdraws a request you sent. It is fire-and-forget (Steam returns no acknowledgement),
so it reports success once the message is sent. The `--json` output is
`{ "steam_id", "status": "removed" }`.

```bash
aurelia friends add 76561197960287930
aurelia friends add https://steamcommunity.com/profiles/76561197960287930
aurelia friends remove 76561197960287930
```

> Friend requests are visible to the recipient. Sending many in a short time can trip Steam's
> rate limits (surfaced as an `EResult 84` error).

## `chat send`

Send a direct message to a friend.

```text
aurelia chat send <STEAMID> <MESSAGE>...
```

All words after the SteamID form the message (quote it to be safe). Messages are sent flagged
as BBCode, as the official clients send them. The `--json` output is
`{ "steamid", "sent", "server_timestamp", "modified_message" }` (`modified_message` is set
only when Steam rewrites the text, e.g. applying bbcode).

```bash
aurelia chat send 76561198042323314 "on my way"
aurelia chat send 76561198042323314 "ggwp" --json
```

## `chat history`

Show recent messages exchanged with a friend, most recent first.

```text
aurelia chat history <STEAMID> [-n <N>] [--json]
```

| Option | Description |
| --- | --- |
| `-n, --count <N>` | How many recent messages to fetch (default 20). |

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
for messages you sent from another device, a typing indicator when the friend types (not when
you type on another device), and `* <steamid> sent a game invite` for game invites. With `--json` it becomes
an **NDJSON event stream** for front-ends, reading message text from stdin lines and
emitting one event per line:

| Event line | When |
| --- | --- |
| `{"event":"ready","with":<steamid>}` | Session established. |
| `{"event":"message","from":<steamid>,"text":"…","timestamp":<unix>}` | A message arrived from the friend. |
| `{"event":"echo","to":<steamid>,"text":"…","timestamp":<unix>}` | A message you sent from another device. |
| `{"event":"typing","from":<steamid>,"timestamp":<unix>}` | The friend is typing. |
| `{"event":"game_invite","from":<steamid>,"text":"…","timestamp":<unix>}` | The friend sent a game invite (since v0.2.0). |
| `{"event":"other","with":<steamid>,"entry_type":<n>,"local_echo":<bool>,"text":"…"\|null,"timestamp":<unix>}` | Any other chat entry type, with Steam's raw `EChatEntryType` value (since v0.2.0). Plain mode doesn't print these. |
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

## `chat invite`

Invite a friend into a game that is **already running** on your account.

```text
aurelia chat invite <STEAMID> -a <APP_ID> [-c <CONNECT>] [--json]
```

| Option | Description |
| --- | --- |
| `-a, --app <APP_ID>` | The game to invite to. It must be the game your account is playing right now. |
| `-c, --connect <CONNECT>` | Optional connect string the game uses to join you. |

Steam takes an invite's game from the session that is playing it, so the game has to be
running first: started from the Steam client, the in-Wine Steam, or
[`play <APP_ID> --steam`](Usage-Launching#play) (`--steam` is implied for Family-Shared
games). Aurelia reads Steam's playing-session state
for your account and then:

| Your account | Result |
| --- | --- |
| Is playing `<APP_ID>` | The invite is sent through that session. |
| Is playing a different game | Refused: Steam would attach the other game. Invite to that app instead. |
| Isn't playing anything | Refused: start the game first. |
| State unknown (Steam sent none) | Refused: try again in a few seconds. |

Aurelia never reports a game as playing to send an invite, so it can't take over the game
session of your Steam client. A game started by `play` **without** `--steam` doesn't register a
game session with Steam, so you can't invite into it. Steam keeps no record of sent invites
(they don't appear in [`chat history`](#chat-history)), so only the friend can confirm one
arrived. Invites to offline friends may be dropped by Steam. The `--json` output is
`{ "steamid", "app_id", "sent": true }`.

```bash
aurelia chat invite 76561198042323314 --app 1942280
aurelia chat invite 76561198042323314 -a 730 -c "+connect_lobby 109775241050000001"
```
