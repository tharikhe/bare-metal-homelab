# My Bare-Metal Ubuntu Home Server

This is a home server I put together from separate PC parts. I built it to learn Linux, networking, Docker and self-hosting by actually doing them.

It runs Ubuntu Server 26.04 LTS with no desktop and no monitor. I manage it over SSH.

## What it runs

| Service | What I use it for | How it runs |
|---|---|---|
| n8n | Automation workflows | Docker Compose |
| PostgreSQL 16 | Database for n8n | Docker Compose |
| Jellyfin | Streaming my movies and shows | systemd service |
| Samba | Copying files to the server from Windows | systemd service |
| Tailscale | Private remote access, plus a public URL for webhooks | systemd service |
| Hermes Agent | AI agent that I talk to on Telegram | On the server |

## Hardware

| Part | Details |
|---|---|
| CPU | Intel Core i7-4770TE (low power, has Intel graphics) |
| RAM | 8 GB |
| OS drive | 256 GB SSD |
| Media drive | 160 GB HDD, mounted at `/srv/media` |
| Network | Wired Gigabit Ethernet with a static IP |

## How it connects

```mermaid
flowchart LR
    Web[Internet] -->|webhooks over HTTPS| Funnel[Tailscale Funnel]
    Mine[My laptop and phone] -->|private network| TS[Tailscale]
    LAN[Devices at home] -->|home router| Server

    subgraph Server [Home server]
        n8n --> PG[(PostgreSQL)]
        Jellyfin
        Samba
        Hermes[Hermes Agent]
    end

    Funnel --> n8n
    TS --> Server
```

## Why I set it up this way

**PostgreSQL instead of SQLite.** n8n uses SQLite by default. PostgreSQL is better at handling several workflows and webhooks writing at the same time.

**Tailscale instead of port forwarding.** I can SSH in from outside without opening port 22 on my router. Funnel gives n8n a public HTTPS address without a static public IP.

**Comes back on its own.** Power cuts are common here. The BIOS is set to power on when electricity returns, the services start with systemd, and the containers use `restart: unless-stopped`.

## Documentation

- [Build and setup](docs/hardware-build.md): the hardware, BIOS setting, Ubuntu install and running n8n
- [Troubleshooting log](docs/troubleshooting-log.md): three problems I hit and how I fixed them

## Repo layout

```
.
├── docker/n8n-postgres/    Compose file and sample .env
├── docs/                   Setup guide and troubleshooting log
└── networking/             Sample Netplan file for the static IP
```

## Current limits

- I switch the server off at night to save electricity, so workflows and webhooks do not run then.
- The CPU is 4th generation. It can hardware transcode H.264, but not HEVC (H.265).
- The n8n image uses the `latest` tag, so an update can change behaviour.
- There is no backup script in this repo yet.

Passwords, tokens and private hostnames are not included in this repo.
