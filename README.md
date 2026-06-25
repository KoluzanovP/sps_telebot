# SPS Autobot 🤖

A Telegram bot for **mass broadcasting messages** across groups. An administrator adds the bot to the desired group chats, then — from a private chat with the bot — forwards any message (text, photos, documents, video, voice, etc.) to all connected groups with a single command.

The bot is written in Python using [pyTelegramBotAPI](https://github.com/eternnoir/pyTelegramBotAPI) and stores the list of groups, administrators, and user states in an **SQLite** database.

---

## 📑 Table of Contents

- [Features](#-features)
- [How It Works](#-how-it-works)
- [Commands](#-commands)
- [Requirements](#-requirements)
- [Installation & Running](#-installation--running)
- [Running with Docker](#-running-with-docker)
- [Database Schema](#-database-schema)
- [Project Structure](#-project-structure)
- [Managing Administrator Rights](#-managing-administrator-rights)
- [Security & Limitations](#-security--limitations)
- [Documentation](#-documentation)

---

## ✨ Features

- 📢 **One-click broadcast** — forward any message to all connected groups with `/send_to_all`.
- 🗂️ **Any content type** — text, photos, documents, audio, video, stickers, voice messages, locations.
- 👥 **Group management** — automatic registration of a group on init and removal with `/delete`.
- 🔐 **Access control** — only users in the administrators list can run commands.
- 🧠 **State machine** — the bot "remembers" that a user is in broadcast mode and forwards every message until another command is entered.
- ⌨️ **Convenient keyboard** — the main commands are available as buttons (`ReplyKeyboardMarkup`).
- 💾 **SQLite storage** — a lightweight embedded database that requires no separate server.

---

## ⚙️ How It Works

**1. Connecting a group**
An administrator adds the bot (`@AutoSenderSPS_bot`) to a group chat as a regular member and sends `/start`. The bot saves the `chatID` and group title to the database.

**2. Admin panel (private chat with the bot)**
In a private chat with the bot, the administrator has access to management and broadcast commands.

**3. Broadcasting**
After `/send_to_all`, the bot enters the `send_to_all` state and forwards **every** subsequent message to all groups in the database (with a 0.5 s delay between chats to avoid hitting Telegram rate limits). The mode ends when any other command is entered (e.g. `/start`).

---

## ⌨️ Commands

| Command         | Where it works   | Action                                                                  |
|-----------------|------------------|-------------------------------------------------------------------------|
| `/start`        | Group            | Registers the group in the broadcast list                               |
| `/start`        | Private chat     | Opens the admin panel and the command keyboard                          |
| `/send_to_all`  | Private chat     | Enables broadcast mode: subsequent messages go to all groups            |
| `/group_list`   | Private chat     | Shows the list of all connected groups                                  |
| `/help`         | Private chat     | Prints help on how to use the bot                                       |
| `/delete`       | Group            | Removes the current group from the broadcast list                       |

> ⚠️ Broadcast mode has **no undo/edit feature** — the message is sent immediately. Be careful.

---

## 🧰 Requirements

- **Python 3.x**
- **pyTelegramBotAPI 4.14.0** (see `requirements.txt`)
- A bot token from [@BotFather](https://t.me/BotFather)

---

## 🚀 Installation & Running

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

> 💡 The `AutoSendBot.db` database already contains the required tables. If you are creating the DB from scratch, see [Database Schema](#-database-schema).

### Configuring the token

Open `config.py` and replace the placeholder with your token:

```python
TOKEN = 'YOUR_TOKEN_HERE'   # ← paste your token from @BotFather here
```

> 🔒 **Do not commit the real token to the repository.** Store it in an environment variable or in a `config.py` added to `.gitignore`.

---

## 🐳 Running with Docker

The project includes a `Dockerfile.txt`. Example build and run:

```bash
# Rename the file if needed: mv Dockerfile.txt Dockerfile
docker build -t sps_telebot .
docker run -d --name sps_telebot sps_telebot
```

> ⚠️ The current `Dockerfile.txt` pulls third-party environment-setup scripts from an external source. Before using it in production, review their contents or replace it with your own minimal image based on `python:3-slim`.

---

## 🗄 Database Schema

The bot uses an SQLite database `AutoSendBot.db` with three tables:

| Table                | Fields                     | Purpose                                                  |
|----------------------|----------------------------|----------------------------------------------------------|
| `admins`             | `userId`                   | List of administrator usernames with access to the bot   |
| `chatSPS`            | `chatID`, `chatName`       | Connected groups (chat id and title)                     |
| `mainChatUserState`  | `userId`, `state`          | Current user state (`start` / `send_to_all`)             |

Example of creating the schema manually:

```sql
CREATE TABLE admins (userId TEXT);
CREATE TABLE chatSPS (chatID INTEGER, chatName TEXT);
CREATE TABLE mainChatUserState (userId TEXT, state TEXT);
```

---

## 📂 Project Structure

```
sps_telebot/
├── main.py                 # Bot logic: command handlers, DB access, broadcasting
├── config.py               # Bot token (TOKEN)
├── requirements.txt        # Dependencies (pyTelegramBotAPI)
├── AutoSendBot.db          # SQLite database (admins, groups, states)
├── Dockerfile.txt          # Docker image definition
├── Documentation_v1.pdf    # Detailed documentation
└── README.md               # This file
```

---

## 👮 Managing Administrator Rights

Only users in the `admins` table can run commands. You can add an administrator with the `add_admin(username)` function in code or directly in the DB:

```sql
INSERT INTO admins (userId) VALUES ('telegram_username');
```

> Rights are checked against `message.from_user.username`, so an administrator **must have a username set** in Telegram.

---

## 🔐 Security & Limitations

This is an educational project. When hardening it for production use, consider:

- ⚠️ **SQL injection.** Queries are built with f-strings. It is recommended to switch to **parameterized queries** (`curs.execute(query, params)`).
- 🔑 **Token storage.** Move `TOKEN` to environment variables; do not keep it in the repository.
- ⏱️ **Telegram limits.** With a large number of groups, delays and broadcast error handling may need refinement.
- 🧯 **Error handling.** Forwarding errors are currently just logged to the console — consider notifying the administrator instead.

---

## 📄 Documentation

A detailed description of how the bot works is in **`Documentation_v1.pdf`**.

Contact for questions about the bot: **@pphll**

---

> A Telegram bot for centralized message broadcasting across multiple groups. Demonstrates working with pyTelegramBotAPI, SQLite, a user state machine, and an access-control system.
