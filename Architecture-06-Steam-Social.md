# Steam Social Subsystem

The social subsystem covers everything Aurelia does with *people* on Steam: the
friends roster and their live presence, friend requests, direct messaging, and an
interactive live-chat session. It is backed by three source files:

| File | Responsibility |
| --- | --- |
| `src/steam_client/friends.rs` | Friends roster, persona status, current-game tracking, SteamID resolution, add/remove friend requests, presence announcement |
| `src/steam_client/chat.rs` | Send direct messages, fetch message history, build a live chat client |
| `src/web/web_session.rs` | Authenticated *web* (HTTP) session for `steamcommunity.com` endpoints not reachable over the CM binary protocol |

All three plug into the single shared `SteamClient` connection (`steam-vent`'s
`Connection`). `friends.rs` and `chat.rs` are `SteamClient` submodules that pull
the struct and shared imports in via `use super::*` (`src/steam_client/friends.rs:10`,
`src/steam_client/chat.rs:9`). `web_session.rs` is a standalone module whose
sessions are minted from the CM connection by `SteamClient::web_session` (which
lives in `src/steam_client/market.rs:116`, not in the social files themselves).

---

## 1. Purpose & Role

Steam exposes two distinct transports:

- The **CM binary protocol** that `steam-vent` speaks (WebSocket to a Steam
  Connection Manager). Friends, presence, and chat all flow over this.
- **HTTP surfaces on `steamcommunity.com`** (market, inventory, wallet) that
  need browser-style cookies. `web_session.rs` covers these.

The friends/chat code maintains a live picture of the user's friends and lets the
user message them. `web_session.rs` is the bridge to the web-only Steam APIs.

---

## 2. `friends.rs`: Roster, Presence, Resolution, Requests

### Core types

| Type | Location | Purpose |
| --- | --- | --- |
| `Friend` | `src/steam_client/friends.rs:55` | One friend: `steam_id`, `relationship`, `persona_name`, `persona_state`, `game_app_id`, `game_name` |
| `WatcherEnd` | `src/steam_client/friends.rs:88` | Why `run_friends_watcher` returned: `LoggedOff(eresult)` or `StreamsClosed` |
| `Roster` = `HashMap<u64, Friend>` | `src/steam_client/friends.rs:96` | The roster, keyed by SteamID64 |
| `AddedFriend` | `src/steam_client/friends.rs:100` | Result of a friend request: `steam_id`, `persona_name` |

### Key constants

- `RELATIONSHIP_FRIEND = 3` (`:26`): the `EFriendRelationship` value for an
  accepted friend (0=None, 1=Blocked, 2=RequestRecipient, 3=Friend,
  4=RequestInitiator, 5=Ignored, 6=IgnoredFriend).
- `PERSONA_REQUEST_FLAGS = 787` (`:32`): `EClientPersonaStateFlag` bits requested
  from Steam: Status | PlayerName | Presence | GameExtraInfo | GameDataBlob.
- `PERSONA_REQUEST_CHUNK = 8` (`:40`) and `PERSONA_DRAIN_IDLE = 500ms` (`:51`):
  bound persona-data requests so a response burst never overflows steam-vent's
  16-slot per-kind notification buffer (which would drop updates as `Lagged`).

### How the roster is built

Steam pushes two messages that the module folds into the `Roster`:

- `CMsgClientFriendsList` → `apply_friends_list`. A non-incremental message is a
  full snapshot: entries absent from it are dropped, and entries still in it keep
  their persona fields (since v0.2.0; it used to clear the roster). Relationship
  `0` removes an entry. Any other relationship upserts while preserving known
  persona fields.
- `CMsgClientPersonaState` → `apply_persona_state`. Fills display name, online
  status, and current game, but only from fields Steam actually sent
  (`has_persona_state()`, `has_game_played_app_id()`, `has_game_name()`). Replies
  to `CMsgClientRequestFriendData` usually carry just the name, and reading the
  missing status as 0 used to mark every friend offline. An empty incoming name
  never clobbers a known one. App id `0` clears the in-game fields.

Both are pure functions over `&mut Roster`, covered by unit tests in
`src/steam_client/friends_tests.rs`.

A subtlety handled here: Steam pushes the friends list **once, right after logon**,
before any later `on::<T>()` subscription exists, so it lands in steam-vent's
internal `rest` buffer. `drain_unprocessed_into` (`:217`) recovers it via
`connection.take_unprocessed()`, applying friends-list messages *before*
persona-state ones so a full snapshot can't wipe persona data from the same burst.

### Persona state / presence values

`persona_state` is a raw `EPersonaState`: 0 offline, 1 online, 2 busy, 3 away,
4 snooze, 5 looking-to-trade, 6 looking-to-play (`:61-62`). Note `7` (invisible)
is used for *announcing your own* presence, see section 5.

### Roster lifecycle methods (on `SteamClient`)

| Method | Location | Notes |
| --- | --- | --- |
| `request_friend_data(ids)` | `:295` | Fire-and-forget `CMsgClientRequestFriendData`. Responses arrive async as persona-state messages. A no-op until this connection has announced a persona (`announced_persona()` is `None`): a request from an offline session would overwrite other clients' rosters |
| `drain_persona_data(...)` | `:320` | Internal helper that requests persona data in chunks and drains each response burst before the next. Shared by the watcher and the snapshot helper |
| `run_friends_watcher(roster)` | `:360` | Long-lived: recovers the logon burst (it no longer announces presence itself; the daemon announces before serving `friends`, see section 5), then loops on `CMsgClientFriendsList` / `CMsgClientPersonaState` / `CMsgClientPlayingSessionState` / `CMsgClientLoggedOff` streams. Re-requests persona data in chunks whenever the friends list changes, and re-requests friends without a name every 5 s, 6 times, after startup (`UNNAMED_RETRY_EVERY`, `UNNAMED_RETRIES`) (Steam ignores requests for a while after the presence announcement). A dropped (lagged) notification no longer ends the loop. Returns `WatcherEnd::LoggedOff(eresult)` when Steam ends the session, or `WatcherEnd::StreamsClosed`. Used by the daemon |
| `collect_friends(wait)` | `:458` | One-shot bounded snapshot for standalone (non-daemon) CLI use. Calls `announce_configured_presence` first. Best-effort, sorted by persona name (None last) then SteamID64 |

### SteamID resolution

> **Replaced in v0.1.38.** `resolve_steam_id` and the Community `?xml=1` lookup were
> removed. User arguments are now parsed by `steam_client::ident::parse_ident` into
> `Ident::Me`, `Ident::SteamId` (a SteamID64 or `/profiles/<id>` URL) or `Ident::Name`.
> Vanity URLs are rejected with `invalid_input`. `match_friend_name` resolves a name against
> the friends roster (exact case-insensitive match, else a unique prefix). The CLI glue is
> `resolve_user_ident` in `src/commands/common.rs`. Profiles come from
> `steam_client::profile` (`UserProfile`, CM-only) and wishlists from
> `steam_client::wishlist` (read, add, remove; Steam only serves friends' wishlists). The
> description below is kept for reference to v0.1.36 and earlier.

`resolve_steam_id(query)` (`:154`) resolved a free-form identifier **without a
Steam session**: Steam offers no people-search over CM, so it uses the public
Steam Community `?xml=1` endpoint (no API key required). Accepts:

- a 17-digit SteamID64 (taken as-is, name looked up best-effort),
- a profile URL (`steamcommunity.com/profiles/<id>`),
- a custom/vanity URL (`steamcommunity.com/id/<name>`), or
- a bare vanity slug.

It distinguishes these with four `LazyLock<Regex>` patterns (`:103-110`), treating
any 64-bit value ≥ `STEAMID64_INDIVIDUAL_BASE` (`0x0110000100000000`, `:101`) as a
ready SteamID. Profile XML is fetched by `fetch_community_xml` (`:119`, a `reqwest`
client with a 10s timeout and `aurelia` user-agent) and the name pulled from the
`<steamID>` element (CDATA-aware) by `parse_community_name` (`:137`).

### Add / remove friends

| Method | Location | Behaviour |
| --- | --- | --- |
| `add_friend(steam_id)` | `:496` | Sends `CMsgClientAddFriend` as a job, waits up to 15s for `CMsgClientAddFriendResponse`. On non-OK `EResult` it raises a friendly message via `add_friend_error` (`:113`), e.g. 15 access denied, 25 list full, 84 rate-limited |
| `remove_friend(steam_id)` | `:522` | Sends `CMsgClientRemoveFriend`. Also cancels/declines a pending request. Fire-and-forget: Steam sends no ack |

---

## 3. `chat.rs`: Direct Messaging & Live Chat

This file handles the *messaging* half. The live send/receive path wraps the
`steam-vent-chat` `ChatClient` (the `aurelia-steam-vent-chat` crate fork,
imported at `src/steam_client/chat.rs:11`). History uses the `FriendMessages`
`GetRecentMessages` service method directly.

### Types

| Type | Location | Fields |
| --- | --- | --- |
| `ChatMessage` | `src/steam_client/chat.rs:68` | `sender` (SteamID64), `from_self`, `message`, `timestamp` (unix secs), for the history view |
| `SentMessage` | `src/steam_client/chat.rs:81` | `server_timestamp`, `modified_message` (the server-stored form, e.g. bbcode applied, if it differs) |

### Methods (on `SteamClient`)

| Method | Location | Notes |
| --- | --- | --- |
| `chat_client()` | `:97` | Builds a `ChatClient` over a **clone** of the shared connection (steam-vent multiplexes jobs over one connection, so the clone is cheap). The caller must hold the returned client for the chat session's lifetime because the event stream is type-tied to it |
| `send_chat_message(target, message)` | `:103` | Validates the target SteamID64, calls `ChatClient::send_message`, returns a `SentMessage` |
| `recent_chat_messages(target, count)` | `:119` | Sends `CFriendMessages_GetRecentMessages_Request` and maps the response. Steam returns most-recent-first |
| `invite_to_game(target, app_id, connect)` | `:189` | Since v0.2.0. Reads the account's playing-session state (`fetch_playing_session`), checks it with `check_invite`, then sends `CMsgClientInviteToGame`. Steam takes the invite's game from the session that plays it, so only an app already running on the account is allowed. It never sends `CMsgClientGamesPlayed` |
| `playing_session()` / `fetch_playing_session()` | `:155` / `:164` | The last `CMsgClientPlayingSessionState` (`playing_app`, `playing_blocked`) Steam pushed for this connection. Steam sends it once at logon; the watcher's logon drain and its stream keep it, and `fetch_playing_session` waits up to 3 s if it's unknown |

A notable detail in `recent_chat_messages`: `FriendMessage` carries only the
**32-bit account id** of the sender, so the code masks its own SteamID64 to the
low 32 bits (`me & 0xFFFF_FFFF`, `:125`) and compares to set `from_self`. In a 1:1
conversation any non-self message is from the friend.

### Interactive live session

The interactive `aurelia chat open <steamid>` flow is driven from
`cmd_chat_open` in `src/commands/social.rs:311`, not from `chat.rs` itself. It:

1. announces presence so Steam delivers incoming messages
   (`announce_configured_presence`; skipped while the host Steam client runs, in
   which case a non-JSON session prints a note that names, status and incoming
   messages may be missing),
2. builds the `ChatClient` via `chat_client()` and calls `chat.listen()` for the
   live event stream (`src/commands/social.rs:324-325`),
3. `select!`s between incoming `ChatEvent`s (rendered by `render_chat_event`,
   `src/commands/social.rs:235`) and lines read with `output::read_line_opt()`
   (the shared stdin reader, which inside the daemon reads the forwarding client's
   stdin), which are sent via `send_chat_message` (`src/commands/social.rs:352`).

The session ends on stdin EOF or when the notification stream closes. It runs
naturally over the daemon's shared, already-online connection.

---

## 4. `web_session.rs`: Authenticated Web Endpoints

The Steam Community Market, inventory, and wallet are HTTP surfaces on
`steamcommunity.com`, **not** the CM binary protocol. They authenticate with
browser cookies, chiefly `steamLoginSecure`. `web_session.rs` holds those cookies
plus a `reqwest` client.

### `WebSession` (`src/web/web_session.rs:21`)

| Field | Purpose |
| --- | --- |
| `http` | `reqwest::Client` (20s timeout, `aurelia` UA, **redirects disabled**) |
| `steam_id` | SteamID64 this session is authenticated as |
| `sessionid` | The `sessionid` CSRF token (a client-generated 24-hex value, which Steam only checks matches the form field on POSTs) |
| `cookie` | `Cookie:` header value behind `Arc<Mutex<Secret>>`, so cookies Steam sets during the market eligibility check can be merged in (clones share it) |

Cookies are hand-set on a `Cookie:` header rather than via reqwest's cookie store,
so no extra crate feature is needed.

### Construction & tokens

`WebSession::new(steam_id, web_access_token, country)` (`:35`) builds the cookie
string. The key cookie is:

```
steamLoginSecure = urlencode("<steamid64>||<access_token>")   // "|" → %7C
sessionid        = <random 24-hex>
steamCountry     = <country>   // optional; some market endpoints use it for wallet currency
```

The `web_access_token` is a short-lived, **web-scoped** access token minted off the
CM session by `SteamClient::web_session` (`src/steam_client/market.rs:116`), which
exchanges the connection's refresh token via
`Authentication.GenerateAccessTokenForApp`, reusing the one shared connection, no
extra logon.

### Methods & error mapping

| Item | Location | Notes |
| --- | --- | --- |
| `steam_id()` | `:65` | Authenticated SteamID64 |
| `sessionid()` | `:70` | CSRF token, echoed in POST bodies for write actions |
| `get_text(url)` | `:77` | Authenticated GET (`send_get`, `:88`, through `crate::core::net::send_with_retry`) returning body text. If Steam redirects to its market `eligibilitycheck` page, it visits that page once (`pass_eligibility_check`, `:104`), merges the returned `Set-Cookie` values into the session's cookie header and retries the GET once. Then runs through `read_checked` |
| `pass_eligibility_check(url)` | `:104` | A redirect to `/login` → session rejected. No `Set-Cookie` in the reply → `ineligible_error()` (typed `AccessDenied`: Market not yet available). Otherwise `merge_cookies` (`:173`) adds/updates cookies but never lets the server replace `steamLoginSecure` or `sessionid` |
| `ineligible_error()` | `:151` | Typed `ErrorKind::AccessDenied`: the account needs the Steam Guard Mobile Authenticator for 15+ days before market and wallet work |
| `read_checked(resp)` | `:200` | Maps failures: 429 → rate-limit, 401/403 → session rejected (`aurelia login --reconnect`), redirect to `eligibilitycheck` → Market not yet available (`ineligible_error`), redirect to `/login` → session rejected |
| `ECON_IMAGE_BASE` | `:16` | CDN base for economy item icons (relative `icon_url` values) |

Redirects are disabled deliberately: an unauthenticated request bounces to the
login page, so a 30x is treated as a definitive "session rejected" signal rather
than a confusing redirect loop or a login-page body parsed as data.

---

## 5. Presence Configuration (defaults to invisible)

Aurelia logs on with a refresh token, which makes the CM session **offline** by
default. Steam then withholds friend persona state *and* incoming chat until the
client declares a persona. The social subsystem therefore announces a persona on
startup.

| Method | Location | Behaviour |
| --- | --- | --- |
| `announce_persona(persona_state)` | `src/steam_client/friends.rs:253` | Sends `CMsgClientChangeStatus` with `need_persona_response=true` so Steam pushes friends' persona state in reply. `persona_state` is a raw `EPersonaState`. Since v0.2.0 it skips the send when this connection (by `session_id`) already announced the same state: Steam ignores friend-data requests for 10 to 20 s after each announcement. The last announcement is kept in the `ANNOUNCED` static as `(session_id, state)` |
| `announced_persona()` | `:271` | The state this connection last announced, or `None`. Gates `request_friend_data` and the daemon's first-announcement name wait |
| `announce_configured_presence()` | `:280` | Returns without announcing while the host Steam client runs (`host_steam_owns_presence`). Otherwise reads `LauncherConfig::chat_presence`, falls back to **invisible (7)** if config can't be read |
| `host_steam_owns_presence()` | `:204` | `crate::core::utils::is_steam_running()`. A desktop Steam client on the same account would be signed out of Friends & Chat by Aurelia's announcement, so Aurelia stays unannounced |

The configured presence comes from `ChatPresence` in `src/core/config.rs:90`:

| Variant | `persona_state()` (`src/core/config.rs:98`) |
| --- | --- |
| `Offline` (**default**) | `7` (invisible) |
| `Online` | `1` |

`ChatPresence` derives `Default` → `Offline`, and `LauncherConfig.chat_presence`
is `#[serde(default)]` (`src/core/config.rs:112`), so an unset config yields invisible.
The standalone `collect_friends`/`cmd_chat_open` call `announce_configured_presence`
directly. Under the daemon, `shared_roster` calls `announce_and_await_names`
(`src/daemon/mod.rs:365`): it announces, and on the session's first announcement waits
up to 5 s (`ANNOUNCE_NAME_WAIT`) for every friend in the roster to get a persona name. `run_friends_watcher`
does not announce. While the host Steam client runs nothing is announced, so persona
names, status and incoming chat may be missing. `cmd_friends` (non-JSON) and
`cmd_chat_open` then print a note saying so (`HOST_STEAM_NOTE`,
`src/commands/social.rs`).

---

## 6. Key Types, Functions & Cross-Module Interactions

### Cross-module map

| Caller | Calls | Where |
| --- | --- | --- |
| `src/daemon/mod.rs` | `run_friends_watcher(roster)`, `announce_configured_presence` (in `announce_and_await_names`) | `:346`, `:369`. The daemon owns the shared `Arc<StdRwLock<Roster>>` (`:175`, `:251`) and imports `Friend`, `Roster`, `SteamClient` (`:30`) |
| `src/commands/social.rs` `cmd_chat_open` | `chat_client()`, `chat.listen()`, `send_chat_message`, `announce_configured_presence`, `host_steam_owns_presence` | `src/commands/social.rs:311` |
| `src/commands/social.rs` | `send_chat_message`, `recent_chat_messages` | `src/commands/social.rs:182`, `:216` |
| `src/commands/social.rs` `cmd_friends` | `shared_roster` (daemon) or `collect_friends`, `host_steam_owns_presence` | `src/commands/social.rs:19` |
| `friends.rs::announce_configured_presence` | `host_steam_owns_presence` → `crate::core::utils::is_steam_running`, then `crate::core::config::load_launcher_config` → `ChatPresence::persona_state` | `src/steam_client/friends.rs:280`, `src/core/config.rs` |
| `market.rs::web_session` | `WebSession::new` | `src/steam_client/market.rs:133` → `src/web/web_session.rs:35` |
| `web_session.rs` consumers (market/inventory/wallet in `market.rs`) | `WebSession::get_text`, `sessionid` | `src/web/web_session.rs:77`, `:70` |

### Shared infrastructure

- **Single connection**: every method here pulls `self.connection` (a steam-vent
  `Connection`) from the parent `SteamClient`. Chat and the watcher clone it
  because the cheap clone shares the live session and the event/notification
  streams are tied to a live `Connection` value's lifetime.
- **External crates**: `steam-vent` + `steam-vent-proto` (CM protocol),
  `steam-vent-chat` (the `aurelia-steam-vent-chat` fork, live chat), `steamid_ng`
  (SteamID validation), `regex` (profile-URL parsing in `ident.rs`), `reqwest`
  (all of `web_session.rs`).
- **One HTTP path**: since the Community XML lookup was removed (v0.1.38),
  `WebSession` is the only web client in the social code. Its cookie header is a
  `crate::core::secret::Secret`, so the access token never shows in `Debug` output
  and is zeroed on drop.
