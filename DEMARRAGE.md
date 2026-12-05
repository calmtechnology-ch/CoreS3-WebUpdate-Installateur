# Démarrage rapide — CoreS3-WebUpdate-Installateur v0.2.0

Ouvrez directement l'installateur public en HTTPS dans **Google Chrome** ou **Microsoft Edge** sur ordinateur :

- **GitHub Pages (recommandé, sans Python) :** `https://calmtechnology-ch.github.io/CoreS3-WebUpdate-Installateur/`
- *(Option locale uniquement si vous utilisez le dossier téléchargé : lancez `python -m http.server 8000 --bind 127.0.0.1` puis ouvrez `http://localhost:8000`.)*

## Étape 1 — Installer CoreS3-WebUpdate v0.1.0 par USB

1. Branchez le **M5Stack CoreS3** avec un **câble USB-C de données**.
2. Maintenez le bouton **RESET** sous le boîtier (~3 s) jusqu'à l'allumage de la **LED interne verte**, puis relâchez.
3. Cliquez sur **Installer CoreS3-WebUpdate v0.1.0 (USB)**, choisissez le port du CoreS3 et confirmez le flash. Cette installation remplace le firmware existant.
4. Après le flash, appuyez brièvement sur **RESET** si l'écran reste noir.

## Étape 2 — Configurer le Wi-Fi et passer en v0.1.1 par OTA

1. Connectez votre ordinateur au réseau Wi-Fi **`CoreS3-Setup`** avec le code à 8 caractères affiché sur l'écran du CoreS3.
2. Ouvrez `http://192.168.4.1`, configurez votre Wi-Fi domestique, puis reconnectez l'ordinateur à ce réseau.
3. Ouvrez l'adresse IP affichée sur l'écran du CoreS3 (`http://<IP>`). La version doit être **`0.1.0`**. Vous pouvez débrancher le câble USB de l'ordinateur (gardez le CoreS3 sur batterie ou chargeur).
4. Téléchargez **`CoreS3-WebUpdate-0.1.1-OTA.bin`** depuis la page d'installation.
5. Touchez l'écran du CoreS3 (autorisation valable **120 s**), actualisez la page locale, sélectionnez **`CoreS3-WebUpdate-0.1.1-OTA.bin`** et cliquez sur **Installer la mise à jour**.
6. Après le redémarrage, vérifiez **`0.1.1`** et la reconnexion Wi-Fi automatique.

## Étape 3 — Installer CoreS3-AnimatedDisplay v0.2.0 par OTA

1. Téléchargez **`CoreS3-AnimatedDisplay-0.2.0-OTA.bin`** depuis la page d'installation.
2. Touchez l'écran du CoreS3 (fenêtre **120 s**), actualisez `http://<IP>/`, sélectionnez **`CoreS3-AnimatedDisplay-0.2.0-OTA.bin`** et cliquez sur **Installer la mise à jour**.
3. Après le redémarrage, l'animation `SPLASH` s'affiche et le CoreS3 rejoint automatiquement le même réseau Wi-Fi.
4. Un appui court change de mode animé ; un appui long relance `SPLASH`. La petite **icône Wi-Fi en haut à droite** ouvre le panneau système (version, IP, bouton **Autoriser OTA** pendant 120 s).
