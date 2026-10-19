# Fin de partie : bilan, victoire, mort

À la fin d'une partie, gagnée ou perdue, l'écran devient noir et affiche un **bilan** (issue #122).

> État : testé dans l'éditeur Unity en mode Play (captures de l'écran de mort et de l'écran de victoire, compteurs vérifiés par simulation). **Pas testé au casque** : lisibilité du texte à 1,5 m, gâchette pour rejouer.

## Ce que voit le joueur

- **Mort** : fondu au noir (1,2 s), « VOUS ÊTES MORT — Le signal n'a pas été envoyé... » en rouge.
- **Victoire** : le générateur démarre, la salle se rallume, les zombies tombent ; **4 s plus tard**, fondu au noir et « VOUS AVEZ ÉCHAPPÉ — Le générateur est en marche. » en ambre.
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
- La reprise au niveau atteint après une mort (issue #121) n'est pas faite : « rejouer » repart du niveau 1.

Voir aussi : [Niveaux et vagues](Niveaux-et-vagues) · [Retours de jeu](Retours-de-jeu)
