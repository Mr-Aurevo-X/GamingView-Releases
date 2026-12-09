# Privacy Policy / GDPR — GamingView

Publisher: Mr-Aurevo-X · Product: GamingView  
Copyright (c) 2026 Mr-Aurevo-X. All rights reserved.

## 1. Publisher collection: none

Mr-Aurevo-X does **not** collect personal data. There is **no** analytics tracker, **no** crash-reporting telemetry, **no** user account, and **no** Mr-Aurevo-X server. GamingView has no backend of its own.

Because the publisher does not gather, store, or receive personal data, GDPR rights that assume a publisher-side filing (access / erasure on our servers) do not apply. You may uninstall the app and delete its local data at any time.

## 2. What stays on this computer

| Data | Where |
|------|-------|
| Settings, followed actors, read stories, theme | WebView `localStorage` |
| Feed cache | `wire-cache.json` in the app's local data folder |
| Translation cache | `translations.json` in the app's local data folder |
| Price caches | `prices-cache.json`, `model-prices-v2.json`, `price-history.json` in the app's local data folder |

The local data folder is `%APPDATA%\be.gamingview.desktop\` on Windows.

## 3. Network requests (not publisher telemetry)

| Request | Why | With whom |
|---------|-----|-----------|
| Public RSS / Atom feeds | Read the headlines | The outlets listed in `src/lib/feeds.ts` (about sixty), minus those you switch off, plus the feeds you add yourself in **Settings** (https only) |
| Automatic translation | A title or excerpt in another language | `api.mymemory.translated.net` — **only that text leaves this PC** |
| Price index | Prices tab | `raw.githubusercontent.com` (Pricify data) |
| Price history | Prices tab, older series | `pricedrift.com.au` |
| Version check | Read the latest version number, at startup then every 24 h (configurable, can be turned off in Settings). Nothing is downloaded | `github.com` (public repository `Mr-Aurevo-X/GamingView-Releases`) |
| Article links | Opened when **you** click | The original outlet's site, under its own privacy policy |

These requests carry the usual technical data of any HTTP request (IP address, user agent). Each operator handles it under its own policy. No identifier, account, or reading history is added by GamingView.

## 4. Contact

GitHub: https://github.com/Mr-Aurevo-X
