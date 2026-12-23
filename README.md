<p align="center"><img src="assets/icon.png" width="112" alt="Deskito Net icon"></p>

<h1 align="center">Deskito Net</h1>

<p align="center"><strong>See every device on your network, its open ports and your router's rules, explained in plain words.</strong><br>
<em>Relax, we've got this.</em></p>

<p align="center">
<a href="https://github.com/deskitoapp/net/releases/latest"><img alt="Latest Windows release" src="https://img.shields.io/github/v/release/deskitoapp/net?label=windows&color=F26B3A"></a>
<img alt="Android and Windows" src="https://img.shields.io/badge/platforms-Android%20%7C%20Windows-444">
<img alt="Works offline" src="https://img.shields.io/badge/works-offline-2e7d32">
<img alt="No account" src="https://img.shields.io/badge/account-not%20needed-2e7d32">
<img alt="Free for personal use" src="https://img.shields.io/badge/personal%20use-free-1565c0">
</p>

<p align="center">
<a href="#download"><b>Download</b></a> ·
<a href="#features">Features</a> ·
<a href="docs/faq.md">FAQ</a> ·
<a href="docs/privacy-and-permissions.md">Privacy</a> ·
<a href="https://www.deskito.app/en/net">Website</a>
</p>

<p align="center"><img src="assets/feature-graphic-1024x500.png" width="760" alt="Deskito Net"></p>

Deskito Net is a local network scanner and Wi-Fi diagnostics tool. It maps every device on your network, checks open ports and router rules, finds the step where the internet connection fails, and explains each finding with what to do next. Clear for anyone, complete enough for technicians, with a gentle mode for industrial networks.

## At a glance

| Topic | Details |
| :--- | :--- |
| **Platforms** | Windows 10/11 x64 (installer or portable ZIP) · Android (Google Play listing coming soon) |
| **Account** | Not needed. No sign-up, no ads, no tracking, no analytics. |
| **Network** | Your local network. Only the last two steps of the internet check, when you run it, reach outside toward the target you choose. |
| **Your data** | On the device, in a separate encrypted vault per site (XChaCha20-Poly1305). |
| **Languages** | English and Italian |
| **Price** | Free for personal and educational use |

## Who it's for

- Home users asking who is on their Wi-Fi and why the internet is slow
- IT technicians and small-office administrators
- Integrators commissioning or auditing industrial and building networks
- Teachers explaining how a local network works

## Download

| Platform | Get it |
| :--- | :--- |
| **Windows 10/11 (x64)** | [**Installer (.msi)**](https://github.com/deskitoapp/net/releases/latest/download/DeskitoNet-windows-x64.msi) — recommended. Installs for your user only, no administrator rights, Start menu entry. |
| | [Portable ZIP](https://github.com/deskitoapp/net/releases/latest/download/DeskitoNet-windows-x64-portable.zip) — unzip anywhere and run `Deskito Net.exe`. |
| **winget** | `winget install Deskito.Net` — available once the package is approved in the winget catalog. |
| **Android** | Google Play listing coming soon |

All versions, release notes and `SHA256SUMS`: [Releases](https://github.com/deskitoapp/net/releases). **Updating:** run the new installer over the old one, or replace the portable folder; your data lives in your user profile and is kept. **First launch:** the Windows build is not code-signed yet, so Windows may show an "unknown publisher" warning; compare the file's SHA-256 with `SHA256SUMS` on the release page.

<p align="center">
<img src="assets/01-map.png" width="190" alt="Deskito Net on Android: map">
<img src="assets/02-findings.png" width="190" alt="Deskito Net on Android: findings">
<img src="assets/03-router.png" width="190" alt="Deskito Net on Android: router">
<img src="assets/04-diag.png" width="190" alt="Deskito Net on Android: diag">
</p>

<a id="features"></a>

## Features

### Network map in seconds

- Live map with the router at the centre and devices grouped by type; solid links are certain, dashed ones inferred.
- Device type recognition (PC, phone, printer, camera, smart home), open ports and service banners.
- "Things to check" with a traffic-light severity and the next step in plain language.

### Why isn't it working?

- 5-step internet diagnosis from your device to the web, pinpointing the step that fails.
- Read-only router inspection via UPnP: ports exposed to the internet, double NAT, CGNAT and the first hops out of your network.
- Live ping with latency chart and jitter explanation.

### Everyday tools

- Check an address: is it up, which ports are open, what its web page reports.
- Port guide: type any port number (3389, 445, 9100…) for a plain explanation.
- Wake-on-LAN, and a test page to identify which printer is which.

### Changes, sites and reports

- Approve a baseline once; new devices, open ports or router rules then appear in Changes.
- One encrypted vault per site (home, office, customers).
- Password-protected site export (`.deskitonet`) and a single-file offline HTML report with an SVG map and optional name masking.

### Gentle on industrial networks

- Gentle mode: slower, quieter scans with fewer concurrent connections.
- Optional read-only industrial lens that recognises PLCs and field devices speaking Modbus, S7, EtherNet/IP, OPC UA, BACnet and MQTT, without writing or changing anything.

## How your data moves

```mermaid
flowchart LR
  app["Deskito Net"] -->|"scan · ping · ports · UPnP"| lan["Devices on your LAN"]
  app -->|"only when you run the internet check"| target(("Target you choose"))
  app --> vault[("Encrypted vault per site")]
```

Scans stay on your local network. Only the last two steps of the internet check, when you start it, contact the external target you choose. No location permission, no account, no cloud.

## Technical details

| Item | Specification |
| :--- | :--- |
| **Discovery** | ARP/neighbour table, ping, mDNS, SSDP/UPnP, port probes |
| **Industrial protocols (read-only)** | Modbus TCP, S7, EtherNet/IP, OPC UA, BACnet, MQTT |
| **Reports** | Offline HTML with SVG map, `.deskitonet` encrypted export |
| **Storage** | XChaCha20-Poly1305 vault per site |

## On Windows

- Scans run faster on a wired PC and can see more of the network than a phone on Wi-Fi.
- Works without administrator rights.
- Data folder: `%LOCALAPPDATA%\DeskitoNet`. Back it up to keep your work; it is not removed when you update or uninstall.

## Frequently asked questions

<details><summary><b>Who is on my Wi-Fi?</b></summary>

Run a scan: Deskito Net lists every device with its type, name and open services on a live map, and highlights new ones.

</details>

<details><summary><b>Why is my internet slow or down?</b></summary>

Run "Why isn't it working?": a 5-step check from your device to the web shows exactly which step fails, and live ping shows latency and jitter.

</details>

<details><summary><b>Which ports has my router opened to the internet?</b></summary>

The router mirror reads UPnP rules (read-only) and shows ports exposed to the internet, double NAT and CGNAT.

</details>

<details><summary><b>Does it need location permission?</b></summary>

No. Android hides other devices' hardware addresses, so the app identifies devices from names, ports and services instead.

</details>

<details><summary><b>Does it send my network data anywhere?</b></summary>

No. Results stay on the device in an encrypted vault. Only the last two steps of the internet check reach the target you choose.

</details>

All 10 answers: [docs/faq.md](docs/faq.md)

## Good to know

- Scan only networks you own or have explicit permission to inspect.
- The industrial lens only reads; on delicate networks use gentle mode and agree scans with the plant owner.

**This page in other languages:** [de-DE](docs/i18n/README.de-DE.md) · [es-ES](docs/i18n/README.es-ES.md) · [fr-FR](docs/i18n/README.fr-FR.md) · [id](docs/i18n/README.id.md) · [it-IT](docs/i18n/README.it-IT.md) · [nl-NL](docs/i18n/README.nl-NL.md) · [pl-PL](docs/i18n/README.pl-PL.md) · [pt-BR](docs/i18n/README.pt-BR.md) · [tr-TR](docs/i18n/README.tr-TR.md)

## License and support

- Free for personal and educational use. Business use: see the [terms](https://www.deskito.app/en/terms) or write to [licenze@deskito.app](mailto:licenze@deskito.app).
- Privacy policy: [www.deskito.app/en/privacy](https://www.deskito.app/en/privacy) · details for this app: [privacy and permissions](docs/privacy-and-permissions.md).
- Questions and feedback: [deskitoapp@gmail.com](mailto:deskitoapp@gmail.com).
- Source code is not public. This repository hosts the Windows releases, documentation and changelog.

## More Deskito apps

| App | What it does |
| :--- | :--- |
| [Deskito Factory](https://github.com/deskitoapp/factory) | Read machine and PLC tags from your phone — no heavy vendor suites. |
| [Deskito Flow](https://github.com/deskitoapp/flow) | Plan a real project with Gantt and deadlines without a steep course. |
| [Deskito Notes](https://github.com/deskitoapp/notes) | Do the inspection and hand over the PDF report before leaving. |
| [Deskito Print](https://github.com/deskitoapp/print) | Print labels, barcodes and packing forms right from the warehouse. |
| [Deskito Diff](https://github.com/deskitoapp/diff) | Return to the exact spot and see what changed between two photos. |
| [Deskito Space](https://github.com/deskitoapp/space) | Walk through a room and get a 2D floor plan and a 360° tour in one file. |
| [Deskito Measure](https://github.com/deskitoapp/measure) | Count and measure parts in seconds from a single photo. |
| [Deskito Send](https://github.com/deskitoapp/send) | Move files and notes between phone and PC — no cables, no cloud. |
| [Deskito Pulse](https://github.com/deskitoapp/pulse) | Hear if a machine is unhealthy with your phone — before it breaks. |
| [Deskito Meeting](https://github.com/deskitoapp/meeting) | Real-time meeting minutes, offline and without recording. Nothing leaves the device. |
| [Deskito MQTT](https://github.com/deskitoapp/mqtt) | Local MQTT broker, live topic inspector, bridge and IoT dashboards offline. |
| [Deskito Expenses](https://github.com/deskitoapp/expenses) | Offline expense reports: receipts, mileage and trips ready in PDF and XLSX. |

<p align="center"><sub>Deskito Net is part of <a href="https://www.deskito.app/en">Deskito</a>: simple apps for field and office work that run on your device, with no account and no cloud.</sub></p>
