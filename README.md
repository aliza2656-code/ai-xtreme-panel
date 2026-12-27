# AI Xtreme IPTV Panel 2027

![AI Xtreme](https://img.shields.io/badge/AI%20Xtreme-IPTV%20Panel%202027-blue)
![Xtreme UI](https://img.shields.io/badge/Xtreme%20UI-Premium%20Theme-purple)
![Version](https://img.shields.io/badge/version-v8.7.3-green)
![Ubuntu](https://img.shields.io/badge/Ubuntu-One--Command%20Install-orange)
![Performance](https://img.shields.io/badge/Performance-High-success)
![Codecs](https://img.shields.io/badge/Codecs-All%20Supported%20Options-lightgrey)
![Ports](https://img.shields.io/badge/ports-25500%20%7C%2025461-informational)

**AI Xtreme IPTV Panel 2027** is a professional, high-performance IPTV management panel built with the **Xtreme UI** — a fully high-graphic premium theme designed for a modern, clean, and fast admin experience on Ubuntu servers.

## One-Command Install (Ubuntu)

Copy, paste, and run this single command on a fresh Ubuntu server as root / sudo. It downloads the release package, extracts it, opens the panel ports, and starts the included setup/installer script if present — no manual zip steps:

```bash
sudo bash -c 'apt update && apt install -y wget unzip ufw && wget -O /tmp/ai-xtreme.zip https://github.com/aliza2656-code/ai-xtreme-panel/releases/download/v8.7.3/AI-Xtreme-GitHub-Public-Package-v8.7.3.zip && rm -rf /opt/ai-xtreme-panel && mkdir -p /opt/ai-xtreme-panel && unzip -o /tmp/ai-xtreme.zip -d /opt/ai-xtreme-panel && cd /opt/ai-xtreme-panel && ufw allow 25500/tcp; ufw allow 25461/tcp; installer=$(find . -maxdepth 3 -type f \( -iname "install*.sh" -o -iname "setup*.sh" \) | head -n 1); if [ -n "$installer" ]; then chmod +x "$installer" && bash "$installer"; else echo "Package extracted to /opt/ai-xtreme-panel"; ls -la; fi'
```

After installation, open the panel in your browser:

```text
http://YOUR_SERVER_IP:25500
```

## Full Ubuntu Procedure

1. Prepare a fresh Ubuntu server with root / sudo access, a public IP or domain, and ports **25500** and **25461** available.
2. Run the one-command install above.
3. Allow **25500/tcp** and **25461/tcp** in your cloud provider security group / firewall as well as Ubuntu UFW.
4. Open `http://YOUR_SERVER_IP:25500` and sign in with the credentials provided during setup / licensing.
5. For support, installation issues, and licensing, contact via WhatsApp: **+92 319 4405519**

## Features

- **Xtreme UI** — fully high-graphic premium theme, modern dashboard design
- **High performance** panel experience for day-to-day streaming management
- **All-codec support options** for flexible stream handling
- Live streams, movies (VOD), and series management
- User / line and reseller / admin management
- Ubuntu server deployment with direct one-command install
- Panel / streaming ports **25500** and **25461**
- Professional support, installation help, and licensing via WhatsApp

## Panel Images / Screenshots

![Xtreme UI Login](https://img.shields.io/badge/Xtreme%20UI-Login%20Screen-blue?style=for-the-badge)
![Premium Dashboard](https://img.shields.io/badge/Premium-Dashboard-purple?style=for-the-badge)
![High Graphic Theme](https://img.shields.io/badge/High%20Graphic-Premium%20Theme-success?style=for-the-badge)

> Panel login and dashboard screenshots: the Xtreme UI login screen features a high-graphic premium background with a clean centered sign-in card. Dashboard, streams, users, and settings screenshots will be showcased in this section — upload panel images to this repository to display them here.

<!-- Add actual images here, for example: ![Login](screenshots/login.png) ![Dashboard](screenshots/dashboard.png) -->

## Download

- Release v8.7.3: https://github.com/aliza2656-code/ai-xtreme-panel/releases/tag/v8.7.3
- Package: `AI-Xtreme-GitHub-Public-Package-v8.7.3.zip`
- Repository: https://github.com/aliza2656-code/ai-xtreme-panel

## Support, Installation & Licensing

For support, installation issues, and licensing, contact via WhatsApp:

**WhatsApp: +92 319 4405519**

Credit: AI Xtreme

## Original Panel Screenshots

### Dashboard

![AI Xtreme Dashboard](screenshots/ai-xtreme-dashboard.png)

### Login

![AI Xtreme Login](screenshots/ai-xtreme-login.png)


## Latest Release v8.7.4 (English)

![Version](https://img.shields.io/badge/version-v8.7.4-green)

Download: https://github.com/aliza2656-code/ai-xtreme-panel/releases/tag/v8.7.4

- Full Ubuntu package: `AI-Xtreme-v8.7.4-Ubuntu.zip`
- Upgrade package: `AI-Xtreme-v8.7.4-Upgrade.zip`

### Direct One-Command Install v8.7.4

```bash
sudo bash -c 'apt update && apt install -y wget unzip ufw && wget -O /tmp/ai-xtreme.zip https://github.com/aliza2656-code/ai-xtreme-panel/releases/download/v8.7.4/AI-Xtreme-v8.7.4-Ubuntu.zip && rm -rf /opt/ai-xtreme-panel && mkdir -p /opt/ai-xtreme-panel && unzip -o /tmp/ai-xtreme.zip -d /opt/ai-xtreme-panel && cd /opt/ai-xtreme-panel && ufw allow 25500/tcp; ufw allow 25461/tcp; installer=$(find . -maxdepth 3 -type f \( -iname "install*.sh" -o -iname "setup*.sh" \) | head -n 1); if [ -n "$installer" ]; then chmod +x "$installer" && bash "$installer"; else echo "Package extracted to /opt/ai-xtreme-panel"; ls -la; fi'
```

Then open http://YOUR_SERVER_IP:25500

For support, installation issues, and licensing, contact via WhatsApp: +92 319 4405519
