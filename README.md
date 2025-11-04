# Proxmox_Tailscale_Access

# Remote Virtual Lab: Proxmox Access via Tailscale

This repository documents my setup of secure, remote access to my Proxmox Virtual Environment (PVE) host using **Tailscale** (a Zero Trust VPN).

## Why I Built This

I installed Proxmox as an OS on my server, then installed a Linux ISO and used Proxmox to set it up as my desktop. Initially, I could only access it from my local network, but I wanted to access the server even when I wasn't home so I could use any kind of OS whenever I wanted to - maybe for CTFs or anything else.

I tried RDP first, but it was slow and RDP only allows me to remote access one desktop at a time. I thought it would be way better if I could just access Proxmox directly - then every desktop would be in one place and it would be way faster too. So I used Tailscale to get an IP for my Proxmox server, and now it's possible to connect to it from outside my home network.

This configuration centralizes management of all virtual machines (VMs) and containers, providing secure, ubiquitous access to my entire virtual lab infrastructure from anywhere.

---

## Prerequisites

Before starting, I ensured I had:

- Proxmox VE installed on my server
- Root access to the Proxmox host (via SSH or console)
- A Tailscale account ([sign up here](https://tailscale.com))
- Basic command-line knowledge

---

## Architecture Overview

```
┌─────────────────┐         ┌──────────────┐         ┌─────────────────┐
│  Remote Device  │────────▶   Tailscale   ◀────────│  Proxmox Host   │
│  (My Laptop)    │         │   Network    │         │  + VMs/LXCs     │
└─────────────────┘         └──────────────┘         └─────────────────┘
     100.x.x.x                Zero Trust VPN              100.x.x.x
```

This setup provides:
- End-to-end encrypted connections
- Access from any network (home, coffee shop, cellular)
- Direct connectivity without port forwarding
- Zero Trust network security model

---

## Installation Steps

### 1. Update System and Fix Repository Errors

I executed all commands directly on my Proxmox host as the `root` user.

#### Disable Enterprise Repository

```bash
nano /etc/apt/sources.list.d/pve-enterprise.list
```

Inside nano, I commented out the enterprise repository line by adding `#` at the beginning:

```bash
# deb https://enterprise.proxmox.com/debian/pve bookworm pve-enterprise
```

**Save and exit:** I pressed `Ctrl+X`, then `Y`, then `Enter`.

#### Enable No-Subscription Repository

```bash
echo "deb http://download.proxmox.com/debian/pve trixie pve-no-subscription" > /etc/apt/sources.list.d/pve-no-subscription.list
```

---

### 2. Install Tailscale

```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

---

### 3. Connect to Tailscale Network

```bash
tailscale up
```

#### Authentication Process

The terminal displayed an authentication URL:

```
https://login.tailscale.com/a/xxxxxxxxxxxx
```

I copied the URL and opened it in my web browser. I logged in with my Tailscale account credentials and approved the device. My Proxmox host received a Tailscale IP address (format: `100.x.x.x`).

#### Verify Connection

```bash
tailscale status
```

**Output I received:**

```
100.x.x.x   proxmox-host     user@     linux   -
```

---

### 4. Set Up Remote Access

#### On My Remote Device

I installed Tailscale on my laptop, logged in with the same Tailscale account, and ensured Tailscale was running and connected.

#### Access Proxmox Web GUI

I opened my web browser and navigated to:

```
https://100.x.x.x:8006
```

I replaced `100.x.x.x` with my Proxmox host's actual Tailscale IP address.

**Login credentials I used:**
- Username: `root`
- Password: My Proxmox root password
- Realm: `Linux PAM standard authentication`

---

## Optional: Kali Linux RDP Setup

To enable graphical remote desktop access to my Kali Linux VM, I configured XRDP.

### Install XRDP

I executed these commands **inside my Kali Linux VM**:

```bash
sudo apt update
sudo apt install -y xrdp
```

### Configure Desktop Environment

```bash
sudo nano /etc/xrdp/startwm.sh
```

I modified the file by adding `startxfce4` before the default lines and commenting out the defaults:

```bash
#!/bin/sh
# xrdp X session start script (c) 2015, 2017 mirabilos
# published under The MirOS Licence

# Insert this line before the defaults:
startxfce4

# Comment out these two lines:
# test -x /etc/X11/Xsession && exec /etc/X11/Xsession
# exec /bin/sh /etc/X11/Xsession
```

**Save and exit:** I pressed `Ctrl+X`, then `Y`, then `Enter`.

### Restart XRDP Service

```bash
sudo systemctl restart xrdp
sudo systemctl enable xrdp
```

### Connect via RDP

I connected using my standard RDP client to:

```
100.x.x.x:3389
```

I used my Kali VM's Tailscale IP address (if I installed Tailscale on the VM) or the VM's LAN IP when connected through the Proxmox host's Tailscale connection.

---

## Troubleshooting

### Proxmox GUI Not Loading

**Issue:** My browser showed connection timeout.

**Solutions I tried:**

```bash
# 1. Verify Tailscale is running
tailscale status

# 2. Restart Tailscale
sudo systemctl restart tailscaled

# 3. Check Proxmox web service
systemctl status pveproxy
```

---

### 401 Unauthorized Errors During Updates

**Issue:** `apt update` failed with 401 errors.

**Solution:** I verified my repository configuration was correct.

```bash
# Verify no-subscription repo exists
cat /etc/apt/sources.list.d/pve-no-subscription.list

# Verify enterprise repo is commented
cat /etc/apt/sources.list.d/pve-enterprise.list
```

---

### Tailscale Authentication URL Not Appearing

**Issue:** `tailscale up` didn't show a URL.

**Solution:**

```bash
# Force logout and re-authenticate
tailscale logout
tailscale up
```

---

### XRDP Black Screen or Connection Failure

**Issue:** RDP connected but showed a black screen.

**Solutions I tried:**

```bash
# 1. Verify XRDP is running
sudo systemctl status xrdp

# 2. Check configuration
cat /etc/xrdp/startwm.sh | grep startxfce4

# 3. Review logs
sudo tail -f /var/log/xrdp.log
```

---

## Security Considerations

### Best Practices I Implemented

- **MFA Enabled:** I enabled multi-factor authentication on my Tailscale account.
- **Device Authorization:** I regularly review and approve connected devices in the Tailscale admin console.
- **Key Expiry:** I configured device key expiration policies.
- **ACL Rules:** I set up Tailscale Access Control Lists (ACLs) to limit VM-to-VM communication.
- **Strong Passwords:** I use unique, complex passwords for Proxmox and all VMs.
- **Regular Updates:** I keep Proxmox, VMs, and Tailscale updated with security patches.

### Network Isolation

Tailscale provides:
- Encrypted WireGuard tunnels
- No exposed ports on my home router
- Peer-to-peer connections when possible
- DERP relay servers for NAT traversal when needed

---

## Additional Notes

- **Tailscale IP Range:** All Tailscale IPs use the `100.64.0.0/10` CGNAT range.
- **Performance:** I experience minimal latency (typically <10ms overhead).
- **Bandwidth:** No bandwidth limitations imposed by Tailscale.
- **Reliability:** My connections automatically re-establish after network changes.



*This setup enables professional-grade remote lab access with enterprise security at no cost. Happy labbing!*
