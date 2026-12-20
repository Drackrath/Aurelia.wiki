# aureliaworks compared with Valve's client

How the answers of the [aureliaworks](Aureliaworks) stand-in compare with Valve's own
`steamclient.so`, method by method. Measured on 2026-12-20 on 64-bit Linux with app 480 (Spacewar),
using `aureliaworks-probe` from the aureliaworks `dev` branch.

> **Read this first:** Valve's client ran with a signed-in Steam. The stand-in ran against a fake
> daemon that has no account data. Most of the remaining differences come from that, not from wrong
> answers. A run against a live Aurelia daemon is still missing.

## Results

| | Calls |
|---|---:|
| Made in each run | 2,411 |
| Same answer from both | 1,862 |
| Different, and Valve's client crashed | 90 |
| Different, both answered | 459 |
| Crashed the stand-in | 0 |

The probe calls the read-only methods (`Get*`, `BIs*`, `Is*` and a few more) of 158 interface versions,
once with empty arguments and some again with real ones. It leaves out methods that change something,
most methods that send a request to Steam's servers, and the game server interfaces.

## Wrong answers found and fixed

| Method | Stand-in before | Valve, and the stand-in now |
|---|---|---|
| `ISteamUser::GetHSteamUser` | 0 | the user handle |
| `ISteamFriends::GetPlayerNickname`, no nickname set | empty text | `NULL`. Games could have shown a blank name. |
| `ISteamNetworking::GetMaxPacketSize` | 0 | 1200 |
| `ISteamUser::GetVoice`, not recording, no buffer | buffer too small | not recording |
| Friend avatars for SteamID 0 | still loading (-1) | none (0) |

### Shifted methods in old interfaces

A comparison with the interface tables in Proton 11.0 had already found methods in the wrong place.
The stand-in counted methods that Valve's SDK only has on PlayStation 3, on Valve's own servers or
outside Steam, so later methods moved down and a game got a different one than it asked for.
The affected tables were:

- `SteamClient010` to `016`. From slot 23 on (24 in `011`), this hit HTTP, Workshop and other interfaces.
- `SteamUtils005` and `006`
- `STEAMREMOTESTORAGE_INTERFACE_VERSION005` and `012` to `014`
- `SteamNetworkingSockets003` and `004`

All are fixed. In this run, the probed methods of these tables answer the way they do in neighbouring versions.

## Remaining differences

| Group | Examples | Likely reason |
|---|---|---|
| Account, library and friends | `BLoggedOn`, `BIsSubscribedApp`, `GetFriendCount`, `GetPersonaName`, `GetPlayerSteamLevel` | No account data in the fake daemon |
| Stats and Cloud | `GetNumAchievements`, `GetQuota`, `IsCloudEnabledForApp` | No account data in the fake daemon |
| Parts of Valve's client that the stand-in does not have | `ISteamMusic`, names and images of controller buttons | Not available on purpose, or not implemented |
| Networking status | `GetAuthenticationStatus`, `GetRelayNetworkStatus` | No certificate in the fake daemon, and no Steam Datagram Relay |
| Text for invalid input | `GetLobbyMemberData`, `GetFriendsGroupName`, `GetProfileItemPropertyString` | Valve returns `NULL`, the stand-in an empty text |

The reasons are read from the results. Only a run with a live daemon can confirm them.

## Calls that crash Valve's client

90 calls with empty arguments crash Valve's client, because it does not check for missing pointers.
The stand-in survives all of them. Real games pass valid arguments, so this rarely matters to them.

| Interface | Methods |
|---|---|
| `ISteamUGC` | `GetQueryUGCResult`, `GetQueryUGCStatistic`, `GetQueryUGCAdditionalPreview`, `GetItemInstallInfo`, `GetItemUpdateInfo`, `GetNumSupportedGameVersions`, `GetSupportedGameVersionData` |
| `ISteamRemoteStorage` | `GetUGCDetails` |
| `ISteamUser` | `GetEncryptedAppTicket`, `GetCompressedVoice` |
| `ISteamNetworkingSockets` | `GetHostedDedicatedServerAddress`, `GetHostedDedicatedServerPort` |
| `ISteamNetworkingUtils` | `GetConfigValueInfo`, `GetLocalPingLocation` |
| `ISteamInput`, `ISteamController` | `GetConnectedControllers`, `GetActiveActionSetLayers` |
| `ISteamInventory` | `GetItemDefinitionIDs` |
| `ISteamUtils` | `IsAPICallCompleted`, `GetAPICallFailureReason`, `IsOverlayEnabled` |
| `ISteamAppList`, `ISteamVideo` | `GetAppInstallDir`, `GetOPFStringForApp` |

Not every version crashes. `ISteamUtils`, for example, only does in versions `002` and `003`.

## Run it yourself

`docs/conformance.md` in the aureliaworks repository has the commands. Before you start:

- Steam shows you as playing the app while the probe runs.
- The crashes happen in the probe, not in your running Steam, but Steam's crash handler may upload
  reports about them to Valve.
- The output files name your account, friends and folders. Do not share them.
