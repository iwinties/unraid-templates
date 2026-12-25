# Herald — Unraid Community Applications Templates

Official Unraid Docker templates for the [Herald](https://github.com/iwinties/herald) smart-TV sideload and automatic-update installers.

## Included Templates

| Template | Image | Platforms | What It Does |
|---|---|---|---|
| **Herald-webOS-Installer** | `ghcr.io/iwinties/herald-webos-installer:latest` | LG webOS TV 22+ (Dev Mode & rooted Homebrew) | Installs & updates Herald over SSH, renews LG Developer Mode's 999h timer every 24h, checks for TV updates daily. |
| **Herald-Tizen-Installer** | `ghcr.io/iwinties/herald-tizen-installer:latest` | Samsung Tizen 4.0+ | Installs & updates Herald over SDB (`TCP :26101`), manages Samsung developer signing certificates, checks for TV updates daily. |

## Security & Opening the Setup Wizard

Both containers run in **host network mode** so they can discover TVs on your LAN via SSDP/mDNS and connect over SSH/SDB.

For security, standalone mode **strictly binds to loopback (`127.0.0.1`) and refuses non-loopback peers**, ensuring stored TV SSH keys, LG DevMode session tokens, and Samsung signing certificates are never exposed unauthenticated on your LAN.

To open the web setup wizard from your computer, forward the loopback port over SSH to your Unraid server:

- **LG webOS Installer (`127.0.0.1:8798`):**
  ```bash
  ssh -L 8798:127.0.0.1:8798 root@<unraid-ip>
  ```
  Then open `http://127.0.0.1:8798` in your browser.

- **Samsung Tizen Installer (`127.0.0.1:8799` + OAuth callback `127.0.0.1:4794`):**
  ```bash
  ssh -L 8799:127.0.0.1:8799 -L 4794:127.0.0.1:4794 root@<unraid-ip>
  ```
  Then open `http://127.0.0.1:8799` in your browser.

Once your TVs are enrolled, leave the container running in the background to keep automatic daily TV updates and 24-hour LG Developer Mode renewal active.

## Links

- Website: https://herald.tbrkr.co
- Source & Issues: https://github.com/iwinties/herald
- LG webOS Guide: https://herald.tbrkr.co/lg-webos-tv-notifications
- Samsung Tizen Guide: https://herald.tbrkr.co/samsung-tizen-tv-notifications
