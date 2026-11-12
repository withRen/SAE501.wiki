# Lunette du sniper (duel 1v1)

Le sniper du duel (AWM) a une **vraie lunette grossissante** : au casque, quand le joueur amène la lunette contre son œil, il voit l'image grossie **dans la lentille**, avec un réticule ; au PC, le clic droit fait passer la lunette en plein écran.

> État : vérifié dans l'éditeur Unity (captures dans les deux arènes, test en mode Play en version PC et en version casque sans casque, tête placée par le test). **Pas encore vérifié au casque** : confort, lisibilité du réticule, 72 images/s sur Quest 3 avec la caméra de lunette, distance d'activation réglée « à l'œil ». Pas testé en partie réseau à deux joueurs.

![Au casque : l'œil contre la lunette, gros plan, œil décalé (ombre), lunette au repos (Alvéole 17)](images/lunette_casque_alveole17.jpg)

![Au casque, Quai 9](images/lunette_casque_quai9.jpg)

![Version PC : vue normale, puis clic droit (Quai 9)](images/lunette_pc_quai9.jpg)

## Ce que voit et fait le joueur

| Version | Action | Résultat |
|---|---|---|
| Casque | Approcher l'oculaire (arrière de la lunette) à moins de **14 cm** de l'œil, en regardant dans l'axe | La lentille montre l'image **grossie × 5**, réticule mil-dot noir et point rouge au centre ; ce qui est sous le point rouge est touché (la caméra de la lunette regarde exactement dans l'axe du tir) |
| Casque | Œil pas tout à fait dans l'axe ou trop loin | Un **bord noir** mange l'image du côté où l'on s'écarte, comme dans une vraie lunette (« ombre de la pupille ») : on recentre l'œil |
| Casque | Éloigner la lunette ou tourner la tête (plus de 30° de l'axe) | La lunette s'éteint : **verre sombre** avec un reflet |
| Casque | Recharger | La lunette s'éteint pendant le rechargement |
| PC | **Clic droit** (maintenu) avec le sniper | L'arme s'épaule, puis la **lunette passe en plein écran** (cercle, bords noirs, même réticule), champ de vision divisé par 5, souris plus lente (× 0,3), arme et mains cachées. Au tir, la vue saute un peu vers le haut |
| PC | Relâcher le clic droit, recharger (R) ou inspecter (V) | Retour à la vue normale |

## Comment ça marche

### Au casque (`SniperScope`)

1. Le composant `SniperScope` est sur le prefab `Assets/Resources/Weapons/Sniper.prefab` (l'arme créée par `DuelLoadout` au début du duel).
2. Au démarrage, il pose une **lentille** (un disque, objet `Lunette_Lentille`) sur l'oculaire, avec le shader `SAE501/ScopeLens`.
3. À chaque image, il cherche **l'œil le plus proche de l'axe** de la lunette (tête du casque ± 3,2 cm à gauche et à droite) et vérifie : œil derrière l'oculaire, à moins de 14 cm, tête à moins de 30° de l'axe. Une petite marge (3 cm, 37,5°) évite que la lunette clignote à la limite.
4. Si oui, une **caméra** (`Lunette_Camera`, créée la première fois) fixée devant l'objectif rend la vue dans une image de **512 × 512** affichée par la lentille. Son champ est l'angle de la lentille vu de l'œil (à 7,5 cm) divisé par le grossissement : **6,3°**.
5. Le shader dessine par-dessus le **réticule** (net quelle que soit la taille de l'image), le **vignettage** du tube et l'**ombre de la pupille** (décalage latéral de l'œil, distance trop courte ou trop longue).
6. Sinon la caméra est **éteinte** : la lentille montre un verre sombre, rien de plus n'est rendu.

### Joueur local seulement

Chaque casque a son propre sniper dans sa copie de l'arène. L'adversaire ne voit qu'une **copie visuelle** de l'arme dans la main de l'avatar (`NetPlayer.VisualCopy`), qui ignore la lentille et la caméra : aucune caméra de lunette n'est jamais créée pour l'arme de l'autre joueur.

### Version PC (`DesktopPlayer`, `DesktopHud`)

1. Clic droit : la visée normale (arme au centre, champ × 0,8) ; quand l'arme est épaulée (85 %), la lunette s'ouvre en 0,15 s.
2. Champ de vision : `2 · atan(tan(champ / 2) / grossissement)`, soit **70° → 15,9°** (60° → 13,2°).
3. Sensibilité de la souris × `pcSensitivity` (0,3) pendant le zoom.
4. `DesktopHud` affiche une image carrée générée au lancement (1024 × 1024 : noir hors du cercle, vignettage, réticule, point rouge) étirée sur tout l'écran ; le bord noir de l'image remplit les côtés, quel que soit le format de l'écran.
5. L'arme (`SniperScope.SetPcHidden`) et les mains sont cachées pendant le zoom.

## Réglages (inspecteur du prefab Sniper)

| Réglage | Valeur | Rôle |
|---|---|---|
| `magnification` | 5 | Grossissement (casque et PC) |
| `resolution` | 512 | Taille de l'image de la lunette au casque (pixels) |
| `farClip` | 250 m | Distance de vue de la lunette |
| `shadows` | non | Ombres dans la lunette (coûteux sur Quest) |
| `activationDistance` | 0,14 m | Œil ↔ oculaire pour allumer la lunette |
| `activationAngle` | 30° | Écart maximal tête ↔ axe de la lunette |
| `eyeRelief` | 0,075 m | Distance idéale œil ↔ oculaire (image entière) |
| `eyeTolerance` | 0,012 m | Décalage de l'œil avant que l'ombre n'apparaisse franchement |
| `halfIpd` | 0,032 m | Demi-écart des yeux |
| `eyepiece`, `objective`, `lensRadius` | mesurés | Oculaire, objectif et rayon de la lentille (repère du prefab), mesurés sur la pièce « Scope » du modèle AWM |
| `pcSensitivity` | 0,3 | Sensibilité de la souris pendant le zoom (PC) |

## Performances (Quest 3)

- Caméra de lunette **éteinte hors visée** : rien ne coûte tant qu'on ne vise pas.
- En visée : un rendu de plus de la scène, mais en **512 × 512**, avec un champ de 6° (peu d'objets dans le cadre), **sans post-traitement, sans ombres, sans anticrénelage**, sans HDR.
- Une seule image pour les deux yeux (on vise d'un œil, l'autre voit le même disque).
- Non mesuré au casque : à vérifier avec l'outil de mesure des images/s pendant une visée.

## Fichiers

| Fichier | Rôle |
|---|---|
| `Assets/Scripts/SniperScope.cs` | Lentille, caméra, activation, ombre de la pupille, arme cachée au PC |
| `Assets/Resources/Weapons/ScopeLens.shader` | Shader de la lentille (`SAE501/ScopeLens`) |
| `Assets/Resources/Weapons/Sniper.prefab` | Le sniper, avec `SniperScope` |
| `Assets/Scripts/Desktop/DesktopPlayer.cs` | Zoom PC, sensibilité, arme et mains cachées |
| `Assets/Scripts/Desktop/DesktopHud.cs` | Lunette plein écran (PC) |
| `Assets/Scripts/Net/NetPlayer.cs` | La copie de l'arme pour l'avatar distant ignore la lentille |
| `Assets/Editor/DuelWeaponBuilder.cs` | Menu **SAE501 → Arène 1v1 → Ajouter la lunette au sniper** |
| `Assets/Editor/ScopeCaptures.cs` | Menu **SAE501 → Arène 1v1 → Captures lunette** (`docs/images/lunette/`) |

## Testé / pas testé

| Testé (éditeur) | Pas testé |
|---|---|
| Compilation sans erreur | Rien au casque (confort, netteté du réticule, 72 images/s) |
| Captures dans Alvéole 17 et Quai 9 : grossissement mesuré ≈ × 5 (silhouette à 13 m) | Partie réseau à deux joueurs |
| Mode Play PC : champ 60° → 13,2°, arme cachée, sensibilité × 0,3, retour au relâchement (clic droit simulé : le curseur ne peut pas être capturé en mode batch) | Vrai clic droit à la souris dans une fenêtre de jeu |
| Mode Play casque (sans casque, tête placée par le test) : éteinte à 30 cm, allumée à 7,5 cm, éteinte la tête tournée de 60° | Réglage de 14 cm et de l'ombre avec un vrai œil |

## Limites connues

- L'image de la lunette est la même pour les deux yeux (pas de rendu stéréo dans la lunette).
- Le grossissement est fixe (pas de molette de zoom).
- Pas de reflet de lentille vu par l'adversaire (sa copie de l'arme n'a pas de lentille).

Voir aussi : [Arènes du duel](Arenes-du-duel) · [Multijoueur](Multijoueur) · [Version PC](Version-PC) · [Personnages](Personnages)
