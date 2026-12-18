<h1 align="center">SC Desktop Launcher & SC Telemetry App</h1>

<p align="center">
  🌐 <a href="README.md">Deutsch</a> · <strong>English</strong>
</p>

<p align="center">
  <a href="https://github.com/rjcncpt/scdl-releases/releases/latest"><img src="https://img.shields.io/github/v/release/rjcncpt/scdl-releases?style=for-the-badge&label=Version&labelColor=232323&color=4f8ef7&logo=github&logoColor=white" alt="Latest version"></a>
  <a href="https://github.com/rjcncpt/scdl-releases/releases"><img src="https://img.shields.io/github/downloads/rjcncpt/scdl-releases/scdlauncher_setup.exe?displayAssetName=false&style=for-the-badge&label=Downloads&labelColor=232323&color=78c324&logo=download&logoColor=white" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?style=for-the-badge&labelColor=232323&logo=windows&logoColor=0078D4" alt="Platform: Windows 10 / 11">
  <a href="https://discord.gg/5VZsTk3qjR"><img src="https://img.shields.io/discord/1234564972198236261?style=for-the-badge&labelColor=232323&logo=discord&logoColor=5865F2&label=Discord&color=5865F2" alt="Discord members"></a>
  <a href="https://www.sc-deutsch-launcher.de"><img src="https://img.shields.io/badge/sc--deutsch--launcher.de-232323?style=for-the-badge&logo=googlechrome&logoColor=f97316" alt="Website"></a>
  <a href="https://ko-fi.com/scdeutsch"><img src="https://img.shields.io/badge/Support%20on%20Ko--fi-232323?style=for-the-badge&logo=kofi&logoColor=FF5E5B" alt="Support on Ko-fi"></a>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Electron-44-47848F?style=for-the-badge&labelColor=232323&logo=electron&logoColor=47848F" alt="Electron 44">
  <img src="https://img.shields.io/badge/Node.js-24-339933?style=for-the-badge&labelColor=232323&logo=nodedotjs&logoColor=339933" alt="Node.js 24">
  <img src="https://img.shields.io/badge/JavaScript-ES2022-F7DF1E?style=for-the-badge&labelColor=232323&logo=javascript&logoColor=F7DF1E" alt="JavaScript ES2022">
</p>

<p align="center">
  The unofficial launcher for Star Citizen: installs and maintains community translations automatically, patches blueprints into mission texts, and keeps everything up to date without manual effort.
</p>

<p align="center">
  <a href="https://www.sc-deutsch-launcher.de">Website</a> ·
  <a href="https://github.com/rjcncpt/scdl-releases/releases/latest">Download</a> ·
  <a href="docs/Features.en.md">All features</a>
</p>

<p align="center">
  <img width="1254" height="776" alt="image" src="https://www.sc-deutsch-launcher.de/img/screenshots/themes/eng/uee-dark.png" />
</p>

---

## What is the SCDL?

Star Citizen comes without an official German translation. The community project **StarCitizen-Deutsch** fills that gap: game texts, missions, item descriptions, all translated. The **SCDL** makes sure this translation actually ends up in your installation, stays up to date, and is automatically re-patched with every new blueprint. Besides German, further community translations are available, such as Français, Italiano, Português or 日本語.

It runs alongside the RSI Launcher, finds your installation on its own, and treats **LIVE**, **HOTFIX**, **PTU** and **TECH-PREVIEW** as separate environments. Once set up, you barely notice the launcher in everyday use. It keeps the translation running in the background.

## Donations

Donations are voluntary. Donors get no benefits in return: no early access, no priority support. All features stay free for everyone.

These donations are neither collected nor endorsed by Roberts Space Industries (RSI) or Cloud Imperium Games (CIG). The SC Desktop Launcher is an unofficial community project and is neither endorsed nor supported by RSI or CIG. Star Citizen is a trademark of Cloud Imperium Games.

## Origin of the name

The SCDL has been an active German community project since December 25, 2025, and at first it exclusively installed and maintained the German translation for Star Citizen. Blueprints came later, and from that point on there was a strong wish to open the SCDL up to international users. The app was originally called "SC Deutsch Launcher". By now the program covers many languages and far more than just the translation, so the original name no longer matched its current scope. It was therefore renamed to `SC Desktop Launcher`, so that the abbreviation (SCDL) could stay.

## Who is it for?

For everyone who wants to play Star Citizen with useful information in the game texts, such as blueprints and additional item details, and with a community translation. No technical knowledge is required: the first-run wizard finds your installation, suggests the right channel, and sets up the rest by itself.

## SC Telemetry (beta)

Star Citizen comes with its own telemetry interface. SC Telemetry reads it and shows health, ship, systems and weapons live: as cards in the launcher, as an overlay on top of the game or in the browser of a tablet or phone. Game files and game memory stay untouched, nothing goes to the internet.

In the overlay you place cards per category freely on your screen and adjust their look. Clicks pass through to the game.

<p align="center">
  <a href="https://www.sc-deutsch-launcher.de/img/screenshots/eng/scdl-sc-telemetrie-overlay.webp"><img src="https://www.sc-deutsch-launcher.de/img/screenshots/eng/scdl-sc-telemetrie-overlay.webp" width="900" alt="SC Telemetry: setting up the overlay"></a>
</p>

Install it under Settings → "Modules / Add-ons". The telemetry is also available as a standalone app ("SC Telemetry") with its own setup. Details: [docs/Features.en.md](docs/Features.en.md#sc-telemetry).

## Key features at a glance

Ordered by what you see or use first in the launcher.

| | | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; |
|---|---|---|
| **Dashboard** | Info column and tiles in the main window: channel status, playtime, blueprint progress and more at a glance, freely configurable. | <a href="https://www.sc-deutsch-launcher.de/img/screenshots/eng/scdl-dashboard.webp"><img src="https://www.sc-deutsch-launcher.de/img/screenshots/eng/scdl-dashboard.webp" width="160" alt="Dashboard"></a> |
| **Automatic translation** | Finds the Star Citizen installation, installs a translation from the catalog or from a custom source, and keeps it up to date through a background schedule. | <a href="https://www.sc-deutsch-launcher.de/img/screenshots/eng/scdl-einstellungen-sprachen.webp"><img src="https://www.sc-deutsch-launcher.de/img/screenshots/eng/scdl-einstellungen-sprachen.webp" width="160" alt="Automatic translation"></a> |
| **Multi-channel support** | LIVE, HOTFIX, PTU and TECH-PREVIEW run separately, each with its own language source. A traffic-light status in the window and in the tray icon shows what is up to date, outdated or not set up. | <a href="https://www.sc-deutsch-launcher.de/img/screenshots/eng/scdl-ui.webp"><img src="https://www.sc-deutsch-launcher.de/img/screenshots/eng/scdl-ui.webp" width="160" alt="Multi-channel support"></a> |
| **Blueprint patching** | Automatically builds blueprint and mission details into the mission texts, including a progress list for blueprints already obtained, read from the `Game.log`. | <a href="https://www.sc-deutsch-launcher.de/img/screenshots/eng/scdl-injections-bauplaene.webp"><img src="https://www.sc-deutsch-launcher.de/img/screenshots/eng/scdl-injections-bauplaene.webp" width="160" alt="Blueprint patching"></a> |
| **Quiet background operation** | Checks for and installs updates automatically without disturbing the running game, and backs off cleanly when servers are down. | |
| **Profile backup** | Backs up key bindings and other user data per channel as a ZIP, with its own rotation and restore. | <a href="https://www.sc-deutsch-launcher.de/img/screenshots/eng/scdl-profil-backup.webp"><img src="https://www.sc-deutsch-launcher.de/img/screenshots/eng/scdl-profil-backup.webp" width="160" alt="Profile backup"></a> |
| **Playtime statistics** | Evaluates the `Game.log` and shows playtime, ships, missions and other metrics. | <a href="https://www.sc-deutsch-launcher.de/img/screenshots/eng/scdl-spielstatistiken.webp"><img src="https://www.sc-deutsch-launcher.de/img/screenshots/eng/scdl-spielstatistiken.webp" width="160" alt="Playtime statistics"></a> |
| **Troubleshooting** | Read-only system scan, path repair, and an error report as a ZIP for support. | <a href="https://www.sc-deutsch-launcher.de/img/screenshots/eng/scdl-problemanalyse.webp"><img src="https://www.sc-deutsch-launcher.de/img/screenshots/eng/scdl-problemanalyse.webp" width="160" alt="Troubleshooting"></a> |
| **SC settings** | Graphics, display and upscaling options per channel, without starting the game. | <a href="https://www.sc-deutsch-launcher.de/img/screenshots/eng/scdl-sc-einstellungen.webp"><img src="https://www.sc-deutsch-launcher.de/img/screenshots/eng/scdl-sc-einstellungen.webp" width="160" alt="SC settings"></a> |
| **Startup programs (add-on)** | Starts your own programs or scripts together with the RSI Launcher or with Star Citizen. | <a href="https://www.sc-deutsch-launcher.de/img/screenshots/eng/scdl-startprogramme.webp"><img src="https://www.sc-deutsch-launcher.de/img/screenshots/eng/scdl-startprogramme.webp" width="160" alt="Startup programs"></a> |
| **Cache Cleaner** | Deletes outdated shader and graphics driver caches with one click. | <a href="https://www.sc-deutsch-launcher.de/img/screenshots/eng/scdl-cache-cleaner.webp"><img src="https://www.sc-deutsch-launcher.de/img/screenshots/eng/scdl-cache-cleaner.webp" width="160" alt="Cache Cleaner"></a> |
| **System info** | Shows hardware and graphics values clearly, exportable as a report. | <a href="https://www.sc-deutsch-launcher.de/img/screenshots/eng/scdl-systeminfo.webp"><img src="https://www.sc-deutsch-launcher.de/img/screenshots/eng/scdl-systeminfo.webp" width="160" alt="System info"></a> |
| **Overlay (beta, add-on)** | A small bar above the game with live values from the `Game.log`: location, ship, movement, mission with the number of active missions, server, playtime and recent events. Account balance and more values come with SC Telemetry. Scan mode reads signatures and mission texts with a hotkey. | <a href="https://www.sc-deutsch-launcher.de/img/screenshots/eng/scdl-overlay.webp"><img src="https://www.sc-deutsch-launcher.de/img/screenshots/eng/scdl-overlay.webp" width="160" alt="Overlay (beta)"></a> |
| **SC Telemetry (beta, add-on)** | Live values from Star Citizen's telemetry: character, ship, systems and weapons as live cards, as an overlay on top of the game or in the browser of a tablet or phone. | <a href="https://www.sc-deutsch-launcher.de/img/screenshots/eng/scdl-sc-telemetrie-live-karten.webp"><img src="https://www.sc-deutsch-launcher.de/img/screenshots/eng/scdl-sc-telemetrie-live-karten.webp" width="160" alt="SC Telemetry (beta)"></a> |
| **Axes & curves and Key bindings (alpha, add-ons)** | Deadzone, sensitivity and curves per axis, plus key binding by key press, directly in the `actionmaps.xml`, and a keyboard map that shows what every key does in the game. | <a href="https://www.sc-deutsch-launcher.de/img/screenshots/eng/scdl-achsen-kurven.webp"><img src="https://www.sc-deutsch-launcher.de/img/screenshots/eng/scdl-achsen-kurven.webp" width="160" alt="Axes & curves and Key bindings (alpha)"></a> |
| **Hangar** | Shows vehicles, pledges, paints and components from your own RSI hangar with spending, purchase history and a detail card per entry. Data from the [Star Citizen Hangar Extension](https://chromewebstore.google.com/detail/star-citizen-hangar-exten/jeoidbfcbdplammndhpflojejmpkjcfm) by **AlyxOne**. | <a href="https://www.sc-deutsch-launcher.de/img/screenshots/eng/scdl-hangar.webp"><img src="https://www.sc-deutsch-launcher.de/img/screenshots/eng/scdl-hangar.webp" width="160" alt="Hangar"></a> |
| **PC check (beta)** | Rates hardware and SC settings, sets Vulkan, graphics quality, upscaling and frame rate limit on request, and every change can be undone. | <a href="https://www.sc-deutsch-launcher.de/img/screenshots/eng/scdl-pc-check.webp"><img src="https://www.sc-deutsch-launcher.de/img/screenshots/eng/scdl-pc-check.webp" width="160" alt="PC check (beta)"></a> |
| **Search** | One search (Ctrl + S) for functions, blueprints, ships, parts and goods, with answer cards, server status and an SCU calculator. | <a href="https://www.sc-deutsch-launcher.de/img/screenshots/eng/scdl-suche.webp"><img src="https://www.sc-deutsch-launcher.de/img/screenshots/eng/scdl-suche.webp" width="160" alt="Search"></a> |
| **Add-ons** | Startup programs, Axes & curves, Key bindings, Overlay and SC Telemetry can be chosen during setup or installed later. | <a href="https://www.sc-deutsch-launcher.de/img/screenshots/eng/scdl-add-ons.webp"><img src="https://www.sc-deutsch-launcher.de/img/screenshots/eng/scdl-add-ons.webp" width="160" alt="Add-ons"></a> |
| **Accessibility** | Full keyboard use with visible focus, screen reader labels, reduced motion and the "High contrast" theme. | <a href="https://www.sc-deutsch-launcher.de/img/screenshots/themes/eng/hoher-kontrast.png"><img src="https://www.sc-deutsch-launcher.de/img/screenshots/themes/eng/hoher-kontrast.png" width="160" alt="Accessibility"></a> |
| **Streamer mode** | Blurs personal details such as Windows username, character name and location in the launcher and in the overlay. | |
| **Remote control** | Every action can be triggered with `--do=…`, for example from a Stream Deck or Loupedeck key: update, backup, overlay, scan, search and more. | |
| **Statistics** | Patches, maintenance, outages and translation status at a glance, in the "Statistics" tab of the settings. | |
| **Multilingual interface** | The launcher interface itself is available in German, English, Spanish, French, Italian and Russian. | |

The complete list with screenshots and explanations is in **[docs/Features.en.md](docs/Features.en.md)**. It also explains what belongs to the core, what is a module you can switch off, and what is installed afterwards as an add-on.

## Installation

1. Download the latest setup from the [releases page](https://github.com/rjcncpt/scdl-releases/releases/latest).
2. Run `scdlauncher_setup.exe`.
3. On first launch, the setup wizard guides you through installation path, channel and language selection.

After that, the launcher updates itself; a new manual download is normally not necessary.

## Supported channels

| Channel | Description |
|---|---|
| **LIVE** | The public live server |
| **HOTFIX** | Short-term patches for the live server, uses the same language source as LIVE |
| **PTU** | Public Test Universe, German texts with the rest in English |
| **TECH-PREVIEW** | Technical preview |

Each channel is detected, translated and updated separately. Blueprints exist for LIVE and HOTFIX.

## Third-party resources used

The SCDL does not translate anything itself. It only downloads and installs what these projects maintain.

| Resource | Provider |
|---|---|
| Icons | [Lucide](https://lucide.dev) (ISC license) |
| German translation, Deutsch+, Schwiizerdütsch | [StarCitizen-Deutsch-INI](https://github.com/rjcncpt/StarCitizen-Deutsch-INI), Schwiizerdütsch by **Doesewicht** |
| French & Italian translation | [Dymerz/StarCitizen-Localization](https://github.com/Dymerz/StarCitizen-Localization) |
| Portuguese translation | [yucatan/StarCitizen-PT-BR](https://github.com/yucatan/StarCitizen-PT-BR) |
| Japanese translation | [stdblue/StarCitizenJapaneseResources](https://github.com/stdblue/StarCitizenJapaneseResources) |
| Blueprint data | [scmdb.net](https://scmdb.net/?page=fab) |
| Hangar data (export) | [Star Citizen Hangar Extension](https://chromewebstore.google.com/detail/star-citizen-hangar-exten/jeoidbfcbdplammndhpflojejmpkjcfm) by **AlyxOne** (MIT License) |

## Disclaimer

The SCDL is an unofficial, community-made tool. It is not affiliated with or endorsed by Cloud Imperium Games or Roberts Space Industries. Star Citizen and all related names and trademarks are the property of their respective owners. Use of the launcher is at your own risk.

## License

© 2026 [rjcncpt](https://rjcncpt.de). All rights reserved.

Not an official Cloud Imperium Games product. Star Citizen and all related trademarks are the property of Cloud Imperium Games.
