# Armes de mêlée

Le **pied-de-biche** et la **hache** frappent les zombies quand on les balance.

> État : testé dans l'éditeur Unity (coups simulés, dégâts par zone). **Pas encore testé au casque** (sensation du coup, vitesse minimale).

| Arme | Où | Tête | Torse | Jambes |
|---|---|---|---|---|
| Pied-de-biche | bunker, salle du générateur | 50 % | 25 % | 15 % |
| Hache | stockage, sous la table du bunker | 100 % | 50 % | 33 % |

(Pourcentage des 100 PV de base retirés par coup ; voir [Zombies](Zombies).) Contrairement au pistolet, **un coup à la tête ne tue pas d'office** : la hache retire 100 PV, ce qui tue un Rôdeur de niveau 1 mais pas un zombie plus résistant (2 coups au niveau 4).

- Un coup compte si la tête de l'arme bouge à plus de **1,6 m/s** (poser l'arme contre un zombie ne fait rien).
- **0,45 s** avant de pouvoir retoucher le même zombie.
- Arme en main pendant la pause : aucun effet.

Fichiers : `Assets/Scripts/MeleeWeapon.cs` ; armes créées par `RoomBuilder.BuildMelee`.

## Souffle seulement à l'attaque (journal 223, issue #169)

Avant, la vitesse de l'arme était mesurée dans le monde : marcher, se téléporter, tourner (rotation par crans, souris) faisait siffler la hache ou le pied de biche, et pouvait même compter comme un coup. Maintenant :

| Plateforme | Ce qui déclenche le souffle et le coup |
|---|---|
| Casque | La vitesse du **geste** par rapport au rig (position de l'extrémité recalculée depuis la manette, dans le repère du XR Origin) : la marche, la rotation et la téléportation ne comptent plus |
| PC | Seulement pendant l'**animation de frappe** (clic gauche) |

Les sons d'impact sur un zombie ne changent pas. En coop, les autres joueurs ne voient qu'une copie visuelle de l'arme : pas de son de leur côté. Testé dans l'éditeur (PC) : marche + rotation 5 s → 0 souffle ; 5 coups → 5 souffles. **Pas testé au casque.**
