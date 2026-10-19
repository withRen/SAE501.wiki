# Retours de jeu : vibrations, sons et impacts

Ce que le joueur **sent** (vibrations des manettes), **entend** et **voit** quand il agit ou qu'il est touché. Objectif : savoir sans regarder si un coup a porté, si une planche est calée, si l'on est frappé.

> État : testé dans l'éditeur Unity en mode Play (simulation par script et captures : particules, compteurs, recul). **Pas testé au casque** : aucune vibration n'a été ressentie et aucun son n'a été écouté. Les intensités sont à régler au premier essai sous casque.

## Tableau des retours

| Action | Vibration | Son | Visuel | Issue |
|---|---|---|---|---|
| Coup de marteau sur un clou | 0,6 pendant 0,07 s (main du marteau) | « tac » métallique, plus aigu à chaque coup | le clou s'enfonce | #112 |
| Clou enfoncé en entier (3e coup) | **1,0** pendant 0,18 s | idem | clou à ras | #112 |
| Planche qui se cale sur une ouverture | 0,3 pendant 0,05 s (main qui tient) | « clac » de bois sec | la planche se colle à l'emplacement | #114 |
| Planche arrachée par un zombie | — | craquement de bois (entendu jusqu'à 25 m) | éclats de bois sur toute la longueur, projetés vers l'intérieur | #116 |
| Balle dans un zombie (torse, jambes) | recul de l'arme (0,7, 0,08 s) | impact de chair, mat | gouttes sombres au point d'impact, le zombie recule de 12 cm | #113 |
| Balle dans la tête | recul + **2e vibration à 1,0 pendant 0,2 s** | craquement d'os | gerbe plus grosse, recul de 24 cm | #113 |
| Coup d'arme de mêlée | 0,8 pendant 0,1 s | coup sourd + chair | mêmes gouttes et recul | #113 |
| Le joueur est frappé | **les deux manettes** : 0,8 pendant 0,25 s (coup fatal : 1,0 pendant 0,5 s) | — | vignettage rouge ([Vignettage de dégâts](Vignettage-de-degats)) | #115 |

## Comment ça marche

- **Vibrations** : `VRInput.Haptic(main, force, durée)` ; `VRInput.HapticBoth` pour les deux manettes ; `VRInput.HandOf(interacteur)` retrouve la main (gauche / droite) d'après le nom de l'interacteur XRI. Le marteau mémorise la main qui le tient (`Hammer.Hand`).
- **Sons** : générés par code (`ProcAudio.Flesh`, `HeadCrack`, `Clack`, `WoodCrack`), spatialisés en 3D sur l'objet.
- **Particules** (`Fx.cs`) : deux systèmes de particules partagés pour tout le jeu (impact sur zombie, éclats de bois), en coordonnées monde. Chaque appel émet une gerbe à l'endroit voulu : rien n'est créé ni détruit pendant la partie. Matériau `Assets/Resources/Fx_Particules.mat` (URP Particles/Unlit), créé par `RoomBuilder.EnsureFxMaterials`.
- **Recul du zombie** (`Zombie.HitFeedback`) : petit déplacement sur le NavMesh (`agent.Move`) dans le sens du tir, qui s'éteint en ~0,12 s. Il n'agit pas pendant le saut d'une fenêtre (lien NavMesh).
- Le zombie qui meurt du coup a aussi ses particules et son son (le retour est joué avant les dégâts).

## Réglages

| Composant | Champ | Valeur |
|---|---|---|
| `Nail` | `hitHaptic` / `drivenHaptic` | 0,6 / 1,0 |
| `Plank` | `snapHaptic`, `clackVolume`, `crackVolume` | 0,3 · 0,8 · 1,0 |
| `PlayerHealth` | `hitHaptic`, `hitHapticDuration` | 0,8 · 0,25 s |
| `Pistol` | `headshotHapticAmplitude`, `headshotHapticDuration` | 1,0 · 0,2 s |
| `Zombie` | `flinchDistance`, `fleshVolume` | 0,12 m · 0,9 |

## Fichiers

| Fichier | Rôle |
|---|---|
| `Assets/Scripts/Fx.cs` | Particules d'impact et éclats de bois |
| `Assets/Scripts/ProcAudio.cs` | Sons générés (chair, os, clac, craquement) |
| `Assets/Scripts/VRInput.cs` | Vibrations (une main, deux mains, main d'un interacteur) |
| `Assets/Scripts/Nail.cs`, `Hammer.cs` | Vibration du marteau |
| `Assets/Scripts/Plank.cs` | Clac au calage, éclats et craquement à l'arrachage |
| `Assets/Scripts/Zombie.cs`, `ZombieHitbox.cs`, `MeleeWeapon.cs`, `Pistol.cs` | Retour d'impact sur zombie |
| `Assets/Scripts/PlayerHealth.cs` | Vibration au coup reçu |

## Limites connues

- Les gouttes sont des points ronds sombres, pas du sang texturé ; dans le noir elles se voient surtout sous la lampe.
- Le recul est un glissement du zombie, pas une animation de réaction.
- La main du marteau ou de la planche est devinée par le nom de l'interacteur (« left » / « right »), comme pour le pistolet.

Voir aussi : [Zombies](Zombies) · [Planches et clous](Planches-et-clous) · [Pistolet](Pistolet) · [Fin de partie](Fin-de-partie)
