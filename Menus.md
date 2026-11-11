# Menus : accueil, pause, paramètres

Les trois menus partagent le même style (panneau ambre « BUNKER-OS », gros boutons, curseurs) : base commune `AmberMenu`.

> État : testé dans l'éditeur Unity (navigation, curseurs, pause du temps et du son, retour au menu). **Pas encore testé au casque** pour la lisibilité.

## Menu d'accueil (scène `MenuScene`)

- Boutons : **SOLO** (lance la partie), **MULTIJOUEUR** (grisé, « BIENTÔT »), **PARAMÈTRES**, **COMMANDES** (voir [Commandes](Commandes)), **QUITTER**.
- Décor : nuit, pluie et brouillard légers (brouillard 0,006), **musique d'accueil** `Musique_Menu.mp3` **en boucle** tant que la scène est active.
- Le joueur se tient sur une **plateforme invisible** (son collider reste, on ne tombe pas dans le vide).
- Panneau élargi (1,52 m) pour lire et sélectionner les paramètres confortablement.
- Construit par **SAE501 → Build Menu Scene** (`MenuBuilder.cs`).

## Menu pause (en jeu)

- Ouvert / fermé par le **bouton menu ☰ de la manette gauche** (éditeur : Échap).
- Boutons : **REPRENDRE**, **PARAMÈTRES**, **COMMANDES** (schéma des manettes, voir [Commandes](Commandes)), **MENU** (retour au menu d'accueil).
- Pendant la pause : le temps est arrêté (`Time.timeScale = 0`), tous les sons sont en pause (la musique attend), le pistolet, les armes de mêlée et le marteau ne réagissent plus. Le panneau s'affiche **par-dessus le décor** (fond opaque, rien ne passe à travers).

## Paramètres (accueil et pause)

| Section | Réglage | Valeurs | Défaut |
|---|---|---|---|
| SON | **Musique** | curseur | 6/10 (volume 0,96) |
| | **Effets** | curseur (volume général des sons) | 8/10 |
| | **Zombies** | curseur : volume et portée des cris (1 à 6 m de pleine voix) | 6/10 |
| CONFORT VR | **Déplacement** | CONTINU / TÉLÉPORTATION (voir [Déplacement](Deplacement)) | continu |
| | **Prise (grip)** | UN CLIC / MAINTENIR (voir [Mains et prise des objets](Mains-et-prise-des-objets)) | un clic |
| | **Rotation** | PAR À-COUPS / FLUIDE | fluide |
| | **Bords sombres** (vignette de confort) | OUI / NON | oui |
| | **RECENTRER** (bouton en bas à droite, à côté de RETOUR) | — | — |
| JEU | **Difficulté** | FACILE / NORMAL / DIFFICILE | normal |

En [Version PC](Version-PC), la section CONFORT VR est remplacée par **SOURIS ET AFFICHAGE** : **Sensibilité** (×0,5 à ×2, défaut ×1), **Souris inversée** (NON / OUI), **Champ de vision** (60° à 90°, défaut 70°), **VSync** (NON / OUI, défaut oui) et **Limite FPS** (SANS / 60 / 72 / 90 / 144 / 240, défaut sans ; grisée quand le VSync est actif, voir [Version PC](Version-PC#images-par-seconde-vsync-et-limite-fps)). Les lignes de la page sont un peu resserrées en version PC pour garder RETOUR en bas. Les menus se pilotent à la souris (bouton sous le curseur, clic gauche) et la page COMMANDES s'ouvre sur l'onglet CLAVIER + SOURIS.

Difficulté : Facile = ×0,75 zombies, intervalles ×1,25, vitesse ×0,85 ; Difficile = ×1,3 zombies, intervalles ×0,8, vitesse ×1,15. Tous les réglages sont **enregistrés** (`PlayerPrefs`, `GameSettings.cs`).

## Fichiers

| Fichier | Rôle |
|---|---|
| `Assets/Scripts/AmberMenu.cs` | Base commune : panneau, boutons, curseurs, choix, page Paramètres |
| `Assets/Scripts/AmberMenuControls.cs` | Page COMMANDES (voir [Commandes](Commandes)) |
| `Assets/Scripts/MainMenu.cs` / `PauseMenu.cs` | Menu d'accueil / menu pause |
| `Assets/Scripts/GameSettings.cs` | Réglages enregistrés et appliqués |
| `Assets/Editor/MenuBuilder.cs` | Construit la scène du menu |

Début de partie : l'image arrive par un fondu depuis le noir, voir [Fondu de début](Fondu-de-debut).
