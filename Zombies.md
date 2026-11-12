# Zombies

Les zombies arrivent par les deux couloirs (le gauche depuis le fond de la cuisine), par l'extérieur au sud du bunker (fenêtres) et, à partir du niveau 3, **par le toit** (2 trous), marchent jusqu'à une ouverture du bunker, **arrachent les planches**, entrent et **frappent le joueur**. Cette page décrit leur comportement, leur hitbox, les niveaux et leur chemin NavMesh.

> État : testé dans l'éditeur Unity (marche, attaque, mort, tirs par zone, chemins). **Pas encore testé dans le casque.** Animations : clips Mixamo (marche, attaque, mort).

## 0. Comportement (script `Zombie`)

| État | Ce qu'il fait |
|---|---|
| **Marche** | Choisit **au hasard** une ouverture parmi celles à moins de 6 m de plus que la plus proche (chemin réel) : les deux fenêtres et le toit sont utilisés ; s'y rend par le NavMesh |
| **Casse** | Arrivé devant l'ouverture, frappe **toutes les 2 s** : planche posée sans clou = 1 coup, planche clouée = 3 coups. Devant une [porte](Portes) fermée : elle cède au 3e coup. Voir [Planches et clous](Planches-et-clous) |
| **Poursuit** | Hors du bunker : s'il **voit le joueur à moins de 3,5 m** (en marchant ou en cassant ses planches), il le poursuit et le frappe. Il le lâche si le joueur rentre dans le bunker, s'éloigne à plus de 7 m ou reste caché 2 s, puis repart vers une ouverture |
| **Entre** | Plus de planche : il enjambe la fenêtre (ou se laisse tomber du toit) et se dirige vers le joueur, sans ressortir par une autre ouverture |
| **Attend** (toit) | Au bord d'un trou du toit : 3 à 4 s, pas audibles et poussière qui tombe dans le bunker, puis il saute (voir plus bas) |
| **Attaque** | À moins de 1,15 m : un coup toutes les 1,5 s. Le joueur perd un **pourcentage de sa vie max** selon le niveau (voir plus bas), avec un effet de [vignettage](Vignettage-de-degats) |
| **Mort** | Tir à la tête, coup de hache à la tête, ou PV à 0 : il tombe en arrière, ses hitbox sont coupées, il disparaît après 6 s |

Si le joueur recule de plus de 1,4 × la portée, le zombie le poursuit de nouveau.

**Toit, plus de chute surprise** (issue #104, niveaux 3 et 4) : sur le toit, les **pas** du zombie résonnent dans le bunker (coup sourd toutes les ~0,55 s, entendu jusqu'à 16 m). Arrivé au bord de son trou, il **attend 3 à 4 s** (état `Lurking`) : de la **poussière** tombe du trou dans le bunker avec un bruit de gravats (`Opening.WarnFromAbove`, particules sous le plafond), puis il saute. Le joueur a le temps de lever la tête et de viser. Testé dans l'éditeur : 5 s de marche sur le toit, 3,1 s d'attente avec poussière, puis saut ; sons **non écoutés** (pas de casque). Réglages : `dropWarning` (3 à 4 s), `roofHeight`, `roofStepInterval`.

![Poussière qui tombe d'un trou du toit](images/poussiere_toit.png)

**Zombie coincé :** un zombie qui devrait se déplacer (marche, entrée, poursuite) mais n'a pas parcouru 0,5 m en **20 s** meurt seul (message dans la console), pour qu'une vague se termine toujours. Casser des planches ou frapper ne compte pas. Réglage : `stuckTimeout`.

**Traque au niveau 4** (20 octobre) : dès que le générateur est prêt (`WaveManager` passe `Zombie.HuntPlayer` à vrai), **tous** les zombies poursuivent le joueur dès qu'il sort du bunker, **sans condition de distance ni de vue**, et ne le lâchent que s'il rentre dans le bunker. L'annonce le dit : « Dehors, ILS VOUS TRAQUENT. » Remis à faux au début de chaque niveau et à la victoire. Testé dans l'éditeur : joueur dans la cuisine, un zombie à 21,7 m passe en poursuite et se rapproche (17,7 m 13 s plus tard). Pas testé au casque.

## Coup à travers la barricade (20 octobre)

Avant, tuer un zombie à la barricade (hache, pistolet à bout portant) ne coûtait rien. Maintenant, un zombie qui casse des planches **passe les bras entre les planches** et frappe le joueur trop proche :

| Règle | Valeur | Réglage |
|---|---|---|
| Portée (à plat, du zombie à la tête du joueur) | **1,6 m** : le zombie se tient ~1 m devant l'ouverture, le joueur doit rester à ~60 cm en retrait | `barricadeReach` |
| Dégâts | **50 %** des dégâts du niveau (10 PV au niveau 1) | `barricadeDamageFactor` |
| Alternance | après un coup au joueur, le coup suivant va **à une planche** : on ne protège pas ses planches avec son corps | `lastHitWasPlayer` |
| Porte fermée devant les planches (ouest, est) | pas de coup au joueur tant qu'elle n'est pas enfoncée | — |

Testé dans l'éditeur (mode Play) : joueur à 1,3 m d'un zombie à la fenêtre sud-est → 10 PV perdus toutes les 4 s, une planche clouée arrachée entre deux coups (3 planches tombées) ; à 2,2 m, aucun coup, le zombie casse les planches. **Pas testé au casque** (la portée ressentie, le geste du zombie).

Pendant la poursuite, le zombie reste sur les zones de marche : il ne passe ni par une fenêtre ni par un trou du toit. « Dans le bunker » = la pièce du bunker (Blender x −7,5..3,8 · y −14,1..−6,1), réglage `Zombie.BunkerArea`. Réglages : `chaseRange` (3,5 m), `chaseLoseRange` (7 m).

Toutes les valeurs d'équilibrage sont dans **`Assets/Scripts/ZombieLevels.cs`** (un seul endroit à modifier). Les valeurs « niveau » 2 à 4 pour les PV des zombies (×1,3 / ×1,6 / ×2) sont **proposées par l'IA** : à valider ou à changer par le groupe.

## 1. Modèle, rig et hitbox

**Modèle :** *Free Shirtless Zombie* (Asset Store, dossier `Assets/NewPunch/ShirtlessZombieFree`, dans le dépôt en Git LFS : 92 Mo). Prefab utilisé : `ShirtlessZombie_FREE_URP`. Il fait 1,76 m de haut, a 3 niveaux de détail (LOD) et un rig **humanoïde** (squelette de type Unreal : `pelvis`, `spine_01` à `spine_03`, `clavicle`, `upperarm`, `lowerarm`, `hand` + doigts, `neck_01`, `head`, `thigh`, `calf`, `foot`, `ball`).

**Animations : vrais clips Mixamo** (apportés par la pull request withRen/SAE501#68 d'alamine01). Le pack gratuit n'en contenait aucune.

| Clip | Durée | Comment il est joué |
|---|---|---|
| Marche | 4,03 s, en boucle | Sur place : c'est le NavMeshAgent qui avance ; la vitesse du clip suit la vitesse réelle du zombie (calée sur 0,55 m/s, réglage `WalkClipSpeed`) |
| Attaque | 2,63 s | Jouée ×1,5 : la main frappe à 1,05 s du clip, donc **0,7 s** après le déclenchement — c'est exactement là que le joueur perd des PV ou qu'une planche est arrachée |
| Mort | 2,97 s | Le corps tombe jusqu'au sol |

Fonctionnement : `ZombieMixamo.cs` règle les 3 FBX en Humanoid et crée l'Animator Controller (`Speed`, `Attack`, `Die`) ; `ZombieAnimationBridge` envoie ces paramètres depuis le comportement du zombie. Sans les 3 fichiers, le jeu revient à l'ancienne animation par script (`ZombieBoneAnim`).

Les clips Mixamo **ne sont pas sur place** : la marche avance de 1,29 m en 4 s. Ce déplacement est extrait (*root motion*) puis ignoré, sinon le corps s'éloignait pendant le cycle et revenait d'un coup à chaque boucle (« la marche se recharge », corrigé le 7 octobre). Le clip avance naturellement à 0,32 m/s ; le zombie marche à 0,9 m/s, donc les pieds glissent un peu (réglage `WalkClipSpeed`).

À l'arrêt (zombie qui arrache des planches), la marche est figée entre deux coups : il n'y a pas de clip d'attente.

Hitbox : 3 zones, posées **sur les os** (elles suivent l'animation), chacune avec un composant `ZombieHitbox` :

| Zone | Objets (collider) | Os | Part des PV de base retirée par tir | Tirs pour tuer (niveau 1) |
|---|---|---|---|---|
| **Tête** | `Hitbox_Tete` (sphère 0,14 m) | `head` | **100 %** (one-shot, tue à tous les niveaux) | **1** |
| **Torse** | `Hitbox_Torse` (boîte du bassin au cou), `Hitbox_Bras_l/r` (capsules épaule → main) | `spine_02`, `upperarm_l/r` | **33 %** (1/3) | **3** |
| **Jambes** | `Hitbox_Cuisse_l/r`, `Hitbox_Mollet_l/r` (capsules) | `thigh_l/r`, `calf_l/r` | **20 %** (1/5) | **5** |

- Les bras comptent comme du **torse**.
- Un tir qui ne tue pas **ralentit** le zombie (1,8 s au torse, 2,7 s aux jambes).
- Le zombie provisoire en boîtes reste disponible (menu *SAE501 → Zombie → Reconstruire le prefab provisoire*) et sert de secours si le pack n'est pas importé.

## 1 bis. Types de zombie (Cogneur, Coureur)

Ajoutés par **Al Amine** (pull request withRen/SAE501#89), intégrés le 9 octobre avec **leurs propres modèles**.

| Type | Modèle | Animations (Mixamo) | Vitesse | PV | Apparaît dès | Poids du tirage |
|---|---|---|---|---|---|---|
| **Normal** | Shirtless Zombie | marche, attaque, mort | ×1 | ×1 | vague 1 | 1 |
| **Cogneur** | **FREE Zombie Male AAB** (chemise, 1,9 m) | marche lourde, **coups de poing** (dégât à 0,33 s) | ×0,9 | **×1,5** | vague 2 | 0,35 |
| **Coureur** | pack **Zombie** (Asset Store 30232, `Zombie3`) | **course**, **coup de pied** (joué ×2,3, dégât à 0,53 s) | **×1,6** | ×0,7 | vague 3 | 0,3 |

- La tête tue toujours d'un coup, quel que soit le type.
- Le spawner tire le type au hasard selon le poids, parmi les types autorisés à la vague en cours (mesuré : vague 1 = 0 type spécial sur 20 ; vague 3 = 20 normaux, 9 cogneurs, 1 coureur sur 30).
- Les os des hitbox sont trouvés par le **squelette humanoïde** (les deux packs n'ont pas les mêmes noms d'os) ; les matériaux « Standard » des packs sont convertis en URP/Lit (`Assets/Generated`). Sans les packs, le type est construit avec le modèle normal teinté (version de la PR).
- Réglages : `ZombieBuilder.BuildShirtless` (modèle, taille, vitesse, PV, vague, poids) et `ZombieMixamo.Cogneur / Coureur` (clips, vitesse de lecture, instant du coup).
- Testé dans l'éditeur : les 3 prefabs, le tirage, des cogneurs qui entrent et frappent. Coup de pied du coureur et rendu des packs **à vérifier au casque**.

## 2. Niveaux (une vague = un niveau)

Les PV d'un zombie valent `100 × facteur du niveau`. Chaque tir au torse ou aux jambes retire toujours la même part des **100 PV de base** : plus le zombie a de PV, plus il faut de tirs. La tête reste un one-shot à tous les niveaux.

| Niveau | PV du zombie | Tirs à la tête | Tirs au torse | Tirs aux jambes | Dégâts au joueur par coup | Coups pour tuer le joueur |
|---|---|---|---|---|---|---|
| **1** | 100 | 1 | 3 | 5 | **20 %** de sa vie max | 5 |
| **2** | 130 | 1 | 4 | 7 | **20 %** | 5 |
| **3** | 160 | 1 | 5 | 8 | **33 %** | 3 |
| **4** | 200 | 1 | 6 | 10 | **40 %** (50 % avant le 20 octobre) | 3 |

Les niveaux au-delà de 4 gardent les valeurs du niveau 4. Ces nombres de tirs sont ceux **mesurés** avec le vrai code dans l'éditeur.

**Difficulté du menu** : les dégâts au joueur sont multipliés par **×0,75** en Facile, ×1 en Normal, **×1,25** en Difficile (`GameSettings.DamageMultiplier`, appliqué dans `Zombie.ApplyLevel`).

Le passage d'un niveau à l'autre est géré par le `WaveManager` (voir [Niveaux et vagues](Niveaux-et-vagues)) : il règle `ZombieSpawner.level`, ce qui fixe PV et dégâts des zombies créés, et remet à zéro le quota de régénération du joueur.

## 3. Santé du joueur

La santé du joueur passe de « 4 PV » à **100 PV (= 100 %)**, pour pouvoir retirer un pourcentage. Anciens réglages équivalents conservés : régénération de **25 PV** après 10 s sans dégât, **2 fois par vague** au maximum. Le vignettage rouge réagit à la part de vie perdue (et le « cœur qui bat » démarre à 25 % de vie ou moins).

> Conséquence : au niveau 1, le joueur survit à **5** coups (et non plus 4), puisque chaque coup retire 20 %.

## 3 bis. Voix des zombies

Chaque zombie **crie** : un premier cri dans les 0,5 à 2,5 s après son apparition, puis un cri toutes les 5 à 12 s tant qu'il est en vie. Le son est en **3D** : on entend d'où il vient (couloir, fenêtre), et il s'estompe avec la distance.

| Variante | Fichier | Durée | Rôle |
|---|---|---|---|
| 1 | `Assets/Audio/Zombie/Zombie_Voix_1.mp3` | 8,1 s | Long cri |
| 2 | `Assets/Audio/Zombie/Zombie_Voix_2.mp3` | 1,4 s | Cri court |

- À chaque cri, le zombie tire **une des deux variantes au hasard**, avec une **hauteur de voix légèrement différente** (±8 %) : deux zombies ne sonnent pas pareil.
- **3 zombies maximum** crient en même temps (au-delà, ça devient un brouhaha et le casque a trop de sons à traiter).
- **À la mort**, la voix se coupe en fondu rapide (mesuré : plus aucun son 0,6 s après un tir à la tête en plein cri).
- Portée : plein volume à 2 m, silence à 25 m. Volume et portée réglables par le curseur **Zombies** des [paramètres](Menus).
- Réglages : composant `ZombieVoice` (`variants`, `volume`, `firstCryDelay`, `pauseBetweenCries`, `maxDistance`, `maxVoicesAtOnce`).

## 3 ter. Impact de balle et pas des zombies

> État : testé dans l'éditeur, hors mode Play (compilation, simulation de l'Animator). **Pas testé en partie ni au casque**, sons validés à l'oreille par le groupe.

**Balle dans un zombie.** Chaque balle de pistolet qui touche un zombie joue un **impact de chair enregistré**, tiré parmi **6 variantes** (jamais deux fois la même de suite, hauteur ±6 %). Un tir à la tête ajoute le craquement d'os. La hache et le pied de biche gardent leur son (`flesh_zombie_hit`).

**Pas.** Le pas est joué **quand le pied touche le sol dans l'animation**, et plus sur un minuteur. Avant, un pas partait toutes les 0,62 s (Rôdeur) alors que son animation ne fait que 2 pas en 4 s : on entendait trois pas pour un pas visible.

| Type | Son | Appuis dans le clip (fraction du cycle) | Hauteur |
|---|---|---|---|
| Rôdeur | pas traînants (`Sounds/Pas_Zombie`, 5 variantes) | 0,09 et 0,58 | ±6 % |
| Cogneur | pas lourds (`Sounds/Pas_Lourd`, 5 variantes) | 0,02 et 0,60 (démarche boiteuse) | plus grave (×0,82 à 0,92) |
| Coureur | pas lourds | 0,36 et 0,86 | plus aigu (×1,08 à 1,2) |

- Comment : `Zombie.GroundSteps` lit la phase de l'état `Walk` de l'Animator et joue un pas quand elle passe par un appui. La vitesse du clip suit la vitesse du zombie, donc la cadence aussi. Les appuis ont été mesurés dans l'éditeur (hauteur et avancée des pieds sur tout le clip).
- Aussi sur les **marionnettes** du multijoueur (avant, les autres joueurs n'entendaient aucun pas).
- **4 pas maximum** dans la même fenêtre de 0,15 s pour tous les zombies ; pas ignorés au-delà de la portée (12 à 16 m) ; priorité audio sous les voix et les impacts.
- Repli : sans Animator (zombie provisoire), l'ancien minuteur ; sans les fichiers son, les pas synthétiques de `ProcAudio`.
- Mesuré (simulation de l'Animator, 8 s) : Rôdeur à 0,6 m/s, un pas toutes les ~1,85 s ; Cogneur 1,04 s puis 0,75 s ; Coureur à 1,6 m/s, toutes les 0,50 s. Chaque pas tombe quand le bon pied est au plus bas.
- Sons Freesound **CC0** : voir [Crédits des sons](Credits-des-sons) et `Tools/sons_cc0/zombies/CREDITS.md`.
- Fichiers : `Zombie.cs` (`GroundSteps`, `PlayGroundStep`, `HitFeedback`), `ZombieVoice.cs` (`PlayBulletHit`), `ZombieHitbox.cs`.

## 4. Points de départ et NavMesh

Le prefab **`Assets/Prefabs/ZombieSpawnPoints.prefab`** (composant `ZombieSpawnPoints`) regroupe les points de départ des chemins NavMesh. Le prefab **`Assets/Prefabs/Zombie.prefab`** contient le zombie complet (NavMeshAgent **rayon 0,2 m** / hauteur 1,8 m, hitbox, animation). Les deux sont reconstruits par **SAE501 → Zombie** et par « Build VR Scene ».

| Point | Position (repère Blender) | Chemin vers… | Longueur du chemin (mesurée) |
|---|---|---|---|
| `Spawn_Couloir_Gauche` | (−21,5 ; −6,8), fond de la cuisine | porte ouest du bunker | 17,6 m |
| `Spawn_Couloir_Droit` | (7,1 ; 7), bout nord du couloir droit | porte est du bunker | 18 m |
| `Spawn_Exterieur_Sud` | (−1,9 ; −17,6), terrain au sud du bunker | fenêtres sud-ouest et sud-est | ≈ 4 m |
| `Spawn_Toit` | (−1,5 ; −10), sur le toit du bunker | trous du toit (au-dessus des lits et de l'établi) | ≈ 3 m |

- `Spawn_Couloir_Gauche` était au bout nord du couloir (−12 ; 3,7), à 4,8 m de l'interrupteur du générateur : les zombies apparaissaient sous les yeux du joueur pendant l'objectif final. Il est maintenant au fond de la cuisine, à **11,1 m** de l'interrupteur et **hors de sa vue** (vérifié par lancer de rayon depuis l'interrupteur).
- Le départ est posé sur le NavMesh le plus proche **dans un rayon de 1 m d'abord**, puis 4 m. Avec 4 m d'emblée, Unity choisissait le toit du couloir droit (2,8 m au-dessus du point) et les zombies du couloir droit arrivaient en fait par le toit.

- Les **fenêtres** sont franchies grâce à des **liens NavMesh** (de l'extérieur vers l'intérieur) : il n'y a pas de sol continu sous l'allège.
- Le **rayon des zombies** est passé de 0,3 à **0,2 m** : avec la nouvelle carte, des objets posés en chicane bouchaient les couloirs. Les sacs poubelle, cartons et papiers ne bloquent pas le NavMesh (les zombies les piétinent).
- Chaque zombie choisit l'ouverture la plus proche **par le chemin réel** à partir de son point de départ.
- Détail de la carte : [Carte](Carte).

## Escalade des fenêtres (animations Mixamo)

Ce que voit le joueur : le zombie arrive face à la fenêtre (centré sur l'ouverture), pose les mains sur le rebord, se hisse et passe le corps **dans** l'ouverture, puis le plus souvent redescend en marchant ; une fois sur quatre il bascule et tombe à plat juste derrière le mur, reste un instant au sol, se relève et repart vers le joueur.

- Clips Mixamo ajoutés par Al Amine (PR #146) : *Climbing*, *Falling Flat Impact*, *Zombie Stand Up* (`Assets/Animations/Escalade`), dans les 3 contrôleurs (zombie normal, Cogneur, Coureur ; `ZombieMixamo`).
- Problème constaté (vidéo du 9 novembre) : ces clips sont faits pour un mur de 2 m (mains à 2,15 m au départ, bassin à 2,8 m à la fin) et la chute commence en l'air (bassin à 1,7 m). Joués sur un rebord de 0,9 m alors que le script soulevait aussi le zombie jusqu'au rebord, les hauteurs s'additionnaient : le zombie passait au-dessus du cadre de la fenêtre (près du plafond, décalé sur le côté), puis tombait de haut. En se relevant, le clip plaçait aussi le bassin 1 m plus loin (saut).
- Correction (`ZombieWindowClimb`) : le zombie reste au sol au pied du mur, sur une ligne recentrée sur la fenêtre ; après l'Animator (`LateUpdate`), le modèle (`Visual`) est décalé pour que les mains restent sur le rebord pendant les 2/3 du geste et que le bassin suive un trajet qui passe dans l'ouverture ; la chute part du rebord et finit à 0,6 m derrière le mur ; en se relevant, le bassin ne bouge pas à l'horizontale. À la fin, le décalage est reporté sur le zombie (pas de téléportation quand l'agent reprend la main). Seule la 2e partie du clip *Climbing* est jouée (à partir de 45 %, ×1,1 : 1,9 s).

| Valeur | Réglage |
|---|---|
| Début du clip Climbing | 45 % (`ZombieMixamo.ClimbStartOffset`) |
| Vitesse du clip Climbing | ×1,1 (`ClimbClipSpeed`) ; durée `climbTimeAnimated` = 1,9 s |
| Chute | `dropTimeAnimated` = 0,9 s, au sol à 0,6 m derrière le mur |
| Se relever | `standUpTime` = 2,6 s (clip ×1,5) |

### Chute aléatoire (12/11/2026, issue #166, journal 219)

La chute à plat n'est plus systématique : elle faisait perdre ~3,5 s à chaque fenêtre. Elle est **tirée au sort** (`ZombieWindowClimb.fallChance`, **25 %**). Sinon, une fois le bassin au-dessus du rebord, le zombie repasse en fondu sur la marche et **redescend côté bunker en ~0,7 s** (`stepDownTime`, phase `Fit.Step`), puis repart vers le joueur.

| Passage | Durée mesurée (éditeur, approche comprise) |
|---|---|
| Enjambe (75 %) | 2,7 à 4,9 s |
| Tombe à plat puis se relève (25 %) | 7,6 à 8,5 s |

En multijoueur, l'escalade ne tourne que chez l'hôte (les zombies des autres casques suivent ses positions) : le tirage est fait une seule fois. **Pas testé au casque.** La descente est un petit saut animé avec la marche (pas de clip d'enjambement dédié).

Testé dans l'éditeur (mode Play, version PC) : 2 fenêtres du bunker × 3 types de zombie. Bassin au plus haut à 1,48–1,53 m pour un rebord à 0,97 m et un haut de fenêtre à 1,99 m (avant : au-dessus du cadre), écart latéral au centre de la fenêtre ≤ 0,36 m, déplacement du bassin quand l'agent reprend la main : 5 cm en 5 images. **Pas testé au casque.**

Test dans l'éditeur (nouvelle carte) : un zombie de l'extérieur marche jusqu'à la fenêtre sud-est, arrache les 3 planches, enjambe la fenêtre et frappe le joueur ; un zombie du couloir droit parcourt les 18 m jusqu'à la porte est.

Test dans l'éditeur (19 octobre 2026, mode Play simulé) : joueur placé à 3 m d'un zombie dans le couloir droit → poursuite puis coups (100 → 40 PV) ; joueur ramené dans le bunker → le zombie le lâche et repart vers la porte est ; zombie bloqué volontairement → mort au bout du délai ; zombie de la cuisine → porte ouest. **Pas testé au casque.**

## 5. Fichiers

| Fichier | Rôle |
|---|---|
| `Assets/Scripts/Zombie.cs` | Comportement, PV, dégâts reçus, attaque |
| `Assets/Scripts/ZombieLevels.cs` | **Toutes les valeurs d'équilibrage** (PV, dégâts par niveau, part des tirs) |
| `Assets/Scripts/ZombieHitbox.cs` | Zone touchable (tête, torse, jambes) |
| `Assets/Scripts/ZombieVoice.cs` | Cris du zombie (variantes, 3D, maximum 3 à la fois) |
| `Assets/Scripts/ZombieSpawner.cs` / `ZombieSpawnPoints.cs` | Apparition aux points de départ, niveau courant |
| `Assets/Scripts/ZombieBoneAnim.cs` / `ZombieAnimationBridge.cs` | Animation des os par script / pont vers un Animator |
| `Assets/Scripts/ZombieVariants.cs` | Liste des types (Cogneur, Coureur) posée sur le prefab principal |
| `Assets/Editor/ZombieBuilder.cs` / `ZombieMixamo.cs` | Construisent les prefabs `Zombie`, `Zombie_Cogneur`, `Zombie_Coureur`, `ZombieSpawnPoints` et leurs Animator Controllers |
| `Assets/Editor/NavBuilder.cs` | Calcule le NavMesh de la scène |

## 6. Retours d'impact et yeux lumineux (19 octobre)

- **Touché** (issue #113) : gouttes sombres au point d'impact, son de chair (craquement d'os à la tête), petit recul ; tir à la tête : vibration forte de la manette. Détails : [Retours de jeu](Retours-de-jeu).
- **Yeux lumineux** (issue #117, `ZombieEyes.cs`) : deux lueurs rouges sur le visage, **invisibles à moins de 7 m, pleines au-delà de 9 m** (8 m au milieu du fondu). Un zombie au bout d'un couloir sombre ou dans le jardin se repère ; de près on voit son vrai visage. Cachées quand il est de dos ou mort. Leur taille augmente avec la distance pour traverser le brouillard. Matériau additif `Assets/Resources/Fx_Lueur.mat`. Composant ajouté par `Zombie.Awake` (rien à changer dans les prefabs). Testé par capture à 12 m dans l'éditeur ; pas au casque.
