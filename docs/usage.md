# Getting started

[Deutsch](usage.de.md) · [Project overview](../README.md) · [Command catalogue](commands.md)

Friendly Helpers is a hosted project. Use the website directly, add Friendly-Helper to your Discord server and manage its features in the Control Panel. This repository provides public documentation; it does not distribute the software for installation or self-hosting.

The website, Discord bot and Control Panel support German and English. Choose your website, Control Panel and Discord languages independently of the server’s bot language. [How language settings work](languages.md).

## Explore the website

Start with the [wiki](https://friendly-helpers.de/en/wiki). Find a player on [EU](https://friendly-helpers.de/en/players) or [NA](https://friendly-helpers.de/en/na/players), or a clan on [EU](https://friendly-helpers.de/en/clan) or [NA](https://friendly-helpers.de/en/na/clan). Search in the region you play on. EU profiles show performance trends by mode once there is enough data. Read [how FH and PR work](https://friendly-helpers.de/en/fh-rating).

## Add the bot

1. Open the official [bot invitation guide](https://friendly-helpers.de/en/bot/invite), then choose **Add bot to Discord**.
2. Select a server you are allowed to manage and complete Discord's authorisation.
3. On a new server, the owner or a member with **Manage Server** has ten minutes to choose **Einrichten / Set up** in the system channel. The bot needs View Channel, Send Messages and Embed Links there.
4. Only you see the next steps. Choose German or English, then EU or NA. Confirm both choices. Cancelling before you save leaves the choices unset.
5. Check the preview. You can skip automatic setup for the Logbook, Patch Radar, Ship of the Evening and server stats, then configure each feature later.

**No button?** If the system channel is unavailable, the bot will not send an automatic direct message. Reinviting the bot does not reset a known server. Use `/speak` or the Control Panel’s server settings for public replies. Use `/region` in Discord to check or change the default game region. Without saved choices, the defaults are German and EU. Open `/help` and choose **Set up server** for the setup preview. [Detailed setup](https://friendly-helpers.de/en/bot/setup)

**First example** · Try `/clones ship:Hornet B`. The [German ship tutorial](https://friendly-helpers.de/bot/tutorials#schiffe) walks you through these commands. You can read the chapters without loading the external player. Selecting “Video laden” connects to YouTube.

The command names you see follow your personal Discord language. For example, `/meineschiffe` appears as `/myships` with Discord set to English, regardless of the language of the bot's public replies. Change this under **User Settings → Language** in Discord.

The bot does not require the **Administrator** permission. Its access to the selected channels must allow the features you want to use. Private channels may need their own permission adjustments. Creating statistics channels or notification channels needs the corresponding channel management permission.

Adding the bot does not automatically create statistics channels or start welcome messages, YouTube announcements, quizzes or demonstrations. YouTube starts disabled on every server. On newly added servers, Patch Radar is preset to enabled, but remains silent until a destination channel is configured. Review its setting when choosing notification destinations.

## Configure your server

1. Open the [Control Panel](https://cp.friendly-helpers.de/).
2. Sign in with Discord and choose your server. Friendly-Helper must be a member, and you need to own the server or have **Administrator** or **Manage Server** permission.
3. Choose your preferred interface language using the Control Panel's language switch. This affects your own interface; the bot language is a separate setting on the server dashboard.
4. Open the feature you want to use, select its destination and options, then save your changes.
5. Where a test is offered, review the labelled result in Discord before enabling regular use. Quiz and demo mode require a successful test before activation.

With Discord set to English, you can also open the native setup screens through `/welcome configure`, `/serverstats configure`, `/clan-stats configure`, `/notifications configure`, `/youtube`, `/demo configure` and `/quiz configure`. The [command catalogue](commands.md) lists their German equivalents. These private screens follow your Discord language.

Settings belong to the selected Discord server. Clan choices for clan statistics, notifications and the clan quiz are separate: selecting a clan in one area does not configure the others.

## Welcome and statistics

**Welcome** sends a configurable text greeting to new members in the selected channel. Choose whether the new member should be mentioned, review the preview and send a test before enabling it.

**Server statistics** display selected counts and activity indicators in managed channel names. **Clan statistics** can show member counts, activity, win rate and league information for linked clans. Select the displays you want and allow time for updates to appear. Disabling a statistics display removes its managed channels.

## Notifications

Choose a destination and status for each module. The Control Panel can select existing destinations; to create the standard notification channels, use `/notifications setup` in Discord and explicitly choose the creation option.

| Module | What members receive |
| --- | --- |
| Ship of the day | A selected ship with key information and links. |
| Logbook | Newly announced articles from the Friendly Helpers Logbook. |
| Patch Radar | A notification when a new ship change comparison is published. |
| Clan arrivals | A notification about a detected clan join. |
| Clan departures | A notification about a detected clan departure. |
| Player of the week | A weekly award based on measured activity and performance. |
| Weekly progress | A weekly award for measured progress. |
| New ship use in the clan | A notification about the first observed use of a ship within the clan. |
| Clan records | A notification about a detected clan record change. |

Clan-related modules need their own selected clans and sufficient available data. Weekly awards require comparable observations over time; activation alone does not produce a complete previous week. Read the [notification guide and weekly scoring rules](https://friendly-helpers.de/en/notifications).

Logbook announcements select the latest eligible article rather than sending a backlog of older posts. They follow the server's bot language: an English server receives an approved English version when available, otherwise a clearly marked German original. A later translation does not trigger a second announcement. Where Winds Meet announcements and the Logbook discussion buttons are specific to the Friendly Helpers community server.

## YouTube notifications

YouTube is available on every server with Friendly-Helper, including communities without a World of Warships connection. You need no personal API key, YouTube login or extra bot.

1. As the server owner or a member with **Administrator** or **Manage Server**, open `/youtube` without parameters in Discord, or select your server and YouTube in the [Control Panel](https://cp.friendly-helpers.de/).
2. Review the Friendly Helpers YouTube channel suggested once during initial setup. Keep it or remove it; removing it is permanent unless you add it yourself again.
3. Add the channels you want using a YouTube handle such as `@Friendly-Helpers`, a channel ID or a supported YouTube channel link. You can configure any number of channels; use search and pages as the list grows.
4. Choose an existing Discord text channel as the default destination. Optionally select a separate destination for an individual YouTube channel. The bot needs **View Channel** and **Send Messages** there; **Embed Links** allows previews. Check the destination's own permission overrides too.
5. Decide whether to turn on **Post latest video** for each source **before activating it**. It is off by default. When on, an actual change from inactive to active can publish the latest eligible video once. Leaving it off starts with future videos, without sending older uploads.
6. Enable the desired YouTube channels and the overall module. In the Control Panel, save your changes. After an action completes, refresh the Discord settings or review its status in the Control Panel. Both surfaces use the same configuration.
7. If wanted, explicitly send a labelled test to the destination and check the result. Disable one source to pause it or disable the module to pause all YouTube announcements on that server.

The module starts disabled on existing and new servers; the suggested channel does not publish anything by itself. Saving an already active configuration or changing a destination does not send the latest video again. Announcements use the server's German or English bot language. Public Shorts are included; scheduled live streams and premieres wait for their actual public start. See the [Bot Center](https://friendly-helpers.de/en/bot/youtube) for the full feature explanation.

## Quiz and demonstrations

**Quiz:** choose general knowledge, World of Warships or the clan quiz. Questions and answer displays support the server's German or English bot language; the general knowledge pool includes 200 questions. Set a channel, choose the relevant options, test and activate free questions if wanted. Free questions do not award points. Plan a Ranked quiz round separately for a scored session, and use `/quiz leaderboard` or `/quiz history` with Discord set to English to view scores and previous rounds. Ranked quiz scores are separate from World of Warships Ranked statistics.

**Demo mode:** choose a channel, player and clan sources, an interval and the features to demonstrate. Send a test, inspect the result and activate the schedule. The 16 available features present real bot results; demo messages do not trigger mentions. Changing the destination requires a new test.

## Operations Center

On selected servers, organisers can plan events on a shared Discord board. Members can sign up, express interest, join a waiting list and opt into personal reminders. Each event belongs to one server. See the [Operations Center](https://friendly-helpers.de/en/bot/operations) for availability and setup.

Its management permissions are narrower than those of ordinary settings: server owners, administrators and explicitly authorised organisers manage events. **Manage Server** alone is insufficient for event management. Network partnerships, external invitations, participant registration on the website and automatic attendance tracking are not currently available.

## When something is missing

- **Language or region** · Displayed commands follow your Discord language. To search outside the server’s region, choose the region field before entering a name. Existing EU clan links stay on EU.
- **The server does not appear in the Control Panel:** check that the bot is still a member and that your Discord account has the required server permissions.
- **A channel is unavailable or no post arrives:** check the bot's access to that channel, the selected destination and the feature's status. Clan modules may also be waiting for sufficient data.
- **A longer overview does not arrive:** allow direct messages from the bot, then try the command again.
- **A player has no usable result:** check whether the profile is public and whether data exists for the selected mode. Missing data is not a zero score.
- **You need help:** start with `/help` and the [command catalogue](commands.md). For server settings, contact your server administrators. For project feedback, use the repository's [public issues](https://github.com/FeuchterHase/friendly-helper-showcase/issues).

Friendly-Helper's automatic direct-message reply provides orientation only. It does not conduct a support conversation or forward your message. The [privacy information](privacy.md) links to the project's public policy.
