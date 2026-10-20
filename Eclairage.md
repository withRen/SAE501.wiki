# Éclairage et ambiance

Objectif : un rendu **aussi sombre et travaillé que les rendus Blender (Cycles)** de la carte.

> État : comparé aux rendus Cycles dans l'éditeur (luminosité mesurée). **Pas encore vérifié au casque** (rendu, images par seconde).

- **Éclairage précalculé** (lightmaps, 3 rebonds, ombres douces, occlusion ambiante) : menu **SAE501 → Cuire l'éclairage (lightmaps)**, à lancer **après chaque Build VR Scene**. ≈ 1 min sur le Mac.
- Lampes fixes en « Baked » ; restent en temps réel : lampes qui vacillent, lumière du générateur, lampe de poche.
- **Sondes de lumière** (≈ 2 700) pour éclairer les zombies, armes et mains.
- Lumières converties depuis Blender avec l'exposition de la carte ; couleurs désaturées comme le rendu AgX de Blender.
- Calage : bunker 0,0127 (Cycles) / 0,0138 (Unity), extérieur 0,0015 / 0,0013 (luminosité linéaire moyenne).
- Ciel : sphère d'Alban (branche `features_exterieur`), brouillard léger bleu nuit (0,06) qui rejoint le bas du ciel : voir [Brouillard](Brouillard).

Fichiers : `Assets/Editor/LightBaker.cs`, `Assets/Settings/Eclairage_MainScene.lighting`, conversion des lumières dans `RoomBuilder.cs`.

## Lampe torche (9 octobre)

Au casque, le faisceau était « pixelisé » et grésillait. Corrigé :
- **Rendu Forward** sur le Quest (au lieu de Forward+, dont le découpage en tuiles fait scintiller les lumières sur mobile) ; jusqu'à 8 lumières par objet.
- Textures de la carte en filtrage **trilinéaire + anisotrope ×4** : le sol vu en biais ne scintille plus sous le faisceau.
- Batterie faible (< 10 %) : la lumière faiblit et ondule **doucement** (avant : un tirage au hasard à chaque image).
- Faisceau au bord adouci (angle intérieur 10° pour 50°), lumière calculée par pixel. Pas de tramage (son bruit se voyait dans le noir).

À vérifier au casque.

## Sondes de lumière par zone (issue #119, 19 octobre)

Les zombies, les armes et les mains ne sont pas dans les lightmaps : ils prennent la lumière des **sondes** (light probes) les plus proches. Il y avait un seul groupe, une sonde tous les 2 m : trop lâche pour des couloirs de 1,4 m (zombie tout noir ou trop clair selon la sonde voisine).

`RoomBuilder.BuildLightProbes` crée maintenant **7 groupes** (1 871 sondes) :

| Groupe | Pas | Hauteurs |
|---|---|---|
| Bunker | 1,5 m | 0,4 · 1,2 · 1,9 m |
| Couloir gauche, couloir droit, générateur | 1 m | 0,4 · 1,2 · 1,9 m |
| Cuisine, stockage | 1,25 m | 0,4 · 1,2 · 1,9 m |
| Extérieur (le reste de la carte) | 3 m | 0,5 · 1,7 m |

Une sonde n'est posée qu'au-dessus d'un sol et hors d'un objet. Les zones viennent de [Carte](Carte) (`MAP.md`). Après **Build VR Scene**, il faut relancer **SAE501 → Cuire l'éclairage** pour que les sondes prennent la lumière.

## Niveaux de détail (LOD) du décor (issue #118, 19 octobre)

`Assets/Editor/LodBuilder.cs`, appelé à chaque **Build VR Scene** : chaque objet du décor de plus de 2 000 triangles (139 objets, presque tous au plafond de 6 000 de l'export Blender) reçoit une version simplifiée (regroupement des sommets sur une grille de 20 cases) et un `LODGroup` :

| Taille de l'objet à l'écran | Affichage |
|---|---|
| plus de 10 % de la hauteur (≈ 8 m pour un meuble de 1,8 m) | maillage complet (LOD0) |
| de 1,2 % à 10 % | maillage simplifié (LOD1, ~25 % des triangles) |
| moins de 1,2 % | rien |

Total : 764 472 triangles en LOD0, 189 774 en LOD1. Les maillages simplifiés sont dans `Assets/Generated/LOD` (124 fichiers, mis à jour sur place à chaque construction : même fichier, même GUID). Le LOD1 ne reçoit pas de lightmap (UV abîmés par la simplification) : il prend la lumière des sondes. Vérifié par capture sur une chaise (silhouette conservée) ; **gain de fps non mesuré au casque** (issue #98).
