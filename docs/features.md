# Features

[English](features.md) · [Deutsch](features.de.md) · [Project overview](../README.md)

**Documentation date: 24 October 2026.**

Friendly Helpers connects a World of Warships Discord bot, a public website and a browser-based Control Panel. The bot gives concise answers in Discord; the website provides detailed profiles, comparisons and reference information. Administrators choose which community features to use on their server.

Use the [hosted website](https://friendly-helpers.de/en/) or invite the bot through the [project overview](../README.md). This repository documents the service; development sources and deployment instructions remain private.

## Players and statistics

Player searches and the EU player index lead to profiles with account information, clan membership, statistics, personal records, achievements, played ships and available history. Profiles include battle distributions by nation and ship class, leading ships and links to individual ship statistics. `/profil` provides a compact Discord overview with PvP results, ratings, Ranked information, a most-played ship and recent form where comparable observations exist.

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
| [Commanders](https://friendly-helpers.de/en/commanders) | Portraits, nation, talents, enhanced skills, ordinary skills and rank progression. |
| [Maps](https://friendly-helpers.de/en/maps) | Map images, descriptions and available battle information, grouped into standard maps, Operations, event maps and other maps. |

Relevant ship and commander pages also link to published Logbook articles. The bot provides compact ship information, filtered lists, a random ship, maps and commanders directly in Discord.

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

Clan searches and the EU clan index provide access to clan profiles, member lists, roles, activity and battle distributions. Discord adds clan leaderboards, a player's position within a clan and records among current members.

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

A new catalogue entry does not automatically mean that a ship is already obtainable in the game. The website offers Patch Radar in German and English. The German-language bot also provides `/patchradar` and configurable Patch Radar notifications.

## Logbook and public information

The [Logbook](https://friendly-helpers.de/en/blog) covers Friendly Helpers, Bot & Discord, World of Warships and Where Winds Meet. It offers article search, categories, images, related reading and links to relevant ships and commanders. Released English translations are available alongside their German originals. New translations require a separate release; future articles are not automatically promised in both languages.

The [German RSS feed](https://friendly-helpers.de/blog/feed.xml) provides subscription updates. Current automatic Logbook announcements use the German originals. Where Winds Meet announcements and article discussion buttons are specific to the main Friendly Helpers community.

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

## Control Panel and external Discord servers

The [Control Panel](https://cp.friendly-helpers.de/) lets authorized server administrators manage supported functions after signing in with Discord. Server owners, administrators and members with **Manage Server** can manage their permitted server areas. Native Discord administration centers remain available as well.

The available areas include Welcome, Server Stats, Clan Stats, notifications, Demo mode and Quiz Center. Clan selections are independent for Clan Stats, notifications and clan quizzes. Settings for one Discord server do not configure another server. Standard bot commands and these supported modules can be used by external communities, subject to their permissions and configuration.

The website has German and English editions. The Discord bot and Control Panel interfaces remain German. See [language availability](languages.md) for the full scope.

## Operations Center: limited introduction

The Operations Center is in a limited introduction stage, not a generally released service. Its current scope is events within an individual Discord server, with an event board, sign-ups, expressions of interest, waiting lists and organizer tools. Optional reminders belong to this controlled scope. Complete user testing in Discord and a wider rollout are still pending.

Cross-server partnerships, external invitations, public web registration and automatic attendance detection are not released features.

## Data availability

Public WoWS statistics and game reference information are updated over time and used across the bot and website. Data age, sample size, privacy settings and incomplete coverage can affect individual views. A private profile, missing observation or unavailable measure is not evidence of zero activity.

The hosted service remains the place to use these features. This public repository contains documentation and presentation assets only.
