# 📦 Installation Guide

This page covers every method for installing AuraTorrent as your qBittorrent WebUI.

---

## Prerequisites

| Requirement | Minimum Version | Notes |
|---|---|---|
| **qBittorrent** | 4.4.0 | 5.x recommended for full API support |
| **qBittorrent Web UI** | Enabled | Options → Web UI → Enable |
| **Browser** | Chrome 90+ / Firefox 88+ / Safari 15+ | For PWA install, Chrome/Edge recommended |

> **Note:** AuraTorrent communicates exclusively through the official qBittorrent WebUI HTTP API. No server-side components or plugins are required beyond the release ZIP.

---

## Method 1: Manual Installation (Recommended)

This is the simplest and most common installation method.

### Step 1: Download the Latest Release

```bash
# Linux / macOS
wget https://github.com/BiosSystem/AuraTorrent/releases/latest/download/auratorrent.zip

# Windows PowerShell
Invoke-WebRequest -Uri "https://github.com/BiosSystem/AuraTorrent/releases/latest/download/auratorrent.zip" -OutFile "auratorrent.zip"
```

Or download directly from the [Releases page](https://github.com/BiosSystem/AuraTorrent/releases/latest).

### Step 2: Extract the Archive

```bash
# Linux / macOS - extract to a directory qBittorrent can access
unzip auratorrent.zip -d /opt/auratorrent

# Windows (PowerShell)
Expand-Archive -Path auratorrent.zip -DestinationPath C:\auratorrent
```

### Step 3: Configure qBittorrent

1. Open qBittorrent
2. Go to **Tools → Options** (or **Preferences** on macOS)
3. Navigate to **Web UI**
4. Check **✅ Use alternative Web UI**
5. Set the **Files location** to the folder where you extracted AuraTorrent (e.g. `/opt/auratorrent` or `C:\auratorrent`)
6. Click **Apply** then **OK**
7. Open your browser and navigate to `http://localhost:8080` (or your configured port)

> **Tip:** If qBittorrent is running as a service, make sure the service user has read access to the extracted folder.

---

## Method 2: Docker (via linuxserver/qbittorrent)

AuraTorrent ships a minimal `FROM scratch` Docker image containing only the built static assets.

### Using Docker Compose (Recommended)

The project includes a ready-to-use `docker-compose.yml`:

```yaml
services:
  qbit:
    image: linuxserver/qbittorrent:latest
    container_name: qbit
    restart: unless-stopped
    environment:
      - PUID=1000
      - PGID=1000
      - UMASK_SET=022
      - TZ=Europe/London
      - WEBUI_PORT=8080
      - DOCKER_MODS=ghcr.io/biosystem/auratorrent-lsio-mod:latest
    volumes:
      - ./docker/config:/config
      - ./docker/downloads:/downloads
    ports:
      - '8080:8080'
      - '6881:6881'
      - '6881:6881/udp'
```

```bash
docker compose up -d
docker compose logs -f qbit
```

The LSIO Docker Mod will automatically download, install, and configure AuraTorrent on container startup, setting the WebUI path for you.

### Using the Minimal Scratch Image

If you prefer to mount assets manually:

```dockerfile
# In your Dockerfile
COPY --from=ghcr.io/biosystem/auratorrent:latest /auratorrent /config/qBittorrent/webui
```

---

## Method 3: Nightly / Pre-release Builds

Nightly builds are automatically generated from the `main` branch on every commit via GitHub Actions.

### Download Nightly

```bash
# Using GitHub CLI
gh release download --repo BiosSystem/AuraTorrent --pattern "auratorrent.zip" --dir ./nightly

# Using curl
curl -L "https://github.com/BiosSystem/AuraTorrent/releases/download/nightly/auratorrent.zip" \
     -o auratorrent-nightly.zip
```

> ⚠️ **Warning:** Nightly builds may contain unstable features or breaking changes. Use in production at your own risk.

### Nightly with Docker Mod

```yaml
environment:
  - DOCKER_MODS=ghcr.io/biosystem/auratorrent-lsio-mod:nightly
```

---

## Method 4: Build from Source

For developers or those who want a custom build. See the [Development](Development) page for full details.

```bash
git clone https://github.com/BiosSystem/AuraTorrent.git
cd AuraTorrent
npm install
npm run build
# Output will be in ./auratorrent/
```

---

## PWA Installation (Mobile & Desktop)

AuraTorrent is a full Progressive Web App. Once running in your browser, install it as a native-like app:

### iOS / iPadOS
1. Open **Safari** and navigate to your AuraTorrent instance
2. Tap the **Share** button (□↑)
3. Select **Add to Home Screen**
4. Name it and tap **Add**

### Android
1. Open **Chrome** and navigate to your AuraTorrent instance
2. Tap the **⋮ menu** → **Add to Home Screen**
3. Or wait for the install prompt banner

### Desktop (Chrome / Edge)
1. Navigate to your AuraTorrent instance
2. Click the **install icon** (➕) in the address bar
3. Click **Install**

> **Magnet Links on Android:** AuraTorrent registers as a `magnet:` URI handler. Tapping a magnet link in any app will open AuraTorrent directly.

---

## Connecting to a Remote qBittorrent

### Same-Machine Setup
Navigate to `http://localhost:8080` - no extra configuration needed.

### Remote / Seedbox Setup

1. In qBittorrent **Options → Web UI**, configure the listening address and port
2. Set up a reverse proxy (nginx / Caddy / Traefik) to expose it over HTTPS

#### Example Nginx Config

```nginx
server {
    listen 443 ssl http2;
    server_name torrent.yourdomain.com;

    ssl_certificate     /etc/letsencrypt/live/torrent.yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/torrent.yourdomain.com/privkey.pem;

    location / {
        proxy_pass         http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header   Upgrade $http_upgrade;
        proxy_set_header   Connection "upgrade";
        proxy_set_header   Host $host;
        proxy_set_header   X-Real-IP $remote_addr;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header   X-Forwarded-Proto $scheme;
    }
}
```

#### Example Caddy Config

```caddyfile
torrent.yourdomain.com {
    reverse_proxy localhost:8080
}
```

---

## Updating AuraTorrent

### Manual Update
1. Download the new release ZIP
2. Extract it, **overwriting** the previous files in the same directory
3. Hard-refresh your browser (`Ctrl+Shift+R` / `Cmd+Shift+R`)

### Docker Update
```bash
docker compose pull
docker compose up -d --force-recreate
```

### In-App Update Check
Go to **Settings → AuraTorrent → Check for updates**. If a new version is available, a button will appear to trigger an in-app update (requires the backend component to be running).

---

## Uninstalling

1. In qBittorrent **Options → Web UI**, uncheck **Use alternative Web UI**
2. Click **Apply**
3. Delete the AuraTorrent folder
4. Restart qBittorrent if needed

---

*Need help? Check the [FAQ](FAQ) or [open an issue](https://github.com/BiosSystem/AuraTorrent/issues).*
