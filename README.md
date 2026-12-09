# GamingView — Mr-Aurevo-X

Journal local du jeu, de l'IA, de l'informatique et de l'industrie qui les fabrique.  
Local news reader for gaming, AI, computing and the hardware industry.

**Windows 10 / 11 · 64 bits** · PolyForm Noncommercial 1.0.0 · binaire **non signé** (SmartScreen possible).

Release : [Latest](https://github.com/Mr-Aurevo-X/GamingView-Releases/releases/latest) → `GamingView_X.Y.Z_x64-setup.exe`  
Sources : dépôt privé (développement uniquement). Ce dépôt ne contient que les publications.

---

## FR — Installation

1. Télécharge l'installateur `GamingView_…_x64-setup.exe` depuis [Releases](https://github.com/Mr-Aurevo-X/GamingView-Releases/releases/latest).
2. Lance-le. Si Windows affiche « Windows a protégé votre ordinateur » : **Informations complémentaires** → **Exécuter quand même** (binaire non signé, ce n'est pas un verdict antivirus).
3. Ouvre GamingView depuis le menu Démarrer.

**WebView2** est nécessaire (déjà présent sur Windows 10 et 11 à jour) :

```powershell
winget install -e --id Microsoft.EdgeWebView2Runtime
```

### Mises à jour

L'application lit `latest.json` de la dernière publication de ce dépôt, au démarrage puis toutes les 24 heures (réglable dans **Réglages**, ou désactivable). Si une version plus récente existe, une pastille apparaît dans la barre de titre. Le bouton ouvre la page de la publication. **Rien ne se télécharge ni ne s'installe tout seul.** Installe la nouvelle version par-dessus l'ancienne : tes réglages sont gardés.

## EN — Install

1. Download `GamingView_…_x64-setup.exe` from [Releases](https://github.com/Mr-Aurevo-X/GamingView-Releases/releases/latest).
2. Run it. If SmartScreen shows "Windows protected your PC": **More info** → **Run anyway** (unsigned binary, not an antivirus verdict).
3. Open GamingView from the Start menu.

The app checks `latest.json` from this repository's latest release at startup and then every 24 hours (configurable or off in **Settings**). Nothing downloads or installs by itself: the button opens the release page.

---

## Contenu / Contents

- `GamingView_X.Y.Z_x64-setup.exe` — installateur Windows (NSIS)
- `latest.json` — numéro de la dernière version, lu par l'application

Pas de compte, pas de télémétrie. Réseau : flux RSS publics, traduction MyMemory, indices de prix, et cette vérification de version. Détail : `PRIVACY.md`. Composants tiers : `THIRD_PARTY_NOTICES.md`.

Copyright (c) 2026 Mr-Aurevo-X. All rights reserved. Licence : `LICENSE` (résumé : `LICENSE.fr.md`). Marque : `TRADEMARK.md`.  
Dépôt en lecture seule : pas d'issues ni de pull requests.
