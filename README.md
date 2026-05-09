# NordVPN on Linux Ubuntu: Complete Setup Guide — How to Install, Configure, and Use NordVPN via CLI and GUI, Fix Common Errors, and Choose the Right Plan

If you've landed here searching for how to get NordVPN running on Ubuntu, you've probably already noticed one thing: Linux doesn't get the same hand-holding treatment as Windows or macOS. There's no `.exe` to double-click, no wizard that walks you through everything. It's just you, a terminal window, and a few commands standing between you and an encrypted connection.

That's not actually a problem — it just feels like one at first. Once you understand the two or three commands you need, running NordVPN on Ubuntu is genuinely smooth. This guide walks you through every method, from the one-line install script to the Snap Store GUI, plus how to fix the errors that trip up about 30% of new installations.

Before we get into the setup, if you don't have a NordVPN subscription yet — (plans start from $3.09/month on the 2-year plan, with a 30-day money-back guarantee).

---

## Does NordVPN Actually Work Well on Linux?

Short answer: yes, and it's gotten considerably better in the last couple of years.

NordVPN offers `.deb` and `.rpm` packages for Debian-based and RHEL-based Linux systems, and supports Ubuntu 20.04 or newer, Debian 11 or newer, Linux Mint 21 or newer, Raspberry Pi OS, and Fedora 32 or newer. GNOME and KDE desktop environments are also officially supported.

What's changed recently is the addition of a proper GUI. NordVPN on the Snap Store now comes with a graphical interface — you can switch servers, toggle options, and check connection status with a few clicks. That's a big deal for anyone who was previously put off by the command-line-only experience.

Under the hood, NordVPN on Linux gives you:

- **NordLynx protocol** — NordVPN's WireGuard-based protocol, the fastest available
- **Kill Switch** — cuts your internet if the VPN drops, preventing accidental leaks
- **Threat Protection** — blocks ads, trackers, and malicious domains
- **Auto-connect** — automatically connects when you boot or log in
- **Split tunneling** — route only specific apps through the VPN

---

## Method 1: The Official Install Script (Recommended for Most People)

This is the fastest and most reliable method. The official script method takes just 2–5 minutes on a fast connection, though around 30% of users encounter permission issues — we'll cover those fixes right after the steps.

**For Ubuntu and other Debian-based distros:**

Open a terminal (`Ctrl + Alt + T`) and run:

bash
sh <(curl -sSf https://downloads.nordcdn.com/apps/linux/install.sh)


If you don't have `curl` installed, use this alternative:

bash
sh <(wget -qO - https://downloads.nordcdn.com/apps/linux/install.sh)


After the script finishes, add your user to the `nordvpn` group:

bash
sudo usermod -aG nordvpn $USER


Then log out and back in (or reboot). Now log into your account:

bash
nordvpn login


This opens a browser link for authentication. Once authorized, connect:

bash
nordvpn connect


That's it. You're tunneled.

> **Pro tip:** To connect to a specific country, just append the country code: `nordvpn connect us` for the US, `nordvpn connect de` for Germany, and so on.

---

## Method 2: Install NordVPN via Snap (Comes With GUI)

If you prefer a graphical interface, or you're on a system where the script method has issues, the Snap route is the cleanest alternative. Snap packages are bundled with all their dependencies, update automatically, and roll back gracefully. If you're running Ubuntu 16.04 LTS or later, Snap is already installed.

Install NordVPN via Snap:

bash
sudo snap install nordvpn


To install the GUI version specifically, open terminal and run: `sh <(wget -qO - https://downloads.nordcdn.com/apps/linux/install.sh) -p nordvpn-gui`

After installation, open NordVPN from your application menu, log in, and click **"Secure my connection"** to connect. The GUI shows server locations, connection status, and settings without touching the terminal at all.

---

## Method 3: Manual Setup via Network Manager (OpenVPN)

Some users prefer not to install the NordVPN native client at all, using Ubuntu's built-in Network Manager instead. This works, but has one important caveat: the NordVPN kill switch will not work with this method — you'll have to create your own using `ufw` or `iptables`.

For this method, you need to download NordVPN's OpenVPN config files from the NordVPN server tools page, then import them into Network Manager:

1. Click the network icon in the top-right corner → **Settings** → **Network**
2. Click the **+** button next to VPN
3. Select **Import from file**
4. Navigate to your extracted `.ovpn` config file and select one
5. Enter your NordVPN credentials when prompted
6. Toggle the VPN switch to connect

The GUI method is generally easier for new Linux users, while the Terminal/manual OpenVPN approach gives more control over the connection configuration — many experienced Linux users prefer it because it makes it easier to see what's happening under the hood.

---

## Essential NordVPN CLI Commands for Ubuntu

Once you have NordVPN running via the native app, here are the commands you'll actually use day-to-day:

| Command | What it does |
|---|---|
| `nordvpn connect` | Connect to the fastest nearby server |
| `nordvpn connect us` | Connect to a specific country |
| `nordvpn disconnect` | Disconnect from VPN |
| `nordvpn status` | Show current connection info |
| `nordvpn set killswitch on` | Enable Kill Switch |
| `nordvpn set autoconnect on` | Connect automatically on startup |
| `nordvpn set protocol nordlynx` | Switch to NordLynx (WireGuard) |
| `nordvpn set protocol openvpn` | Switch to OpenVPN |
| `nordvpn set threatprotectionlite on` | Enable Threat Protection |
| `nordvpn countries` | List all available countries |
| `nordvpn servers` | List servers in connected country |
| `nordvpn set split-tunnel on` | Enable split tunneling |

Run `nordvpn help` or `man nordvpn` to see the full command list.

---

## Fixing the Most Common NordVPN Ubuntu Errors

### Error 1: "Permission denied accessing /run/nordvpn/nordvpnd.sock"

This is the most frequent error, affecting a significant portion of new installations. The fix is to run: `sudo usermod -aG nordvpn $USER` and then restart your device.

If restarting doesn't immediately fix it, run:

bash
newgrp nordvpn


This refreshes your group membership without requiring a full logout.

### Error 2: VPN connects but internet stops working after disconnect

This is most likely a DNS issue — upon connecting to NordVPN servers, the local DNS gets overwritten with NordVPN's DNS for a secure connection. After disconnecting, the DNS gets removed, which can cause connectivity problems. It could also be related to the kill switch feature, which you can disable with `nordvpn set killswitch off`.

### Error 3: "nordvpn: command not found" after installation

Your shell hasn't picked up the new PATH. Run:

bash
source ~/.bashrc


Or simply close and reopen the terminal. If NordVPN still isn't found, check that it exists in `/usr/bin/` with `ls /usr/bin/nordvpn`.

### Error 4: Connection keeps dropping

If you get randomly disconnected and NordVPN won't reconnect, try toggling the kill switch off and back on: `nordvpn set killswitch off` followed by `nordvpn set killswitch on`. Alternatively, restarting the nordvpn service can resolve the issue.

### Error 5: VPN won't connect at all (network blocking)

If the network is blocking VPN protocols including proxy connections, try switching to TCP protocol, using obfuscated servers, or switching to the NordLynx protocol: `nordvpn set technology openvpn && nordvpn set protocol tcp && nordvpn set obfuscate on`.

---

## NordVPN Plans: Which One Do You Actually Need?

Before you grab a subscription, here's a breakdown of all current NordVPN plans. All tiers include the core VPN features: access to 8,000+ servers across 111 countries, NordLynx protocol, Kill Switch, Threat Protection, and support for up to 10 simultaneous devices.

All NordVPN plans come with a 30-day money-back guarantee, so you can try the service completely risk-free.

### Full Plan Comparison

| Plan | Key Features | Monthly | 1-Year | 2-Year | Purchase |
|---|---|---|---|---|---|
| **Basic** | Core VPN + Threat Protection | $12.99/mo | $4.99/mo | $3.09/mo | [ Get Basic](https://go.nordvpn.net/aff_c?offer_id=612&aff_id=147144) |
| **Plus** | Basic + NordPass password manager + Threat Protection Pro + Data Breach Scanner | $13.99/mo | $5.49/mo | $3.89/mo | [ Get Plus](https://go.nordvpn.net/aff_c?offer_id=612&aff_id=147144) |
| **Complete** | Plus + 1TB NordLocker encrypted cloud storage | $16.99/mo | $6.49/mo | $4.99/mo | [ Get Complete](https://go.nordvpn.net/aff_c?offer_id=612&aff_id=147144) |
| **Prime** | Complete + NordProtect (identity theft protection, cyber insurance) | $25.29/mo | $8.09/mo | $6.99/mo | [ Get Prime](https://go.nordvpn.net/aff_c?offer_id=612&aff_id=147144) |

The main differences between plans are the extra tools included alongside the core NordVPN features. Basic covers private browsing, secure servers, Threat Protection, and 10 device support. Plus upgrades Threat Protection to the Pro version and adds NordPass. Complete adds 1TB of encrypted cloud storage via NordLocker. Prime adds NordProtect — identity protection with monitoring, alerts, and insurance coverage against cyber extortion and data breaches.

**For most Linux/Ubuntu users**, the **Basic 2-year plan at $3.09/month** is entirely sufficient. You get the full VPN with NordLynx, kill switch, and Threat Protection. NordVPN Plus is the best value for money for users who want extras — it's not much more expensive than Basic, but adds NordPass and Threat Protection Pro.

> **A note on renewal pricing:** When you subscribe for the first time, you often get a discounted promotional price on long-term plans. Once the initial term ends, NordVPN charges the higher renewal price if your subscription is set to auto-renew. Worth noting before you commit to the 2-year plan — set a calendar reminder.

---

## NordVPN on Ubuntu: CLI vs GUI — Which Should You Use?

Here's the honest take:

**Use the CLI if:**
- You're comfortable in the terminal
- You run a headless server or VM without a desktop environment
- You want scriptable control over the VPN (e.g., auto-connect on specific networks)
- You want the lightest possible footprint

**Use the GUI (Snap version) if:**
- You're new to Linux and the terminal feels intimidating
- You're on a desktop Ubuntu install and just want quick server switching
- You prefer visual feedback on your connection status

The native NordVPN app supports both options — a CLI for terminal users and a GUI for those who prefer buttons over commands. You can even install both and switch between them.

---

## Is NordVPN Worth It for Linux Users Specifically?

Linux users have specific concerns — privacy, security, and often a preference for open protocols. NordVPN checks these boxes reasonably well. NordVPN gives you military-grade encryption to hide your browsing from your ISP. The VPN has an automatic kill switch, and its no-logs privacy policy means it doesn't collect activity data or keep traceable information like your IP address.

The NordLynx protocol (built on WireGuard) is genuinely fast — faster than OpenVPN in most real-world tests — which matters on Linux where you might be doing heavy data work.

The one genuine weak spot is the 10-device limit. If you're running multiple VMs, servers, and personal devices simultaneously, competitors like Surfshark offer unlimited connections at lower prices. But for single-machine or small setups, NordVPN's performance and server network are hard to beat.

[👉 Start your NordVPN subscription here](https://go.nordvpn.net/aff_c?offer_id=612&aff_id=147144) — all plans include a 30-day money-back guarantee, and the Basic 2-year plan is the most cost-effective way to get started.

---

## Quick-Start Checklist: NordVPN on Ubuntu

For anyone who just wants the steps without the reading:

1. **Install**: `sh <(curl -sSf https://downloads.nordcdn.com/apps/linux/install.sh)`
2. **Add user to group**: `sudo usermod -aG nordvpn $USER`
3. **Reboot**
4. **Login**: `nordvpn login` (follow browser link)
5. **Connect**: `nordvpn connect`
6. **Verify**: `nordvpn status`
7. **Enable kill switch**: `nordvpn set killswitch on`
8. **Enable auto-connect**: `nordvpn set autoconnect on`

That's your entire setup. Seven commands, one reboot, done.

If you hit the permission denied error at step 5, the fix is just step 2 again followed by another reboot. If the install script fails entirely, fall back to the Snap method (`sudo snap install nordvpn`) — it has a simpler dependency chain.

---

Linux isn't the easiest platform for VPN setup compared to clicking through a Windows installer, but it's genuinely not hard once you know what you're doing. And with NordVPN now offering a proper GUI through the Snap Store, there's finally a path for Ubuntu users who'd rather not learn a new set of terminal commands just to stay private online.

[👉 Get NordVPN — plans from $3.09/month](https://go.nordvpn.net/aff_c?offer_id=612&aff_id=147144)
