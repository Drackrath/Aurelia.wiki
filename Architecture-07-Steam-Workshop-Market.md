# Workshop & Community Market

## 1. Purpose & Role

This area of Aurelia lets the CLI interact with two Steam content ecosystems that sit *next to* a game rather than inside it:

- **Steam Workshop**: user-published add-on content (mods, maps, collections). Aurelia can browse/search it, read item and collection metadata, subscribe/unsubscribe, download and install item content to disk, uninstall, rate, and read/post comments.
- **Steam Community Market**: the in-client marketplace for tradable/marketable items. Aurelia can view an account's inventory, look up item prices, search listings, read the wallet balance, and list the account's own active listings and buy orders. It is **read-only** in Phase 1. Buying and selling are planned.

The implementation spans three files, all part of the `steam_client` module (registered in `src/steam_client/mod.rs:115,157,159`):

| File | Responsibility |
|------|----------------|
| `src/steam_client/workshop.rs` | Workshop metadata, subscriptions, install/uninstall orchestration, voting, comments |
| `src/steam_client/workshop_manifest.rs` | Read/write of the on-disk `appworkshop_<appid>.acf` install record |
| `src/steam_client/market.rs` | Market/inventory/wallet over the Steam **web** session |

A key architectural distinction: Workshop methods talk to the **CM (Connection Manager) connection** via protobuf service methods/jobs, whereas Market methods talk to **`steamcommunity.com` web endpoints** and therefore need a minted web session.

The shared data models live in `src/core/models.rs` (`WorkshopItem`, `WorkshopItemKind`, `WorkshopQueryPage`, `WorkshopInstalledInfo`, `WorkshopComment` at `src/core/models.rs:416-480`). The CLI command surface lives in `src/app/cli/` (`WorkshopCommand` at `src/app/cli/workshop.rs:8`, `MarketCommand` at `src/app/cli/social.rs:18`), with handlers in `src/app/commands/workshop.rs` and `src/app/commands/market.rs`.

---

## 2. Workshop

All networked Workshop methods are `impl SteamClient` and begin by borrowing the live connection via `require_connection` (`src/steam_client/mod.rs:265`), which yields the typed `auth_required` error ("not logged in") when there is no connection.

### 2.1 Browse / Search

`query_workshop_files` (`src/steam_client/workshop.rs:149`) wraps `PublishedFile.QueryFiles` and returns one page as a `WorkshopQueryPage` (`items`, `total`, `next_cursor`).

| Parameter | Notes |
|-----------|-------|
| `app_id` | Game to browse |
| `search_text` | Optional, ignored when empty |
| `query_type` | `EPublishedFileQueryType` (see table below) |
| `cursor` | `"*"` for first page, else previous `next_cursor` |
| `numperpage` | Clamped to Steam's `1..=100` |
| `required_tags` | Optional tag filter |

It sets `return_details(true)` and `return_children(true)` so each result maps to a complete `WorkshopItem`. Sort values (mapped by `WorkshopSort` in `src/app/cli/args.rs:191`):

| Sort | `query_type` |
|------|--------------|
| Trend | 3 |
| Popular (by vote) | 0 |
| Recent (publication date) | 1 |
| Updated (last updated) | 21 |
| Most subscribed | 9 |
| Text search | 12 |

### 2.2 Info (item & collection)

- `fetch_published_file_details` (`src/steam_client/workshop.rs:106`): batched `PublishedFile.GetDetails` for a slice of ids. Sets `includechildren(true)`. Ids the service returns no usable data for (`result != 1` or zero id, i.e. deleted/private/invalid) are skipped with a warning rather than failing the batch.
- `detail_to_workshop_item` (`src/steam_client/workshop.rs:69`): free helper mapping a `PublishedFileDetails` into a `WorkshopItem`. An entry is classified `WorkshopItemKind::Collection` only when its `file_type()` is `FILE_TYPE_COLLECTION` (2, `k_EWorkshopFileTypeCollection`), otherwise `WorkshopItemKind::Item`. A plain item can also have `children`: those are its required items, kept in `WorkshopItem.children` but not expanded. (Before this, any entry with children counted as a collection, so installing a mod also installed its dependencies.) A `fallback_app_id` is supplied because `QueryFiles` results sometimes omit `consumer_appid`.

### 2.3 Collections expansion

`expand_collections` (`src/steam_client/workshop.rs:199`) flattens a mix of item and collection ids into a de-duplicated, first-seen-ordered list of **leaf** item ids:

- Breadth-first by depth level: a whole frontier is resolved in one batched `GetDetails` call.
- Cycle protection via a `visited` set. Recursion capped at `MAX_COLLECTION_DEPTH = 8` (`src/steam_client/workshop.rs:28`). At the cap, remaining ids are treated as leaves.
- Unknown ids (those Steam returned nothing for) are also treated as leaves so the caller still sees them.
- Each level is processed by `expand_frontier` (`src/steam_client/workshop.rs:34`): only `Collection` entries are expanded. An item's required items are logged at debug level, not added.

This is what lets `workshop install/subscribe/uninstall` accept a collection id and act on every member (the CLI's `--no-recurse` flag bypasses it).

### 2.4 Subscribe / Unsubscribe & subscription enumeration

| Function | Wire call | Notes |
|----------|-----------|-------|
| `fetch_subscribed_items` (`src/steam_client/workshop.rs:249`) | `ClientUCMEnumerateUserSubscribedFilesWithUpdates` | Sent as a **client job** (`connection.job`), not a service method. Returns the user's subscribed `publishedfileid`s for an app. Warns on non-OK `eresult`. |
| `subscribe_published_file` (`src/steam_client/workshop.rs:282`) | `PublishedFile.Subscribe` | `notify_client(true)` |
| `unsubscribe_published_file` (`src/steam_client/workshop.rs:300`) | `PublishedFile.Unsubscribe` | `notify_client(true)` |

Subscription state is *separate* from on-disk install state (see Status).

### 2.5 Rate

`vote_workshop_item` (`src/steam_client/workshop.rs:319`) wraps `PublishedFile.Vote`: `up = true` is thumbs-up, `false` thumbs-down.

### 2.6 Comments

Comment threads are keyed by the item creator's SteamID64 + the publishedfileid, so both methods first call the private helper `workshop_item_creator` (`src/steam_client/workshop.rs:340`), which resolves the creator via `fetch_published_file_details` and fails if it is `0`.

| Function | Wire call | Notes |
|----------|-----------|-------|
| `workshop_comments` (`src/steam_client/workshop.rs:353`) | `Community.GetCommentThread` | Paged via `start`/`count` (count clamped `1..=100`). Thread type `PublishedFile_Public`. Maps to `WorkshopComment` (`id`, `author`, `timestamp`, `text`, `upvotes`). |
| `post_workshop_comment` (`src/steam_client/workshop.rs:391`) | `Community.PostCommentToThread` | Returns the new `gidcomment`. |

### 2.7 Status: installed vs subscribed + update detection

There is no single "status" method in the client. The view is composed in `cmd_workshop_status` (`src/app/commands/workshop.rs:311`):

1. Read the **local** install set with `read_installed_workshop` (no network).
2. Best-effort fetch the **subscribed** ids with `fetch_subscribed_items` (`unwrap_or_default` so `status` still works offline).
3. Take the union of installed + subscribed ids and batch-fetch current details with `fetch_published_file_details`.
4. **Update detection** (`src/app/commands/workshop.rs:354-358`): an item shows `update_available` when it is installed *and* the live `hcontent_file` (current manifest gid) is non-zero and differs from the locally recorded `manifest_id`.

So three orthogonal flags per item: `installed`, `subscribed`, `update`.

### 2.8 Install / Download (how content reaches disk)

`install_workshop_item` (`src/steam_client/workshop.rs:420`) mirrors `install_game`, returning a `Receiver<DownloadProgress>` so the CLI drives it with the same progress machinery:

- **Constraint:** v1 supports **SteamPipe** items only (those with a non-zero `hcontent_file`). Legacy `file_url` UGC bails with an error (`src/steam_client/workshop.rs:425`).
- The **workshop depot id equals the consumer app id** (`depot_id = app_id`, `src/steam_client/workshop.rs:436`). The manifest to download is the item's `hcontent_file`.
- Destination dir and ACF path are computed from `workshop_manifest.rs` helpers (see §2.10).
- A spawned task emits `Queued`, updates the shared `DownloadState`, then runs a 250 ms ticker (`spawn_progress_reporter`, `src/steam_client/download.rs:249`) forwarding live byte counters as `Downloading` messages.
- The actual transfer delegates to `download_depot_to` (defined in `src/steam_client/install.rs:646`), the shared CDN depot downloader.
- **On success**, it records the item via `upsert_installed_item`, then emits `Completed`. If the manifest write fails after a good download, it emits `Failed` noting "content downloaded but failed updating workshop manifest".

### 2.9 Uninstall & local read

- `uninstall_workshop_item` (`src/steam_client/workshop.rs:539`): removes the content directory (`remove_dir_all`) and the ACF entry via `remove_installed_item`. Succeeds quietly if nothing is installed.
- `read_installed_workshop` (`src/steam_client/workshop.rs:518`): purely local, it parses the ACF into `WorkshopInstalledInfo` (`id`, `manifest_id`, `size`, `time_updated`). No session required.

### 2.10 On-disk layout (`workshop_manifest.rs`)

This module is deliberately self-contained (no `use super::*`). It manages Steam's per-app Workshop record `appworkshop_<appid>.acf`.

**Path helpers:**

| Helper | Returns |
|--------|---------|
| `workshop_manifest_path` (`src/steam_client/workshop_manifest.rs:37`) | `<library>/steamapps/workshop/appworkshop_<appid>.acf` |
| `workshop_content_dir` (`src/steam_client/workshop_manifest.rs:45`) | `<library>/steamapps/workshop/content/<appid>/<publishedfileid>/` |

The library root comes from `load_launcher_config().steam_library_path` (`src/core/config.rs`), read at the top of each install/uninstall/read method.

**Record type:** `InstalledWorkshopItem` (`src/steam_client/workshop_manifest.rs:20`): `published_file_id`, `manifest_id`, `size`, `time_updated`. (`pub(crate)`.)

**Read/write functions:**

| Function | Behaviour |
|----------|-----------|
| `read_workshop_manifest` (`:65`) | Parse the ACF, returning an empty `Vec` if the file is absent |
| `upsert_installed_item` (`:81`) | Insert-or-replace by id, recompute `SizeOnDisk`, create parent dirs, rewrite |
| `remove_installed_item` (`:109`) | Drop the id from both blocks. Quiet no-op if file/entry missing |
| `write_workshop_manifest` (`:134`) | Serialises the VDF/ACF, emitting both `WorkshopItemsInstalled` and `WorkshopItemDetails` blocks plus a summed `SizeOnDisk`. Since v0.3.1 the file is replaced atomically (`crate::core::atomic::write_atomic`), so a crash or a full disk can't leave a truncated record |
| `parse_installed_items` (`:193`) | Line-by-line state-machine parser over the two blocks. Merges them, preferring `WorkshopItemsInstalled` for size/time and falling back to `WorkshopItemDetails` for `manifest` |

`extract_quoted_values` is the shared quoted-string helper, imported from `crate::core::acf` (`:9`). The module has its own test suite (`src/steam_client/workshop_manifest/tests/store.rs`) covering round-trips, upsert-replace, removal, missing files, and path helpers.

---

## 3. Market

Declared in `src/steam_client/market.rs`. The header (`:1-10`) sets the model: these are **web** endpoints, so account-scoped reads need a logged-in web session, while public lookups need no session. All of them are free functions.

### 3.1 Web session (Phase 0 prerequisite)

`SteamClient::web_session` (`src/steam_client/market.rs:116`) mints a short-lived web session from the existing CM connection: it exchanges the connection's refresh token for a web-scoped access token via `Authentication.GenerateAccessTokenForApp`, then builds the `steamLoginSecure`/`sessionid` cookies. It reuses the one shared connection (no extra logon) and delegates cookie construction to `WebSession::new` in `src/web/web_session.rs:32`, passing the connection's IP country as `steamCountry`.

The account-scoped reads below take any `WebSession` (`inventory_via`, `wallet_via`, `my_listings_via`). The CLI gets one from `web_access()` (`src/app/commands/common.rs`): the CM-minted session when logged in, otherwise a session built from a browser token stored by `login --web-token` (checked for expiry with 60 s leeway by `web_token::check_stored_expiry`). HTTP fetches go through `WebSession::get_text` (`src/web/web_session.rs:69`). If Steam redirects a GET to its market `eligibilitycheck` page, `get_text` visits that page once, merges the cookies it sets and retries; only when no cookie comes back does it fail with the typed "Market not yet available" error (see [06, `web_session.rs`](Architecture-06-Steam-Social#4-web_sessionrs-authenticated-web-endpoints)).

### 3.2 Inventory view

`inventory_via(web, app_id, context_id)` (`src/steam_client/market.rs:146`) GETs `steamcommunity.com/inventory/<steamid>/<appid>/<context>` and parses with `parse_inventory` (`:304`). `context_id` is usually 2 (Steam community items use 6). Each `InventoryItem` (`:22`) carries `asset_id`, `class_id`, `name`, `market_hash_name`, `item_type`, `amount`, `tradable`, `marketable`, and an absolute `icon_url` (prefixed with `ECON_IMAGE_BASE`). Parsing indexes the `descriptions` array by `(classid, instanceid)` to enrich each asset. A `success:0` body (e.g. private inventory) surfaces Steam's error message.

### 3.3 Item price lookup (public)

`market_price(app_id, market_hash_name, currency)` (`src/steam_client/market.rs:180`): public free function, no session. Wraps the `priceoverview` endpoint. `currency` is a Steam currency id (1=USD, 2=GBP, 3=EUR, …). Returns a `MarketPrice` (`:46`) with `lowest_price`, `median_price`, `volume` (all Steam-formatted strings). HTTP 429 yields an explicit rate-limit error. `success != true` yields a "no market data … names are case-sensitive and exact" hint.

### 3.4 Search Community Market (public)

`market_search(query, app_id, count)` (`src/steam_client/market.rs:222`): public free function. Wraps `market/search/render/` and returns `(total_count, Vec<MarketSearchResult>)`. Each result (`:56`) carries `name`, `market_hash_name`, `app_id`, `app_name`, `sell_listings`, `sell_price` (minor units/cents) and `sell_price_text`. Also handles HTTP 429.

Both public lookups use `public_client()` (`:174`), i.e. `crate::core::net::steam_web_client()` (`aurelia` UA, 20 s timeout).

### 3.5 Wallet

`wallet_via(web)` (`src/steam_client/market.rs:168`) fetches the market homepage and runs `parse_wallet` (`:444`), which extracts the inline `g_rgWalletInfo = {…};` script var by regex and reads `wallet_currency`, `wallet_country`, `wallet_balance`. The resulting `WalletBalance` (`:98`) includes `balance_cents`, `currency`, `country`, and a human `formatted` string built by `format_currency` (`:478`) / `currency_code` (`:484`, a common-subset id→ISO map).

### 3.6 Listings (read-only, buying/selling planned)

`my_listings_via(web)` (`src/steam_client/market.rs:160`) GETs `market/mylistings/?norender=1` and parses via `parse_my_listings` (`:388`) into `MyMarketState` (`:91`):

- `MyListing` (`:71`): `listing_id`, `market_hash_name`, `price` (cents).
- `MyBuyOrder` (`:80`): `buy_order_id`, `market_hash_name`, `price`, `quantity`.

A `success:false` body means the request wasn't authenticated (distinct from an authed account with simply no listings) and prompts `aurelia login --reconnect`. **No place-listing / buy-order / purchase methods exist**. These are the planned write operations.

JSON robustness helpers shared across parsers: `as_i64_loose` / `as_u64_loose` (`:293,299`, coerce number-or-string) and `parse_json_array` (`:257`, map a JSON array, dropping `None`s).

---

## 4. Key Types, Functions & Cross-Module Interactions

### Key types

| Type | Defined in |
|------|-----------|
| `WorkshopItem`, `WorkshopItemKind`, `WorkshopQueryPage`, `WorkshopInstalledInfo`, `WorkshopComment` | `src/core/models.rs:416-480` |
| `InstalledWorkshopItem` (`pub(crate)`) | `src/steam_client/workshop_manifest.rs:20` |
| `InventoryItem`, `MarketPrice`, `MarketSearchResult`, `MyListing`, `MyBuyOrder`, `MyMarketState`, `WalletBalance` | `src/steam_client/market.rs:22-107` |
| `WebSession` | `src/web/web_session.rs:21` |
| `DownloadProgress`, `DownloadProgressState`, `DownloadState` | `src/core/models.rs:292-389` |

### Cross-module interactions

| From | Calls | Where |
|------|-------|-------|
| `workshop.rs::install_workshop_item` | `workshop_manifest::workshop_content_dir` / `workshop_manifest_path` / `upsert_installed_item` | `src/steam_client/workshop.rs:441,448,491` |
| `workshop.rs::install_workshop_item` | `SteamClient::download_depot_to` (shared depot downloader) | `src/steam_client/install.rs:646` |
| `workshop.rs::{install,uninstall,read}_*` | `load_launcher_config` (library root) | `src/core/config.rs` |
| `workshop.rs::uninstall_workshop_item` | `workshop_manifest::workshop_content_dir` / `remove_installed_item` | `src/steam_client/workshop_manifest.rs:45,109` |
| `workshop.rs::read_installed_workshop` | `workshop_manifest::read_workshop_manifest` | `src/steam_client/workshop_manifest.rs:65` |
| `market.rs` (all account-scoped `*_via`) | `WebSession::get_text` on a session from `web_access()` (`SteamClient::web_session` or a stored web token) | `src/app/commands/common.rs`, `src/steam_client/market.rs:116`, `src/web/web_session.rs:69` |
| `market.rs::parse_inventory` | `ECON_IMAGE_BASE` | `src/web/web_session.rs:16` |
| `src/app/run.rs` dispatch → `src/app/commands/{workshop,market}.rs` handlers | every public function above | `src/app/run.rs:366-380`, `:613-646` |
| `commands/workshop.rs::cmd_workshop_status` | `read_installed_workshop` + `fetch_subscribed_items` + `fetch_published_file_details` | `src/app/commands/workshop.rs:311` |

### Transport summary

- **Workshop** → CM connection protobuf: `service_method` for `PublishedFile.*` / `Community.*`, `job` for the UCM subscribe-enumeration message.
- **Market** → `steamcommunity.com` HTTP: authenticated via a `WebSession` (inventory, wallet, my listings) or anonymous `public_client` (price, search).
