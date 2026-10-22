# Textures et modèles

Les modèles et textures qui ne viennent pas de l'équipe, avec leur source, leur auteur et leur licence. Toutes les ressources listées ici sont **CC0** (domaine public) : usage libre, y compris commercial, sans obligation de citer l'auteur (on le cite quand même).

## Clé de la cabane

| | Modèle | Texture |
|---|---|---|
| Nom | « Key » (clé ancienne à anneau ouvragé) | Metal048C (or impur, rugueux) |
| Auteur | Quaternius | ambientCG (Lennart Demes) |
| Source | [poly.pizza/m/bg6e1lfNsO](https://poly.pizza/m/bg6e1lfNsO) | [ambientcg.com/view?id=Metal048C](https://ambientcg.com/view?id=Metal048C) |
| Licence | CC0 1.0 | CC0 1.0 |
| Poids | 688 triangles | 3 images de 512 px (couleur, normale, métal + lissage) |
| Fichiers | `Assets/Cle/Cle_Ornee.fbx` | `Assets/Cle/cle_metal_*.jpg/png` |

![Clé ornée sur le buffet de la cabane](images/cle_ornee.png)

**Ce que voit le joueur** : sur le buffet de la cabane du jardin, une clé ancienne en or vieilli, à l'anneau ouvragé, qui luit faiblement. Elle se prend en main comme avant.

**Comment c'est fait**

1. `Tools/blender/prep_key.py` (Blender en ligne de commande) ouvre le `.glb` de Poly Pizza, met la clé à plat, la centre, la met à 16 cm de long (l'ancienne clé du fichier faisait 17 cm), crée des UV en projection cubique (le modèle n'en avait pas) et exporte `Cle_Ornee.fbx`.
2. Les textures ambientCG 1K sont réduites à 512 px ; la rugosité est inversée en lissage et rangée dans l'alpha de la carte métal (format attendu par URP Lit).
3. À la reconstruction de la scène, `RoomBuilder.UseOrnateKey` remplace le maillage et le matériau de `Cle_Jardin` (l'objet `Garden_Hidden_Key` du fichier Blender). La lueur dorée de l'ancienne clé est gardée (émission à travers la texture). Le collider, le poids (50 g) et la prise sont calculés comme avant à partir du nouveau maillage.

Commande pour refaire le modèle :

```
Blender -b --factory-startup --python Tools/blender/prep_key.py -- quaternius_key.glb Assets/Cle/Cle_Ornee.fbx 0.16
```

**Testé** : reconstruction de MainScene, éclairage recuit, capture dans l'éditeur. **Non testé** : au casque (lisibilité de la clé de près, reflets).

**Limites** : la scène ne renvoie aucun reflet d'environnement (choix de l'[Éclairage](Eclairage)), le métal paraît donc surtout par sa couleur et sa lueur, pas par des reflets.

## Textures et modèles de la carte

La carte ([Carte](Carte)) utilise des textures et des modèles de [Poly Haven](https://polyhaven.com) (CC0), par exemple : `dark_wooden_planks`, `distressed_painted_planks` (aussi la base des [Portes](Portes)), `decrepit_wallpaper`, `grey_plaster`, `worn_plaster_wall`, `old_wood_floor`, `raw_plank_wall`, `metal_plate`, `rock_moss_set_01`, `boulder_01`, `island_tree_02`, `dead_tree_trunk`, `Lantern_01`, `wine_barrel_01`, `wooden_crate_01`, `vintage_oil_lamp`, `wall_clock`. Fichiers dans `Assets/Room/Textures/` ; chaque nom se retrouve sur `https://polyhaven.com/a/<nom>`.
