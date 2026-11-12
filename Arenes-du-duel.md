# Arènes du duel 1v1

Le duel 1v1 (lobby multijoueur, carte de mode **DUEL**) se joue sur une des 2 cartes, choisie par l'hôte dans le panneau **CARTE DU DUEL** à droite du lobby (aperçu, nom, description). Le client voit la carte choisie sans pouvoir la changer. Voir aussi [Multijoueur](Multijoueur).

![Lobby](images/arenes/Lobby_selecteur_carte.png)

| Carte | Scène | Type | Taille | Style de jeu |
|---|---|---|---|---|
| ALVÉOLE 17 | `Arena1v1_Bunker` | Bunker | 34 × 26 m | brèche centrale, passerelles en hauteur |
| QUAI 9 | `Arena1v1_Quai` | Extérieur de nuit | 42 × 28 m | conteneurs, sacs de sable, longues vues pour le sniper |

## Règles de level design
- Saut de 0,75 m dans l'arène : on escalade jusqu'à **~1,05 m** (saut + marche de 0,35 m du CharacterController, mesuré par simulation).
- Couverts bas **1,2 m** (on tire par-dessus, on ne monte pas dessus), couverts hauts **≥ 2,2 m** ; objets bas (barils) jamais à côté d'un couvert qu'ils rendraient escaladable.
- Équité : symétrie centrale (la moitié de J2 est celle de J1 tournée de 180°). Aucune ligne de vue d'un spawn à l'autre.
- Quest : décor fusionné par matériau, aucune ombre temps réel, ≤ 8 lumières.

## Corrections d'Alvéole 17 (`Arena1v1Fixes.cs`)
| Problème | Correction |
|---|---|
| Dernière marche 0,40 m sous la passerelle (on ne montait qu'en sautant) | 11 marches régulières de 0,217 m |
| Caisse 0,95 m + pile 1,45 m contre le mur central : on montait sur le mur | caisse portée à 1,20 m |
| Ligne de vue spawn-à-spawn par la brèche (1,25 m) | écran de sas 2,4 m devant chaque spawn |
| Gravats avec collider : marchepieds, accrochages | sans collider |
| 5 socles « Pickup » vides | retirés |
| Flaque NW : maillage vide, matériau « Lit » par défaut | miroir de la flaque SE |
| Flaques blanches (reflet du ciel) | reflets coupés |
| Ombres « de soleil » dans un hall fermé | lumière principale sans ombres |
| Barils qui se traversent et rentrent dans un pilier, baril couché à travers un autre | barils refaits (16 faces, 64 triangles), posés au sol sans contact |
| Barrières cassées : plaques qui se croisent, faces vues de l'intérieur, 6 858 triangles | murs de béton fermés en 3 tronçons (2,2 / 1,76 / 1,32 m), UV en mètres |
| Hérissons et gravats qui flottent | reposés au sol |
| ~200 objets dessinés un par un | décor fusionné par matériau : 27 rendus, 18 236 triangles |

Reste : un joueur peut se percher sur la rampe d'une passerelle (sans nouvel angle de tir).

## Fichiers
`Assets/Scripts/Net/ArenaMaps.cs` (registre), `NetLobby.DuelMap`, `MainMenuArenas.cs` (panneau), `Assets/Editor/ArenaMapsBuilder.cs` (Quai 9 ; la carte hôpital « Bloc C » a été retirée), `ArenaKit.cs`, `Arena1v1Fixes.cs`, `ArenaCaptures.cs` (menu **SAE501 → Arènes 1v1**).

## Testé / non testé
- Testé (éditeur) : compilation, simulation des escaliers et des escalades, captures.
- **Non testé** : partie réseau réelle sur Quai 9, au casque (72 fps, lisibilité de nuit).

Le sniper du duel a une lunette grossissante : voir [Lunette du sniper](Lunette-du-sniper).

## Manches et HUD des scores (hotfix #160)

| État | Durée | Tir | Affichage |
|---|---|---|---|
| Gel | 1 s à l'arrivée + 3 s (3-2-1) | non | « PRÉPAREZ-VOUS », 3, 2, 1, « COMBATTEZ ! » |
| Manche active | jusqu'à la première mort | oui | chrono de la manche |
| Fin de manche | 4 s | non | « MANCHE GAGNÉE » (bleu) / « MANCHE PERDUE » (rouge) |
| Fin de match | 7 s puis retour au menu | non | « VICTOIRE » / « DÉFAITE » |

- Un seul point par manche : la première mort en manche active ; les suivantes sont ignorées. Un coup arrivé hors manche active est refusé par la victime ; un joueur mort ne tire plus.
- HUD (`NetDuelHud`) en haut de la vue, façon CS:GO : nom, score, pastilles des manches gagnées (toi en bleu, l'adversaire en rouge), « MANCHE n », chrono, « PREMIER À k ». Au casque il suit la tête avec un léger retard, sur PC il est fixe. Il remplace l'ancien tableau suspendu au centre de l'arène.
- Testé dans l'éditeur (hôte + adversaire simulé), pas à deux casques.

## Forfait, limite de joueurs, régénération (hotfix #163)

- Si l'adversaire quitte la partie (menu, casque éteint, Wi-Fi), celui qui reste gagne par forfait (« VICTOIRE · ADVERSAIRE PARTI »), puis retour au menu. Si c'est l'hôte qui part, le client revient au menu avec « L'adversaire (hôte) a quitté le duel ».
- Le duel ne peut pas être lancé avec plus de 2 joueurs dans le lobby (même forcé) : message rouge, bouton « forcer » masqué.
- Pas de régénération de vie en duel.

