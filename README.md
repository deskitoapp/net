<p align="center"><img src="assets/icon.png" width="96" alt="Deskito Net icon"></p>

<h1 align="center">Deskito Net</h1>

<p align="center"><strong>Your network explained on a live map: devices, open ports and checks offline.</strong><br>
WiFi & LAN network scanner: live device map, open ports, ping, UPnP & WakeOnLAN.<br>
<em>Relax, we've got this.</em></p>

<p align="center">
<a href="#download">Download</a> ·
<a href="#privacy">Privacy</a> ·
<a href="https://www.deskito.app/en/net">Website</a> ·
<a href="https://github.com/deskitoapp">More Deskito apps</a>
</p>

<p align="center"><img src="assets/feature-graphic-1024x500.png" width="720" alt="Deskito Net"></p>

<p align="center">
<img src="assets/01-map.png" width="200" alt="Deskito Net screenshot">
<img src="assets/02-findings.png" width="200" alt="Deskito Net screenshot">
<img src="assets/03-router.png" width="200" alt="Deskito Net screenshot">
<img src="assets/04-diag.png" width="200" alt="Deskito Net screenshot">
</p>

## Download

| Platform | How |
| :--- | :--- |
| **Android** | Google Play listing coming soon |
| **Windows 10/11 (x64)** | [Download the installer](https://github.com/deskitoapp/net/releases/latest/download/DeskitoNet-windows-x64.msi) (recommended: for your user only, no administrator rights, Start menu entry) · [Portable ZIP](https://github.com/deskitoapp/net/releases/latest/download/DeskitoNet-windows-x64-portable.zip) — unzip anywhere and run `Deskito Net.exe`. All versions and checksums: [Releases](https://github.com/deskitoapp/net/releases) |

Updating on Windows: run the new installer over the old one (or replace the folder of the portable ZIP). Your data lives in your user profile, not in the app folder, and stays when you update or uninstall. The Windows build is not code-signed yet: Windows may warn about an unknown publisher on first launch; compare the file with `SHA256SUMS` on the release page.

## What it does

Who is on your Wi-Fi? Why is the internet slow? Which ports did the router open? Deskito Net gives you a clear answer in seconds on a living network map — with no account, no cloud and no ads.

Deskito Net is a local network scanner and Wi-Fi diagnostics tool built to be understood by anyone and complete enough for technicians and IT admins: it maps every device on your network, checks open ports and router rules, and explains every finding in plain words with what to do next.

### What you get in 20 seconds

- Live network map: your router in the center, every device grouped by type, solid/dashed links (certain vs inferred), smooth zoom and instant highlights for new devices.
- Who's on your Wi-Fi & what's open: automatic device type recognition (PC, phone, printer, camera, smart home), open ports and service banners.
- Things to check: clear traffic-light severity (good to know / worth checking) explained in plain language, with actionable next steps. No security degree needed.
- Why isn't it working?: 5-step internet diagnostics from your device to the web, pinpointing the exact step that fails.
- Router mirror: read-only UPnP inspection to spot ports exposed to the internet, double NAT, CGNAT and the first hops leaving your network.

### Essential network tools

- Live ping with latency chart and jitter explanation to spot weak or crowded Wi-Fi instantly.
- Check an address: see if it responds, what ports are open and what its web page reports.
- Port guide: type any port number (e.g. 3389, 445, 9100) for a plain-English explanation.
- Wake-on-LAN to wake a PC on your local network.
- "Is it you?": print a quick test page to identify which printer is which.

### Changes, sites & offline reports

- Approve your baseline once: every new device, open port or router rule shows up immediately in Changes.
- Separate encrypted vault for every site — home, office, clients (XChaCha20-Poly1305) with OS-protected keys.
- Password-protected site export/import (.deskitonet) and single-file offline HTML report with an SVG map, optional name masking and password lock.

### Gentle on sensitive & industrial networks

- Gentle mode: slower, quieter scans with fewer concurrent connections for delicate networks.
- Optional read-only industrial lens: identifies PLCs and field devices speaking Modbus, Siemens S7, EtherNet/IP, OPC UA, BACnet and MQTT without ever writing or changing anything.

### Frequently asked questions

**Does Deskito Net send my network data to the cloud?**
No. No account, no cloud, no tracking. Only the final two steps of the internet check (when you run it) reach outside your network toward the target you choose.

**Does it require GPS location permission?**
No. Android hides other devices' MAC addresses, so Deskito Net identifies devices from names, ports and services without asking for invasive permissions.

**Can I scan any network?**
No: scan only networks you own or have explicit permission to inspect.

Part of the Deskito suite (deskito.app): essential, local-first offline apps with no account and no cloud. Free for personal and educational use. Privacy: https://deskito.app/en/privacy/net

**Other languages:** [de-DE](docs/i18n/README.de-DE.md) · [es-ES](docs/i18n/README.es-ES.md) · [fr-FR](docs/i18n/README.fr-FR.md) · [id](docs/i18n/README.id.md) · [it-IT](docs/i18n/README.it-IT.md) · [nl-NL](docs/i18n/README.nl-NL.md) · [pl-PL](docs/i18n/README.pl-PL.md) · [pt-BR](docs/i18n/README.pt-BR.md) · [tr-TR](docs/i18n/README.tr-TR.md)

## Privacy

- Works offline. No account, no ads, no tracking, no analytics.
- Your files stay on your device, or travel only over your own local network when you send them.
- Privacy policy: [www.deskito.app/en/privacy](https://www.deskito.app/en/privacy) · Terms: [www.deskito.app/en/terms](https://www.deskito.app/en/terms)

## About

Deskito Net is part of [Deskito](https://www.deskito.app/en), a family of offline-first apps for Android and Windows. Source code is not public; this repository hosts the Windows releases, documentation and changelog.

Questions: [deskitoapp@gmail.com](mailto:deskitoapp@gmail.com) · Website: [www.deskito.app/en/net](https://www.deskito.app/en/net)
