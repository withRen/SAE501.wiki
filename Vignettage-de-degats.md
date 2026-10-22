# Vignettage de dégâts

Quand le joueur se fait toucher par un zombie, les **bords de sa vue virent au rouge sang**, façon *Call of Duty*. Plus il lui reste peu de vie, plus le rouge avance vers le centre. Cette page explique comment ça marche et comment le régler.

> État : testé dans l'éditeur Unity (captures à 4, 3, 2 et 1 PV et au moment d'un coup ; arcs de direction en mode Play avec des coups simulés à gauche et derrière). **Pas encore testé dans le casque** (rendu stéréo, confort du flash, lisibilité des arcs dans chaque œil, vibrations, son spatialisé).

## Ce que voit le joueur

| Situation | Effet |
|---|---|
| Vie pleine | Rien |
| Il perd de la vie | Un rouge sombre apparaît sur les bords, aux contours irréguliers (comme du sang). Plus il perd de vie, plus le rouge est épais et avance vers le centre |
| Un zombie le touche | **Flash** rouge plus fort, qui retombe en moins d'une seconde |
| Un zombie le touche (son) | **Choc sourd** dans le corps + **griffure** entendue du côté du zombie |
| Un zombie le touche (manettes) | Les deux manettes vibrent, **plus fort du côté du zombie** |
| Un zombie le touche (direction) | **Arc rouge** autour du centre de la vue, du côté d'où vient le coup, et bord de l'écran plus rouge de ce côté (voir plus bas) |
| Il reste **25 % de vie ou moins** | Le rouge **bat comme un cœur** (double battement), et on **entend** le cœur battre |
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

## Retour de coup et direction

Ajouté le 22/10/2026 (journal 122) parce que les joueurs ne comprenaient pas toujours qu'ils étaient touchés, ni par qui.

![Coups venant de la gauche et de derrière](images/degats-direction.png)

| Élément | Règle | Valeur |
|---|---|---|
| Arc de direction | Autour du centre de la vue : **haut = devant, bas = derrière, gauche / droite = côtés**. Calculé à plat (cap du regard seulement), il **suit la rotation de la tête** : si on se tourne vers le zombie, l'arc remonte vers le haut | environ ±30°, à mi-chemin entre le centre et le bord |
| Bord rouge du côté du coup | Le bord de l'écran rougit du côté du zombie : visible en **vision périphérique** au casque, même si on ne regarde pas l'arc | 55 % d'opacité au maximum |
| Durée | Pleine intensité puis disparition | 0,6 s + 1,6 s (`indicatorHold`, `indicatorFade`) |
| Plusieurs zombies | 4 arcs en même temps au plus ; un même zombie (moins d'1 m d'écart) ravive son arc au lieu d'en créer un autre | 4 |
| Flash | Proportionnel aux dégâts du coup | ×0,8 (petit coup) à ×1,5 (35 % des PV ou plus) |
| Sons | Choc sourd non spatialisé + griffure jouée à 70 cm de la tête, dans la direction du zombie ; battement de cœur sous 25 % des PV | volumes 0,9 / 0,7 / 0,55 (`hurtVolume`, `swipeVolume`, `heartbeatVolume`) |
| Vibrations (`PlayerHealth`) | Manette du côté du zombie : force normale + 0,2 ; autre manette : jusqu'à moitié moins quand le zombie est pile sur le côté | force 0,8, 0,25 s (1 et 0,5 s si le coup tue) |

**Confort VR** : aucune secousse ni mouvement de caméra (contrainte de la SAÉ). Tout passe par l'image, le son et les vibrations.

**Comment** : le zombie appelle `TakeDamageFraction(fraction, sa position)`. `PlayerHealth` déclenche `DamagedFrom(dégâts, position)` et règle les vibrations. `HealthVignette` garde la position de chaque coup récent, recalcule chaque image sa direction dans le repère de la tête, et la passe au shader (`_Hits`, 4 vecteurs : direction x/y + intensité). Les sons sont générés par code (`ProcAudio.PlayerHurt`, `ClawSwipe`, `Heartbeat`) : aucun fichier audio. Le tir dans sa propre tête (`Kill`) n'a pas de direction.

**Version PC** : même caméra, même shader : l'arc et le bord rouge s'affichent pareil à l'écran (pas de vibrations sans manettes).

## Fichiers

| Fichier | Rôle |
|---|---|
| `Assets/Scripts/PlayerHealth.cs` | Vie du joueur, dégâts (avec position de l'attaquant), régénération, vibrations, événements |
| `Assets/Scripts/HealthVignette.cs` | Calcule l'intensité (vie perdue, flash, battement), les arcs de direction, joue les sons, pilote le matériau |
| `Assets/Shaders/DamageVignette.shader` | Dessin plein écran du rouge irrégulier + arcs et bord rouge de direction |
| `Assets/Scripts/ProcAudio.cs` | Sons générés : choc, griffure, cœur |
| `Assets/Scripts/Zombie.cs` | Transmet sa position à chaque coup (contact et à travers la barricade) |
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
- Au casque, chaque œil dessine l'arc autour du centre de **sa** image : les deux arcs peuvent être très légèrement décalés. À vérifier au casque.
- Les dégâts infligés dépendent du niveau du zombie : voir [Zombies](Zombies).
