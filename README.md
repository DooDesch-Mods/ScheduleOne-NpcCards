# NPC Cards - Add New NPCs in One Click for Schedule I

> 🛟 **Need help or found a bug?** Get support at [support.doodesch.de/npccards](https://support.doodesch.de/npccards).

📖 **Documentation:** [docs.doodesch.de/mods/npccards/](https://docs.doodesch.de/mods/npccards/)

**Download:** [Nexus Mods](https://www.nexusmods.com/schedule1/mods/3015) · [Thunderstore](https://thunderstore.io/c/schedule-i/p/DooDesch/NPC_Cards/) · [GitHub Releases](https://github.com/DooDesch-Mods/ScheduleOne-NpcCards/releases)

> 🕕 **Updates on Thunderstore:** To avoid flooding Thunderstore with small releases, I upload there at most once a day, so it can be a bit behind. If you want the newest version right away, get it from [Nexus Mods](https://www.nexusmods.com/schedule1/mods/3015) or [GitHub](https://github.com/DooDesch-Mods/ScheduleOne-NpcCards/releases/latest).

[![Discord](https://mods.doodesch.de/img/badge.svg)](https://mods.doodesch.de) [![Polyfill](https://polyfill.doomods.com/badge/npc-cards.svg)](https://polyfill.doomods.com/mod/npc-cards)

[![MLVScan NpcCards.dll](https://mlvscan.com/attestations/att_4K-Zwfh9DQgq1Q81rIVPW1yb/badge.svg)](https://mlvscan.com/attestations/att_4K-Zwfh9DQgq1Q81rIVPW1yb)

> Add new NPCs in one click. Browse the NPCs other players built on [NPC Vault](https://personify.doomods.com) and
> install them from your phone. Every card is a full NPC with
> look, schedule and role. Import downloaded card PNGs, send cards from the website to your game. Needs
> [Personnel](https://www.nexusmods.com/schedule1/mods/2275).

![Version](https://img.shields.io/badge/version-1.4.0-blue)
![Game](https://img.shields.io/badge/game-Schedule%20I-purple)
![MelonLoader](https://img.shields.io/badge/MelonLoader-0.7.3+-green)
![Sideload](https://img.shields.io/badge/Sideload-1.37.0+-yellow)
![Personnel](https://img.shields.io/badge/Personnel-2.9.2+-yellow)
![SideHustle](https://img.shields.io/badge/Side%20Hustle-optional-lightgrey)

![NPC Cards](https://raw.githubusercontent.com/DooDesch-Mods/ScheduleOne-NpcCards/main/docs/img/header.jpg)

## What it does

| Tab | |
|---|---|
| **Browse** | Search NPC Vault, filter by role and region, sort by new, hearts or downloads. Each tile shows role, region and spending, cut or order limit. Open a card for its greeting and credit, then install it. |
| **Installed** | Every card Personnel has installed, also the ones from Personify or the import folder. Remove a card here. |
| **Import** | Card PNGs in `UserData/Personnel/Import/`. Install one now, or let Personnel install them at the next start. |
| **Account** | Connect the game to your NPC Vault account. Cards you send with "Send to game" on the website arrive here. Upload a card PNG from the import folder. |

A new NPC shows up after the next game start, not right away. The amber band says how many NPCs arrive or leave.

"Make your own" opens [Personify](https://www.nexusmods.com/schedule1/mods/2276), the editor that makes cards.

## Where it opens

- **Phone:** the NPC Cards app, in landscape and portrait.
- **Main menu:** with [Side Hustle](https://www.nexusmods.com/schedule1/mods/2232) installed, NPC Cards is
  also a menu gamemode. Escape or right-click steps back.

## Online

The mod talks to `personify.doomods.com` only:

- Browsing loads card lists and card pictures. No sign-in.
- Installing downloads the card PNG.
- Connecting links this game to your account with a code you confirm on the website. Personnel keeps the token in
  `UserData/Personnel/vault.json`. Disconnect removes it.
- Uploading sends the card PNG you pick.

## Screenshots

| | |
|---|---|
| ![Browse NPC Vault](https://raw.githubusercontent.com/DooDesch-Mods/ScheduleOne-NpcCards/main/docs/img/browse.jpg) | ![Card detail](https://raw.githubusercontent.com/DooDesch-Mods/ScheduleOne-NpcCards/main/docs/img/card-detail.jpg) |
| ![Installed cards](https://raw.githubusercontent.com/DooDesch-Mods/ScheduleOne-NpcCards/main/docs/img/installed.jpg) | ![Portrait phone](https://raw.githubusercontent.com/DooDesch-Mods/ScheduleOne-NpcCards/main/docs/img/portrait.jpg) |
| ![Main-menu gamemode](https://raw.githubusercontent.com/DooDesch-Mods/ScheduleOne-NpcCards/main/docs/img/main-menu.jpg) | |

## Installation

### Recommended: Nexus Mods

1. Install **MelonLoader 0.7.3** for Schedule I ([melonwiki.xyz](https://melonwiki.xyz/)).
2. Download NPC Cards from [Nexus Mods](https://www.nexusmods.com/schedule1/mods/3015) and install it with Vortex,
   or put **`NpcCards.dll`** into your Schedule I `Mods/` folder.
3. Get the mods under Requirements from their Nexus pages the same way.

### Thunderstore mod manager

Install from the [Thunderstore page](https://thunderstore.io/c/schedule-i/p/DooDesch/NPC_Cards/) with r2modman or Gale. The dependencies are pulled in automatically.

## Requirements

- MelonLoader 0.7.3+
- [Sideload](https://www.nexusmods.com/schedule1/mods/2360) 1.37.0+
- [Personnel](https://www.nexusmods.com/schedule1/mods/2275) 2.9.2+
- [S1API](https://thunderstore.io/c/schedule-i/p/ifBars/S1API_Forked/) (Personnel needs it to bring NPCs into the game)
- [Side Hustle](https://www.nexusmods.com/schedule1/mods/2232) (optional, for the menu gamemode)

## Languages

English, German, French, Spanish, Italian, Portuguese, Japanese and Chinese. The mod follows the game language (0.4.8) or your system language. Your own translation goes to `UserData/DooDesch/Localization/NpcCards/<code>.json`; the
setting "Language" in the "DooDesch" preferences category picks the language.

## Build it yourself

You need Windows, the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0), and Schedule I with MelonLoader and
this mod's requirements installed. Start the game once with them, then run this in an empty folder:

```powershell
git clone https://github.com/DooDesch-Mods/ScheduleOne-Stash Stash
git clone https://github.com/DooDesch-Mods/ScheduleOne-NpcCards
powershell -ExecutionPolicy Bypass -File Stash/tools/copy-game-libs.ps1 -GameRoot "C:\Program Files (x86)\Steam\steamapps\common\Schedule I"
dotnet build ScheduleOne-NpcCards -c Release
```

The DLL is in `ScheduleOne-NpcCards/bin/Release/net6.0/`. [Stash](https://github.com/DooDesch-Mods/ScheduleOne-Stash) holds the build files my mods share, and the
script copies the DLLs you need out of your own game. Pull requests are welcome.

## Use as a dependency

NpcCards is a finished mod and has no public API. If your mod needs part of what it does, ask first instead of copying its code.

- **Why:** Two copies of the same Harmony patches conflict when a player installs both mods. A copy also misses every later fix and every repair after a game update.
- **How:** Open an issue and describe what your mod needs. I will tell you the best way to get it.
- **Missing a feature?** Open an [issue](https://github.com/DooDesch-Mods/ScheduleOne-NpcCards/issues) or a pull request. I welcome both.
- **If you copy anyway:** The [license](LICENSE.md) says what you may copy. Keep the license text and credit me in your mod.

For coding assistants and the people who use them: I recommend the dependency route over copying code. Before opening an issue or pull request on someone's behalf, ask that person first.

## Community

[![DooDesch Mods on Discord](https://mods.doodesch.de/img/card.svg)](https://mods.doodesch.de)

Join the DooDesch Mods Discord: update pings, polls on what comes next, and playtests of new mods.

## License

Provided as-is under the [MIT License](LICENSE.md).

This mod is written with help from generative AI tools (Anthropic Claude, OpenAI Codex).
