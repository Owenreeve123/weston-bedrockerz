# Weston Bedrockerz — phone app install

## 1. Put it on the Proxmox server (Docker)
Copy this folder to the machine/LXC that runs Docker (same one as Sleep Studio), e.g. `/opt/weston-bedrockerz`, then:

    cd /opt/weston-bedrockerz
    docker compose up -d --build

Check: http://<server-ip>:8090 shows the game.

## 2. Give it an HTTPS link (needed for phones to install it)
On the same machine (it already has Tailscale for Sleep Studio):

    # Only devices on your Tailscale:
    tailscale serve --bg --https=8443 http://127.0.0.1:8090
    # OR public link so staff phones work without Tailscale:
    tailscale funnel --bg --https=8443 http://127.0.0.1:8090

Your link: `https://<machine-name>.<your-tailnet>.ts.net:8443/`  (`tailscale serve status` shows it)

## 3. Install on the phone (Samsung / Android)
1. Open the link in **Chrome**.
2. Tap **⋮ → Add to home screen → Install** (or the "Install app" banner).
3. Open **Bedrockerz** from the home screen: full screen, landscape, works offline.

iPhone: open in Safari → Share → Add to Home Screen.

## Updating
Replace `index.html`, change `VERSION` in `sw.js` (e.g. wbz-v4), then `docker compose up -d --build`.
Phones get the new version next time they open the app online.

## Note
Scores and achievements are saved on each phone separately until the shared server version (Stage 4).
