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

Le Quest affiche l'image en 8 bits (pas de HDR) : dans une scène aussi sombre, le dégradé du faisceau formait des marches visibles (« pixelisé »). Correctif : **tramage** (dithering) sur la caméra du joueur (il passe par le post-traitement), bord du faisceau adouci (angle intérieur 10° pour 50°), lumière toujours calculée par pixel. À vérifier au casque (rendu et coût du post-traitement).
