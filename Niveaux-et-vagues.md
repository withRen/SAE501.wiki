# Niveaux, vagues et objectif (générateur)

Le jeu se déroule en **4 niveaux = 4 vagues**. À chaque niveau, une nouvelle partie de la carte s'ouvre, les zombies sont plus costauds et frappent plus fort. **Objectif final : activer le générateur** (niveau 4).

> État : testé dans l'éditeur Unity (enchaînement des niveaux, ouverture des portes, blocage du joueur, écran d'annonces, levier du générateur, victoire). **Pas encore testé dans le casque** : équilibrage (nombre de zombies, durées), lisibilité de l'écran à distance, geste du levier, sons.

## Les 4 niveaux

| Niveau | Zone accessible au joueur | Porte qui s'ouvre | Zombies (vague) | Vitesse | En même temps (max) | Apparition | Types en plus du normal |
|---|---|---|---|---|---|---|---|
| **1** | **Bunker seul** | — | 6, un toutes les 10 s | ×0,8 | 3 | extérieur sud (fenêtres) | — |
| **2** | + **couloirs** et **cuisine** | bunker ouest, bunker est | 9, toutes les 8 s | ×0,95 | 4 | extérieur, 2 couloirs (le gauche part du fond de la cuisine) | Cogneur |
| **3** | + **stockage** | stockage | 12, toutes les 6,5 s | ×1,05 | 5 | idem + toit | Cogneur, Coureur |
| **4** | + **générateur** | générateur | 15, toutes les 5,5 s, puis un renfort toutes les 15 s (9 vivants max) tant que le générateur n'est pas actif | ×1,2 | 7 | idem | Cogneur, Coureur |

Vitesse : multiplie la vitesse tirée au hasard pour chaque zombie (×0,75 à ×1,4) et celle de son type. « En même temps » : tant que ce nombre de zombies est en vie, le suivant attend (courbe de difficulté 6.3 d'Al Amine, PR withRen/SAE501#86). Types de zombie : voir [Zombies](Zombies). La [difficulté du menu](Menus) s'applique par-dessus.

Les PV et dégâts des zombies viennent de [Zombies](Zombies). La tête reste un one-shot à tous les niveaux.

## Déroulement d'une partie

0. **Tutoriel** (première partie seulement) : les vagues attendent qu'il soit fini, voir [Tutoriel](Tutoriel).
1. **Départ :** le **son de lancement** de la partie (`Assets/Audio/Game/Lancement_Partie.mp3`, 5,8 s, non spatialisé, volume 90 %) joue dès que la scène démarre, par-dessus la musique. Puis 15 s pour se préparer (texte « Préparez-vous… »). Toutes les portes sont verrouillées.
2. **Vague :** le son de début de vague retentit (voir plus bas ; l'alarme à deux tons a été retirée le 10 novembre) et l'annonce s'affiche sur l'**écran du bunker** (niveau, objectif) ; les zombies apparaissent à l'intervalle prévu aux points autorisés, chacun à un point **tiré au sort avec un poids** (voir plus bas, issue #123).
3. **Fin de vague :** quand tous les zombies du niveau sont apparus **et morts**, une **pause de 35 s** permet de réparer les barricades (voir [Planches et clous](Planches-et-clous)). Le joueur **récupère 50 PV** (sans dépasser 100, annonce « +50 PV »). Le quota de régénération de vie du joueur est remis à zéro. **Au même instant, les portes du niveau suivant se déverrouillent** avec un son de porte (voir [Portes de zone](#portes-de-zone)) : le joueur a toute la pause pour aller chercher ce qu'il y a dedans.
4. **Niveau suivant :** les zombies passent au niveau supérieur.
5. **Niveau 4 :** pas de fin de vague. L'annonce dit où aller et quoi faire : « Le GÉNÉRATEUR est ouvert : porte ouest, couloir gauche, tout au bout après la cuisine. Abaissez son levier, tenez 5 s. » (issue #107)
6. **Évasion (11 novembre) :** le générateur activé **ouvre le portail du jardin** (cadenas qui tombe, battants qui s'ouvrent, lampe verte : voir [Cinématiques](Cinematiques)). Annonce « GÉNÉRATEUR ACTIVÉ — Le PORTAIL DU JARDIN s'ouvre : FUYEZ PAR LÀ ! » ; les renforts continuent et les zombies traquent toujours le joueur.
7. **Victoire :** quand le joueur **franchit le portail** (tête à 0,9 m au-delà de la grille, côté route), les zombies restants tombent, « VICTOIRE — Vous avez réussi à vous enfuir. », puis la cinématique de fin et l'écran de fin avec le bilan ([Fin de partie](Fin-de-partie)).
7. **Défaite :** si le joueur meurt, voir [Vignettage de dégâts](Vignettage-de-degats) et [Fin de partie](Fin-de-partie) : mort au niveau 1, la partie recommence ; mort au niveau 2 ou plus, elle **reprend au début du niveau atteint** (issue #121).

## Portes de zone

Chaque zone verrouillée est fermée par une [porte sur charnière](Portes) avec un **panneau rouge** « VERROUILLÉ — nom de la zone — contenu — (ouverte après la vague N) ». Le contenu dit ce que le joueur gagne à y aller (issue #106).

**Déverrouillage en fin de vague** (journal 131) : une zone du niveau N s'ouvre **dès la fin de la vague N-1**, au début de la pause, et non plus au début de la vague N. Au même moment :
- le son `Porte_Deverrouillee` (`door-open.mp3`, 2 s, non spatialisé : entendu partout, volume 90 %) joue **une fois**, même si deux portes s'ouvrent ensemble ;
- l'annonce de fin de vague ajoute les zones ouvertes : « VAGUE 1 TERMINÉE · Réparez les barricades. · +50 PV · OUVERT : Couloir droit · Passage vers le stockage · … » (affichée 8 s au lieu de 5) ;
- le panneau rouge disparaît et la poignée répond : le joueur ouvre la porte en la tirant. Tant qu'elle est fermée, le joueur **ne peut pas passer**.

Il n'y a que 4 portes : après la vague 3 (et au-delà en [mode survie](Mode-survie)), plus rien ne s'ouvre, donc ni son ni ligne « OUVERT ». En cas de reprise au niveau N après une mort, les portes jusqu'au niveau N sont déjà ouvertes.

| Porte | Se déverrouille à la fin de la | Contenu affiché |
|---|---|---|
| Porte ouest du bunker : couloir gauche (et la cuisine) | vague 1 | Planches, chargeurs, batterie |
| Porte est du bunker : couloir droit | vague 1 | Passage vers le stockage |
| Entrée du stockage | vague 2 | Planches, chargeurs, hache |
| Entrée de la salle du générateur | vague 3 | Le générateur : votre sortie |

Ce sont les points d'apparition autorisés par niveau qui empêchent les zombies d'arriver par une zone fermée (au niveau 1 : extérieur seulement).

**Pas de toit aux niveaux 1 et 2** : les trous du toit ne se barricadent pas. Aux deux premiers niveaux, tout zombie arrive donc par une fenêtre ou une porte que le joueur peut clouer ; le toit arrive au niveau 3.

**Une vague se termine toujours** : un zombie coincé (immobile 20 s alors qu'il devrait marcher) meurt seul, voir [Zombies](Zombies).

## Le générateur (`Generator`)

- Salle Générateur, au bout du couloir gauche, déverrouillée à la **fin de la vague 3** (le levier, lui, reste bloqué jusqu'au niveau 4).
- Avant le niveau 4, le panneau affiche « HORS SERVICE ».
- **Levier physique à ressort** (issue #111, `Lever`) : attraper la boule rouge (grip) et **abaisser la main** : le levier suit. Il faut le **tenir en bas 5 s**. Lâché, il remonte tout seul et la jauge **redescend** (à moitié de la vitesse de montée). Avant le niveau 4, il est bloqué en haut. Le panneau affiche « ABAISSEZ LE LEVIER et tenez-le en bas 5 s », puis « DÉMARRAGE… x % », et la boule passe du rouge à l'orange.
- À 100 % : le levier reste en bas, la boule devient verte, la lumière de la salle se rallume en chaud, un ronronnement de moteur démarre et le portail du jardin s'ouvre (la victoire vient ensuite, au passage du portail).
- Il faut donc tenir le levier **pendant que les zombies arrivent** : à vous de barricader avant.

## Son de lancement

Au démarrage de la scène (donc aussi après une défaite ou une victoire, qui relancent la partie), le `WaveManager` joue `Lancement_Partie.mp3` une fois. Mesuré dans l'éditeur : il dure 5,7 s et se termine pendant le compte à rebours de 15 s. Champ `startClip` / `startVolume` du `WaveManager`. S'il faut le jouer plus tard (par exemple au clic sur un écran « Jouer »), il suffit de déplacer l'appel hors de `Start()`.

## Début de vague : son et « VAGUE N » (journal 127)

À chaque début de vague (niveaux et mode survie), un **chuchotement** se fait entendre et **« VAGUE N »** apparaît en **lettres de sang** (police Nosifer, libre de droits) au milieu de la vue, puis disparaît. Tout dure **4 s**, la durée du son.

![Titre de vague](images/titre-vague.png)

| Moment | Son | Texte |
|---|---|---|
| 0 à 1 s | Le chuchotement monte | Fondu d'apparition |
| 1 à 2,5 s | Pleine voix | Bien visible (1,5 s) |
| 2,5 à 4 s | Le son s'éteint | Fondu de disparition |

- Script `WaveTitle` (créé par `WaveManager`, appelé dans `StartLevel`) : texte collé à la tête à 1,2 m, dessiné par-dessus le décor (jamais caché par un mur). Réglages : `fadeIn`, `hold`, `fadeOut`, `distance`, `color`, `volume`.
- Son : `Assets/Resources/Audio/Vague_Debut.ogg` ; police : Nosifer (OFL, usage commercial permis), rouge sang avec une ombre noire. Voir [Crédits des sons et polices](Credits-des-sons).
- L'annonce sur l'écran du bunker est toujours là ; l'alarme de début de vague a été retirée (10 novembre), seul le son de « VAGUE N » reste.
- Testé dans l'éditeur (capture). **Pas testé au casque** (taille et confort du texte collé à la vue).

## Écran d'annonces (issue #102)

Plus aucun texte ne suit le regard. Annonces et état sont affichés sur un **écran fixe** (2 × 0,8 m, fond vert sombre) au **mur sud du bunker**, au-dessus du râtelier à planches, entre les deux fenêtres : face au joueur au départ.
- **Annonce** (8 s, avec fondu, ambre) : début de niveau, fin de vague (+ zones ouvertes et leur contenu), victoire.
- **État** (en bas de l'écran) : « Niveau 2/4 · zombies : 3 » ; pendant la pause : « prochaine vague dans 30 s : réparez ! ».
- Hors du bunker, on n'a que le son de début de vague : l'écran n'est lisible que du bunker (choix de l'IA, un seul écran).

![Écran d'annonces au niveau 4](images/ecran_annonces_niveau4.png)

## Fichiers

| Fichier | Rôle |
|---|---|
| `Assets/Scripts/WaveManager.cs` | Enchaîne les niveaux, fait apparaître les zombies, pauses, victoire, textes sur l'écran fixe, alarme |
| `Assets/Scripts/ZoneGate.cs` | Porte verrouillée : blocage, panneau (avec le contenu de la zone), ouverture selon le niveau |
| `Assets/Scripts/Generator.cs` | Objectif : levier à tenir en bas, jauge, victoire |
| `Assets/Scripts/Lever.cs` | Levier physique (générateur, disjoncteur) |
| `Assets/Scripts/ProcAudio.cs` | Alarme à deux tons (`Alarm`), jouée seulement au déblocage du générateur (plus au début des vagues) |
| `Assets/Scripts/ZombieSpawner.cs` | Fait apparaître un zombie à un point donné, avec le niveau courant |
| `Assets/Scripts/ZombieLevels.cs` | PV et dégâts des zombies par niveau |
| `Assets/Editor/RoomBuilder.cs` | `BuildGatesAndGenerator` : crée les portes (avec leur contenu) et le levier du générateur ; `BuildAnnouncementScreen` : l'écran ; `BuildZombieSetup` : ajoute le `WaveManager` |

## Réglages (composant `WaveManager`, objet `ZombieSpawner`)

| Champ | Valeur actuelle |
|---|---|
| `levels` (zombies, intervalle, vitesse, maximum en même temps, points d'apparition, annonce) | voir tableau des niveaux |
| `firstDelay` | 15 s |
| `breakBetweenLevels` | 35 s (20 s avant le 7 octobre) |
| `lastLevelReinforcementEvery` / `lastLevelMaxAlive` | 15 s / 9 |
| `startLevel` | 1 (utile pour tester un niveau précis) |
| `screen` / `alarmVolume` | écran du mur sud / 45 % |

Le nombre de zombies, les durées et les points d'apparition sont des **propositions de l'IA** (non précisés dans la demande) : à ajuster selon le ressenti au casque.

## Limites connues

- Une 5e caméra couvre l'extérieur sud depuis le 19 octobre (voir [Caméras et disjoncteur](Cameras-et-disjoncteur)) ; toujours pas de caméra sur la salle du générateur.
- Le texte de l'écran (TextMesh) est vu de 4,5 m : lisible en capture, à vérifier au casque.
- Le joueur peut avancer dans les couloirs pendant qu'une vague est en cours ; rien ne l'en empêche une fois la porte ouverte.
- Pas de sauvegarde entre deux sessions : la reprise au niveau atteint ne vaut que juste après la mort (elle n'est pas gardée si on quitte le jeu).

## Niveau 4 : générateur bloqué au début (issue #120, 19 octobre)

Avant, on gagnait le niveau 4 en courant directement au levier. Maintenant le levier reste **bloqué en haut** tant que le joueur n'a pas :

- **abattu 6 zombies** pendant le niveau 4 (`WaveManager.generatorKills`), **ou**
- **tenu 60 s** dans le niveau 4 (`WaveManager.generatorDelay`).

| Où | Ce qui s'affiche |
|---|---|
| Panneau du générateur | « DÉMARRAGE BLOQUÉ — Éliminez 3 zombies ou tenez 42 s » (mis à jour 4 fois par seconde) |
| Écran d'annonces (statut) | « Générateur bloqué · 3 zombies à abattre ou 42 s » |
| Au déblocage | alarme courte + annonce « LE GÉNÉRATEUR EST PRÊT — Abaissez son levier et tenez-le 5 s » ; le panneau repasse à « ABAISSEZ LE LEVIER » |

L'annonce de début du niveau 4 le dit aussi. Les zombies éliminés par la sécurité « coincé » ne comptent pas. Testé dans l'éditeur (levier bloqué, puis débloqué après 6 zombies, textes vérifiés) ; pas au casque. Le nombre 6 est un choix de l'IA, à régler au playtest.

## Rééquilibrage du 20 octobre (journal 088)

### Points d'apparition pondérés (issue #123)

Chaque zombie part d'un point tiré au sort selon un poids par niveau (`WaveManager.SpawnWeights`, dans le code : un réglage s'applique sans reconstruire la scène). Avant : un tour fixe entre les points.

| Niveau | Extérieur sud | Couloir gauche | Couloir droit | Toit |
|---|---|---|---|---|
| 1 | 100 % | — | — | — |
| 2 | 40 % | 30 % | 30 % | — |
| 3 | 35 % | 25 % | 25 % | 15 % |
| 4 | 30 % | 22,5 % | 22,5 % | 25 % |

Le toit (non barricadable) pèse peu au niveau 3 et plus au niveau 4. Si les points d'un niveau sont changés dans la scène, on revient au tour fixe.

### Autres changements

| Réglage | Avant | Après |
|---|---|---|
| Soin au début de chaque pause | 0 | **+50 PV** (`breakHeal`) |
| Dégâts des zombies au niveau 4 | 50 % (2 coups) | **40 %** (3 coups), voir [Zombies](Zombies) |
| Générateur prêt (niveau 4) | poursuite seulement à 3,5 m si vu | **traque** : tous les zombies poursuivent le joueur hors du bunker (« Dehors, ILS VOUS TRAQUENT. ») |
| Annonce du niveau 1 | « Restez dans le bunker » | + « Balles rares : la hache et le pied de biche ne s'usent pas. » |
| Mort au niveau 2 ou plus | retour au niveau 1 | reprise au début du niveau atteint (`ResumeLevel`, 40 s pour se barricader, sans tutoriel, zones déjà passées ouvertes) |

### Mesures pour régler le jeu (playtest, issue #124)

Une ligne `[Bilan]` est écrite dans le log à chaque vague terminée, à la mort et à la victoire (au casque : `adb logcat -s Unity`). Exemple réel (éditeur) :

```
[Bilan] vague terminée · niveau 1 · temps 4 s · tués 1 (mêlée 0) · tirs 0 (tête 0) · dégâts reçus niveau 60 / total 60 · PV 40 · balles chargées 0 · dans l'arme 12 · difficulté Normal
```

Compteurs ajoutés à `GameStats` : éliminations à la mêlée, dégâts reçus (total et par niveau), balles mises dans l'arme par les chargeurs. Le bilan de l'écran de fin affiche aussi « (dont N à la mêlée) ».

Testé dans l'éditeur (mode Play) : fin de vague → ligne `[Bilan]` puis 40 → 90 PV ; `SkipToLevel(4)` + générateur prêt → traque ; mort au niveau 3 → la partie repart au niveau 3 sans tutoriel. **Pas testé au casque.**

## Passer l'attente avec B (PR #132, 20 octobre)

- Pendant la préparation avant la 1re vague et pendant les pauses entre deux vagues, **maintenir B (manette droite) 1 seconde** lance la vague tout de suite. Dans l'éditeur sans casque : touche Entrée.
- Il faut maintenir pour éviter un lancement par erreur ; après un passage, il faut relâcher B avant de pouvoir recommencer. Rien pendant le menu pause ni pendant le [Tutoriel](Tutoriel) (`WaveManager.Update` ne tourne pas tant que `Tutorial.Running`).
- L'écran d'annonces ajoute la ligne « Maintenir B : lancer la vague » pendant l'attente.
- Réglage : `skipHoldTime` (1 s) sur `WaveManager`. Code : `WaveManager.SkipPressed`, `VRInput.RightB`.
- Testé : compilation dans l'éditeur. **Pas testé au casque** (bouton B réel, lecture de la ligne sur l'écran).
