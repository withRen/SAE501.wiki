# Mode survie (vagues infinies)

Deuxième mode de jeu, proposé par LeCapet (PR #133) et rééquilibré le 21 octobre 2026. Il n'y a ni générateur ni victoire : le but est de tenir le plus longtemps possible.

## Ce que voit et fait le joueur

1. Menu d'accueil, **SOLO** : la page « MODE DE JEU » propose **ÉVASION** (4 niveaux, le générateur comme objectif) et **VAGUES INFINIES**. Le record (vague et temps) s'affiche dès qu'une partie a été jouée. **◂ RETOUR** ramène au menu principal.
2. En partie, l'écran d'annonces affiche « Vague N · zombies : X · m:ss ». Le générateur affiche HORS SERVICE.
3. À la mort, le bilan affiche la vague atteinte et le temps de survie (« NOUVEAU RECORD ! » s'il est battu). On repart de la vague 1 : il n'y a pas de reprise au niveau atteint.

## Règles et valeurs (difficulté NORMAL)

Les vagues 1 à 4 reprennent celles d'Évasion. Au-delà, `WaveManager.BuildEndlessWave` prolonge la tendance de ces 4 vagues.

| Vague | Zombies | Vivants max | Vitesse | PV d'un zombie | Coups de hache à la tête | Coups pour mourir | Soin de pause | Balles de la radio |
|---|---|---|---|---|---|---|---|---|
| 4 | 15 + renforts pendant 60 s | 7 | ×1,2 | 200 | 2 | 3 | 50 | 12 |
| 5 | 18 | 8 | ×1,33 | 216 | 3 | 3 | 45 | 24 |
| 6 | 21 | 9 | ×1,43 | 232 | 3 | 3 | 40 | 24 |
| 8 | 27 | 11 | ×1,56 | 264 | 3 | 3 | 30 | 24 |
| 10 | 33 | 12 | ×1,62 | 296 | 3 | 3 | 20 | 36 |
| 12 | 39 | 13 | ×1,66 | 328 | 4 | 2 | 15 | 36 |
| 20 | 63 | 14 | ×1,70 | 456 | 5 | 2 | 15 | 36 |

- La tête tue toujours d'un coup : les PV supplémentaires ne comptent que pour le torse, les jambes et la mêlée.
- La pause raccourcit de 1,5 s par vague après la 4e, jusqu'à 20 s.
- La difficulté du menu multiplie le nombre de zombies et de zombies vivants (FACILE ×0,85, DIFFICILE ×1,2), en plus de ses effets habituels (dégâts, chargeurs de la carte, attente de la radio).

## Réglages (composant `WaveManager`)

| Champ | Défaut | Rôle |
|---|---|---|
| `endlessSpeedCap` | 1,7 | plafond de la vitesse |
| `endlessMaxAliveCap` | 14 | plafond de zombies vivants (à remonter après une mesure des i/s) |
| `endlessMinInterval` | 1,5 s | délai minimal entre deux apparitions |
| `endlessHpPerWave` / `endlessHpCap` | 0,08 / 2,5 | PV en plus par vague au-delà de la 4e, plafond |
| `endlessDamagePerWave` / `endlessDamageCap` | 0,04 / 1,5 | dégâts au joueur en plus par vague, plafond |
| `endlessBreakShrink` / `endlessBreakMin` | 1,5 / 20 s | pause plus courte par vague, minimum |
| `endlessHealShrink` / `endlessHealMin` | 5 / 15 PV | soin de pause en moins par vague, minimum |
| `endlessLastLevelReinforce` | 60 s | renforts pendant la vague 4 |
| `endlessRadioMagsFrom5` / `From10` | 2 / 3 | chargeurs livrés par la [Radio de ravitaillement](Radio-de-ravitaillement) |
| `forceEndless` | non | test : lancer la scène de jeu directement en survie |

## Fichiers

`WaveManager.cs` (vagues, soin, renforts), `GameStats.cs` (bilan et record `EndlessRecord`), `MainMenu.cs` (page des modes), `Generator.cs` (hors service), `Zombie.cs` (`ApplyEndlessScaling`), `SupplyRadio.cs`, `GameOverUI.cs` (pas de reprise).

## Ce qui est testé

- Éditeur : compilation sans erreur ; valeurs calculées à partir du code (tableau ci-dessus).
- **Pas testé au casque** : la page du menu, les i/s avec 12 à 14 zombies vivants, la vitesse des Coureurs (jusqu'à ≈ 3,4 m/s), la difficulté réelle.

## Limites connues

- La version PC ne passe pas par le menu d'accueil : elle lance toujours le mode Évasion.
- Les chargeurs de la carte ne réapparaissent pas : après la vague 4, seule la radio en apporte.
