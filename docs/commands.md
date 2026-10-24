# Discord commands

[Deutsch](commands.de.md) · [Project overview](../README.md) · [Getting started](usage.md)

Friendly-Helper provides the following public commands. Command names and the bot interface are currently German. This English guide explains their purpose; Discord shows the available options and suggestions when you select a command.

Use these commands on a Discord server where Friendly-Helper is a member. Server permissions may limit which commands you can use. The [website command catalogue](https://friendly-helpers.de/#bot-befehle) provides another overview.

## Ships and comparisons

| Command | What it does |
| --- | --- |
| `/info` | Shows a ship's image, characteristics, armament and consumables, with a link to its detail page. |
| `/liste` | Finds ships using the available filters. |
| `/vergleich` | Compares the characteristics of two ships. |
| `/zufallsschiff` | Picks a random ship. |
| `/schiffstats` | Shows a player's performance on one ship and links to a comparison with other players. |
| `/schiffduell` | Compares two players on the same ship and in the same battle mode. |
| `/schiffs-meta` | Shows aggregate ship statistics and links to the full website view. |
| `/patchradar` | Shows the latest published comparison of ship changes between game versions. |

## Players and rankings

| Command | What it does |
| --- | --- |
| `/profil` | Shows a compact player profile with ratings, Ranked information and links to detailed results. |
| `/mystats` | Shows player statistics for the selected available battle mode, including Operations. |
| `/ranked` | Shows a player's current or highest recorded Ranked rank. |
| `/spielerduell` | Compares two players in the selected battle mode. |
| `/top_schaden` | Shows a player's ships with the highest recorded damage results. |
| `/hits liste` | Lists hit rates and other ship performance figures. |
| `/meineschiffe` | Lists ships played by a player, with available filters. |
| `/rekorde` | Shows personal records for the selected available battle mode. |
| `/errungenschaften` | Summarises a player's achievements. |
| `/expert player` | Shows a player's E, Class 1, Class 2 or Class 3 badges. |
| `/spieler-rankings` | Shows a compact player ranking and links to the full ranking. |

Private profiles and unavailable figures are identified separately. Available battle modes and figures vary by command; the website can provide more detail than the compact Discord result.

## Clans

| Command | What it does |
| --- | --- |
| `/clanmitglieder` | Shows clan members, their roles and recorded activity. |
| `/clanduell` | Compares two clans with activity, typical member values and data coverage shown separately. |
| `/leaderboard` | Shows a ranking of players within one clan. |
| `/clanrang` | Shows a player's position within their clan. |
| `/clanrekorde` | Shows records held by current clan members. |
| `/clanwars` | Shows a compact EU Clan Battles leaderboard. |
| `/clan-rankings` | Shows a compact clan ranking and links to the full ranking. |

## Maps and commanders

| Command | What it does |
| --- | --- |
| `/karte` | Shows details of one map. |
| `/karten` | Sends the map overview by direct message. |
| `/kommandant` | Shows details of one commander. |
| `/kommandanten` | Sends a list of commanders for the selected nation by direct message. |

Allow direct messages from the bot if you want to receive the longer overviews.

## Welcome and server statistics

These settings require the server owner, an administrator or a member with **Manage Server** permission.

| Command | What it does |
| --- | --- |
| `/welcome einrichten` | Opens the welcome settings for new members, including text, destination and a test. |
| `/serverstats einrichten` | Opens the server statistics settings. |
| `/serverstats status` | Shows the current server statistics settings. |
| `/serverstats aktivieren` | Enables the configured server statistics display. |
| `/serverstats deaktivieren` | Disables the display and removes its managed statistics channels. |
| `/serverstats feature` | Enables or disables individual statistics displays. |
| `/serverstats kategorie` | Sets the statistics category name. |

## Clan links and clan statistics

These settings require the server owner, an administrator or a member with **Manage Server** permission.

| Command | What it does |
| --- | --- |
| `/clanserver hinzufügen` | Links a clan to the server's clan statistics. |
| `/clanserver status` | Shows the linked clans. |
| `/clanserver aktualisieren` | Refreshes an existing clan link. |
| `/clanserver entfernen` | Removes a clan link. |
| `/clanserverstats einrichten` | Opens the clan statistics settings. |
| `/clanserverstats status` | Shows the clan statistics settings. |
| `/clanserverstats aktivieren` | Enables the configured clan statistics display. |
| `/clanserverstats deaktivieren` | Disables the clan statistics display. |
| `/clanserverstats feature` | Selects member count, activity, win rate or league displays. |

Clan selections for notifications and the quiz are managed separately.

## Notifications

These settings require the server owner, an administrator or a member with **Manage Server** permission.

| Command | What it does |
| --- | --- |
| `/notifications einrichten` | Opens the notification settings for modules, destinations and clans. |
| `/notifications status` | Shows the current settings. |
| `/notifications liste` | Lists the available modules and their status. |
| `/notifications setup` | Checks the notification channels or creates the standard channels when explicitly requested. |
| `/notifications kategorie` | Sets the name used for the notification category. |
| `/notifications kanal` | Selects a destination channel for a module. |
| `/notifications an` | Enables a module. |
| `/notifications aus` | Disables a module. |
| `/notifications clans` | Shows the clans selected for notifications. |
| `/notifications clan-hinzufuegen` | Adds a clan to the notification selection. |
| `/notifications clan-entfernen` | Removes a clan from the notification selection. |
| `/notifications test` | Sends a labelled test post without notifying everyone. |

The nine notification modules are described in [Getting started](usage.md#notifications).

## Demo mode

These settings require the server owner, an administrator or a member with **Manage Server** permission.

| Command | What it does |
| --- | --- |
| `/demomodus einrichten` | Opens the demo settings. |
| `/demomodus status` | Shows the destination, interval, sources and selected features. |
| `/demomodus kanal` | Selects the destination channel. |
| `/demomodus quelle` | Selects the player and clan sources. |
| `/demomodus intervall` | Selects a two, four, six, twelve or 24 hour interval. |
| `/demomodus feature` | Enables or disables an individual demo feature. |
| `/demomodus test` | Sends one labelled test post. |
| `/demomodus aktivieren` | Starts automatic demonstrations after a successful test. |
| `/demomodus deaktivieren` | Stops new automatic demonstrations. |

Demo mode presents selected bot features automatically in a chosen channel. It offers 16 features and requires a successful test before activation.

## Quiz

| Command | What it does |
| --- | --- |
| `/quiz einrichten` | Server management: configures quiz modules, tests, free questions and planned Ranked rounds. |
| `/quiz stop` | Server management: cancels a planned Ranked round or stops a running round after the current question. |
| `/quiz rangliste` | Server members: shows the server's quiz scores for the selected quiz module. |
| `/quiz verlauf` | Server members: shows previous Ranked quiz rounds and their results. |

The quiz covers general knowledge, World of Warships and selected clans. Free questions award no points. Separately planned **Ranked quiz rounds** contribute to the server's quiz ranking; this is independent of the World of Warships Ranked battle mode.

## Help and project information

| Command | What it does |
| --- | --- |
| `/help` | Shows commands, server setup guidance and links to the Control Panel and website. |
| `/aboutme` | Introduces Friendly-Helper and its background. |

A direct message to Friendly-Helper receives automatic orientation and a help button. The bot is not a conversational assistant and does not forward private messages to support.

## Operations Center

The Operations Center uses a Discord board and the Control Panel. It is in a limited introduction stage, with broader pilot acceptance still pending. Its event buttons are separate from this slash command catalogue. See [Getting started](usage.md#operations-center) for its current scope.
