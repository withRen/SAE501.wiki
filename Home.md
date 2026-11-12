# The Last Escapor — Wiki

Jeu VR (Meta Quest 3, Unity 6) de la SAÉ 5.D.01. Ce wiki **explique comment chaque fonctionnalité du jeu marche** : règles, scripts, réglages, ce qui est testé et ce qui ne l'est pas.

Les documents de planning, la carte et la liste des assets sont dans le dépôt : [`docs/`](https://github.com/withRen/SAE501/tree/main/docs). Le journal des demandes faites à l'IA : [`docs/PROMPTS.md`](https://github.com/withRen/SAE501/blob/main/docs/PROMPTS.md).

## Prise en main

| Page | Contenu |
|---|---|
| [Commandes](Commandes) | Schéma des manettes Quest 3, rôle de chaque bouton, page COMMANDES des menus |
| [Fondu de début](Fondu-de-debut) | Fondu depuis le noir au lancement de la partie |
| [Déplacement](Deplacement) | Marche, téléportation (option), saut |
| [Tutoriel](Tutoriel) | Les 10 étapes d'apprentissage au début de la première partie |
| [Menus](Menus) | Menu d'accueil, menu pause, paramètres (son, déplacement, prise, confort, difficulté) |
| [Version PC](Version-PC) | Jouer sans casque : ZQSD, souris, réticule, E pour interagir, mains et armes en vue FPS |

## Le jeu

| Page | Contenu |
|---|---|
| [Carte](Carte) | Carte `Finalefinale` (jardin PolyHaven), plans (dessus, 3/4), zones, ouvertures, NavMesh, mise à jour |
| [Raccords du jardin](Raccords-du-jardin) | Écorce des arbres (matériaux inversés), haie hors des piliers du portail, étagère de la cabane hors du mur (#170) |
| [Vieux PC](Vieux-PC) | Vieux PC de décor sur le bureau du poste de surveillance, écran qui éclaire en vert ; recuire le NavMesh sans reconstruire (#171) |
| [Mode survie](Mode-survie) | Vagues infinies : choix dans le menu SOLO, courbe de difficulté, record |
| [Multijoueur](Multijoueur) | Coop en réseau local (branche `feature/multijoueur`) : héberger, rejoindre, lobby PRÊT, scores d'équipe et par joueur |
| [Kills, mort et spectateur](Kills-mort-et-spectateur) | Retour de kill, écran de mort, chute du personnage, spectateur en coop, nom du joueur (hotfix #155) |
| [Arènes du duel](Arenes-du-duel) | 3 cartes 1v1 au choix de l'hôte, règles de level design, corrections d'Alvéole 17 |
| [Lunette du sniper](Lunette-du-sniper) | Lunette grossissante de l'AWM du duel : image × 5 dans la lentille au casque quand l'œil est près de l'oculaire, zoom plein écran au clic droit au PC |
| [Personnages](Personnages) | Corps des joueurs en multijoueur : 4 tenues, bras et mains qui suivent le joueur, objet tenu, choix dans le lobby |
| [Niveaux et vagues](Niveaux-et-vagues) | 4 niveaux, zones débloquées, courbe de difficulté, générateur (objectif) |
| [Zombies](Zombies) | Comportement, **types (Cogneur, Coureur)**, hitbox, niveaux, voix, points de départ |
| [Portes](Portes) | Portes sur charnière : tirer pour ouvrir, verrous, barricade, porte forcée |
| [Clé du générateur](Cle-du-generateur) | Porte de la salle du générateur verrouillée sans la clé de la cabane, message, coop |
| [Planches et clous](Planches-et-clous) | Placement des planches, coups de marteau, clous |
| [Radio de ravitaillement](Radio-de-ravitaillement) | Bouton rouge au mur : 1 chargeur par vague, livré par le toit |
| [Inspection des objets](Inspection-des-objets) | Balles et charge de la lampe affichées en tournant l'objet de côté (canon vers la gauche) près du visage |
| [Ceinture](Ceinture) | Pistolet, lampe et 1 chargeur à la hanche, rayons de rangement ; marteau sur l'établi |
| [Pistolet](Pistolet) | Tir, sons, rechargement sans perte, chargeurs à ramasser, économie de munitions, suicide |
| [Armes de mêlée](Armes-de-melee) | Pied-de-biche et hache |
| [Caméras et disjoncteur](Cameras-et-disjoncteur) | **Retirés le 12 novembre 2026** ; ce qu'il en reste et l'historique |
| [Mains et prise des objets](Mains-et-prise-des-objets) | Prise à portée de main, prise par clic, règles de prise |
| [Contour des objets](Contour-des-objets) | Liseré des objets interactifs |
| [Éclairage](Eclairage) | Éclairage précalculé, calage sur les rendus Blender |
| [Brouillard](Brouillard) | Brume bleu nuit et horizon du ciel : cache la limite d'affichage |
| [Musique](Musique) | Musique d'accueil et musiques de partie |
| [Vignettage de dégâts](Vignettage-de-degats) | Effet rouge, son, vibrations et direction du coup quand le joueur est touché |
| [Retours de jeu](Retours-de-jeu) | Vibrations, sons et particules (marteau, planches, impacts, coups reçus) |
| [Fin de partie](Fin-de-partie) | Bilan (éliminations, % tête, planches, niveau, temps), victoire, rejouer, reprise au niveau atteint |
| [Cinématiques](Cinematiques) | Mort du joueur (chute, voile rouge, tunnel) et vidéo de fin d'évasion rendue dans Blender (fuite, zombies contre la grille) |

## Technique

| Page | Contenu |
|---|---|
| [Crédits des sons et polices](Credits-des-sons) | Sources et licences des sons (chuchotement de début de vague) et polices (Nosifer) |
| [Textures et modèles](Textures-et-modeles) | Sources, auteurs et licences des modèles et textures (clé en fer, lampe torche, bouteilles, piles, Poly Haven) |
| [Historique des versions](Historique-des-versions) | Ce que contient `main` : fusion de tout le travail le 12 novembre 2026 (portage PC, multijoueur, duel, évasion) |
| [Build et installation](Build-et-installation) | Build Quest de release (nom, version, icônes), installation de l'APK des Releases sur le casque |
| [Optimisations](Optimisations) | Rendu au casque (single pass, fovéal, pipeline Quest), lumière précalculée, LOD, textures et mipmaps, culling |

*La première version PC (clavier et souris) a été retirée le 22 octobre 2026 (branche `archive/version-pc`) ; elle est remplacée par un portage complet le 9 novembre 2026 : voir [Version PC](Version-PC). Le casque reste le mode par défaut.*

*Une page est ajoutée ou mise à jour à chaque nouvelle fonctionnalité (règle du projet). Dernière mise à jour : 10 novembre 2026 (page Carte : portail du jardin en fer forgé vieilli, trous du toit au bord cassé ; page Version PC : portage clavier + souris) ; avant : 22 octobre 2026 (page Build et installation, APK 0.9.0 ; page Textures et modèles, clé de la cabane ; page Optimisations, brouillard et horizon, téléportation et saut, prise par clic ou maintenue, radio de ravitaillement, passer l'attente avec B).*
