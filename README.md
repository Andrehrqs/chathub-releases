# Nocturne

One window for room chats, tips and private messages. Free, runs on your own computer. An account is optional, for using the same data on several computers.

## Download (v1.8.4)

| Computer | Download |
|---|---|
| **Windows 10 / 11** (64-bit) | [Nocturne-Setup-1.8.4-x64.exe](https://github.com/Andrehrqs/chathub-releases/releases/download/v1.8.4/Nocturne-Setup-1.8.4-x64.exe) |
| **Mac – Apple Silicon** (M1–M4) | [Nocturne-1.8.4-arm64.tar.xz](https://github.com/Andrehrqs/chathub-releases/releases/download/v1.8.4/Nocturne-1.8.4-arm64.tar.xz) |
| **Mac – Intel** | [Nocturne-1.8.4-x64.tar.xz](https://github.com/Andrehrqs/chathub-releases/releases/download/v1.8.4/Nocturne-1.8.4-x64.tar.xz) |

All versions: [Releases](https://github.com/Andrehrqs/chathub-releases/releases). After installing, the app updates itself.

## What's new in 1.8.4

- **Exclusive private requests pop up in the middle of the screen again** (as in 1.6.0), now bigger, with the glowing edge and the style of your look. Normal private requests stay at the top left.

## What's new in 1.8.3

- **Live preview inside Rooms**, above the sites and next to the shared chat, so you can watch and chat at the same time. Buttons switch between **Normal**, **Big** and **Full screen**, and between one site or **all sites side by side**. 📺 in the Rooms bar shows or hides it. The Preview tab is still there.
- **Photo posts (Tools › Photo posts)**: add photos to Nocturne (drag them in or pick them). **1 photo** makes a Stripchat **Feed post**; **2 or more** make a Stripchat **photo album** on your profile. On Chaturbate it is always a **photo set** (Chaturbate has no single-photo post). Optional caption and album name; templates can be used as captions. Nocturne opens the page in your logged-in session and fills it in; **you check who can see it and press the final Post / Upload yourself.** A reminder asks you to confirm nothing Throne-tier goes on a free page. Photos stay on this computer (never synced).
- **Private popups**: bigger, at the **top left** (exclusive requests: in the middle since 1.8.4), with a **glowing edge**. Each look has its own style: Nocturne moonlit violet, Neon pink/cyan tube, Glass frosted pane, Arcade pixel frame, Casino gold marquee lights.
- **Streamate “Private started”**: Streamate privates start without a request, so there is no Accept / Decline. A popup tells you it started, the other rooms do what you chose (stay public, go away/BRB or go offline), and they go back to public by themselves when the private ends. **Back to public now** is on the popup.
- **Every look has its own sounds** (popups and tips). New sound sets for Neon, Glass and Arcade. The sound setting **Match the look** (the new default) follows the look you pick; you can still choose a fixed set. Volume and mute work as before.

## What's new in 1.8.2 (hotfix)

- **Each site tab shows only its own site.** Fixes the Streamate page showing on the Chaturbate tab, and Streamate showing behind Tools and other screens. Hidden sites stay logged in and keep reading chat as before.

## What's new in 1.8.1

- **Fits small screens** (MacBook 1280×800 and smaller): tabs that don't fit go into a **More ▾** menu, and the tab bar can also scroll sideways.
- **Settings is always one click away**: the ⚙ button at the top right, or **⌘, / Ctrl+,**. Settings has a section list on the left; click a section to jump to it.
- **Zoom**: **⌘ + / ⌘ − / ⌘ 0** (Windows: Ctrl). The app remembers your zoom.
- Rooms, Stats, Tools, Test and Admin screens shrink to fit the window.

## What's new in 1.8.0

- **Nocturne look and sounds**: a new dark theme and its own sound set, used by default on new installs.
- **Rooms screen**: all sites side by side with the shared chat next to them. Each site has Live / Away / Back / Off buttons, plus **All live** and **All offline**.
- **Accept or decline privates from the popup**: private and exclusive requests show **Accept** and **Decline**. You also pick what the other rooms do (stay public, go offline, or go away/BRB) and can save that as the default. Nothing is ever accepted unless you click. When the private ends, the other rooms go back to public by themselves.
- **Auto poster**: templates and a schedule for the Chaturbate bio, the Stripchat profile, the offline status / next show, and the Stripchat feed. It fills in the text in your logged-in page and you press Save / Post yourself. It can also run when you go live and when the shift ends.
- **Telegram tab** (optional, per model): Telegram Web inside the app with alerts for new fan messages. It never sends anything, and the login stays on this computer only (never synced).
- **Stripchat friend requests** (Tools): sends friend requests to people in your room at a slow, random pace, using Stripchat's own Add friend button. It skips existing friends, people already asked, a never-add list and you. It has a log, Start/Stop and a test mode, and stops by itself if Stripchat shows a captcha or a limit message. It never sends messages.
- **Tip menu items** shown next to the tip amount.
- **Desktop notifications** for privates, exclusives and private messages while the app is in the background. Click one to jump to the right tab.
- **Live studio view** for the admin: who is live now, shift length and earnings so far.
- **Live preview, rebuilt**: shows what viewers actually see, per site or all side by side, muted by default.

## Live preview from a blocked country (free, no VPN on your computer)

If your room is blocked in your country, the viewer preview cannot load from there. Nocturne can send **only the preview window** through a proxy. Your broadcast and your logged-in site tabs never use it, and your geo-block settings stay unchanged.

Free setup (about 20 minutes, once):

1. Create a free **Oracle Cloud** account (cloud.oracle.com, "Start for free"). It asks for a card to check your identity, but the Always Free tier costs nothing. Choose a home region outside the blocked countries, e.g. **Germany Central (Frankfurt)** or **Netherlands Northwest (Amsterdam)**.
2. Create a compute instance with an **Always Free** shape (VM.Standard.E2.1.Micro or Ampere A1) and Ubuntu. Download the SSH key it offers and note its public IP address.
3. On the Mac, open **Terminal** and run (replace the key path and IP; leave the window open while you work):

   ```
   chmod 600 ~/Downloads/ssh-key.key
   ssh -i ~/Downloads/ssh-key.key -N -D 1080 ubuntu@YOUR.VM.IP
   ```

   On Windows, run the same command in PowerShell.
4. In Nocturne go to **Tools > Viewer preview proxy**, paste `socks5://127.0.0.1:1080` and press **Save & test**. It should show the VM's country (e.g. DE).
5. Open **Preview** and choose **Viewer page**.

Stop the Terminal command (Ctrl+C) or press **Remove** in Tools to turn the proxy off. The free tier includes 10 TB of traffic a month, far more than a preview needs. Oracle may reclaim an Always Free machine that sits almost unused for 7 days; if that happens, create it again.
An HTTP proxy with a username and password also works (`http://user:pass@host:port`). SOCKS proxies with a password do not (the browser engine does not support them), which is why the SSH tunnel has none.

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

A short tutorial walks you through adding your model profile and logging in to the sites inside the app.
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
