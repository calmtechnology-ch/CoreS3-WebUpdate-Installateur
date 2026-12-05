# CoreS3 WebUpdate — Installateur / Installer

[Français](#français) | [English](#english)

---

## Français

Installateur web basé sur [ESP Web Tools](https://esphome.github.io/esp-web-tools/) permettant de flasher **CoreS3 WebUpdate v0.1.0** sur un **M5Stack CoreS3 (ESP32-S3)** directement depuis le navigateur, puis de tester la mise à jour sans fil (OTA) vers la **v0.1.1**.

### Contenu du dépôt

| Fichier | Description |
| --- | --- |
| `index.html` | Page web d'installation utilisant ESP Web Tools (`10.1.1`). |
| `manifest.json` | Manifeste de flash ESP32-S3 pointant vers l'image complète à l'offset `0x0`. |
| `CoreS3-WebUpdate-0.1.0-FULL-flash-at-0x0.bin` | Image complète (bootloader, partitions, firmware v0.1.0) flashée à `0x0`. |
| `CoreS3-WebUpdate-0.1.1-OTA.bin` | Binaire de mise à jour OTA (v0.1.1) pour tester la mise à jour sans câble USB. |
| `DEMARRAGE.md` | Guide rapide en français. |

### Prérequis

- Un **M5Stack CoreS3** (ESP32-S3) et un **câble USB-C de données**.
- **Google Chrome** ou **Microsoft Edge** sur ordinateur (Web Serial requis).
- **Python 3** (pour lancer un serveur HTTP local).
- Une connexion Internet (pour charger le composant ESP Web Tools).

### 1. Installer CoreS3 WebUpdate (v0.1.0) par USB

> **Attention :** Cette installation remplace le firmware actuellement présent sur le CoreS3.

1. Clonez ce dépôt ou téléchargez et décompressez l'archive, puis ouvrez un terminal (PowerShell / Terminal) dans le dossier contenant `index.html`.
2. Démarrez un serveur HTTP local :
   ```bash
   python -m http.server 8000 --bind 127.0.0.1
   ```
   Gardez le terminal ouvert, puis ouvrez `http://localhost:8000` dans Chrome ou Edge.
3. Branchez le **M5Stack CoreS3** avec un câble USB-C de données.
4. Maintenez le bouton **RESET** sous le boîtier jusqu'à l'allumage de la **LED interne verte**, puis relâchez (mode bootloader).
5. Cliquez sur **Installer**, sélectionnez le port série du CoreS3 et confirmez le flash.
6. Après le flash, appuyez brièvement sur **RESET** si l'écran reste noir.
7. Connectez votre ordinateur au réseau Wi-Fi **`CoreS3-Setup`** à l'aide du code affiché sur l'écran du CoreS3.
8. Ouvrez `http://192.168.4.1` dans votre navigateur pour configurer votre Wi-Fi domestique, puis reconnectez votre ordinateur à ce réseau.

### 2. Tester la mise à jour OTA (v0.1.0 → v0.1.1) sans câble USB

1. Ouvrez l'adresse IP locale affichée sur l'écran du CoreS3 et vérifiez que la version indiquée est **`0.1.0`**.
2. Débranchez le câble USB de l'ordinateur (laissez le CoreS3 alimenté sur batterie ou sur un chargeur).
3. Touchez l'écran du CoreS3, actualisez la page web locale et sélectionnez le fichier **`CoreS3-WebUpdate-0.1.1-OTA.bin`**.
4. Cliquez sur **Installer la mise à jour**.
5. Après le redémarrage automatique, vérifiez que la version est passée à **`0.1.1`** et que le CoreS3 se reconnecte au Wi-Fi sans ressaisir le mot de passe.

---

## English

Web-based installer powered by [ESP Web Tools](https://esphome.github.io/esp-web-tools/) to flash **CoreS3 WebUpdate v0.1.0** onto an **M5Stack CoreS3 (ESP32-S3)** directly from your browser, and then test wireless Over-The-Air (OTA) updates to **v0.1.1**.

### Repository Contents

| File | Description |
| --- | --- |
| `index.html` | Web installer page using ESP Web Tools (`10.1.1`). |
| `manifest.json` | ESP32-S3 flash manifest pointing to the full image at offset `0x0`. |
| `CoreS3-WebUpdate-0.1.0-FULL-flash-at-0x0.bin` | Full flash image (bootloader, partition table, firmware v0.1.0) written at `0x0`. |
| `CoreS3-WebUpdate-0.1.1-OTA.bin` | OTA update binary (v0.1.1) to test cable-free updates. |
| `DEMARRAGE.md` | Quick-start guide in French. |

### Requirements

- An **M5Stack CoreS3** (ESP32-S3) and a **USB-C data cable**.
- **Google Chrome** or **Microsoft Edge** on desktop (Web Serial support required).
- **Python 3** (to run a local HTTP server).
- Internet access (to load ESP Web Tools from unpkg).

### 1. Install CoreS3 WebUpdate (v0.1.0) over USB

> **Warning:** Flashing replaces the existing firmware on your CoreS3.

1. Clone this repository or download and extract the archive, then open a terminal (PowerShell / Terminal) in the folder containing `index.html`.
2. Start a local HTTP server:
   ```bash
   python -m http.server 8000 --bind 127.0.0.1
   ```
   Keep the terminal open, then open `http://localhost:8000` in Chrome or Edge.
3. Connect your **M5Stack CoreS3** using a USB-C data cable.
4. Hold the **RESET** button on the bottom of the unit until the **internal green LED** lights up, then release (bootloader mode).
5. Click **Installer**, select the CoreS3 serial port, and confirm flashing.
6. After flashing completes, briefly press **RESET** if the screen remains black.
7. Connect your computer to the **`CoreS3-Setup`** Wi-Fi network using the password displayed on the CoreS3 screen.
8. Open `http://192.168.4.1` in your browser to configure your home Wi-Fi, then reconnect your computer to your home network.

### 2. Test Wireless OTA Update (v0.1.0 → v0.1.1)

1. Open the local IP address shown on the CoreS3 screen and verify the version is **`0.1.0`**.
2. Unplug the USB cable from your computer (keep the CoreS3 powered by battery or a USB charger).
3. Tap the CoreS3 screen, refresh the local web page, and choose **`CoreS3-WebUpdate-0.1.1-OTA.bin`**.
4. Click **Installer la mise à jour**.
5. After the device reboots, verify it now runs **`0.1.1`** and reconnects to Wi-Fi automatically without re-entering credentials.
