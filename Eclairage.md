# Éclairage et ambiance

Objectif : un rendu **aussi sombre et travaillé que les rendus Blender (Cycles)** de la carte.

> État : comparé aux rendus Cycles dans l'éditeur (luminosité mesurée). **Pas encore vérifié au casque** (rendu, images par seconde).

- **Éclairage précalculé** (lightmaps, 3 rebonds, ombres douces, occlusion ambiante) : menu **SAE501 → Cuire l'éclairage (lightmaps)**, à lancer **après chaque Build VR Scene**. ≈ 1 min sur le Mac.
- Lampes fixes en « Baked » ; restent en temps réel : lampes qui vacillent, lumière du générateur, lampe de poche.
- **Sondes de lumière** (≈ 2 700) pour éclairer les zombies, armes et mains.
- Lumières converties depuis Blender avec l'exposition de la carte ; couleurs désaturées comme le rendu AgX de Blender.
- Calage : bunker 0,0127 (Cycles) / 0,0138 (Unity), extérieur 0,0015 / 0,0013 (luminosité linéaire moyenne).
- Ciel : sphère d'Alban (branche `features_exterieur`), brouillard léger (0,06).

Fichiers : `Assets/Editor/LightBaker.cs`, `Assets/Settings/Eclairage_MainScene.lighting`, conversion des lumières dans `RoomBuilder.cs`.

## Lampe torche (9 octobre)

Au casque, le faisceau était « pixelisé » et grésillait. Corrigé :
- **Rendu Forward** sur le Quest (au lieu de Forward+, dont le découpage en tuiles fait scintiller les lumières sur mobile) ; jusqu'à 8 lumières par objet.
- Textures de la carte en filtrage **trilinéaire + anisotrope ×4** : le sol vu en biais ne scintille plus sous le faisceau.
- Batterie faible (< 10 %) : la lumière faiblit et ondule **doucement** (avant : un tirage au hasard à chaque image).
- Faisceau au bord adouci (angle intérieur 10° pour 50°), lumière calculée par pixel. Pas de tramage (son bruit se voyait dans le noir).

À vérifier au casque.
