# Nocturne

One window for room chats, tips and private messages. Free, runs on your own computer, no account.

## Download (v1.6.0)

| Computer | Download |
|---|---|
| **Windows 10 / 11** (64-bit) | [Nocturne-Setup-1.6.0-x64.exe](https://github.com/Andrehrqs/chathub-releases/releases/download/v1.6.0/Nocturne-Setup-1.6.0-x64.exe) |
| **Mac – Apple Silicon** (M1–M4) | [Nocturne-1.6.0-arm64.tar.xz](https://github.com/Andrehrqs/chathub-releases/releases/download/v1.6.0/Nocturne-1.6.0-arm64.tar.xz) |
| **Mac – Intel** | [Nocturne-1.6.0-x64.tar.xz](https://github.com/Andrehrqs/chathub-releases/releases/download/v1.6.0/Nocturne-1.6.0-x64.tar.xz) |

All versions: [Releases](https://github.com/Andrehrqs/chathub-releases/releases). After installing, the app updates itself.

## Install guide

Nocturne is free and not code-signed, so your computer warns you the first time you open it. That is expected.
Download only from the release page you were sent.

### Which file

| Computer | File |
|---|---|
| Windows 10 / 11 (64-bit) | `Nocturne-Setup-<version>-x64.exe` |
| Mac with Apple Silicon (M1–M4) | `Nocturne-<version>-arm64.tar.xz` |
| Mac with Intel | `Nocturne-<version>-x64.tar.xz` |

Not sure which Mac? Apple menu > **About This Mac**: "Chip: Apple M…" means Apple Silicon, "Processor: Intel" means Intel.

### Windows

1. Download the `.exe` and open it.
2. If a blue **"Windows protected your PC"** box appears (SmartScreen), click **More info**, then **Run anyway**.
3. Follow the installer (no administrator rights needed). It adds Nocturne to the Start menu and the desktop.
4. If your browser says the file "isn't commonly downloaded", choose **Keep** (Edge: **…** > **Keep** > **Show more** > **Keep anyway**).

### Mac

1. Download the `.tar.xz` file for your Mac and double-click it. Finder unpacks **Nocturne.app**.
2. Drag **Nocturne.app** into **Applications** (this matters for updates).
3. Open Applications, **right-click** (or Control-click) Nocturne > **Open** > **Open**.
4. On newer macOS versions, if there is no Open button: open **System Settings > Privacy & Security**, scroll down to the message about Nocturne and click **Open Anyway**, then confirm.
5. If macOS says the app **"is damaged and can't be opened"**, open **Terminal** and paste:

   ```
   xattr -dr com.apple.quarantine /Applications/Nocturne.app
   ```

   Then open it again.

### First start

A short tutorial walks you through adding your model profile, logging in to the sites inside the app,
spending tiers and sounds. You can skip it and reopen it any time from **Settings > Help**.
Everything is stored only on your computer.

### Updates

Nocturne checks for updates by itself. When one is ready, an **Update** button appears at the top right.
Press it and the app updates and reopens. Your data and logins are kept.
