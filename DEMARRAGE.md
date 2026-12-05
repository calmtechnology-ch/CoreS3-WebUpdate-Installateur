# Installer CoreS3 WebUpdate

1. Décompresse l’archive. Ouvre PowerShell dans le dossier contenant `index.html`.
2. Lance `python -m http.server 8000 --bind 127.0.0.1` et ouvre `http://localhost:8000` dans Chrome ou Edge. Garde PowerShell ouvert. La page utilise ESP Web Tools, chargé depuis Internet.
3. Branche un M5Stack CoreS3 avec un câble USB-C de données. Maintiens le bouton RESET inférieur jusqu’à l’allumage de la LED interne verte, puis relâche.
4. Clique sur **Installer**, choisis le port, puis confirme le flash. Cette installation remplace le firmware existant. Si nécessaire, appuie brièvement sur RESET pour démarrer.
5. Connecte ton ordinateur au Wi-Fi **CoreS3-Setup** avec le code affiché sur le CoreS3. Dans le navigateur, ouvre `http://192.168.4.1` et configure le Wi-Fi domestique. Reconnecte l’ordinateur à ce réseau.

# Tester la mise à jour sans câble USB

1. Ouvre l’adresse affichée sur l’écran du CoreS3. La version doit être **0.1.0**.
2. Débranche le câble de l’ordinateur et garde le CoreS3 alimenté par batterie ou via un chargeur.
3. Touche l’écran du CoreS3, actualise la page locale et choisis **CoreS3-WebUpdate-0.1.1-OTA.bin** dans le dossier décompressé.
4. Clique sur **Installer la mise à jour**. Après le redémarrage, vérifie **0.1.1** et la reconnexion Wi-Fi sans ressaisir de mot de passe.
