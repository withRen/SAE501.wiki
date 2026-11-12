# Historique des versions

Cette page explique ce que contient la branche `main` du dépôt, et quand tout le travail y a été rassemblé.

## 12 novembre 2026 (nuit) — release v1.0.1 : ajustements de la map

[Release v1.0.1](https://github.com/withRen/SAE501/releases/tag/v1.0.1), construite depuis `main` (`3946bfe`, fusion de la branche `fix/map-collisions`). **Uniquement des ajustements de la carte**, aucune nouvelle mécanique.

- Placements et collisions retouchés à la main par Rahim dans `MainScene`, NavMesh recuit.
- [Raccords du jardin](Raccords-du-jardin) : écorce des arbres, haie du portail et de la cabane, étagère, tonneaux, fenêtre et porte de la cabane, façade de la cuisine, évier.
- [Vieux PC](Vieux-PC) de décor sur le bureau du poste de surveillance.
- Version 1.0.1 (code 4). Fichiers : `TheLastEscapor-v1.0.1.apk` et `TheLastEscapor-v1.0.1-Windows.zip`.
- **Non testé** : l'APK au casque et le `.exe` sur Windows.

## 12 novembre 2026 (soir) — release v1.0.0

Version finale pour le rendu : [release v1.0.0](https://github.com/withRen/SAE501/releases/tag/v1.0.0), construite depuis `main` (`ba5b1fe`).

- Fusionnés dans `main` : souffle des [armes de mêlée](Armes-de-melee) seulement à l'attaque (#169), retouches de la carte faites à la main par Rahim (caisse et carton du couloir retirés, objets déplacés), version 1.0.0 (code 3).
- Fichiers de la release : `TheLastEscapor-v1.0.0.apk` (Quest 3) et `TheLastEscapor-v1.0.0-Windows.zip` (version PC), tous deux avec l'icône du jeu (`Assets/Branding`).
- Rendu Vulkan seul sur Android : voir [Optimisations](Optimisations).
- `project.yaml` et `AGENTS.md` ne sont plus suivis (fichiers locaux des assistants).
- Branches poussées sans être fusionnées : `feature/cinematiques`, `feature/musiques-playlist` (anciennes branches restées en local).
- **Non testé** : l'APK au casque et le `.exe` sur Windows.

## 12 novembre 2026 — fusion de tout le travail dans `main`

Jusqu'ici, `main` était restée à la version du **22 octobre 2026** (journal 131). Le travail suivant avançait sur deux branches :

- `develop` : le portage PC et les correctifs de la carte, poussée sur GitHub mais jamais fusionnée ;
- `feature/147-multijoueur` (avant : `feature/multijoueur`, renommée selon la convention `feature/<id>-nom`) : partie de `develop`, avec le multijoueur, le duel 1v1, l'évasion par le portail et beaucoup de travail resté seulement sur le Mac de Rahim.

Le 12 novembre, tout a été **rangé en commits puis fusionné dans `main`** en un seul commit de fusion (`--no-ff`), dont le message liste tout ce qui entre. `main` est maintenant la version complète du projet pour le rendu du 13 novembre.

| Sujet | Pages du wiki | Journal des prompts |
|---|---|---|
| Version PC (clavier + souris), VSync et limite d'images | [Version PC](Version-PC), [Menus](Menus), [Commandes](Commandes) | 133, 185 |
| Escalade des fenêtres (vraies animations, PR #146) | [Zombies](Zombies) | 134, 135 |
| Carte : textures d'usure, poste de surveillance, murs superposés, trous du toit, portail en fer forgé, arbres et sols du jardin | [Carte](Carte), [Textures et modèles](Textures-et-modeles), [Optimisations](Optimisations) | 136, 137, 145, 147, 148, 150 à 152, 172 à 175, 189 |
| Audio de combat, vignette, musique de brèche, menu de fin, sons de la PR #151, sons des zombies | [Retours de jeu](Retours-de-jeu), [Vignettage de dégâts](Vignettage-de-degats), [Musique](Musique), [Fin de partie](Fin-de-partie), [Crédits des sons](Credits-des-sons) | 138 à 146, 149, 153, 161, 188 |
| Multijoueur en réseau local, personnages | [Multijoueur](Multijoueur), [Personnages](Personnages) | 155, 168, 169 |
| Duel 1v1 : arènes Alvéole 17 et Quai 9, armes du duel | [Arènes du duel](Arenes-du-duel), [Personnages](Personnages) | 154 à 171, 181 à 187 |
| Évasion par le portail du jardin, cinématique de fin | [Niveaux et vagues](Niveaux-et-vagues), [Cinématiques](Cinematiques) | 176 à 178 |

### Ce qui n'est pas dans le dépôt

Des fichiers propres à la machine de Rahim restent en local : réglages URP et profil de build (identifiant du casque branché), adresse IP du débogueur Meta, raccourcis clavier enregistrés, pack `Protection_suite` (non utilisé), scripts Python d'essai, réglages de Multiplayer Play Mode. Le détail est dans le journal 190.

### Ce qui est vérifié

- Le projet compile dans l'éditeur (aucune erreur) au moment de la fusion.
- `MainScene` est enregistrée avec son éclairage recuit.
- **Non vérifié** : un build complet depuis `main`, ni au casque.

## 22 octobre 2026 — APK 0.9.0

Dernière version de `main` avant la fusion : voir [Build et installation](Build-et-installation).
