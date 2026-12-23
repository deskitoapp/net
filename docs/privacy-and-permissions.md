# Deskito Net: privacy and permissions

Deskito apps work on your device. There is no Deskito account, no advertising, no tracking and no analytics, and no usage data is collected. This page lists exactly what the app can access and why.

## Network

Scans stay on your local network. Only the last two steps of the internet check, when you start it, contact the external target you choose. No location permission, no account, no cloud.

```mermaid
flowchart LR
  app["Deskito Net"] -->|"scan · ping · ports · UPnP"| lan["Devices on your LAN"]
  app -->|"only when you run the internet check"| target(("Target you choose"))
  app --> vault[("Encrypted vault per site")]
```

## Android permissions

| Permission | Why |
| :--- | :--- |
| **INTERNET, ACCESS_NETWORK_STATE, ACCESS_WIFI_STATE** | To scan devices and ports on your local network. |
| **CHANGE_WIFI_MULTICAST_STATE** | To discover devices that announce themselves (mDNS, SSDP). |

You can check them on your phone in **Settings → Apps → Deskito Net → Permissions**, or in the "About this app" section of the Google Play listing.

## Where your data is stored

- **Android:** in the app's private storage, readable only by the app.
- **Windows:** `%LOCALAPPDATA%\DeskitoNet`. The program itself is installed separately, so updating or uninstalling keeps your data. Delete this folder to reset the app.
- **Stored as:** On the device, in a separate encrypted vault per site (XChaCha20-Poly1305).

## What is never collected

- No account, e-mail or phone number.
- No analytics, crash reporting or advertising identifiers.
- No contacts, location or call logs.

Full policy: [www.deskito.app/en/privacy](https://www.deskito.app/en/privacy). Questions: [deskitoapp@gmail.com](mailto:deskitoapp@gmail.com).
