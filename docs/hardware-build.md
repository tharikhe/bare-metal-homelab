# Build and Setup

## The hardware

I assembled the server myself: motherboard, Intel Core i7-4770TE, 8 GB RAM, power supply, a 256 GB SSD and a 160 GB HDD.

I chose the i7-4770TE because it is a low power desktop chip, and it has Intel graphics that Jellyfin can use for transcoding.

## BIOS: power on after a power cut

KSEB power cuts happen often where I live, and someone at home can also switch off the wall socket by mistake. I did not want to walk over and press the power button every time.

In the BIOS power settings I changed **Restore AC Power Loss** from `Power Off` to `Power On`.

Now the PC starts as soon as power returns. After Ubuntu boots:

1. Netplan brings up the wired connection with its static IP.
2. systemd starts SSH, Tailscale, Jellyfin and Samba.
3. Docker starts n8n and PostgreSQL.

The whole thing is back in under a minute.

## Ubuntu and storage

1. Installed Ubuntu Server on the SSD and enabled OpenSSH during install, so the monitor and keyboard could be removed.
2. Formatted the HDD and mounted it permanently at `/srv/media`. Large files stay off the OS drive.
3. Set up Samba to share `/srv/media`, so I can upload files from my Windows laptop.
4. Installed Docker and Docker Compose.

## Static IP

The sample file is [`networking/00-installer-config.yaml.example`](../networking/00-installer-config.yaml.example). Change the interface name, address and gateway to match your network.

```bash
sudo cp networking/00-installer-config.yaml.example /etc/netplan/00-installer-config.yaml
sudo chmod 600 /etc/netplan/00-installer-config.yaml
sudo netplan apply
```

If you are connected over SSH and the IP changes, the session will drop.

## Running n8n and PostgreSQL

```bash
cd docker/n8n-postgres
cp .env.example .env
nano .env              # set a strong password and your Tailscale hostname
docker compose up -d
docker compose ps      # check that both containers are up
```

## Remote access with Tailscale

First, make n8n available only to your own Tailscale devices:

```bash
sudo tailscale serve --bg 5678
```

Open `https://your-server-name.your-tailnet.ts.net` and create the n8n owner account.

After that, if you need webhooks from the internet, turn on Funnel:

```bash
sudo tailscale funnel --bg 5678
```

Funnel makes the n8n login page public too, not only the webhooks. Use a strong password and turn on two-factor authentication.
