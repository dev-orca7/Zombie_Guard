# ZOMBIE_GUARD

# REQUIRED NOTICE: Copyright (c) 2026 "orca7" (Wesley Compton). All rights reserved.
# Licensed under PolyForm Noncommercial 1.0.0.
# Original author: https://github.com/dev-orca7/Zombie_Guard

**Zero-daemon, kernel-level stealth port knocking for Debian-based Linux systems.**

`zombie_guard` turns your machine into a ghost on the wire using pure Linux kernel `nftables` sets. 
No background knocking daemons (`knockd`), no third-party VPN overlays, and zero open ports exposed to network scanners. 
Everything drops silently into the void until your exact 3-port knock sequence hits from your IP.

---
## Quick Start

1. **Edit your knock ports** inside `zombie_guard.nft` (`KNOCK_1`, `KNOCK_2`, `KNOCK_3`), then validate and deploy on your server:
   ```bash
   sudo nft -c -f zombie_guard.nft && sudo cp zombie_guard.nft /etc/nftables.conf && sudo systemctl enable --now nftables
   ```
2. **Knock from your client machine** (replace `YOUR_USER` and `YOUR_SERVER_IP`) to open the gate for 30 seconds and connect:
   ```bash
   for p in 12121 23232 34343; do nc -z -w1 YOUR_SERVER_IP \$p; done && ssh YOUR_USER@YOUR_SERVER_IP
   ```
---
## Disclaimer

**Provided "AS IS" with zero warranty of any kind.** This ruleset enforces a strict default-drop policy directly inside the Linux kernel. 
**If** you blindly copy, paste, or misconfigure these files and lock yourself out of your machine or break your network setup, that is entirely on you.
**NOTE:** the default knock values will be set to 12121, 23232, and 34343 for the sake of universal application, please change these according to your desired values.
**Always** validate syntax with `nft -c -f` and keep a local terminal session open before applying.

---

## First off, why "Zombie", and why choose Zombie_Guard?

* **Zombie_guard needed to be a tool WITHOUT a daemon that makes the system a ghost (undead) that could run at the kernel level (buried).
* **Zombie_Guard started as a way for me to have port dropping enabled for secure ssh usage while still having access to the socket and daemon. 
* **This was, and will always to be, a personal project that serves no primary purpose but to make my life easier, and hopefully in the process 
* **of publishing it to GitHub, it brings peace of mind to those who are just as paranoid as me.
---

## Features
* **100% Native Kernel Execution:** 
	Runs directly inside `nftables` using dynamic timeout sets (`ipv4_addr`). Zero extra daemons listening in userspace.
	
* **Total Radio Silence:** 
	`policy drop` on `input` and `forward` means ping probes and port scans (`nmap`) receive zero response.
	
* **Anti-Port-Sweep Reset (`knock_reset`):** 
	Touching any out-of-order TCP port immediately wipes a client's knock progress, preventing sequential port-sweep brute-forcing.
	
* **Ephemeral Access Window:** 
	Completing the 3-port knock opens the guarded port exclusively for the knocking IP for 30 seconds (`GATE_TIMEOUT`), then seals shut automatically while active sessions remain alive via `ct state established,related`.

---

## Compatibility & Prerequisites

Designed and tested on **Debian** and built to run cleanly across **Debian 12/13, Ubuntu, Linux Mint, and Pop!_OS**.

* **Required packages:** `nftables` (pre-installed on modern Debian systems) and `netcat-openbsd` (`nc`) on the client machine.
* **Conflicting firewalls:** `ufw` or `firewalld` must be disabled so they do not overwrite `nftables` on reboot.
* **Container / VM note:** `flush ruleset` at the top of `zombie_guard.nft` clears existing tables, and `forward` defaults to `drop`. 
* **If you run Docker, Podman, or libvirt bridges on the same host, adapt the `forward` chain accordingly before deploying.

---
