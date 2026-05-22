<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Share+Tech+Mono&weight=bold&size=34&duration=3000&pause=1000&color=00FF72&center=true&vCenter=true&width=435&lines=AuraTorrent;Next-Gen+WebUI;BiosSystem+Kernel" alt="AuraTorrent" />
</p>

<p align="center">
  <img src="https://img.shields.io/github/v/release/BiosSystem/AuraTorrent?color=00ff72&style=flat-square" alt="Version">
  <img src="https://img.shields.io/badge/qBittorrent-4.4%2B-blue?style=flat-square" alt="qBittorrent">
  <img src="https://img.shields.io/github/license/BiosSystem/AuraTorrent?style=flat-square" alt="License">
  <img src="https://img.shields.io/github/stars/BiosSystem/AuraTorrent?style=flat-square&color=00ff72" alt="Stars">
  <img src="https://img.shields.io/badge/Vue-3-42b883?style=flat-square&logo=vue.js" alt="Vue 3">
  <img src="https://img.shields.io/badge/TypeScript-5-3178c6?style=flat-square&logo=typescript" alt="TypeScript">
  <img src="https://img.shields.io/badge/Vite-7-646cff?style=flat-square&logo=vite" alt="Vite">
</p>

---

**AuraTorrent** is a beautiful, lightning-fast, open-source WebUI for [qBittorrent](https://www.qbittorrent.org/). Built on **Vue 3**, **Vite**, and **TypeScript**, it reimagines the seedbox experience with dynamic scheduling, real-time telemetry HUDs, a live theme editor, and deep customization — all wrapped in a glassmorphic design language.

---

## 📖 Wiki Navigation

| Page | Description |
|---|---|
| [🏠 Home](Home) | You are here — overview, badges, quick links |
| [📦 Installation](Installation) | qBittorrent setup, Docker, nightly builds |
| [⚙️ Configuration](Configuration) | All settings, environment variables, options |
| [✨ Features](Features) | SpeedTicker, BandwidthScheduler, ThemeLab, B-I-O-S HUD |
| [🛠️ Development](Development) | Dev setup, project structure, contributing |
| [❓ FAQ](FAQ) | Common questions & troubleshooting |
| [📋 Changelog](Changelog) | Version history |
| [🔒 Security](Security) | Security architecture, sandboxing, guidelines |
| [⚙️ Workflows](Workflow-How-To) | GitHub Actions workflows guide, building & releases |

---

## ✨ Why AuraTorrent?

Unlike the standard qBittorrent WebUI or even most alternatives, AuraTorrent ships **next-generation features** that power users have been asking for:

| Feature | Description |
|---|---|
| **⚡ Speed Ticker HUD** | Press `Ctrl+Shift+T` to summon a floating, always-on-top sparkline graph of live I/O speeds |
| **📊 Bandwidth Scheduler Matrix** | A 7×24 visual heatmap to paint your bandwidth schedule — the UI auto-throttles qBittorrent |
| **🎨 AuraTheme Engine** | Live CSS variable editor — tweak glassmorphism, neon glow, and accent colors, then export to JSON |
| **🖥️ B-I-O-S Easter Egg** | Type `B`, `I`, `O`, `S` anywhere to unlock the BiosSystem Kernel Diagnostic HUD |
| **📱 PWA Support** | Install as a native app on iOS, Android, or desktop |
| **🔄 Multi-Daemon Switcher** | Connect and switch between multiple qBittorrent instances |

---

## 📊 Feature Matrix

| Feature | AuraTorrent | VueTorrent | Default UI |
|---|:---:|:---:|:---:|
| **Mobile PWA Support** | ✅ | ✅ | ❌ |
| **Multi-Daemon Switcher** | ✅ | ❌ | ❌ |
| **Visual Bandwidth Heatmap** | ✅ | ❌ | ❌ |
| **Live Theme Editor Lab** | ✅ | ❌ | ❌ |
| **Speed Ticker HUD** | ✅ | ❌ | ❌ |
| **OLED Theme** | ✅ | ✅ | ❌ |
| **Table Column Resize** | ✅ | ✅ | ❌ |
| **RSS Feed Manager** | ✅ | ✅ | ✅ |
| **Built-in Search Engine** | ✅ | ✅ | ✅ |
| **Torrent Creator** | ✅ | ✅ | ✅ |
| **Reduce Motion Toggle** | ✅ | ✅ | ❌ |
| **Regex Search Queries** | ✅ | ✅ | ❌ |

---

## 🖥️ Platform Support

| Platform | Support | Notes |
|---|:---:|---|
| **Windows / macOS / Linux** | ✅ Native | Works in any modern desktop browser |
| **iOS / iPadOS** | ✅ PWA | Add to Home Screen for a native-like experience |
| **Android** | ✅ PWA | Install via Chrome; handles `magnet:` links directly |
| **Docker / Seedboxes** | ✅ Supported | Mount into your container's WebUI folder |

---

## 🔒 Security Fixes & Information
- **Zero-Vulnerability Baseline**: Continuously audited dependencies ensure `npm audit` reports 0 vulnerabilities.
- **Strict WebUI Sandboxing**: Enforces restricted browser-level API execution and local storage scopes.
- **VueTorrent Parity**: Includes upstream security fixes and UI patches ported directly from the latest VueTorrent pull requests.

For detailed security guidelines and disclosure policies, see the [Security Architecture](Security) page.

## 📊 Feature Matrix Comparison

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/BiosSystem/AuraTorrent/images/frame01.png" width="800" alt="AuraTorrent Dashboard Overview" />
</p>

---

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/BiosSystem/AuraTorrent/images/frame02.png" width="800" alt="AuraTorrent Dropdown & Theming" />
</p>

How does AuraTorrent compare to other popular WebUIs like VueTorrent, Flood, and the Default UI?

| Feature | AuraTorrent | VueTorrent | Flood | Default UI |
|---|:---:|:---:|:---:|:---:|
| **Modern Neon Glassmorphism UI** | ✅ | ❌ | ❌ | ❌ |
| **Mobile Responsive (PWA)** | ✅ | ✅ | ✅ | ❌ |
| **Telegram Companion Bot (AuraBot)**| ✅ | ❌ | ❌ | ❌ |
| **Live Theme Editor Lab** | ✅ | ❌ | ❌ | ❌ |
| **Multi-Daemon Switcher** | ✅ | ❌ | ❌ | ❌ |
| **Visual Bandwidth Heatmap** | ✅ | ❌ | ❌ | ❌ |
| **Global Speed Ticker HUD** | ✅ | ❌ | ❌ | ❌ |

## 📦 Getting Started

```bash
# Download latest release
wget https://github.com/BiosSystem/AuraTorrent/releases/latest/download/auratorrent.zip
unzip auratorrent.zip -d /path/to/qbittorrent/webui
```

Then in qBittorrent: **Options → Web UI → Use alternative Web UI** → point to the folder.

→ See the full [Installation Guide](Installation) for Docker, manual, and nightly builds.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Framework** | Vue 3 (Composition API) |
| **Build Tool** | Vite 7 |
| **Language** | TypeScript 5 |
| **UI Library** | Vuetify 4 |
| **State Management** | Pinia 3 |
| **Charts** | ApexCharts + vue3-apexcharts |
| **Rendering** | PixiJS 8 (canvas/WebGL graphics) |
| **HTTP Client** | Axios |
| **i18n** | vue-i18n 11 |
| **PWA** | vite-plugin-pwa |
| **Testing** | Vitest + @vue/test-utils |

---

## 🙏 Attribution & Credits

AuraTorrent is built upon the open-source PWA foundation of **[VueTorrent](https://github.com/VueTorrent/VueTorrent)**. We honor and attribute the core architecture to **WDaan** and the VueTorrent contributor community.

- **Original Repository**: [VueTorrent](https://github.com/VueTorrent/VueTorrent)
- **License**: GPL-3.0

---

*Copyright © 2026 BiosSystem | Powered by BiosSystem Kernel*
