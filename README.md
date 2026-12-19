# Simple Blood Counter

A minimal two-player life/blood counter for one phone, built as an installable PWA. Plain HTML, CSS and JavaScript, with no build step and no dependencies.

**Live app:** https://felixho19.github.io/blood-counter/

| Counting | History |
| :---: | :---: |
| <img src="docs/screenshot-main.png" width="260" alt="Two counters, orange on top (upside down for the player opposite) and teal on the bottom, with a +3 pending badge"> | <img src="docs/screenshot-history.png" width="260" alt="History shown as two parallel timelines, one per player"> |

## Features

- **Two players, one screen (or one player, two counters).** The screen is split into an orange half and a teal half, with very large digits that shrink automatically for long numbers (up to 5 digits). The top half is rotated 180° so the player sitting opposite can read it.
- **Tap to change.** In each half, tap the **right** side to add 1 and the **left** side to subtract 1. (The top half is upside down, so its right side is on your left.)
- **Webcam-friendly colours.** Orange and teal were chosen to read well on a video call: pure saturated red tends to smear and bleed under video compression, so it is avoided. The digits are heavy, off-white (not pure white, to limit glare and exposure swings), on mid-tone backgrounds, and the two colours stay easy to tell apart.
- **Readable status bar.** On iPhone the clock, battery and network indicators float over the app (iOS can't hide them in a PWA), so a soft dark fade sits behind them to keep them legible. It only appears where the screen has a top inset, so desktop and most Android phones are unaffected.
- **Hold for big changes.** Press and hold either side for half a second to open a number box. Choose **Add by**, **Subtract by** or **Set to**, enter a number on the on-screen keypad (phone layout, with **C** to clear and ⌫ to delete), and tap **Apply**. A live preview shows the result (for example `10 → 30`). It is logged as a single history entry, and the top player's box is rotated to face them.
  - **Player colour and current score:** the box is tinted with the holding player's colour, with their name and current score shown large in the header, so it's clear whose number you are changing.
  - **Apply only when it matters:** the Apply button is dimmed and disabled while nothing is typed, or when the result would leave the score unchanged (for example *Add by 0*, *Set to* the current value, or *Subtract by* at 0). Enter does nothing in those cases either.
  - **Desktop keyboard:** while the box is open, the number keys (top row or numpad) type digits automatically. Backspace deletes, Delete clears, Enter applies, Esc cancels, and `+` / `-` switch between Add by and Subtract by.
  - **Remembered choice:** if you last used **Set to**, the box opens on it next time, even after closing the app, so repeated big jumps need fewer taps. Otherwise it opens on Add by or Subtract by, matching the side you held.
  - **Add by / Subtract by**: change the score by that amount. *Subtract by 4* takes 4 off.
  - **Set to**: set the score to exactly that number, whether that raises or lowers it. The history logs the difference.
- **Starts at 0 and never goes below 0.** Tapping or holding the subtract side at 0 does nothing: no change, no vibration and no number box.
- **No text-selection menu.** Holding a button never selects text or shows the iOS copy / look-up menu (the app disables selection with the `-webkit-` rules iOS needs, and blocks the selection and context-menu events).
- **Multi-touch.** Several fingers can tap at once: both players at the same time, or two fingers on the same button to add 2. Each finger is tracked separately, so it also works on iPhone, where plain `click` events are unreliable while another finger is down. Sliding a finger off a button before lifting cancels the tap.
- **Grouped edits.** Taking 4 damage means tapping 4 times. The number changes live and a small badge under it shows the pending total (for example `-4`). After **1.5 seconds** without a tap, the taps are confirmed as a single history entry.
  - Each player has their own pending edit and timer, so both players can tap at the same time without disturbing each other's group.
  - Taps that cancel out (+1 then -1) leave no entry.
  - Closing or backgrounding the app confirms any pending edit.
- **History as two timelines.** The **History** button shows one vertical lane per player (Orange on the left, Teal on the right), newest at the top. Each confirmed change is a dot in its player's lane with the change, the new total and the time, so you can see at a glance who did what and in what order. Rows are in order, not to time scale. It keeps the last 200 changes. **Undo last** reverses the most recent change.
- **Haptics.** A short vibration on each tap, a longer one when an edit is confirmed or the number box opens, and a pulse on Undo. Turn it off under **Settings → Vibration**; the choice is remembered.
  - **Android (Chrome):** uses the standard Vibration API.
  - **iPhone:** iOS has no Vibration API, so the app uses an unofficial trick (toggling a hidden switch input, Safari 17.4+) that gives a light tick. It only fires from a real tap, so it won't fire for the timed cases (edit confirmed, hold opens the box). It may not work on every iOS version.
- **Settings.** The **Settings** button (next to History and Reset) opens a pop-up with:
  - **Players: 1 player / 2 players** (remembered). *2 players* is the default: the top half is rotated for the player opposite, and holding a top-half button opens the number box facing that player. *1 player* is for one person using the phone: both halves face the same way and every menu opens the same way up.
  - **Vibration: On / Off** (remembered).
- **Reset.** Opens an in-app pop-up with large **Cancel** and **Reset** buttons (instead of the browser's small confirm box). Reset sets both counters to 0 and clears history. Tapping outside the pop-up or pressing Esc cancels, and Enter confirms on a keyboard.
- **Remembers state.** Scores and history are saved in the browser (`localStorage`), so reloading or closing the app keeps them.
- **Works offline** and **keeps the screen awake** while the app is open (wake lock, iOS 16.4+).

## Install on iPhone

1. Open the live app in **Safari**.
2. Tap **Share**, then **Add to Home Screen**.
3. Launch it from the new icon. It opens full screen like a native app.

On Android (Chrome), use the menu, then **Install app**.

Screen sizes: the app works in portrait and landscape on phones and iPads. iOS ignores the manifest's orientation setting, so use the iOS portrait lock if you want to stop it rotating. The number box adapts to the screen: a compact keypad on small phones, controls and keypad side by side in landscape, and a larger box with bigger buttons on iPad.

## Project layout

| File | Purpose |
| --- | --- |
| `index.html` | The whole app: markup, styles and logic |
| `manifest.webmanifest` | PWA metadata: name, icons, standalone display |
| `sw.js` | Service worker: network-first with an offline cache fallback |
| `icons/` | App icons: SVG source, PNGs for iOS and Android, and a maskable one for Android |
| `docs/` | README screenshots |

## Run locally

Service workers need `http://localhost` or HTTPS, so serve the folder instead of opening the file directly:

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploying

The site is served by GitHub Pages from the `main` branch root. Push to `main` and it redeploys in about a minute.

When you change any app file, bump `CACHE` in `sw.js` (for example `blood-counter-v5`) so old caches are cleared. The service worker is network-first and the page reloads itself when a new version takes over, so updates appear on refresh.

## Notes

- The screenshots show demo data and were captured with headless Chrome at iPhone size.
- Counter values are stored per browser. The Safari tab and the installed Home Screen app each have their own storage.
