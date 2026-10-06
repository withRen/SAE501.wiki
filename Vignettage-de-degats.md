# Vignettage de dégâts

Quand le joueur se fait toucher par un zombie, les **bords de sa vue virent au rouge sang**, façon *Call of Duty*. Plus il lui reste peu de vie, plus le rouge avance vers le centre. Cette page explique comment ça marche et comment le régler.

> État : testé dans l'éditeur Unity (captures à 4, 3, 2 et 1 PV et au moment d'un coup). **Pas encore testé dans le casque** (rendu stéréo, confort du flash).

## Ce que voit le joueur

| Situation | Effet |
|---|---|
| Vie pleine | Rien |
| Il perd de la vie | Un rouge sombre apparaît sur les bords, aux contours irréguliers (comme du sang). Plus il perd de vie, plus le rouge est épais et avance vers le centre |
| Un zombie le touche | **Flash** rouge plus fort, qui retombe en moins d'une seconde |
| Il reste **25 % de vie ou moins** | Le rouge **bat comme un cœur** (double battement) |
| Il récupère de la vie | Le rouge **s'estompe doucement** |
| Il meurt | Fondu au noir et « VOUS ÊTES MORT » (`GameOverUI`), puis la scène redémarre |

## Comment ça marche

1. **`PlayerHealth`** (sur le rig du joueur) tient la vie : 100 PV (= 100 %). Quand un zombie frappe, il appelle `TakeDamageFraction(...)` ; `PlayerHealth` déclenche les événements `Damaged` (dégâts subis) et `Changed` (vie actuelle, vie max).
2. **`HealthVignette`** écoute ces événements. À chaque image, il calcule une **intensité** :
   - selon la **part de vie perdue** (tableau `intensityByHpLost`, interpolé entre 0 % et 100 % de vie perdue) ;
   - plus un **flash** à chaque coup (`hitFlash`, qui décroît à `flashDecay`) ;
   - multipliée par un **battement** quand la vie est à 25 % ou moins (`heartbeatHz`).
   L'intensité est lissée (`smooth`) pour éviter les à-coups.
3. **Le shader `SAE501/DamageVignette`** dessine l'effet. Un quad est collé à la caméra (la tête du joueur), mais le shader l'étire sur **tout l'écran** peu importe sa position, et le dessine **par-dessus tout** (`ZTest Always`). Il est compatible casque (stéréo instanciée).
   - Le rouge dépend de la distance au centre de l'écran, avec un **bruit** selon l'angle pour que les bords soient irréguliers.
   - `_Inner` (où commence le rouge) et `_Width` (largeur du dégradé) changent avec l'intensité : le rouge avance vers le centre quand la vie baisse.

## Fichiers

| Fichier | Rôle |
|---|---|
| `Assets/Scripts/PlayerHealth.cs` | Vie du joueur, dégâts, régénération, événements |
| `Assets/Scripts/HealthVignette.cs` | Calcule l'intensité (vie perdue, flash, battement) et pilote le matériau |
| `Assets/Shaders/DamageVignette.shader` | Dessin plein écran du rouge irrégulier |
| `Assets/Generated/DamageVignette.mat` | Matériau (créé par `RoomBuilder.BuildHealthUI`) |
| `Assets/Scripts/GameOverUI.cs` | Écran de mort |

## Réglages (composant `HealthVignette`)

| Champ | Effet | Valeur actuelle |
|---|---|---|
| `color` | Couleur du rouge | (0,55 ; 0 ; 0) |
| `intensityByHpLost` | Intensité à 0 %, 33 %, 67 %, 100 % de vie perdue | 0 ; 0,5 ; 0,75 ; 0,95 |
| `smooth` | Vitesse de transition | 5 |
| `hitFlash` | Pic ajouté à chaque coup | 0,6 |
| `flashDecay` | Vitesse de retombée du flash | 1,4 par seconde |
| `heartbeatHz` | Rythme du battement | 1,3 Hz |

## Bon à savoir

- La **première fois** que l'effet s'affiche, le shader peut se compiler : un écran **magenta** d'une image est possible (vu dans l'éditeur). À surveiller dans le casque.
- Le script d'origine est de **LeCapet** (branche `UI-Hugo`) ; il a été **réécrit** pour utiliser le shader plein écran, l'ancien dégradé étant quasi invisible.
- Les dégâts infligés dépendent du niveau du zombie : voir [Zombies](Zombies).
