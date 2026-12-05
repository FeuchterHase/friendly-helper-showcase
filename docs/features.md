# Features

[English](features.md) · [Deutsch](features.de.md) · [Project overview](../README.md)

**YouTube documentation added: 5 December 2026.** Other feature descriptions retain their stated availability limits.

Friendly Helpers connects a Discord bot, a public website and a browser-based Control Panel. Alongside World of Warships information, it offers general community tools such as YouTube notifications and welcome messages. The bot gives concise answers in Discord; the website provides detailed profiles, comparisons and reference information. Administrators choose which community features to use on their server.

Use the [hosted website](https://friendly-helpers.de/en/) or follow the [bot invitation guide](https://friendly-helpers.de/en/bot/invite). This repository documents the service; development sources and deployment instructions remain private.

The website, regular Control Panel interface and bot support German and English. The website also offers light and dark themes and remembers a language or theme you explicitly choose in your browser. Dark and German remain the defaults. Bot language, personal Discord language and Control Panel language have separate settings; see [language availability](languages.md).

## Players and statistics

Player searches and the EU player index lead to profiles with account information, clan membership, statistics, personal records, achievements, played ships and available history. Profiles include battle distributions by nation and ship class, leading ships and links to individual ship statistics. `/profile` (`/profil` with Discord set to German) provides a compact Discord overview with PvP results, ratings, Ranked information, a most-played ship and recent form where comparable observations exist.

Ship statistics, ship duels and the corresponding player and clan ship views distinguish eleven modes:

- PvP: overall, solo, two-player divisions and three-player divisions.
- Co-op: overall, solo, two-player divisions and three-player divisions.
- Operations, Clan Battles and cumulative Ranked.

Cumulative Ranked statistics cover multiple seasons. Separate Ranked pages retain their season selection and season-specific ship results.

Operations comparisons use available measures such as win rate, average XP and survival. The site identifies the comparison sample and its coverage. Unavailable damage figures, ratings or records are not invented. Operations and Ranked do not receive FH or PR ratings. The overall FH rating in a player profile is based on PvP random battles; it is our own orientation aid, not an official Wargaming rating.

## Ships, commanders and maps

| Area | What you can explore |
| --- | --- |
| [Ships](https://friendly-helpers.de/en/ships) | Search and filters by name, nation, class and tier; ship images, descriptions, armament, survivability, mobility, concealment, consumables, upgrades and available modules. |
| Ship details | Research relationships, aircraft and special weapon characteristics where available, plus known players and links to their ship statistics. |
| [Ship clones](https://friendly-helpers.de/en/ship-clones) | Alphabetical overview of originals and their cloned versions, with search, class and tier filters, sorting, ship images, nation flags, ship links and linked meta ranks. |
| [Commanders](https://friendly-helpers.de/en/commanders) | Portraits, nation, talents, enhanced skills, ordinary skills and rank progression. |
| [Maps (German)](https://friendly-helpers.de/karten) | Map images, descriptions and available battle information, grouped into standard maps, Operations, event maps and other maps. The English map page is temporarily unavailable as of 14 November; use the German view. |

Relevant ship and commander pages also link to published Logbook articles. The bot provides compact ship information, filtered lists, a random ship, maps and commanders directly in Discord.

**Find my clone:** `/clones ship:Hornet B` finds the original Hornet, AL Hornet and Hornet B. Start with either an original or a clone; the reply includes an image, links to the ship pages and a button for the complete list. In German Discord, the command is `/klone schiff:Hornet B`. Notes in the list explain relevant differences between variants.

## Comparisons

| Tool | Purpose |
| --- | --- |
| [Ship comparison](https://friendly-helpers.de/en/compare) | Compare the characteristics of two ships. |
| [Player duel](https://friendly-helpers.de/en/player-duel) | Compare two players in the same battle mode. |
| [Ship duel](https://friendly-helpers.de/en/ship-duel) | Compare two players on the same ship and in the same mode. |
| [Ship statistics](https://friendly-helpers.de/en/ship-stats) | Review one player's results on one ship and compare them with the available same-mode sample. |
| [Clan duel](https://friendly-helpers.de/en/clan-duel) | Compare activity, typical member performance, Clan Battle information and data coverage. |

Clan comparisons present each measure separately, without turning raw totals into an overall winner. Missing or private data are distinguished from genuine zero results. Relevant Discord commands link to the detailed web results; supported pages offer sharing links.

## Clans and rankings

Clan searches provide access to clan profiles, member lists, roles, activity and battle distributions. The [Clan Center](https://friendly-helpers.de/en/clan-center/) replaces the former alphabetical EU clan index with two ways to explore the known EU clans:

- **Clan Explorer:** search, filter and sort clans in card or table views; inspect battle-mode distributions, data coverage and links to profiles and comparisons.
- **Clan Match:** choose preferences such as battle mode, playing strength, clan size, activity and competitive experience to find clans supported by the available evidence.

A match requires evidence for every selected preference. Missing data do not count as a poor result, and a match score does not establish a clan's social character or guarantee that it is recruiting. Discord adds clan leaderboards, a player's position within a clan and records among current members.

The website includes:

- [Player rankings](https://friendly-helpers.de/en/player-rankings) with battle-mode selection and available performance measures.
- [Clan rankings](https://friendly-helpers.de/en/clan-rankings) for known EU clans.
- [Clan Wars](https://friendly-helpers.de/en/clan-wars) with league, division, points, battles and win rate.
- [Ranked ships](https://friendly-helpers.de/en/ranked-ships) and season-specific Ranked ship views for individual players.
- [Ship meta](https://friendly-helpers.de/en/ship-meta) from known EU PvP results, with filters and sample information.
- [Ship badges](https://friendly-helpers.de/en/ship-badges) showing Expert, Class 1, Class 2 and Class 3 achievements across known player profiles.

Rankings describe the available data population. They are not a promise that every EU account has been captured or that every value updates immediately.

## Patch Radar

[Patch Radar](https://friendly-helpers.de/en/patch-radar) compares published ship-data versions. It shows changed ships, additions to the data catalogue and removed catalogue entries, with filters by category, tier, nation, class and ship name. Changes retain their before-and-after values where available and are classified as buffs, nerfs, mixed changes or other changes when the data supports that interpretation.

A new catalogue entry does not automatically mean that a ship is already obtainable in the game. The website offers Patch Radar in German and English. The bot also provides `/patchradar` and configurable Patch Radar notifications in the server's bot language.

## Friendly Helpers Mods

[FH Mods](https://friendly-helpers.de/en/mods) offers four alternative World of Warships ribbon designs: **FH Clear**, **FH Modern Military**, **FH Premium Gaming** and **FH Naval Heritage**. Each has German and English descriptions, image previews, a ZIP download and installation guidance. Install one FH ribbon style at a time.

The current website downloads identify World of Warships 15.10 as their resource basis. Check the version information and installation guidance on the selected mod page after game updates; compatibility with later game versions is not guaranteed.

## Logbook and public information

The [Logbook](https://friendly-helpers.de/en/blog) covers Friendly Helpers, Bot & Discord, World of Warships and Where Winds Meet. It offers article search, categories, images, related reading and links to relevant ships and commanders. Released English translations are available alongside their German originals. New translations require a separate release; future articles are not automatically promised in both languages.

The [German RSS feed](https://friendly-helpers.de/blog/feed.xml) provides subscription updates. Automatic Logbook announcements follow the server's bot language: English servers receive the approved English article version when available, otherwise the German original with a clear language notice. A translation released later does not trigger a second announcement of the same article. Where Winds Meet announcements and article discussion buttons are specific to the main Friendly Helpers community.

The [wiki](https://friendly-helpers.de/en/wiki), [FH rating explanation](https://friendly-helpers.de/en/fh-rating), bot guides, [privacy information](https://friendly-helpers.de/en/privacy) and [terms](https://friendly-helpers.de/en/terms) provide further orientation. The [public status page](https://friendly-helpers.de/en/status) shows the latest available service and data-update status with its check time.

## Community features

- **Welcome messages:** configurable text greetings for new server members.
- **Quiz Center:** general knowledge, World of Warships and clan questions, with free questions without points or scheduled scored quiz rounds. Quiz rankings and completed-round history are available. “Ranked” in the Quiz Center means a scored quiz, not the WoWS Ranked battle mode.
- **Demo mode:** automatic demonstrations of selected bot commands in a chosen channel. Administrators choose participating commands, sources and intervals; a successful test is required before activation.
- **Help:** `/help` explains commands and available administration tools. A direct-message response offers orientation to the bot's intended use rather than a conversational support service.

The [command reference](commands.md) lists the available Discord commands and distinguishes public commands from administration.

## Server Stats and Clan Stats

The bot can maintain locked voice channels as persistent statistics displays. Server Stats cover measures such as membership, online members, currently played games and reference-data counts. Clan Stats show a configured clan's membership, activity, win rate and league.

Administrators choose the displays and activate each system for their server. These systems begin disabled on new servers.

## Notification Center

Nine modules can post to configured channels:

| Module | Purpose |
| --- | --- |
| Ship of the day/evening | A scheduled ship suggestion. |
| Logbook | Eligible newly published articles. |
| Patch Radar | A newly published ship-data comparison. |
| New clan members | Detected arrivals in a linked clan. |
| Clan departures | Detected departures from a linked clan. |
| Player of the week | A weekly distinction based on comparable observed activity and performance. |
| Weekly progress | A weekly distinction based on observed progress. |
| Newly observed ship | A ship first observed in use within a linked clan. |
| Clan records | New records among the relevant clan members. |

Weekly distinctions require enough comparable history; enabling a module does not create a past week's results. Tests of the two weekly modules use clearly labelled fictional examples. Re-enabling Logbook notifications does not send a backlog of old articles.

Module settings, destination channels and linked clans are separate for each Discord server. Patch Radar is the exception to the usual disabled starting state: it is preset on for a new server but remains silent until a destination channel is configured. Inviting the bot does not automatically create channels. Administrators use the explicit setup tools where needed.

## YouTube notifications

Friendly-Helper can announce new public videos from your chosen YouTube channels in your Discord server. The feature is available to **all existing and future servers** using the bot, including communities unrelated to World of Warships. You do not need a YouTube account, your own YouTube API key or an additional Discord bot.

Open `/youtube` without parameters for the private Discord settings, or choose YouTube for your server in the [Control Panel](https://cp.friendly-helpers.de/). Both manage the same settings. Server owners, administrators and members with **Manage Server** can add a YouTube handle, channel ID or supported YouTube channel link, choose a shared Discord destination and optionally select a different destination for each YouTube channel.

There is **no fixed limit on the number of YouTube channels**. Search and pages keep longer lists manageable. Each channel has its own enabled setting and optional latest-video setting; the module also has an overall enabled setting. Turn off a channel to pause that source, or turn off the module to pause all YouTube announcements for the server.

The module starts **disabled on every server**. Friendly Helpers is added once as a suggested YouTube channel; you can remove it, and it will not be automatically added again. This suggestion does not publish anything. Choose a destination and explicitly enable the module and the channels you want to follow.

**Post latest video** is off by default. When selected before a channel actually changes from inactive to active, it can publish that channel's latest eligible video once. Saving an already active configuration or changing a destination does not request another latest-video post. Leaving the option off starts with future videos and does not publish a backlog. Public Shorts are included; scheduled streams and premieres wait until they actually start and are publicly available.

The bot needs **View Channel** and **Send Messages** in each destination. **Embed Links** allows YouTube previews. Channel-specific permission overrides still apply even when the invitation granted those permissions. Announcements follow the server's German or English bot language; the settings follow your Discord or Control Panel language.

See the [Bot Center chapter](https://friendly-helpers.de/en/bot/youtube) and [setup guide](usage.md#youtube-notifications).

## Control Panel and external Discord servers

The [Control Panel](https://cp.friendly-helpers.de/) lets authorised server administrators manage supported functions after signing in with Discord. Server owners, administrators and members with **Manage Server** can manage their permitted server areas. Native Discord administration centres remain available as well.

The available areas include Welcome, Server Stats, Clan Stats, notifications, YouTube, Demo mode and Quiz Center. Clan selections are independent for Clan Stats, notifications and clan quizzes. Settings for one Discord server do not configure another server. Standard bot commands and these supported modules can be used by external communities, subject to their permissions and configuration.

New servers start with German bot responses. Server owners and members with **Manage Server** can switch the server's bot language using `/speak` or the Control Panel, including on German-speaking servers. The Control Panel's personal language setting is independent of this server setting. Project-owner-only areas intentionally remain German.

Slash-command names follow each user's personal Discord language. For example, Discord shows `/myships` in English and `/meineschiffe` in German, while the server's bot language determines the public response language. See [language availability](languages.md) for private responses, retained original content and the remaining acceptance checks.

## Operations Center: limited introduction

The Operations Center is in a limited introduction stage, not a generally released service. Its current scope is events within an individual Discord server, with an event board, sign-ups, expressions of interest, waiting lists and organiser tools. Optional reminders belong to this controlled scope. Complete user testing in Discord and a wider rollout are still pending.

Cross-server partnerships, external invitations, public web registration and automatic attendance detection are not released features.

## Data availability

Public WoWS statistics and game reference information are updated over time and used across the bot and website. Data age, sample size, privacy settings and incomplete coverage can affect individual views. A private profile, missing observation or unavailable measure is not evidence of zero activity.

An inactive or returning player's profile may show a status notice while detailed statistics are unavailable or being rebuilt. Opening the profile does not guarantee an immediate rebuild. The profile distinguishes this state from a private profile or a genuine zero result.

The hosted service remains the place to use these features. This public repository contains documentation and presentation assets only.
