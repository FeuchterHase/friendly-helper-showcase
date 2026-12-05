<p align="center">
  <img src="assets/friendly-helper-logo.png" width="240" alt="Friendly Helpers rabbit and anchor logo">
</p>

# Friendly Helpers

**English** · [Deutsch](README.de.md)

Friendly Helpers is our independent community project: a public website, the **Friendly-Helper** Discord bot, player and clan statistics, World of Warships reference information, editorial articles and configurable community tools. YouTube notifications, welcome messages and other server tools also work for communities with no connection to World of Warships. Discord provides quick answers; the website adds detailed profiles, comparisons and explanations.

**YouTube update: 5 December 2026.** The website, Discord bot and Control Panel are available in German and English. The bot's English version is live, and its hands-on Discord review has been completed and confirmed by the project owner. See [language availability](docs/languages.md).

> This repository contains public documentation and presentation assets only. All development sources remain private. There is no application code, executable example, internal configuration or implementation documentation here. This repository does not provide a self-hosting package.

[English website](https://friendly-helpers.de/en/) · [Deutsche Webseite](https://friendly-helpers.de/) · [Invite the bot](https://friendly-helpers.de/en/bot/invite) · [Community Discord](https://discord.gg/AEFeDbAEwt) · [Control Panel](https://cp.friendly-helpers.de/) · [Service status](https://friendly-helpers.de/en/status)

## What the project offers

| Area | Publicly available features |
| --- | --- |
| Discord | German and English replies, ship information, player and clan profiles, rankings, comparisons, maps, commanders and contextual help with links to detailed web views |
| Statistics | Player records, achievements, ship statistics, clan activity and comparisons; PvP, Co-op, Operations, Clan Battles and cumulative Ranked data where supported |
| Game reference | Ship profiles and research information, commanders, maps, ship comparisons and filterable tables |
| [Ship clones](https://friendly-helpers.de/en/ship-clones) | Originals and their cloned versions side by side, with search, class filters, ship links and meta ranks; `/clones` finds the same ship family in Discord |
| Clan Center | Browse known EU clans, filter their profiles and compare clans through the Explorer and Match views |
| FH Mods | Four alternative WoWS ribbon designs, previews, direct downloads and installation guidance |
| Community tools | Server and clan statistics, welcome messages, configurable notifications, demo mode and quiz features |
| [YouTube notifications](https://friendly-helpers.de/en/bot/youtube) | New videos from your chosen YouTube channels in selected Discord channels; available to every server, disabled until configured and enabled |
| Administration | German and English Control Panel with Discord sign-in for authorised administrators; personal interface language and server bot language are separate settings |
| Patch Radar | Published game-version comparisons, ship changes, comparison history and optional Discord notifications |
| Logbook | News, guides and project articles, categories, author pages, RSS and separately released English translations |
| Website languages | German and English navigation, data pages, Bot Center, Logbook and Patch Radar; language-aware links, remembered preferences and light/dark display |

The **Operations Center** is being introduced on a limited basis for organising internal gaming events on selected enabled servers. It is not a general release for every server. See the [availability overview](docs/roadmap.md).

## Reading the statistics

We combine WoWS information with regularly updated player and clan data. Coverage and freshness depend on the source and selected mode. Cumulative Ranked statistics and seasonal Ranked progress answer different questions. Operations does not expose every metric available for PvP. Private, missing or incomplete data must be read as such, rather than as poor performance.

FH ratings are our own analysis, not an official Wargaming rating. Rankings and comparisons show their data basis and relevant limits. The [feature overview](docs/features.md) explains these distinctions.

## Getting started

Browse the website without installing anything. The [Bot Center](https://friendly-helpers.de/en/bot-labor) explains the bot and its setup. Use the [invitation guide](https://friendly-helpers.de/en/bot/invite) to add it to a Discord server you are authorised to manage, open `/help`, and configure the features and destinations you want.

New servers start in German. A server owner or member with **Manage Server** can switch public bot replies to English with `/speak` or the Control Panel. Command names follow each user's own Discord language: `/meineschiffe` appears as `/myships` in English Discord, independently of the server's reply language. The [usage guide](docs/usage.md) covers setup and the [command reference](docs/commands.md) lists both sets of names.

Public features are free to use. Friendly Helpers is an independent community project and is not affiliated with Wargaming or Discord. Their trademarks and game materials remain the property of their respective rights holders. See the [Terms of Use](https://friendly-helpers.de/en/terms).

## Product examples

**YouTube notifications:** use `/youtube` in Discord or the YouTube area in the [Control Panel](https://cp.friendly-helpers.de/). Add channels, choose destinations and enable only the notifications your community wants. No YouTube login, personal API key or additional Discord bot is required. See the [feature guide](docs/features.md#youtube-notifications) and [setup steps](docs/usage.md#youtube-notifications).

These real German Discord screenshots are from **5 December 2026**. The settings show initial setup before deliberate activation: the module is inactive, no destination is selected and posting the latest video is off. The announcement is an example using an already available video.

| YouTube settings in Discord | A published YouTube announcement |
| --- | --- |
| ![German private YouTube settings with the module inactive, no default destination and the latest-video option off](screenshots/youtube-discord-settings.png) | ![Friendly-Helper announcement linking to an existing Friendly Helpers YouTube video with its title and YouTube preview](screenshots/youtube-notification.png) |

**Find my clone · 1 December 2026:** These current German bot replies show both search directions: from an original to its variants and from a clone back to its original.

| Original → variants | Clone → original |
| --- | --- |
| ![German bot reply for Kongō showing the original and five variants](screenshots/ship-clones-kongo.webp) | ![German bot reply for Hornet B showing Hornet, AL Hornet and Hornet B](screenshots/ship-clones-hornet-b.webp) |

The older screenshots below show **German Discord views from August 2026**. They illustrate the workflow; their values and layout are historical examples. They do not show the current English interface.

| Player profile | Clan comparison |
| --- | --- |
| ![German Discord player profile with links to web details](screenshots/player-profile.webp) | ![German Discord clan comparison with activity and coverage information](screenshots/clan-duel.webp) |

Further historical examples: [demo-mode settings](screenshots/demo-mode-status.webp) and [a newly detected clan ship notification](screenshots/notifier-new-ship.png).

## Documentation

Every guide has a complete German counterpart linked at the top.

| Guide | Contents |
| --- | --- |
| [Features](docs/features.md) | Website, bot, statistics, content and community tools |
| [Commands](docs/commands.md) | Public Discord commands and administrative groups |
| [Getting started](docs/usage.md) | Hosted website, bot invitation and server setup |
| [Project overview](docs/architecture.md) | How the public parts of Friendly Helpers work together |
| [Languages](docs/languages.md) | German and English coverage, articles and discovery |
| [Privacy and publication scope](docs/privacy.md) | Data transparency, contact and repository boundaries |
| [Availability and direction](docs/roadmap.md) | Released features, limited introduction and future work |
| [Changelog](docs/changelog.md) | Public milestones and documentation history |

Questions and corrections can be raised in our [community Discord](https://discord.gg/AEFeDbAEwt). For personal-data requests, use the contact in the [Privacy Policy](https://friendly-helpers.de/en/privacy); do not post account details or confidential material in public repository discussions.
