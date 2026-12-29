# STFC Community Mod, unofficial build @TAG@

This is **not** a release of the original mod. It is the [STFC Community Mod](https://github.com/STFC-Mod/mod)
with extra sync options, built from [this fork](https://github.com/zaepho/stfc_community_mod). The original mod's
developers did not make, check or approve it, so please do not report its problems to them.

It is based on the original's development version @VERSION@, for **Windows only**.

## What is added

The original mod can send your game data to a sync target, such as a website or your own server. This build can send
more. Everything in this table is **off** until you turn it on.

| Option | What it sends |
| --- | --- |
| `fleets` | Now also the officers aboard each ship and its protected cargo limit |
| `away_assignments` | Now also the number of each mission's name |
| `profile`, `alliance` | Now also your name, and your alliance's id, name and tag |
| `mission_status` | Which missions you archived, and how far you are in each open mission |
| `peace_shield` | When your own station's Peace Shield ends |
| `chat_public`, `chat_alliance`, `chat_private` | Chat messages, including what other players wrote, and the avatar, frame and title that alliance and public chat senders wear |
| `alliance_members` | Player id, name and rank of everyone in your own alliance |
| `alliance_activity` | Last activity, contributions, alliance game tasks, level and Power of those members |
| `alliance_diplomacy` | How your alliance rates other alliances. Also looks up the name and alliance of players that the target asks about |

It also includes two of the original's unreleased changes: a Home button and a Kir'Shara attack queue switch in the
orbit menus. It fixes an error in the mining line on the card of a ship that occupies a node.

Every upload names this build in the header `stfc-mod-build`, so a target can tell which options it supports.

## Before you install

- **The file is not signed.** Windows Defender may block it or report it as a trojan; it has flagged builds of this
  fork before. If you would rather not allow an unsigned file, use the original mod. You can compare the checksum below
  and read or build the source yourself.
- **Chat and alliance options send other people's data.** Turn them on only for a target you trust, and tell your
  alliance.
- The game's [terms of service](https://www.scopely.com/en/legal/tos) restrict mods and extracting data. You use this at
  your own risk, and it comes with no warranty.

## Install

1. Close the game.
2. Open the game folder that holds `prime.exe`, usually
   `C:\Games\Star Trek Fleet Command\Star Trek Fleet Command\default\game`.
3. If there is a `version.dll` already, keep a copy of it somewhere else. Putting it back undoes this install.
4. Copy `version.dll` from the ZIP into that folder.
5. Start the game. `community_patch.log` in the same folder then names this build and says that it is unofficial.

Your settings file, `community_patch_settings.toml`, stays as it is.

## Turn on the extra options

Add the ones you want to the section of your own target in `community_patch_settings.toml`:

```toml
[sync.targets.my_server]
url = "https://example.com/sync"
token = "your token"
fleets = true
away_assignments = true
peace_shield = true
chat_alliance = true
alliance_members = true
```

The `chat_` and `alliance_` options in the table work only in a target's own section, not in `[sync]`, so other
targets never get them by accident. [Features](https://github.com/zaepho/stfc_community_mod/blob/@TAG@/docs/FEATURES.md)
describes each one.

## Source, license and credits

This build is under the [GPLv3](https://github.com/zaepho/stfc_community_mod/blob/@TAG@/LICENSE), like the original. Its
source is tag [`@TAG@`](https://github.com/zaepho/stfc_community_mod/tree/@TAG@), commit `@COMMIT@`.

The mod was created by Ripper, passed on to netniV and is built by the
[STFC Community Mod](https://github.com/STFC-Mod/mod) volunteers.
[Third-party notices](https://github.com/zaepho/stfc_community_mod/blob/@TAG@/docs/THIRD_PARTY.md) list the libraries.

SHA-256 of `version.dll`: `@SHA256@`
