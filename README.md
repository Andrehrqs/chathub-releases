# Nocturne

One window for room chats, tips and private messages. Free, runs on your own computer. An account is optional, for using the same data on several computers.

## Download (v1.7.0)

| Computer | Download |
|---|---|
| **Windows 10 / 11** (64-bit) | [Nocturne-Setup-1.7.0-x64.exe](https://github.com/Andrehrqs/chathub-releases/releases/download/v1.7.0/Nocturne-Setup-1.7.0-x64.exe) |
| **Mac – Apple Silicon** (M1–M4) | [Nocturne-1.7.0-arm64.tar.xz](https://github.com/Andrehrqs/chathub-releases/releases/download/v1.7.0/Nocturne-1.7.0-arm64.tar.xz) |
| **Mac – Intel** | [Nocturne-1.7.0-x64.tar.xz](https://github.com/Andrehrqs/chathub-releases/releases/download/v1.7.0/Nocturne-1.7.0-x64.tar.xz) |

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
Your data is stored on your computer.

### Account and sync (optional)

Want the same models, fans, notes and shift history on another computer? Create an account:

1. **Settings > Account & sync > Create account**: type your e-mail and a password (8+ characters).
2. On each other computer, install Nocturne and **Sign in** with the same e-mail and password.

Good to know:

- The first sign-in makes a backup of what is already on that computer, then uploads it.
- Logins to the sites, cookies and room links are **never** uploaded. Sign in to the sites on each computer.
- No internet? The app keeps working and syncs when the connection is back.
- **Not private:** the person who runs the account server (the admin) can see account data.
- Forgot your password? Ask the admin for a temporary password, then change it under **Settings > Account & sync**.

#### Two-step sign-in (recommended)

1. Install an authenticator app on your phone (Google Authenticator, Microsoft Authenticator, 1Password, Authy…).
2. **Settings > Account & sync > Two-step sign-in > Set up**, scan the QR code with the app.
3. Type the 6-digit code the app shows and press **Turn on**.

From then on, signing in asks for the current code from the app.


### Updates

Nocturne checks for updates by itself. When one is ready, an **Update** button appears at the top right.
Press it and the app updates and reopens. Your data and logins are kept.
