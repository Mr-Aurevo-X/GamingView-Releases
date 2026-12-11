# GamingView — Mr-Aurevo-X

[![License: PolyForm Noncommercial 1.0.0](https://img.shields.io/badge/license-PolyForm%20Noncommercial%201.0.0-blue)](LICENSE)

Local desktop news reader for gaming, AI, computing and the hardware industry.

**Windows 10 / 11 · 64-bit** · PolyForm Noncommercial 1.0.0 · **unsigned** binary (SmartScreen may warn).

Release: [Latest](https://github.com/Mr-Aurevo-X/GamingView-Releases/releases/latest) → `GamingView_X.Y.Z_x64-setup.exe`  
Source code: private repository (development only). This repository only hosts releases.

---

![GamingView](docs/screenshots/ui.png)

## Install

1. Download `GamingView_…_x64-setup.exe` from [Releases](https://github.com/Mr-Aurevo-X/GamingView-Releases/releases/latest).
2. Run it. If SmartScreen shows "Windows protected your PC": **More info** → **Run anyway**. The binary is not code-signed; this is a reputation warning, not an antivirus verdict.
3. Open GamingView from the Start menu.

**Upgrading from 0.6.0 or older:** the installer shows "Already Installed". Choose **"Do not uninstall"**, then Next. "Uninstall before installing" fails with "Unable to uninstall!" because the registered publisher changed (gamingview → Mr-Aurevo-X) and the installer can no longer find the old folder. Version 0.7.0 then installs over the old one, in the same folder, and keeps your settings. This is needed only once: later updates work normally.

**WebView2** is required (already present on up-to-date Windows 10 and 11):

```powershell
winget install -e --id Microsoft.EdgeWebView2Runtime
```

## Updates

The app reads `latest.json` from this repository's latest release, at startup and then every 24 hours (configurable, or off, in **Settings**). When a newer version exists, a banner appears under the header: "See the release" opens the release page, "Later" closes it. **Nothing downloads or installs by itself.** Install the new version over the old one: your settings are kept.

## Contents

- `GamingView_X.Y.Z_x64-setup.exe` — Windows installer (NSIS)
- `latest.json` — latest version number, read by the app

No account, no telemetry. Network use: public RSS feeds, MyMemory translation, price indices, and this version check. Details: `PRIVACY.md`. Third-party components: `THIRD_PARTY_NOTICES.md`. Security reports: `SECURITY.md`.

Read-only repository: no issues or pull requests.

## License

GamingView is licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE). Required notice and copyright: [NOTICE](NOTICE). Trademarks: [TRADEMARK.md](TRADEMARK.md). An informative French summary is in [LICENSE.fr.md](LICENSE.fr.md); only the English text is binding.

Copyright (c) 2026 Mr-Aurevo-X. All rights reserved.
