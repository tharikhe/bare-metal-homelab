# Troubleshooting Log

Three real problems from getting this server stable.

---

## 1. SSH freezing and heavy packet loss

**Problem.** SSH kept freezing, and `apt` and DNS lookups failed. `ping 8.8.8.8` lost every packet, even though the server had a local IP (`192.168.1.9`).

**Finding the cause.** I pinged the router (`ping 192.168.1.1`) to take the internet out of the picture. Replies took **2,700 to 10,800 ms** with over 83% packet loss. On a local network it should be a few milliseconds. I checked the links with `ip -br link` and tried other USB ports. The problem was the cheap USB Wi-Fi dongle (Realtek `RTL8188FTV`), which was overheating and dropping the connection.

**Fix.** Removed the dongle and ran an Ethernet cable to the router. Ping settled at about 20 ms with no packet loss.

**Lesson.** Ping the router first. It tells you whether the problem is inside your network or outside it.

---

## 2. No IPv4 address after moving to Ethernet

**Problem.** `ping www.google.com` worked over IPv6, but `ip -4 -br addr` showed no IPv4 address on `enp2s0`. Some tools failed with `Temporary failure in name resolution`.

**Finding the cause.** In `/etc/netplan/00-installer-config.yaml`, `dhcp4: true` was only set under the old `wifis:` section. The `enp2s0` entry had a MAC address and no IP settings.

**Fix.** Removed the `wifis:` block, which also stops Ubuntu waiting at boot for the missing dongle. Then gave `enp2s0` a static address:

- IP: `192.168.1.6/24`
- Gateway: `192.168.1.1`
- DNS: `8.8.8.8` and `1.1.1.1`

Ran `sudo netplan apply` and restarted `systemd-resolved` and `tailscaled`. `ping -4` and local SSH both worked.

**Lesson.** Changing the hardware does not move the network settings to the new interface.

---

## 3. SSH over Tailscale timed out, but Jellyfin loaded

**Problem.** Local SSH worked and Jellyfin opened through its Tailscale URL, but SSH to the server's Tailscale IP (`100.x.x.x`) timed out.

**Finding the cause.** `tailscale status` showed the server and my phones, but not my Windows laptop. Jellyfin still loaded because **Funnel** publishes a web address on the public internet. A `100.x.x.x` address only works from devices signed into the same tailnet.

**Fix.** Signed in to Tailscale on the laptop. SSH connected right away.

**Lesson.** A working Funnel URL does not mean your device is on the tailnet.
