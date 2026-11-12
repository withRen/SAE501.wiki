# Clé de la salle du générateur

*Ajoutée le 12/11/2026 — issue #165, journal 216.*

## Ce que voit et fait le joueur

- La salle du générateur s'ouvre après la vague 3 (niveau 4, voir [Niveaux et vagues](Niveaux-et-vagues)), mais sa porte a maintenant une **serrure** : il faut la **clé de la salle du générateur**, cachée sur le buffet de la cabane du jardin (le jardin est accessible dès le niveau 2 par la cuisine).
- **Sans la clé** : la poignée se saisit mais se relâche aussitôt, on entend la serrure, et le panneau de la porte affiche **« VERROUILLÉE — Il faut la clé de la salle du générateur »** (il clignote après l'essai). Sur PC, le même message apparaît en bas de l'écran ; le réticule indique « Porte verrouillée (il faut la clé) ».
- **Avec la clé en main** : au casque, saisir la poignée avec la clé dans l'autre main, ou approcher la clé de la poignée ; sur PC, viser la porte avec la clé en main et appuyer sur **E**. Son de déverrouillage, puis la porte s'ouvre normalement (voir [Portes](Portes)). Elle reste déverrouillée pour le reste de la partie.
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
| Distance clé → poignée pour déverrouiller (VR) | 0,25 m |
| Durée du message | 3 s (anti-rebond 0,4 s) |
| Son refusé / accepté | `ProcAudio.Clack` (×2) / `Resources/Audio/Porte_Deverrouillee` |

## Multijoueur (coop)

- Chaque casque a sa propre clé et ses propres portes (comme avant). Le joueur qui déverrouille prévient l'hôte (`NetGame.KeyDoorRpc`) ; l'hôte passe la NetworkVariable `GeneratorDoorUnlocked` à vrai et **la porte est déverrouillée sur tous les casques**.
- Le message « verrouillée » reste local au joueur qui essaie.
- Duel : non concerné (les arènes n'ont pas cette porte).

## Fichiers

`Assets/Scripts/KeyLock.cs`, `Assets/Scripts/KeyItem.cs`, `Assets/Scripts/HingedDoor.cs`, `Assets/Scripts/Desktop/DesktopPlayer.cs`, `Assets/Scripts/Net/NetGame.cs`, `Assets/Scripts/WaveManager.cs`, `Assets/Editor/RoomBuilder.cs` (ajout durable des deux composants), `Assets/Scenes/MainScene.unity`.

## Testé / pas testé

- **Testé dans l'éditeur** (mode Play, version PC, niveau 4 forcé) : refus sans clé (message PC, panneau), étiquette de la clé en main, déverrouillage avec la clé en main.
- **Pas testé** : au casque (poignée, geste de la clé), en coop réel sur deux machines. L'ouverture complète du battant après déverrouillage n'a pas été vue dans le test scripté (même comportement sur une porte non modifiée).

## Limites connues

- Il faut **tenir** la clé : si on la pose avant d'arriver à la porte, il faut la reprendre.
- Sur PC, la clé tombe de la main quand on saisit la poignée (la main droite se libère) ; elle n'est plus utile ensuite.
