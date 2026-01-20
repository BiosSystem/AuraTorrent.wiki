# ✨ Features Deep Dive

This page documents AuraTorrent's signature features in detail, including how they work under the hood and how to use them.

---

## ⚡ Speed Ticker HUD

The **Speed Ticker** is a floating, always-on-top overlay that displays real-time download and upload speeds as a live sparkline graph.

### How to Use

| Action | Shortcut |
|---|---|
| **Toggle on/off** | `Ctrl + Shift + T` |
| **Dismiss** | `Ctrl + Shift + T` again |

The HUD is non-interactive (`pointer-events: none`) — clicks pass straight through it to the UI below.

### What It Shows

- **↓ DL** — Current download speed (formatted in bytes/s or bits/s depending on your `useBitSpeed` setting)
- **↑ UL** — Current upload speed
- **SVG Sparkline Graph** — A 40-point rolling history graph with download speed in cyan (`#00d4ff`) and upload speed in purple (`#a78bfa`)
- **Auto-scaling Y-axis** — The graph normalizes to the current maximum speed in the 40-point window

### Technical Details

The component (`SpeedTicker.vue`) implements:
- A `keydown` listener registered globally via `window.addEventListener` on mount
- A Pinia `storeToRefs` watcher on `maindataStore.serverState` — the live sync object from `/api/v2/sync/maindata`
- A circular `Array(40)` for each stream, with `.shift()` + `.push()` on each sync cycle
- An SVG `<path>` built with `M`/`L` commands — `getPath(data)` maps `(index, value)` to `(x, y)` coordinates on a `200×40` viewBox

```ts
function getPath(data: number[]) {
  const width = 200, height = 40
  const stepX = width / (GRAPH_SIZE - 1)
  return data.map((val, i) => {
    const x = i * stepX
    const y = height - (val / maxSpeed.value) * height
    return `${i === 0 ? 'M' : 'L'} ${x} ${y}`
  }).join(' ')
}
```

The HUD uses glassmorphism styling:
```css
background: rgba(10, 15, 25, 0.85);
backdrop-filter: blur(16px) saturate(180%);
box-shadow: 0 8px 32px rgba(0, 0, 0, 0.4);
font-family: 'Share Tech Mono', monospace;
```

---

## 📊 Bandwidth Scheduler Matrix

The **Bandwidth Scheduler Matrix** is a 7×24 interactive heatmap grid that lets you visually paint your download/upload speed schedule across the entire week.

### How to Access

Navigate to **Settings → Bandwidth Scheduler**.

### How It Works

- The grid represents **7 days × 24 hours** = 168 cells
- Click/drag to paint cells as "throttled" or "full speed"
- Each painted cell applies a defined speed limit (configurable per-schedule entry)
- AuraTorrent polls the current hour every minute and automatically calls the qBittorrent API to adjust speed limits

### Schedule Entries

For each time slot, you can configure:
| Property | Description |
|---|---|
| **Days** | Which days of the week the schedule applies |
| **Start Hour** | Hour (0–23) the throttle begins |
| **End Hour** | Hour (0–23) the throttle ends |
| **Download Limit** | Max download speed (0 = unlimited) |
| **Upload Limit** | Max upload speed (0 = unlimited) |
| **Enable Alt Speed** | Toggle qBittorrent's Alternative Speed Mode instead of setting individual limits |

### Under the Hood

The scheduler uses `@flatten-js/interval-tree` for efficient time-range lookups. When the current time falls within a scheduled interval, AuraTorrent calls:

```
POST /api/v2/transfer/setDownloadLimit
POST /api/v2/transfer/setUploadLimit
```

or toggles:

```
POST /api/v2/transfer/toggleSpeedLimitsMode
```

---

## 🎨 AuraTheme Engine (ThemeLab)

The **AuraTheme Engine** is a live, in-app CSS variable editor that lets you fully customize the UI's visual appearance in real time and export/import themes as JSON.

### Accessing ThemeLab

Go to **Settings → Theme Lab**.

### What You Can Customize

| Variable | Description |
|---|---|
| **Accent Color** | Primary accent / neon highlight color |
| **Background Color** | Main panel background |
| **Surface Color** | Card / dialog surface color |
| **Glassmorphism Blur** | `backdrop-filter: blur()` intensity |
| **Glow Spread** | `box-shadow` neon glow spread radius |
| **Glow Color** | Neon glow color (hex) |
| **Border Color** | Subtle panel borders |

### Built-in Themes

| Theme | Description |
|---|---|
| **Dark Redesigned** | Deep navy/slate with `#00ff72` neon green — the signature AuraTorrent look |
| **Dark Legacy** | Classic VueTorrent dark — muted blues and grays |
| **OLED** | Pure `#000000` background for AMOLED displays — maximum power savings |
| **Light Redesigned** | Clean whites and soft blues |
| **Light Legacy** | Classic VueTorrent light theme |

### Exporting / Importing

Click **Export Theme** to download a JSON file. Click **Import Theme** to load a previously exported theme. Themes are portable across different AuraTorrent instances.

### Theme JSON Format

```json
{
  "name": "My Custom Theme",
  "mode": "dark",
  "colors": {
    "primary": "#00ff72",
    "background": "#0a0f19",
    "surface": "#111827",
    "border": "rgba(255,255,255,0.1)"
  },
  "blur": "16px",
  "glowSpread": "20px",
  "glowColor": "rgba(0,255,114,0.3)"
}
```

---

## 🖥️ B-I-O-S Easter Egg (Kernel Diagnostic HUD)

The **BiosSystem Kernel Diagnostic HUD** is a hidden overlay that pays homage to the project's origins. It displays live system telemetry in a retro terminal aesthetic.

### How to Activate

Type the four letters **`B`**, **`I`**, **`O`**, **`S`** anywhere in the UI (in any order as long as they're the last 4 keys pressed consecutively). The HUD will appear with a toast notification:

```
⚡ BiosSystem Kernel HUD — Active
```

Click anywhere on the HUD to dismiss it, or type `BIOS` again to toggle it off.

### What It Shows

| Field | Description |
|---|---|
| **KERNEL** | Always shows `VALIDATED` — a nod to the BiosSystem brand |
| **ENCRYPTION** | Always shows `AES-256` — referencing qBittorrent's encryption capabilities |
| **TORRENTS** | Live count of torrents in your queue |
| **↓ DOWNLOAD** | Real-time download speed (from `serverState.dl_info_speed`) |
| **↑ UPLOAD** | Real-time upload speed (from `serverState.up_info_speed`) |
| **ENGINE** | Always shows `VUE 3 + VITE` — the tech stack powering the UI |

### Visual Design

The HUD features:
- Pure black background with `rgba(0, 255, 102, 0.5)` neon green border
- `backdrop-filter: blur(24px) saturate(180%)` glassmorphism
- CRT scanline overlay via a `repeating-linear-gradient` pseudo-element
- Pulsing `biosPulse` keyframe animation on the `box-shadow`
- `Share Tech Mono` monospace font for the retro terminal aesthetic

### Implementation

In `App.vue`, a global `keydown` listener concatenates the last 4 keys into a rolling buffer:

```ts
let keyBuffer = ''
window.addEventListener('keydown', e => {
  keyBuffer = (keyBuffer + e.key).slice(-4)
  if (keyBuffer.toLowerCase() === 'bios') {
    keyBuffer = ''
    showBiosHud.value = !showBiosHud.value
    toast[showBiosHud.value ? 'success' : 'info'](
      showBiosHud.value ? '⚡ BiosSystem Kernel HUD — Active' : 'HUD Dismissed',
      { toastId: 'bios-hud', autoClose: 2000 }
    )
  }
})
```

---

## 📱 Progressive Web App (PWA)

AuraTorrent is fully PWA-compliant, built with `vite-plugin-pwa`.

### Capabilities

| Capability | Support |
|---|---|
| **Offline fallback** | ✅ Service Worker caches static assets |
| **Install prompt** | ✅ Chrome, Edge, Safari |
| **File handler** | ✅ `.torrent` files open directly in AuraTorrent |
| **Protocol handler** | ✅ `magnet:` URIs are handled |
| **Orientation lock** | ✅ Configurable per platform |
| **Font caching** | ✅ Google Fonts and MDI icon fonts cached by SW |

### File Handler

On supported platforms (Chrome on Android, desktop Chrome/Edge), AuraTorrent registers as a handler for `.torrent` files. Opening a `.torrent` file will:
1. Launch or focus the AuraTorrent PWA
2. Automatically open the **Add Torrent Dialog** with the file pre-loaded

```ts
// From App.vue — PWA Launch Queue Consumer
win.launchQueue?.setConsumer(launchParams => {
  if (launchParams.files && launchParams.files.length) {
    void Promise.all(
      launchParams.files.map(async file =>
        addTorrentStore.pushTorrentToQueue(await file.getFile())
      )
    ).then(() => dialogStore.createDialog(AddTorrentDialog))
  }
})
```

---

## 🔍 Advanced Search & Filtering

### Smart Search Query Language

The torrent search bar supports a rich query syntax:

| Syntax | Example | Description |
|---|---|---|
| Plain text | `ubuntu` | Case-insensitive name search with accent folding |
| Quoted phrase | `"ubuntu 22.04"` | Exact phrase match |
| Regex | `/^ubuntu.*/i` | Regex match (wrap in `/` slashes) |
| Download path | `path:/downloads/movies` | Filter by save path |

### Sidebar Filters

| Filter | Description |
|---|---|
| **Status** | Active, Downloading, Seeding, Paused, Error, etc. |
| **Category** | Assigned category (supports exclude: `!category`) |
| **Tags** | One or more tags (supports exclude) |
| **Tracker** | Active tracker hostname (supports exclude) |

Multiple filters can be combined. Active filters are displayed as chips above the torrent list. Click a chip to toggle it off.

---

## 📡 RSS Feed Manager

AuraTorrent includes a full RSS feed reader with automatic download rules.

### Features
- Add, rename, and organize RSS feeds into folders
- View articles with unread/read tracking
- Create **auto-download rules** with regex matching on article titles
- Preview matching articles before enabling a rule
- "Add to queue" button to append matching results on qBittorrent 5.x

---

## 🔎 Built-in Torrent Search

The **Search Engine** page lets you search torrent indexers directly from within AuraTorrent, powered by the qBittorrent search plugin system.

### Features
- Install, uninstall, and manage search plugins
- Search across multiple indexers simultaneously
- Filter results by category, size, seeders
- Add results to your download queue with one click (append to queue on qBit 5.x)

---

## 📝 Torrent Creator

Create new `.torrent` files directly in the UI without any external tools.

### Fields
| Field | Notes |
|---|---|
| **Source Path** | File or folder to include |
| **Tracker URLs** | One per line |
| **Web Seeds** | Optional HTTP seed URLs |
| **Piece Size** | Auto or manual selection |
| **Private Torrent** | Disables DHT/PeX |
| **Source** | Source field for qBittorrent 5.0.3+ |
| **Comment** | Optional description |

---

## 🤖 AuraBot: Telegram Companion Bot

Since AuraTorrent is a pure client-side web application, running a Telegram Bot continuously inside the user's browser isn't reliable. To solve this, AuraTorrent ships with a standalone Python daemon (`AuraBot`) that monitors the qBittorrent API natively!

### Core Features:
- **Owner Authentication**: The bot uses an `ALLOWED_USERS` list. If someone isn't on the list, the bot ignores their commands.
- **Dynamic Owner Menu**: The primary owner can dynamically add specific users by messaging `/add_user <user_id>`.
- **Pre-Configured Alerts**: Runs a background loop hitting the `/api/v2/torrents/info` endpoint every 10 seconds.
  - Broadcasts a `✅ Download Finished` alert when a torrent completes.
  - Broadcasts a `⚠️ Error` alert if a torrent stalls or errors out.
- **Status Command**: Type `/status` to instantly see how many torrents are active.

### Setup Instructions:
1. Navigate to the `bot/` directory in the repository.
2. Copy the template: `cp .env.example .env`
3. Enter your real `BOT_TOKEN` and your Telegram User ID inside the `.env` file.
4. Install dependencies: `pip install -r requirements.txt`
5. Run the bot alongside your server: `python main.py`

---

*Back to [Home](Home) | See also: [Configuration](Configuration)*
