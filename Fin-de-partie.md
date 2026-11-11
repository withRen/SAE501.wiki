# Fin de partie : bilan, victoire, mort

À la fin d'une partie, gagnée ou perdue, l'écran devient noir et affiche un **bilan** (issue #122).

> État : testé dans l'éditeur Unity en mode Play (captures de l'écran de mort et de l'écran de victoire, compteurs vérifiés par simulation). **Pas testé au casque** : lisibilité du texte à 1,5 m, gâchette pour rejouer.

## Ce que voit le joueur

- **Mort** : le joueur s'effondre (voir [Cinématiques](Cinematiques)), puis fondu au noir (1,2 s), « VOUS ÊTES MORT — Le signal n'a pas été envoyé... » en rouge.
- **Victoire** (11 novembre, journaux 176-178) : le générateur ouvre le portail du jardin ; le joueur le franchit, les zombies tombent ; 1,2 s plus tard, fondu au noir et vidéo de fin (voir [Cinématiques](Cinematiques)). À la moitié de la vidéo, le bilan apparaît par-dessus : titre « **VICTOIRE** » (sans sur-titre), sous-titre « Vous avez réussi à vous enfuir. ». Panneau élargi à 1,84 m (avant 1,52 m : le titre débordait), encadré du bilan et boutons élargis d'autant.
- Sous le titre, le bilan :

```
— BILAN —
Zombies éliminés : 23
Tirs à la tête : 34 %  (12 sur 35 tirs)
Planches posées : 9
Niveau atteint : 4 / 4
Temps total : 11 min 42 s

Gâchette : rejouer
```

- **Rejouer** : gâchette (après 3 s, pour ne pas passer le bilan en tirant), sinon la partie se relance seule au bout de 15 s.
- **Reprise au niveau atteint** (issue #121, 20 octobre) : après une mort au **niveau 2 ou plus**, le bas de l'écran dit « Gâchette : reprendre au niveau N — Maintenir B : recommencer au niveau 1 ». La gâchette (ou l'attente de 15 s) recharge la scène au début du niveau N : **pas de tutoriel**, les zones des niveaux déjà passés sont ouvertes, les barricades sont remises à zéro et une annonce « REPRISE AU NIVEAU N » laisse **40 s** pour se barricader (`WaveManager.resumeDelay`). Maintenir B **1 s** (`GameOverUI.restartHold`) recommence au niveau 1. Mort au niveau 1 et victoire : « Gâchette : rejouer » comme avant. Le bilan repart à zéro à la reprise.
- Le bilan indique aussi les éliminations à la mêlée (« Zombies éliminés : 23 (dont 5 à la mêlée) »).

## Règles de comptage (`GameStats`)

| Valeur | Ce qui compte | Ce qui ne compte pas |
|---|---|---|
| Zombies éliminés | tués par une balle ou une arme de mêlée | zombie « coincé » éliminé par sécurité, zombies tombés à la victoire, tutoriel |
| Tirs à la tête | balles qui touchent une tête **/ balles tirées** (précision) | clic à vide |
| Planches posées | chaque planche posée sur une ouverture par le joueur ; une planche reprise et reposée sans quitter l'emplacement compte une fois | planches déjà clouées au début |
| Niveau atteint | niveau de la vague en cours | — |
| Temps total | temps des vagues, depuis le compte à rebours de la 1re | tutoriel, menu pause |

Les compteurs repartent à zéro à chaque nouvelle partie (`WaveManager.Awake`).

## Fichiers

| Fichier | Rôle |
|---|---|
| `Assets/Scripts/GameStats.cs` | Compteurs et texte du bilan |
| `Assets/Scripts/GameOverUI.cs` | Fondu, titre, bilan, rejouer (mort et victoire) |
| `Assets/Scripts/WaveManager.cs` | Temps de jeu, appel de l'écran de victoire |

## Réglages (`GameOverUI`)

| Champ | Valeur |
|---|---|
| `restartDelay` | 15 s |
| `minReadTime` | 3 s |
| `victoryDelay` | 4 s |

## Limites connues

- Pas de meilleur score enregistré d'une partie à l'autre.
- Le texte est attaché à la tête (comme l'ancien « Game Over ») : c'est un écran noir fixe, pas un mouvement de caméra imposé.
- La reprise n'est pas gardée si on quitte le jeu. Testée dans l'éditeur (mort au niveau 3 → rechargement, départ au niveau 3, zones du niveau 2 ouvertes, pas de tutoriel) ; **pas testée au casque** (gâchette, maintien de B).

Voir aussi : [Niveaux et vagues](Niveaux-et-vagues) · [Retours de jeu](Retours-de-jeu)
