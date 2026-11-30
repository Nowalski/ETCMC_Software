# ETCMC Node & Client Software

Official ETCMCv2 client for **Windows** and **Linux**. It runs an Ethereum Classic node (core-geth) and lets you register your License NFT, track your ETCPOWv2 balance and claim rewards from a local web dashboard.

**Latest release:** `3.0.12` · [All downloads](https://github.com/Nowalski/ETCMC_Software/releases/tag/Setup%2FWindows)

| | Download |
|---|---|
| Windows installer | [ETCMC.msi](https://github.com/Nowalski/ETCMC_Software/releases/download/Setup%2FWindows/ETCMC.msi) |
| Linux installer | [etcmc_installer.sh](https://github.com/Nowalski/ETCMC_Software/releases/download/Setup%2FWindows/etcmc_installer.sh) |

> Only download ETCMC from this GitHub release page. If your browser or antivirus warns about the file, choose **Keep** only when it came from here.

---

## What's new in 3.0.12

- **More reliable blockchain connection:** uses the ETCMC-hosted RPC first, with several fallbacks. The License status no longer gets stuck on "Checking…".
- **Port Status that tells the truth:** it shows whether your node is running and listening, how many peers reached you from the internet, and what to do if the port is closed.
- **New Log File page:** colour-coded, with filters for errors and warnings, search, download, and one-click "Send to support".
- **Faster Stop Node on Windows**, and the System Usage panel loads as soon as you open it.
- **Friendlier Windows launcher:** clear Start / Stop / Open Dashboard / Check for Updates buttons, and it shows your dashboard address and installed version.
- **Safer updates on Windows:** downloads first, installs in one step with automatic rollback, keeps your settings and blockchain data, and restarts the client for you.

---

## Before you start

- A valid **ETCMCv2 License NFT** in your wallet ([how to get one](https://status.etcmc-monitor.org/tutorials/howto-get-a-license-nft))
- The wallet address that holds the License NFT
- An email address for registration
- At least **6 GB RAM** and a stable internet connection

Each License NFT can run one node.

---

## Windows

### Install
1. Download and run [ETCMC.msi](https://github.com/Nowalski/ETCMC_Software/releases/download/Setup%2FWindows/ETCMC.msi).
2. Finish the setup wizard.

### Start
1. Right-click the **ETCMC** desktop shortcut and choose **Run as administrator**.
2. Click **Start** in the ETCMCv2 Client window. It takes 10 to 30 seconds.
3. Your dashboard opens in the browser at `http://127.0.0.1:5001`. If it doesn't, click **Open Dashboard**.

You can close the launcher window. The client keeps running until you click **Stop**.

### Update
Click **Check for Updates** in the launcher. Your registration, settings and blockchain data are kept.

**Supported:** Windows 10, Windows 11 and Windows Server 2016 or newer. Modified Windows builds (TinyOS and similar) are not supported.

---

## Linux

### Install
```bash
bash <(wget -qO- https://github.com/Nowalski/ETCMC_Software/releases/download/Setup%2FWindows/etcmc_installer.sh)
```
The installer downloads the latest build, installs what it needs, and sets ETCMC up as a service with automatic updates.

To update manually, or to repair an install, run the same command again and choose **Update**.

**Supported:** Ubuntu 20.04 or newer, Debian 11 or newer, and most modern Debian-based systems.

---

## Register and run your node

1. Open the dashboard (`http://127.0.0.1:5001`) and log in:
   - Username: `admin`
   - Password: `password`

   **Change this password right after your first login.**
2. Scroll down and click **Open Registration**.
3. Choose **Connect MetaMask**, or **Manual Input** and paste the wallet address that holds your License NFT.
4. Pick an unused License NFT, enter your email, and click **Register Node**.
5. Click **Start Node**.

From the dashboard you can follow your node status, sync, balance and claims.

---

## Open your node port (recommended)

Your node syncs without an open port, but opening it lets other nodes connect to you.

- Default P2P port: **30303** (you can change it in the dashboard settings)
- In your router, forward that port to this computer, for both **TCP and UDP**
- Allow the same port in your firewall
- Use **Check Port Status** in the dashboard to confirm

Some providers (mobile internet, Starlink, CGNAT) block incoming connections. Ask your provider if you have a public IP.

---

## Need help?

Open the dashboard and go to **View Log File**. Then click **Send to support**, or download the log and attach it to your message.

---

## Changelog

**3.0.12**: RPC fallbacks and License status fix, honest Port Status, new Log File page, faster Stop Node on Windows, friendlier launcher, safer Windows updates.

**3.0.11**: Crash-safe, self-repairing Linux updates, plus stability and license-validation improvements.

**3.0.0**: Major release with official Linux support, more reliable node startup, improved license validation, faster balance sync and a refreshed web interface.
