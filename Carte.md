# Carte

La carte vient du fichier Blender de l'équipe, aujourd'hui **`Finalefinale.blend`** (21 octobre, même plan que `map_final_final.blend`, jardin refait). Elle est importée **telle quelle** (géométrie, matériaux, lumières, caméras, terrain, jardin) et le jeu y ajoute le gameplay.

> État : testé dans l'éditeur Unity (import, NavMesh, zombies par les deux fenêtres et le toit, portes, chargeurs, comparaison avec Cycles). **Pas encore testé au casque** (performances : ≈ 828 000 triangles avant simplification, 31 lumières dont 8 en temps réel).

## Plan

![Plan vu de dessus](images/plan_dessus.png)

![Vue 3/4](images/plan_3-4.png)

| Zone | Contenu | Ouverte au niveau |
|---|---|---|
| **Bunker** (QG) | Bureau de l'ancien poste de surveillance (sans écrans ni caméras depuis le 12 novembre), établi, lits, poêle, réserve de planches ; 2 portes, 2 fenêtres au sud, **2 trous dans le toit** | 1 |
| **Couloir ouest** | En L ; donne sur la cuisine et la salle du générateur ; porte condamnée | 2 |
| **Cuisine** | Placards, cuisinière, planches ; porte arrachée vers le jardin | 2 |
| **Couloir est** | En L ; mène au stockage | 2 |
| **Stockage** | Étagères, casiers, planches, hache | 3 |
| **Salle du générateur** | Générateur (objectif final), barils, outils | 4 |
| **Jardin et cabane** | Terrain en vallons, haies hautes, 8 arbres PolyHaven, rochers moussus, allée de pierres, cabane, portail cadenassé vers la route de fuite | décor |
| **Extérieur** | Terrain et forêt autour du bâtiment ; les zombies arrivent par le sud et par le toit | — |

Habillage complet des pièces : planche [set dress](images/set_dress.png).

## Ce que le jeu ajoute

| Élément | Détail |
|---|---|
| Collisions | Murs, sols, terrain, haies, troncs, route : collision exacte ; meubles : boîte ; feuillage, tapis, papiers, flaques : aucune. **Toit solide** (on ne peut plus sortir de la carte) |
| Ouvertures | 2 fenêtres sud, 2 portes du bunker, 2 **trous du toit** (les zombies s'y laissent tomber) |
| Portes | 4 [portes sur charnière](Portes) verrouillées par niveau |
| Objets | Planches, marteau, pistolet, lampe, piles, [chargeurs](Pistolet) (12 emplacements, 1 chance sur 2), [armes de mêlée](Armes-de-melee) |
| Ciel | Sphère de ciel d'Alban ; [brouillard](Brouillard) léger bleu nuit |
| Éclairage | [Éclairage précalculé](Eclairage) |
| Cuisine | Une seule planche sur la table (le fichier en empile 5 : on garde celle du dessous) ; les 3 planches au sol restent |
| Cabane du jardin | Bouteilles recalées sur le buffet (elles dépassaient de 17 cm, dans le vide) ; **clé dorée prenable** (`Cle_Jardin`, objet en main comme les autres, n'ouvre rien pour l'instant) |

## Corrections du décor au sol

Au casque, de grandes plaques claires « en crépi » se superposaient au plancher (bunker près de l'échelle, couloirs). Causes et corrections (`RoomBuilder.FixFloorDecals`, `SinkTerrainUnderFloors`) :

| Problème | Cause | Correction |
|---|---|---|
| Plaques blanches au sol, lianes blanches au plafond | Matériau `ApocalypseMoss` : couleur faite par des nœuds Blender que l'export ne lit pas, sorti gris clair | Mousse vert très sombre (`Assets/Generated/Mousse.mat`) |
| Grandes plaques grises superposées, scintillement | `ApocalypsePuddle` gris opaque avec la normale du plâtre ; flaques empilées à 1-4 mm | Eau sombre, brillante et **transparente** sans écriture de profondeur (`Flaque_Eau.mat`) : plus de z-fighting |
| Tuyaux gris uni | `ApocalypseRustPipe`, même perte de couleur | Couleur rouille (`Tuyau_Rouille.mat`) |
| Tapis et papiers au même niveau | Couches à 1 mm d'écart ou moins | Hauteurs fixes au-dessus du sol : gravats 2 mm, tapis 7 mm, papiers 12 mm |
| Terrain qui touche les planchers des couloirs | Le terrain vallonné passe sous la maison | Sommets descendus 10 cm sous tout plancher (copie `Assets/Generated/Terrain_SousMaison.asset`, FBX inchangé) |

Testé dans l'éditeur (captures avant/après, mode Play : clé posée, prise, lâchée). **Pas vu au casque.**

## NavMesh (chemins des zombies)

- Rayon des zombies 0,2 m ; déchets mous ignorés.
- **Fenêtres et trous du toit** : liens NavMesh d'une zone spéciale (« passage ») que les zombies n'empruntent **que pour entrer** : un zombie déjà dedans ne ressort plus par une fenêtre pour faire un détour (cause du bug « des zombies vont dans le bunker sans viser le joueur »).
- Points de départ posés sur le terrain en relief (le plus proche point du NavMesh).

## Jardin de Finalefinale (21 octobre)

Le joueur voit un jardin plus réaliste : 8 vrais arbres feuillus, un arbre mort, un tronc couché, 18 rochers moussus et 26 pierres plates le long de l'allée. Rien ne change pour le gameplay : même plan, mêmes portes, planches, caméras, lumières et points d'apparition.

| Élément | Dans le fichier | Dans le jeu | Pourquoi |
|---|---|---|---|
| Arbres `Garden_RealTree_*` | 248 000 triangles chacun (244 000 de feuilles) | ~15 000 : une feuille sur 20, agrandie (×4,5 en surface) | le Quest ne tient pas 1,7 million de triangles de feuilles |
| Feuilles | alpha (Blender) | découpe alpha, opaque, double face | le transparent trie mal les feuilles et coûte cher |
| Collision des arbres | — | capsule de 30 cm × 3 m sur le tronc | une boîte englobante ferait un cube de 4 m |
| Pierres d'allée | 3 344 triangles | 800, sans collision | on marche dessus |
| Rochers moussus | 2 200 triangles | 1 200, boîte | |
| Haie et sapins du fond | matériau procédural (bruit), cuit en une image pour des dizaines de mètres : flou | texture de feuillage répétée (1,5 m haie, 2,5 m sapins), UV en mètres, une image de 1024 px partagée | net de près pour le même coût ; texture faite à partir des feuilles PolyHaven (`make_hedge_texture.py`) |
| Herbe et pavés | textures `grass_*`, `cobble_*` non fournies | matériaux procéduraux de `map_final_final.blend`, cuits | aspect identique à l'ancienne carte |

Total : ~990 000 triangles avant LOD (828 000 avant), dont 387 000 pour le jardin et l'extérieur.

**Testé** : export, import, reconstruction de MainScene, éclairage recuit, captures dans l'éditeur ; objets de gameplay identiques à l'ancienne scène.
**Non testé** : au casque (images par seconde dans le jardin, aspect des feuilles agrandies de près).

**Limites** : 25 images n'étaient pas empaquetées dans le `.blend` ; 20 ont été fournies à part (`textures.zip`). Si l'équipe envoie `grass_*` et `cobble_*`, relancer l'export pour avoir la vraie herbe et les vrais pavés.

## Surfaces superposées et petits objets (21 octobre)

Le joueur ne voit plus de textures qui « clignotent » ou se mélangent sur les encadrements de portes, les rebords des fenêtres du bunker, les seuils de porte, la cuisine et quelques meubles, ni de taches sombres sur les petits objets.

| Problème | Cause | Correction (automatique à l'export / à la construction) |
|---|---|---|
| Texture qui clignote | faces de deux objets dans le même plan, tournées du même côté (défaut du `.blend`) | `export_map.py` détecte les couples (plan à 4 mm près) : encadrements gonflés de 4 mm selon leurs normales (appui de fenêtre, linteau, montants), crédence et placards avancés de 3 mm, sinon le plus petit objet recule de 3 mm (41 objets) |
| Taches et bandes sombres sur les petits objets | lightmap à 6 texels/m : quelques pixels par objet, UV simplifiés | `RoomBuilder` : objets < 1,3 m sur les trois axes éclairés par les sondes (357 objets), lightmaps inchangées |

**Non testé** au casque. **Limite** : la détection ne voit que les faces planes exactement superposées ; deux objets qui se traversent franchement doivent être corrigés dans Blender.

## Murs qui entrent les uns dans les autres (9 novembre 2026)

Journal 148. Le joueur ne voit plus de bande tachée qui clignote à côté du disjoncteur du bunker (de chaque côté de la porte vers le couloir droit), ni sous les portes et aux angles des murs.

| Problème | Cause | Correction (automatique à la construction) |
|---|---|---|
| Bande de 15 cm qui clignote près des portes du bunker | les murs du couloir droit traversent le mur est du bunker : leur face d'about est dans le plan du papier peint | `MursSuperposes.cs` retire la face recouverte |
| Seuils, angles des murs, plinthes, lambris, corniches | deux planchers sous la porte, murs d'angle qui se recouvrent | idem |

Règle : pour la **structure fixe** seulement (noms contenant `Wall`, `Floor`, `Ceiling`, `Trim`, `Cornice`, `Wainscot`, `Frame`, `Backsplash`, sauf `_LOD`, `Exterior`, `Apoc_`), un triangle aligné sur les axes **entièrement recouvert** par une face d'un **autre** objet, dans le même plan (à 2 mm près) et tourné du même côté, est retiré. Si deux faces identiques se recouvrent, une seule part. La surface visible ne change pas, seuls les doublons disparaissent. Les objets qu'on peut déplacer ou prendre ne sont jamais touchés (ils laisseraient un trou en bougeant).

Résultat : 224 triangles retirés sur 39 éléments ; copies des maillages dans `Assets/Generated/Recouvrements/` (le FBX n'est pas modifié). Appelé par `RoomBuilder` avant la création des collisions.

**Testé** : captures dans l'éditeur avant/après (mur du disjoncteur), jonctions du couloir, du stockage, de la cuisine et de la porte du couloir sans trou. **Non testé** au casque. **Limites** : restent quelques carrés de 2 à 3 cm aux angles de plinthes et de corniches (recouvrement partiel, même matériau) ; le bureau de commande chevauche le bureau de surveillance (mobilier, non traité).

## Mettre à jour la carte

1. Garder les **noms** des objets utilisés par le jeu (`Bunker_PlankSlot_*`, `Plank_*`, `CCTV_Screen_0X_*`, `Bunker_PowerBox_East`, `Generator_Switch`…).
2. Exporter : `Blender -b carte.blend --python Tools/blender/export_map.py` (FBX, matériaux, textures, lumières, exposition ; les matériaux procéduraux du jardin sont cuits en textures).
   Images non empaquetées : ajouter `SAE_TEXTURES=<dossier des images>` et `SAE_FALLBACK_BLEND=<ancien .blend>` devant la commande.
3. Unity : **SAE501 → Salle → 1 - Importer la carte**, puis **SAE501 → Build VR Scene**, puis **SAE501 → Cuire l'éclairage (lightmaps)**.

## Fichiers

| Fichier | Rôle |
|---|---|
| `Tools/blender/export_map.py` | Export Blender → Unity |
| `Tools/blender/make_hedge_texture.py`, `Tools/blender/textures/` | Texture répétable de la haie et des sapins |
| `Assets/Room/` | Carte importée (FBX, matériaux, textures, `map_meta.json`) |
| `Assets/Editor/RoomImport.cs` / `RoomBuilder.cs` / `NavBuilder.cs` | Import, construction de la scène, NavMesh |
| `Assets/Editor/MursSuperposes.cs` | Faces de murs superposées retirées (z-fighting) |

## Objets retirés (9 novembre 2026)

À la demande de Rahim (journal 136) : le tabouret haut près du poêle (`Bunker_Stove_Stool_01`) et la desserte verte sous la fenêtre sud-est (`Bunker_ToolCart`, avec sa marmite `Bunker_Stove_Pot`) sont retirés par `RoomBuilder` (liste des objets supprimés à l'import). NavMesh et éclairage recuits ; le passage des zombies par la fenêtre sud-est n'est plus gêné.

## Trous du toit (bord cassé)

![Trou du toit au-dessus de l'établi : bord de béton cassé](images/trou_toit.jpg)

**Ce que voit le joueur** : les deux trous du toit du bunker (au-dessus des lits et de l'établi) ne sont plus des carrés nets. L'ouverture est irrégulière, avec une arête de béton ébréchée, l'enduit tombé autour, une auréole noircie sous le plafond et quelques gravats au sol. Les lianes qui pendaient du trou (prises pour des tiges) sont retirées.

**Comment ça marche** : `Assets/Editor/TrousToit.cs`, appelé par `RoomBuilder` après les collisions (le FBX n'est pas modifié).

| Élément | Règle | Valeurs |
|---|---|---|
| Lianes | Triangles de `Apoc_Vines_And_Moss` à plus de 1 m du sol, sous un trou (carré + 25 cm) : retirés | taches de mousse au sol gardées |
| Bord cassé | Remplit les coins du carré de 1,2 m ; rayon de l'ouverture = bosses (2, 3, 5 par tour) + dents au hasard | ouverture ~0,9 à 1,15 m (rayon de base 95 % du demi-côté, minimum 75 %) ; épaisseur de la dalle (2,697 à 2,797 m) |
| Caisse de la radio | Le bord reste à au moins 36 cm du point de chute | `CrateClear` |
| Auréole | Anneau transparent 4 mm sous le plafond, texture de bruit (suie) | opaque près du bord, nulle à 15-45 cm |
| Gravats | 9 éclats (8 triangles) par trou, posés seulement sur le sol | 4 à 18 cm |
| Poussière | Zone d'émission réduite pour rester dans l'ouverture | 0,75 x 0,75 m |

Coût : ~800 triangles de bord et ~330 d'auréole par trou, 1 matériau opaque (`Beton_Casse`) et 1 transparent (`Aureole_Suie`). **Aucune collision** : NavMesh, zombies du toit et caisse ne changent pas. Fichiers générés : `Assets/Generated/TrousToit`.

**Testé** : captures dans l'éditeur avant/après, jeu de la caisse et lancer de boîte sur sa descente, liens NavMesh et poussière des deux trous présents. **Non testé** : chute réelle d'un zombie ou d'une caisse en mode Play, rendu au casque.

## Portail du jardin (fer forgé vieilli)

![Portail de sortie du jardin](images/portail_fer.jpg)

**Ce que voit le joueur** : le portail de sortie du jardin n'est plus un noir uni. C'est du fer forgé peint en noir, satiné, avec des éclats de peinture rouillés, des coulures de rouille sous les éclats, et de la terre et de la mousse au pied.

**Comment ça marche**

| Étape | Fichier | Détail |
|---|---|---|
| Textures | `Tools/textures/generer_portail.py` | Albedo, normal, métal/lissé 1024 à partir de `rust_coarse_01` (Poly Haven, CC0) ; usure qui dépend de la hauteur (plus de rouille sous 55 cm) |
| UV et matériau | `Assets/Editor/PortailFer.cs` (appelé par `RoomBuilder`) | UV refaites par projection sur les faces : u = 1 m de largeur, v = hauteur du battant (2,9 m) ; matériau `Portail_Fer` (URP/Lit) |
| Quest | `TexturesUsure` (réglages d'import) | ASTC 6x6, mipmaps, 1024 max |

Coût : même nombre de triangles, un matériau de plus. Le cadenas garde son matériau.

**Testé** : captures dans l'éditeur. **Non testé** au casque. Pour régénérer : `python3 -I Tools/textures/generer_portail.py ~/Downloads/polyhaven_textures_v2 Assets/Room/Textures/Usure` puis **SAE501 → Build VR Scene**.

## Feuillage hors de la cabane du jardin (journal 220, issue #167)

Deux arbres (`Garden_RealTree_07`, `Garden_RealTree_08`, avec leurs LOD1) et un bout de la haie (`Garden_HighHedges_Boundary`) entraient dans la cabane : de l'intérieur, les feuilles traversaient le mur, le cadre de la fenêtre et l'étagère. `Assets/Editor/FeuillageCabane.cs` retire les triangles de végétation dans le volume de la cabane (+ 5 cm), sur des copies des maillages (`Assets/Generated/Feuillage`) ; appelé par `RoomBuilder` après les LOD et par le menu **SAE501 → Scène → Feuillage hors de la cabane**. Vérifié par captures avant / après dans l'éditeur ; pas testé au casque.
