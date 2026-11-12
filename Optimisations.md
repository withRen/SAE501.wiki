# Optimisations

Le Quest 3 calcule l'image seul, deux fois (un œil chacun), au moins **72 fois par seconde** (contrainte de la SAÉ). Cette page rassemble tout ce qui a été fait pour tenir ce rythme : rendu, géométrie, textures, lumière, culling et code.

> **Pas encore mesuré au casque.** Aucun chiffre de fps ni de temps GPU n'a été relevé sur le Quest 3. Les gains ci-dessous sont des réglages connus pour être efficaces, vérifiés dans l'éditeur, pas des mesures.

État décrit : branche `main` au commit `88608d9` (20 octobre 2026).

## Vue d'ensemble

| Domaine | Ce qui est fait | Où |
|---|---|---|
| Rendu stéréo | Single Pass Instanced : les deux yeux en un seul passage | OpenXR (`m_renderMode: 1`) |
| Rendu fovéal | Périphérie de l'image en basse résolution, niveau maximum | `QuestFoveation.cs` |
| Pipeline | Niveau de qualité « Quest » avec son propre pipeline allégé | `Quest_RPAsset`, `QualitySettings` |
| Post-traitement | Aucun (ni HDR, ni tramage, ni texture de profondeur) | `SetupVRScene.cs`, `Quest_RPAsset` |
| Lumière | Éclairage précalculé (lightmaps) + sondes de lumière | `LightBaker.cs`, `RoomBuilder.cs` |
| Ombres | Une seule lumière ombrée, ombres dures, 1 cascade, 1024 px | `Quest_RPAsset` |
| Géométrie | Simplification à l'export + LOD sur les gros objets | `export_map.py`, `LodBuilder.cs` |
| Distance d'affichage | Caméra coupée à 60 m, brouillard qui cache le lointain | `SetupVRScene.cs`, `RoomBuilder.cs` |
| Textures | 1024 px max, mipmaps, filtrage trilinéaire et anisotrope | `RoomImport.cs` |
| Appels de dessin | SRP Batcher + regroupement statique | `Quest_RPAsset`, `RoomBuilder.cs` |
| Caméras de surveillance | Rendues seulement si on les regarde, une par image | `CctvRoundRobin.cs` |
| Zombies | Animation sur GPU, nombre en vie limité par niveau | `ProjectSettings`, `WaveManager.cs` |
| Code | Pas d'allocation ni de recherche coûteuse à chaque image | plusieurs scripts (journal 027) |
| API graphique | Vulkan seul sur Android, OpenGL ES 3 retiré : build 25 min → ~4 min | `ProjectSettings`, profil « Meta Quest » (journal 196) |

## 1. Rendu « rapide » au casque

### Single Pass Instanced
Le casque affiche deux images légèrement décalées. En **Single Pass Instanced**, Unity dessine chaque objet une seule fois pour les deux yeux (une instance par œil) au lieu de tout dessiner deux fois. C'est le réglage OpenXR pour Android (`Assets/XR/Settings/OpenXR Package Settings.asset`).

### Rendu fovéal (`QuestFoveation.cs`)
L'œil ne voit net qu'au centre des lentilles. Au lancement, un petit script statique (sans objet dans la scène) règle le **rendu fovéal au niveau maximum** (`foveatedRenderingLevel = 1`) : les bords de l'image sont calculés en plus basse résolution. Sur un Quest Pro, il suit le regard ; sur le Quest 3, la zone nette est fixe, au centre. Gros gain sur le GPU, invisible dans le casque.

### Niveau de qualité « Quest »
`ProjectSettings/QualitySettings.asset` a deux niveaux : **PC** (éditeur) et **Quest** (choisi par défaut sur Android). Le niveau Quest utilise `Assets/Settings/Quest_RPAsset`, une copie du pipeline PC avec les réglages coûteux en moins :

| Réglage | Quest | Pourquoi |
|---|---|---|
| HDR | non | Pas de post-traitement, inutile, et plus léger en mémoire |
| Texture de profondeur / opaque | non | Aucune passe en plus |
| MSAA | ×4 | Anticrénelage matériel, quasi gratuit sur le GPU du Quest |
| Échelle de rendu | 1 | Image nette ; le rendu fovéal fait déjà le gain |
| Ombres des lumières secondaires | non | La lampe de l'établi coûtait 6 rendus d'ombre par image |
| Ombres douces | non | Ombres dures, moins de calcul |
| Cascades d'ombre | 1 | Une seule carte d'ombre de 1024 px |
| GPU Resident Drawer | non | Faisait une image noire au casque (journal 028) |
| SRP Batcher | oui | Voir « Appels de dessin » |
| Batching dynamique | non | Inutile avec le SRP Batcher |

### Pas de post-traitement
Sur la caméra du joueur, le post-traitement et le tramage sont coupés (`SetupVRScene.cs`). Le tramage faisait aussi grésiller l'image dans une scène aussi sombre.

### Vulkan seul (OpenGL ES 3 retiré, 12 novembre 2026)
Le Quest 3 fait tourner le jeu en **Vulkan**. Unity compilait pourtant chaque shader deux fois : une version Vulkan et une version OpenGL ES 3 qui ne sert jamais sur le casque.

| | Avant | Après |
|---|---|---|
| Graphics APIs (Android) | Vulkan + OpenGLES3 (`150000000b000000i`) | **Vulkan seul** (`15000000i`) |
| Temps de build APK | ~25 min (dont 20,5 min de compilation des shaders URP Lit / Simple Lit, GLES3 ≈ 70 % du temps CPU des shaders) | **~4 min** une fois les shaders compilés |
| Compilation des shaders | deux API à chaque build | une seule API, compilée **une fois** puis gardée dans le cache (`Library`) |

- Réglé dans les Player Settings globaux **et** dans le profil de build `Assets/Settings/Build Profiles/Meta Quest.asset` (le profil actif a ses propres Player Settings).
- Pour garder ce gain : ne pas supprimer le dossier `Library` (il contient le cache des shaders), sinon le premier build refait toute la compilation.
- Effet au casque : aucun changement attendu (le Quest utilisait déjà Vulkan).

## 2. Lumière précalculée

Voir aussi [Éclairage](Eclairage).

- Les **25 lampes fixes** sont en mode *Baked* : leur lumière, les rebonds (×3), les ombres douces et l'occlusion ambiante sont **cuits une fois** dans 2 lightmaps (`LightBaker.cs`, menu **SAE501 > Cuire l'éclairage**). Au casque, ça coûte une simple lecture de texture.
- Lightmaps non directionnelles (le mode le moins coûteux), 6 texels par mètre, compression normale.
- Seules **8 lumières** restent en temps réel (lampes qui vacillent, générateur, lampe de poche).
- Les objets qui bougent (zombies, armes, mains) prennent la lumière des **sondes de lumière** (245, plus serrées dans les couloirs, `RoomBuilder.BuildLightProbes`) au lieu de lumières en plus.
- Aucune sonde de réflexion, réflexions temps réel coupées.

## 3. Géométrie : moins de triangles

### Simplification à l'export Blender
`Tools/blender/export_map.py` plafonne chaque objet de décor à **6 000 triangles** : la carte passe d'environ 1,5 million de triangles dans Blender à environ 700 000 – 800 000 dans Unity.

### Niveaux de détail (LOD) du décor (`LodBuilder.cs`, issue #118)
Lancé à chaque **Build VR Scene**.

1. Chaque objet de la carte à **plus de 2 000 triangles** (sauf les objets qu'on peut prendre) est simplifié par **regroupement des sommets** : une grille de 20 cases sur sa plus grande dimension, un seul sommet par case, les triangles devenus plats disparaissent.
2. La version simplifiée (LOD1) est gardée si elle retire au moins 40 % des triangles. Elle est enregistrée dans `Assets/Generated/LOD`.
3. Un `LODGroup` choisit la version selon la taille de l'objet à l'écran.

| Version | Quand | Détail |
|---|---|---|
| LOD0 (complet) | l'objet occupe plus de 10 % de la hauteur de l'écran | avec lightmap et ombre |
| LOD1 (simplifié) | entre 10 % et 1,2 % | sans ombre, lumière des sondes |
| Rien | sous 1,2 % | objet minuscule |

Résultat : **134 objets** avec LOD, 764 472 triangles en LOD0 contre 189 774 en LOD1 (**25 %**).

Distance de bascule : le seuil de 10 % correspond à environ 8 m pour un meuble de 1,8 m. Mais le *LOD Bias* du projet vaut **2**, ce qui double la distance : en pratique la bascule se fait vers **16 m**. Il n'y a pas de fondu entre les deux versions : la bascule est instantanée, masquée par le brouillard.

### Distance d'affichage et brouillard
- La caméra du joueur s'arrête à **60 m** (avant : 1 000 m) ; la carte fait moins de 50 m de diagonale.
- Le [Brouillard](Brouillard) (exponentiel carré, densité 0,06) cache le lointain : à 25 m on ne voit plus que 10 % d'un objet, à 35 m 1 %. Il ne retire rien au calcul : il sert à cacher la limite d'affichage et la bascule des LOD.

## 4. Textures

- Textures de la carte limitées à **1024 px** (`RoomImport.cs`). Les 4 textures du zombie, en 4 096 px à l'origine, sont limitées à 1024 px sur Android, comme 11 autres (journal 027).
- **Mipmaps** sur 243 textures sur 246 : chaque texture a des copies de plus en plus petites (1024, 512, 256…) et le GPU prend, pixel par pixel, celle qui correspond à la taille à l'écran. Un objet lointain lit donc une petite texture : moins de mémoire lue et pas de scintillement. Les 3 textures sans mipmaps servent aux effets et à l'interface.
- Filtrage **trilinéaire** et **anisotrope ×4** sur la carte : les sols vus en biais restent nets sous la lampe torche.
- Le streaming des mipmaps est coupé : toutes les tailles restent en mémoire, ce qui est sans problème avec des textures de 1024 px.

## 5. Culling (ne pas dessiner ce qu'on ne voit pas)

| Type | État |
|---|---|
| Culling par le champ de vision (*frustum culling*) | Automatique dans Unity : un objet hors de l'image n'est pas envoyé au GPU |
| Distance (plan lointain) | 60 m pour le joueur |
| LOD | Les objets minuscules à l'écran ne sont plus dessinés (sous 1,2 %) |
| Faces arrière | Matériaux opaques de la carte : l'arrière des faces n'est pas dessiné (sauf vitres et effets transparents, et vêtements des zombies en une seule épaisseur) |
| **Occlusion culling** (objets cachés derrière un mur) | **Pas en place** : essayé en octobre (journal 027) puis retiré, il éteignait les lumières de lune placées dehors |

### Caméras de surveillance (retirées le 12 novembre 2026)

Plus aucune caméra n'est rendue en plus de celle du joueur. Historique :
Les 4 caméras ne se rendent plus toutes seules. Le script en rend **une seule par image, à tour de rôle** (chaque écran est rafraîchi environ 18 fois par seconde à 72 Hz), et seulement si quelqu'un regarde. Elles n'ont pas d'ombres, pas de post-traitement, et s'arrêtent à 25 m. Mesuré dans l'éditeur : 60 rendus sur 60 images vue ouverte, 0 vue fermée.

## 6. Appels de dessin

- **SRP Batcher** : les données des matériaux restent sur le GPU, chaque objet coûte moins cher à envoyer.
- **Regroupement statique** : les objets fixes de la carte sont marqués *Batching Static* et fusionnés au lancement. Exception : les objets de la carte devenus interactifs (leviers, portes) en sont retirés, sinon leur contour entourait toute la carte (`RoomBuilder.UnbatchInteractables`).

## 7. Zombies et code

- **Animation sur le GPU** (*GPU skinning*) : la déformation des zombies est calculée par la carte graphique.
- **Nombre limité** : 3 à 5 zombies en vie en même temps selon le niveau, 9 au niveau 4 (`WaveManager`).
- Yeux lumineux : deux carrés de 2 triangles par zombie, sans ombre ni lumière, affichés seulement au-delà de 7 m (`ZombieEyes.cs`).
- Code (journal 027) : paramètres d'animation lus une fois, texte de statut et horloge des caméras reconstruits seulement quand ils changent, recherche d'ouverture des zombies limitée à une fois par seconde.

## Pistes non faites

- **Mesurer au casque** (OVR Metrics Tool ou Profiler Unity branché au Quest), avant toute autre chose.
- Remettre la bascule des LOD à 8 m (`lodBias` à 1).
- Réessayer l'**occlusion culling** maintenant que l'éclairage est précalculé.
- Caméra coupée vers 35-40 m (le brouillard cache déjà tout au-delà).
- LOD pour les zombies ; coupe par distance des petits objets (`layerCullDistances`).

## Fichiers concernés

`Assets/Scripts/QuestFoveation.cs`, `Assets/Scripts/CctvRoundRobin.cs`, `Assets/Scripts/ZombieEyes.cs`, `Assets/Editor/LodBuilder.cs`, `Assets/Editor/LightBaker.cs`, `Assets/Editor/RoomImport.cs`, `Assets/Editor/RoomBuilder.cs`, `Assets/Editor/SetupVRScene.cs`, `Assets/Settings/Quest_RPAsset.asset`, `Assets/Settings/Build Profiles/Meta Quest.asset`, `ProjectSettings/ProjectSettings.asset`, `ProjectSettings/QualitySettings.asset`, `Tools/blender/export_map.py`.

## Testé / pas testé

- Vérifié dans l'éditeur : réglages relus dans les fichiers, LOD comparés en capture, caméras de surveillance comptées, aucune erreur.
- **Pas testé au casque** : fps, temps GPU, effet réel du rendu fovéal et des LOD.
