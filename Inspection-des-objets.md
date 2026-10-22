# Inspection des objets (balles, pile)

Les munitions du pistolet et la charge de la lampe ne s'affichent **que quand le joueur les regarde** : objet en main, approché du visage et **tourné de côté, canon (ou faisceau) vers la gauche**, comme pour lire le flanc de l'arme. Le reste du temps, rien ne s'affiche.

> État : testé dans l'éditeur Unity (test du geste, capture en mode Play). **Pas testé au casque** : les seuils du geste sont à régler au ressenti.

![Pistolet et lampe près du visage (capture de test)](images/inspection.png)

## Ce que voit le joueur

| Objet | Affichage |
|---|---|
| Pistolet | `8 / 12` suivi d'une icône de balle. Blanc ; **orange** à 3 balles ou moins ; **rouge clignotant** à vide |
| Lampe torche | Icône de pile couchée avec **4 barres**. Barres pleines en ambre (la dernière en rouge orangé). La barre en cours **clignote** : doucement (0,5 Hz) quand elle vient de commencer, de plus en plus vite jusqu'à 4 Hz juste avant de s'éteindre. Barres vides à peine visibles ; contour rouge quand la pile est vide |

Le petit panneau flotte 3,5 cm au-dessus de l'objet, se tourne vers les yeux et apparaît en fondu.

## Le geste

Toutes les conditions en même temps :

| Règle | Valeur (`InspectHud`) |
|---|---|
| Objet tenu par une main (pas au holster, pas posé) | `BeltItem.InHand` |
| Distance objet – yeux | ≤ **60 cm** (`maxDistance`) |
| Objet devant le regard | dans un cône de **50°** (`maxViewAngle`) |
| Canon ou faisceau pointé vers la **gauche** du regard, vu de dessus (on peut le relever ou le baisser jusqu'à ~60°) | à **60°** près (`maxLeftAngle`) |
| Une fois affiché | seuils élargis de **25 %** (`hysteresis`) et panneau gardé **0,35 s** après la perte du geste (`linger`) : pas de clignotement à la limite |
| Pas en pause | `PauseMenu.Paused` faux |

Version PC : on ne peut pas tourner un objet de côté à la souris, le panneau est donc visible dès que l'objet est en main.

## Fichiers

| Fichier | Rôle |
|---|---|
| `Assets/Scripts/InspectHud.cs` | Geste, panneau, texte, icônes (balle et carrés dessinés par code), clignotement |
| `Assets/Editor/RoomBuilder.cs` | Ajoute `InspectHud` au pistolet (`Kind.Ammo`) et à la lampe (`Kind.Battery`) ; ne crée plus l'ancien compteur ni la barre jaune |
| `Assets/Scripts/Pistol.cs`, `Flashlight.cs` | Fournissent les balles (`ammo`, `maxAmmo`) et la charge (`level`) |
| `Assets/Scripts/AmberMenuControls.cs` | Rappel sur la page COMMANDES |

## Testé / pas testé

- Testé : le geste sur des positions simulées (visée vers l'avant : rien ; canon à gauche : affiché, aussi un peu relevé ; canon à droite : rien ; roulé sur son axe : rien ; à 80 cm : rien). Capture en mode Play : `8 / 12` avec la balle, pile à 3 barres dont la 3e clignote.
- **Pas testé au casque** : lisibilité à 30-40 cm, confort du geste, seuils. S'il apparaît sans le vouloir, baisser `maxLeftAngle` ; s'il est difficile à faire apparaître, monter `maxLeftAngle` ou `maxDistance`.

## Historique

- Avant : compteur `12/12` toujours visible sur la culasse quand le pistolet était en main ; barre jaune sur la lampe.
- Journal 119 (2026-10-22) : au casque « un poil capricieux » → seuils assouplis (60 cm, 50°, 60°), marge une fois affiché et maintien 0,35 s.
- Journal 118 (2026-10-22) : affichage à l'inspection ; d'abord en faisant rouler l'objet sur son axe (≥ 35°), puis, à la demande, canon / faisceau tourné vers la gauche.
