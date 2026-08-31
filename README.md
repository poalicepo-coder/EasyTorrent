# ⚡ EasyTorrent

**Lightweight torrent client with Telegram bot control — manage your downloads from anywhere!**

[![Version](https://img.shields.io/badge/version-1.0-blue.svg)](https://github.com/yourusername/EasyTorrent/releases)
[![Platform](https://img.shields.io/badge/platform-Windows-0078d7.svg)](https://github.com/yourusername/EasyTorrent)
[![License](https://img.shields.io/badge/license-Freeware-green.svg)](https://github.com/yourusername/EasyTorrent)

---

## 🎯 Key Features

### 📥 Torrent Client
- Add `.torrent` files via button or drag-and-drop
- Add magnet links
- Select specific files before downloading
- Pause / Resume / Remove downloads
- Download and upload speed limits
- Auto-start with Windows
- System tray mode (runs in background)
- Resume downloads after restart (resume data)
- Russian and English interface

### 🤖 Telegram Bot
- 📋 List of active downloads
- 📊 Statistics (download count, speed, disk space)
- ⏸️ Pause / ▶️ Resume downloads
- 🗑️ Remove downloads
- ➕ Add torrent via magnet link
- 🔔 Completion notifications
- **All actions with inline buttons — no typing!**

---

## 🚀 Quick Start

### Download
1. Go to [Releases](https://github.com/poalicepo-coder/EasyTorrent/releases)
2. Download the latest `EasyTorrent_v1.0.zip`
3. Extract the archive
4. Run `EasyTorrent.exe`

### No installation required!
- No Python needed
- No additional setup
- Just run and use

---

## 🤖 Telegram Bot Setup

1. Open the program
2. Click ⚙️ **Settings** → **Telegram Bot**
3. Open Telegram and find **@BotFather**
4. Send `/newbot` and follow the instructions
5. Copy the token (looks like: `123456:ABCdef...`)
6. Paste the token into the program
7. Click **"▶️ Start bot"**
8. Send `/start` to your bot in Telegram — it's alive!

> 🔒 **Security:** The first person to message the bot becomes its owner. Only the owner can control downloads.

---

## 📸 Screenshots

*(Add screenshots here)*

| Main Window | Telegram Bot |
|-------------|--------------|
| (screenshot) | (screenshot) |

---

## 🛠️ System Requirements

- Windows 10 / Windows 11
- 100 MB free disk space
- Internet connection (for Telegram bot)

---
## 🛡️ Security

I know torrent clients are (rightly) held to a higher standard of
trust than most software, so:

- **Every build I publish is scanned on
  [VirusTotal](https://www.virustotal.com) before release.** Latest
  scan of the current build:
  [VirusTotal report](https://www.virustotal.com/gui/file/86d5677238435b4575edd7a51850d49c0683b3fc4f443f3fb6b47003412da8fd/detection)
  <!-- Update this link with every new release — VirusTotal reports
  are tied to the exact file hash, so an old link points to an old
  build, not the current one. -->

- **About the `Trojan:Win32/Wacatac.B!ml` / generic `Malware.*`
  flags some antiviruses show:** these are heuristic/ML detections
  triggered by *how PyInstaller packages and self-extracts* a Python
  app at runtime, not by any actual malicious behavior — this is a
  [well-documented false-positive pattern](https://www.microsoft.com/en-us/wdsi/threats)
  affecting a huge share of small, unsigned PyInstaller-built tools.
  Any flagged build has been submitted to Microsoft for review at
  <https://www.microsoft.com/en-us/wdsi/filesubmission>.

- **No telemetry, no data collection.** The app doesn't phone home.
  The only external network calls it makes are: BitTorrent
  peer/tracker/DHT traffic (needed to download your torrents) and, if
  you enable it, the Telegram Bot API (needed for the bot to work).
  Your Telegram bot token and download folder are stored locally only
  (Windows Registry, via `QSettings`) and never leave your machine.

- Source code review, issue reports, and independent verification are
  welcome — see [Contributing](#contributing) below.

---
