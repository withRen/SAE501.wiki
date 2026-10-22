# Pistolet (pack Modern Guns : Handgun)

Le pistolet du joueur est le **M1911** du pack Asset Store *Modern Guns : Handgun* (Nokobot). Cette page décrit **comment le pack fonctionne**, ce qu'on en a gardé, et **ce qui se passe quand le joueur tire**.

> État : testé dans l'éditeur Unity (tir complet, animation, douille, flash, glissière bloquée à vide, rechargement). **Pas encore testé dans le casque** : prise en main de l'arme, vibration réelle, lisibilité de la fumée.

## Ce que fait le joueur

| Action | Résultat |
|---|---|
| Sortir le pistolet du holster de la ceinture et l'attraper | L'arme est en main. Pour voir les balles (`12 / 12` + icône), tourner l'arme de côté, canon vers la gauche, près du visage ([Inspection des objets](Inspection-des-objets)) |
| Gâchette | **Un tir** : flash de bouche, bruit, fumée à l'arrière, la glissière recule, une douille est éjectée à droite, la manette vibre |
| Chargeur vide | La gâchette fait un « clic » et une petite vibration ; la **glissière reste en arrière** ; le compteur ([à l'inspection](Inspection-des-objets)) clignote en rouge |
| Amener un chargeur (pris à la ceinture) sous la crosse | Rechargement : l'arme prend 12 balles au plus, la glissière revient en avant. S'il restait des balles dans l'arme, **le chargeur ressort sous la crosse avec le reste** (voir plus bas) |

## Analyse du pack

### Contenu (dossier `Assets/Nokobot/Modern Guns - Handgun`)

| Élément | Détail |
|---|---|
| Pistolet | M1911, **1 479 triangles**, textures 2048 px, **à l'échelle réelle** (23 cm de long, 13,5 cm de haut) |
| Chargeur | **84 triangles**, textures 1024 px |
| Balle | 136 triangles, textures 512 px, en deux parties : la **balle** (ogive) et la **douille** |
| Variantes | Noire et argentée (prefabs « Handgun Black » / « Handgun Silver ») |
| Effets | `MuzzleFlash` (particules, planche de sprites) |
| Animation | **une seule** : `M1911@Fire` |
| Script | `SimpleShoot` (démo) |

### Structure du pistolet (prefab « Shooting »)

Le pistolet est **découpé en pièces animables** avec leurs pivots déjà bien placés :

- `M1911 Handgun_Model` (le corps, porte l'**Animator**)
  - `Slider` : la **glissière** (culasse), avec `Ejection_Location` (sortie des douilles)
  - `Hammer` : le **chien**
  - `Trigger` : la **détente**
  - `CasingExit` : repère de sortie de douille
- `Barrel_Location` : le **bout du canon** (là d'où part le tir), à 19 cm devant l'origine
- `Magazine_Location` : l'emplacement du chargeur, légèrement incliné (9°)
  - `M1911 Magazine_Black` : le chargeur (visuel)

### Animation `M1911@Fire`

- Durée : **0,233 s**, sans boucle.
- Pièces animées : le **chien** (rotation), la **détente** (translation) et la **glissière** (recule de **3,9 cm** puis revient).
- Deux **événements d'animation** :

| Événement | Moment | Rôle dans le pack |
|---|---|---|
| `Shoot` | 0,117 s | crée la balle et le flash |
| `CasingRelease` | 0,183 s | éjecte la douille |

- Animator Controller : deux états, **Idle** → **Fire** (déclencheur `Fire`) puis retour à Idle. **Pas d'animation de rechargement**, pas de pose « culasse bloquée ».
- ⚠️ Le tir réel du pack a lieu à **0,117 s** (le temps de presser la détente et d'armer le chien) : c'est un **retard** gênant en VR. On le contourne (voir plus bas).

### Le script de démo `SimpleShoot`

Il attend le bouton souris (`Input.GetButtonDown("Fire1")`), lance l'animation, puis, aux événements, **crée une balle physique** (un objet avec `Rigidbody` poussé à 500) et **une douille**. Il est **inutilisable tel quel** ici : le projet utilise le nouveau système d'entrées (l'ancien lève une exception), et une balle physique lente n'est pas adaptée à un tir instantané. On l'a donc **retiré** et remplacé par `Pistol`.

### Chargeur et balle

- Le chargeur « plein » (`M1911 Magazine_Black_Full`) contient le chargeur **plus 2 cartouches visibles** sur le dessus (balle + douille). On l'utilise comme **objet à saisir** sur la ceinture.
- La balle (`45ACP Bullet`) est composée d'une **tête** et d'une **douille**, chacune avec `Rigidbody` + collider capsule ; la **douille vide** (`45ACP Bullet_Casing`) est celle qui est éjectée.
- Dans le jeu : la balle n'est **pas** lancée (le tir est un rayon instantané) ; **la douille est réutilisée** pour l'éjection, et les cartouches du chargeur servent de visuel.

### Défauts du pack, et comment on les contourne

| Problème | Solution |
|---|---|
| Les prefabs utilisent le shader **Standard** (rose sous URP) | On importe le paquet URP fourni (`URP/ModernGuns_Handgun_v1.2_URP.unitypackage`) et on utilise ses matériaux |
| Les matériaux URP du **chargeur** et de la **balle** n'ont **aucune texture** (ils s'affichent blancs) | `GunBuilder` génère `Gun_Chargeur.mat` et `Gun_Balle.mat` avec les textures du pack |
| Les matériaux du **flash de bouche** sont en shaders anciens (roses sous URP) | `GunBuilder` crée `MuzzleFlash_URP.mat` (additif, même planche de sprites) |
| `SimpleShoot` utilise l'ancien système d'entrées | Retiré, remplacé par `Pistol` |
| Les événements d'animation ne sont **pas livrés** quand l'animation démarre à un point décalé | La douille est déclenchée par un **minuteur** calé sur le clip (`casingDelay`) |
| Les prefabs « Black » s'affichent plutôt **argentés** avec des plaquettes en bois | Pas corrigé : c'est l'aspect des textures du pack. À revoir si on veut un pistolet noir (essayer les matériaux « Steel ») |

## Intégration dans le jeu

`GunBuilder` (menu **SAE501 → Build VR Scene**) place le M1911 dans `Pistol` à la place des boîtes grises :
- la **prise en main** est placée dans le creux de la poignée (`Attach`), le collider du pistolet est une boîte autour du pistolet ;
- l'**emplacement du chargeur** (`MagWell`, un socket) est sous la crosse ;
- le **compteur de balles** n'est plus sur la culasse : il s'affiche au-dessus de l'arme quand on la tourne de côté (canon vers la gauche) près du visage ([Inspection des objets](Inspection-des-objets)) ;
- le **point de fumée** est à l'arrière de la culasse ;
- le **chargeur** à la ceinture est le chargeur « plein » du pack, centré pour que le socket de la ceinture l'accroche bien.

## Un tir, pas à pas (`Pistol.Fire`)

| Instant | Ce qui se passe |
|---|---|
| 0 ms | **Plus de balle** dans le compteur · **son de tir** (`Pistolet_Tir.mp3`, 2 s) · lumière de flash (40 ms) · **fumée** à l'arrière · **vibration** de la manette qui tient l'arme · **flash de bouche** du pack · **rayon** depuis `Barrel_Location` (portée 60 m) qui prévient ce qu'il touche (zombie, planche…) |
| 0 ms | L'animation du pack démarre à **42 %** du clip : on **saute** la pression de détente, donc **aucun retard** perceptible (la glissière recule tout de suite) |
| 85 ms | Une **douille** (prefab du pack) est éjectée vers la droite et le haut, avec une légère rotation, puis **disparaît après 2,5 s** (elle ignore le collider du pistolet) |
| ~230 ms | La glissière revient. Si le chargeur est **vide**, elle **reste en arrière** (pose ajoutée par le script) |

Les dégâts sur les zombies sont décrits dans [Zombies](Zombies) (tête, torse, jambes).

## Sons du pistolet

| Situation | Son | Détail |
|---|---|---|
| Tir | `Pistolet_Tir.mp3` (2,0 s) | Joué à chaque tir, au niveau de l'arme (son 3D) ; plusieurs tirs rapprochés se superposent |
| Chargeur inséré | `Pistolet_Rechargement.mp3` (1,0 s) | Joué quand le chargeur entre dans la crosse (au moment où le compteur repasse à 12/12) |
| Gâchette sans balle | **clic sec** (0,09 s) | Petit « tic » métallique de culasse vide, généré par code (`ProcAudio.DryFire`) : pas de fichier fourni. Accompagné d'une toute petite vibration de la manette |

Les trois sons sortent de l'arme elle-même. Si un fichier manque, le jeu retombe sur un son généré par code. Les fichiers sont dans `Assets/Audio/Gun/` ; ils sont décompressés au chargement (aucun retard au tir) et convertis en mono Vorbis pour rester légers sur le Quest.

## Fumée et vibration

- **Fumée** : petite bouffée grise (14 particules, qui monte doucement) qui sort de l'**arrière** de la culasse. Elle est créée par le script, avec une texture ronde et douce générée au lancement.
- **Vibration** : impulsion de **0,7 pendant 0,08 s** sur la manette qui tient l'arme (identifiée par son nom : *left* ou *right*), et un petit tic de **0,15 pendant 0,03 s** quand le chargeur est vide. Utilise `InputDevice.SendHapticImpulse`, sans réglage de scène.

## Chargeurs à ramasser

12 emplacements de chargeurs dans la carte : 2 dans le bunker, 2 dans la cuisine, 3 dans la salle du générateur, 5 dans le stockage.

| Emplacements | Chance d'avoir son chargeur | Réglage |
|---|---|---|
| 2 du bunker (pupitre des caméras, établi) | **toujours** (depuis le 20 octobre ; avant : 1 chance sur 2, donc 1 chance sur 4 de n'en trouver aucun au niveau 1) | pas de `RandomSpawn` |
| 10 autres | **75 %** en Facile, **50 %** en Normal, **35 %** en Difficile | `RandomSpawn.chance` (0,5) × `GameSettings.MagazineChanceFactor`, `scaledByDifficulty` |

Un chargeur de départ est toujours à la [ceinture](Ceinture) (hanche gauche, un chargeur à la fois), et la radio de ravitaillement (PR #131 d'Al Amine) peut en larguer jusqu'à 4 (48 balles).

**Économie de munitions** (Normal) : 24 balles sûres (arme + chargeur de départ) + 24 du bunker + ≈ 60 en moyenne dans la carte (10 × 50 % × 12) + jusqu'à 48 par la radio. Le niveau 1 l'annonce : « Balles rares : la hache et le pied de biche ne s'usent pas » ([Armes de mêlée](Armes-de-melee)).

## Rechargement facilité (22 octobre, journal 120)

Au casque, recharger était trop difficile : en approchant le chargeur, il **traversait** souvent l'arme sans rien faire. Le socket XRI (`MagWell`) ne voyait le chargeur que s'il restait dans sa petite sphère (5 cm) au moins une image ; un geste rapide le faisait passer entre deux images.

| Règle | Valeur |
|---|---|
| Zone du socket sous la crosse | rayon **8 cm** (avant 5) |
| Rechargement par proximité (nouveau) | un chargeur **tenu en main** qui passe à moins de **9 cm** du puits (`MagWell.grabRadius`) **pendant que le pistolet est en main** est inséré tout de suite, **quelle que soit son orientation** |
| Geste rapide | le **trajet** du chargeur entre deux images est testé (pas seulement sa position) : il ne peut plus traverser l'arme sans recharger |
| Arme pleine | rien ne se passe (le chargeur ne ressort pas pour rien) |
| Pistolet au holster | pas de rechargement par proximité (pas de rechargement par accident en passant la main près de la hanche) |

Vérifié en mode Play (mains simulées) : pistolet à 3 balles en main droite, chargeur plein en main gauche, chargeur passé **à travers l'arme en une seule image** (de 25 cm à gauche à 25 cm à droite du puits) : l'arme passe à 12 balles, le chargeur ressort avec 3 balles. **Pas testé au casque.**

## Recharger sans perdre de balles (20 octobre)

Avant, recharger jetait les balles restantes (l'arme repassait à 12, le chargeur disparaissait). Maintenant, comme avec une vraie arme, **l'ancien chargeur ressort avec ce qu'il lui restait** :

| Dans l'arme | Chargeur inséré | Après | Chargeur |
|---|---|---|---|
| 0 | 12 | 12 | consommé (disparaît) |
| 5 | 12 | 12 | **ressort avec 5 balles**, tombe sous l'arme |
| 5 | 5 (chargeur éjecté repris) | 10 | consommé |

- `Pistol.Load(n)` remplit l'arme (12 au plus) et renvoie le reste ; `MagWell` remet ce reste dans le chargeur et l'éjecte 15 cm sous l'emplacement (`Magazine.Eject`).
- Le chargeur éjecté ne peut pas être repris par l'emplacement pendant **1,5 s** (`MagWell.ejectBlockTime`), sinon il se rechargerait aussitôt.
- Même règle dans la version PC (touche R, `DesktopPlayer`).
- Les balles chargées sont comptées pour le bilan du log (`GameStats.RoundsLoaded`, voir [Niveaux et vagues](Niveaux-et-vagues)).

Testé dans l'éditeur (mode Play, insertion par le vrai chemin XRI) : 5 balles + chargeur de 12 → 12 dans l'arme, chargeur éjecté au sol avec 5. **Pas testé au casque** (le chargeur qui tombe, le reprendre à la main).

## Se suicider

Pointer le canon **sur sa propre tête** (à moins de 35 cm, à moins de 35° de la tête) et tirer : le joueur meurt (écran de mort habituel). Vérifié dans l'éditeur ; à tester au casque.

## Fichiers

| Fichier | Rôle |
|---|---|
| `Assets/Scripts/Pistol.cs` | Tir (`Fire`), compteur, sons, fumée, haptique, douille, culasse bloquée |
| `Assets/Scripts/ProcAudio.cs` | Sons générés par code (dont le clic à vide) |
| `Assets/Audio/Gun/` | Sons du tir et du rechargement |
| `Assets/Scripts/GunAnimationEvents.cs` | Absorbe les événements d'animation du pack |
| `Assets/Scripts/MagWell.cs`, `Magazine.cs` | Rechargement (socket sous la crosse, rechargement par proximité, chargeur) |
| `Assets/Editor/GunBuilder.cs` | Prépare le M1911, le chargeur, la douille et le flash pour l'URP |
| `Assets/Editor/RoomBuilder.cs` | `MakePistol` / `MakeMagazine` assemblent les objets de la ceinture |
| `Assets/Prefabs/Gun/` | Douille et flash adaptés (générés) |

## Réglages (composant `Pistol`)

| Champ | Valeur | Effet |
|---|---|---|
| `fireStartNormalized` | 0,42 | Où démarre l'animation du pack (0 = avec le retard d'origine) |
| `casingDelay` | 0,085 s | Délai avant l'éjection de la douille |
| `hapticAmplitude` / `hapticDuration` | 0,7 / 0,08 s | Vibration au tir |
| `smokeLocalPosition` | (0 ; 0,1 ; −0,02) | Point de départ de la fumée |
| `slideBackOffset` | (0 ; 0 ; −0,039) | Position de la culasse bloquée |
| `range` | 60 m | Portée du rayon de tir |
| `shotClip` / `reloadClip` / `dryFireClip` | fichiers de `Assets/Audio/Gun` / vide = clic généré | Sons du tir, du rechargement, du clic à vide |

## Limites connues

- **Pas d'animation de rechargement** : le chargeur disparaît à l'insertion (il est consommé) ou ressort tout de suite s'il lui reste des balles, au lieu de glisser dans la crosse.
- La balle du pack n'est pas lancée : le tir est un **rayon instantané**, sans trajectoire visible.
- À tester au casque : position de la prise en main, taille perçue de l'arme (échelle réelle), intensité de la vibration, visibilité de la fumée dans le noir.
- Le pack est **dans le dépôt** (`Assets/Nokobot`, 9 Mo, textures et modèles en Git LFS) : après un `git pull`, il n'y a rien à importer. Il vient de l'Asset Store : le dépôt reste **privé** (licence).

## Tir à la tête : retour renforcé (issue #113, 19 octobre)

Si la balle touche une tête de zombie, la manette vibre une deuxième fois, juste après le recul, à fond (1,0 pendant 0,2 s : `headshotHapticAmplitude`, `headshotHapticDuration`). Chaque balle tirée et chaque tête touchée sont comptées pour le bilan ([Fin de partie](Fin-de-partie)). Voir [Retours de jeu](Retours-de-jeu).
