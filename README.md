# Nocturne

One window for room chats, tips and private messages. Free, runs on your own computer. An account is optional, for using the same data on several computers.

## Download (v1.8.5)

| Computer | Download |
|---|---|
| **Windows 10 / 11** (64-bit) | [Nocturne-Setup-1.8.5-x64.exe](https://github.com/Andrehrqs/chathub-releases/releases/download/v1.8.5/Nocturne-Setup-1.8.5-x64.exe) |
| **Mac – Apple Silicon** (M1–M4), macOS 13+ | [Nocturne-1.8.5-arm64.tar.xz](https://github.com/Andrehrqs/chathub-releases/releases/download/v1.8.5/Nocturne-1.8.5-arm64.tar.xz) |
| **Mac – Intel**, macOS 13+ | [Nocturne-1.8.5-x64.tar.xz](https://github.com/Andrehrqs/chathub-releases/releases/download/v1.8.5/Nocturne-1.8.5-x64.tar.xz) |
| **Intel Mac on macOS 11 Big Sur** (including an Early 2015 MacBook Pro Retina on 11.7.9) | [Nocturne-1.8.5-legacy-mac-intel-Big-Sur-11.tar.xz](https://github.com/Andrehrqs/chathub-releases/releases/download/v1.8.5/Nocturne-1.8.5-legacy-mac-intel-Big-Sur-11.tar.xz) |

All versions: [Releases](https://github.com/Andrehrqs/chathub-releases/releases). After installing, the app updates itself. The Big Sur build has its own update feed, so a regular macOS 13+ install will not be offered the legacy package (and the other way around).

## What's new in 1.8.5

- **Chat reader**: the app only pauses on a **visible, blocking** verification page. A hidden or inactive captcha widget on a room no longer stops chat. After the check is cleared, reading continues. On Stripchat, chat attaches to the real room messages (also when the chat is folded). The status line says what the reader is waiting for. The browser identity matches your operating system, and Chromium's own client hints are left alone.
- **Live preview on the Unified tab**, above the combined chat (the sidebar stays on the right). Same **Normal / Big / Full screen** sizes as in Rooms. The Rooms preview and the Preview tab are unchanged.
- **Streamate camera and microphone**, from Nocturne only on the Streamate tab. Nocturne prefers **OBS Virtual Camera** and a virtual audio device (**VB-Cable / CABLE Output** on Windows, **BlackHole** on Mac) so your built-in microphone and webcam are not chosen silently. If those virtual devices are not installed, Streamate's own picker is used. Stripchat, Chaturbate and the live preview never get the camera or microphone. See the install guide for OBS setup and the Windows / Mac permission steps.
- **macOS 11 Big Sur (Intel)** can use a **legacy** build of the same app, built with Electron 37 (the newest engine that still officially supports macOS 11). File: `Nocturne-1.8.5-legacy-mac-intel-Big-Sur-11.tar.xz`. It has its own update feed so regular users stay on the macOS 13+ build.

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

## Install guide

See [INSTALL.md](INSTALL.md) in this repository (also attached to the release) for Windows SmartScreen, Mac Gatekeeper (`xattr -cr` or a right-click > Open), Streamate camera and OBS / VB-Cable / BlackHole setup, and the Big Sur Intel legacy build.
