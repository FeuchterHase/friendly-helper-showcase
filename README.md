<p align="center">
  <img src="assets/friendly-helper-logo.png" width="240" alt="Friendly Helpers rabbit and anchor logo">
</p>

# Friendly Helpers

**English** · [Deutsch](README.de.md)

Friendly-Helpers brings free **World of Warships** statistics and tools to the web and Discord. Compare ships, check your battle results or plan the next season with your clan. Our **Friendly-Helper** Discord bot puts the stats right in the conversation.

The website, bot and Control Panel support English and German. Choose your game region independently of the language. [EU player search](https://friendly-helpers.de/en/players) · [NA player search](https://friendly-helpers.de/en/na/players) · [Project news in the Logbook](https://friendly-helpers.de/en/blog/category/friendly-helpers)

> This repository contains public documentation and presentation assets only. All development sources remain private. There is no application code, executable example, internal configuration or implementation documentation here. This repository does not provide a self-hosting package.

[English website](https://friendly-helpers.de/en/) · [Deutsche Webseite](https://friendly-helpers.de/) · [Invite the bot](https://friendly-helpers.de/en/bot/invite) · [Community Discord](https://discord.gg/AEFeDbAEwt) · [Control Panel](https://cp.friendly-helpers.de/) · [Service status](https://friendly-helpers.de/en/status) · [YouTube](https://www.youtube.com/@Friendly-Helpers)

## What the project offers

| Area | Publicly available features |
| --- | --- |
| Discord | German and English replies, ship information, player and clan profiles, rankings, comparisons, maps, commanders and contextual help with links to detailed web views |
| Statistics | Player records, achievements, ship statistics, clan activity and comparisons; PvP, Co-op, Operations, Clan Battles and cumulative Ranked data where supported |
| Game reference | Ship profiles and research information, commanders, maps, ship comparisons and filterable tables |
| [Ship clones](https://friendly-helpers.de/en/ship-clones) | Originals and their cloned versions side by side, with search, class filters, ship links and meta ranks; `/clones` finds the same ship family in Discord |
| Clan Center | Browse known EU clans, filter their profiles and compare clans through the Explorer and Match views |
| [FH Mods](https://friendly-helpers.de/en/mods) | Ribbon previews, downloads and installation guides, including [FH Dazzle](https://friendly-helpers.de/en/mods/fh-dazzle) |
| Community tools | Server and clan statistics, welcome messages, configurable notifications, demo mode and quiz features |
| [YouTube notifications](https://friendly-helpers.de/en/bot/youtube) | New videos from your chosen YouTube channels in selected Discord channels; available to every server, disabled until configured and enabled |
| Administration | German and English Control Panel with Discord sign-in for authorised administrators; personal interface language and server bot language are separate settings |
| Patch Radar | Published game-version comparisons, ship changes, comparison history and optional Discord notifications |
| Logbook | News, guides and project articles, categories, author pages, RSS and separately released English translations |
| Website languages | German and English navigation, data pages, Bot Center, Logbook and Patch Radar; language-aware links, remembered preferences and light/dark display |

The **Operations Center** is being introduced on a limited basis for organising internal gaming events on selected enabled servers. It is not a general release for every server. See the [availability overview](docs/roadmap.md).

## Reading the statistics

On EU and NA you can find public player and clan profiles, explore member lists and compare players or their results on a ship. Available figures depend on battle mode, visibility and data source. Seasonal rank and cumulative Ranked stats answer different questions.

**Performance trends** in EU profiles show what has changed since tracking began, once enough data is available. The rankings use separate nightly snapshots. [FH and PR](https://friendly-helpers.de/en/fh-rating) are our own ratings based on public Wargaming data. NA profiles do not include these ratings or performance trends, and regional rankings cover EU. See [Features](docs/features.md).

## Getting started

Use the website directly or visit the [Bot Center](https://friendly-helpers.de/en/bot-labor) for examples and the [invitation guide](https://friendly-helpers.de/en/bot/invite). The [German ship tutorial](https://friendly-helpers.de/bot/tutorials#schiffe) covers ship search, clones and comparisons. You decide whether to load the YouTube player.

On a new server, the owner or a member with **Manage Server** can open **Einrichten / Set up** in the system channel. Choose English or German, then EU or NA. Automatic channel setup is optional. If the button is missing, use `/speak` for language, `/region` for region and `/help` for setup. [Getting started](docs/usage.md) · [Commands in both languages](docs/commands.md)

Public features are free to use. Friendly Helpers is an independent community project and is not affiliated with Wargaming or Discord. Their trademarks and game materials remain the property of their respective rights holders. See the [Terms of Use](https://friendly-helpers.de/en/terms).

## Product examples

**YouTube notifications:** use `/youtube` in Discord or the YouTube area in the [Control Panel](https://cp.friendly-helpers.de/). Add channels, choose destinations and enable only the notifications your community wants. No YouTube login, personal API key or additional Discord bot is required. See the [feature guide](docs/features.md#youtube-notifications) and [setup steps](docs/usage.md#youtube-notifications).

These real German Discord screenshots are from **5 December 2026**. The settings show initial setup before deliberate activation: the module is inactive, no destination is selected and posting the latest video is off. The announcement is an example using an already available video.

| YouTube settings in Discord | A published YouTube announcement |
| --- | --- |
| ![German private YouTube settings with the module inactive, no default destination and the latest-video option off](screenshots/youtube-discord-settings.png) | ![Friendly-Helper announcement linking to an existing Friendly Helpers YouTube video with its title and YouTube preview](screenshots/youtube-notification.png) |

**Find my clone · 1 December 2026** · These German examples show both directions, from the original to its variants and from a clone back to its original.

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
| [Project history](docs/changelog.md) | Earlier showcase milestones · [Updates in the Logbook](https://friendly-helpers.de/en/blog/category/friendly-helpers) |

Questions and corrections can be raised in our [community Discord](https://discord.gg/AEFeDbAEwt). For personal-data requests, use the contact in the [Privacy Policy](https://friendly-helpers.de/en/privacy); do not post account details or confidential material in public repository discussions.
