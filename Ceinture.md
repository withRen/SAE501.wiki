# Ceinture

La ceinture suit le joueur à hauteur de hanche. On y range le pistolet, la lampe torche et **un chargeur**. Le marteau n'y est plus : il attend sur l'établi du bunker.

> État : testé dans l'éditeur Unity (mode Play, simulation). **Pas testé au casque** : les rayons de rangement dépendent du ressenti à la manette.

## Ce que fait le joueur

| Action | Résultat |
|---|---|
| Attraper un objet à la ceinture (grip près de la hanche) | L'objet passe dans la main |
| **Lâcher** un objet près de son emplacement | Il se range tout seul dans le holster |
| Lâcher un chargeur près de la hanche gauche | Il se range s'il n'y a pas déjà un chargeur (1 au plus) |
| Passer la main près d'un holster en tenant un objet | Rien : un holster n'aspire jamais un objet tenu ([Mains et prise des objets](Mains-et-prise-des-objets)) |

## Emplacements

| Holster | Position (repère de la ceinture) | Rayon | Accepte |
|---|---|---|---|
| `Holster_Pistol` | hanche droite (0,22 ; 0 ; 0,02) | **16 cm** (avant : 9) | le pistolet |
| `Holster_Flashlight` | droite, en arrière (0,2 ; 0 ; −0,12) | **12 cm** (avant : 9) | la lampe |
| `Holster_Magazine` | **hanche gauche** (−0,22 ; 0 ; 0) (avant : devant, à 9 cm) | **14 cm** | **un** chargeur : celui de départ, un chargeur de la carte, un chargeur de la [radio](Radio-de-ravitaillement), ou un chargeur entamé ressorti du pistolet |

Le marteau n'a plus de holster (avant : hanche gauche). Au début de la partie il est **posé à plat sur l'établi du bunker**, à côté de la lampe à huile.

## Comment ça marche

- `BeltRig` : la ceinture suit la tête (position, et rotation en Y lissée) à 55 % de la hauteur de la tête.
- `BeltSocket` (un `XRSocketInteractor`) : n'accepte que le type d'objet indiqué (`BeltItem.type`). Un socket XRI ne tient qu'un objet : d'où « un chargeur à la fois ».
- La zone de rangement est une sphère (trigger) : plus le rayon est grand, plus on peut lâcher l'objet loin de la hanche. Les sphères du pistolet et de la lampe se chevauchent, mais chacune refuse l'objet de l'autre.
- Version PC : touches 1 et 3 pour le pistolet et la lampe (sortir ou ranger) ; la touche 2 prend le marteau s'il est à portée.

## Fichiers

| Fichier | Rôle |
|---|---|
| `Assets/Editor/RoomBuilder.cs` | `BuildBelt` / `MakeSocket` (emplacements, rayons), `BuildHammer` (marteau posé sur l'établi) |
| `Assets/Scripts/BeltRig.cs`, `BeltSocket.cs`, `BeltItem.cs` | Ceinture, holsters, type des objets |
| `Assets/Scripts/GrabGuard.cs` | Pas de vol par un holster |
| `Assets/Scripts/Desktop/DesktopPlayer.cs` | Touches 1, 2, 3 |
| `Assets/Scripts/Tutorial.cs`, `AmberMenuControls.cs` | Textes (tutoriel, page COMMANDES) |

## Testé / pas testé

- Testé (mode Play dans l'éditeur) : un chargeur de la carte lâché à 11 cm du holster gauche s'y range ; le pistolet lâché à 14 cm de la hanche droite se range ; le marteau reste couché sur l'établi.
- **Pas testé au casque** : le geste réel, et si 16 cm n'attrape pas le pistolet trop tôt quand on le lâche devant soi.

## Historique

- Journal 115 (2026-10-22) : chargeur à la hanche gauche, rayons élargis, marteau sur l'établi.
