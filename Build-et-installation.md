# Build Quest et installation

Ce que voit le joueur : une appli **The Last Escapor** avec l'icône du jeu (fenêtre barricadée, deux yeux rouges), installée sur le Quest 3 à partir de l'APK publié dans les [Releases GitHub](https://github.com/withRen/SAE501/releases).

![Icône adaptative Android (masque rond)](images/icone_adaptative.png)

## Installer l'APK sur le Quest 3

1. Activer le **mode développeur** du casque (appli Meta Horizon sur le téléphone : Casque → Paramètres → Mode développeur).
2. Brancher le casque en USB-C et accepter le débogage USB dans le casque.
3. Installer : `adb install -r TheLastEscapor-v0.9.0.apk` (ou glisser l'APK dans SideQuest / Meta Quest Developer Hub).
4. Dans le casque : Bibliothèque → filtre **Sources inconnues** → The Last Escapor.

`-r` remplace une version déjà installée en gardant les sauvegardes (record du mode survie, paramètres). L'identifiant reste `com.sae501.vr`.

## Comment le build est fait

Menu **SAE501 → Build → Quest Release (APK seulement)** (`QuestBuild.ReleaseApk`), ou en ligne de commande :

```
Unity -batchmode -nographics -projectPath <projet> -buildTarget Android -executeMethod QuestBuild.ReleaseApk -logFile build.log
```

1. `ApplyIdentity` règle le nom, la version et les icônes (aussi seul : **SAE501 → Build → Appliquer nom, version et icônes**). Le profil de build actif **Meta Quest** (`Assets/Settings/Build Profiles/Meta Quest.asset`) a ses propres Player Settings, qui remplacent ceux du projet : c'est ce profil qui est modifié et enregistré (les Player Settings globaux restent à 0.1.0, sans icône).
2. Toutes les scènes cochées des Build Settings sont incluses : `Menu` puis `MainScene` (l'ancien build release ne prenait que MainScene, sans le menu d'accueil).
3. L'APK sort dans `Builds/TheLastEscapor-v<version>.apk` (dossier ignoré par git). En batchmode, Unity quitte avec le code 1 si le build échoue.

La scène n'est **pas** reconstruite par ce menu : l'éclairage précalculé reste celui de la scène commitée.

| Réglage | Valeur | Où |
|---|---|---|
| Nom de l'appli | The Last Escapor | `PlayerSettings.productName` (libellé Android `@string/app_name`) |
| Identifiant | `com.sae501.vr` | inchangé |
| Version | 0.9.0 | `QuestBuild.Version` |
| Code de version Android | 2 | `QuestBuild.VersionCode` (doit augmenter à chaque release) |
| Icône par défaut et icônes Android classique / ronde | `Assets/Branding/AppIcon_1024.png` | copie de `docs/images/branding/icon_1024_carre.png` |
| Icône adaptative Android | fond `AppIcon_Adaptive_Fond.png` (nuit `#06090F`), avant-plan `AppIcon_Adaptive_Avant.png` (icône réduite à 66 % pour rester dans la zone visible du masque rond) | `Assets/Branding/` |
| Architecture, SDK | ARM64, SDK min 32, cible 34 | Player Settings (inchangés) |

Pour une nouvelle release : augmenter `Version` et `VersionCode` dans `Assets/Editor/QuestBuild.cs`, relancer le build, publier l'APK dans une nouvelle release.

## Fichiers

| Fichier | Rôle |
|---|---|
| `Assets/Editor/QuestBuild.cs` | Builds Quest (développement et release), nom, version, icônes |
| `Assets/Branding/` | Icônes de l'appli |
| `docs/images/branding/` | Identité visuelle source (logo, icônes, cover) |

## Testé / pas testé

- Testé : build release Android réussi en batchmode depuis `main`, nom, version et icônes lus dans l'APK (`aapt`). Publié : [release v0.9.0](https://github.com/withRen/SAE501/releases/tag/v0.9.0).
- **Pas testé au casque** : installation et lancement sur le Quest 3, affichage de l'icône dans la bibliothèque. Sur Quest, les applis installées hors Store sont rangées dans « Sources inconnues » et le casque n'y affiche pas toujours l'icône Android.
- APK signé avec la clé de debug Unity (pas de keystore dans le projet) : suffisant pour l'installation par adb, pas pour le Meta Store.
