# ❓ FAQ & Troubleshooting

Common questions and solutions for AuraTorrent.

---

## General Questions

### What is AuraTorrent?

AuraTorrent is an open-source alternative WebUI for [qBittorrent](https://www.qbittorrent.org/). It replaces the default qBittorrent web interface with a feature-rich, visually polished Vue 3 application.

### Is AuraTorrent free?

Yes, completely free and open source under the **GPL-3.0 license**.

### Does AuraTorrent replace qBittorrent?

No. AuraTorrent is only the **web user interface**. qBittorrent must be installed and running — AuraTorrent communicates with it via the official qBittorrent WebUI API.

### What version of qBittorrent is supported?

| qBittorrent Version | Support Level |
|---|---|
| 4.4.x | ✅ Fully supported |
| 5.0.x | ✅ Fully supported |
| 5.1.x | ✅ Fully supported (cookies manager, forced state, external IP) |
| 5.2.0+ | ✅ Fully supported (API key authentication) |
| < 4.4 | ⚠️ Limited — some features unavailable |

### Can I use AuraTorrent on mobile?

Yes! AuraTorrent is a Progressive Web App (PWA). On iOS, add to Home Screen via Safari. On Android, install via Chrome. It handles `magnet:` links and `.torrent` files natively.

---

## Installation Issues

### The WebUI shows "Page not found" after installation

Make sure:
1. In qBittorrent **Options → Web UI**, the **Files location** path points to the extracted `auratorrent` folder (not a parent or subfolder)
2. The folder contains `index.html` at its root
3. qBittorrent has read permission on the folder
4. You've clicked **Apply** after changing the path

### I get "Unauthorized" or "403 Forbidden"

This usually means qBittorrent's IP-based access control is blocking you.

**Fix:** In qBittorrent → **Options → Web UI → IP Subnets Whitelist**, add your client's subnet (e.g. `192.168.1.0/24`), or disable IP-based access control entirely if on a trusted network.

### I see the default qBittorrent UI, not AuraTorrent

Double-check that **"Use alternative Web UI"** is checked in qBittorrent **Options → Web UI**. Also verify the path is correct and doesn't have a trailing slash issue.

### Docker: The WebUI doesn't change after setting up the mod

1. Check container logs: `docker compose logs -f qbit`
2. Ensure the `DOCKER_MODS` environment variable is correct
3. Try a full container recreation: `docker compose down && docker compose up -d`

---

## Authentication & Login Issues

### I can't log in — password not accepted

The default qBittorrent credentials are `admin` / `adminadmin`. If you've changed them and forgotten, you'll need to reset via the qBittorrent desktop app or by editing `qBittorrent.conf`.

### Login works but redirects back to login immediately

This is often a cookie/session issue with reverse proxies. Ensure your reverse proxy:
1. Passes the `Host` header correctly: `proxy_set_header Host $host;`
2. Does **not** strip cookies
3. Uses a consistent scheme (http vs https) — mixing causes SameSite cookie issues

### "Checking auth status" toast keeps appearing

This typically means the API is returning an unexpected response. Check:
1. qBittorrent is actually running (`curl http://localhost:8080/api/v2/app/version`)
2. The qBittorrent version is 4.4+ (older versions have a different login response format)
3. If on qBittorrent 5.2.0+, check if the API key authentication mode is enabled

### How do I use API key authentication (qBittorrent 5.2.0+)?

1. In qBittorrent → **Options → Web UI**, generate an API key
2. In AuraTorrent → **Settings → Web UI**, enter the API key
3. Save and reconnect

---

## Feature Questions

### How do I activate the Speed Ticker HUD?

Press **`Ctrl + Shift + T`** anywhere in the UI. Press it again to dismiss.

### How do I activate the B-I-O-S Easter Egg?

Type the four letters **B**, **I**, **O**, **S** in sequence on your keyboard (they must be the last 4 keys pressed consecutively). A modal HUD will appear. Click anywhere on it to dismiss.

### The Bandwidth Scheduler isn't changing my speed limits

1. Make sure the scheduler is **enabled** (there's a master toggle)
2. Verify the current time falls within a scheduled interval
3. Check that AuraTorrent is open in a browser tab — the scheduler runs client-side
4. Verify qBittorrent is responding to API calls (check the browser console for errors)

> **Note:** The scheduler runs entirely in the browser tab. If you close the tab, scheduling stops. For persistent scheduling, consider qBittorrent's built-in scheduler in **Options → Speed**.

### How do I export/import my settings?

Go to **Settings → AuraTorrent → Export Settings** / **Import Settings**. The export is a JSON file containing all localStorage preferences, named with the app name, version, and timestamp.

### Can I use multiple qBittorrent instances?

Yes! Use the **Multi-Daemon Switcher** in the top navigation. Add multiple instances with their respective URLs and credentials. You can switch between them instantly.

### Does AuraTorrent support i2p torrents?

Settings for i2p are exposed in **Settings → qBittorrent → Advanced** (for qBittorrent versions that support i2p). AuraTorrent itself doesn't do any i2p networking.

---

## Performance Issues

### The dashboard feels slow with many torrents

Try these optimizations:
- Reduce the **Refresh Interval** (it defaults to 2000ms — increasing it to 5000ms reduces API load)
- Enable **Infinite Scroll** if you have many torrents (or reduce **Pagination Size**)
- Disable unused sidebar widgets
- Use **Table View** instead of Grid view for large collections

> ⚠️ Warning: Setting a very high pagination value (1000+) will cause performance issues. AuraTorrent shows a warning when this threshold is exceeded.

### The speed graph stutters

- Enable **Reduce Motion** in Settings to disable non-essential animations
- Check your browser's hardware acceleration settings

---

## UI / Display Issues

### The theme isn't applying correctly after a Vuetify update

Try clearing `localStorage`:
```js
// In the browser console
localStorage.removeItem('webuiSettings')
location.reload()
```

### Text is overflowing or not displaying correctly

Check your browser zoom level (should be 100%). AuraTorrent is designed for 1x zoom. Some long strings (comments, paths) now have word-wrap applied — ensure you're on the latest version.

### The sidebar filters aren't updating after adding a tag/category

This is a sync issue. Try clicking the **Refresh** button or waiting for the next maindata sync cycle (default: 2 seconds).

---

## Browser & PWA Issues

### The PWA install option isn't appearing

- Must be served over **HTTPS** (or `localhost`) for PWA install to be available
- Chrome requires a valid manifest + service worker — both are included in AuraTorrent's build
- On iOS, PWA install is only available in Safari (not Chrome on iOS)

### After updating AuraTorrent, I still see the old version

Hard-refresh your browser: **`Ctrl + Shift + R`** (Windows/Linux) or **`Cmd + Shift + R`** (macOS). For PWA installs, the service worker needs to update — close all tabs and reopen.

### Paste (`Ctrl+V`) isn't working in some input fields

This was a known issue that has been fixed. If you're still experiencing it, ensure you're on the latest release. The fix ensures paste events are not blocked on text input elements.

---

## Contributing & Development

### How do I report a bug?

[Open an issue](https://github.com/BiosSystem/AuraTorrent/issues) with:
- AuraTorrent version (visible in **Settings → About**)
- qBittorrent version
- Browser and OS
- Steps to reproduce
- Browser console errors (F12 → Console)
- For crashes, the full `vuetorrent_debug` data (Settings → Extract Debug Info)

### How do I request a feature?

Open a [feature request issue](https://github.com/BiosSystem/AuraTorrent/issues/new) describing the use case and desired behavior.

### How do I add a translation?

1. Copy `src/locales/en.json`
2. Create `src/locales/YOUR_LANGUAGE_CODE.json`
3. Translate all values (keys must remain unchanged)
4. Add your language to the language selector in `src/constants/vuetorrent/`
5. Submit a PR!

---

## Credits & Legal

### Is AuraTorrent a fork of VueTorrent?

AuraTorrent is built **upon the open-source foundation of VueTorrent**. Core architecture and many components originate from [VueTorrent](https://github.com/VueTorrent/VueTorrent) by WDaan. AuraTorrent adds unique features (SpeedTicker, BandwidthScheduler, AuraTheme Engine, B-I-O-S HUD) and a distinct visual identity.

Both projects are GPL-3.0 licensed.

### Who maintains AuraTorrent?

AuraTorrent is maintained by the **BiosSystem** open source community. See [CREDITS.md](https://github.com/BiosSystem/AuraTorrent/blob/main/CREDITS.md) for the full attribution list.

---

*Back to [Home](Home) | Still stuck? [Open an issue](https://github.com/BiosSystem/AuraTorrent/issues)*
