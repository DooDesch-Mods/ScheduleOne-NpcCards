# NPC Cards - Add New NPCs in One Click for Schedule I

> 🛟 **Need help or found a bug?** Get support at [support.doodesch.de/npccards](https://support.doodesch.de/npccards).

📖 **Documentation:** [docs.doodesch.de/mods/npccards/](https://docs.doodesch.de/mods/npccards/)

> ⚠️ **A required mod is missing on Thunderstore?** Thunderstore sometimes takes one of my library mods off its listing, and then r2modman and Gale can't install it. Get it from Nexus Mods or GitHub instead and put the DLL into the `Mods` folder of your profile. Stuck? Ask in the [Discord](https://mods.doodesch.de).
>
> - **Sideload:** [Nexus Mods](https://www.nexusmods.com/schedule1/mods/2360) · [GitHub](https://github.com/DooDesch-Mods/ScheduleOne-Sideload/releases/latest)
> - **Personnel:** [Nexus Mods](https://www.nexusmods.com/schedule1/mods/2275) · [GitHub](https://github.com/DooDesch-Mods/ScheduleOne-Personnel/releases/latest)

> 🕕 **Updates on Thunderstore:** To avoid flooding Thunderstore with small releases, I upload there at most once a day, so it can be a bit behind. If you want the newest version right away, get it from [Nexus Mods](https://www.nexusmods.com/schedule1/mods/3015) or [GitHub](https://github.com/DooDesch-Mods/ScheduleOne-NpcCards/releases/latest).

[![Discord](https://mods.doodesch.de/img/badge.svg)](https://mods.doodesch.de) [![Polyfill](https://polyfill.doomods.com/badge/npc-cards.svg)](https://polyfill.doomods.com/mod/npc-cards)

[![MLVScan NpcCards.dll](https://mlvscan.com/attestations/att_4K-Zwfh9DQgq1Q81rIVPW1yb/badge.svg)](https://mlvscan.com/attestations/att_4K-Zwfh9DQgq1Q81rIVPW1yb)

> Add new NPCs in one click. Browse the NPCs other players built on [NPC Vault](https://personify.doomods.com) and
> install them from your phone. Every card is a full NPC with
> look, schedule and role. Import downloaded card PNGs, send cards from the website to your game. Needs
> [Personnel](https://github.com/DooDesch-Mods/ScheduleOne-Personnel).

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

"Make your own" opens [Personify](https://thunderstore.io/c/schedule-i/p/DooDesch/Personify/), the editor that makes cards.

## Where it opens

- **Phone:** the NPC Cards app, in landscape and portrait.
- **Main menu:** with [Side Hustle](https://github.com/DooDesch-Mods/ScheduleOne-SideHustle) installed, NPC Cards is
  also a menu gamemode. Escape or right-click steps back.

## Online

The mod talks to `personify.doomods.com` only:

- Browsing loads card lists and card pictures. No sign-in.
- Installing downloads the card PNG.
- Connecting links this game to your account with a code you confirm on the website. Personnel keeps the token in
  `UserData/Personnel/vault.json`. Disconnect removes it.
- Uploading sends the card PNG you pick.

## Screenshots

![Browse NPC Vault](https://raw.githubusercontent.com/DooDesch-Mods/ScheduleOne-NpcCards/main/docs/img/browse.jpg)

![Card detail](https://raw.githubusercontent.com/DooDesch-Mods/ScheduleOne-NpcCards/main/docs/img/card-detail.jpg)

## Requirements

- MelonLoader 0.7.3+
- [Sideload](https://github.com/DooDesch-Mods/ScheduleOne-Sideload) 1.37.0+
- [Personnel](https://github.com/DooDesch-Mods/ScheduleOne-Personnel) 2.9.2+
- [Side Hustle](https://github.com/DooDesch-Mods/ScheduleOne-SideHustle) (optional, for the menu gamemode)

## Languages

English, German, French, Spanish, Italian, Portuguese, Japanese and Chinese. The mod follows the game language (0.4.8) or your system language. Your own translation goes to `UserData/DooDesch/Localization/NpcCards/<code>.json`; the
setting "Language" in the "DooDesch" preferences category picks the language.

## Community

[![DooDesch Mods on Discord](https://mods.doodesch.de/img/card.svg)](https://mods.doodesch.de)

Join the DooDesch Mods Discord: update pings, polls on what comes next, and playtests of new mods.

## License

MIT. See the included LICENSE.md.

This mod is written with help from generative AI tools (Anthropic Claude, OpenAI Codex).

If you have fun with it, a like on the [Thunderstore page](https://thunderstore.io/c/schedule-i/p/DooDesch/NPC_Cards/) really helps other people find it (thumbs up next to Download, you need to be logged in) - ty either way, and lemme know if anything breaks or you've got ideas
