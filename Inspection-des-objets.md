# Inspection des objets (balles, pile)

Les munitions du pistolet et la charge de la lampe ne s'affichent **que quand le joueur les regarde** : objet en main, penché sur le côté, approché du visage. Le reste du temps, rien ne s'affiche.

> État : testé dans l'éditeur Unity (test du geste, capture en mode Play). **Pas testé au casque** : les seuils du geste sont à régler au ressenti.

![Pistolet et lampe penchés près du visage](images/inspection.png)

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
| Distance objet – yeux | ≤ **50 cm** (`maxDistance`) |
| Objet devant le regard | dans un cône de **40°** (`maxViewAngle`) |
| Objet penché sur le côté (rotation autour de son axe avant) | ≥ **35°** (`minTilt`) |
| Pas en pause | `PauseMenu.Paused` faux |

Version PC : on ne peut pas pencher un objet à la souris, le panneau est donc visible dès que l'objet est en main.

## Fichiers

| Fichier | Rôle |
|---|---|
| `Assets/Scripts/InspectHud.cs` | Geste, panneau, texte, icônes (balle et carrés dessinés par code), clignotement |
| `Assets/Editor/RoomBuilder.cs` | Ajoute `InspectHud` au pistolet (`Kind.Ammo`) et à la lampe (`Kind.Battery`) ; ne crée plus l'ancien compteur ni la barre jaune |
| `Assets/Scripts/Pistol.cs`, `Flashlight.cs` | Fournissent les balles (`ammo`, `maxAmmo`) et la charge (`level`) |
| `Assets/Scripts/AmberMenuControls.cs` | Rappel sur la page COMMANDES |

## Testé / pas testé

- Testé : le geste sur des positions simulées (droit et près : rien ; penché et près : affiché ; penché mais à 80 cm : rien ; hors du regard : rien). Capture en mode Play : `8 / 12` avec la balle, pile à 3 barres dont la 3e clignote.
- **Pas testé au casque** : lisibilité à 30-40 cm, confort du geste, seuils. Si le panneau apparaît trop souvent en visant, monter `minTilt` ; s'il est difficile à faire apparaître, baisser `minTilt` ou monter `maxDistance`.

## Historique

- Avant : compteur `12/12` toujours visible sur la culasse quand le pistolet était en main ; barre jaune sur la lampe.
- Journal 118 (2026-10-22) : affichage à l'inspection.
