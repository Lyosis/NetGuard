<p align="center">
  <img src="NetGuard/Assets.xcassets/AppIcon.appiconset/Icon-512.png" width="120" alt="NetGuard icon" />
</p>

<h1 align="center">NetGuard</h1>

<p align="center">
  A native macOS network scanner and security auditor — built entirely in SwiftUI.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/macOS-15%2B-000000?style=flat&logo=apple&logoColor=white" />
  <img src="https://img.shields.io/badge/Swift-5%20language%20mode-FA7343?style=flat&logo=swift&logoColor=white" />
  <img src="https://img.shields.io/badge/SwiftUI-5-0071E3?style=flat" />
  <img src="https://img.shields.io/badge/SwiftData-✓-34C759?style=flat" />
  <img src="https://img.shields.io/badge/license-MIT-lightgrey?style=flat" />
  <img src="https://img.shields.io/badge/UI-EN%20%2F%20FR-blue?style=flat" />
</p>

---

## Overview

**NetGuard** scans your local network, identifies every connected device, checks open ports, inspects SSL certificates, detects known vulnerabilities, and runs a passive security audit. Everything stays on your Mac: the scan only talks to devices on your local network, plus reverse-DNS lookups of local addresses sent to your router and, failing that, to the DNS server configured on your Mac.

No telemetry. No cloud. No subscription.

---

## Download

**[Download NetGuard 1.1.6](https://github.com/Lyosis/NetGuard/releases/latest)** — signed with a Developer ID and notarized by Apple, so it runs without Gatekeeper warnings. Requires macOS 15.0+ on Apple Silicon.

> ### ✅ The full-scan networking issue is fixed in 1.1.2
>
> Versions 1.0, 1.1 and 1.1.1 could leave the host Mac with **no network connectivity** — local *and* internet — after a full scan, until restart. Other devices on the network were never affected, and quick scan was never affected.
>
> The cause: the sweep opened three TCP connections to each of the 254 subnet addresses within nine seconds. A third-party application firewall performing synchronous reverse-DNS lookups on every observed address would saturate its thread pool and stop issuing verdicts, freezing the machine's socket stack.
>
> 1.1.2 removes those discovery probes — the ARP table already provides the same information — and caps scan concurrency globally. Validated over four full scans on a real network, with no regression in device detection. Details: [#41](https://github.com/Lyosis/NetGuard/issues/41).
>
> **If you run a third-party application firewall**, allowing NetGuard in its application list is still recommended: scans complete faster and the firewall no longer has to arbitrate every connection.

---

## Screenshots

| Network Map | Device Detail |
|:-----------:|:-------------:|
| ![Network map with 18 devices on a demo network](docs/screenshots/01-map-overview.png) | ![Router detail panel — NETGEAR-Orbi](docs/screenshots/02-device-detail.png) |

| Alerts Panel | Filter by Device Type |
|:------------:|:--------------------:|
| ![All alerts modal — 6 security findings](docs/screenshots/03-alerts.png) | ![Filter menu open on the network map](docs/screenshots/04-filter.png) |

---

## Features

### 🔍 Network Discovery
- **Full scan** — ping sweep → port scan → OS fingerprinting → service enrichment
- **Quick scan** — host discovery only (no port scan)
- Resolves hostnames via reverse DNS (your router first, then the system resolver), NetBIOS (`smbutil`) and mDNS/Bonjour — known issue: mDNS currently returns no names on some networks, under investigation
- OUI vendor lookup from MAC address
- OS guessing from TTL fingerprint

### 🗺 Visual Network Map
- Interactive topology view — router at center, devices in orbit
- Zoom in/out with scroll wheel, trackpad pinch, or ± buttons
- Filter by device type (router, computer, phone, IoT, printer…)
- Search bar for quick device lookup
- Click any node to open the detail panel

### 🔒 Security Audit
- **Risk score** (0–100) per device with color-coded gauge
- Detects dangerous open ports: Telnet, FTP, VNC, RDP, SMB, exposed databases…
- Checks for expired or self-signed SSL certificates, and unknown certificate authorities
- Tests default credentials (admin/admin, admin/1234…) against web interfaces on LAN
- Flags unknown devices as potential intrusions

### 🔔 Intrusion Detection & Notifications
- Compares each scan against the known-device database
- Sends a macOS notification when a new device appears on the network
- Persistent alerts panel with severity levels: critical / high / medium / low

### 📊 Scan History
- Every scan is saved as a `ScanSnapshot` (SwiftData)
- History tab shows date, duration, device count, alert count, new device count
- Delete individual entries via context menu

### 🌐 Device Detail Panel
- IP, MAC, vendor, hostname, open ports
- HTTP banner and page title
- SSL certificate details (subject, issuer, validity, trust status)
- Security audit results with per-finding explanations
- "Open in browser" button (shown only when a real HTTP interface is detected)
- "Diagnose network" shortcut → opens macOS Network Preferences

---

## Architecture

```
NetGuard/
├── NetGuardApp.swift
├── ContentView.swift               ← HSplitView (Sidebar | Map | Detail)
├── Models/
│   ├── NetworkDevice.swift         ← core entity
│   ├── NetworkAlert.swift          ← security alerts
│   ├── ScanResult.swift
│   ├── ScanSnapshot.swift          ← SwiftData scan history
│   └── CertificateInfo.swift       ← SSL certificate model
├── Services/
│   ├── AppState.swift              ← @MainActor central ViewModel
│   ├── NetworkScanner.swift        ← ping sweep via /sbin/ping
│   ├── PortScanner.swift           ← NWConnection port scan
│   ├── DeviceEnricher.swift        ← mDNS, NetBIOS, HTTP, SSL
│   ├── SecurityAuditor.swift       ← actor — risk score + credential check
│   ├── VulnerabilityChecker.swift  ← generates NetworkAlert list
│   ├── NotificationService.swift   ← UNUserNotificationCenter
│   ├── NetworkMonitor.swift        ← NWPathMonitor
│   ├── NetworkInfoService.swift    ← local IP, gateway, Wi-Fi info
│   ├── OUIDatabase.swift           ← MAC → vendor lookup
│   ├── SSDPDiscovery.swift         ← UPnP/SSDP discovery
│   ├── CertificateInspector.swift  ← SecTrust / SecCertificate
│   └── ScanCache.swift
├── Views/
│   ├── SidebarView.swift           ← metrics, alerts, scan controls
│   ├── NetworkMapView.swift        ← interactive topology map
│   ├── DeviceDetailView.swift      ← right panel — full device info
│   └── HistoryView.swift           ← scan history tab
└── Utils/
    ├── L10n.swift                  ← type-safe localization enum
    └── Localizable.xcstrings       ← FR + EN string catalog
```

**Concurrency model**
- All services are `actor`-isolated. The project still builds in Swift 5 language mode; enabling Swift 6 strict concurrency is tracked in [#31](https://github.com/Lyosis/NetGuard/issues/31)
- `AppState` is `@MainActor` — single source of truth for the UI
- `SecurityAuditor` runs credential checks on a background actor, never on main thread

---

## Requirements

| Requirement | Version |
|---|---|
| macOS | **15.0 or later** |
| Xcode | **16.0 or later** |
| Swift | **Swift 6 compiler, Swift 5 language mode** |
| Architecture | **Apple Silicon (M-series)** |

> NetGuard is **not sandboxed** — it requires direct network access (`/sbin/ping`, `NWConnection`, `/usr/bin/smbutil`, `/usr/bin/dig`). Distribution outside the Mac App Store only.

---

## Build & Run

```bash
git clone https://github.com/Lyosis/NetGuard.git
cd NetGuard
open NetGuard.xcodeproj
```

Select the **NetGuard** scheme, choose **My Mac**, then press **⌘R**.

No external dependencies — no SPM packages, no CocoaPods.

> **Note:** the first scan will prompt for Local Network access. Grant it when macOS asks.

---

## Permissions

NetGuard requires the following on first launch:

| Permission | Reason |
|---|---|
| Local Network | Discover and scan devices on your LAN |
| Notifications | Alert you when a new device is detected |

No other entitlements are requested. NetGuard never connects to the internet.

---

## Localization

The UI is **fully localized in English and French**. NetGuard follows your macOS system language automatically — no in-app setting required. On a system set to any other language, it falls back to English.

To add another language, open `NetGuard/Localizable.xcstrings` in Xcode, add the language, and translate the strings. Contributions welcome.

---

## Roadmap

Done:
- [x] English localization (EN + FR, follows system language)
- [x] `NWBrowser` Bonjour discovery, resolved without connecting to devices (1.1.6)
- [x] `SFCertificatePanel` — native macOS "View Certificate" button
- [x] Device fingerprinting (Bonjour services and Apple model × HTTP banner × UPnP × OUI × hostname)
- [x] User names, notes and type override per device (persisted in SwiftData)
- [x] VoiceOver labels on the map, sidebar alerts and device detail

Planned:
- [ ] Generic "Computer" type for Windows and Linux PCs — [#61](https://github.com/Lyosis/NetGuard/issues/61)
- [ ] Generic "Phone" type for Android phones — [#62](https://github.com/Lyosis/NetGuard/issues/62)
- [ ] Always-visible map search with exact IP matching — [#63](https://github.com/Lyosis/NetGuard/issues/63)
- [ ] Scheduled background scans (`NSBackgroundActivityScheduler`)
- [ ] Swift 6 strict concurrency — [#31](https://github.com/Lyosis/NetGuard/issues/31)
- [ ] FoundationModels — on-device AI security recommendations (macOS 26 + Apple Intelligence)

---

## Contributing

Pull requests are welcome. For significant changes, please open an issue first to discuss what you'd like to change.

```
Feature branches  →  PR  →  merge to main
```

Code style: follow Swift API Design Guidelines, code ready for Swift 6 strict concurrency (see #31), no force-unwraps in production paths.

---

## License

MIT © [Wilfrid Bombilaj](https://github.com/Lyosis)

---

<p align="center">
  Built on Apple Silicon · SwiftUI · Swift · No telemetry
</p>
