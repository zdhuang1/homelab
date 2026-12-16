# Home Lab

A self-hosted home lab running on my Windows 11 gaming PC, built to learn Docker, Linux and networking hands-on. Four services run in Docker Compose inside WSL2, capped so they never get in the way of gaming, and I reach them from my phone and laptop through Tailscale with **zero ports opened on my router**.

**Hardware:** Ryzen 5 3600 · RTX 2060 · 16 GB RAM · Windows 11 + WSL2 (Ubuntu)

## Architecture

```mermaid
flowchart LR
  subgraph Clients[My devices on the tailnet]
    Mac[Mac laptop]
    Phone[Phone]
  end
  subgraph PC[Windows 11 gaming PC]
    subgraph WSL[WSL2 Ubuntu · 6 GB / 4 CPU cap]
      TS[tailscaled + tailscale serve]
      subgraph Docker[Docker Engine · network: homelab]
        HP[Homepage :3000]
        PT[Portainer :9443]
        UK[Uptime Kuma :3001]
        JF[Jellyfin :8096]
      end
    end
    Media[(D:\Media)]
  end
  Mac -- WireGuard --> TS
  Phone -- WireGuard --> TS
  TS -- 127.0.0.1 --> HP & PT & UK & JF
  JF -- read-only --> Media
```

## Services

| Service | What it does | Port | Limits |
|---|---|---|---|
| [Homepage](https://gethomepage.dev) | Dashboard linking everything | 3000 | 0.5 CPU / 256 MB |
| [Portainer CE](https://www.portainer.io) | Web UI for managing containers | 9443 | 0.5 CPU / 256 MB |
| [Uptime Kuma](https://github.com/louislam/uptime-kuma) | Monitors that each service is up | 3001 | 0.5 CPU / 384 MB |
| [Jellyfin](https://jellyfin.org) | Streams my media library | 8096 | 3 CPU / 2 GB |
| [AdGuard Home](https://adguard.com/adguard-home/overview.html) | Blocks ads and trackers for my tailnet devices | 53 (Tailscale IP only), admin 3002 | 0.5 CPU / 256 MB |

All ports bind to `127.0.0.1` only, except AdGuard DNS (port 53), which binds only to the PC Tailscale IP. Nothing listens on the LAN or the internet.

## Design decisions

- **Docker Engine inside WSL2, not Docker Desktop.** More hands-on Linux (systemd, users, permissions) and less background overhead on a gaming PC.
- **Tailscale instead of port forwarding.** Remote access over WireGuard to my own devices only. `tailscale serve` gives each service HTTPS on the tailnet, and the router stays fully closed.
- **Gaming comes first.** `.wslconfig` caps the whole WSL2 VM (memory, CPUs, swap), and Compose `deploy.resources.limits` caps each container inside that, so a busy Jellyfin transcode can't starve a game.
- **Config in git, secrets out of git.** Real values (paths, hostnames, IDs) live in a git-ignored `.env`. `.env.example` documents the keys with placeholders, and Homepage reads the hostname through a `HOMEPAGE_VAR_*` variable.
- **Data in named volumes.** Service databases live outside the repo, so the repo stays small and never contains user data.

## Setup

Requires Windows 11 with WSL2 (Ubuntu), Docker Engine and Docker Compose installed in Ubuntu.

```bash
git clone git@github.com:zdhuang1/homelab.git ~/homelab
cd ~/homelab
cp .env.example .env
nano .env            # fill in your own values
chmod 600 .env
docker compose up -d
```

Then open `http://localhost:3000` on the PC. For remote access, install Tailscale in WSL and run `tailscale serve --bg` for each port.

## Security

- No router ports opened. Remote access only through Tailscale (no Funnel).
- Every container port bound to `127.0.0.1`, except AdGuard DNS on the Tailscale IP.
- Secrets and personal values kept in `.env` (git-ignored, `chmod 600`).
- Media mounted **read-only** into Jellyfin.
- Only Portainer gets the Docker socket, since it needs it to manage containers.
- Containers have CPU and memory limits.

## What I learned

- Containers on the same Docker network find each other by name (Uptime Kuma checks `http://jellyfin:8096`), so nothing needs to be exposed just for internal traffic.
- Binding a port to `127.0.0.1` instead of `0.0.0.0` keeps a service off the LAN entirely; Tailscale then becomes the only way in from outside.
- WSL2 is a real VM: `.wslconfig` caps its total RAM and CPUs, and Compose limits split that budget per container.
- Keeping config in git and secrets in a git-ignored `.env` (with a committed `.env.example`) makes a repo safe to publish.

## Next steps

- [ ] Add my Mac to the tailnet
- [ ] Automated backups of the named volumes
- [ ] Pin image versions and update with Renovate or Diun
