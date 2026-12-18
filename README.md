# FAST CLIENT

FAST CLIENT is a native launcher for Minecraft: Java Edition. It keeps a separate profile for every way you play, installs mods from Modrinth, checks them for conflicts before you launch, backs up your worlds and gives you capes that other FAST CLIENT players can see.

Website: [fastclient.vercel.app](https://fastclient.vercel.app)

This repository only holds this README and the downloads. FAST CLIENT is not open source.

## Download

Each link downloads the newest release straight away.

| Your computer | File |
| --- | --- |
| Windows 10 or 11 (64-bit) | [FastClient-windows-x64.exe](https://github.com/jordanengrashes-ux/fast-client/releases/latest/download/FastClient-windows-x64.exe) |
| Mac (Apple silicon or Intel, macOS 11 or newer) | [FastClient-macos-universal.dmg](https://github.com/jordanengrashes-ux/fast-client/releases/latest/download/FastClient-macos-universal.dmg) |
| Chromebook (Intel or AMD) | [FastClient-chromeos-amd64.deb](https://github.com/jordanengrashes-ux/fast-client/releases/latest/download/FastClient-chromeos-amd64.deb) |
| Linux (x86-64) | [FastClient-linux-x86_64.AppImage](https://github.com/jordanengrashes-ux/fast-client/releases/latest/download/FastClient-linux-x86_64.AppImage) |

The [Releases page](https://github.com/jordanengrashes-ux/fast-client/releases) lists every version with a SHA-256 checksum for each file.

## Installing

### Windows

1. Download `FastClient-windows-x64.exe` and open it. There is nothing to install: FAST CLIENT runs from wherever you keep the file.
2. The file is not code-signed yet, so Windows SmartScreen may say "Windows protected your PC". Click **More info**, then **Run anyway**.

### Mac

1. Download `FastClient-macos-universal.dmg`, open it and drag **FAST CLIENT** into **Applications**.
2. The app is not notarized by Apple yet, so the first time you open it macOS says it can't check it. Open **System Settings**, go to **Privacy & Security**, scroll down and click **Open Anyway** next to FAST CLIENT, then confirm. On macOS 14 or older you can also Control-click the app and choose **Open**.

You only need to do this once.

### Chromebook

FAST CLIENT runs in the Chromebook's Linux environment.

1. Turn on Linux: **Settings**, **About ChromeOS**, **Developers**, **Linux development environment**, **Turn on**.
2. Download `FastClient-chromeos-amd64.deb`, open the **Files** app, double-click the file in **Downloads** and click **Install**.
3. Open FAST CLIENT from the Launcher, in the **Linux apps** folder.

Chromebooks with ARM processors are not supported yet. Minecraft runs best on Chromebooks that support graphics acceleration for Linux apps.

### Linux

**AppImage (any distribution):** download `FastClient-linux-x86_64.AppImage`, allow it to run (right-click, **Properties**, **Allow executing as program**, or `chmod +x FastClient-linux-x86_64.AppImage`) and open it. If it doesn't start, install `libfuse2` or run it with `--appimage-extract-and-run`.

**Debian and Ubuntu:** the Chromebook `.deb` file also installs on Debian 12, Ubuntu 22.04 and newer: `sudo apt install ./FastClient-chromeos-amd64.deb`.

## Requirements

- 64-bit Windows 10 or 11, macOS 11 or newer, a Chromebook with Linux turned on, or Linux with glibc 2.35 or newer (Ubuntu 22.04, Debian 12, Fedora 36 and newer)
- 8 GB of memory recommended for modded profiles
- About 1 GB of disk space per profile
- An internet connection to download Minecraft, Java and mods
- A Microsoft account that owns Minecraft: Java Edition to play online. Offline accounts are for singleplayer only.

FAST CLIENT downloads the right Java for each Minecraft version by itself.

## Where FAST CLIENT keeps its files

| System | Folder |
| --- | --- |
| Windows | `%APPDATA%\FastClient` |
| Mac | `~/Library/Application Support/FastClient` |
| Linux and Chromebook | `~/.local/share/FastClient` |

## Problems and ideas

Open an [issue](https://github.com/jordanengrashes-ux/fast-client/issues). For a crash, FAST CLIENT's game log window has a **Copy log** button: paste that into the issue.

Made by [jordanengrashes-ux](https://github.com/jordanengrashes-ux).

## License

Copyright 2026 jordanengrashes-ux. All rights reserved. FAST CLIENT is free to download and use, but it is not open source, and the program may not be copied, changed or redistributed without permission. The full terms are in [LICENSE](LICENSE).

FAST CLIENT is not an official Minecraft product and is not approved by or associated with Mojang or Microsoft. The launcher's user interface is made with [Slint](https://slint.dev).
