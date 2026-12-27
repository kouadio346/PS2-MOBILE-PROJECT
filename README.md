# PS2 MOBILE Ultimate

Projet Android en cours, fondé sur le moteur open source **ARMSX2**, lui-même dérivé de
[PCSX2](https://github.com/PCSX2/pcsx2). Le dépôt conserve l’application Android existante
et son cœur natif au lieu de remplacer l’émulation par une maquette.

## État

| Domaine | Statut | Détail |
| --- | --- | --- |
| Phase 1 — fondations | EN COURS | Base ARMSX2 intégrée; identifiant d’application configuré. APK non compilé ici. |
| Émulation PS2 | EN COURS | Cœur ARM64 C++ existant; aucun test sur Galaxy A05 dans cet environnement. |
| Contrôles | EN COURS | Contrôles tactiles, mappages, skins et entrées de manettes présents dans la base. |
| Switch TV / multijoueur demandé | NON COMMENCÉ | Le remote play existant doit être audité avant d’être considéré équivalent. |

Le dépôt source examiné est [ARMSX2/ARMSX2](https://github.com/ARMSX2/ARMSX2), branche `master`,
commit `6812270467`. Son code principal est sous GPL-3.0 (`COPYING.GPLv3`); les licences des
dépendances et ressources tierces restent incluses dans leurs répertoires respectifs.

## Architecture réutilisée

- Application Android Kotlin avec Jetpack Compose dans `platforms/android/app`.
- Cœur PS2 C++ et pont JNI dans `platforms/android/app/src/main/cpp`, liés aux sources PCSX2.
- Bibliothèque de jeux, import de fichiers, configuration BIOS utilisateur, cartes mémoire et
  fonctions de sauvegarde déjà présentes dans la base amont.
- Contrôles tactiles et gestion des entrées Android déjà implémentés (`ui/touch`, `input`); aucune
  bibliothèque externe de manette n’est ajoutée pour l’instant.
- Le remote play amont est une session à deux appareils : l’hôte émule et diffuse vidéo/audio,
  le client reçoit le flux et joue en P2 via WebRTC. La connexion utilise la découverte réseau
  local ou un code échangé manuellement; le débit local est fixe, le débit en ligne s’adapte.
- Ce n’est pas encore le mode demandé : récepteur TV sans rôle de manette, hôte affichant P1, ni
  sessions avec trois téléphones supplémentaires ne sont établis par cette fonction. La
  dépendance WebRTC 1.3.10 est déjà dans le catalogue Gradle; aucune dépendance n’a été ajoutée.

## Construire l’application Android

Installer un JDK, Android SDK/NDK et CMake compatibles avec les versions épinglées dans
`platforms/android/app/build.gradle.kts` et `platforms/android/gradle/libs.versions.toml`, puis :

```sh
cd platforms/android
./gradlew :app:assembleGithubDebug
```

L’identifiant par défaut est `com.ps2mobile.app` et le nom affiché est « PS2 MOBILE Ultimate ».
L’application exige le BIOS extrait par l’utilisateur de sa propre console; aucun BIOS ni jeu
commercial n’est fourni.

Le Galaxy A05 (Helio G85 / Mali-G52 MC2) est l’appareil de référence, pas une garantie de fluidité :
les performances et la compatibilité doivent être mesurées jeu par jeu. Aucune compilation APK ni
validation sur appareil n’a été réalisée dans cette session.
