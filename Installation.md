# Installation

This page covers the recommended install flow for macOS, Linux, and Windows.

## npm CLI (macOS)

You can install the packaged CLI and let it handle setup plus the LaunchAgent:

```bash
npm install -g media-discord-presence
media-discord-presence
```

On first run, the CLI will:
- walk through an interactive setup wizard
- write `~/.config/media-discord-presence/config.json`
- install the app into `~/.local/share/media-discord-presence`
- create/start `~/Library/LaunchAgents/com.media-discord-presence.plist`

Useful commands:
```bash
media-discord-presence setup
media-discord-presence edit
media-discord-presence start
media-discord-presence stop
media-discord-presence restart
media-discord-presence status
media-discord-presence foreground
media-discord-presence uninstall
```

Notes:
- The wizard supports arrow-key selection menus.
- Existing configs can be edited in place with `media-discord-presence edit`.
- Provider credentials are tested before saving.

## Before you start

You need:
- Python 3.10+
- Discord desktop app installed and running
- access to at least one supported media server: Emby, Jellyfin, or Plex
- a Discord Developer application with an Application ID

Recommended first step after cloning:
```bash
git clone https://github.com/jackono/media-discord-presence.git
cd media-discord-presence
```

---

## macOS

### Recommended install

Use the helper installer:

```bash
./install-launch-agent.sh
```

What it does:
- copies the package into `~/.local/share/media-discord-presence`
- creates `~/.config/media-discord-presence/config.json` if needed
- creates the installed app venv at `~/.local/share/media-discord-presence/.venv`
- creates a repo-local `.venv`
- installs a LaunchAgent at `~/Library/LaunchAgents/com.media-discord-presence.plist`

### Edit config

Open:
```bash
~/.config/media-discord-presence/config.json
```

Set at least:
- `provider: "auto"`
- your Discord `client_id`
- your Emby, Jellyfin, and/or Plex credentials

### Run manually from the repo

After the installer has run:

```bash
MEDIA_DISCORD_PRESENCE_CONFIG=./config.json PYTHONPATH=src ./.venv/bin/python -m media_discord_presence
```

### Check the LaunchAgent

```bash
launchctl print gui/$(id -u)/com.media-discord-presence
```

### Watch logs

```bash
tail -f ~/Library/Logs/media-discord-presence/stdout.log
tail -f ~/Library/Logs/media-discord-presence/stderr.log
```

### Restart the LaunchAgent

```bash
launchctl kickstart -k gui/$(id -u)/com.media-discord-presence
```

### Manual install, without the helper script

```bash
mkdir -p ~/.config/media-discord-presence ~/.local/share/media-discord-presence
cp -R src/media_discord_presence ~/.local/share/media-discord-presence/
cp requirements.txt ~/.local/share/media-discord-presence/
cp config.example.json ~/.config/media-discord-presence/config.json
python3 -m venv ~/.local/share/media-discord-presence/.venv
~/.local/share/media-discord-presence/.venv/bin/pip install -r ~/.local/share/media-discord-presence/requirements.txt
```

---

## Linux

### Install

```bash
mkdir -p ~/.config/media-discord-presence ~/.local/share/media-discord-presence
cp -R src/media_discord_presence ~/.local/share/media-discord-presence/
cp requirements.txt ~/.local/share/media-discord-presence/
cp config.example.json ~/.config/media-discord-presence/config.json
python3 -m venv ~/.local/share/media-discord-presence/.venv
~/.local/share/media-discord-presence/.venv/bin/pip install -r ~/.local/share/media-discord-presence/requirements.txt
```

### Edit config

```bash
$EDITOR ~/.config/media-discord-presence/config.json
```

### Run in foreground

```bash
cd ~/.local/share/media-discord-presence && ./.venv/bin/python -m media_discord_presence
```

### Run from the repo

```bash
python3 -m venv .venv
./.venv/bin/pip install -r requirements.txt
MEDIA_DISCORD_PRESENCE_CONFIG=./config.json PYTHONPATH=src ./.venv/bin/python -m media_discord_presence
```

### Optional systemd user service

Copy the provided service:

```bash
mkdir -p ~/.config/systemd/user
cp examples/media-discord-presence.service ~/.config/systemd/user/media-discord-presence.service
systemctl --user daemon-reload
systemctl --user enable --now media-discord-presence.service
```

### Check logs with systemd

```bash
journalctl --user -u media-discord-presence -f
```

---

## Windows

### Install from PowerShell

```powershell
git clone https://github.com/jackono/media-discord-presence.git
cd media-discord-presence
New-Item -ItemType Directory -Force "$env:APPDATA\media-discord-presence" | Out-Null
New-Item -ItemType Directory -Force "$env:USERPROFILE\media-discord-presence" | Out-Null
Copy-Item .\requirements.txt "$env:USERPROFILE\media-discord-presence\"
Copy-Item .\config.example.json "$env:APPDATA\media-discord-presence\config.json"
Copy-Item .\src\media_discord_presence -Destination "$env:USERPROFILE\media-discord-presence\media_discord_presence" -Recurse
python -m venv "$env:USERPROFILE\media-discord-presence\.venv"
& "$env:USERPROFILE\media-discord-presence\.venv\Scripts\pip.exe" install -r "$env:USERPROFILE\media-discord-presence\requirements.txt"
```

### Edit config

Open:
```text
%APPDATA%\media-discord-presence\config.json
```

### Run in foreground

```powershell
Push-Location "$env:USERPROFILE\media-discord-presence"
& "$env:USERPROFILE\media-discord-presence\.venv\Scripts\python.exe" -m media_discord_presence
Pop-Location
```

### Run from the repo

```powershell
python -m venv .venv
& ".\.venv\Scripts\pip.exe" install -r requirements.txt
$env:MEDIA_DISCORD_PRESENCE_CONFIG = ".\config.json"
$env:PYTHONPATH = "src"
& ".\.venv\Scripts\python.exe" -m media_discord_presence
```

### Start at logon

You can use:
- `examples/start-media-discord-presence.bat`
- a shortcut in the Startup folder
- or Task Scheduler

Startup folder:
```text
%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup
```

Task Scheduler command:
```text
%USERPROFILE%\media-discord-presence\.venv\Scripts\python.exe
```

Task Scheduler arguments:
```text
-m media_discord_presence
```

Working directory:
```text
%USERPROFILE%\media-discord-presence
```

---

## Recommended config shape

A good starting point is:

```json
{
  "provider": "auto",
  "client_filters": [],
  "poll_interval_seconds": 15,
  "discord": {
    "client_id": "YOUR_DISCORD_APP_ID",
    "buttons": []
  },
  "emby": {
    "url": "http://127.0.0.1:8096",
    "username": "your-emby-username",
    "password": "your-emby-password"
  },
  "jellyfin": {
    "url": "http://127.0.0.1:8096",
    "username": "your-jellyfin-username",
    "password": "your-jellyfin-password"
  },
  "plex": {
    "url": "http://127.0.0.1:32400",
    "token": "YOUR_PLEX_TOKEN",
    "username": "your-plex-username"
  }
}
```

---

## First troubleshooting checks

If it runs but does not update Discord:
- make sure Discord desktop is open
- run the bridge under the same user session as Discord
- verify your config file path
- keep `provider` set to `auto`
- keep `client_filters` set to `[]` while testing
- verify Plex tokens against `/status/sessions`

See also:
- [Troubleshooting](Troubleshooting)
