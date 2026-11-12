# Déplacement : marche, téléportation, saut

> État : testé dans l'éditeur Unity en mode Play (simulation, sans casque ni manettes). **Pas testé au casque** : le rayon de téléportation et le bouton A n'ont pas été essayés avec de vraies manettes.

## Ce que fait le joueur

| Action | Au casque |
|---|---|
| Marcher | joystick gauche (déplacement continu, par défaut) |
| Se téléporter | option **Déplacement : TÉLÉPORTATION** dans les [paramètres](Menus) : joystick vers l'avant = viser le sol (arc), relâcher = s'y rendre |
| Tourner | joystick droit (fluide ou par à-coups) : **il ne sert qu'à ça** (plus de téléportation à droite depuis le hotfix #155) |
| Sauter | bouton **A** (manette droite) |
| S'accroupir | joystick gauche enfoncé |

## Téléportation

- **Option** des paramètres (accueil et pause), section CONFORT VR, ligne **Déplacement : CONTINU / TÉLÉPORTATION**. Désactivée par défaut, gardée d'une partie à l'autre (`GameSettings.Teleport`).
- Avec l'option : le joystick gauche vise la téléportation (`ControllerInputActionManager.smoothMotionEnabled` à faux) et le fournisseur de téléportation XRI du rig est allumé. Depuis le hotfix #155 (`GameSettings.StickRoles`), le joystick gauche ne tourne plus et le droit ne téléporte plus : gauche = se déplacer, droit = tourner.
- **Saut** (`JumpGuard`, hotfix #156) : au casque comme sur PC, un seul saut ; le suivant n'est possible qu'après 0,15 s au sol sans interruption. Avant, au casque, A en rafale enchaînait les sauts en l'air (la détection du sol clignote contre un mur ou une caisse). Testé dans l'éditeur (PC), pas au casque.
- **Saut infini en visant** (hotfix #156, suite) : la détection du sol de XRI lance une sphère depuis la tête ; une arme épaulée sous le visage était prise pour le sol. Les objets tenus passent sur le calque 29, ignoré par cette détection, et ne touchent plus la capsule du joueur (`HeldItemLayer`). `JumpGuard` impose aussi 0,9 s entre deux sauts et la redescente avant de ressauter. Vérifié dans l'éditeur, pas au casque.
- **La tête ne traverse plus les murs** (hotfix #162, `HeadWallGuard`, au casque seulement) : si la tête, en avançant dans la pièce réelle, traverse un mur ou une porte fermée, le joueur est ramené à la dernière position valide (fondu noir de 0,2 s) ; il est retenu tant qu'il pousse. Se pencher, une porte ouverte, la téléportation et les objets tenus ne déclenchent rien. Testé dans l'éditeur, pas au casque.
- Arènes du duel : NavMesh cuit par `Editor/ArenaNavMesh.cs` (menu SAE501 → Arènes 1v1 → NavMesh de téléportation). Tout le sol est joignable ; les passerelles d'Alvéole 17 ne le sont pas (escaliers trop raides pour l'agent du NavMesh).
- **Où on peut arriver** (`NavTeleportArea`) : une seule zone de téléportation couvre le sol de la carte. Le point visé est accepté seulement si :
  1. il est sur le NavMesh (sol plat ; pas sur une table, un établi, une caisse) ;
  2. on pourrait y aller à pied par un chemin court : au plus **1,5 fois la distance + 1 m**.
- Donc pas de téléportation à travers un mur, par une fenêtre vers dehors, ni derrière une porte de zone encore fermée (pas de chemin), ni dans la pièce voisine par un long détour. Le rayon s'affiche alors bloqué et rien ne se passe. Pendant la pause, la téléportation est coupée.
- Les zombies, les objets qu'on prend et le rig ne font pas partie de la zone.

Testé en mode Play (depuis le bunker, point de départ) :

| Point visé | Résultat |
|---|---|
| même pièce, 2 m | accepté |
| même pièce, autour des meubles (3,7 m) | accepté |
| coin sud-est du bunker | accepté |
| dehors, derrière les fenêtres ouest et est | refusé |
| jardin | refusé |
| dessus de l'établi | refusé |
| couloirs (zones encore fermées) | refusé |
| demande de téléportation envoyée au fournisseur | le joueur est déplacé |

## Saut

- Remis le 20 octobre. Il avait été coupé le 7 octobre parce que le saut des Starter Assets (1,25 m) faisait passer par-dessus les obstacles.
- Saut petit : réglage XRI `jumpHeight` 0,45, ce qui donne **≈ 0,33 m** de montée mesurée ; un seul saut à la fois (pas de double saut), hauteur fixe (`SetupVRScene.JumpHeight`, `JumpProvider`).
- Testé en mode Play, en avançant contre l'obstacle et en sautant sans arrêt pendant 3 s :

| Obstacle | Résultat |
|---|---|
| fenêtres ouest, est, sud-ouest du bunker | bloqué (on ne sort pas) |
| caisse militaire du couloir (0,46 m) | on ne monte pas dessus |
| caisse en bois 0,35 m | on monte dessus (comme un pas un peu haut) |
| saut sur place (A ; Espace dans l'éditeur) | 0,33 m |

## Réglages

| Réglage | Fichier | Valeur |
|---|---|---|
| Hauteur de saut (XRI) | `Assets/Editor/SetupVRScene.cs` (`JumpHeight`) | 0,45 (≈ 0,33 m réels) |
| Détour maximal pour la téléportation | `Assets/Scripts/NavTeleportArea.cs` (`MaxDetour`) | 1,5 × distance + 1 m |
| Écart toléré avec le NavMesh | `NavTeleportArea.MaxSnap` | 0,35 m |
| Option par défaut | `GameSettings.Teleport` | désactivée |

## Fichiers

| Fichier | Rôle |
|---|---|
| `Assets/Scripts/NavTeleportArea.cs` | Zone de téléportation sur le sol, contrôle du point d'arrivée |
| `Assets/Scripts/GameSettings.cs` | Option Téléportation, réglage des manettes, allumage du fournisseur |
| `Assets/Scripts/AmberMenu.cs` | Ligne « Déplacement » ; RECENTRER descendu à côté de RETOUR |
| `Assets/Editor/SetupVRScene.cs` | Saut gardé et réglé à la construction de la scène |

## Limites connues

- Pas essayé avec de vraies manettes : arc, réticule, confort.
- Avec la téléportation, le joystick gauche tourne aussi sur les côtés (comme le droit), réglage d'origine des Starter Assets.
- Pendant le tutoriel, A + X maintenus pour passer le tutoriel fait aussi sauter.
- Le chemin à pied est calculé pour un zombie (rayon 0,2 m) : presque le même que le joueur (rayon 0,2 m).

Voir aussi : [Commandes](Commandes), [Menus](Menus).
