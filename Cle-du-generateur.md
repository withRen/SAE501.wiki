# Clé de la salle du générateur

*Ajoutée le 12/11/2026 — issue #165, journal 216.*

## Ce que voit et fait le joueur

- La salle du générateur s'ouvre après la vague 3 (niveau 4, voir [Niveaux et vagues](Niveaux-et-vagues)), mais sa porte a maintenant une **serrure** : il faut la **clé de la salle du générateur**, cachée sur le buffet de la cabane du jardin (le jardin est accessible dès le niveau 2 par la cuisine).
- **Sans la clé** : la poignée se saisit mais se relâche aussitôt, on entend la serrure, et le panneau de la porte affiche **« VERROUILLÉE — Il faut la clé de la salle du générateur »** (il clignote après l'essai). Sur PC, le même message apparaît en bas de l'écran ; le réticule indique « Porte verrouillée (il faut la clé) ».
- **Avec la clé en main** : au casque, saisir la poignée avec la clé dans l'autre main, ou approcher la clé de la poignée ; sur PC, viser la porte avec la clé en main et appuyer sur **E**. Son de déverrouillage, puis la porte s'ouvre normalement (voir [Portes](Portes)). Elle reste déverrouillée pour le reste de la partie.
- **Indication au casque** (journal 217) : une **serrure** est visible sous la poignée, avec une petite lueur ambre fixe dès que la salle est ouverte (sinon on ne la voit pas dans le noir). Quand on tient la clé à moins de 4 m de la porte encore verrouillée, la serrure **luit en ambre et pulse** (plus fort et plus vite en approchant), le panneau passe en ambre (« CLÉ EN MAIN — Approchez-la de la serrure (sous la poignée) ») et l'étiquette de la clé ajoute « → approchez-la de la serrure ». La clé déverrouille à moins de 25 cm de la serrure ou de la poignée.
- **Libellé** : quand on vise la clé ou qu'on la tient, « Clé de la salle du générateur » flotte au-dessus (au casque) ; sur PC le réticule dit « Prendre : Clé de la salle du générateur ».
- L'annonce de fin de vague 3 ajoute « (il faut la clé de la salle du générateur) ».

## Comment ça marche

1. `KeyItem` (sur `Cle_Jardin`) : nom affiché, étiquette en texte dans le monde, et `HeldByHand` (clé tenue dans une main, pas dans un emplacement).
2. `KeyLock` (sur `Porte_Generateur`) : relié à la porte (`HingedDoor.keyLock`), au panneau (`ZoneGate.sign`) et à la clé.
3. `HingedDoor` : tant que la serrure est fermée, la poignée saisie appelle `KeyLock.TryOpen()` ; si la clé n'est pas en main, la poignée est relâchée.
4. `DesktopPlayer` (PC) : E sur la porte appelle aussi `TryOpen()` avant de saisir la poignée.

| Règle | Valeur |
|---|---|
| Condition d'ouverture | niveau 4 atteint **et** clé déverrouillée |
| Clé « possédée » | tenue dans une main (pas d'inventaire dans le jeu) |
| Distance clé → serrure ou poignée pour déverrouiller (VR) | 0,25 m |
| Distance où la serrure pulse (clé en main) | 4 m |
| Lueur fixe sans la clé | 0,6 |
| Durée du message | 3 s (anti-rebond 0,4 s) |
| Son refusé / accepté | `ProcAudio.Clack` (×2) / `Resources/Audio/Porte_Deverrouillee` |

## Tenue de la clé (journal 221, issue #168)

La clé est tenue **par l'anneau** (point de prise `Prise_Cle`, 4,5 cm du centre), tige vers l'avant, à la verticale comme dans une serrure, au casque comme sur PC (pose PC dédiée en bas à droite de l'écran). Sur PC, ouvrir la porte avec la clé en main ne la fait plus tomber : voir [Portes](Portes).

## Multijoueur (coop)

- Chaque casque a sa propre clé et ses propres portes (comme avant). Le joueur qui déverrouille prévient l'hôte (`NetGame.KeyDoorRpc`) ; l'hôte passe la NetworkVariable `GeneratorDoorUnlocked` à vrai et **la porte est déverrouillée sur tous les casques**.
- Le message « verrouillée » reste local au joueur qui essaie.
- Duel : non concerné (les arènes n'ont pas cette porte).

### Sur PC

La main ne descend pas jusqu'à la serrure : avec la clé en main, le panneau dit « CLÉ EN MAIN — Visez la porte et appuyez sur E ». La clé en main est dessinée près de la caméra : son étiquette ne s'affiche qu'au survol (le réticule dit « Prendre : Clé de la salle du générateur »).

### Coop : risques examinés (journal 218)

| Risque | Verdict |
|---|---|
| Qui décide du déverrouillage | L'hôte (NetworkVariable écrite par lui seul) ; il refuse tant que la salle n'est pas ouverte chez lui |
| Joueur qui rejoint en cours de partie | Refusé par le jeu ; état appliqué à l'apparition de NetGame |
| Deux joueurs déverrouillent en même temps | Sans effet (idempotent) |
| Clé tenue par un autre joueur | Chaque casque a sa propre clé ; seules les mains locales comptent ; lueur, panneau et étiquette sont locaux |
| Serrure en double | Non : une serrure par casque, créée par la seule KeyLock de la scène |
| Nouvelle partie | Scène rechargée : tout repart verrouillé |
| Solo sans réseau | Sans effet |
| Porte ouverte chez l'un, fermée chez l'autre | Comportement existant de toutes les portes (non changé) |
| À tester à deux casques | Déverrouillage relayé, son chez l'autre joueur |

## Fichiers

`Assets/Scripts/KeyLock.cs`, `Assets/Scripts/KeyItem.cs`, `Assets/Scripts/HingedDoor.cs`, `Assets/Scripts/Desktop/DesktopPlayer.cs`, `Assets/Scripts/Net/NetGame.cs`, `Assets/Scripts/WaveManager.cs`, `Assets/Editor/RoomBuilder.cs` (ajout durable des deux composants), `Assets/Scenes/MainScene.unity`.

## Testé / pas testé

- **Testé dans l'éditeur** (mode Play, version PC, niveau 4 forcé) : refus sans clé (message PC, panneau), étiquette de la clé en main, déverrouillage avec la clé en main.
- **Testé** (journal 217) : lueur, panneau et étiquette avec la clé en main à 0,77 m de la serrure (capture).
- **Captures** (journal 218) : `docs/captures/cle_generateur/` du dépôt (non commitées) ; geste du casque simulé en déplaçant la main qui tient la clé : déverrouille à moins de 25 cm.
- **Pas testé** : au casque (taille et lisibilité réelles de l'indication) (poignée, geste de la clé), en coop réel sur deux machines. L'ouverture complète du battant après déverrouillage n'a pas été vue dans le test scripté (même comportement sur une porte non modifiée).

## Limites connues

- Il faut **tenir** la clé : si on la pose avant d'arriver à la porte, il faut la reprendre.
- Sur PC, la clé tombe de la main quand on saisit la poignée (la main droite se libère) ; elle n'est plus utile ensuite.
