# ETCMC_Software

Official ETCMC Node & Client Software
**Platforms:** Windows & Linux

**Latest Stable Release:** `3.0.13` (build *Dawnforge*)

📥 Downloads: [Latest release](https://github.com/Nowalski/ETCMC_Software/releases/tag/Setup%2FWindows)

---

# 🚀 What's New in 3.0.13

- 🎨 **New dashboard design** – node state with Start and Stop at the top, balance with progress toward the claim target, clearer buttons and grouped settings
- 💻 **Better console** – coloured lines, warning/error filter, pause, copy and jump to latest
- ⏯️ **Start and Stop follow your node** – only the button that makes sense is clickable, and a crashed Geth is shown as stopped much sooner
- 📡 **Connection warning** – the dashboard tells you when the client stops answering and clears the message when it is back
- 📌 **Live status** is docked in the page, can still be dragged, and a pin button puts it back
- 📱 **Phones and small screens** – no more sideways scrolling
- 🔑 **Login, statistics, log, claim and API pages** share the same look in all three themes
- 📚 **API page** – corrected documentation, search and copy buttons
- 🪟 **Windows launcher and updater** – compact window with one main action at a time, a clickable dashboard address and sharp text on high-DPI screens (included in `ETCMC.msi`; an in-app update keeps your current launcher)
- 🐞 **Fixes** – copy buttons work over a LAN address, the bug report shows its success message, unregistered nodes get the right instructions, and registration details are no longer written to the browser console

---

# 📘 Running a Node on ETCMCv2 (Windows)

This tutorial explains how to:

- Install the Windows client
- Start it as Administrator
- Log in to the local dashboard
- Register your node with a License NFT
- Start your node

## ⚠️ Before You Start

You **must own a valid License NFT** before registering a node.

License tutorial:
https://status.etcmc-monitor.org/tutorials/howto-get-a-license-nft

## 📑 Table of Contents

1. Requirements & Download
2. Install the Windows Software
3. Start the ETCMC Client as Administrator
4. Log in to the Local Dashboard
5. Open Registration (Manual Input)
6. Select License NFT & Register Node
7. Start the Node

---

## 1️⃣ Requirements & Download

**Required first**

- Windows PC
- Valid ETCMCv2 License NFT
- Wallet address holding the License NFT
- Email address for registration

**Windows installer (.msi)**

https://github.com/Nowalski/ETCMC_Software/releases/download/Setup%2FWindows/ETCMC.msi

> ⚠️ If your browser or antivirus blocks the file, allow/keep it manually — but only if it was downloaded from this official GitHub release.

## 2️⃣ Install the Windows Software

1. Run `ETCMC.msi`
2. Complete the installation wizard
3. Finish setup

## 3️⃣ Start the ETCMC Client as Administrator

> ⚠️ This step is required.

1. Right-click the ETCMC desktop shortcut
2. Select **Run as Administrator**
3. When the client opens, click **Start**

You should see a success popup such as:

```
The script has been started on port 5001.
```

(Default port: **5001**). Click **OK** to continue.

## 4️⃣ Log in to the Local Dashboard

Your browser should open automatically. If it does not, open the local address shown in the client.

**Default login**

| Username | Password |
|----------|----------|
| `admin`  | `password` |

> ⚠️ Change these credentials after your first login.

## 5️⃣ Open Registration (Manual Input)

1. Scroll down in the dashboard
2. Click **Open Registration**
3. In the Register Node dialog choose **Manual Input** (or **Connect MetaMask** for automatic entry)

## 6️⃣ Select License NFT & Register Node

1. Paste the wallet address that holds your License NFT
2. The client detects the License NFTs in that wallet and shows the unused ones
3. Select an unused License NFT, enter your email address and click **Register Node**

> ⚠️ Make sure the License NFT is **not already used by another node**.

## 7️⃣ Start the Node

1. Return to the dashboard
2. Click **Start Node**

You can now monitor node status, balance progress, sync state and network connectivity.

---

# 🐧 Linux Installation

Linux is officially supported.

## One-Line Installer

```bash
bash <(wget -qO- https://github.com/Nowalski/ETCMC_Software/releases/download/Setup%2FWindows/etcmc_installer.sh)
```

This script downloads the latest Linux build, installs dependencies, configures the environment and starts the ETCMC client.

## Supported Distributions

- Ubuntu 22.04+
- Debian 12+
- Most modern Debian-based systems

## Linux Requirements

- Minimum 6 GB RAM
- Stable internet connection
- Required ports open
- Basic terminal knowledge recommended

Default dashboard port: **5001**

---

# 🧩 System Compatibility

**Windows:** Windows 7, 10, 11 and Windows Server.
❌ Modified Windows builds (TinyOS etc.) are not supported.

**Linux:** Ubuntu / Debian based systems (see above).

---

# 🆕 Changelog

## 3.0.13 – Dawnforge

See [What's New in 3.0.13](#-whats-new-in-3013).

## 3.0.12 – Ironpeak

- 🔐 **Safer local dashboard** – requests coming from other websites are refused, so a page you visit can't control your node or reset your login
- 🚩 **Default-login warning** – a red banner reminds you while `admin` / `password` is still in use
- 🎁 **Auto-claim** no longer double-submits when you click Claim during an automatic claim
- 🖥️ **System Usage panel** loads right away when turned on (no more "Fetching..." until reload)
- 🔌 **Honest port check** – tests the port your node actually runs on and confirms "open" from real inbound peers; shows "not running" / "test unavailable" instead of a plain "No"
- 📜 **New log page** – themed log viewer with level filters, search, error/warning counts and a raw download button
- 🔐 **License badge** retries instead of getting stuck on "Checking..."
- 🌐 **More reliable RPC** – `rpc.etcmc.xyz` first, with several fallback endpoints
- ⏹️ **Stop Node on Windows** responds immediately and shows a "Stopping your node" spinner
- 🪟 **Windows launcher** – clearer wording, shows the installed version, downloads updates *before* stopping the node and restarts it afterwards, fixes a start-error dialog crash
- 🔄 **Safer Windows updates** – staged install with automatic rollback, proper version comparison, no more copying the chain database to `%TEMP%`

## 3.0.11

- Full official Linux support
- Improved startup reliability and reconnection handling
- Improved NFT validation and license verification
- Web dashboard stability and performance improvements

## 3.0.0 – Major Release

- Official Linux support
- Improved node startup reliability and license validation
- Enhanced network stability and faster balance sync
- Web interface improvements and internal code cleanup

---

# 📌 Notes

- Always use the latest stable release
- Make sure your ports are configured correctly
- License NFT ownership is verified automatically
- Earnings require a valid, active license

---

# 📄 Official Downloads

- Windows installer: https://github.com/Nowalski/ETCMC_Software/releases/download/Setup%2FWindows/ETCMC.msi
- Linux installer script: https://github.com/Nowalski/ETCMC_Software/releases/download/Setup%2FWindows/etcmc_installer.sh
- All files: https://github.com/Nowalski/ETCMC_Software/releases
