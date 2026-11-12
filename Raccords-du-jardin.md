# Raccords du jardin

Retouches visuelles du jardin demandées par Rahim le 12 novembre 2026 (issue [#170](https://github.com/withRen/SAE501/issues/170), journal des prompts, entrée 227). Quatre défauts : l'écorce des arbres trop grande, la haie qui traverse les piliers du portail, l'étagère de la cabane qui rentre dans le mur à côté de la fenêtre, et le rebord des tonneaux en petits blocs (entrée 228). Voir aussi [Carte](Carte).

Captures prises dans l'éditeur, avec une lampe ajoutée le temps de la photo (la scène est de nuit). À gauche avant, à droite après.

## Ce que voit le joueur

### Écorce des arbres

![Tronc avant / après](images/raccords/arbre_avant_apres.jpg)

L'écorce a maintenant la bonne taille et le bon motif sur tous les arbres du jardin et de la forêt.

**Cause** : la texture n'était pas trop grande, c'était la mauvaise. L'arbre est passé de l'olivier au jacaranda (entrée 175) en remplaçant le fichier FBX sans reconstruire la scène. Dans le nouveau fichier, les sous-maillages sont dans l'ordre feuilles, rameaux, tronc ; les arbres de la scène gardaient l'ordre de l'olivier (feuilles, tronc, rameaux). Le tronc recevait donc la texture des rameaux, prévue pour des brindilles : une seule tuile pour environ 3 m d'écorce.

### Portail du jardin

![Portail vu de la route, avant / après](images/raccords/portail_avant_apres.jpg)
![Pilier vu du jardin, avant / après](images/raccords/portail_jardin_avant_apres.jpg)

Les piliers en brique sont dégagés : la haie s'arrête contre eux au lieu de les traverser et de déborder dans le passage.

### Cabane : à droite de la fenêtre

![Étagère avant / après](images/raccords/etagere_avant_apres.jpg)

L'étagère est posée contre le lambris au lieu d'entrer dans le mur (le mur coupait son montant).

### Tonneaux

![Tonneau avant / après](images/raccords/tonneau_avant_apres.jpg)

Le rebord du tonneau est lisse au lieu de ressembler à une suite de petits carrés (même chose sur les fûts et poêles de la carte). L'export de la carte simplifie chaque objet à 6 000 triangles : le haut de chaque douelle était resté un bloc à arêtes vives.

### Cabane : faces confondues et haie dans le mur

![Appui de fenêtre avant / après](images/raccords/fenetre_appui_avant_apres.jpg)
![Montant de porte avant / après](images/raccords/porte_montant_avant_apres.jpg)
![Haie contre le mur du fond avant / après](images/raccords/haie_cabane_avant_apres.jpg)

L'appui, les tableaux de la fenêtre et les montants de la porte ne scintillent plus en dents de scie : le cadre en bois et le mur avaient des faces exactement au même endroit (le lambris aussi, au bord de la porte). La haie du fond ne traverse plus le mur arrière de la cabane et la touche sans laisser de vide (entrée 229).

### Façade de la cuisine

![Façade de la cuisine avant / après](images/raccords/cuisine_avant_apres.jpg)

La haie ne pousse plus dans le bac à droite de la porte, ses boules rondes viennent contre le coin du mur de la cuisine (plus de jour vers l'extérieur, entrée 231), et ses coupes près du mur en brique de la salle du générateur sont rentrées dans le mur (entrée 230).

## Comment ça marche

Script `Assets/Editor/RaccordsJardin.cs`, appelé par `RoomBuilder` juste après [`FeuillageCabane`](Carte) (#167), et disponible dans le menu **SAE501 → Scène → Raccords du jardin (arbres, portail, étagère)** pour la scène ouverte (sans reconstruction). Il ne fait rien s'il n'y a plus rien à corriger : on peut le relancer.

| Étape | Ce qui est fait | Valeurs |
|---|---|---|
| Arbres | Tout rendu qui porte les 3 matériaux `island_tree_02_leaves`, `island_tree_02_branches`, `island_tree_02` les reçoit dans l'ordre feuilles, rameaux, tronc (ordre de `Arbre_Quest.fbx`) | 86 rendus (LOD0, LOD1, copies sans cabane) remis en ordre |
| Portail | Piliers = morceaux de `Garden_Gate_Pillars` de plus de 2 m de haut. Chaque boule de `Garden_HighHedges_Boundary` (morceau de moins de 4,5 m de diagonale) qui touche un pilier et dépasse vers le passage est **déplacée** (pas déformée) pour s'arrêter au milieu du pilier | 6 boules reculées de 0,33 à 0,72 m ; collider de la haie mis à jour |
| Étagère | Face du mur est trouvée par un rayon sur le collider `Garden_Cabin_Walls` ; l'étagère est ramenée à 4 cm de cette face (3 cm de lambris + 1 cm de jeu). Le buffet voisin recule s'il la chevauche | étagère −11 cm, buffet −12 cm en X ; la lanterne et la clé restent sur le buffet |
| Cabane | `Garden_Cabin_WindowSash` (cadres de fenêtre et de porte) resserré de 4 mm vers le centre de chaque morceau, `Garden_Cabin_Wainscot` de 3 mm : plus aucune face au même endroit que le mur. Boules de haie qui entrent dans un mur de la cabane reculées (sens le plus court) pour s'arrêter 2 cm dans l'épaisseur du mur ; haie recalculée depuis le FBX puis rognée à l'intérieur | 5 boules reculées, 2 maillages resserrés |
| Cuisine | Boules de haie au-dessus d'un bac `Garden_Planter_*` reculées à l'horizontale (5 cm autour du bac) ; boules qui touchent le coin de `Wall_North` avancées de 45 cm vers le mur (partie dans le mur aplatie, rien dans la cuisine) ; boules coupées à moins de 20 cm de `Wall_GeneratorRoom_West` avancées dans le mur | 19 boules ou morceaux déplacés |
| Tonneaux | Tout objet dont le nom contient « Barrel » : normales lissées entre sommets confondus (2 mm) dont les faces font moins de 80° ; la forme ne change pas | 14 maillages (tonneaux de vin, fûts, poêles, LOD1) |

Le maillage de la haie est une copie (`Assets/Generated/Raccords/Garden_HighHedges_Boundary.asset`) ; le FBX de la carte n'est pas modifié.

## Fichiers

- `Assets/Editor/RaccordsJardin.cs` (nouveau)
- `Assets/Editor/RoomBuilder.cs` (appel après `FeuillageCabane`)
- `Assets/Generated/Raccords/Garden_HighHedges_Boundary.asset`
- `Assets/Scenes/MainScene.unity` (corrigée sur place, sans reconstruction)
- `docs/captures/nettoyage_carte/` (captures avant / après)

## Testé / pas testé

- Testé dans l'éditeur : captures avant / après des trois zones, relance du menu sans effet (rien ne bouge une deuxième fois).
- **Pas testé au casque.**
- Éclairage **non recuit** : l'étagère et le buffet ont bougé d'une dizaine de centimètres, l'ombre cuite sous eux peut être un peu décalée.

## Limites

- Vu d'en haut, le bord du toit reste pris dans le haut de la haie (plus haute que la cabane) : la reculer jusqu'au toit laisserait 40 cm de vide au pied du mur.
- Les autres boules de haie ne sont pas retouchées : seules celles qui touchent les piliers du portail le sont.
- La silhouette des tonneaux reste un polygone d'une trentaine de côtés : seul un modèle plus détaillé l'arrondirait vraiment.
- Le code de reconstruction des arbres (`JardinNature`) donnait déjà le bon ordre ; seul l'état de la scène était faux.
