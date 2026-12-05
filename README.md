# CoreS3-WebUpdate-Installateur v0.2.0

[Français](#français) | [English](#english)

---

## Français

Installateur Web public hébergeable en HTTPS sur **GitHub Pages**, destiné aux lecteurs d'un article Instructables. Il permet d'installer **CoreS3-WebUpdate** par USB puis **CoreS3-AnimatedDisplay** sans fil sur un **M5Stack CoreS3 (ESP32-S3)** directement depuis le navigateur — **sans Python, PlatformIO ni Arduino IDE**.

- **Page d'installation publique (GitHub Pages) :** `https://calmtechnology-ch.github.io/CoreS3-WebUpdate-Installateur/`
- **Dépôts de référence :**
  - [CoreS3-WebUpdate-Installateur](https://github.com/calmtechnology-ch/CoreS3-WebUpdate-Installateur)
  - [CoreS3-WebUpdate](https://github.com/calmtechnology-ch/CoreS3-WebUpdate)
  - [CoreS3-AnimatedDisplay](https://github.com/calmtechnology-ch/CoreS3-AnimatedDisplay)

### Contenu du dépôt et intégrité des binaires

| Fichier | Taille (octets) | SHA-256 | Rôle |
| :--- | ---: | :--- | :--- |
| `index.html` | — | — | Page Web bilingue FR/EN en 3 étapes (ESP Web Tools `10.1.1`). |
| `manifest.json` | — | — | Manifeste ESP Web Tools (`ESP32-S3`, offset `0x0`). |
| `CoreS3-WebUpdate-0.1.0-FULL-flash-at-0x0.bin` | `1 031 600` | `699f1aa57a3ed9449054df0f73047d6c0b4df84c455a546b6ef085111e05a1a0` | Image complète (bootloader + partitions + v0.1.0) pour le flash USB initial. |
| `CoreS3-WebUpdate-0.1.1-OTA.bin` | `966 064` | `14d73d791aabb42d91b3fdf53e5b306d0b987d372b8df5e0a0a06724fdb694f8` | Firmware OTA v0.1.1 pour la première mise à jour sans fil. |
| `CoreS3-AnimatedDisplay-0.2.0-OTA.bin` | `2 745 072` | `83b454556e69acdc869a1b967a0e1f5a84c376778e3c3ace40df6b183145af13` | Application animée LVGL 9 validée (`87,26 %` de la partition OTA de 3 Mio). |
| `.nojekyll` | — | — | Désactive le traitement Jekyll sur GitHub Pages. |
| `DEMARRAGE.md` | — | — | Guide rapide en français. |
| `CHANGELOG.md` | — | — | Historique des versions. |
| `LICENSE` / `THIRD_PARTY_NOTICES.md` | — | — | Licence MIT et notices open-source / ressources graphiques. |

### Parcours en 3 étapes

#### Étape 1 — Installation initiale par USB (`v0.1.0 FULL`)

> **Attention :** Cette étape remplace entièrement le firmware et la table des partitions existants sur le CoreS3. Ne débranchez pas le câble USB pendant le flashage.

1. Ouvrez la page d'installation en **HTTPS** dans **Google Chrome** ou **Microsoft Edge** sur ordinateur.
2. Branchez le **M5Stack CoreS3** avec un **câble USB-C de données**.
3. Placez le CoreS3 en **mode téléchargement** : maintenez le bouton **RESET** sous le boîtier (~3 s) jusqu'à l'allumage de la **LED interne verte**, puis relâchez.
4. Cliquez sur **Installer**, sélectionnez le port série du CoreS3 et confirmez le flash.
5. Après le flash, appuyez brièvement sur **RESET** si l'écran reste noir.

#### Étape 2 — Première mise à jour OTA (`v0.1.1 OTA`)

1. **Configuration Wi-Fi :** connectez votre ordinateur au réseau Wi-Fi **`CoreS3-Setup`** avec le code à 8 caractères affiché sur l'écran du CoreS3, ouvrez `http://192.168.4.1`, configurez votre Wi-Fi domestique, puis reconnectez votre ordinateur à ce réseau.
2. **Serveur Web local :** ouvrez l'adresse IP locale affichée sur l'écran du CoreS3 (`http://<IP>`) et vérifiez la version **`0.1.0`**. Vous pouvez débrancher le câble USB de l'ordinateur (laissez le CoreS3 sur batterie ou chargeur).
3. Téléchargez **`CoreS3-WebUpdate-0.1.1-OTA.bin`** depuis la page d'installation.
4. **Autorisation tactile (120 s) :** touchez l'écran du CoreS3, actualisez la page Web locale, sélectionnez `CoreS3-WebUpdate-0.1.1-OTA.bin` et cliquez sur **Installer la mise à jour**.
5. Après le redémarrage automatique, vérifiez que la version affiche **`0.1.1`** et que la reconnexion Wi-Fi est automatique.

#### Étape 3 — Installation de `CoreS3-AnimatedDisplay` (`v0.2.0 OTA`)

1. Téléchargez **`CoreS3-AnimatedDisplay-0.2.0-OTA.bin`** depuis la page d'installation.
2. Touchez l'écran du CoreS3 (autorisation de **120 s**), actualisez `http://<IP>/`, sélectionnez `CoreS3-AnimatedDisplay-0.2.0-OTA.bin` et cliquez sur **Installer la mise à jour**.
3. Après le redémarrage, `SPLASH` s'affiche et le CoreS3 se reconnecte au même réseau Wi-Fi.
4. **Fonctionnalités et panneau système :**
   - Animations LVGL 9 (`SPLASH`, `IDLE`, `LISTENING`, `THINKING`, `SPEAKING`) : appui court pour changer de mode, appui long pour relancer `SPLASH`.
   - **Panneau système :** touchez la petite icône Wi-Fi en haut à droite pour afficher la version (`0.2.0`), l'état Wi-Fi, l'adresse IP locale, le bouton **Autoriser OTA** (compte à rebours `120 s`) et **Fermer** (isolation tactile complète).

### Différence entre FULL et OTA

- **FULL (`*-FULL-flash-at-0x0.bin`) :** bootloader (`0x0`) + table des partitions (`0x8000`) + application (`0x10000`). Flashé par USB à `0x0` pour la première installation ou la récupération ; remplace la table des partitions.
- **OTA (`*-OTA.bin`) :** application uniquement (en-tête ESP32 `0xE9`, max 3 Mio). Téléversé depuis le navigateur dans la partition inactive (`ota_0` ou `ota_1`) ; conserve le bootloader, la table des partitions et les identifiants Wi-Fi en NVS.

### Récupération USB, compatibilité et sécurité

- **Récupération USB :** maintenez **RESET** (~3 s) jusqu'à la **LED verte**, puis relancez l'Étape 1 sur la page Web (ou `python -m esptool --chip esp32s3 --port COMx write_flash 0x0 CoreS3-WebUpdate-0.1.0-FULL-flash-at-0x0.bin`).
- **Navigateurs :** Chrome ou Edge sur ordinateur (Web Serial + HTTPS) pour l'Étape 1 ; tout navigateur moderne sur le réseau local pour les Étapes 2 et 3.
- **Précautions :** utilisez un câble USB-C de données, ne coupez jamais l'alimentation pendant le flash ou l'OTA. Le rollback automatique au démarrage n'est pas configuré dans ces firmwares.
- **Limites de sécurité :** serveur HTTP local (sans TLS) réservé à un réseau local de confiance, protégé par une autorisation tactile physique (120 s) et un jeton 128 bits à usage unique. Aucun service cloud ni mise à jour automatique.

### Déploiement sur GitHub Pages

1. Dans les paramètres du dépôt GitHub, ouvrez **Settings → Pages**.
2. Sous **Build and deployment**, choisissez **Deploy from a branch**.
3. Sélectionnez la branche **`main`** et le dossier **`/ (root)`**, puis enregistrez.
4. GitHub publie la page en HTTPS à l'adresse `https://calmtechnology-ch.github.io/CoreS3-WebUpdate-Installateur/`.

*(Pour un test local facultatif sans GitHub Pages : `python -m http.server 8000 --bind 127.0.0.1` puis `http://localhost:8000`.)*

### Licences

L'installateur Web est distribué sous licence **MIT** ([LICENSE](LICENSE)). Les licences des composants open-source embarqués et la provenance procédurale des ressources graphiques sont documentées dans [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

---

## English

Public web installer ready for HTTPS hosting on **GitHub Pages**, designed for readers of an Instructables article. It lets users flash **CoreS3-WebUpdate** over USB and then wirelessly install **CoreS3-AnimatedDisplay** on an **M5Stack CoreS3 (ESP32-S3)** directly from their browser — **without Python, PlatformIO, or Arduino IDE**.

- **Public installer URL (GitHub Pages):** `https://calmtechnology-ch.github.io/CoreS3-WebUpdate-Installateur/`
- **Reference repositories:**
  - [CoreS3-WebUpdate-Installateur](https://github.com/calmtechnology-ch/CoreS3-WebUpdate-Installateur)
  - [CoreS3-WebUpdate](https://github.com/calmtechnology-ch/CoreS3-WebUpdate)
  - [CoreS3-AnimatedDisplay](https://github.com/calmtechnology-ch/CoreS3-AnimatedDisplay)

### Repository Contents & Binary Integrity

| File | Size (bytes) | SHA-256 | Purpose |
| :--- | ---: | :--- | :--- |
| `index.html` | — | — | Bilingual FR/EN 3-step web installer (ESP Web Tools `10.1.1`). |
| `manifest.json` | — | — | ESP Web Tools manifest (`ESP32-S3`, offset `0x0`). |
| `CoreS3-WebUpdate-0.1.0-FULL-flash-at-0x0.bin` | `1,031,600` | `699f1aa57a3ed9449054df0f73047d6c0b4df84c455a546b6ef085111e05a1a0` | Full flash image (bootloader + partitions + v0.1.0) for initial USB flash. |
| `CoreS3-WebUpdate-0.1.1-OTA.bin` | `966,064` | `14d73d791aabb42d91b3fdf53e5b306d0b987d372b8df5e0a0a06724fdb694f8` | OTA firmware v0.1.1 for the first wireless update. |
| `CoreS3-AnimatedDisplay-0.2.0-OTA.bin` | `2,745,072` | `83b454556e69acdc869a1b967a0e1f5a84c376778e3c3ace40df6b183145af13` | Validated LVGL 9 animated display app (`87.26%` of the 3 MiB OTA partition). |
| `.nojekyll` | — | — | Disables Jekyll processing on GitHub Pages. |
| `DEMARRAGE.md` | — | — | Quick-start guide in French. |
| `CHANGELOG.md` | — | — | Version history. |
| `LICENSE` / `THIRD_PARTY_NOTICES.md` | — | — | MIT license and open-source / graphical asset notices. |

### 3-Step Installation Flow

#### Step 1 — Initial USB Installation (`v0.1.0 FULL`)

> **Warning:** This step completely replaces the existing firmware and partition table on the CoreS3. Do not unplug USB during flashing.

1. Open the installer page over **HTTPS** in desktop **Google Chrome** or **Microsoft Edge**.
2. Connect the **M5Stack CoreS3** using a **USB-C data cable**.
3. Enter **download mode**: hold the bottom **RESET** button (~3 s) until the internal **green LED** lights up, then release.
4. Click **Install**, select the CoreS3 serial port, and confirm flashing.
5. After flashing completes, briefly press **RESET** if the screen stays black.

#### Step 2 — First Wireless OTA Update (`v0.1.1 OTA`)

1. **Wi-Fi setup:** connect your computer to the **`CoreS3-Setup`** Wi-Fi network using the 8-character password displayed on the CoreS3 screen, open `http://192.168.4.1`, configure your home Wi-Fi, and reconnect your computer to your home network.
2. **Local web server:** open the local IP address displayed on the CoreS3 screen (`http://<IP>`) and verify version **`0.1.0`**. You may now unplug the USB cable from your computer (keep the CoreS3 on battery or a USB charger).
3. Download **`CoreS3-WebUpdate-0.1.1-OTA.bin`** from the installer page.
4. **120-second touch authorization:** tap the CoreS3 screen, refresh the local web page, select `CoreS3-WebUpdate-0.1.1-OTA.bin`, and click **Installer la mise à jour**.
5. After automatic reboot, verify version **`0.1.1`** and automatic Wi-Fi reconnection.

#### Step 3 — Install `CoreS3-AnimatedDisplay` (`v0.2.0 OTA`)

1. Download **`CoreS3-AnimatedDisplay-0.2.0-OTA.bin`** from the installer page.
2. Tap the CoreS3 screen (**120 s** authorization window), refresh `http://<IP>/`, select `CoreS3-AnimatedDisplay-0.2.0-OTA.bin`, and click **Installer la mise à jour**.
3. After reboot, `SPLASH` plays and the CoreS3 rejoins the same Wi-Fi network automatically.
4. **Features & System Panel:**
   - LVGL 9 animations (`SPLASH`, `IDLE`, `LISTENING`, `THINKING`, `SPEAKING`): short tap switches modes, long press replays `SPLASH`.
   - **System Panel:** tap the small Wi-Fi icon in the top-right corner to view version (`0.2.0`), Wi-Fi status, local IP address, **Autoriser OTA** (`120 s` countdown), and **Fermer** (full touch isolation).

### FULL vs. OTA Firmware

- **FULL (`*-FULL-flash-at-0x0.bin`):** bootloader (`0x0`) + partition table (`0x8000`) + app (`0x10000`). Flashed over USB at `0x0` for initial setup or recovery; replaces the partition table.
- **OTA (`*-OTA.bin`):** application only (`0xE9` ESP32 header, max 3 MiB). Uploaded via browser into the inactive partition (`ota_0` or `ota_1`); preserves bootloader, partition table, and NVS Wi-Fi credentials.

### USB Recovery, Compatibility & Security

- **USB recovery:** hold **RESET** (~3 s) until the internal **green LED** turns on, then repeat Step 1 on the web installer (or run `python -m esptool --chip esp32s3 --port COMx write_flash 0x0 CoreS3-WebUpdate-0.1.0-FULL-flash-at-0x0.bin`).
- **Browser compatibility:** Desktop Chrome or Edge (Web Serial + HTTPS) for Step 1; any modern browser on the local network for Steps 2 and 3.
- **Precautions:** use a USB-C data cable and never interrupt power during USB flashing or OTA transfer. Automatic boot rollback is not configured in these firmwares.
- **Security limits:** local HTTP server (no TLS) intended strictly for a trusted local network, protected by physical touch authorization (120 s) and a single-use 128-bit token. No cloud services or automatic updates.

### Publishing on GitHub Pages

1. In your GitHub repository, open **Settings → Pages**.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Choose branch **`main`** and folder **`/ (root)`**, then save.
4. GitHub serves the installer over HTTPS at `https://calmtechnology-ch.github.io/CoreS3-WebUpdate-Installateur/`.

*(Optional local testing without GitHub Pages: `python -m http.server 8000 --bind 127.0.0.1` and open `http://localhost:8000`.)*

### Licenses

This web installer is released under the **MIT License** ([LICENSE](LICENSE)). Embedded open-source component licenses and procedural graphical asset provenance are documented in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
