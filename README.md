# SPS Autobot

A Telegram bot for broadcasting messages across groups. An administrator adds the bot to
the group chats they need, then, from a private chat with the bot, forwards any message
(text, photo, document, video, voice and so on) to every connected group with one command.

The bot is written in Python with
[pyTelegramBotAPI](https://github.com/eternnoir/pyTelegramBotAPI) and keeps the list of
groups, administrators and user states in an SQLite database.

## Table of contents

- [Features](#features)
- [How it works](#how-it-works)
- [Commands](#commands)
- [Requirements](#requirements)
- [Installation and running](#installation-and-running)
- [Running with Docker](#running-with-docker)
- [Database schema](#database-schema)
- [Project structure](#project-structure)
- [Managing administrator rights](#managing-administrator-rights)
- [Security and limitations](#security-and-limitations)
- [Documentation](#documentation)

## Features

- One-command broadcast to all connected groups with `/send_to_all`.
- Any content type: text, photos, documents, audio, video, stickers, voice messages,
  locations.
- Group management: a group is registered automatically on init and removed with
  `/delete`.
- Access control: only users in the administrators list can run commands.
- State machine: the bot remembers that a user is in broadcast mode and forwards every
  message until another command is entered.
- Keyboard: the main commands are available as buttons (`ReplyKeyboardMarkup`).
- SQLite storage, so no separate database server is needed.

## How it works

1. Connecting a group. An administrator adds the bot (`@AutoSenderSPS_bot`) to a group chat
   as a regular member and sends `/start`. The bot saves the `chatID` and group title to
   the database.

2. Admin panel. In a private chat with the bot, the administrator has access to the
   management and broadcast commands.

3. Broadcasting. After `/send_to_all` the bot enters the `send_to_all` state and forwards
   every subsequent message to all groups in the database, with a 0.5 s delay between chats
   to stay inside Telegram rate limits. The mode ends when any other command is entered,
   for example `/start`.

## Commands

| Command         | Where it works   | Action                                                                  |
|-----------------|------------------|-------------------------------------------------------------------------|
| `/start`        | Group            | Registers the group in the broadcast list                               |
| `/start`        | Private chat     | Opens the admin panel and the command keyboard                          |
| `/send_to_all`  | Private chat     | Enables broadcast mode: subsequent messages go to all groups            |
| `/group_list`   | Private chat     | Shows the list of all connected groups                                  |
| `/help`         | Private chat     | Prints help on how to use the bot                                       |
| `/delete`       | Group            | Removes the current group from the broadcast list                       |

Broadcast mode has no undo or edit. The message goes out immediately, so be careful.

## Requirements

- Python 3.x
- pyTelegramBotAPI 4.14.0 (see `requirements.txt`)
- A bot token from [@BotFather](https://t.me/BotFather)

## Installation and running

```bash
# 1. Clone the repository
git clone https://github.com/KoluzanovP/sps_telebot.git
cd sps_telebot

# 2. (Recommended) create a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Set the bot token in config.py
#    TOKEN = 'YOUR_TOKEN_FROM_BOTFATHER'

# 5. Run the bot
python main.py
```

The `AutoSendBot.db` database already contains the required tables. To create the database
from scratch, see [Database schema](#database-schema).

### Configuring the token

Open `config.py` and replace the placeholder with your token:

```python
TOKEN = 'YOUR_TOKEN_HERE'   # paste your token from @BotFather here
```

Do not commit the real token to the repository. Keep it in an environment variable, or in a
`config.py` that is listed in `.gitignore`.

## Running with Docker

The project includes a `Dockerfile.txt`. Example build and run:

```bash
# Rename the file if needed: mv Dockerfile.txt Dockerfile
docker build -t sps_telebot .
docker run -d --name sps_telebot sps_telebot
```

The current `Dockerfile.txt` pulls third-party environment-setup scripts from an external
source. Before using it anywhere serious, read those scripts or replace the file with your
own minimal image based on `python:3-slim`.

## Database schema

The bot uses an SQLite database `AutoSendBot.db` with three tables:

| Table                | Fields                     | Purpose                                                  |
|----------------------|----------------------------|----------------------------------------------------------|
| `admins`             | `userId`                   | Administrator usernames with access to the bot           |
| `chatSPS`            | `chatID`, `chatName`       | Connected groups (chat id and title)                     |
| `mainChatUserState`  | `userId`, `state`          | Current user state (`start` / `send_to_all`)             |

Creating the schema manually:

```sql
CREATE TABLE admins (userId TEXT);
CREATE TABLE chatSPS (chatID INTEGER, chatName TEXT);
CREATE TABLE mainChatUserState (userId TEXT, state TEXT);
```

## Project structure

```
sps_telebot/
├── main.py                 # Bot logic: command handlers, DB access, broadcasting
├── config.py               # Bot token (TOKEN)
├── requirements.txt        # Dependencies (pyTelegramBotAPI)
├── AutoSendBot.db          # SQLite database (admins, groups, states)
├── Dockerfile.txt          # Docker image definition
├── Documentation_v1.pdf    # Detailed documentation
└── README.md
```

## Managing administrator rights

Only users in the `admins` table can run commands. Add an administrator with the
`add_admin(username)` function in code, or directly in the database:

```sql
INSERT INTO admins (userId) VALUES ('telegram_username');
```

Rights are checked against `message.from_user.username`, so an administrator must have a
username set in Telegram.

## Security and limitations

This is an educational project. Before using it for anything real:

- SQL injection. Queries are built with f-strings. Switch to parameterized queries
  (`curs.execute(query, params)`).
- Token storage. Move `TOKEN` to environment variables and keep it out of the repository.
- Telegram limits. With many groups, the delays and the broadcast error handling will need
  work.
- Error handling. Forwarding errors are only logged to the console. Notifying the
  administrator would be better.

## Documentation

A detailed description of how the bot works is in `Documentation_v1.pdf`.

Contact for questions about the bot: @pphll
