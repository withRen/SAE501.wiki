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
2. **Vague :** une **alarme** à deux tons retentit (2,4 s, entendue partout, même hors du bunker) et l'annonce s'affiche sur l'**écran du bunker** (niveau, zones ouvertes et ce qu'elles contiennent, objectif) ; les zombies apparaissent à l'intervalle prévu aux points autorisés (en tournant entre eux).
3. **Fin de vague :** quand tous les zombies du niveau sont apparus **et morts**, une **pause de 35 s** permet de réparer les barricades (voir [Planches et clous](Planches-et-clous)). Le quota de régénération de vie du joueur est remis à zéro.
4. **Niveau suivant :** les portes du niveau s'ouvrent, les zombies passent au niveau supérieur.
5. **Niveau 4 :** pas de fin de vague. L'annonce dit où aller et quoi faire : « Le GÉNÉRATEUR est ouvert : porte ouest, couloir gauche, tout au bout après la cuisine. Abaissez son levier, tenez 5 s. » (issue #107)
6. **Victoire :** les zombies restants tombent, « GÉNÉRATEUR ACTIVÉ — Vous avez échappé ! », puis l'écran de fin avec le bilan ([Fin de partie](Fin-de-partie)).
7. **Défaite :** si le joueur meurt, voir [Vignettage de dégâts](Vignettage-de-degats) : écran noir puis la scène redémarre (retour au niveau 1).

## Portes de zone

Chaque zone verrouillée est fermée par une [porte sur charnière](Portes) avec un **panneau rouge** « VERROUILLÉ — nom de la zone — contenu — (niveau N) ». Le contenu dit ce que le joueur gagne à y aller (issue #106) ; il est repris dans l'annonce du niveau qui ouvre la zone (« OUVERT : Stockage · Planches, chargeurs, hache · »). Au bon niveau, la porte se **déverrouille** : le joueur l'ouvre en tirant la poignée. Tant qu'elle est fermée, le joueur **ne peut pas passer**.

| Porte | Niveau d'ouverture | Contenu affiché |
|---|---|---|
| Porte ouest du bunker : couloir gauche (et la cuisine) | 2 | Planches, chargeurs, batterie |
| Porte est du bunker : couloir droit | 2 | Passage vers le stockage |
| Entrée du stockage | 3 | Planches, chargeurs, hache |
| Entrée de la salle du générateur | 4 | Le générateur : votre sortie |

Ce sont les points d'apparition autorisés par niveau qui empêchent les zombies d'arriver par une zone fermée (au niveau 1 : extérieur seulement).

**Pas de toit aux niveaux 1 et 2** : les trous du toit ne se barricadent pas. Aux deux premiers niveaux, tout zombie arrive donc par une fenêtre ou une porte que le joueur peut clouer ; le toit arrive au niveau 3.

**Une vague se termine toujours** : un zombie coincé (immobile 20 s alors qu'il devrait marcher) meurt seul, voir [Zombies](Zombies).

## Le générateur (`Generator`)

- Salle Générateur, au bout du couloir gauche, déverrouillée au **niveau 4**.
- Avant le niveau 4, le panneau affiche « HORS SERVICE ».
- **Levier physique à ressort** (issue #111, `Lever`) : attraper la boule rouge (grip) et **abaisser la main** : le levier suit. Il faut le **tenir en bas 5 s**. Lâché, il remonte tout seul et la jauge **redescend** (à moitié de la vitesse de montée). Avant le niveau 4, il est bloqué en haut. Le panneau affiche « ABAISSEZ LE LEVIER et tenez-le en bas 5 s », puis « DÉMARRAGE… x % », et la boule passe du rouge à l'orange.
- À 100 % : le levier reste en bas, la boule devient verte, la lumière de la salle se rallume en chaud, un ronronnement de moteur démarre et la victoire est déclenchée.
- Il faut donc tenir le levier **pendant que les zombies arrivent** : à vous de barricader avant.

## Son de lancement

Au démarrage de la scène (donc aussi après une défaite ou une victoire, qui relancent la partie), le `WaveManager` joue `Lancement_Partie.mp3` une fois. Mesuré dans l'éditeur : il dure 5,7 s et se termine pendant le compte à rebours de 15 s. Champ `startClip` / `startVolume` du `WaveManager`. S'il faut le jouer plus tard (par exemple au clic sur un écran « Jouer »), il suffit de déplacer l'appel hors de `Start()`.

## Écran d'annonces (issue #102)

Plus aucun texte ne suit le regard. Annonces et état sont affichés sur un **écran fixe** (2 × 0,8 m, fond vert sombre) au **mur sud du bunker**, au-dessus du râtelier à planches, entre les deux fenêtres : face au joueur au départ.
- **Annonce** (8 s, avec fondu, ambre) : début de niveau (+ zones ouvertes et leur contenu), fin de vague, victoire.
- **État** (en bas de l'écran) : « Niveau 2/4 · zombies : 3 » ; pendant la pause : « prochaine vague dans 30 s : réparez ! ».
- Hors du bunker, on n'a que l'alarme : l'écran n'est lisible que du bunker (choix de l'IA, un seul écran).

![Écran d'annonces au niveau 4](images/ecran_annonces_niveau4.png)

## Fichiers

| Fichier | Rôle |
|---|---|
| `Assets/Scripts/WaveManager.cs` | Enchaîne les niveaux, fait apparaître les zombies, pauses, victoire, textes sur l'écran fixe, alarme |
| `Assets/Scripts/ZoneGate.cs` | Porte verrouillée : blocage, panneau (avec le contenu de la zone), ouverture selon le niveau |
| `Assets/Scripts/Generator.cs` | Objectif : levier à tenir en bas, jauge, victoire |
| `Assets/Scripts/Lever.cs` | Levier physique (générateur, disjoncteur) |
| `Assets/Scripts/ProcAudio.cs` | Alarme de début de vague (`Alarm`) |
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
- Pas de sauvegarde : mourir relance la partie au niveau 1.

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
