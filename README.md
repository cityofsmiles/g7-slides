# Grade 7 Math Lessons

A lightweight, single-page slide viewer for classroom use. It lists lessons from a Google Sheet, loads each lesson's slide images from a GitHub folder, and shows them full screen. It is designed for an LG webOS TV with the Magic Remote, and also works on phones, tablets, and desktop browsers.

No build step, no framework, no dependencies: just `index.html` (plus `sw.js` for offline mode).

## Features

- **Lesson library** organized by term (Term1, Term2, Term3) with a live search box
- **Lesson list from Google Sheets**, so you can add lessons without touching the code
- **Full-screen slide viewer** with tap zones, swipe, keyboard, and remote support
- **Progressive loading**: the first slide appears right away while the rest are discovered in the background
- **Offline mode**: download all lessons once, then use them with no internet (Service Worker + Cache Storage)
- **LG webOS remote support**: D-pad navigation, OK/Enter, Back, channel up/down, rewind/fast-forward, and Magic Remote scroll wheel
- **Kindle remote control** over [ntfy.sh](https://ntfy.sh) (next, previous, go to slide, open lesson, close)
- **Screen wake lock** with a hidden-video fallback to keep the TV awake during a lesson
- Auto-hiding HUD, remembered last-used term, and scroll/focus restore when closing a lesson

## How it works

1. The app fetches each term's lesson list from a Google Sheet tab (as CSV).
2. Each row points to a GitHub folder containing numbered slide images.
3. When you open a lesson, the app converts the GitHub folder URL to a `raw.githubusercontent.com` URL and loads `slide-01.webp`, `slide-02.webp`, and so on until one is missing.
4. If you've downloaded lessons for offline use, slides are served from the browser cache instead of the network.

## Setup

### 1. Prepare the Google Sheet

Create a sheet with one tab per term. The tab names must match the `TERMS` setting exactly (default: `Term1`, `Term2`, `Term3`).

| Column A (Title) | Column B (Folder URL) |
|---|---|
| Lesson title | `https://github.com/OWNER/REPO/tree/BRANCH/path/to/lesson-folder` |

- Row 1 is treated as a header and skipped.
- The lesson number (shown in the list) is read from the folder path, e.g. `.../1.07.1`, and falls back to the title.
- Share the sheet as **Anyone with the link can view**.

### 2. Prepare the slides

In your GitHub repo, put each lesson's slides in its own folder, named with two-digit numbering:

```
lessons/
  3.10.2/
    slide-01.webp
    slide-02.webp
    slide-03.webp
    ...
```

The repo must be public so the slides can load from `raw.githubusercontent.com`.

### 3. Configure `index.html`

Edit the constants at the top of the script:

```js
const SHEET_ID  = 'YOUR_GOOGLE_SHEET_ID';
const TERMS = ['Term1', 'Term2', 'Term3'];   // must match sheet tab names
const MAX_SLIDES_TO_PROBE = 250;              // safety ceiling per lesson
const SLIDE_EXT = 'webp';                     // slide-01.<ext>
const HUD_HIDE_DELAY = 2600;                  // ms before the HUD fades

const REMOTE_TOPIC = 'your-obscure-topic';    // Kindle remote channel
const ENABLE_REMOTE = true;
```

### 4. Deploy

Host the files on any static HTTPS host, such as **GitHub Pages**:

1. Push `index.html` and `sw.js` to your repo.
2. Go to **Settings → Pages** and choose the branch to publish.
3. Open the published URL on your TV or device.

> **HTTPS is required** for offline mode (Service Worker and Cache Storage). GitHub Pages provides this automatically.

## Using it

### Controls

| Input | Action |
|---|---|
| Right / OK / Enter / Space / Channel Up / Fast-forward / Page Down | Next slide |
| Left / Channel Down / Rewind / Page Up | Previous slide |
| Back / Esc | Close the lesson |
| `F` | Toggle full screen |
| Magic Remote scroll wheel | Next / previous slide |
| Tap right or left side of the screen | Next / previous slide |
| Swipe left / right | Next / previous slide |
| Up / Down / Left / Right (library) | Move focus between tabs, search, and lessons |

### Offline mode

When the lesson list loads, the app automatically downloads every lesson's slides into the browser cache. The status bar shows progress and storage used. Use **Download** or **Re-download** to refresh, for example after updating slides. Once saved, the lesson list and slides work with no connection.

### Kindle remote

The viewer subscribes to an ntfy.sh topic and reacts to JSON commands:

```json
{ "action": "open", "title": "Lesson title", "folderPath": "https://github.com/..." }
{ "action": "next" }
{ "action": "prev" }
{ "action": "goto", "index": 4 }
{ "action": "close" }
```

A small dot in the viewer's top bar shows the connection state (green = connected, red = error). The `REMOTE_TOPIC` value must match the one in your remote page (`kindle-remote.html`).

> ntfy.sh topics are public and unauthenticated. Anyone who guesses your topic name can control the slides, so use a long, random topic name.

## Keeping the TV awake

The app requests a Screen Wake Lock and retries if it is released, with a muted looping video as a fallback for older webOS browsers. A web page cannot override LG's system-level Energy Saving, Screen Saver, or Auto Power Off settings. If the TV still sleeps, turn those off in the TV settings.

## Troubleshooting

| Problem | Fix |
|---|---|
| "Couldn't load any lesson tabs" | Make sure the sheet is shared as *Anyone with the link can view* and the tab names match `TERMS`. |
| A tab is marked red | That tab failed to load. Check its name and sharing, then reload. |
| "No slides found in this folder" | Check that the GitHub URL is a `/tree/BRANCH/path` link and the folder contains `slide-01.webp`. |
| Slides stop partway | Numbering must be continuous. The app treats the first missing number as the end of the lesson. |
| "Offline mode needs HTTPS" | Serve the app over HTTPS (for example, GitHub Pages). |
| "Storage is full" | Free up space on the device, then press Retry. |

## Project structure

```
index.html          The entire app (HTML, CSS, JS)
sw.js               Service Worker that serves cached slides offline
kindle-remote.html  Optional Kindle remote control page
```

## Browser support

Built for the LG webOS TV browser, and works in current versions of Chrome, Edge, Safari, and Firefox. Offline mode requires a browser with Service Worker and Cache Storage support.
