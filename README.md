# HGreat's ShellHarbor

SSH terminal for your server – with one-click buttons for the commands you need all the time.
User interface in English, German, Spanish, French and Italian.

- **Terminal in tabs** – several sessions at once, copy & paste (Ctrl+Shift+C/V, right click)
- **Shortcut buttons** – system updates (`apt update`, `upgrade`, list, clean up), Docker (containers, stats, logs, restart, disk usage, prune), status (disk space, memory, uptime/load, processes, temperatures, error log), reboot / shutdown
- **Your own buttons** – any command; `{?Name}` in a command asks for a value on click (safely quoted), optional confirmation before running
- **SSH key login** – ShellHarbor creates its own ed25519 key and installs it on your server once with your password (the password is never stored)
- **Host key check** – the server fingerprint is confirmed once and remembered; you get a warning if it ever changes
- **Files (SFTP)** – browse, upload by drag & drop, download (folders as `.tar.gz`), rename, delete and edit text files right on the server
- **Server load** – live CPU, memory and disk usage of all your servers side by side
- **Several servers** – run one command on many servers at once and see the output per server
- **Search & save** – search the terminal history (Ctrl+Shift+F) and save a session as a text file
- `sudo` asks for your password right in the terminal – nothing is stored

Part of the TuneHarbor family.

- **Windows / Linux app:** download from [Releases](https://github.com/Team-HGreat/shellharbor/releases) – the Windows setup and the Linux AppImage update themselves automatically.
- **Server / NAS:** run it as a Docker container and use it in the browser on any device in your network (see below).

## Docker

The image is available for **x86-64 (amd64)** and **ARM64** (Raspberry Pi 4/5, many NAS):

```
ghcr.io/team-hgreat/shellharbor:latest
```

### docker compose

```yaml
services:
  shellharbor:
    image: ghcr.io/team-hgreat/shellharbor:latest
    container_name: shellharbor
    restart: unless-stopped
    ports:
      - "8559:8559"                    # web UI: https://<server>:8559
      - "8561-8564:8561-8564"          # optional: show http apps (Homepage, Uptime Kuma …) embedded
    environment:
      - SHELLHARBOR_EMBED_PORTS=8561-8564  # optional, same ports as above (host port = container port)
      - SHELLHARBOR_IP=192.168.1.10    # your server's IP (goes into the certificate), optional
      - SHELLHARBOR_HOST=192.168.1.10  # first server entry: address, optional
      - SHELLHARBOR_USER=yourname      # first server entry: user, optional
    volumes:
      - ./shellharbor-data:/data       # SSH key, servers, buttons, password – keep this folder
      - ./shellharbor-certs:/certs     # certificate (created on first start)
```

```
docker compose up -d
```

Then open `https://<your-server>:8559` and accept the certificate warning once.

**Password:** the web UI is always protected by a password. On the first start (no password set yet) the container prints a one-time setup code to its log – `docker logs shellharbor`. Sign in with this code, then choose your password (at least 8 characters). You can change it later under *Einstellungen › Zugang*. You can also set it up front with `SHELLHARBOR_PASSWORD`.
Running without a password is only possible with `SHELLHARBOR_ALLOW_NO_PASSWORD=1` (e.g. behind your own reverse proxy with sign-in) – without it, anyone who can reach the page gets a terminal on your server.

**First connection:** *Einstellungen › Schlüssel › Übertragen* installs ShellHarbor's key on your server with your password, then *Verbinden*.

### Folders

| Path in the container | What it is |
|---|---|
| `/data` | SSH key (`id_ed25519`), servers, buttons, known host keys (`config.json`) and the web password (`web-auth.json`). **Keep this folder** and treat it like an SSH key. |
| `/certs` | HTTPS certificate. Use your own by putting `shellharbor.crt` and `shellharbor.key` here. |

Behind a reverse proxy that already does HTTPS, set `SHELLHARBOR_HTTP=1`.

### Apps and Docker Compose (since 1.2.0)

- **Apps** (left bar): links to all web interfaces on your server. *Einstellungen › Apps › Vom Server einlesen* finds running Docker apps and open web ports. Apps marked *Einbetten* open right inside ShellHarbor as a tab (e.g. Homepage, Uptime Kuma).
  The HTTPS web UI may not show plain-http pages in a frame, so ShellHarbor forwards each embedded http app through its own HTTPS port (`SHELLHARBOR_EMBED_PORTS`, one port per embedded app, only for signed-in users). The desktop app needs nothing extra.
- **Docker Compose**: lists all compose projects; *Aktualisieren* runs `pull` + `up -d` in the terminal, *Bearbeiten* edits the compose file (checked with `docker compose config` before saving, a backup is kept next to it).
- **Copy & paste** in the terminal: selecting copies, Ctrl+C copies a selection (otherwise interrupts), Ctrl+V pastes, right-click opens a menu.

### Update

```
docker compose pull && docker compose up -d
```

Or let [Watchtower](https://containrrr.dev/watchtower/) do it automatically.

## Desktop app

| File | |
|---|---|
| `ShellHarbor-Setup-<version>.exe` | Windows installer, updates automatically |
| `ShellHarbor-Portable-<version>.exe` | Windows, no installation (data next to the .exe) |
| `ShellHarbor-<version>-x86_64.AppImage` | Linux, updates automatically (`chmod +x`, then start) |
| `shellharbor_<version>_amd64.deb` | Debian / Ubuntu package |

The app is not code-signed, so Windows SmartScreen may warn on the first start (*More info → Run anyway*).
The desktop app and the web version each have their own SSH key – install each one once.

© 2026 Team HGreat · team.hgreat@icloud.com
