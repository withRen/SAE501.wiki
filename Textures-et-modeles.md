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

## Textures et modèles de la carte

La carte ([Carte](Carte)) utilise des textures et des modèles de [Poly Haven](https://polyhaven.com) (CC0), par exemple : `dark_wooden_planks`, `distressed_painted_planks` (aussi la base des [Portes](Portes)), `decrepit_wallpaper`, `grey_plaster`, `worn_plaster_wall`, `old_wood_floor`, `raw_plank_wall`, `metal_plate`, `rock_moss_set_01`, `boulder_01`, `island_tree_02`, `dead_tree_trunk`, `Lantern_01`, `wine_barrel_01`, `wooden_crate_01`, `vintage_oil_lamp`, `wall_clock`. Fichiers dans `Assets/Room/Textures/` ; chaque nom se retrouve sur `https://polyhaven.com/a/<nom>`.
