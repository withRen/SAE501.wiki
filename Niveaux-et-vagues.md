# Niveaux, vagues et objectif (générateur)

Le jeu se déroule en **4 niveaux = 4 vagues**. À chaque niveau, une nouvelle partie de la carte s'ouvre, les zombies sont plus costauds et frappent plus fort. **Objectif final : activer le générateur** (niveau 4).

> État : testé dans l'éditeur Unity (enchaînement des niveaux, ouverture des portes, blocage du joueur, victoire). **Pas encore testé dans le casque** : équilibrage (nombre de zombies, durées) et confort du texte devant les yeux.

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
2. **Vague :** une annonce s'affiche (niveau, zone débloquée, objectif), les zombies apparaissent à l'intervalle prévu aux points autorisés (en tournant entre eux).
3. **Fin de vague :** quand tous les zombies du niveau sont apparus **et morts**, une **pause de 35 s** permet de réparer les barricades (voir [Planches et clous](Planches-et-clous)). Le quota de régénération de vie du joueur est remis à zéro.
4. **Niveau suivant :** les portes du niveau s'ouvrent, les zombies passent au niveau supérieur.
5. **Niveau 4 :** pas de fin de vague. Le joueur doit atteindre le générateur et l'activer.
6. **Victoire :** les zombies restants tombent, « GÉNÉRATEUR ACTIVÉ — Vous avez échappé ! », la scène redémarre après 12 s.
7. **Défaite :** si le joueur meurt, voir [Vignettage de dégâts](Vignettage-de-degats) : écran noir puis la scène redémarre (retour au niveau 1).

## Portes de zone

Chaque zone verrouillée est fermée par une [porte sur charnière](Portes) avec un **panneau rouge** « VERROUILLÉ — nom de la zone — (niveau N) ». Au bon niveau, la porte se **déverrouille** : le joueur l'ouvre en tirant la poignée. Tant qu'elle est fermée, le joueur **ne peut pas passer**.

| Porte | Niveau d'ouverture |
|---|---|
| Porte ouest du bunker : couloir gauche (et la cuisine) | 2 |
| Porte est du bunker : couloir droit | 2 |
| Entrée du stockage | 3 |
| Entrée de la salle du générateur | 4 |

Ce sont les points d'apparition autorisés par niveau qui empêchent les zombies d'arriver par une zone fermée (au niveau 1 : extérieur seulement).

**Pas de toit aux niveaux 1 et 2** : les trous du toit ne se barricadent pas. Aux deux premiers niveaux, tout zombie arrive donc par une fenêtre ou une porte que le joueur peut clouer ; le toit arrive au niveau 3.

**Une vague se termine toujours** : un zombie coincé (immobile 20 s alors qu'il devrait marcher) meurt seul, voir [Zombies](Zombies).

## Le générateur (`Generator`)

- Salle Générateur, au bout du couloir gauche, déverrouillée au **niveau 4**.
- Avant le niveau 4, le panneau affiche « HORS SERVICE ».
- **Maintenir** le bouton de démarrage (le sélectionner avec la main) pendant **5 s**. Si on lâche, la jauge **redescend** (à moitié de la vitesse de montée). Le panneau affiche « DÉMARRAGE… x % » et le bouton passe du rouge à l'orange.
- À 100 % : le bouton devient vert, la lumière de la salle se rallume en chaud, un ronronnement de moteur démarre et la victoire est déclenchée.
- Il faut donc tenir le bouton **pendant que les zombies arrivent** : à vous de barricader avant.

## Son de lancement

Au démarrage de la scène (donc aussi après une défaite ou une victoire, qui relancent la partie), le `WaveManager` joue `Lancement_Partie.mp3` une fois. Mesuré dans l'éditeur : il dure 5,7 s et se termine pendant le compte à rebours de 15 s. Champ `startClip` / `startVolume` du `WaveManager`. S'il faut le jouer plus tard (par exemple au clic sur un écran « Jouer »), il suffit de déplacer l'appel hors de `Start()`.

## Textes affichés au joueur

Collés devant la tête (petits, au centre pour les annonces, en bas pour l'état) :
- **Annonce** (6 s, avec fondu) : début de niveau, fin de vague, victoire.
- **État** : « Niveau 2/4 · zombies : 3 » ; pendant la pause : « prochaine vague dans 30 s : réparez ! ».

## Fichiers

| Fichier | Rôle |
|---|---|
| `Assets/Scripts/WaveManager.cs` | Enchaîne les niveaux, fait apparaître les zombies, pauses, victoire, textes |
| `Assets/Scripts/ZoneGate.cs` | Porte verrouillée : blocage, panneau, ouverture selon le niveau |
| `Assets/Scripts/Generator.cs` | Objectif : bouton à maintenir, jauge, victoire |
| `Assets/Scripts/ZombieSpawner.cs` | Fait apparaître un zombie à un point donné, avec le niveau courant |
| `Assets/Scripts/ZombieLevels.cs` | PV et dégâts des zombies par niveau |
| `Assets/Editor/RoomBuilder.cs` | `BuildGatesAndGenerator` : crée les portes et le générateur ; `BuildZombieSetup` : ajoute le `WaveManager` |

## Réglages (composant `WaveManager`, objet `ZombieSpawner`)

| Champ | Valeur actuelle |
|---|---|
| `levels` (zombies, intervalle, vitesse, maximum en même temps, points d'apparition, annonce) | voir tableau des niveaux |
| `firstDelay` | 15 s |
| `breakBetweenLevels` | 35 s (20 s avant le 7 octobre) |
| `lastLevelReinforcementEvery` / `lastLevelMaxAlive` | 15 s / 9 |
| `startLevel` | 1 (utile pour tester un niveau précis) |

Le nombre de zombies, les durées et les points d'apparition sont des **propositions de l'IA** (non précisés dans la demande) : à ajuster selon le ressenti au casque.

## Limites connues

- Les 4 caméras du fichier couvrent les couloirs, la cuisine et le stockage : pas de caméra sur l'extérieur sud ni sur la salle du générateur.
- Le joueur peut avancer dans les couloirs pendant qu'une vague est en cours ; rien ne l'en empêche une fois la porte ouverte.
- Pas de sauvegarde : mourir relance la partie au niveau 1.
