# Nocturne – install guide

Nocturne is free and not code-signed, so your computer will warn you the first time
you open it. That is expected. The steps below get past the warning safely.
Download only from the release page you were sent.

## Which file

| Computer | File |
|---|---|
| Windows 10 / 11 (64-bit) | `Nocturne-Setup-<version>-x64.exe` |
| Mac with Apple Silicon (M1–M4) | `Nocturne-<version>-arm64.tar.xz` |
| Mac with Intel | `Nocturne-<version>-x64.tar.xz` |

Not sure which Mac? Apple menu > **About This Mac**: "Chip: Apple M…" means Apple Silicon, "Processor: Intel" means Intel.

## Windows

1. Download the `.exe` and open it.
2. If a blue **"Windows protected your PC"** box appears (SmartScreen), click **More info**, then **Run anyway**.
3. Follow the installer (no administrator rights needed). It adds Nocturne to the Start menu and the desktop.
4. If your browser says the file "isn't commonly downloaded", choose **Keep** (Edge: **…** > **Keep** > **Show more** > **Keep anyway**).

## Mac

1. Download the `.tar.xz` file for your Mac and double-click it. Finder unpacks **Nocturne.app**.
2. Drag **Nocturne.app** into **Applications** (this matters for updates).
3. Open Applications, **right-click** (or Control-click) Nocturne > **Open** > **Open**.
4. On newer macOS versions, if there is no Open button: open **System Settings > Privacy & Security**, scroll down to the message about Nocturne and click **Open Anyway**, then confirm.
5. If macOS says the app **"is damaged and can't be opened"**, open **Terminal** and paste:

   ```
   xattr -cr /Applications/Nocturne.app
   ```

   (`xattr -dr com.apple.quarantine /Applications/Nocturne.app` also works.) Then open it again with a **right-click > Open**.

## First start

A short tutorial walks you through adding your model profile, logging in to the sites inside the app,
spending tiers and sounds. You can skip it and reopen it any time from **Settings > Help**.
Your data is stored on your computer.

## Account and sync (optional)

Want the same models, fans, notes and shift history on another computer? Create an account:

1. **Settings > Account & sync > Create account**: type your e-mail and a password (8+ characters).
2. On each other computer, install Nocturne and **Sign in** with the same e-mail and password.

Good to know:

- The first sign-in makes a backup of what is already on that computer, then uploads it.
- Logins to the sites, cookies and room links are **never** uploaded. Sign in to the sites on each computer.
- No internet? The app keeps working and syncs when the connection is back.
- **Not private:** the person who runs the account server (the admin) can see account data.
- Forgot your password? Ask the admin for a temporary password, then change it under **Settings > Account & sync**.

### Two-step sign-in (recommended)

1. Install an authenticator app on your phone (Google Authenticator, Microsoft Authenticator, 1Password, Authy…).
2. **Settings > Account & sync > Two-step sign-in > Set up**, scan the QR code with the app.
3. Type the 6-digit code the app shows and press **Turn on**.

From then on, signing in asks for the current code from the app.

## Updates

Nocturne checks for updates by itself. When one is ready, an **Update** button appears at the top right.
Press it and the app updates and reopens. Your data and logins are kept.


## Streamate from Nocturne (camera and audio)

You can start your Streamate stream from inside Nocturne. Nocturne does **not** use your
computer's built-in microphone. It looks for a virtual camera and a virtual audio device
that carry what OBS is sending:

- **Video:** start **OBS Virtual Camera** in OBS. Nocturne picks a device whose name
  matches OBS / Virtual Camera.
- **Audio (Windows):** install [VB-Cable](https://vb-audio.com/Cable/). In OBS, send the
  desktop/mic mix to the virtual cable: *Settings > Audio > Advanced* or a track / *Audio
  Monitoring* set to **Monitor and Output**, with the monitor device (or a Cable Input
  source) going to **CABLE Input**. In Streamate, the microphone should be **CABLE Output**
  (Nocturne selects it automatically when the name matches Cable / VB-Audio / virtual).
- **Audio (Mac):** install [BlackHole](https://existential.audio/blackhole/) (2ch is enough).
  In OBS, send the audio monitor / output to **BlackHole 2ch**. Nocturne selects BlackHole
  automatically.

If no such device is installed, Streamate's own device picker is used. Nocturne will not
silently fall back to the built-in mic or webcam.

The first time you go live, the operating system will ask you to allow camera and microphone
access for **Nocturne**. You must allow both (the "microphone" permission is what lets the
virtual cable through):

- **Windows:** *Settings > Privacy & security > Camera* and *Microphone*: allow Nocturne
  (or "desktop apps").
- **Mac:** *System Settings > Privacy & Security > Camera* and *Microphone*: turn Nocturne on.

Stripchat, Chaturbate and the live preview never receive the camera or microphone.

## macOS 11 Big Sur (legacy build)

The regular Mac build needs **macOS 13 Ventura** or later. If you are on **macOS 11 Big Sur**
(or 12 Monterey), download the **legacy** build instead:

| Computer | File |
|---|---|
| **Intel Mac on macOS 11 Big Sur** (including a Mid/Early 2015 MacBook Pro Retina on 11.7.9, the last Big Sur) | `Nocturne-1.11.0-legacy-mac-intel-Big-Sur-11.tar.xz` |
| Apple Silicon (M1) on macOS 11 Big Sur / 12 Monterey | `Nocturne-1.9.3-legacy-mac-arm64-Big-Sur-11.tar.xz` |

Install it the same way as the regular Mac build (unpack, drag to Applications, **right-click
> Open**). If macOS says the app is damaged, run `xattr -cr /Applications/Nocturne.app` in
Terminal, then right-click > Open again. It is the same app (same data, same logins, same
features and the same camera / microphone permission wording), built with Electron 37 — the
newest engine that still officially supports macOS 11.

The legacy build has its own update feed. It will **not** auto-update to the regular
macOS 13+ build (that would not run on Big Sur). Regular Nocturne installs keep using the
normal update feed and are not affected.


## Nocturne Streamer (macOS 11 Big Sur, Intel)

Nocturne Streamer is a separate, read-only app. It shows a live view of the rooms
and a large TYPING banner when the main app is typing, sent over the same Synced
account. It never opens a cam site and never sees what is being typed.

| Computer | File |
|---|---|
| **Intel Mac on macOS 11 Big Sur** (including a Mid/Early 2015 MacBook Pro Retina on 11.7.9) | `Nocturne-Streamer-1.3.2-legacy-mac-intel-Big-Sur-11.tar.xz` |

Install it the same way as the regular Mac build (unpack, drag to Applications, **right-click
> Open**). If macOS says the app is damaged, run `xattr -cr "/Applications/Nocturne Streamer.app"`
in Terminal, then right-click > Open again.

It has its own update feed (`latest-streamer-legacy.json`). It will not replace the main
Nocturne app, and the main app will not be offered this package.
