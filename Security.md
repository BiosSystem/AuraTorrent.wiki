# Security Architecture

AuraTorrent prioritizes security in its design. As a frontend WebUI for qBittorrent, the app runs within the security boundaries of the user's web browser while interfacing with the remote daemon.

---

## 1. WebUI Sandboxing & Isolation
- **Client-Side Execution**: AuraTorrent is a pure client-side application (compiled Vue 3 / HTML / JS). It does not run server-side code under the client context.
- **Local Storage Isolation**: Torrent list caching and theme configurations are isolated in the browser's Local Storage, sandboxed per origin.

## 2. API Communication & CSRF Protection
- **CORS Policies**: Cross-Origin Resource Sharing (CORS) is configured by the parent qBittorrent daemon. AuraTorrent operates strictly within these limits.
- **API Token Scoping**: All API calls utilize standard session headers. To mitigate Cross-Site Request Forgery (CSRF) risks:
  - Host AuraTorrent on the same origin (IP/Port) as the qBittorrent daemon where possible.
  - Enable **CSRF Protection** in qBittorrent settings (`Options -> WebUI -> Enable Cross-Site Request Forgery (CSRF) protection`).

## 3. HTTPS Deployment Guidelines
We strongly recommend deploying AuraTorrent behind an SSL/TLS reverse proxy (such as Nginx, Caddy, or Traefik) to protect login credentials and session keys in transit.

## 4. Reporting Issues
For security-related issues, please do not open GitHub issues. Email our security team at `security@bios_system.io` to ensure coordinated disclosure.
