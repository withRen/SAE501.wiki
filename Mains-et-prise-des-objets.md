# Mains et prise des objets

Le joueur attrape les objets **avec la main, à portée de main** : il n'y a plus de rayon qui attrape de loin. Même configuration que le projet de cours « My project ».

## Prise par clic (depuis le 5 octobre)

- **1 appui sur le grip = prendre, 2e appui = lâcher** : plus besoin de garder le bouton enfoncé (`ClickGrab`, mode bascule d'XRI).
- **Option « Prise (grip) » des [paramètres](Menus)** (20 octobre, au casque) : **UN CLIC** (ci-dessus, par défaut) ou **MAINTENIR** : on tient l'objet tant que le grip est enfoncé, on le lâche en relâchant (mode « StateChange » d'XRI, `GameSettings.HoldToGrab`). La gâchette ne change pas (tirer, allumer la lampe). Le tutoriel adapte la phrase de l'étape 1. Les boutons et écrans restent relâchés aussitôt dans les deux modes ; leviers et poignées de porte sont tenus comme les objets. En version PC, la prise reste par clic (touche E / clic droit) et l'option n'apparaît pas.
- Testé en mode Play (manette simulée sur une planche du râtelier) : UN CLIC → tenue après le 1er clic relâché, lâchée au 2e ; MAINTENIR → tenue grip enfoncé, lâchée au relâchement. Pas testé au casque.
- Boutons et écrans (écrans de surveillance, disjoncteur) sont relâchés aussitôt ; exceptions : l'interrupteur du générateur (tenu tant que la main est dessus) et les poignées de [porte](Portes) (tenues pendant qu'on tire).
- **Règles de prise** (`GrabGuard`, Al Amine, PR withRen/SAE501#86) : un objet ne s'attrape qu'à **20 cm** de la paume au plus ; l'autre main ne peut pas **voler** un objet tenu ; un holster de la ceinture n'aspire plus un objet tenu quand la main passe à côté (on le range en le lâchant près du holster). La « prise ferme » du pistolet de la PR a été retirée : elle remettait la main en mode « garder enfoncé ».
- Les objets interactifs ont un **contour** : voir [Contour des objets](Contour-des-objets).
- **Plus de prise de loin ni de 2 objets dans une main** (9 octobre) : le script des Starter Assets `ControllerInputActionManager` réactivait le rayon Near-Far à la fin d'un geste de téléportation (joystick poussé puis relâché). Chaque main avait alors deux interacteurs. Le Near-Far est maintenant **supprimé** de la scène.
- **Déplacement du joueur** (9 octobre) : seulement marcher (joystick gauche) et tourner (joystick droit). Escalade et « grab move » (déplacement en serrant le grip dans le vide) sont désactivés. Depuis le 20 octobre, saut (petit) et téléportation (option) sont revenus : voir [Déplacement](Deplacement). Capsule du joueur : rayon 0,2 m, marge 2 cm, marche 0,3 m. `PlayerFallGuard` : un joueur passé sous le sol est ramené à sa dernière position sûre (testé : 1,2 m sous le sol → remis au sol).
- **Jamais sous le sol** (`ItemSafety`, 9 octobre) : la main passe facilement sous le sol virtuel quand on pose un objet par terre. Au lâcher, un objet qui se trouve sous le sol ou le terrain est remis dessus ; un objet qui tombe de la carte revient à sa dernière position sûre. Testé dans l'éditeur (objet lâché à 40 cm sous le sol : remis sur le sol ; objet tombé à −6 m : remis en place).

> État : testé dans l'éditeur Unity (prise simulée du pistolet, de la lampe et de la hache, poing fermé : captures). Premier retour au casque le 22 octobre (armes décalées dans la main), corrigé ensuite ; la correction **n'a pas encore été vérifiée au casque**.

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
| Point d'accroche | **au centre du poing fermé** : (±0,03 ; −0,13 ; 0) par rapport à la manette (côté droit / gauche), mesuré sur le maillage du poing fermé. Avant (22 octobre) : (±0,015 ; −0,135 ; 0,025) ; au casque la crosse sortait sur le côté du poing (côté pouce) et en avant des doigts. La valeur de My project (−0,07) laissait la crosse flotter au-dessus du poing : notre modèle de main est 10 cm sous la manette |
| Boutons | **grip** = attraper / lâcher (par clic ou en maintenant, au choix), **gâchette** = utiliser (tirer, allumer la lampe) |
| Rayon Near-Far | désactivé |
| Rayon de téléportation | gardé (il ne peut rien attraper) |
| Rotation (joystick droit) | **fluide** par défaut ; « par à-coups » au choix dans les [paramètres](Menus) |

## Comment chaque objet se met dans la main

| Objet | Prise | Détail |
|---|---|---|
| Pistolet | **Fixe** | La poignée dans la paume, le canon dans l'axe de la main |
| Lampe torche | **Fixe** | Le corps dans la paume, le faisceau dans l'axe de la main |
| Marteau | **Fixe** | Le manche dans la main, la tête vers le haut |
| Hache, pied-de-biche | **Fixe** | Le manche dans la main, vers le bout, la lame (ou le crochet) vers le haut |
| Chargeur | **Fixe** | Tenu par son milieu |
| Planches, piles | **Là où la main les touche** (accroche dynamique) | Pas de saut : on peut prendre une planche par un bout |
| Clé de la cabane du jardin | Par son centre | Collider grossi (clé de 1,5 cm d'épaisseur) pour l'attraper sans viser au millimètre ; voir [Carte](Carte) |

Mesure dans l'éditeur : une fois saisis, le pistolet et la lampe sont **dans le poing** (la crosse entre les doigts et la paume) et **alignés** avec la manette (0°).

## Correction de la prise (22 octobre, journal 119)

Au casque, le pistolet et la hache étaient **décalés à côté du poing**. Deux causes :

1. Le point d'accroche de la main n'était pas au centre du poing : 1,5 cm trop vers le pouce et 2,5 cm trop en avant. Il a été mesuré sur le maillage du poing fermé et corrigé pour tous les objets (`SetupVRScene.UseDirectInteractor`).
2. Pour les outils pris dans la carte (hache, pied-de-biche, marteau), la prise était calée sur le **centre du maillage**. Comme le fer de la hache déborde d'un côté, ce centre était à **7,3 cm du manche** (3,1 cm pour le pied-de-biche). La prise suit maintenant le **vrai axe du manche**, mesuré sur une tranche du manche (`RoomBuilder.HandleAxis`).

![Pistolet tenu après correction (côté, arrière, dessus)](images/prise_pistolet.png)

![Hache tenue après correction](images/prise_hache.png)

Vérifié en mode Play avec une main simulée en poing fermé (captures). **Pas testé au casque.**

**Objets lâchés** : tous les objets attrapables ont une détection de collision **continue**. Avant, la lampe torche (petite et fine) lâchée de haut pouvait traverser le sol et tomber sans fin ; vérifié : lampe, pile et chargeur lâchés de 2,6 m restent au sol.

## Conséquences pour le jeu

- Les **écrans de surveillance**, l'**interrupteur du générateur** et la **zone de maintien des planches** se sélectionnent maintenant **en les touchant** (il faut s'approcher).
- Le **plein écran d'une caméra** a été rapproché (50 cm au lieu de 75, même taille apparente) pour pouvoir le toucher et le fermer.

## Fichiers

| Fichier | Rôle |
|---|---|
| `Assets/Scripts/ClickGrab.cs` / `GrabGuard.cs` / `ItemSafety.cs` | Prise par clic / règles de prise / objets jamais sous le sol |
| `Assets/Editor/SetupVRScene.cs` | `UseDirectInteractor` : désactive le Near-Far, ajoute l'interacteur direct sur chaque manette |
| `Assets/Editor/RoomBuilder.cs` | Points d'accroche des objets (`MakePistol`, `MakeFlashlight`, `BuildHammer`, `MakeMagazine`), accroche dynamique des planches et piles |
