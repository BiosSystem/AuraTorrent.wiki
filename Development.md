# 🛠️ Development Guide

This page covers everything you need to set up a local development environment, understand the project architecture, and contribute to AuraTorrent.

---

## Prerequisites

| Tool | Version | Notes |
|---|---|---|
| **Node.js** | 20+ LTS | [nodejs.org](https://nodejs.org) |
| **npm** | 11.x | Ships with Node.js 20 |
| **Git** | Any recent | |
| **qBittorrent** | 4.4+ (optional) | Or use the built-in MockProvider |

---

## Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/BiosSystem/AuraTorrent.git
cd AuraTorrent

# 2. Install dependencies
npm install

# 3. Copy the environment template
cp .env.sample .env
# Edit .env to point VITE_QBITTORRENT_TARGET at your qBittorrent instance
# Or set VITE_USE_MOCK_PROVIDER=true to develop without qBittorrent

# 4. Start the dev server
npm run dev
```

The dev server starts at `http://localhost:3000` by default and proxies all `/api/v2/` requests to the target defined in `VITE_QBITTORRENT_TARGET`.

---

## Project Structure

```
AuraTorrent/
├── src/
│   ├── App.vue                 # Root Vue component - global listeners, BIOS HUD, SpeedTicker
│   ├── main.ts                 # App entry point - Pinia, Vuetify, vue-router, vue-i18n setup
│   ├── components/
│   │   ├── AddPanel.vue        # Floating "Add Torrent" quick-access panel
│   │   ├── DnDZone.vue         # Drag-and-drop zone for .torrent files
│   │   ├── SpeedTicker.vue     # ⚡ Floating speed HUD (Ctrl+Shift+T)
│   │   ├── TorrentSearchbar.vue
│   │   ├── Core/               # Core reusable components (buttons, dialogs, chips)
│   │   ├── Dashboard/          # Torrent list, grid, and table view components
│   │   ├── Dialogs/            # All modal dialogs (Add Torrent, Delete, Settings, etc.)
│   │   ├── Navbar/             # Top navigation bar + sidebar
│   │   ├── RSS/                # RSS feed reader components
│   │   ├── Settings/           # Settings page sections
│   │   └── TorrentDetail/      # Torrent detail panel tabs (Overview, Files, Peers, etc.)
│   ├── composables/
│   │   ├── BackendSync.ts      # Syncs Pinia state to qBittorrent custom app data
│   │   ├── SearchQuery.ts      # Parses the torrent search query syntax
│   │   ├── TableResize.ts      # Draggable column resize logic
│   │   ├── TorrentBuilder.ts   # Builds torrent request payloads
│   │   ├── TreeBuilder.ts      # Builds file tree for TorrentDetail
│   │   └── i18n.ts             # i18n utilities
│   ├── constants/
│   │   └── vuetorrent/         # Enum definitions, property metadata, default values
│   ├── helpers/                # Pure utility functions (formatSpeed, formatSize, etc.)
│   ├── locales/                # i18n translation JSON files (en, fr, de, zh, ...)
│   ├── pages/
│   │   ├── Dashboard.vue       # Main torrent dashboard
│   │   ├── Login.vue           # Login page
│   │   ├── Settings.vue        # Settings shell page
│   │   ├── TorrentDetail.vue   # Individual torrent detail view
│   │   ├── SearchEngine.vue    # Built-in torrent search
│   │   ├── TorrentCreator.vue  # .torrent file creator
│   │   ├── RssArticles.vue     # RSS feed reader
│   │   ├── Logs.vue            # qBittorrent application logs
│   │   └── CookiesManager.vue  # Browser cookie manager for trackers
│   ├── plugins/                # Vue plugin registrations
│   ├── services/
│   │   ├── backend.ts          # Backend sync HTTP client (custom UI data API)
│   │   ├── Github.ts           # GitHub release API client (version check)
│   │   └── qbit/
│   │       ├── IProvider.ts    # TypeScript interface for the qBit API
│   │       ├── QbitProvider.ts # Real qBittorrent API implementation (axios)
│   │       ├── MockProvider.ts # Mock implementation with fake data (58k LOC)
│   │       └── index.ts        # Provider factory - switches between real/mock
│   ├── stores/                 # Pinia store modules
│   │   ├── vuetorrent.ts       # 🏠 Main UI settings store (persisted to localStorage)
│   │   ├── maindata.ts         # Live sync data from qBittorrent
│   │   ├── torrents.ts         # Torrent list, filtering, sorting
│   │   ├── dashboard.ts        # Dashboard display mode
│   │   ├── app.ts              # App-level state (auth, version)
│   │   ├── preferences.ts      # qBittorrent preferences (proxied from API)
│   │   ├── rss.ts              # RSS feeds and auto-download rules
│   │   ├── sidebar.ts          # Sidebar widget state
│   │   └── ...                 # Categories, tags, trackers, logs, etc.
│   ├── themes/
│   │   ├── dark/               # Dark themes (redesigned.ts, legacy.ts, oled.ts)
│   │   ├── light/              # Light themes (redesigned.ts, legacy.ts)
│   │   └── global.ts           # Shared theme tokens
│   ├── types/                  # TypeScript type definitions for qBit API
│   └── styles/                 # Global SCSS styles
├── tests/                      # Vitest unit tests
├── public/                     # Static assets (icons, manifests)
├── index.html                  # Vite HTML entry
├── vite.config.ts              # Vite build configuration
├── tsconfig.json               # TypeScript configuration
├── eslint.config.mjs           # ESLint flat config
├── Dockerfile                  # Minimal scratch image
└── docker-compose.yml          # Docker Compose for development
```

---

## Available Scripts

| Script | Command | Description |
|---|---|---|
| **Dev Server** | `npm run dev` | Start Vite HMR dev server at `localhost:3000` |
| **Build** | `npm run build` | Type-check + production build → `./auratorrent/` |
| **Build (Demo)** | `npm run build-demo` | Build in demo mode (MockProvider always active) |
| **Preview** | `npm run preview` | Preview the production build locally |
| **Type Check** | `npm run check-build` | Run `vue-tsc` type check only |
| **Lint** | `npm run lint` | ESLint check |
| **Lint Fix** | `npm run lint:fix` | ESLint auto-fix |
| **Test** | `npm run test` | Run Vitest unit tests |
| **Coverage** | `npm run coverage` | Run tests with V8 coverage report |

---

## Development with MockProvider

You can develop the entire UI without a running qBittorrent instance by enabling the **MockProvider**:

```env
# .env
VITE_USE_MOCK_PROVIDER=true
VITE_FAKE_TORRENTS_COUNT=20
```

The `MockProvider.ts` implements every method of `IProvider` using `@faker-js/faker` to generate realistic fake data. Torrents are randomly cycled through states, speeds update on each sync cycle, and all mutations (pause, delete, etc.) are simulated in memory.

---

## Key Technologies

### State Management (Pinia)

Every major domain has its own Pinia store:

```ts
// Example: Accessing live server state
import { useMaindataStore } from '@/stores/maindata'
const { serverState } = storeToRefs(useMaindataStore())

// Example: UI settings
import { useVueTorrentStore } from '@/stores/vuetorrent'
const { refreshInterval, useBitSpeed } = storeToRefs(useVueTorrentStore())
```

The `vuetorrent` store is persisted to `localStorage` via `pinia-persistence-plugin`:
```ts
defineStore('vuetorrent', () => { ... }, {
  persistence: {
    enabled: true,
    storageItems: [{ storage: localStorage, key: 'webuiSettings' }],
  },
})
```

### qBittorrent API Service

All API calls go through the `IProvider` interface. The `QbitProvider` uses **Axios** to call the qBittorrent WebUI API at `/api/v2/`:

```ts
// From QbitProvider.ts
async getTorrents(payload: GetTorrentPayload): Promise<Torrent[]> {
  const { data } = await axios.get('/api/v2/torrents/info', { params: payload })
  return data
}
```

Key API endpoints used:

| Endpoint | Method | Description |
|---|---|---|
| `/api/v2/auth/login` | POST | Authenticate |
| `/api/v2/sync/maindata` | GET | Delta sync of torrents + server state |
| `/api/v2/torrents/info` | GET | Torrent list |
| `/api/v2/app/preferences` | GET | qBittorrent preferences |
| `/api/v2/app/setPreferences` | POST | Update preferences |
| `/api/v2/transfer/setDownloadLimit` | POST | Set global download limit |
| `/api/v2/transfer/setUploadLimit` | POST | Set global upload limit |
| `/api/v2/transfer/toggleSpeedLimitsMode` | POST | Toggle alt speed mode |
| `/api/v2/app/getCustomUIData` | GET | Read custom app data (backend sync) |
| `/api/v2/app/setCustomUIData` | POST | Write custom app data (backend sync) |

### Vue Router

Routes are defined in `src/pages/index.ts`:

| Route | Page | Guard |
|---|---|---|
| `/` | Dashboard | Auth required |
| `/login` | Login | Redirect if authed |
| `/torrent/:hash` | TorrentDetail | Auth required |
| `/settings` | Settings | Auth required |
| `/search` | SearchEngine | Auth required |
| `/rss` | RssArticles | Auth required |
| `/logs` | Logs | Auth required |
| `/torrent-creator` | TorrentCreator | Auth required |
| `/cookies` | CookiesManager | Auth required |
| `/magnet` | MagnetHandler | PWA handler |

---

## Writing Tests

Tests live in `tests/` and use **Vitest** + `@vue/test-utils` + `@pinia/testing`:

```ts
// Example: SearchQuery composable test
import { describe, it, expect } from 'vitest'
import { parseSearchQuery } from '@/composables/SearchQuery'

describe('SearchQuery', () => {
  it('matches plain text case-insensitively', () => {
    const matches = parseSearchQuery('ubuntu')
    expect(matches({ name: 'Ubuntu 22.04 LTS' })).toBe(true)
    expect(matches({ name: 'Debian 12' })).toBe(false)
  })

  it('supports regex queries', () => {
    const matches = parseSearchQuery('/^ubuntu.*/i')
    expect(matches({ name: 'ubuntu-22.04' })).toBe(true)
  })
})
```

Run tests:
```bash
npm run test           # Single run
npm run coverage       # With coverage report
```

---

## Contributing

We welcome contributions! Here's how to get started:

### 1. Fork & Clone

```bash
# Fork on GitHub, then:
git clone https://github.com/YOUR_USERNAME/AuraTorrent.git
cd AuraTorrent
npm install
```

### 2. Create a Branch

```bash
git checkout -b feat/my-awesome-feature
# or
git checkout -b fix/that-annoying-bug
```

### 3. Make Your Changes

- Follow the existing code style (enforced by ESLint + Prettier)
- Add tests for new composables and utility functions
- Update relevant documentation

### 4. Run Quality Checks

```bash
npm run lint        # Must pass
npm run check-build # Must pass (no TypeScript errors)
npm run test        # Must pass
```

### 5. Commit and Push

We follow **Conventional Commits**:

```bash
# Features
git commit -m "feat(SpeedTicker): add peak speed indicator"

# Bug fixes
git commit -m "fix(dashboard): prevent checkbox desync on multi-select"

# Improvements
git commit -m "improve(sidebar): increase filter responsiveness"

# Docs
git commit -m "docs: update installation guide for Docker"
```

### 6. Open a Pull Request

Open a PR against the `main` branch. Please:
- Describe what the change does and why
- Reference any related issues (`Fixes #123`)
- Include screenshots for visual changes

---

## Building for Production

```bash
npm run build
```

This runs `vue-tsc` (type check) followed by `vite build`. The output is placed in `./auratorrent/`. A `postbuild` script (`postbuild.cjs`) runs after to finalize the output for qBittorrent compatibility.

### Demo Build

```bash
npm run build-demo
```

Builds with `VITE_USE_MOCK_PROVIDER=true` baked in - useful for deploying a live demo without a real qBittorrent backend.

---

## Release Process

Releases are automated via **Release Please** (`release-please-config.json`). On merge to `main`:
1. GitHub Actions runs the full lint + test + build pipeline
2. Release Please opens a release PR with version bump and CHANGELOG entry
3. Merging the release PR creates a GitHub Release and publishes the `auratorrent.zip` artifact

---

*Back to [Home](Home) | See also: [FAQ](FAQ)*
