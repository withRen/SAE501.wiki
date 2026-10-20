# Brouillard et horizon

> État : réglé et vérifié dans l'éditeur Unity (captures dehors dans 4 directions, mode Play version PC et VR). **Pas encore vérifié au casque** (rendu stéréo, images par seconde).

## Ce que voit le joueur

Dehors, le décor au loin se perd dans une **brume bleu nuit** qui rejoint le bas du ciel. On ne voit plus l'endroit où la carte s'arrête d'être affichée : avant, le sol devenait noir puis le panorama du ciel reprenait d'un coup, ce qui dessinait une ligne nette (la « distance d'affichage courte »).

![Avant / après, vers le nord](images/brouillard_avant_apres.png)

*À gauche avant, à droite après (même point de vue, éditeur).*

Dans le bunker, rien ne change à l'œil : les pièces font moins de 10 m, la brume y est presque nulle.

## Comment ça marche

1. **Brouillard de Unity** (`RenderSettings`) : exponentiel carré, densité **0,06** (inchangée), couleur passée de presque noir à **bleu nuit**. Tous les matériaux du décor (URP Lit, Unlit) le prennent déjà : aucun calcul en plus pour le décor.
2. **Brume d'horizon sur le ciel** (`SkySphere.shader`) : la sphère de ciel d'Alban n'a pas de brouillard (sinon elle serait toute noire). Le shader mélange maintenant le bas du panorama avec la couleur du brouillard (`unity_FogColor`) : tout brouillard sous l'horizon, puis fondu jusqu'à ≈ 17° de hauteur, ciel intact au-dessus. Le sol au loin et le ciel ont donc la même couleur là où ils se touchent.
3. La caméra du joueur affiche jusqu'à **60 m** ; à cette distance, le brouillard couvre tout (moins de 0,1 % du décor visible).

| Distance | Part de brouillard |
|---|---|
| 5 m | 9 % |
| 8 m | 21 % |
| 15 m | 56 % |
| 25 m | 89 % |
| 40 m | 99,7 % |

Les yeux lumineux des zombies (au-delà de 8 m, voir [Zombies](Zombies)) grossissent avec la distance pour traverser ce brouillard ; la densité n'a pas changé, donc leur lisibilité reste celle réglée avant.

## Réglages

| Réglage | Où | Valeur |
|---|---|---|
| Couleur du brouillard | `RoomBuilder.cs` (`RenderSettings.fogColor`) | (0,06 ; 0,075 ; 0,10) |
| Densité | `RoomBuilder.cs` (`RenderSettings.fogDensity`) | 0,06 |
| Bas de la brume du ciel | matériau `M_NightForest_SkySphere_SansBrouillard`, `_HazeBottom` | −0,05 (sinus de la hauteur) |
| Haut de la brume du ciel | même matériau, `_HazeTop` | 0,3 (≈ 17°) |
| Distance d'affichage | `SetupVRScene.cs` (`farClipPlane`) | 60 m |

Les valeurs sont écrites par **SAE501 → Build VR Scene** : elles survivent à une reconstruction. Le brouillard vaut pour la version VR et la version PC (qui charge la même scène). Le menu d'accueil garde son propre brouillard (0,006, `MenuBuilder.cs`).

## Fichiers

| Fichier | Rôle |
|---|---|
| `Assets/Editor/RoomBuilder.cs` | Couleur et densité du brouillard de la carte |
| `Assets/Environment/Shaders/SkySphere.shader` | Ciel sans brouillard, avec la brume d'horizon |
| `Assets/Scripts/SkyFollow.cs` | La sphère de ciel suit la tête du joueur |

## Limites connues

- Au bord du terrain (fin de la carte, où les zombies peuvent marcher), on voit la brume sous ses pieds au lieu du sol : la carte s'arrête là. Avant, c'était un vide noir.
- Pas testé au casque : couleur à juger dans les lentilles (l'écran du Quest est plus contrasté que celui du Mac).

Voir aussi : [Éclairage](Eclairage), [Carte](Carte), [Menus](Menus) (champ de vision en version PC).
