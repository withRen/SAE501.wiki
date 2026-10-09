# Musique de fond

Deux musiques accompagnent la partie et **s'enchaînent l'une après l'autre, en boucle** : piste 1, piste 2, piste 1, piste 2…

> État : testé dans l'éditeur Unity (voir « Vérification »). **Pas encore écouté dans le casque** : le volume est à régler à l'oreille.

## Ce que fait le joueur / ce qu'il entend

- La musique démarre dès le lancement de la scène, et **continue tout au long de la partie**, sans coupure entre les vagues.
- À la fin d'une piste, la suivante commence **sans blanc** ; après la piste 2, retour à la piste 1.
- Volume réglé par le curseur **Musique** des [paramètres](Menus) (6/10 par défaut = volume 0,96). Depuis le 8 octobre, elle **ne dépend plus** du volume des effets : elle est nettement plus forte qu'avant (≈ ×2,7).
- Elle n'est **pas spatialisée** : elle vient de partout, comme une ambiance.

## Menu d'accueil

Le menu d'accueil a sa propre musique, `Musique_Menu.mp3`, jouée **en boucle** tant que la scène du menu est active (voir [Menus](Menus)).

## Les pistes

| Ordre | Fichier | Durée |
|---|---|---|
| 1 | `Assets/Audio/Music/Musique_Principale_1.mp3` | 2 min 12 |
| 2 | `Assets/Audio/Music/Musique_Principale_2.mp3` | 1 min 56 |

Ajouter une troisième piste : la glisser dans `Assets/Audio/Music/` et l'ajouter à la liste `BuildMusic` de `RoomBuilder.cs`.

## Comment ça marche (`MusicPlayer`)

Réécrit le 8 octobre (l'ancienne version programmait les pistes sur l'horloge audio, qui continuait pendant le menu pause : la musique se décalait ou s'arrêtait).

1. **Un seul lecteur audio**. Après 0,5 s, il lance la piste 1.
2. Quand la piste se termine, il lance la suivante (1, 2, 1, 2…, sans fin). Une seule piste (menu d'accueil) : lecture en boucle.
3. Pendant le **menu pause** (son en pause), il attend sans passer à la piste suivante.

### Piège rencontré : la sortie audio qui s'endort

Le projet active **« Enable Output Suspension »** (réglage Audio de Unity, utile sur mobile) : quand aucun son ne joue, la sortie audio est **coupée et l'horloge audio est figée**. La première version lançait la piste 1 avec `PlayScheduled` : dans cet état, l'horloge n'avançait pas et **la musique ne démarrait jamais**. Corrigé : la première piste démarre par un `Play()` normal, qui réveille l'audio ; seules les suivantes sont programmées. À garder en tête pour tout futur son programmé.

## Vérification (éditeur Unity, vraies pistes)

| Instant (test) | Observé |
|---|---|
| 0 s | Piste 1 en lecture |
| 124–125 s | La piste 1 arrive à 131 s sur 132 s et la piste 2 démarre à 0 s ; une seconde plus tard, seule la piste 2 joue |
| 240–241 s | La piste 2 arrive à 115 s sur 116 s et la piste 1 repart à 0 s : **la boucle 1 → 2 → 1 fonctionne** |

Les enchaînements tombent à la seconde près de la durée des pistes (132 s + 116 s = 248 s de cycle, mesuré en temps réel dans l'éditeur). Je n'ai pas écouté le résultat à l'oreille ni dans le casque : seules l'horloge audio et l'état des lecteurs sont mesurés.

## Réglages pour le Quest

| Réglage | Valeur | Pourquoi |
|---|---|---|
| Chargement | **Streaming** | Les deux pistes (≈ 4 min de son) ne sont pas chargées en mémoire |
| Compression | Vorbis, qualité 60 % | Poids dans l'APK à mesurer au prochain build (les MP3 d'origine font 3,7 et 4,2 Mo) |
| Priorité audio | 0 (maximale) | La musique n'est jamais coupée au profit d'un autre son |

## Réglages (composant `MusicPlayer`, objet `Musique`)

| Champ | Valeur |
|---|---|
| `volume` | réglé par `GameSettings.Music` (curseur Musique × 1,6) |
| `startDelay` | 0,5 s |
| `tracks` | les deux pistes ci-dessus |

## Fichiers

| Fichier | Rôle |
|---|---|
| `Assets/Scripts/MusicPlayer.cs` | Enchaînement des pistes |
| `Assets/Editor/RoomBuilder.cs` | `BuildMusic` : règle l'import des fichiers et crée l'objet `Musique` |
| `Assets/Audio/Music/` | Les deux musiques |

## Limites connues

- La musique ne change pas selon le niveau ni quand le joueur est en danger.
- Pas de fondu à l'enchaînement : la transition est nette, de piste à piste.
