# 🪤 Bot Rato

A Discord moderation bot developed in Python using the `discord.py` library. The project implements an automated moderation mechanism that monitors a specific channel, identifies user interactions, applies moderation actions based on user permissions, and records events in a dedicated log channel.

## 🚀 Features

- **Channel Monitoring:** Monitors messages sent in a designated Discord channel.
- **Permission Verification:** Identifies users with administrative or moderation permissions.
- **Automated Moderation:** Applies different moderation actions depending on the user's permission level.
- **Softban System:** Temporarily bans and unbans regular members, deleting messages from the previous hour.
- **Staff Moderation:** Applies a ban to staff members without deleting their message history.
- **Logging System:** Sends moderation reports to a dedicated Discord channel.
- **Error Handling:** Handles permission errors and Discord API exceptions.

## 🛠️ Technologies

- Python 3
- discord.py
- Discord API
- Environment Variables

## 📁 Project Structure

```text
bot-rato/
│
├── bot.py
├── requirements.txt
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/AlessandroHF1/bot-rato.git
```

### 2. Access the project directory

```bash
cd bot-rato
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure the Discord Bot Token

Create an environment variable named `DISCORD_TOKEN` containing your Discord bot token.

**Windows PowerShell:**

```powershell
$env:DISCORD_TOKEN="YOUR_BOT_TOKEN"
```

**Linux:**

```bash
export DISCORD_TOKEN="YOUR_BOT_TOKEN"
```

### 5. Run the bot

```bash
python bot.py
```

## 🔐 Discord Permissions

The bot requires appropriate permissions to perform its moderation actions:

- Ban Members
- View Channels
- Read Message History
- Send Messages

The bot's highest role must also be above the roles of the users it needs to moderate.

## 🎯 Project Purpose

This project was developed as a practical exercise in Python programming and Discord bot development, exploring event-driven programming, permission management, API integration, automated moderation, and exception handling.

## 👨‍💻 Author

**Alessandro**

GitHub: [@AlessandroHF1](https://github.com/AlessandroHF1)

---

*Developed for educational and practical purposes.*
