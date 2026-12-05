# Changelog

Toutes les modifications notables de **CoreS3-WebUpdate-Installateur** sont documentées dans ce fichier.

All notable changes to **CoreS3-WebUpdate-Installateur** are documented in this file.

## [0.2.0] — 2026-12-05

### Ajouté / Added
- **Page Web publique bilingue FR/EN** (`index.html`) conçue pour un hébergement HTTPS sur GitHub Pages (sélecteur de langue interactif, sans Python, PlatformIO ni Arduino IDE).
- **Parcours structuré en 3 étapes** :
  1. Installation initiale par USB (`CoreS3-WebUpdate-0.1.0-FULL-flash-at-0x0.bin`) via ESP Web Tools (`10.1.1`) et le manifeste existant (`manifest.json`), avec instructions de mode téléchargement et avertissement de remplacement du firmware.
  2. Première mise à jour OTA (`CoreS3-WebUpdate-0.1.1-OTA.bin`), avec guide de configuration Wi-Fi (`CoreS3-Setup`), accès au serveur Web local et autorisation tactile de 120 secondes.
  3. Téléchargement et installation OTA du firmware validé **`CoreS3-AnimatedDisplay-0.2.0-OTA.bin`** (`2 745 072` octets, SHA-256 `83b454556e69acdc869a1b967a0e1f5a84c376778e3c3ace40df6b183145af13`), avec présentation des fonctionnalités et du panneau système.
- **Documentation intégrée** : différence FULL vs OTA, récupération USB, compatibilité des navigateurs, précautions pendant le flashage, limites de sécurité du serveur Web local et liens vers les trois dépôts GitHub.
- **Préparation GitHub Pages** : ajout de `.nojekyll`, vérification des chemins relatifs et des liens de téléchargement.
- **Licences et conformité** : ajout de `LICENSE` (MIT) et `THIRD_PARTY_NOTICES.md` (licences du code embarqué, ESP Web Tools et ressources graphiques procédurales).

### Modifié / Changed
- Mise à jour de `README.md` (bilingue FR/EN) et `DEMARRAGE.md` pour refléter l'utilisation publique sur GitHub Pages et le parcours complet en 3 étapes.

### Inchangé / Unchanged
- `manifest.json`, `CoreS3-WebUpdate-0.1.0-FULL-flash-at-0x0.bin` et `CoreS3-WebUpdate-0.1.1-OTA.bin` conservés à l'identique.

## [0.1.0] — 2026-12-04

### Ajouté / Added
- Version initiale de l'installateur local basé sur ESP Web Tools (`10.1.1`) pour `CoreS3-WebUpdate-0.1.0-FULL-flash-at-0x0.bin` et `CoreS3-WebUpdate-0.1.1-OTA.bin`.
- Ajout de `manifest.json`, `index.html`, `DEMARRAGE.md` et `README.md` bilingue.
