# Mains et prise des objets

Le joueur attrape les objets **avec la main, à portée de main** : il n'y a plus de rayon qui attrape de loin. Même configuration que le projet de cours « My project ».

> État : testé dans l'éditeur Unity (prise simulée du pistolet et de la lampe : position et orientation dans la main mesurées). **Pas encore testé dans le casque.**

## Ce qui a changé

| Avant (Starter Assets XRI) | Maintenant (comme « My project ») |
|---|---|
| `Near-Far Interactor` : un **rayon** attrape les objets de loin, l'objet reste **à distance** devant la main | **`XRDirectInteractor`** : on attrape seulement ce que la main **touche** (sphère de 15 cm) |
| Le **joystick droit** approche / éloigne / tourne l'objet tenu | Le joystick ne touche plus aux objets (il sert seulement à tourner / se téléporter) |
| Le pistolet pouvait être tenu de travers, loin de la main | Pistolet, lampe torche, marteau, chargeur : **placés instantanément et toujours de la même façon** dans la main |

## Réglages de la main (repris de « My project »)

| Élément | Valeur |
|---|---|
| Sphère de détection | rayon **0,15 m**, centrée sur la main (±0,02 ; −0,12 ; 0,03) |
| Point d'accroche | **au centre du poing fermé** : (±0,015 ; −0,135 ; 0,025) par rapport à la manette (côté droit / gauche). La valeur de My project (−0,07) laissait la crosse flotter au-dessus du poing : notre modèle de main est 10 cm sous la manette |
| Boutons | **grip** = attraper / lâcher, **gâchette** = utiliser (tirer, allumer la lampe) |
| Rayon Near-Far | désactivé |
| Rayon de téléportation | gardé (il ne peut rien attraper) |
| Rotation (joystick droit) | **fluide** (et non par crans). ⚠️ Le document de la SAÉ recommande la rotation par crans pour le confort : réglage `SmoothTurn` dans `SetupVRScene.cs` |

## Comment chaque objet se met dans la main

| Objet | Prise | Détail |
|---|---|---|
| Pistolet | **Fixe** | La poignée dans la paume, le canon dans l'axe de la main |
| Lampe torche | **Fixe** | Le corps dans la paume, le faisceau dans l'axe de la main |
| Marteau | **Fixe** | Le manche dans la main, la tête vers le haut |
| Chargeur | **Fixe** | Tenu par son milieu |
| Planches, piles | **Là où la main les touche** (accroche dynamique) | Pas de saut : on peut prendre une planche par un bout |

Mesure dans l'éditeur : une fois saisis, le pistolet et la lampe sont **dans le poing** (la crosse entre les doigts et la paume) et **alignés** avec la manette (0°).

**Objets lâchés** : tous les objets attrapables ont une détection de collision **continue**. Avant, la lampe torche (petite et fine) lâchée de haut pouvait traverser le sol et tomber sans fin ; vérifié : lampe, pile et chargeur lâchés de 2,6 m restent au sol.

## Conséquences pour le jeu

- Les **écrans de surveillance**, l'**interrupteur du générateur** et la **zone de maintien des planches** se sélectionnent maintenant **en les touchant** (il faut s'approcher).
- Le **plein écran d'une caméra** a été rapproché (50 cm au lieu de 75, même taille apparente) pour pouvoir le toucher et le fermer.

## Fichiers

| Fichier | Rôle |
|---|---|
| `Assets/Editor/SetupVRScene.cs` | `UseDirectInteractor` : désactive le Near-Far, ajoute l'interacteur direct sur chaque manette |
| `Assets/Editor/RoomBuilder.cs` | Points d'accroche des objets (`MakePistol`, `MakeFlashlight`, `BuildHammer`, `MakeMagazine`), accroche dynamique des planches et piles |
