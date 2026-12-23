# Discord commands

[Deutsch](commands.de.md) · [Project overview](../README.md) · [Getting started](usage.md)

Friendly-Helper supports German and English. The tables show the command names displayed by Discord in each language. Your personal Discord language controls these names; the server's bot language controls public replies. Discord shows the available options and suggestions when you select a command. See [language settings](languages.md#choose-the-bot-language) for the distinction.

Use these commands on a Discord server where Friendly-Helper is a member. Server permissions may limit which commands you can use. The [website command catalogue](https://friendly-helpers.de/en/bot/commands) provides another overview.

## Language and game region

Discord registers 43 global slash commands. Counting each subcommand separately gives 77 executable paths, including 35 member commands and 42 administrative actions. A group such as `/quiz` can contain both.

**EU and NA** · `/mystats`, `/achievements`, `/expert player`, `/top_damage`, `/myships`, `/hits list`, `/shipstats`, `/ship-duel`, `/clan-members`, `/playerduel`, `/leaderboard`, `/clan-rank`, `/ranked`, `/records`, `/clan-records`.

The server default applies unless you select another region for that request. Choose the region before entering a name. For example, `/mystats region:EU` looks up your display name on EU. For `/playerduel` and `/ship-duel`, choose `region1` and `region2` independently. Cross-region duels work when both players’ data is public and available.

**EU only in Discord** · `/clan-duel`, `/clanwars`, `/player-rankings`, `/clan-rankings`, `/ship-meta`, `/profile`. Use the [NA player search](https://friendly-helpers.de/en/na/players) to open public NA profiles. The other member commands are region independent. Additional regional data depends on the source.

See the [German ship tutorial](https://friendly-helpers.de/bot/tutorials#schiffe) for ship search and comparison examples.

## Ships and comparisons

| English Discord | German Discord | What it does |
| --- | --- | --- |
| `/info` | `/info` | Shows a ship's image, characteristics, armament and consumables, with a link to its detail page. |
| `/clones` | `/klone` | Find my clone: finds an original and its clones from either direction, with an image, ship links and the [complete list](https://friendly-helpers.de/en/ship-clones). Example: `/clones ship:Hornet B`. |
| `/ships` | `/liste` | Finds ships using the available filters. |
| `/compare` | `/vergleich` | Compares the characteristics of two ships. |
| `/randomship` | `/zufallsschiff` | Picks a random ship. |
| `/shipstats` | `/schiffstats` | Shows a player's performance on one ship and links to a comparison with other players. |
| `/ship-duel` | `/schiffduell` | Compares two players on the same ship and in the same battle mode. |
| `/ship-meta` | `/schiffs-meta` | Shows aggregate ship statistics and links to the full website view. |
| `/patchradar` | `/patchradar` | Shows the latest published comparison of ship changes between game versions. |

## Players and rankings

| English Discord | German Discord | What it does |
| --- | --- | --- |
| `/profile` | `/profil` | Shows a compact player profile with ratings, Ranked information and links to detailed results. |
| `/mystats` | `/mystats` | Name and mode are optional. If you omit the name, the bot uses your Discord display name. |
| `/ranked` | `/ranked` | Shows a player's current or highest recorded Ranked rank. |
| `/playerduel` | `/spielerduell` | Compare two players in the selected mode. Player duels exclude Clan Battles. |
| `/top_damage` | `/top_schaden` | Lists ships with the highest damage records. Damage figures are unavailable for Operations. |
| `/hits list` | `/hits liste` | Lists hit rates and other ship performance figures. |
| `/myships` | `/meineschiffe` | Player name and nation are required. Tier, class, mode and region are optional. |
| `/records` | `/rekorde` | Shows personal records for the selected available battle mode. |
| `/achievements` | `/errungenschaften` | Summarises a player's achievements. |
| `/expert player` | `/expert player` | Shows a player's E, Class 1, Class 2 or Class 3 badges. |
| `/player-rankings` | `/spieler-rankings` | Shows a compact player ranking and links to the full ranking. |

Private profiles and unavailable figures are identified separately. Available battle modes and figures vary by command; the website can provide more detail than the compact Discord result.

## Clans

| English Discord | German Discord | What it does |
| --- | --- | --- |
| `/clan-members` | `/clanmitglieder` | Shows clan members, their roles and recorded activity. |
| `/clan-duel` | `/clanduell` | Compares two clans with activity, typical member values and data coverage shown separately. |
| `/leaderboard` | `/leaderboard` | Compares members of one clan. Clan is required and sorting is optional. |
| `/clan-rank` | `/clanrang` | Shows a player's position within their clan. |
| `/clan-records` | `/clanrekorde` | Shows records held by current members. Operations are excluded. |
| `/clanwars` | `/clanwars` | Shows a compact EU Clan Battles leaderboard. |
| `/clan-rankings` | `/clan-rankings` | Shows a compact clan ranking and links to the full ranking. |

## Maps and commanders

| English Discord | German Discord | What it does |
| --- | --- | --- |
| `/map` | `/karte` | Shows details of one map. |
| `/maps` | `/karten` | Sends the map overview by direct message. |
| `/commander` | `/kommandant` | Shows details of one commander. |
| `/commanders` | `/kommandanten` | Sends a list of commanders for the selected nation by direct message. |

Allow direct messages from the bot if you want to receive the longer overviews.

## Server language and default region

| English Discord | German Discord | What it does |
| --- | --- | --- |
| `/speak` | `/speak` | Changes the language of public bot replies and future automatic messages on this server. |
| `/region` | `/region` | Check the default server region without an option. Use `region:EU` or `region:NA` to change it in Discord. |

During initial setup, the owner or a member with **Manage Server** chooses the language and region separately. German and EU apply when no choices are saved. You can also change the reply language in the Control Panel. This leaves the region and existing EU clan links unchanged.

## Welcome and server statistics

These settings require the server owner, an administrator or a member with **Manage Server** permission.

| English Discord | German Discord | What it does |
| --- | --- | --- |
| `/welcome configure` | `/welcome einrichten` | Opens the welcome settings for new members, including text, destination and a test. |
| `/serverstats configure` | `/serverstats einrichten` | Opens the server statistics settings. |
| `/serverstats status` | `/serverstats status` | Shows the current server statistics settings. |
| `/serverstats enable` | `/serverstats aktivieren` | Enables the configured server statistics display. |
| `/serverstats disable` | `/serverstats deaktivieren` | Disables the display and removes its managed statistics channels. |
| `/serverstats feature` | `/serverstats feature` | Enables or disables individual statistics displays. |
| `/serverstats category` | `/serverstats kategorie` | Sets the statistics category name. |

## Clan links and clan statistics

These settings require the server owner, an administrator or a member with **Manage Server** permission.

| English Discord | German Discord | What it does |
| --- | --- | --- |
| `/clan-links add` | `/clanserver hinzufügen` | Links a clan to the server's clan statistics. |
| `/clan-links status` | `/clanserver status` | Shows the linked clans. |
| `/clan-links refresh` | `/clanserver aktualisieren` | Refreshes an existing clan link. |
| `/clan-links remove` | `/clanserver entfernen` | Removes a clan link. |
| `/clan-stats configure` | `/clanserverstats einrichten` | Opens the clan statistics settings. |
| `/clan-stats status` | `/clanserverstats status` | Shows the clan statistics settings. |
| `/clan-stats enable` | `/clanserverstats aktivieren` | Enables the configured clan statistics display. |
| `/clan-stats disable` | `/clanserverstats deaktivieren` | Disables the clan statistics display. |
| `/clan-stats feature` | `/clanserverstats feature` | Selects member count, activity, win rate or league displays. |

Clan selections for notifications and the quiz are managed separately.

## Notifications

These settings require the server owner, an administrator or a member with **Manage Server** permission.

| English Discord | German Discord | What it does |
| --- | --- | --- |
| `/notifications configure` | `/notifications einrichten` | Opens the notification settings for modules, destinations and clans. |
| `/notifications status` | `/notifications status` | Shows the current settings. |
| `/notifications list` | `/notifications liste` | Lists the available modules and their status. |
| `/notifications setup` | `/notifications setup` | Checks the notification channels or creates the standard channels when explicitly requested. |
| `/notifications category` | `/notifications kategorie` | Sets the name used for the notification category. |
| `/notifications channel` | `/notifications kanal` | Selects a destination channel for a module. |
| `/notifications enable` | `/notifications an` | Enables a module. |
| `/notifications disable` | `/notifications aus` | Disables a module. |
| `/notifications clans` | `/notifications clans` | Shows the clans selected for notifications. |
| `/notifications add-clan` | `/notifications clan-hinzufuegen` | Adds a clan to the notification selection. |
| `/notifications remove-clan` | `/notifications clan-entfernen` | Removes a clan from the notification selection. |
| `/notifications test` | `/notifications test` | Sends a labelled test post without notifying everyone. |

The [WoWS notification modules](usage.md#notifications) share the Notification Center. YouTube has separate settings.

## YouTube notifications

| English Discord | German Discord | What it does |
| --- | --- | --- |
| `/youtube` | `/youtube` | Opens private YouTube settings: add, replace or remove YouTube channels, search and page through the list, select Discord destinations, enable or disable monitoring, choose the optional latest-video post and send a labelled test. |

`/youtube` has **no parameters or subcommands** and is used within your Discord server. The server owner or a member with **Administrator** or **Manage Server** can manage the settings. The bot needs **View Channel** and **Send Messages** in a destination; **Embed Links** enables previews. The [Control Panel](https://cp.friendly-helpers.de/) manages the same configuration. See [YouTube setup](usage.md#youtube-notifications).

## Demo mode

These settings require the server owner, an administrator or a member with **Manage Server** permission.

| English Discord | German Discord | What it does |
| --- | --- | --- |
| `/demo configure` | `/demomodus einrichten` | Opens the demo settings. |
| `/demo status` | `/demomodus status` | Shows the destination, interval, sources and selected features. |
| `/demo channel` | `/demomodus kanal` | Selects the destination channel. |
| `/demo source` | `/demomodus quelle` | Selects the player and clan sources. |
| `/demo interval` | `/demomodus intervall` | Selects a two, four, six, twelve or 24 hour interval. |
| `/demo feature` | `/demomodus feature` | Enables or disables an individual demo feature. |
| `/demo test` | `/demomodus test` | Sends one labelled test post. |
| `/demo enable` | `/demomodus aktivieren` | Starts automatic demonstrations after a successful test. |
| `/demo disable` | `/demomodus deaktivieren` | Stops new automatic demonstrations. |

Demo mode presents selected bot features automatically in a chosen channel. It offers 16 features and requires a successful test before activation.

## Quiz

| English Discord | German Discord | What it does |
| --- | --- | --- |
| `/quiz configure` | `/quiz einrichten` | Server management: configures quiz modules, tests, free questions and planned Ranked rounds. |
| `/quiz stop` | `/quiz stop` | Server management: cancels a planned Ranked round or stops a running round after the current question. |
| `/quiz leaderboard` | `/quiz rangliste` | Server members: shows the server's quiz scores for the selected quiz module. |
| `/quiz history` | `/quiz verlauf` | Server members: shows previous Ranked quiz rounds and their results. |

The quiz covers general knowledge, World of Warships and selected clans. Free questions award no points. Separately planned **Ranked quiz rounds** contribute to the server's quiz ranking; this is independent of the World of Warships Ranked battle mode.

## Help and project information

| English Discord | German Discord | What it does |
| --- | --- | --- |
| `/help` | `/help` | Shows commands, server setup guidance and links to the Control Panel and website. |
| `/aboutme` | `/aboutme` | Introduces Friendly-Helper and its background. |

A direct message to Friendly-Helper receives automatic orientation and a help button. The bot is not a conversational assistant and does not forward private messages to support.

## Operations Center

On enabled servers, use the Discord board and Control Panel to organise events. Use the buttons on the board to sign up or withdraw. See [Getting started](usage.md#operations-center).
