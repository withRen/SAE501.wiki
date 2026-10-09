# Carte

La carte vient du fichier Blender de l'équipe, aujourd'hui **`map_final_final.blend`** (8 octobre). Elle est importée **telle quelle** (géométrie, matériaux, lumières, caméras, terrain, jardin) et le jeu y ajoute le gameplay.

> État : testé dans l'éditeur Unity (import, NavMesh, zombies par les deux fenêtres et le toit, portes, chargeurs, comparaison avec Cycles). **Pas encore testé au casque** (performances : ≈ 828 000 triangles avant simplification, 31 lumières dont 8 en temps réel).

## Plan

![Plan vu de dessus](https://raw.githubusercontent.com/wiki/withRen/SAE501/images/plan_dessus.png)

![Vue 3/4](https://raw.githubusercontent.com/wiki/withRen/SAE501/images/plan_3-4.png)

| Zone | Contenu | Ouverte au niveau |
|---|---|---|
| **Bunker** (QG) | Pupitre de surveillance (4 écrans), disjoncteur, établi, lits, poêle, réserve de planches ; 2 portes, 2 fenêtres au sud, **2 trous dans le toit** | 1 |
| **Couloir ouest** | En L ; donne sur la cuisine et la salle du générateur ; porte condamnée | 2 |
| **Cuisine** | Placards, cuisinière, planches ; porte arrachée vers le jardin | 2 |
| **Couloir est** | En L ; mène au stockage | 2 |
| **Stockage** | Étagères, casiers, planches, hache | 3 |
| **Salle du générateur** | Générateur (objectif final), barils, outils | 4 |
| **Jardin et cabane** | Terrain en vallons, haies hautes, arbres, cabane, portail cadenassé vers la route de fuite | décor |
| **Extérieur** | Terrain et forêt autour du bâtiment ; les zombies arrivent par le sud et par le toit | — |

Habillage complet des pièces : planche [set dress](https://raw.githubusercontent.com/wiki/withRen/SAE501/images/set_dress.png).

## Ce que le jeu ajoute

| Élément | Détail |
|---|---|
| Collisions | Murs, sols, terrain, haies, troncs, route : collision exacte ; meubles : boîte ; feuillage, tapis, papiers, flaques : aucune. **Toit solide** (on ne peut plus sortir de la carte) |
| Ouvertures | 2 fenêtres sud, 2 portes du bunker, 2 **trous du toit** (les zombies s'y laissent tomber) |
| Portes | 4 [portes sur charnière](Portes) verrouillées par niveau |
| Objets | Planches, marteau, pistolet, lampe, piles, [chargeurs](Pistolet) (12 emplacements, 1 chance sur 2), [armes de mêlée](Armes-de-melee), [disjoncteur](Cameras-et-disjoncteur) |
| Ciel | Sphère de ciel d'Alban ; brouillard léger |
| Éclairage | [Éclairage précalculé](Eclairage) |

## NavMesh (chemins des zombies)

- Rayon des zombies 0,2 m ; déchets mous ignorés.
- **Fenêtres et trous du toit** : liens NavMesh d'une zone spéciale (« passage ») que les zombies n'empruntent **que pour entrer** : un zombie déjà dedans ne ressort plus par une fenêtre pour faire un détour (cause du bug « des zombies vont dans le bunker sans viser le joueur »).
- Points de départ posés sur le terrain en relief (le plus proche point du NavMesh).

## Mettre à jour la carte

1. Garder les **noms** des objets utilisés par le jeu (`Bunker_PlankSlot_*`, `Plank_*`, `CCTV_Screen_0X_*`, `Bunker_PowerBox_East`, `Generator_Switch`…).
2. Exporter : `Blender -b carte.blend --python Tools/blender/export_map.py` (FBX, matériaux, textures, lumières, exposition ; les matériaux procéduraux du jardin sont cuits en textures).
3. Unity : **SAE501 → Salle → 1 - Importer la carte**, puis **SAE501 → Build VR Scene**, puis **SAE501 → Cuire l'éclairage (lightmaps)**.

## Fichiers

| Fichier | Rôle |
|---|---|
| `Tools/blender/export_map.py` | Export Blender → Unity |
| `Assets/Room/` | Carte importée (FBX, matériaux, textures, `map_meta.json`) |
| `Assets/Editor/RoomImport.cs` / `RoomBuilder.cs` / `NavBuilder.cs` | Import, construction de la scène, NavMesh |
