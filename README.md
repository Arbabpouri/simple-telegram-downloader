🌐 **English** · [فارسی](README.fa.md)

# Simple Telegram Downloader

[![Python](https://img.shields.io/badge/Python-3.x-blue.svg)](https://www.python.org/)
[![Telethon](https://img.shields.io/badge/Telethon-1.27.0-2CA5E0.svg)](https://docs.telethon.dev/)
[![pytube](https://img.shields.io/badge/pytube-12.1.3-red.svg)](https://pytube.io/)

A Persian-language Telegram bot built with Telethon for extracting YouTube video download links, complete with forced channel membership verification and a full-featured Telegram admin panel.

> [!NOTE]
> This project is an early version and is not feature-complete (Instagram, Pinterest, and Spotify downloader modules are currently stubs). For the newer version, see [Plus Saver](https://github.com/arbabpouri/PlusSaver).

## Features

- **YouTube Link Extraction**: Accepts YouTube video URLs in private chat and replies with inline buttons for each available video quality (`qualityLabel`) and its direct download URL.
- **Forced Channel Join**: Requires users to join configured Telegram channels before using the bot, with an inline verification button (`جوین شدم`) and automatic cleanup if the bot loses admin rights in a channel.
- **Admin Panel (`پنل`)**:
  - **Bot Statistics**: Displays total users, admins, locked channels, and current Jalali date/time.
  - **Channel Management**: Add locked channels (by forwarding a message from the channel), remove channels by ID, and list active locked channels.
  - **Admin Management**: Add admins (by numeric user ID or forwarded message), remove admins, and list current admins.
  - **Broadcast Messaging**: Queue and send or forward messages to all registered users with delivery/failure counts.
- **JSON Persistence & Logging**: Stores users, admins, and locked channels in local JSON files and logs activity to `log.txt`.
- **Stubbed Downloaders**: Placeholder modules for Instagram, Pinterest, and Spotify exist under `modules/download/` for future expansion.

## Tech Stack

- **Language**: Python 3
- **Telegram Framework**: [Telethon](https://docs.telethon.dev/) (`1.27.0`)
- **YouTube Extractor**: [pytube](https://pytube.io/) (`12.1.3`)
- **Jalali Date/Time**: [jdatetime](https://pypi.org/project/jdatetime/) (`4.1.0`)
- **Storage**: Local JSON files (`Database/Data/*.json`)

## Project Structure

```text
simple-telegram-downloader/
├── Config/
│   ├── __init__.py
│   ├── Config.py              # Telegram API & bot credentials
│   └── client.py              # Telethon client initialization
├── Database/
│   ├── Database.py            # JSON read/write helpers for users, admins, channels
│   └── Data/
│       ├── AdminList.json     # Admin user IDs
│       ├── Channels.json      # Locked channel IDs
│       └── Users.json         # Registered user IDs
├── modules/
│   ├── __init__.py
│   ├── Buttons/
│   │   ├── __init__.py
│   │   ├── InlineButtons.py
│   │   ├── Strings.py         # Persian button labels
│   │   └── TextButton.py      # Reply keyboard layouts
│   ├── download/
│   │   ├── __init__.py
│   │   ├── youtube.py         # YouTubeDownloader (implemented)
│   │   ├── instagram.py       # InstagramDownloader (stub)
│   │   ├── pinterest.py       # PinterestDownloader (stub)
│   │   └── spotify.py         # SpotifyDownloader (stub)
│   └── handlers/
│       └── __init__.py
├── main.py                    # Bot entry point & event handlers
└── requirements.txt           # Python dependencies
```

## Getting Started

### Prerequisites

- Python 3.x
- A Telegram `API_ID` and `API_HASH` from [my.telegram.org](https://my.telegram.org)
- A Telegram Bot Token from [@BotFather](https://t.me/BotFather)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/Arbabpouri/simple-telegram-downloader.git
   cd simple-telegram-downloader
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Configuration

1. Open `Config/Config.py` and fill in your Telegram credentials:

   | Key | Description |
   | --- | --- |
   | `SESSION_NAME` | Telethon session file name (default: `"bot"`) |
   | `API_ID` | Your Telegram API ID (integer) from my.telegram.org |
   | `API_HASH` | Your Telegram API Hash (string) from my.telegram.org |
   | `BOT_TOKEN` | Your bot token from @BotFather |
   | `BOT_USERNAME` | Your bot username without `@` (e.g. `Testbot`) |

2. Open `Database/Data/AdminList.json` and add at least one numeric Telegram user ID to the `"Admins"` array:
   ```json
   {
       "Admins": [
           123456789
       ]
   }
   ```

## Usage

Run the bot:

```bash
python main.py
```

Once running (`Bot is online :)`):

- **Users**: Send `/start` in private chat, join any required channels if prompted, and send a YouTube video URL to receive quality-grouped download links.
- **Admins**: Send `پنل` in private chat to open the admin panel for statistics, channel lock management, admin management, and broadcasting.
