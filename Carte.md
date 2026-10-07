# Carte

La carte du jeu vient du fichier Blender de l'équipe (**`LastBoardStanding_Kitchen.blend`**). Elle est importée telle quelle (géométrie, matériaux, lumières, caméras de surveillance) et le jeu y ajoute le gameplay (planches, marteau, écrans, portes de niveau, générateur, zombies).

> État : testé dans l'éditeur Unity (import, NavMesh, chemins des zombies, zombie qui casse une fenêtre et entre, écrans de surveillance, captures). **Pas encore testé dans le casque** : performances (≈ 444 000 triangles et 26 lumières), échelle, éclairage.

## Plan

```
   GÉNÉRATEUR ═╗                               ╔═══ STOCKAGE
               ║ couloir               couloir ║
   CUISINE ════╣ gauche                 droit  ║
               ╚══ porte ouest ┌────────┐ porte est ══╝
                               │ BUNKER │
                               └─┬────┬─┘
                          fenêtre SW  fenêtre SE
                             ── extérieur ──
```

| Zone | Contenu |
|---|---|
| **Bunker** | Pupitre de surveillance (4 écrans), établi et marteau, poêle-baril, lits, réserve de 6 planches. 2 portes (ouest, est), 2 fenêtres au sud |
| **Couloir gauche** | En L ; donne sur la **cuisine** et sur la salle du **générateur** |
| **Couloir droit** | En L ; mène au **stockage** |
| **Extérieur sud** | Terrain **ajouté par le jeu** (absent du fichier) pour que les zombies puissent attaquer les fenêtres |

Zones ouvertes selon le niveau : voir [Niveaux et vagues](Niveaux-et-vagues).

## Ce qui vient du fichier, ce que le jeu ajoute

| Élément | Origine |
|---|---|
| Murs, sols, meubles, décor, matériaux | Fichier Blender |
| **26 lumières** (lampes à huile, poêle, ampoules, lune) | Fichier Blender, converties en lumières Unity (seule la lampe de l'établi projette des ombres ; lampes à huile et poêle vacillent) |
| **4 caméras de surveillance** et **4 écrans** du pupitre | Fichier Blender ; le jeu y affiche les images en direct (une caméra rendue par image, à tour de rôle, pour le Quest). Sélectionner un écran = plein écran |
| Emplacements de planches des fenêtres | Repères du fichier (`Bunker_PlankSlot_*`) |
| Emplacements de planches des portes | Ajoutés par le jeu (le fichier n'en a pas) |
| Planches | Celles de la cuisine et du stockage deviennent des planches de jeu, à leur place ; la pile du bunker est ajoutée |
| Marteau | Celui de l'établi du bunker (les marteaux de la cuisine et du stockage sont retirés : un seul vrai marteau) |
| Générateur | Celui du fichier ; son petit levier devient l'interrupteur à maintenir 5 s |
| Retirés | Planches clouées sur les fenêtres et sur la porte condamnée du couloir, porte ouverte du bunker (gênait la barricade) |

## NavMesh (chemins des zombies)

| Réglage | Valeur | Pourquoi |
|---|---|---|
| Collisions | Murs, sols, plinthes : collider exact ; meubles : boîte | Les murs sont percés (portes, fenêtres) et les sols des couloirs sont en L |
| Sans collision | Tapis, papiers, débris, cadres, câbles, plantes, tuyaux le long des couloirs, plafonds | Ils bouchaient les passages sans raison |
| Rayon des zombies | **0,2 m** | À 0,3 m, des objets en chicane bouchaient les deux couloirs |
| Déchets mous | Ignorés par le NavMesh | Sacs poubelle, cartons, papiers : les zombies les piétinent |
| Fenêtres | **Liens NavMesh** extérieur → intérieur | Pas de sol continu sous l'allège |

Chemins mesurés : couloir gauche → porte ouest **16,3 m**, couloir droit → porte est **18,7 m**, extérieur → chaque fenêtre **3,7 m**.

## Mettre à jour la carte (pour le groupe)

1. Modifier le `.blend` en gardant les **noms** des objets utilisés par le jeu (`Bunker_PlankSlot_*`, `Plank_*`, `Stockage_Plank_*`, `Bunker_Hammer_Workbench`, `CCTV_Screen_0X_*`, `CCTV_Camera_0X_*`, `Generator_Switch`, `Light_GeneratorBulb`, `Light_Bunker_Workbench`).
2. Exporter : `Blender -b carte.blend --python Tools/blender/export_map.py` (FBX, matériaux, textures en JPG, lumières, caméras ; le `.blend` n'est pas modifié).
3. Dans Unity : **SAE501 → Salle → 1 - Importer la carte**, puis **SAE501 → Build VR Scene**.

## Performances (à vérifier au casque)

- Le fichier fait **895 000 triangles**. À l'export, les **objets de décor** de plus de 6 000 triangles sont simplifiés (lanternes, chariots, caisses… : 51 objets) : il en reste **≈ 444 000** pour toute la carte. Les murs, sols et cadres ne sont jamais simplifiés.
- Textures : 108 images en 1024 px, en JPG (25 Mo).
- 26 lumières temps réel : à surveiller sur Quest (risque de baisse sous 72 i/s).

## Fichiers

| Fichier | Rôle |
|---|---|
| `Tools/blender/export_map.py` | Export Blender → Unity |
| `Assets/Room/` | Carte importée (FBX, matériaux, textures, `map_meta.json`) |
| `Assets/Editor/RoomImport.cs` | Crée les matériaux URP et réimporte le FBX |
| `Assets/Editor/RoomBuilder.cs` | Construit la scène : carte, lumières, collisions, ouvertures, planches, écrans, portes de niveau, générateur |
| `Assets/Editor/NavBuilder.cs` | Calcule le NavMesh (rayon 0,2 m, déchets mous ignorés) |
| `Assets/Scripts/CctvRoundRobin.cs` | Rendu des caméras de surveillance à tour de rôle |
