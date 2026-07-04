# ⚙️ Configuration Reference

AuraTorrent stores all user preferences in the browser's `localStorage` under the key `webuiSettings`, persisted by the Pinia persistence plugin. Settings are automatically synced across browser tabs. This page documents every configurable option.

---

## Environment Variables (Build-Time)

These are set in a `.env` file (copy `.env.sample` to `.env`) and are baked into the build at compile time.

| Variable | Default | Description |
|---|---|---|
| `VITE_QBITTORRENT_TARGET` | `http://localhost:8080` | The qBittorrent WebUI host to proxy API requests to during development |
| `VITE_USE_MOCK_PROVIDER` | `false` | Use the built-in MockProvider instead of a real qBittorrent instance (for UI development) |
| `VITE_FAKE_TORRENTS_COUNT` | `5` | Number of fake torrents to generate when using MockProvider |

### Example `.env`

```env
VITE_QBITTORRENT_TARGET=http://192.168.1.100:8080
VITE_USE_MOCK_PROVIDER=false
VITE_FAKE_TORRENTS_COUNT=10
```

> In production builds (the release ZIP), the UI connects to the same host/port it is served from, so these variables are irrelevant.

---

## UI Settings

Access all UI settings from the sidebar gear icon or navigate directly to **Settings**.

### General

| Setting | Type | Default | Description |
|---|---|---|---|
| **Language** | Select | `en` | UI display language (i18n). Supported: English, + community translations |
| **Theme Mode** | Toggle | `System` | Light, Dark, or follow the OS preference |
| **Light Theme** | Select | `Light Redesigned` | Active light theme (`Light Redesigned`, `Light Legacy`) |
| **Dark Theme** | Select | `Dark Redesigned` | Active dark theme (`Dark Redesigned`, `Dark Legacy`, `OLED`) |
| **Date Format** | String | `YYYY-MM-DD HH:mm:ss` | dayjs-compatible format string |
| **Duration Format** | String | `D[d] HH:mm:ss` | Format for time durations |
| **Reduce Motion** | Boolean | `false` | Disables CSS transitions/animations for accessibility |

### Display

| Setting | Type | Default | Description |
|---|---|---|---|
| **Use Bit Speed** | Boolean | `false` | Show speeds in bits/s (Mbps) instead of bytes/s (MB/s) |
| **Use Binary Size** | Boolean | `false` | Use binary (KiB, MiB) vs decimal (KB, MB) for sizes |
| **Show Speed in Tab Title** | Boolean | `false` | Prefix the browser tab title with current DL/UL speed |
| **Tab Title Mode** | Select | `Default` | `Default`, `Global Speed`, `First Torrent Status`, `Custom` |
| **Custom Title** | String | - | Used when Tab Title Mode is `Custom` |
| **Pagination Size** | Number | `15` | Torrents per page (-1 for infinite scroll) |
| **Expand Content by Default** | Boolean | `true` | Auto-expand file tree in TorrentDetail |
| **Display Graph Limits** | Boolean | `true` | Show speed limit lines on the speed graph |
| **Use Emoji State** | Boolean | `true` | Show emoji icons for torrent state chips |
| **Hide Chip If Unset** | Boolean | `false` | Hide state chips when the value is empty/zero |
| **Hide Colored Chip** | Boolean | `false` | Render chips without color (monochrome) |
| **Enable Ratio Colors** | Boolean | `true` | Color-code ratio values (green/yellow/red) |
| **Enable Hash Colors** | Boolean | `true` | Color-code torrent hash strings |

### Behavior

| Setting | Type | Default | Description |
|---|---|---|---|
| **Delete With Files** | Boolean | `false` | Pre-check "Delete files" in the delete dialog |
| **Refresh Interval** | Number (ms) | `2000` | How often to poll the qBittorrent `/sync/maindata` endpoint |
| **File Content Interval** | Number (ms) | `5000` | How often to refresh file content in TorrentDetail |
| **Show Shutdown Button** | Boolean | `false` | Show a qBittorrent shutdown button in the navbar |
| **Fetch External IP Info** | Boolean | `false` | Fetch and display external IP geolocation info in the sidebar |
| **Use ID for RSS Links** | Boolean | `false` | Use item ID instead of URL for RSS feed links |
| **Logout URL** | String | - | Custom URL for logout (useful for reverse proxy auth setups) |
| **Default Torrent Detail Tab** | Select | `Last Opened` | Which tab opens by default in TorrentDetail |

---

## Dashboard Configuration

The dashboard supports two view modes: **List** and **Grid**. Each has independently configurable properties.

### Configuring Properties

In **Settings → Dashboard**, you can:
- Toggle which properties are visible
- Drag to reorder properties
- Configure separately for "Busy" (active) and "Done" (seeding/completed) torrents

### Available Torrent Properties

| Property | Description |
|---|---|
| `name` | Torrent name |
| `size` | Total size |
| `progress` | Download progress percentage |
| `dlspeed` | Current download speed |
| `upspeed` | Current upload speed |
| `ratio` | Upload/download ratio |
| `eta` | Estimated time remaining |
| `state` | Torrent state (downloading, seeding, paused, etc.) |
| `category` | Assigned category |
| `tags` | Assigned tags |
| `tracker` | Active tracker hostname |
| `peers` | Connected peers count |
| `seeds` | Connected seeds count |
| `leechs` | Connected leechers count |
| `added_on` | Date added |
| `completion_on` | Date completed |
| `save_path` | Download save path |
| `download_path` | Temporary download path |
| `hash` | Torrent info hash |

---

## Themes

AuraTorrent ships three built-in dark themes and two light themes. All are implemented as Vuetify theme objects.

| Theme ID | Mode | Description |
|---|---|---|
| `DarkRedesigned` | Dark | Default dark theme - deep navy with neon green accents |
| `DarkLegacy` | Dark | Classic dark theme ported from VueTorrent |
| `OLED` | Dark | Pure black background for AMOLED displays |
| `LightRedesigned` | Light | Default light theme - clean whites with accent colors |
| `LightLegacy` | Light | Classic light theme ported from VueTorrent |

### AuraTheme Engine (Live Editor)

The **AuraTheme Engine** is accessible from **Settings → Theme Lab**. It provides a live CSS variable editor that lets you:

- Adjust **glassmorphism blur intensity** (`--blur`)
- Modify **neon glow intensity** (`--glow-spread`, `--glow-color`)
- Change **accent colors** in real time
- Export your theme to a JSON file
- Import a previously exported theme

Changes apply instantly without a page reload.

---

## Sidebar Widgets

The sidebar contains orderable widgets. Drag to reorder in **Settings → Sidebar**:

| Widget | Description |
|---|---|
| **Speed Graph** | Live ApexCharts area graph of DL/UL speeds with optional limit lines |
| **DHT Nodes** | Current DHT peer count |
| **Peer Connections** | Active peer connection count |
| **External IP** | Geolocation info for your external IP (requires `fetchExternalIpInfo=true`) |
| **Filter: Status** | Filter torrents by state |
| **Filter: Category** | Filter torrents by category |
| **Filter: Tags** | Filter torrents by tag |
| **Filter: Tracker** | Filter torrents by tracker |

---

## qBittorrent Settings (Proxied)

AuraTorrent exposes the full qBittorrent preference API through **Settings → qBittorrent**. These settings are sent directly to the qBit API (`/api/v2/app/setPreferences`) and include:

- **Connection** - ports, UPnP, DHT, PeX, LSD, encryption
- **Speed** - global upload/download limits, alternative speed mode
- **BitTorrent** - seeding goals, auto-torrent management
- **RSS** - fetch interval, article limits, auto-downloading rules
- **Web UI** - API key (qBittorrent 5.2.0+), HTTPS, IP filter
- **Advanced** - network interface, disk I/O, cache size, I2P settings

---

## Advanced: Backend Sync

AuraTorrent can persist certain UI settings to the qBittorrent backend (stored in qBit's custom application data), so settings roam across different browsers/devices connected to the same instance.

Settings synced to backend:
- `displayMode` (list vs grid)
- `sortCriterias` (torrent sort column and order)
- `sidebarSettings` (widget order and visibility)
- `webuiSettings` (most UI preferences, excluding `uiTitleCustom`)

Backend sync requires that the qBittorrent instance is accessible and that the `/api/v2/app/getCustomUIData` / `setCustomUIData` endpoints are available.

---

## localStorage Schema

The full settings object is stored under `webuiSettings` in `localStorage`. You can export and import it from **Settings → Export / Import Settings**. The exported JSON filename includes the app name, version, and timestamp for easy identification.

---

*Back to [Home](Home) | See also: [Features](Features)*
