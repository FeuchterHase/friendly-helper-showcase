# How Friendly Helpers fits together

**English** · [Deutsch](architecture.de.md) · [Home](../README.md)

This overview explains how the website, bot, Control Panel and Logbook work together.

## From information to useful views

| Part | Role in the project | What users see |
| --- | --- | --- |
| Game information | Reference material about ships, commanders, maps and game changes | Profiles, comparisons, research information and reference-based quiz questions |
| Player and clan data | Game statistics and membership information within available source coverage | Profiles, records, rankings and activity summaries |
| Background updates | Refresh data and prepare recurring analyses independently of individual visitors | Reusable results whose data basis and freshness may differ by feature |
| Website | Makes detailed information searchable and comparable | German and English pages, light and dark themes, filters, charts and shareable comparisons |
| Discord bot | Brings compact information and configured community features into a server | German or English commands and responses, web links, quiz rounds, statistics and notifications |
| Control Panel | Provides authorised administrators with supported server settings | A German or English interface for server selection, feature configuration and bot-language settings |
| YouTube notifications | Follows public videos from channels selected by each server | Video announcements in chosen Discord destinations, managed through `/youtube` or the Control Panel |
| Editorial Logbook | Adds articles, guides and context selected by the project | Published articles, released translations, related references and RSS |
| Patch Radar | Presents published comparisons of selected game versions | Ship changes and their history on the website, in the bot and in configured notifications |
| Clan Center | Helps visitors explore known EU clans and compare their preferences with available evidence | Explorer and Match views with filters, clan profiles, comparisons and coverage information |
| FH Mods | Presents alternative ribbon styles including FH Dazzle | Previews, downloads and installation guides |

A player can request a compact Discord profile and follow its link to the detailed website view. A published Patch Radar comparison can be read on the website and announced on a server with the relevant notification configured. A Logbook article can link to the ships and commanders it discusses.

A community can also use [YouTube notifications](features.md#youtube-notifications) without using any WoWS functions. Discord settings and the Control Panel manage the same YouTube configuration. The module is available to every server and starts disabled; administrators decide which sources and destinations to enable. The [German video guide](https://friendly-helpers.de/bot/tutorials#schiffe) in the Bot Center is a separate resource.

## Shared information, distinct responsibilities

The bot, website and background processing share a common information basis. Their views serve different needs and do not necessarily expose identical controls or every metric. Data refreshes are not a promise of second-by-second live statistics.

Ship characteristics describe a ship; observed statistics describe the players and battles covered by an analysis. A new game-data catalogue entry does not by itself establish that a ship has become obtainable in the game.

Technical ship specifications come from WoWS game data. Player and clan stats use the Wargaming Public API. The EU Clan Battles ladder uses league data from the WoWS Clan Portal. Performance trends in EU player profiles compare recorded daily values. Ranking positions come from a separate nightly calculation.

Patch Radar publishes prepared and checked comparisons. Its notifications announce a published comparison; they do not imply that every game update is automatically analysed or published.

The Clan Center uses a periodically prepared search dataset. Its evidence and update time can differ from a subsequently opened clan profile. Match results describe the selected statistical preferences; they are not a recruitment service or a promise about a community's social character.

## Separate language choices

Your website and Control Panel languages are personal choices. During initial bot setup, server managers choose German or English and independently select EU or NA. Afterwards they can change the reply language with `/speak` or in the Control Panel, and the default region with `/region` in Discord.

Public bot responses and automatic messages use the server's bot language. Slash-command names shown by Discord and supported private responses use the user's personal Discord language. Editorial English articles require their own release; an automatic announcement uses a clearly labelled German original when an approved English article is unavailable. Custom community text and proper names retain their original wording. Project-owner-only Control Panel areas remain German.

See [language settings](languages.md) for the choices available in each part of the platform. The Operations Center is available on selected servers during its limited rollout.

Regions apply to the individual search or request. The Discord server default does not change your selection on the website. An EU clan link stays tied to that EU clan. [Features](features.md) · [Commands](commands.md)

## Public services and administrative access

The [website](https://friendly-helpers.de/en/) provides public information. The [Control Panel](https://cp.friendly-helpers.de/) requires Discord sign-in and appropriate server permissions. Adding the bot to another community does not grant access to other servers' administration.

Public data interfaces support the website's own views and status information. This repository does not offer a developer API contract, integration SDK or instructions for reproducing the service. The [status page](https://friendly-helpers.de/en/status) is the public entry point for operational information; its snapshot is not an uptime guarantee or a disclosure of internal monitoring.

## Documentation boundary

All development sources, configurations, operational procedures and implementation details remain private. This repository describes published behaviour and clearly marked availability limits. Unreleased work and other separately operated services are not part of the public Friendly Helpers feature set.

Continue with [features](features.md), [usage](usage.md), [languages](languages.md) or [privacy and publication scope](privacy.md).
