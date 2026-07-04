# 📋 Changelog

This page summarizes the AuraTorrent release history. For the complete, machine-generated changelog with every commit reference, see [CHANGELOG.md](https://github.com/BiosSystem/AuraTorrent/blob/main/CHANGELOG.md) in the repository root.

---

## [1.3.0] - Current (AuraTorrent)

*The current working version under active development.*

### Highlights
- **BiosSystem Enterprise Rebranding** - Full visual and branding overhaul from VueTorrent to AuraTorrent
- **B-I-O-S Kernel Diagnostic HUD** - Type `BIOS` anywhere to unlock the neon green diagnostic overlay with live torrent stats
- **⚡ Speed Ticker HUD** - `Ctrl+Shift+T` summons the floating sparkline speed graph
- **AuraTheme Engine** - Live CSS variable editor with export/import
- **Bandwidth Scheduler Matrix** - 7×24 visual heatmap for scheduling speed limits
- **WebSocket Auto-reconnect** - Resilient reconnection on network interruptions

---

## [1.1.0] - 2026-05-17

This was the first AuraTorrent release, incorporating all upstream VueTorrent features through v2.33.0 plus AuraTorrent-exclusive additions.

### New Features

- **API Key Support** - qBittorrent 5.2.0+ API key authentication (`Settings/WebUI: Add API key support`)
- **Customizable Logout URL** - For reverse proxy auth setups (e.g., Authelia, Authentik)
- **Server Path Completion** - Download and save path fields offer server-side path completion
- **Cookies Manager** - Manage browser cookies for private tracker authentication
- **Forced State in Add Torrent** - Pre-force a torrent as forced-download on add
- **Confirmation Dialogs** - Prevents accidental start/stop-all torrent actions
- **OLED Theme** - Pure black theme for AMOLED displays
- **Reduce Motion Toggle** - Accessibility setting to disable all UI animations
- **DHT Node & Peer Connection Count** in Sidebar
- **Orderable Sidebar Widgets** - Drag to reorder sidebar panels
- **Table View Column Resize** - Drag column edges to resize
- **Download/Save Path Filtering** - Filter torrents by path in the search bar
- **Stats Dialog** - Global session statistics popup
- **Torrent Navigation Buttons** - Previous/Next buttons in TorrentDetail
- **Default Torrent Detail Tab** - Configurable in Settings
- **Piece State Overview** - Visual piece availability display in TorrentDetail
- **Bulk Update Tracker Dialog** - Update trackers on multiple torrents at once
- **Multiple Copy Actions** in right-click menu
- **Span Selection Option** in right-click menu
- **Group Extensions in File Filter** - Content filter groups extensions by type
- **RSS: Append Tracker from URL** - Automatically append tracker URLs from downloads
- **Search Engine: Append to Queue** - Add results to existing queue on qBit 5.x
- **Performance Stats in Navbar** - Compact perf stats display
- **Regex Search Queries** - Wrap search in `/slashes/` for regex matching
- **External IP from Sync** - Fetch external IP via the sync endpoint
- **App Instance Name Support** - Use qBittorrent's `app_instance_name` as the page title

### Bug Fixes (Selected)

- Fixed "Checking auth status" toast appearing unexpectedly
- Fixed login compatibility with qBittorrent 5.2.0 response format
- Fixed RSS articles showing only in the first matching feed
- Fixed Cookies import not working
- Fixed speed limit unit conversions in Settings/Advanced
- Fixed table view CSS after Vuetify v4 migration
- Fixed PWA magnet link handler after update
- Fixed broken right-click context menu in file content tree
- Fixed login autofill compatibility with password managers
- Fixed paste event blocked on some text boxes
- Fixed lsio-mod invalid permissions for non-root container users
- Fixed `toSorted` polyfill for older browser support
- Fixed category delete confirmation message

### Improvements (Selected)

- Improved backend sync: reduced network requests, reworked sync behaviour
- Improved URL detection across comment fields and metadata
- Active filter chips now toggle off on click
- Right-click menu: hold `Ctrl/Cmd` to keep menu open after clicking an action
- Sidebar: color-coded connection status icon
- Torrent detail title now uses the torrent name
- RSS: all links open in a new tab
- RSS: improved rendering performance with `vue-concurrency`
- Keyboard navigation improvements in file tree (left arrow collapses, spacebar respects selection)
- IPv4 and IPv6 support improvements
- Dashboard scrollbars always visible
- Improved filter sort consistency

---

## Upstream VueTorrent History

AuraTorrent incorporates all changes from VueTorrent up to **v2.33.0** (2026-05-04). Below is a condensed history of key upstream releases:

---

### VueTorrent v2.33.0 - 2026-05-04
- **Settings:** Customizable logout URL for reverse proxy auth
- **Table View:** Column resize support
- **Bug Fix:** Cookies import not working
- **Bug Fix:** qBittorrent 5.2.0 login response handling
- **Bug Fix:** RSS article only showing in first matching feed
- **Improvement:** PWA font caching and cache management improvements

### VueTorrent v2.32.1 - 2026-03-06
- **Bug Fix:** Search Engine UI not receiving updates

### VueTorrent v2.32.0 - 2026-03-02
- `download_path` support for categories
- TorrentDetail: configurable default tab selection
- CookiesManager: allow import from empty state

### VueTorrent v2.31.3 - 2026-01-19
- Bug fix: lsio-mod permissions for non-root users
- Bug fix: right-click text selection on Apple touch devices
- Bug fix: RSS unread status inconsistency
- Bug fix: wrong category delete confirmation message

### VueTorrent v2.31.2 - 2025-12-20
- Bug fix: special characters in tracker URLs when removing
- Improvement: Settings export filename includes name, version, timestamp

### VueTorrent v2.31.1 - 2025-12-09
- Bug fix: login autofill repair
- Bug fix: PWA magnet link handler
- Improvement: sidebar color-coded connection status icon
- Improvement: table view sorting icons updated

### VueTorrent v2.31.0 - 2025-11-10
- AddTorrentDialog: server-side path completion
- Bug fix: TorrentDetail nav button logic

### VueTorrent v2.30.2 - 2025-10-11
- Multiple "Checking auth status" toast fixes
- URL detection improvement
- Login toast timing fix

### VueTorrent v2.30.0 - 2025-09-19
- Filter torrents by download path and save path
- Reduce Motion accessibility toggle
- Sidebar settings backend sync

### VueTorrent v2.29.0 - 2025-08-31
- Regex search query support (`/pattern/flags`)
- External IP from sync endpoint

### Earlier Versions

For detailed history of versions prior to v2.29.0, please refer to the [upstream VueTorrent changelog](https://github.com/VueTorrent/VueTorrent/blob/latest-release/CHANGELOG.md).

---

## Versioning

AuraTorrent uses **Semantic Versioning** (semver):
- **Major** - Breaking changes or complete redesigns
- **Minor** - New features, backward compatible
- **Patch** - Bug fixes and minor improvements

Releases are automated via [Release Please](https://github.com/googleapis/release-please). Each release publishes a `auratorrent.zip` artifact to GitHub Releases.

---

*Back to [Home](Home)*
