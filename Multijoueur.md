# Multijoueur (coop en réseau local)

Mode coopératif ajouté le 10 novembre 2026 sur la branche `feature/multijoueur`. **Il n'est pas dans le build rendu tant que l'équipe ne l'a pas testé sur deux casques.** De 2 à 4 joueurs jouent ensemble en **Vagues infinies**, sur le même Wi-Fi, sans Internet ni serveur à installer.

## Ce que voient et font les joueurs

1. Menu d'accueil, **MULTIJOUEUR** :
   - **HÉBERGER** : ce casque (ou le PC) crée la partie. Le lobby s'ouvre et affiche l'adresse IP de l'hôte.
   - **REJOINDRE** : la liste des parties trouvées sur le Wi-Fi apparaît en 1 à 2 s (« PARTIE DE Quest 3 · 1/4 »). On vise une partie et on valide.
2. **LOBBY** : la liste des joueurs (Joueur 1 = l'hôte, Joueur 2…). Chacun appuie sur **PRÊT**. Quand tout le monde est prêt (2 joueurs au moins), un compte à rebours de 5 s démarre, puis tout le monde arrive dans le bunker. Repasser en PAS PRÊT, ou un départ, annule le compte à rebours.
3. **En partie** : chaque joueur voit les autres sous forme d'avatar simple (tête, visière, mains, étiquette « J2 ») de sa couleur (J1 ambre, J2 bleu, J3 vert, J4 rose). Les zombies attaquent le joueur vivant le plus proche. Les barricades sont partagées : une planche posée, clouée, retirée ou arrachée l'est chez tout le monde.
4. **À terre** : un joueur tombé voit « TU ES MORT », son personnage s'effondre (gris), puis il regarde un coéquipier vivant (spectateur) et réapparaît vie pleine à la fin de la vague. La partie continue tant qu'un joueur est debout. Détails : [Kills, mort et spectateur](Kills-mort-et-spectateur).
5. **Fin** : quand tous les joueurs sont à terre en même temps, tout le monde voit le bilan « L'ÉQUIPE EST TOMBÉE » : score d'équipe, vague atteinte, temps, puis une ligne par joueur. **QUITTER LA PARTIE** ramène au menu. Si l'hôte quitte, la partie s'arrête pour tous.
6. **Fin d'un duel** (hotfix #157) : chaque joueur ferme la session réseau puis revient au menu. Avant, la session restait ouverte en arrière-plan et le HÉBERGER suivant affichait « Impossible d'ouvrir le port 7777 ». HÉBERGER ou REJOINDRE pendant qu'une session est encore ouverte la ferme et réessaie tout seul (3 s au plus). Testé dans l'éditeur, pas au casque.
7. **Numéros des joueurs** (hotfix #158) : chaque joueur prend le premier numéro libre parmi les joueurs présents (Joueur 1, Joueur 2…), la liste est remise à zéro à chaque session. En duel, le côté d'apparition et le score suivent le rang du joueur (1er côté Ouest, 2e côté Est) : jamais les deux du même côté. Testé dans l'éditeur, pas à deux casques.

## Scores

| Action | Points (au joueur) |
|---|---|
| Zombie éliminé | 100 |
| … d'un tir à la tête | +50 |
| … à la mêlée | +25 |
| Planche posée sur une ouverture (nouvelle pose) | 20 |

**Score d'équipe** = somme des scores des joueurs + **500 par vague terminée**. Il s'affiche sous le statut de l'écran du bunker (« ÉQUIPE 4 200 · J1 2 500 · J2 1 700 ») et dans le bilan. Le record du mode survie solo n'est pas modifié par une partie à plusieurs.

## Comment ça marche

L'**hôte** fait tourner le vrai jeu : vagues (`WaveManager`), zombies (IA, NavMesh) et dégâts. Les autres casques affichent ce que l'hôte leur envoie.

| Élément | Qui décide | Comment c'est envoyé |
|---|---|---|
| Vagues, écran d'annonces, soin de pause, portes de zone | l'hôte | `NetGame` relaie les événements de `WaveManager` (annonce, statut, début de vague, pause) |
| Zombies | l'hôte | création (type, position), positions 15 fois par seconde, coups, morts. Chez les clients, les zombies sont des « marionnettes » sans IA (`Zombie.MakePuppet`) |
| Tirs et coups de mêlée d'un client | l'hôte | le client vise et voit l'impact tout de suite, puis envoie « zombie n°, zone » à l'hôte, qui applique les dégâts et crédite le tireur |
| Vie d'un joueur | son casque | l'hôte a un « double » de chaque joueur distant (`PlayerHealth.CreateProxy`) que les zombies visent ; un coup reçu est envoyé au casque du joueur |
| Planches (posée, clouée, retirée, arrachée) | celui qui agit | chaque planche a un numéro identique sur tous les casques (chemin dans la scène, générée par code) |
| Poussière avant une chute par le toit | l'hôte | relayée aux clients |
| Pistolet, chargeurs, marteau, lampe, radio, portes | chaque casque | **pas partagés** : chacun a les siens |

Bibliothèque réseau : **Netcode for GameObjects 2.13.3** et Unity Transport (UDP 7777). Découverte des parties : diffusion UDP sur le port 47777 (`LanDiscovery`).

## Mise en place le jour de la démo

1. **Réseau** : partage de connexion d'un téléphone, ou petit routeur. Le Wi-Fi de l'IUT (eduroam) isole souvent les appareils entre eux et les casques ne se verraient pas.
2. **Même APK sur tous les casques** : une version différente est refusée à la connexion (« Version différente »).
3. Casque A : MULTIJOUEUR → HÉBERGER. Casque B : MULTIJOUEUR → REJOINDRE → la partie de A → valider. Puis PRÊT des deux côtés.
4. Le PC (éditeur ou version PC) peut héberger ou rejoindre comme un casque. Au premier lancement, macOS demande d'autoriser les connexions entrantes.

### Tester sans casque (deux fenêtres sur un Mac)

Arguments de lancement (`NetAutoStart`) : `-nethost` (héberger), `-netjoin 127.0.0.1` (rejoindre), `-netready` (se mettre prêt), `-netsolo` (l'hôte peut lancer seul).

```
open -n Escapor.app --args -pc -netjoin 127.0.0.1 -netready
```

## Fichiers

| Fichier | Rôle |
|---|---|
| `Assets/Scripts/Net/NetSession.cs` | héberger, rejoindre, quitter ; approbation (version, partie lancée, 4 joueurs au plus) |
| `Assets/Scripts/Net/LanDiscovery.cs` | découverte des parties sur le Wi-Fi (verrou multicast sur Android) |
| `Assets/Scripts/Net/NetLobby.cs` | lobby : joueurs, PRÊT, compte à rebours, chargement de la scène pour tous |
| `Assets/Scripts/Net/NetGame.cs` | la partie : zombies, tirs, planches, vagues, scores, fin |
| `Assets/Scripts/Net/NetPlayer.cs` | avatar, vie, double visé par les zombies chez l'hôte |
| `Assets/Scripts/Net/NetAutoStart.cs` | lancement par arguments (tests) |
| `Assets/Scripts/MainMenuMulti.cs` | pages HÉBERGER / REJOINDRE / LOBBY du menu |
| `Assets/Editor/NetPrefabsBuilder.cs` | menu **SAE501 → Build Net Prefabs** : prefabs de `Assets/Resources/Net` |
| `Tools/multijoueur/patch_meta_ngo.sh` | correctif du Meta XR SDK 205 (voir Limites) |
| Modifiés | `Zombie`, `ZombieSpawner`, `PlayerHealth`, `WaveManager`, `Plank`, `Opening`, `GameOverUI`, `PauseMenu`, `Tutorial`, `MainMenu`, `AndroidManifest.xml` (Internet, multicast) |

En solo, rien ne change : aucun de ces scripts n'agit tant qu'aucune partie réseau n'est lancée.

## Ce qui est testé et ce qui ne l'est pas

**Testé dans l'éditeur (version PC, hôte seul avec `-netsolo`)** : compilation sans erreur ; HÉBERGER ; la partie est trouvée par la découverte Wi-Fi ; PRÊT → compte à rebours → MainScene chargée pour l'hôte ; avatar et score créés ; vague 1 lancée ; zombie tué d'un tir à la tête = 150 points ; marionnette de zombie créée et pilotée ; le double d'un joueur distant transmet bien le coup reçu et compte comme mort quand sa vie tombe à 0.

**Pas encore testé** : un vrai client connecté (deuxième fenêtre ou deuxième casque), donc ni les marionnettes chez un client, ni les tirs d'un client, ni les planches partagées, ni la fin de partie à plusieurs. **Rien n'a été essayé au Quest.**

## Limites connues

- **Correctif Meta** : le Meta XR SDK 205 contient du code qui ne compile pas sous Unity 6.6 dès que Netcode est installé (`SceneListenerNGO.cs`). Après un clone ou un dossier `Library` effacé, lancer `Tools/multijoueur/patch_meta_ngo.sh` puis revenir dans Unity.
- Objets non partagés : on ne voit pas le pistolet des autres ni leurs tirs ; chacun trouve ses propres chargeurs et appelle sa propre radio.
- Portes : une porte ouverte par un joueur ne l'est pas chez les autres ; un zombie qui enfonce une porte chez l'hôte la traverse chez les clients.
- Seul l'hôte peut passer l'attente entre deux vagues (maintenir B).
- Pas de pause en multijoueur : le menu s'ouvre mais le temps continue.
- Pas de tutoriel en multijoueur. Mode Évasion non disponible à plusieurs.
- Charge de l'hôte (IA de 14 zombies + rendu) : pas mesurée au Quest.

## Victoire en coop Évasion (hotfix #161)

- Le générateur ouvre le portail du jardin. Chaque joueur qui le franchit est noté « sorti » par l'hôte : les zombies ne le visent plus, il voit « TU ES SORTI · ATTENDS TON ÉQUIPE ».
- **Victoire quand tous les joueurs vivants sont sortis.** Un joueur mort (spectateur ; pas de réapparition pendant l'évasion) ou déconnecté n'est plus attendu ; si le dernier joueur resté dedans meurt, ceux qui sont sortis gagnent. Si tout le monde meurt : défaite d'équipe.
- Tout le monde voit le compteur « PORTAIL : x/y joueurs sortis ». La victoire (cinématique et bilan) s'affiche chez tous en même temps.
- Solo : inchangé (victoire dès qu'on passe le portail).
- Testé : la règle par simulation, le chemin hôte et le solo dans l'éditeur ; pas à deux casques.

## Corrections de l'audit (hotfix #163)

- **Pas de tir ami en coop** : un tir sur un coéquipier ne fait rien (les coups entre joueurs ne comptent qu'en duel).
- **Joueur mort** (coop et duel) : il lâche ce qu'il tient (le pistolet retourne à son holster s'il est libre) et ses mains ne font plus rien (mêlée, levier, planches, ramassage, tir) jusqu'à sa réapparition.
- **Pendant l'évasion**, le joueur mort lit « Tes coéquipiers doivent passer le portail » (il n'y a plus de fin de vague).
- **Lobby** : le délai de 12 s ne renvoie plus au menu un casque qui charge la partie (seulement si la connexion n'a jamais abouti).
- Testé dans l'éditeur, pas à deux casques. Rapport complet : `docs/analyses/Audit_multijoueur_2026-11-12.md`.

