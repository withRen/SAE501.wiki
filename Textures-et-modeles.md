# Textures et modèles

Les modèles et textures qui ne viennent pas de l'équipe, avec leur source, leur auteur et leur licence. Toutes les ressources listées ici sont **CC0** (domaine public) : usage libre, y compris commercial, sans obligation de citer l'auteur (on le cite quand même).

## Clé de la cabane

| | Modèle | Texture |
|---|---|---|
| Nom | « Key » (clé simple à anneau) | rusty_metal_04 (fer rouillé) |
| Auteur | Quaternius | Amal Kumar (Poly Haven) |
| Source | [poly.pizza/m/y3bSVdIjTh](https://poly.pizza/m/y3bSVdIjTh) | [polyhaven.com/a/rusty_metal_04](https://polyhaven.com/a/rusty_metal_04) |
| Licence | CC0 1.0 | CC0 1.0 |
| Poids | 284 triangles | 3 images de 512 px (couleur, normale, métal + lissage) |
| Fichiers | `Assets/Cle/Cle_Fer.fbx` | `Assets/Cle/cle_fer_*.jpg/png` |

![Clé en fer sur le buffet de la cabane](images/cle_fer.png)

**Ce que voit le joueur** : sur le buffet de la cabane du jardin, une vieille clé en fer rouillé de 12 cm, du même aspect que le reste de la carte (textures Poly Haven). Elle ne brille pas : comme tous les objets qu'on peut prendre, elle est repérée par le [liseré](Contour-des-objets). Elle se prend en main comme avant.

**Comment c'est fait**

1. `Tools/blender/prep_key.py` (Blender en ligne de commande) ouvre le `.glb` de Poly Pizza, met la clé à plat, la centre, la met à la longueur voulue, crée des UV en projection cubique (le modèle n'en avait pas) et exporte le `.fbx`.
2. Les textures Poly Haven 1K sont réduites à 512 px. La carte ARM donne le métal (canal bleu, multiplié par 0,4) et la rugosité (canal vert, inversée en lissage), rangés dans une seule image comme l'attend URP Lit.
3. À la reconstruction de la scène, `RoomBuilder.UseIronKey` remplace le maillage et le matériau de `Cle_Jardin` (l'objet `Garden_Hidden_Key` du fichier Blender). Le collider, le poids (50 g) et la prise sont calculés comme avant à partir du nouveau maillage.

Commande pour refaire le modèle :

```
Blender -b --factory-startup --python Tools/blender/prep_key.py -- quaternius_key_simple.glb Assets/Cle/Cle_Fer.fbx 0.12
```

**Historique** : une première version utilisait une clé ornée dorée et lumineuse (Quaternius, [poly.pizza/m/bg6e1lfNsO](https://poly.pizza/m/bg6e1lfNsO), et Metal048C d'[ambientCG](https://ambientcg.com/view?id=Metal048C), CC0). Elle a été écartée parce qu'elle était trop dorée et trop « fantasy » pour la carte.

**Testé** : reconstruction de MainScene, éclairage recuit, capture dans l'éditeur. **Non testé** : au casque (lisibilité de la clé de près).

**Limites** : la scène ne renvoie aucun reflet d'environnement (choix de l'[Éclairage](Eclairage)). Le métal est donc atténué dans la texture, sinon la clé paraîtrait noire.

## Lampe torche

La lampe de la ceinture était faite de deux cylindres. Elle est remplacée par une vraie lampe usée.

| | |
|---|---|
| Nom | « Small Plastic Torch » (lampe en plastique jaune, avec dragonne) |
| Auteur | Abiyyu Panggalih (Poly Haven) |
| Source | [polyhaven.com/a/small_plastic_torch](https://polyhaven.com/a/small_plastic_torch) |
| Licence | CC0 1.0 |
| Poids | 13 252 triangles à l'origine, **6 000** dans le jeu (allégée pour le Quest) ; textures 1k |
| Fichiers | `Assets/Lampe/Lampe_Torche.fbx`, `Assets/Lampe/Lampe_Torche_*.jpg/png` |

![Lampe torche allumée au-dessus de l'établi](images/lampe_torche.png)

**Comment c'est fait**

1. `Tools/blender/prep_torch.py` ouvre le glTF 1k, met la longueur sur un axe, verre d'un côté, origine au milieu, et allège le maillage (Decimate) avant l'export `.fbx`. Deux matériaux : le corps (textures Poly Haven) et le verre (`Lampe_Torche_Verre`).
2. `RoomBuilder.MakeFlashlight` tourne le modèle pour que le verre éclaire vers l'avant (+Z) et que la dragonne pende sous la lampe, puis cale le faisceau (spot) sur le centre du verre, le port de la pile à l'arrière, et la prise de la main sur le manche, derrière la tête. Le collider entoure le corps sans la dragonne.
3. Rien ne change pour le jeu : allumer à la gâchette, recharger avec une [pile](#piles-de-la-lampe-torche), ranger à la [ceinture](Ceinture).

```
Blender -b -P Tools/blender/prep_torch.py -- small_plastic_torch_1k.gltf Assets/Lampe/Lampe_Torche.fbx
```

**Écartés** : le paquet « Electric Torch » de l'Asset Store (il doit être téléchargé depuis le compte Unity du propriétaire) ; Vintage Flashlight, Signal Flashlight et Plastic Torch 6V de Poly Haven (trop gros pour une lampe tenue à une main).

**Testé** : reconstruction, éclairage recuit, captures dans l'éditeur. **Non testé** : au casque (prise en main, sens du faisceau, sens du faisceau). La charge s'affiche à l'[inspection](Inspection-des-objets).

## Bouteilles du décor (bunker, cuisine, stockage)

Les 6 bouteilles vertes du fichier de la carte (84 triangles, couchées) ont été remplacées par deux objets en plastique usés.

| | Bidon de javel | Flacon de nettoyant |
|---|---|---|
| Nom | « Bleach Bottle » | « Multi Cleaner Bottle » |
| Auteur | James Ray Cock (Poly Haven) | James Ray Cock (Poly Haven) |
| Source | [polyhaven.com/a/bleach_bottle](https://polyhaven.com/a/bleach_bottle) | [polyhaven.com/a/multi_cleaner_bottle](https://polyhaven.com/a/multi_cleaner_bottle) |
| Licence | CC0 1.0 | CC0 1.0 |
| Poids | 4 052 triangles, 29 cm de haut | 6 792 triangles, 23 cm de haut |
| Fichiers | `Assets/Decor/Bidon_Javel.fbx`, `Bidon_Javel_*.jpg/png` | `Assets/Decor/Flacon_Nettoyant.fbx`, `Flacon_Nettoyant_*.jpg/png` |

![Établi du bunker : flacon de nettoyant et pile](images/etabli_bidon_pile.png)

**Comment c'est fait**

1. Téléchargement du glTF 1k sur Poly Haven (modèle + couleur, normale, ARM).
2. `Tools/blender/prep_prop.py` réunit le modèle en un seul maillage, le met debout, place l'origine au centre du fond, garde la taille réelle et les UV d'origine, et exporte le `.fbx`.
3. La carte ARM devient une image métal (canal bleu) + lissage (vert inversé), comme pour la clé.
4. À la reconstruction, `RoomBuilder.ReplaceLowPolyBottles` remplace chaque bouteille (matériau `BottleGlass` du fichier) : posée debout au même endroit et sur le même support, en alternant les deux modèles. La place au-dessus a été vérifiée (au moins 59 cm).

```
Blender -b -P Tools/blender/prep_prop.py -- bleach_bottle_1k.gltf Assets/Decor/Bidon_Javel.fbx
```

## Piles de la lampe torche

Les piles étaient deux cubes verts. Aucune pile libre de droits en haute définition n'a été trouvée (Poly Haven n'en propose pas) : la pile a été **créée** pour le projet.

| | |
|---|---|
| Objet | Pile ronde type D, 34 x 61 mm, pôle + avec téton, chanfreins |
| Maillage | 560 triangles, fait par code (`RoomBuilder.BatteryMesh`, enregistré dans `Assets/Generated/Pile_D.asset`) |
| Texture | Étiquette militaire vert olive « BA-30 · pile alcaline 1,5 V · type D », bandes d'acier aux deux bouts, crasse et rayures ; dessinée par `Tools/make_battery_texture.py` (Pillow) |
| Fichiers | `Assets/Pile/pile_couleur.png`, `Assets/Pile/pile_metal_lissage.png` |
| Licence | Créée pour le projet (aucune ressource extérieure) |

![Pile BA-30 sur l'établi](images/pile_ba30.png)

Le jeu ne change pas : on prend la pile, on l'approche du port de la lampe ([Mains et prise des objets](Mains-et-prise-des-objets)). Le collider est une capsule de la taille de la pile.

**Testé** : reconstruction de MainScene, éclairage recuit, captures dans l'éditeur. **Non testé** : au casque (lisibilité de l'étiquette de près).

## Textures et modèles de la carte

La carte ([Carte](Carte)) utilise des textures et des modèles de [Poly Haven](https://polyhaven.com) (CC0), par exemple : `dark_wooden_planks`, `distressed_painted_planks` (aussi la base des [Portes](Portes)), `decrepit_wallpaper`, `grey_plaster`, `worn_plaster_wall`, `old_wood_floor`, `raw_plank_wall`, `metal_plate`, `rock_moss_set_01`, `boulder_01`, `island_tree_02`, `dead_tree_trunk`, `Lantern_01`, `wine_barrel_01`, `wooden_crate_01`, `vintage_oil_lamp`, `wall_clock`. Fichiers dans `Assets/Room/Textures/` ; chaque nom se retrouve sur `https://polyhaven.com/a/<nom>`.
