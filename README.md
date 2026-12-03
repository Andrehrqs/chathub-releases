# Nocturne

One window for room chats, tips and private messages. Free, runs on your own computer. An account is optional, for using the same data on several computers.

## Download (v1.12.3)

| Computer | Download |
|---|---|
| **Windows 10 / 11** (64-bit) | [Nocturne-Setup-1.12.3-x64.exe](https://github.com/Andrehrqs/chathub-releases/releases/download/v1.12.3/Nocturne-Setup-1.12.3-x64.exe) |
| **Mac – Apple Silicon** (M1–M4), macOS 13+ | [Nocturne-1.12.3-arm64.tar.xz](https://github.com/Andrehrqs/chathub-releases/releases/download/v1.12.3/Nocturne-1.12.3-arm64.tar.xz) |
| **Mac – Intel**, macOS 13+ | [Nocturne-1.12.3-x64.tar.xz](https://github.com/Andrehrqs/chathub-releases/releases/download/v1.12.3/Nocturne-1.12.3-x64.tar.xz) |
| **Intel Mac on macOS 11 Big Sur** (including an Early 2015 MacBook Pro Retina on 11.7.9) | [Nocturne-1.12.3-legacy-mac-intel-Big-Sur-11.tar.xz](https://github.com/Andrehrqs/chathub-releases/releases/download/v1.12.3/Nocturne-1.12.3-legacy-mac-intel-Big-Sur-11.tar.xz) |
| **Nocturne Streamer** (Intel Mac on macOS 11 Big Sur, including an Early 2015 MacBook Pro Retina on 11.7.9) | [Nocturne-Streamer-1.5.0-legacy-mac-intel-Big-Sur-11.tar.xz](https://github.com/Andrehrqs/chathub-releases/releases/download/vstreamer-1.5.0/Nocturne-Streamer-1.5.0-legacy-mac-intel-Big-Sur-11.tar.xz) |

All versions: [Releases](https://github.com/Andrehrqs/chathub-releases/releases). After installing, the main app updates itself. The Big Sur build has its own update feed, so a regular macOS 13+ install will not be offered the legacy package (and the other way around). Nocturne Streamer is a separate app with its own feed.

## What's new in 1.12.3

- Sending a private message from Nocturne is more reliable on Stripchat, Chaturbate and Streamate. The text is typed into the site's real compose box (on Stripchat, `.content-controls-anchor` / ChatInput or the in-room Private tab) and the site's own Send control is used, only when you press Send. Nothing is sent on its own.
- If a step fails (conversation not opened, message box not found, the site did not keep the text, Send not found or the message did not go out), a clear error is shown with the reason.
- **Copy PM send debug** in the site menu (⋯) records which step ran (found the input? typed? Send clicked? echo seen?) without including message text, so one paste is enough to fix the next miss.
- If an installed copy is still on 1.12.2, it should offer this update on its own.

## What's new in 1.12.2

- **New PM** in the Private pane: type or pick a username (people in the room, recent chat, fans, and existing conversations) and a site (Stripchat and Chaturbate equally; Streamate uses the same open path). The app opens or starts that conversation in the background and focuses the compose box. The **PM** buttons on chat lines and names do the same, without you having to touch the site window. You write the message and press Send yourself. Nothing is sent on its own. If the site refuses, a clear error is shown.
- Chaturbate's open conversation view is read when it is already open, using `data-testid` names such as `messageList`, message bubbles and the composer. **Copy PM debug** lists those testid names (no message text). Selectors stay tolerant until a live dump with a conversation open can confirm the exact layout.
- New incoming private threads can be opened quietly in the background, one at a time and slowly (about 12 seconds apart), so the full history can be read. This does not steal the compose box and never sends a message. It is only used on the signed-in studio account.
- If an installed copy is still on 1.12.1, it should offer this update on its own.

## What's new in 1.12.1

- The number of people in the room is shown in the Show Floor top bar and in show stats, per site, and it is sent to Nocturne Streamer 1.5.0. Counts are read from the page (for example "41 viewers" or "1.2k watching", a labelled counter, or a count in the page's own data). Classic HUD still shows them too. Older Streamer 1.4.0 keeps working with this app: it simply ignores the new count field.
- **Copy viewers debug** in the site menu (⋯) dumps how the count was read (selectors and structure only; page text is replaced by length).
- Stripchat private messages: the in-page messenger window (`.messenger-chat`) and the in-room Private tab are read when they are already open. The fan's name comes from the chat header, incoming and own bubbles are told apart, and date separators are skipped. You type and press Send in Nocturne yourself; nothing is sent on its own. If the usual thread list is not recognised, an open conversation is still read from a compose box and message bubbles. **Copy reader debug** and **Copy PM debug** list each matched PM panel's tag, class, role and child structure (no message text). Header menus and notification popovers are ignored. Chaturbate's inbox (`data-testid="inbox"` / `threadListScrollable`) is read the same way: sender, unread badge and latest line appear in the Private pane even if no conversation is open. **Copy PM debug** lists thread-list row structure and messaging `data-testid` names (no message text). The reader may also pick up private messages from the page's own data when that is available; it never sends cookies or tokens.

## What's new in 1.12.0

- A **PM** button is on public chat lines (and on a username, the People in the room list, arrivals, and the fan card). After you click it, the app opens that person's private conversation on Stripchat, Chaturbate or Streamate, and focuses the compose box, labelled **PM to &lt;user&gt; on &lt;site&gt;**. You write the message and press Send yourself. Nothing is opened or sent on its own. If the site thread cannot be opened, an error is shown and you can use the full site tab.
- A stored Chaturbate **find** thread left over from 1.11.2 is removed when the app loads, along with any saved private lines that are room notices, joins, leaves or subject changes. Real conversations are kept. **Delete thread** in the Private pane removes a thread from the app (not from the site).
- If an installed copy is still on 1.11.3, it should offer this update on its own.

## What's new in 1.11.3

- Chaturbate room notices are no longer filed as private messages, and they no longer create a PM thread named **find** (that name was taken from the site's Find control). Notices stay in public chat as quiet system lines, or are ignored.
- The private-message reader is stricter about not treating the public chat as a PM thread. Stripchat PMs that 1.11.2 still missed need a look at the live page: in the site menu (⋯) use **Copy PM debug** and paste that text so the messenger layout can be matched. The dump lists tags, classes and data attributes only; message text is replaced by length.
- If an installed copy is still on 1.11.2, it should offer this update on its own.

## What's new in 1.11.2

- Private messages show up again, including on Stripchat and Chaturbate (and Streamate). The reader now finds more inbox and in-room Private layouts, still reads only a thread that is already open, and keeps working on a Messages / inbox page. Recent messages from an already-open thread are included in the live-view snapshot, so they can appear on Streamer without each old line being treated as a new alert.
- Emojis and custom emotes in public chat and in private messages are kept: image alt text, `:shortcode:` names, and normal emoji characters (including combined ones). They were being dropped when the reader stripped images and icons, or when it only copied plain text.
- The reader debug text now includes PM counts (panels, threads, the open thread, and messages read), so you can see whether the app is finding private messages.
- If an installed copy is still on 1.11.1, it should offer this update on its own.

## What's new in 1.11.1

- Joins are no longer counted as tips. When someone enters the room, that line stays a quiet join in the feed. It does not add to tokens received, the show total, pace, time since the last tip, the whale card, the after-show recap, or tip alerts on the live view.
- Real tips still count as before, including 1-token tips and amounts written with a comma (for example 1,000).

## What's new in 1.11.0

- Three new looks: **Velvet Lounge** (plush gold, rounded lounge frame), **Rainy Window** (cool glass, a soft pane around the chat), and **Retro Terminal** (phosphor type, a light CRT frame). Each one has its own fonts, colours, mid-screen card entrance, celebration and sound pack. The looks can change the chrome around Show Floor; they do not hide the activity rail, the private-message side panel, mid-screen cards, or the camera preview rules.
- **Spacing** can be Compact, Normal or Roomy. This only tightens or loosens padding and type in the chrome. Cues, the TYPING banner and mid-screen cards stay the same size.
- **Make a custom look** in Settings (and in Streamer's Looks): pick a name, a base look, colours, corner roundness and a frame. The look is saved only if text and muted text meet a 4.5:1 contrast against the background (up to eight custom looks). Custom looks stay on the computer they were made on; they are not sent over the live-view relay.
- **Mood glow** is a soft edge light that warms as tips pick up (quiet, warm, hot, peak) and fades when it is quiet. It can be turned off, and it stays off when Reduce Motion is on. Short tip-edge flashes still play as before.
- Sudoku in Streamer follows every new look, including custom ones: large clear digits, given versus entered colours kept distinct, and contrast at or above 4.5:1.

## What's new in Streamer 1.5.0

- A small, dark viewer count (for example `SC 41 · CB 22`) sits in the top bar next to the connection state when the main app can read a count. It stays under typying, cues and mid-screen cards. Streamer 1.4.0 still works with the new main app and simply does not show the counts.

## What's new in Streamer 1.4.0

- Live preview can now use a **VDO.Ninja view link**. In Looks, pick that source, paste a full `https://vdo.ninja/?view=…` link (or another host you confirm you trust), and turn the preview on. The same small window still moves, resizes and hides, stays under typying, cues, mid-screen cards, the private bar and the connection pill, and is muted unless you turn sound on.
- The link is saved only on this computer. It is never sent over the live-view relay. The preview adds low-bandwidth options on its own when the service supports them, and shows a calm No signal message with a retry if the picture is missing.
- The older **Studio PC on this network** preview is still there if you want it. Lock, Sudoku and the rest of Streamer are unchanged. The main Nocturne app is **1.12.0**.

## What's new in Streamer 1.3.2

- While Lock is on, a small **Unlock** button stays in the top-right corner, above typying, cues and mid-screen cards. Hold it for about 2 seconds to leave Lock (or press Control-Option-Shift-L). A short click does nothing, so it is hard to turn off by accident.
- **Check for updates** in the top bar now runs the check there and shows the result inline (Checking…, Up to date vX, Update ready with Update now, or Download failed with Retry). It no longer opens Looks. Looks still has its own copy of the control. The main Nocturne app is still **1.11.0**.

## What's new in Streamer 1.3.1

- The Streamer window now stays **on top** by default, including for existing installs, using the strongest macOS window level, and it can appear on every workspace and over full-screen apps. It puts itself back if it is buried, after a display change, or after the computer wakes. You can still turn "On top" off after this version, and that choice is kept.
- Optional **Lock** covers the screen (and the dock and menu bar on a Mac when the system allows it, including Big Sur). It cannot be left with Escape or Full screen. Leave it with **Control-Option-Shift-L**. Sudoku and the live preview keep working and do not grab the keyboard when the window re-asserts itself.
- The top bar shows the app version, with a visible **Check for updates** / **Update now** control (also under Looks). It uses the Streamer feed, shows the current version and status, and installs then reopens. The main Nocturne app is still **1.11.0**.

## What's new in Streamer 1.3.0

- Streamer now offers the same three new looks, the Compact / Normal / Roomy spacing choice, mood glow, and a custom-look maker. Sudoku stays readable on every look.
- Live preview from Streamer 1.2.0 is unchanged.

## What's new in Streamer 1.2.0

- **Live preview** of the show as it leaves the studio PC, in a small window on Nocturne Streamer. The PC runs a free local relay (MediaMTX); the Mac plays it over this network only, never over the internet. The window can be moved, resized or hidden, and it stays under the connection pill, the IN PRIVATE bar, TYPING, cues and mid-screen cards.
- If the PC is off or the relay is unreachable, the window stays calm and says **No signal**, then retries by itself. The rest of the app keeps working. Looks has a toggle and a field for the PC's address on this network (or Find on this network).
- A short setup checklist and a ready config for the PC are in the release (and inside the app pack, under `streamer-preview`). Do not point the usual OBS Stream button at the relay, or the public show will stop going to viewers; the checklist covers a second output instead.
- The main Nocturne app at that release was still **1.10.0**. That was a Streamer-only release.

## What's new in 1.10.0

- **Show Floor** is the new default Show-mode layout: quieter chrome, one money figure plus an hourly rate in the top bar, and a **pace** readout (tips per hour and time since the last tip). The duplicate session total is gone.
- Tips, joins and new private messages go to a reserved **activity rail** instead of a toast pile. Mid-screen cards (exclusive / private requests and big tips) remain the only overlay; the rail pauses while a card is up.
- The floating camera preview is a small picture-in-picture whose size and position are remembered, and it is kept below the tab bar so it cannot cover the tabs.
- One public Send button and a one-row reply dock. Private messages stay on the side, with a compact name-chip conversation list and a larger thread, plus their own reply box.
- Spender / whale marks show once per person in the current view. Join notices are shorter. The mid-feed hover island is retired; actions are on right-click or the selected row.
- Rooms at 1280×800 can be resized with a splitter (the width is remembered). Settings are grouped and searchable.
- **⌘K** opens a command menu: Check spent, focus, tabs, quick replies, Classic toggle, start/end show, and cues.
- **Cues** — a strip of short messages (say thanks to a name, go private, slow down, plus custom text) appear as a large, clear card on Nocturne Streamer and auto-dismiss. Relayed over the existing live-view channel, with no platform names, drafts, or secrets. Fan notes are never sent.
- When a big spender joins, a small **whale card** in the rail shows last tips and fan tier **only from verified data** (this app’s tip records or a successful spent lookup). Anything unverifiable is omitted; old notes are never used as proof of spend.
- Short **pinned fan notes** appear next to messages. They are stored with the profile (and sync, if it is on) and are never relayed to the streamer screen.
- **End show** recap now also lists earnings, top tippers, and fans who asked questions.
- **Nocturne Streamer 1.1.0** displays those cues (auto-dismiss after a few seconds, and they clear if the main app goes offline). The persistent **IN PRIVATE** view from 1.0.2 is unchanged. A themed **Sudoku** is in the top bar (or Alt+S) for a short break: three difficulties, notes, hints and a timer, generated on the computer with no network. It never covers TYPING, cues, mid-cards, the private bar or the connection pill, and it hides itself when a private show starts or a cue arrives. The board follows the current look, with a small studio flourish (paws in Cat Nap, snow in Christmas) and that look's sound pack on a correct digit and on a finish.

## What's new in 1.9.5

- **Nocturne Streamer 1.0.2** now stays with you during a private show. A clear **IN PRIVATE** bar appears at the top (with the other person’s username, never a platform name), and the screen shows **only the messages from that private** — including your own. Public chat and the private-messages list are hidden until the show ends, then the usual split view comes back on its own.
- Typing during a private show still raises a plain **TYPING** banner (no “to …” subtitle) and highlights that private feed. Tips still pop up with both the token amount and the US-dollar price (for example **300 tokens · $15.00**).
- The main app’s live-view relay now also sends whether a private show is on, and keeps that state renewed on the heartbeat, still with no drafts, cookies, typed text, or secrets. If the end event is missed or the main app goes offline, Streamer leaves the private view automatically so it cannot get stuck.

## What's new in 1.9.3

- **Nocturne Streamer**, a separate, lightweight, read-only app for a second computer signed into the same Synced account. It shows a clean unified view of the rooms, highlights the room that is being typed in, and puts up a large pulsing **TYPING** banner (the words being typed are never sent). Tip cards, exclusive / private cards, celebrations, themes and sound packs match 1.9.2. There is no private-messages pane, no accept / decline, and no cam-site login. Esc dismisses a card.
- **Live view relay** in the main app: an opt-in toggle under Settings (turns on by itself the first time a Streamer app connects; you can turn it off). The main app sends a minimal live feed over the Synced account — chat lines, alerts and typing room only. No drafts, no private messages, no passwords, no cookies.
- The Streamer window can be full screen or always on top. It has its own installer and update feed, so existing Nocturne installs keep updating as before.
- **macOS 11 Big Sur (Intel)** still has a **legacy** build of the main app, built with Electron 37. File: `Nocturne-1.9.3-legacy-mac-intel-Big-Sur-11.tar.xz`. Nocturne Streamer for the same computers is `Nocturne-Streamer-1.0.0-legacy-mac-intel-Big-Sur-11.tar.xz`.

## What's new in 1.9.2

- **Each look is now its own product**, not just a recolour. Fonts, shapes, token badges, edge glow, mid-screen request cards, celebrations and sound packs are unique to each theme. Two new looks: **Christmas** (warm yule palette, quiet garland, sleigh-bell pack) and **Cat Nap** (soft peach palette, optional wandering cats along the right-hand edge — turn them off or change the count in Settings).
- **Sound packs no longer sound alike.** Every theme has a full, distinct set (private-message ping through whale tip, plus exclusive, private and mention). You can keep **Match the look**, pick a pack independently, or assign your own audio file per event. Volume still has a little playback variation so repeats do not feel identical.
- **The Show-mode top accept bar is gone.** Exclusive requests, private-show requests and big tips appear as a **mid-screen card** (accept / decline, countdown, amount, user and site) that stays clear of the reply box and the side private-messages pane. Cards are queued. Enter accepts and Escape dismisses (both can be turned off in Settings).
- **Celebrations are unique per look** (sakura petals, casino reels, arcade pixel burst, a biolume whale, a Christmas sleigh fly-by, and so on). Big tips show the mid-screen card *and* the celebration. Exclusive and private requests use the card only — they no longer fill the screen with the tip animation. Epic and whale tips last longer and can add a short camera shake; Reduce Motion still falls back to a banner.
- **macOS 11 Big Sur (Intel)** still has a **legacy** build of the same app, built with Electron 37. File: `Nocturne-1.9.2-legacy-mac-intel-Big-Sur-11.tar.xz`.

## What's new in 1.9.1

- **Themes stay put**: a look no longer snaps back to Nocturne when settings sync from another computer. Each setting now keeps its own timestamp. Classic layout and the streamer TYPING overlay stay on the computer where you set them.
- **Theme polish**: helper text meets WCAG AA contrast (4.5:1) on every look. Neon Send uses dark type on the pink button. The Show-mode reply dock stays on screen when the chat is long. Incoming request cards sit above the dock so they no longer cover Send. Celebrations sit in the middle of the screen, above the camera and chat.
- **New sound packs**: every look has its own synthesised stereo pack (a shared motif that grows from a short private-message ping into longer big, epic and whale phrases). Exclusive requests have a distinct siren-fanfare, not a tip shower. Volume is per category, with a little playback variation so repeats do not feel identical.
- **Celebrations** for big and epic tips, and for exclusive requests: a full-screen, click-through animation that auto-dismisses after a few seconds, queued so they do not overlap, and a banner-only mode when Reduce Motion is on. Exclusive uses a slow gold edge pulse, not confetti. Settings has a toggle, intensity, and test buttons.
- **Show-mode private-message box** at the bottom of the side panel. Enter sends, Shift+Enter starts a new line, using the same send path as before. The thread header keeps **Check spent** and **Profile**; hover a name for fan peek. Quick replies insert into the box you are focused in. Keys 1–9 still only fire when you are not typing in a box.
- **Live TYPING signal** between computers that share the same Synced account. The word is **TYPING**. Turn the overlay on only on the streamer screen (Settings), not on the computer you type on. Place the overlay on the streamer's monitor, not inside the OBS capture, if you do not want it in the stream. Content protection is on by default. No message text is sent.
- **macOS 11 Big Sur (Intel)** still has a **legacy** build of the same app, built with Electron 37. File: `Nocturne-1.9.1-legacy-mac-intel-Big-Sur-11.tar.xz`.

## What's new in 1.9.0

- **Show mode** (the new default): during a show the main screen is only the combined chat (left), private messages (right), the floating camera preview, and a slim top bar (live state, total, last tip, start/stop show). Stats, earnings, tools, the fans tracker, templates, per-site status cards and the rest live under **More**, or in a side drawer. **Classic layout** (Settings, off by default) or **⌘⇧A** brings back the full 1.8.6 interface. Nothing is removed.
- **One alert bar** in Show mode: a thin top line for what needs you now (private or exclusive request, private started, big tip) with one action button (Accept, Back to public, or OK). Regular PMs stay in the always-visible private-messages pane. Classic layout still uses the existing popups.
- **Fan peek**: hover a username for a small card with total tips, last tip and notes from the fan tracker. Unknown fans are marked clearly.
- **Spent lookup**: right-click a username or use **Check spent** on the fan card to ask **Models Helper Bot** (`@models_helper_app`) how much that name has tipped on Chaturbate and Stripchat. This uses a **separate Telegram sign-in** (not your model's Telegram tab). Nocturne only opens that bot and only sends the username. Results are shown as bot-reported totals with the time they were checked. If the bot is down, the card says **Unknown (bot did not answer)** and keeps the last good value; you can Retry, and it also retries once after a minute. Lookups are limited to about 3 per minute, cached for 24 hours, and never run in bulk. “Check new fans when they tip” is off by default.
- **Per-site colour stripe** on each chat message in Show mode (Classic still uses the site chips).
- **Focus switch** (⌘⇧F in Show mode): dims everything except the site you are answering. Classic keeps the older chrome-hiding focus mode.
- **Quick replies on keys 1–9** when you are not typing (⌥1–⌥9 still work). They still only insert text, never send.
- **Faster and lighter**: the chat feed is batched and capped, hidden site tabs do less work, and background pages are throttled. Everything from 1.8.6 still works, including the floating Unified preview, Streamate camera/mic grants, notices, and the Big Sur legacy build.
- **Five new looks**, each with its own palette, fonts, shape, tip animation, alert-bar accent and sound pack: **Sakura Dusk**, **Sunset Drive**, **Abyss**, **After Hours**, and **High Latitude**. Motion stays cheap and respects Reduce Motion. The original looks are unchanged.
- **macOS 11 Big Sur (Intel)** still has a **legacy** build of the same app, built with Electron 37. File: `Nocturne-1.9.0-legacy-mac-intel-Big-Sur-11.tar.xz`.

## What's new in 1.8.6

- **Site notices in the feed**: Chaturbate room subject, rules and apps, Stripchat /help and similar site info still appear in the Unified and Rooms chat, but as dimmed italic **NOTICE** rows (no username). They are not counted as messages, tips or fan activity, and they do not trigger notifications or the unread pill. Settings has a **Show site notices** toggle (on by default).
- **Clearer empty-chat status**: when a room is connected but no real chat or tip has been seen yet, the status is **Connected – no messages yet** (instead of “Watching chat”). The compact Unified status line no longer shows the room subject.
- **Floating Unified camera preview**: on the Unified tab the live preview is a floating panel again. Drag it by the header, resize from the edges or corners, use **Normal / Big / Full screen**, close or minimize it. Position and size are remembered per model and stay inside the window. An overlay shield is used while dragging or resizing so site pages cannot swallow the mouse. The preview no longer pushes the chat or sidebar around. Rooms still uses the in-flow preview.
- **Guest Viewer page preview removed**: the Model / Viewer switch, the Tools preview-proxy card, and the guest viewer session are gone. Only the Model page preview (the player inside the logged-in site tab) remains. A stored viewer-proxy setting is dropped on upgrade and from settings backups.
- **Reader debug**: copy a short reader-status report from the site ⋯ menu or from Settings, to help see which chat root the reader is attached to.
- **Streamate camera and microphone** is unchanged from 1.8.5.
- **macOS 11 Big Sur (Intel)** still has a **legacy** build of the same app, built with Electron 37 (the newest engine that still officially supports macOS 11). File: `Nocturne-1.8.6-legacy-mac-intel-Big-Sur-11.tar.xz`. It has its own update feed so regular users stay on the macOS 13+ build.

## What's new in 1.8.5

- **Chat reader**: the app only pauses on a **visible, blocking** verification page. A hidden or inactive captcha widget on a room no longer stops chat. After the check is cleared, reading continues. On Stripchat, chat attaches to the real room messages (also when the chat is folded). The status line says what the reader is waiting for. The browser identity matches your operating system, and Chromium's own client hints are left alone.
- **Live preview on the Unified tab** was added above the combined chat. In 1.8.6 this is a floating panel (see above). The Rooms preview and the Preview tab are unchanged.
- **Streamate camera and microphone**, from Nocturne only on the Streamate tab. Nocturne prefers **OBS Virtual Camera** and a virtual audio device (**VB-Cable / CABLE Output** on Windows, **BlackHole** on Mac) so your built-in microphone and webcam are not chosen silently. If those virtual devices are not installed, Streamate's own picker is used. Stripchat, Chaturbate and the live preview never get the camera or microphone. See the install guide for OBS setup and the Windows / Mac permission steps.
- **macOS 11 Big Sur (Intel)** can use a **legacy** build of the same app, built with Electron 37 (the newest engine that still officially supports macOS 11).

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
