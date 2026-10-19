# Planches et clous : placement automatique et détection des coups

Pour barricader une ouverture (porte ou fenêtre), le joueur **attrape une planche**, la **tient contre l'ouverture** (elle se cale toute seule), puis **frappe les clous avec le marteau**. Cette page explique les règles et la détection.

> État : testé dans l'éditeur Unity (simulation). **Pas encore testé dans le casque** : le « bon geste » du marteau dépend du ressenti à la manette.

## Le principe en bref

1. Le joueur ne peut tenir **qu'une seule planche à la fois**.
2. Quand une planche tenue s'approche d'un **emplacement libre** (`BarricadeSlot`), un fantôme vert clignote, puis la planche **se cale** sur l'emplacement.
3. Planche calée : il faut **la tenir** (avec la main, ou l'autre main sur la zone de maintien). Avec le **marteau en main**, deux clous apparaissent.
4. Chaque coup de marteau suffisamment fort et bien dirigé **enfonce le clou**. Il en faut **3** par clou.
5. Lâchée sans aucun clou enfoncé, la planche **tombe**. Avec **1 clou**, elle **pend** par ce clou. Avec **2 clous**, elle est **solidement fixée**.

## États d'une planche (`Plank`)

| État | Signification | Passe à… |
|---|---|---|
| **Free** | Planche normale, on peut l'attraper | **Snapped** quand elle est tenue près d'un emplacement libre |
| **Snapped** | Calée sur l'ouverture, **tenue** par la main ; les clous sont visibles si le marteau est en main | **Nailed** si on la lâche avec ≥ 1 clou ; **Free** (elle tombe) si on la lâche sans clou, ou si la main s'éloigne de plus de **35 cm** |
| **Nailed** | 1 clou enfoncé : la planche **pend** par ce clou (sauf si on la tient avec l'autre main) | **Fixed** dès que le 2ᵉ clou est enfoncé |
| **Fixed** | Solidement clouée | **Free** si un zombie l'arrache (`Break`) |

## Placement automatique (`BarricadeSlot.Accepts`)

Une planche est acceptée par un emplacement si les trois conditions sont vraies :

| Condition | Valeur |
|---|---|
| L'emplacement est **libre** | pas déjà occupé |
| La planche est **assez proche** | moins de **0,22 m** du centre de l'emplacement |
| La planche est **dans le bon sens** | alignée avec l'emplacement (produit scalaire des axes > **0,8**, environ ±37°) |

Tant qu'une planche est tenue, tous les emplacements libres affichent un **fantôme vert clignotant** pour guider le joueur. Une fois calée, la planche suit l'emplacement (et non plus la main). Si la main s'éloigne de plus de `unsnapRadius` (**0,35 m**), la planche se décale.

Chaque ouverture du bunker (2 portes, 2 fenêtres) a **3 emplacements** (3 planches) et **démarre sans barricade** : au début de la partie, c'est au joueur de clouer. Les planches de jeu mesurent **1,84 m × 28 cm** (comme celles du fichier Blender) ; dans le bunker, une pile de 3 planches est posée au sol **sous chaque fenêtre** ; 8 autres dans la cuisine et 9 dans le stockage. `BarricadeSlot.Plank` mémorise la planche posée ; `Opening` s'en sert pour savoir combien de planches il reste (les zombies le lisent).

## Détection des coups de marteau (`HammerHead` + `Nail`)

La détection est **géométrique**, sans collision physique (plus fiable à la vitesse d'un geste en VR) :

1. **`HammerHead`** (sur la tête du marteau) enregistre à chaque image sa **position**, sa **position précédente** et sa **vitesse**.
2. **`Nail`** teste, à chaque image, si le **trajet** de la tête du marteau (le segment entre sa position précédente et actuelle) passe près de la **tête du clou**.
3. Un coup compte seulement si **toutes** ces conditions sont vraies :

| Condition | Valeur |
|---|---|
| Le clou est visible | marteau en main, planche calée ou accrochée |
| La planche est **tenue par une main** | sinon le coup ne compte pas |
| Le marteau va **assez vite** | ≥ **0,9 m/s** (`minSpeed`) |
| Le trajet passe à moins de | rayon de la tête du marteau + **3 cm** de la tête du clou |
| Le marteau va **vers la planche** | produit scalaire ≥ **0,25** (pas de coup en reculant) |
| Délai depuis le coup précédent | ≥ **0,25 s** |

4. À chaque coup valide : `hits++`, un **son** (hauteur qui monte à chaque coup) et le clou **s'enfonce visuellement** (7,5 cm de course au total, par paliers).
5. Au 3ᵉ coup, le clou est **enfoncé** (`Driven`). `Plank` compte les clous enfoncés pour choisir son état.

## Planche qui pend

Avec **un seul clou**, la planche pivote autour de ce clou (modèle ressort amorti) et **pend vers le bas**. Si le joueur la tient avec l'autre main, elle reste droite. C'est ce qui rend le 2ᵉ clou nécessaire.

## Les zombies

Un zombie arrivé à une ouverture **frappe toutes les 2 secondes** : une planche posée sans clou part au 1er coup, une planche clouée au 3e coup (la plus haute d'abord) : `Plank.Break` la détache, elle tombe et peut être ramassée puis reposée. Voir [Zombies](Zombies).

## Fichiers

| Fichier | Rôle |
|---|---|
| `Assets/Scripts/Plank.cs` | États de la planche, calage, chute, pendaison, `Break` |
| `Assets/Scripts/BarricadeSlot.cs` | Emplacement, fantôme, test d'acceptation |
| `Assets/Scripts/Nail.cs` | Clou : apparition, détection des coups, enfoncement |
| `Assets/Scripts/HammerHead.cs` | Position et vitesse de la tête du marteau |
| `Assets/Scripts/Opening.cs` | Ouverture : ses 3 emplacements, planches restantes, points d'approche des zombies |
| `Assets/Editor/RoomBuilder.cs` | Génère planches, clous, emplacements et ouvertures dans la scène |

## Réglages utiles

| Où | Champ | Valeur |
|---|---|---|
| `Nail` | `hitsNeeded` | 3 coups par clou |
| `Nail` | `minSpeed` | 0,9 m/s |
| `Plank` | `unsnapRadius` | 0,35 m |
| `BarricadeSlot.Accepts` | distance / alignement | 0,22 m / 0,8 |

## Limites connues

- Les valeurs de vitesse et de distance sont posées « à l'oreille » : à **ajuster au casque**.
- Pas encore de retour haptique sur les coups de marteau.

## Pose des planches (9 octobre)

Avant, la planche ne se calait que si son **centre** passait à 22 cm de l'emplacement, et se décrochait dès que la **main** s'éloignait de 35 cm de ce centre. En la tenant par un bout (elle mesure 1,84 m), elle se calait puis se décrochait en boucle.

- **Tenue en main** : calée dès qu'un point de la planche (sur toute sa longueur) passe à **30 cm** d'un emplacement libre, orientée à moins de 60° ; elle ne se décroche que si la main bouge de **40 cm depuis le calage**.
- **Lâchée à moins de 50 cm** d'un emplacement libre : elle s'y **pose toute seule, alignée**, quelle que soit son orientation.
- Testé dans l'éditeur : tenue par un bout et inclinée de 25° → posée ; lâchée à 40 cm et tournée de 70° → posée et alignée.

## Retours au calage, au clouage et à l'arrachage (19 octobre)

- Coup de marteau : vibration 0,6 de la main du marteau ; clou enfoncé en entier : 1,0 (issue #112).
- Planche qui se cale : « clac » de bois + vibration légère 0,3 (issue #114).
- Planche arrachée par un zombie : éclats de bois et craquement (issue #116).
- Chaque planche posée compte dans le bilan de fin ([Fin de partie](Fin-de-partie)).

Tableau complet : [Retours de jeu](Retours-de-jeu).
