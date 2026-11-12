# Kills, mort et spectateur (multijoueur)

> Hotfix du 12 novembre 2026 (issue #155, journal 198 et 199). **Testé dans l'éditeur Unity en mode Play, sur PC et sans réseau** (coéquipier simulé). **Pas testé** : une vraie partie hôte + client, ni au casque.

## Ce que voient les joueurs

| Moment | Qui | Ce qu'il voit / entend |
|---|---|---|
| Une balle touche un joueur | le tireur | petite croix blanche au centre de la vue, « tic » aigu |
| Le joueur touché meurt | le tireur | croix **rouge** plus grande, deux notes montantes, « ÉLIMINÉ » + nom de la victime, vibration des deux manettes |
| Une mort | tout le monde | une ligne en haut de la vue pendant 4 s : « Rahim a éliminé Joueur 2 », ou « Joueur 2 est mort » (zombie, chute) |
| Sa propre mort | la victime | l'écran vire au rouge sombre, « TU ES MORT » et « Éliminé par … » (coop : « Tué par les zombies / Réapparition à la fin de la vague ») |
| | | version PC : la vue tombe au sol en basculant. **Au casque, la vue ne bouge pas** (pas de mouvement de caméra imposé, règle de confort) |
| La mort d'un autre | tout le monde | son personnage s'effondre en arrière (0,7 s, petit rebond), devient gris et lâche ce qu'il tenait ; il se relève à la manche suivante (duel) ou à sa réapparition (coop) |

### Spectateur (coop zombie seulement)

1. 2,5 s après sa mort, si un coéquipier est encore debout, le joueur mort le regarde « par-dessus l'épaule » (caméra derrière et au-dessus de sa tête, qui se rapproche si un mur est entre les deux).
2. **Au casque** : l'image s'affiche sur un grand écran flottant (1,5 m de large, à 1,5 m) qui suit doucement le regard. **Sur PC** : en plein écran.
3. **A / X** (casque), **clic gauche / Espace** (PC) : coéquipier suivant. Si celui qu'on regarde tombe, on passe tout seul à un autre.
4. Le joueur mort ne peut plus se déplacer (marche, téléportation, saut coupés).
5. **Fin de la vague** : il réapparaît **vie pleine** à son point d'arrivée dans le bunker (lieu sûr : la pause commence).
6. Fin de partie seulement quand **tous** les joueurs sont morts en même temps (bilan « L'ÉQUIPE EST TOMBÉE »).

Le **solo** ne change pas (écran de fin). En **duel 1v1**, pas de spectateur : la manche suivante démarre 4 s après la mort.

## Nom des joueurs

En **duel 1v1**, l'étiquette au-dessus de l'adversaire est masquée (hotfix #159) ; le nom reste dans le fil des éliminations et sur les écrans de kill et de mort. En coop, l'étiquette reste.

Le nom affiché (lobby, étiquette au-dessus de l'avatar, éliminations, spectateur) vient, dans l'ordre :

1. du **compte Meta** (Meta Platform SDK : `Core.AsyncInitialize`, `Entitlements.IsUserEntitledToApplication`, `Users.GetLoggedInUser`) ;
2. sinon du **nom donné au casque** dans l'appli Meta Horizon (réglage Android `device_name`), s'il n'est pas juste « Quest 3 » ;
3. sinon « Joueur N » (version PC, éditeur, échec).

**À savoir** : le projet n'a pas encore d'**App ID Meta**. Sans lui, l'étape 1 est sautée. Pour l'activer : créer l'appli sur le tableau de bord développeur Meta, coller l'App ID dans Unity (Meta → Platform → Edit Settings, champ Quest), et installer l'APK depuis une chaîne de diffusion de l'appli (sinon la vérification d'achat échoue → repli).

## Comment ça marche

| Étape | Script | Détail |
|---|---|---|
| Coup sur un joueur | `PlayerHitbox` → `NetPlayer.TakeShotDamage` | le casque du tireur envoie `HitRpc(dégâts, position, tireur)` au casque de la victime, et affiche la croix blanche |
| Mémoire du tueur | `NetPlayer.HitRpc` | la victime retient le dernier tireur (5 s) |
| Mort | `NetPlayer.OnLocalDied` → `DiedRpc(tueur)` | envoyé à tous : fil des éliminations, croix rouge chez le tueur, écran de mort chez la victime (`NetKillFx`) |
| Chute du personnage | `NetPlayer` (vie à 0) → `PlayerAvatar.SetFallen` | corps figé (Animator à vitesse 0) qui bascule autour des pieds |
| Spectateur | `NetSpectator` | caméra supplémentaire (URP, sans ombres) : texture 960×540 sur un écran au casque, plein écran sur PC |
| Réapparition | `NetGame.OnBreakStarted` → `ReviveLocal` | `NetPlayer.RespawnAtStart` puis `PlayerHealth.Revive(vie max)` |
| Nom | `PlayerName`, `NetLobby.Entry.name`, `NetPlayer.Name` | chaînes de 64 octets synchronisées |

## Valeurs

| Réglage | Valeur | Où |
|---|---|---|
| Durée de la croix (touche / kill) | 0,25 s / 0,9 s | `NetKillFx.Hit`, `Kill` |
| Texte « ÉLIMINÉ » | 1,8 s | `NetKillFx.Kill` |
| Fil des éliminations | 3 lignes, 4 s chacune | `NetKillFx.Feed` |
| Tueur retenu après le dernier coup | 5 s | `NetPlayer.OnLocalDied` |
| Délai avant le spectateur | 2,5 s | `NetPlayer.SpectateSoon` |
| Chute du personnage | 0,7 s, 84° | `PlayerAvatar.Fall` |
| Vie à la réapparition (coop) | 100 % | `NetGame.ReviveLocal` |

## Fichiers

- `Assets/Scripts/Net/NetKillFx.cs`, `Assets/Scripts/Net/NetSpectator.cs`, `Assets/Scripts/Net/PlayerName.cs` (nouveaux)
- `Assets/Scripts/Net/NetPlayer.cs`, `NetGame.cs`, `NetLobby.cs`, `Assets/Scripts/PlayerAvatar.cs`, `Assets/Scripts/MainMenuMulti.cs`

## Limites connues

- Pas testé en vraie partie réseau ni au casque.
- L'écran du spectateur coûte un second rendu de la scène (960×540, sans ombres) pendant qu'on est mort : à surveiller au casque (72 i/s).
- Le son du spectateur reste celui de l'endroit où l'on est mort.
- L'étiquette du joueur mort reste à la hauteur de sa vraie tête (au-dessus du corps couché).

Voir aussi : [Multijoueur](Multijoueur), [Arènes du duel](Arenes-du-duel), [Déplacement](Deplacement).
