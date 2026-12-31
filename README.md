# MacApps bot

A Discord bot for the [MacApps server](https://discord.gg/HMG94z9V7K), written in Python with [discord.py](https://github.com/Rapptz/discord.py). It has 21 slash commands covering moderation, support tickets, thread locking and partner applications.

## Features

- **Moderation:** purge, kick, ban and timeout commands, plus warnings stored in MongoDB. Members get a direct message when they are kicked, banned, timed out, unmuted or warned.
- **Tickets:** `/ticket` opens a channel for the member who ran it. `/close` asks for confirmation, renames the channel and removes the member's access.
- **Threads:** a thread's owner or a moderator can lock it directly. If anyone else runs `/lock`, the bot pings the owner and asks for confirmation in the thread.
- **Partners:** `/partner` opens an application form and creates a channel for each submission. `/partnerping` sends a ping request to a separate channel for moderators to review.

## Commands

### Moderation

Each command is limited by default to members with the listed Discord permission.

| Command | Description | Permission |
| --- | --- | --- |
| `/purge` | Delete up to 100 recent messages, optionally from one user | Manage Messages |
| `/kick` | Kick a member | Kick Members |
| `/ban` | Ban a member | Ban Members |
| `/mute` | Time out a member for a set duration | Timeout Members |
| `/unmute` | Remove a member's timeout | Timeout Members |
| `/warn` | Warn a member and save the warning | Timeout Members |
| `/warns` | List a member's warnings | Timeout Members |
| `/unwarn` | Delete one warning by ID | Timeout Members |
| `/clearwarns` | Delete all of a member's warnings | Timeout Members |

### Tickets and threads

| Command | Description |
| --- | --- |
| `/ticket` | Open a ticket with the staff team |
| `/close` | Close the current ticket |
| `/lock` | Lock the current thread |
| `/unlock` | Unlock the current thread, or one given by ID or link |

### Partners

| Command | Description |
| --- | --- |
| `/partner` | Apply to become a partner |
| `/partnerping` | Request a partner ping |
| `/partners` | List current partners |

### General and maintenance

| Command | Description |
| --- | --- |
| `/ping` | Show the bot's latency |
| `/info` | Show the latest release version and uptime |
| `/help` | List most commands with their descriptions |
| `/sync` | Sync the slash commands with Discord |
| `/reload` | Reload one of the modules in `cogs/` |

## Setup

You need Python 3, a MongoDB database and a Discord application with all three privileged gateway intents enabled (Presence, Server Members and Message Content).

1. Clone the repository and install the dependencies:

   ```sh
   git clone https://github.com/y-u-s-u-f/MacApps.git
   cd MacApps
   pip install discord.py python-dotenv pymongo requests beautifulsoup4
   ```

2. Create a `.env` file in the project root with these variables:

   | Variable | Used for |
   | --- | --- |
   | `TOKEN` | Discord bot token |
   | `MONGODB_URL` | MongoDB connection string |
   | `APPS_GONE_FREE_WEBHOOK_URL` | Discord webhook, only needed for `AppsGoneFree.py` |

3. To use the bot in another server, replace the hardcoded channel IDs in `cogs/moderation.py` and `cogs/partners.py`. They set the ticket category, the partner ping request channel and the partner forum.

4. Start the bot:

   ```sh
   python main.py
   ```

The bot does not register its slash commands on startup. For a new Discord application, add `await self.tree.sync()` to the end of `setup_hook` in `main.py` for the first run. After that, `/sync` is available.

## Project layout

| Path | Contents |
| --- | --- |
| [`main.py`](main.py) | Creates the bot and loads the cogs |
| [`cogs/moderation.py`](cogs/moderation.py) | Moderation, tickets, threads, `/sync` and `/reload` |
| [`cogs/partners.py`](cogs/partners.py) | Partner commands and forms |
| [`cogs/general.py`](cogs/general.py) | `/ping`, `/info` and `/help` |
| [`AppsGoneFree.py`](AppsGoneFree.py) | Standalone script, separate from the bot, that posts AppAdvice's daily "Apps Gone Free" list to a webhook |

## Known limitations

- Warning IDs are based on the number of stored warnings, so an ID can repeat after a warning is deleted.
- `AppsGoneFree.py` scrapes appadvice.com, which was unreachable when checked in December 2026.

## License

[MIT](LICENSE.md)
